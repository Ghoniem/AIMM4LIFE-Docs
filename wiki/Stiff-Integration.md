# Stiff integration

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

The mean-field formulation (MF–DET) turns a declared network into a system of ordinary differential equations, $d\mathbf{y}/dt = \mathbf{f}(t, \mathbf{y})$, with $`\mathbf{f} = \mathbf{S}\,\mathbf{J}`$ (see [Mean-Field-Formulation](Mean-Field-Formulation.md)). This page describes how AIMMS integrates it in time. The solvers are in `solvers/deterministic/ode/` ([Solvers](Solvers.md)); how a model builds its compiled solver is on [Compiled-Kernels](Compiled-Kernels.md).

## Why the systems are stiff

A system is stiff when the fastest time scale of its Jacobian is far shorter than the time over which the solution is wanted. An explicit method must then take steps set by the fastest scale, long after the fast components have decayed.

The cluster-dynamics networks of AIMMS are stiff by construction:

- **Rates span many decades.** The EUROFER 97 reference run integrates from $10^{-6}$ s to $4\times10^{8}$ s. The state of the zirconium model spans about 34 decades, from concentrations near $10^{-20}$ to a dislocation density near $10^{14}$ (the header of `jacobian_check.cpp`).
- **Fast and slow populations are coupled.** Mobile states react in a time much shorter than the growth of the immobile ones they feed.
- **Restarts.** Each slow sub-step of the zirconium march (retired in 1.0.56) restarted at $t \sim 10^{7}$ s with its accumulators reset to zero.

## The method

**Backward differentiation formulas.** A formula of order $q$ advances from $`t_n`$ to $`t_{n+1} = t_n + h`$ by

```math
\sum_{j=0}^{q} \alpha_j\, \mathbf{y}_{n+1-j} = h\,\beta\, \mathbf{f}(t_{n+1}, \mathbf{y}_{n+1}) .
```

The right-hand side is evaluated at the new time, so the formula is implicit. Order 1 is the backward Euler method.

**Newton iteration.** Each step solves the nonlinear system $`\mathbf{G}(\mathbf{y}_{n+1}) = 0`$ for the new state. The iteration matrix is

```math
\mathbf{M} = \mathbf{I} - h\,\beta\,\mathbf{J}, \qquad \mathbf{J} = \frac{\partial \mathbf{f}}{\partial \mathbf{y}} .
```

The matrix is factorized once and reused over several steps; the Jacobian is re-evaluated only when the iteration converges poorly. How $\mathbf{J}$ is formed is on [Jacobians](Jacobians.md).

**Variable order and step.** After each step the method estimates the local error from the difference between the predictor and the corrected solution. The step is accepted when the weighted norm of that estimate is at most 1, with the weight of component $i$

```math
w_i = \frac{1}{\texttt{rtol}\,\lvert y_i\rvert + \texttt{atol}_i} .
```

The step size and the order (1 to 5) are then chosen to make the next step as long as the tolerance allows.

**Stability.** The formulas of orders 1 and 2 are A-stable; orders 3 to 5 are stable in a sector that contains the negative real axis. That is the property stiff decay needs. The tolerances control the local error of each step, not the global error of the trajectory.

## The ODE solvers

| Registry name | Class | Language | Role |
|---|---|---|---|
| `ode.bdf` | `StiffOdeIntegration`, on the contract `BdfSolver` | Python (SciPy BDF) | executable specification and locked reference; the default solver of `Simulation` |
| `ode.cvode` | `CvodeSolver`; C++ `aimms::solvers::ode::CvodeDriver` | C++ (SUNDIALS CVODE 7.1.1) | production stiff solver; the right-hand side is a model's compiled kernel behind the C ABI |
| `ode.rosenbrock` | `RosenbrockSolver` | Python | the adaptive Shampine–Reichelt pair (MATLAB's `ode23s`): linearly implicit, L-stable, second order, one LU per step; keeps linear invariants to round-off with the exact Jacobian |

## Python: `ode.bdf`

`StiffOdeIntegration` (`solvers/deterministic/ode/bdf/backward_differentiation.py`, moved from the engine's `solver/stiff_ode_integration/` in 0.3.0; the old path is an alias) calls `scipy.integrate.solve_ivp` with `method="BDF"`: SciPy's variable-order (1 to 5) implementation, which follows Shampine and Reichelt (1997).

| Option | Default | Meaning |
|---|---|---|
| `rtol` | `1e-8` | relative tolerance |
| `atol` | `1e-30` | absolute tolerance; a scalar or one value per unknown |
| `jacobian` | `"automatic"` | `"analytic"`, `"finite_difference"` or `"automatic"` (analytic when the system has one); on the contract (`ode.bdf`) also `"forward_mode"`, the Newton matrix from forward-mode automatic differentiation |
| `max_step` | infinity | largest step |
| `first_step` | `None` | SciPy chooses the first step |
| `backend` | `"scipy_bdf"` | the only backend; any other value is refused |

The solver returns the state at the requested times (`t_eval`) and the statistics SciPy reports: right-hand-side evaluations, Jacobian evaluations and LU decompositions. On the contract, one `advance` over `[t0, t_end]` equals the legacy `integrate` call bit for bit.

## C++: the shared CVODE driver, `ode.cvode`

`solvers/deterministic/ode/cvode/` holds the CVODE driver that was split out of the EUROFER 97 solver in 0.3.0: `cvode_driver.cpp` (CVODE set-up), `preconditioners.cpp` (Jacobi and Woodbury), `jacobian_coloring.cpp` (Curtis–Powell–Reid coloring, colored finite differences, kernel Jacobians) and `cvode_runner.cpp` (C entry points for Python). It builds the static library `aimms_cvode_driver`, and with `AIMMS_CVODE_RUNNER=ON` the shared `aimms_cvode_runner` that `CvodeSolver` loads through `ctypes`.

The model keeps the arithmetic of $\mathbf{f}$; the driver keeps the time integration, the linear solvers and the Jacobian plumbing. They meet only through the C ABI `solvers/include/aimms/ode_kernel_abi.h` (version 1): a struct of function pointers for the right-hand side, with an optional CSC sparsity pattern, Jacobian values, a Jacobian–vector product and the dense columns of a Woodbury border. See [Writing a compiled kernel](Writing-a-Compiled-Kernel.md).

| Setting | Values |
|---|---|
| `rtol`, `atol`, `initial_time`, `max_order`, `min_step`, `max_step` | numbers |
| `max_steps` | 500000 |
| `linear_solver` | `dense`, `band`, `gmres`, `klu` |
| `band_upper`, `band_lower` | band widths |
| `gmres_max_krylov` | 50 |
| `preconditioner` | `jacobi`, `woodbury` (`woodbury_bandwidth`) |
| `jacobian` | `automatic`, `finite_difference`, `kernel` |
| `report_setup` | print the set-up |

Unknown keys and wrong types raise `SettingsError` before any work. KLU needs a SUNDIALS built with KLU (optional, dynamic, through vcpkg) and is untested on the development machine; Woodbury needs LAPACK.

## C++: the solvers of the models

Every compiled solver uses CVODE of SUNDIALS 7.1.1 (Hindmarsh et al. 2005; Gardner et al. 2022) with `CV_BDF`. EUROFER 97 uses the shared driver; the others keep their own CVODE code until they move onto it (their locks are bit for bit). Tolerances as set in the code:

| Model | File | `rtol` | `atol` | Linear solver | Step limit |
|---|---|---|---|---|---|
| EUROFER 97 cluster dynamics | `microstructure/mean_field_cluster_dynamics/eurofer97/model/stiff_ode_integration.cpp`, through `aimms_cvode_driver` | `1e-8` in the C++; the driver's default is `1e-5` (`1e-6` in the `smoke` preset) | `1e-20`, scalar | dense, band, GMRES or KLU; the model driver's default is GMRES with the Woodbury preconditioner | 500,000 |
| Zirconium, uniform model | `microstructure/mean_field_cluster_dynamics/zirconium/model/stiff_ode_integration.cpp` | `1e-6` | `1e-20`, scalar | dense (default), band or GMRES | 500,000 |
| Zirconium, slow step of the spatial march (retired in 1.0.56) | the same solver, called by `mean_field_cluster_dynamics/zirconium/model/immobile_population_step.py` | `1e-6` | `1e-20`; `1e300` for the six accumulators | dense, with the automatic-differentiation Jacobian | 20,000 |
| Dislocation-density viscoplasticity, creep | `microstructure/mean_field_dislocation_density/model/creep_solver.cpp` | `1e-3` | `1e-6`, scalar | dense | 100,000 |
| Dislocation-density viscoplasticity, cyclic | `…/model/viscoplasticity_solver.cpp` | `1e-6` | per unknown: `1e-10`, `1e-10`, `1e2`, `1e6`, `1e6`, `1e6`, `1e-12` (strains, backstress in Pa, densities in 1/m², radius in m) | dense | 500,000 |

All paths are under `material_models/`. Notes on the table:

- **EUROFER 97.** The maximum order is CVODE's default unless `solver_method["max_order"]` is set. GMRES uses right preconditioning and a Krylov dimension of 50. The 0.3.0 split of the driver reproduces the previous outputs bit for bit (ten solver configurations write the same files).
- **Zirconium.** The solver also offers the Adams formulas (`--lmm=1`) and ARKODE's diagonally implicit Runge–Kutta methods (`--backend=1`). The march uses neither.
- **Accumulators in the zirconium march.** The accumulators restart at zero at every sub-step. With `atol = 1e-20` their error weights are about $10^{20}$, which drove the first step down to the round-off limit of $t$. The march therefore gives them an absolute tolerance of `1e300` (`acc_mode = 2`): they stay in the implicit state but leave the error test.
- **Step limit as a failure detector.** A node that exhausts 20,000 steps fails, and is then retried: once unchanged, then with `rtol` multiplied by $10^{-2}$ and `atol` by $10^{-10}$ at each further attempt (three attempts in all). Tolerances are tightened, never loosened.

## Measured

With `rtol = 1e-11`, `atol = 1e-14`, the three time-dependent benchmarks reach their exact solutions to about $1.4\times10^{-10}$, with conservation residuals near $10^{-15}$ (analytic Jacobian). See [Benchmarks-and-Exact-Solutions](Benchmarks-and-Exact-Solutions.md).

The Python integration and the compiled CVODE agree on the EUROFER 97 trajectory to 0.01 s to $2\times10^{-7}$, both at `rtol = 1e-8`. The Python creep curve of the dislocation model agrees with the locked CVODE curve (computed at `reltol = 1e-3`) within $4\times10^{-3}$ at every row.

## Tested by

- `validation/tests/test_benchmarks.py`: exact solutions and conservation, with both Jacobians.
- `validation/tests/test_auxiliary_variables.py`: integration with auxiliary variables.
- `validation/tests/solvers/deterministic/ode/`: `test_ode_bdf_contract.py` (the contract equals the legacy trajectory exactly), `test_ode_shim_identity.py` (old and new modules are the same objects), `test_ode_rosenbrock_solver.py` (exact solutions, Radau and locked references), `test_ode_cvode_kernel_abi.py` (the driver's C ABI on a three-species Robertson kernel against its locked reference), `test_ode_forward_mode_jacobian.py`.
- `validation/tests/microstructure/mean_field_cluster_dynamics/eurofer97/test_production_solver.py` and `test_production_equations.py`: the compiled solver against frozen runs and against the Python specification.
- `validation/tests/microstructure/mean_field_cluster_dynamics/zirconium/test_dislocluster_migration.py`: the slow step, bit for bit against its locked trajectory.
- `validation/tests/microstructure/mean_field_dislocation_density/`: the two solvers against their locked outputs.

## Read more

- [Jacobians](Jacobians.md), [Operator-Splitting](Operator-Splitting.md), [Conservation-Laws](Conservation-Laws.md), [Solvers](Solvers.md).
- `solvers/deterministic/ode/README.md` and `PLAN.md`.
- L. F. Shampine and M. W. Reichelt, "The MATLAB ODE Suite," *SIAM Journal on Scientific Computing* 18 (1997) 1–22.
- A. C. Hindmarsh et al., "SUNDIALS: Suite of nonlinear and differential/algebraic equation solvers," *ACM Transactions on Mathematical Software* 31 (2005) 363–396.
- D. J. Gardner, D. R. Reynolds, C. S. Woodward and C. J. Balos, "Enabling new flexibility in the SUNDIALS suite of nonlinear and differential/algebraic equation solvers," *ACM Transactions on Mathematical Software* 48 (2022) 1–24.
