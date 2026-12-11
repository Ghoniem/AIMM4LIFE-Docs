# Jacobians

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

An implicit method needs the Jacobian $\mathbf{J} = \partial\mathbf{f}/\partial\mathbf{y}$ of the right-hand side, or a good approximation of it. AIMMS forms it in several ways, depending on what the system offers. This page describes each, and the linear solver that goes with it.

| Method | Where | Used when |
|---|---|---|
| analytic, from $\mathbf{S}$ and the rate laws | engine, MF–DET and SP–DET | every rate law supplies its derivative and there are no auxiliary variables |
| finite differences on the declared sparsity | engine, MF–DET, through `ode.bdf` | a rate law has no derivative, or the network has auxiliary variables |
| forward-mode automatic differentiation, Python | `solvers/deterministic/ode/jacobians/` | `ode.bdf` or `ode.rosenbrock` with `jacobian="forward_mode"` |
| forward-mode automatic differentiation, C++ | `solvers/include/aimms/forward_dual.hpp`; the zirconium solver's own `forward_mode_dual.h` | the slow step of the zirconium march, retired in 1.0.56 (`analytic_jac = 1`) |
| colored finite differences into a sparse matrix | the shared CVODE driver (`solvers/deterministic/ode/cvode/jacobian_coloring.cpp`), on the pattern a kernel supplies | the KLU linear solver (EUROFER 97) |

## Analytic Jacobian from S and the rate laws

The right-hand side is $`\mathbf{f} = \mathbf{S}\,\mathbf{J}_{\text{flux}}`$, with the flux of transition $e$ equal to $`K_e\,\varphi_e(\mathbf{y})`$. The stoichiometric matrix does not depend on the state, so

```math
\frac{\partial \mathbf{f}}{\partial \mathbf{y}} = \mathbf{S}\,\frac{\partial \mathbf{J}_{\text{flux}}}{\partial \mathbf{y}},
\qquad
\frac{\partial J_e}{\partial y_i} = K_e\,\frac{\partial \varphi_e}{\partial y_i} .
```

Each rate law returns its partial derivatives with respect to its reactants and modifiers. For mass action, $`\varphi = y_a y_b`$ gives $`\partial\varphi/\partial y_a = y_b`$. `MeanFieldSystem.jacobian` assembles the sparse matrix $`\partial\mathbf{J}_{\text{flux}}/\partial\mathbf{y}`$ (transitions by unknowns) and multiplies it by $\mathbf{S}$. The accumulator rows of $\mathbf{S}$ come along, so the Jacobian covers the conservation laws too.

`has_analytic_jacobian` is true when every rate law has a derivative and the network declares no auxiliary variable. A rate law that reads a whole family (`RateLaw(..., families=...)`) treats that aggregate as frozen in the analytic Jacobian.

**Error.** The Jacobian is exact to round-off. With it, the conservation residuals of the benchmarks stay at or below $10^{-13}$ (measured near $10^{-15}$).

## Finite differences on the declared sparsity

When there is no analytic Jacobian, `StiffOdeIntegration` passes the sparsity pattern to SciPy (`jac_sparsity`). SciPy then groups columns that share no row, perturbs each group at once, and recovers all its columns from one extra evaluation of the right-hand side.

`MeanFieldSystem.jacobian_sparsity` builds the pattern from the declaration:

1. Transition $e$ depends on its reactants and modifiers (the dependency matrix).
2. A rate law that reads a whole family depends on every state of that family. Leaving these out makes the Jacobian wrong, because columns that are not structurally independent would be perturbed together.
3. A rate law that reads an auxiliary variable depends on every component of it.
4. The pattern is $\lvert\mathbf{S}\rvert$ times the dependency matrix.
5. Each auxiliary variable's row is full: its rate may read every population and every auxiliary variable.

**With auxiliary variables** the engine always uses this path. An auxiliary rate is a user callable `rate(t, populations, auxiliaries, parameters)` with no declared derivative, so `has_analytic_jacobian` is false. For the benchmark `auxiliary_variable_decay` the pattern is

```
            A  acc  s   x
dA/dt       1   0   1   0
d acc/dt    1   0   1   0
ds/dt       1   1   1   1
dx/dt       1   1   1   1
```

**Error.** A difference quotient has a truncation error proportional to the step and a round-off error inversely proportional to it. The effect is visible in the conservation residual: with finite differences the benchmarks allow $10^{-11}$ instead of $10^{-13}$ (measured $2\times10^{-13}$ on the linear chain and on coagulation).

## Forward-mode automatic differentiation in the solver library

Added in 0.3.0, `solvers/deterministic/ode/jacobians/` differentiates a right-hand side written with NumPy arrays:

| Name | What it does |
|---|---|
| `Dual` | a value and its directional derivatives, propagated by the chain rule through arithmetic and the elementary functions |
| `jacobian(f, t, y)` | the dense Jacobian in one sweep with every unknown seeded |
| `jacobian(f, t, y, sparsity=P)` | the sparse Jacobian, with the columns grouped by Curtis–Powell–Reid coloring (`color_columns`) so that one sweep per color suffices |
| `jacobian_sparsity` | the structural pattern of `f` |
| `mean_field_rhs(system)`, `mean_field_jacobian(system, t, y)` | the same for the compiled mean-field rate equations (`MeanFieldRateEquations`) |

Its C++ twin is `solvers/include/aimms/forward_dual.hpp` (`Dual<N>`, `Dual<Dynamic>`, `jacobian`, `jacobian_csc`). `ode.bdf` and `ode.rosenbrock` take `jacobian="forward_mode"`. The tests hold the AD Jacobians equal to the analytic ones (relative tolerance $10^{-13}$) and to the C++ header (`validation/tests/solvers/deterministic/ode/test_ode_forward_mode_jacobian.py`).

## Automatic differentiation in the zirconium solver

The zirconium right-hand side (`material_models/microstructure/mean_field_cluster_dynamics/zirconium/model/`) is written once, in `uniform_rate_equations_core.h`, as a template on the scalar type. Instantiated with `double` it gives the residual. Instantiated with `Dual<N>` (`forward_mode_dual.h`, the model's own header) it gives the Jacobian.

`Dual<N>` carries a value and $N$ directional derivatives. Each arithmetic operation and each of `sqrt`, `exp` and `cbrt` propagates the derivatives by the chain rule. One sweep with the $N$ unknowns seeded as unit directions returns all $N$ columns.

- **Exact.** There is no perturbation size and no truncation error.
- **Cannot drift.** Residual and Jacobian are two instantiations of the same code.
- **Kinks.** At a concentration floor, a `min`, a `max(0, ·)` or a gate cut-off, the result is the one-sided derivative.

The march sets `analytic_jac = 1`, and the solver uses the automatic-differentiation Jacobian only with the dense linear solver. With the mobile species frozen, the implicit block of the slow step is small (15 unknowns in the four-family layout, 38 at most), so dense LU is the right choice. Without `analytic_jac`, CVODE forms its own difference-quotient Jacobian.

### The `jacobian_check` target

`jacobian_check` (`material_models/microstructure/mean_field_cluster_dynamics/zirconium/model/jacobian_check.cpp`) compares the automatic-differentiation Jacobian with central differences of the same core in `double`. It takes the same `--key=value` arguments as `solver`.

- Column $j$ is differenced with a relative step $`h_j = \texttt{eps\_rel}\,\lvert y_j\rvert`$ (default `eps_rel = 1e-6`), because no single absolute step serves a state that spans 34 decades.
- An entry passes when it agrees to `--tol` (default `1e-6`). The exit code is 0 when every differentiable entry passes.
- Two classes of entry are reported but not counted. Entries whose signal $`\lvert J_{ij}\rvert h_j`$ is below 100 units of round-off of $`f_i`$ cannot be resolved by a finite difference. Components on the concentration floor are not differentiable there.

Build it with CMake from `material_models/microstructure/mean_field_cluster_dynamics/zirconium/` (`cmake -S model -B build`), which builds the targets `solver` and `jacobian_check`. Until 1.0.56 the spatial zirconium model's `simulation_driver.build()` built them too; that model was retired (its code is at the git tag `archive/spatially-resolved-cluster-dynamics`).

**Measured.** The check passes at the locked state ($1.3\times10^{-10}$). At 72 states along the trajectory, every flagged entry agrees within $10^{-4}$ at some step size.

## Sparse direct solution with KLU

KLU is used in one place: the EUROFER 97 C++ solver with `solver_method["linsol"] = "klu"`. It is not the default; the model driver's default is GMRES with the Woodbury preconditioner. Since 0.3.0 the work is shared between the model and the CVODE driver:

1. The model builds a conservative compressed-column pattern, every entry that may become nonzero during the integration (`build_sparsity_pattern_full_CD` in `eurofer97/model/sparse_jacobian.cpp`), and hands it to the driver through the kernel's `jacobian_pattern` entry of the C ABI.
2. The driver colors the columns so that two columns of one color share no row (`color_columns_greedy` in `solvers/deterministic/ode/cvode/jacobian_coloring.cpp`; Curtis, Powell and Reid 1974).
3. The driver fills the matrix with forward differences, one evaluation of the right-hand side per color (`sparse_fd_jac`), unless the kernel supplies its values (`jacobian="kernel"`).
4. CVODE factorizes and solves with `SUNLinSol_KLU` (Davis and Palamadai Natarajan 2010).

Limits: the discrete equations (`physics_option` 0 or 1) and, since 1.0.43, the bin-moment fission equations (2; pattern `build_sparsity_pattern_bin_moment`, Jacobian `jacobian_bin_moment` with the loop coarsening's bin-moment columns by differences); the bin-moment fusion equations still refuse KLU. `solver_method["jacobian"]` chooses the values: `"analytic"` (the default), `"exact"` or `"differences"`. KLU is compiled in only when the SUNDIALS found by CMake was built with it (target `SUNDIALS::sunlinsolklu`; the driver then defines `AIMMS_CVODE_HAVE_KLU`). SuiteSparse KLU is LGPL and linked dynamically only ([Third-party libraries](Third-Party-Libraries.md)). The KLU path is tested on macOS arm64 with SUNDIALS 7.1.1 built with Homebrew SuiteSparse (`test_analytic_jacobian.py`, `test_bin_moment_jacobian.py`).

The other linear solvers of the driver: dense, band, and GMRES with a Jacobi or a Woodbury (banded plus low-rank) preconditioner whose entries also come from finite differences of the right-hand side. The Woodbury border is given by the kernel's `dense_columns` (the mobile species).

## Other Jacobians in AIMMS

| System | Jacobian | Page |
|---|---|---|
| SP–DET residual on a mesh | analytic: $-\mathbf{K}$ plus the reaction Jacobian integrated against $`N_a N_b`$ | [Finite-Elements](Finite-Elements.md), [Nonlinear-and-Linear-Solvers](Nonlinear-and-Linear-Solvers.md) |
| equilibrium of an embedded network (woven composite; `nonlinear.network_equilibrium`) | analytic tangent of each element (material plus geometric) | [Event-Driven-March](Event-Driven-March.md) |
| crystal stress update, C++ kernel | analytic | [Constitutive-Integration](Constitutive-Integration.md) |
| crystal stress update, Python specification | central differences, step $10^{-6}$ in the scaled unknowns | [Constitutive-Integration](Constitutive-Integration.md) |

## Tested by

- `validation/tests/test_mean_field_rate_equations.py`: `test_analytic_jacobian_matches_finite_differences_and_sparsity` (within $10^{-5}$), `test_whole_family_reads_enter_the_jacobian_sparsity`.
- `validation/tests/test_auxiliary_variables.py`: the sparsity pattern with auxiliary variables.
- `validation/tests/test_benchmarks.py`: every benchmark with both Jacobians.
- `validation/tests/test_reaction_diffusion_equations.py`: `test_jacobian_matches_finite_differences` ($10^{-8}$).
- `validation/tests/solvers/deterministic/ode/test_ode_forward_mode_jacobian.py`: the AD Jacobians against the analytic ones and the C++ header.
- `validation/tests/microstructure/mean_field_cluster_dynamics/zirconium/test_dislocluster_migration.py`: `test_automatic_differentiation_jacobian_matches_central_differences`.

## Read more

- [Stiff-Integration](Stiff-Integration.md), [Rate-Laws](Rate-Laws.md), [Mean-Field-Formulation](Mean-Field-Formulation.md), [Compiled-Kernels](Compiled-Kernels.md), [Solvers](Solvers.md).
- A. R. Curtis, M. J. D. Powell and J. K. Reid, "On the estimation of sparse Jacobian matrices," *Journal of the Institute of Mathematics and its Applications* 13 (1974) 117–119.
- T. A. Davis and E. Palamadai Natarajan, "Algorithm 907: KLU, a direct sparse solver for circuit simulation problems," *ACM Transactions on Mathematical Software* 37 (2010) 36:1–36:17.
