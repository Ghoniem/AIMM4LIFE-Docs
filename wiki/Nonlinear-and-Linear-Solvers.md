# Nonlinear and linear solvers

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

This page describes the solvers that are not time integrators. They live in `solvers/deterministic/nonlinear/` and `solvers/linear_algebra/` ([Solvers](Solvers.md)), except the crystal-plasticity dogleg, which stays with its model.

| Solver | Registry name | Where | Used by |
|---|---|---|---|
| Newton's method for the quasi-steady field | `nonlinear.quasi_steady` | `solvers/deterministic/nonlinear/quasi_steady/` | the executable specification of the C++ fast step `solvers/deterministic/pde/anisotropic_reaction_diffusion/` (the zircaloy march's); it was the fast step of the zirconium spatial march, retired in 1.0.56 |
| GMRES with a two-level preconditioner | (an option of the above) | the same, `two_level_preconditioner.py` | the linear systems of that Newton iteration |
| equilibrium of embedded networks | `nonlinear.network_equilibrium` | `solvers/deterministic/nonlinear/network_equilibrium/` | a generic copy of the woven-composite equilibrium solver ([Event-Driven-March](Event-Driven-March.md)); C++ headers `newton_equilibrium.hpp`, `hyper_dual.hpp` and `corotational_beam.hpp` (0.4.24) |
| hybrid trust-region dogleg (SNLS) | `nonlinear.material_point_update` | `solvers/deterministic/nonlinear/material_point_update/` | the Python specification of SNLS's hybrid solver |
| dogleg trust region of the crystal stress update | | `material_models/continua/polycrystal_plasticity/model/` | the crystal-plasticity model |
| null-space constrained least squares | `linear_algebra.null_space` | `solvers/linear_algebra/null_space/` | the crack model |
| sparse assembly | | `solvers/linear_algebra/sparse_assembly.py` | finite-element assembly |

The Newton solver inside the stiff integrators is on [Stiff-Integration](Stiff-Integration.md).

## Newton's method for the quasi-steady field

**What it is for.** The fast step of the operator-split march: the steady field of the fast (mobile) species for a given slow state. It solves $\mathbf{F}(\mathbf{c}) = 0$ for a `ReactionDiffusionSystem` ([Finite-Elements](Finite-Elements.md)), with the values at the fixed nodes held. The class is `QuasiSteadyField` (moved from the engine's `solver/operator_split_march/` in 0.3.0; the old path is an alias), and `QuasiSteadySolver` puts it on the common contract.

**Algorithm.**

1. **Start.** With `start="diffusion_only"`, solve the linear problem $\mathbf{K}\mathbf{c} = \mathbf{g}$ on the free unknowns with the fixed values imposed, and iterate from there. With `start="given"`, iterate from the field passed in.
2. **Step.** Assemble the residual $\mathbf{F}$ and the Jacobian $\mathbf{J}$, solve on the free unknowns

```math
-\mathbf{J}\,\boldsymbol\delta = \mathbf{F}, \qquad \mathbf{c} \leftarrow \mathbf{c} + \omega\,\boldsymbol\delta ,
```

   with $\omega$ the option `relaxation` (default 1: plain Newton).
3. **Error.** For each field $k$, the relative change over all nodes; the error is the largest:

```math
e = \max_k \frac{\lVert\Delta\mathbf{c}_k\rVert_2}{\lVert\mathbf{c}_k\rVert_2} .
```

4. **Stop** when $e \le$ `tolerance`, or when `max_iterations` is reached. At the cap the best iterate seen is returned and `converged` is false.

**The floor.** `floor` is a lower bound on the free values. With `floor_in_iteration=False` (default) the iteration is plain Newton and the floor is applied once, after it. With `True` it is applied after every step, which makes the iteration a projected one. The result reports how many unknowns were floored.

| Option | Default | Zirconium march (retired in 1.0.56) |
|---|---|---|
| `tolerance` | `1e-5` | `1e-5` |
| `max_iterations` | 50 | 50 |
| `relaxation` | 1.0 | 1.0 |
| `floor`, `floor_in_iteration` | `None`, `False` | $10^{-20}$, `False` |
| `start` | `"diffusion_only"` | `"diffusion_only"` |
| `error_measure` | `"field_norm"` (the only one) | |
| `linear_solver` | `"direct"` | `"two_level_gmres"` |

**Convergence.** Newton's method converges quadratically near a solution when the Jacobian is exact, and the assembled Jacobian is (it agrees with central differences to $10^{-8}$). There is no line search and no globalization: the diffusion-only start is what places the iteration in the basin. A linear problem converges in at most 2 iterations. The zirconium fast step takes 6 iterations on the 200 nm cube and 8 on the 500 nm prism for DDomp's recorded inputs, and 5 in the model's own march.

The stopping test measures the last change of the field, not the residual.

## GMRES with a two-level preconditioner

**What it is for.** The linear systems of the Newton iteration on production meshes. `linear_solver="direct"` uses SciPy's sparse LU (SuperLU) and is for small meshes.

**Why sparse LU is too slow.** Factorizing a three-dimensional quadratic-element matrix fills in heavily. Measured: one scalar field of 36,530 unknowns takes 13 s and 33 million entries of fill. The coupled Newton system of four fields is four times larger and sixteen times denser, and its factorization does not finish in a practical time.

**Algorithm.** GMRES (Saad and Schultz 1986) on the free block $\mathbf{A}$, with a preconditioner $\mathbf{M} \approx \mathbf{A}^{-1}$ applied as one V-cycle (`TwoLevelPreconditioner(space, n_fields, free, matrix, damping=0.7, smoothing_steps=2)`, `solve_two_level_gmres`):

1. **Smoothing** (`smoothing_steps` = 2). Damped block Jacobi with the $n\times n$ block of each node:

```math
\mathbf{x} \leftarrow \mathbf{x} + \theta\,\mathbf{D}_{\text{node}}^{-1}\,(\mathbf{r} - \mathbf{A}\mathbf{x}), \qquad \theta = 0.7 .
```

   The node block carries the local coupling between fields, such as recombination. It is why the unknowns are node-major.
2. **Coarse correction.** The coarse space is the linear elements on the vertices. The prolongation $\mathbf{P}$ is the identity at a vertex and the mean of the two ends at an edge node. The coarse operator is the Galerkin product $\mathbf{P}^{\mathsf T}\mathbf{A}\mathbf{P}$, factorized field by field. Coupling between fields at the coarse level is left to the smoother and to GMRES.
3. **Smoothing** again, 2 steps.

GMRES runs to a relative residual of $10^{-12}$ (`rtol = 1e-12`, `atol = 0`), with a restart length of 100 and at most 20 restarts. If it does not reach that residual it raises an error. The preconditioner is rebuilt for every linear solve, because the Jacobian changes at every Newton step.

**Requirement.** Every node must be wholly free or wholly fixed.

**Measured.** About 14 iterations on the 200 nm zirconium cube (47,828 nodes, 191,312 unknowns), and 35 to 46 on the 500 nm prism (90,617 nodes; a mesh that is not in AIMMS, measured on DDomp's record). A fast step on the cube takes about 60 s.

## Equilibrium of embedded networks

`solve_network_equilibrium(energy_and_gradient, tangent, x0, free, force_tol=...)` is Newton's method on an analytic sparse tangent with a backtracking (Armijo) line search and an escalating Levenberg shift, with an L-BFGS-B fallback when Newton stalls. It was extracted in 0.3.0 from the woven-composite model's `network_equilibrium.py`, which keeps its own file (the promotion rule: the copy waits for a second user). The arithmetic is the model's, operation for operation: on the model's verification problems (the Daniels bundle; the plain-weave coupon, including a case that takes the L-BFGS fallback) the generic solver gives the model's equilibrium bit for bit, locked in `validation/tests/solvers/deterministic/nonlinear/reference/network_equilibrium_locked.json`. The boundary conditions, the force tolerance and the post-processing stay with the model. The algorithm is described on [Event-Driven-March](Event-Driven-March.md).

## The dogleg trust-region solver (crystal plasticity)

**What it is for.** The small dense systems of the crystal-plasticity model: the stress update of one crystal (8 unknowns) and the implicit step of the dislocation densities ([Constitutive-Integration](Constitutive-Integration.md)).

| | C++ kernel | Python specification |
|---|---|---|
| Solver | SNLS `v0.4.2` (`model/nonlinear_solver_library/trust_region_dogleg_dense.h`, the plain dogleg `SNLSTrDlDenseG`) | `model/nonlinear_solve.trust_region_dogleg` |
| Jacobian | analytic | central differences, step $10^{-6}$ |
| Tolerance | the parameter set's `solver_tolerance`, `1e-10` | `1e-12`, then polishing |

**Algorithm** (the Python specification). At an iterate $\mathbf{x}$ with residual $\mathbf{r}$, Jacobian $\mathbf{J}$ and trust radius $\Delta$ (initially 1):

1. Compute the Newton step $`\mathbf{p}_N = -\mathbf{J}^{-1}\mathbf{r}`$ and the Cauchy step $`\mathbf{p}_C`$, the minimizer of the linear model along the steepest-descent direction $-\mathbf{J}^{\mathsf T}\mathbf{r}$.
2. Choose the trial step:
   - $`\mathbf{p}_N`$ if it lies inside the trust region;
   - the Cauchy direction scaled to the boundary if $`\mathbf{p}_C`$ lies outside, or if the Jacobian is singular;
   - otherwise the point where the segment from $`\mathbf{p}_C`$ to $`\mathbf{p}_N`$ crosses the boundary (the dogleg).
3. If the residual norm decreases, accept. With $\rho$ the ratio of the actual to the predicted decrease, enlarge $\Delta$ to at least twice the step when $`\rho \gt  0.75`$ and halve it when $`\rho \lt  0.25`$.
4. If the norm does not decrease, multiply $\Delta$ by 0.25 and try again.

The iteration is capped at 200. It raises an error if the norm stays above 1,000 times the tolerance.

**Stability.** The trust region is the globalization that the quasi-steady Newton solver does not have. Far from the solution the step is a bounded descent step; near it the step is the Newton step.

### Why it polishes to round-off

Once the norm is below the tolerance, the Python solver continues while each step still at least halves the norm, for at most 8 more iterations (`polishing_iterations`). The solution is then converged to round-off, not just to the tolerance.

This is deliberate. With rate-insensitive slip the slip rate is a very steep function of the resolved shear stress, so a small residual leaves a much larger uncertainty in the solution.

| Python solve | Result |
|---|---|
| stopped at a residual of $10^{-12}$ | Orowan densities uncertain at $3\times10^{-5}$; $1.9\times10^{-7}$ from the kernel after 1,000 steps of the Orowan polycrystal |
| polished to round-off | $1.3\times10^{-13}$ from the kernel over all 1,000 steps |

The polishing must not be removed: the comparison of the specification with the kernel depends on it.

The same sensitivity limits the kernel at its own tolerance of $10^{-10}$ in one case (Orowan, simple shear); see [Constitutive-Integration](Constitutive-Integration.md).

### The hybrid dogleg in the solver library

`nonlinear.material_point_update` (`HybridTrustRegionDogleg`, `TrustRegionDeltaControl`, `central_difference_rj`) is a line-by-line Python transcription of SNLS's *hybrid* trust-region dogleg (`SNLSHybrdTrDLDenseG`, `hybrid_trust_region_dogleg_dense.h`). Its locked reference, `validation/tests/solvers/deterministic/nonlinear/reference/hybrid_trust_region_dogleg_cpp.json`, was written by the C++ header itself (MSVC 2022, `/O2 /fp:precise`), and the transcription matches it bit for bit: iterates, evaluation counts, status and trust radius. Two findings are recorded; the C++ is not changed:

- SNLS's `householderVec` exchanges the two branches of Golub and Van Loan's Algorithm 5.1.1, so the Householder vector cancels catastrophically when the subdiagonal part of a column is small; for a negative pivot the reflection is NaN, even on a well-conditioned linear $2\times2$ system. `stable_householder=True` takes the book's branches; with it, the hybrid solver substituted for the model's dogleg reproduces ExaCMech's values and the compiled kernel's 100-step curve to $10^{-9}$.
- The hybrid solver's outer loop is bounded only by the number of function evaluations. The transcription keeps this.

The crystal-plasticity kernel instantiates the plain dogleg, not the hybrid one; transcribing the plain dogleg is the next step. The SNLS-lineage C++ library stays in the model (`nonlinear_solver_library/`, with its BSD-3-Clause LICENSE and NOTICE locked beside it by `test_exacmech_migration.py`) until it moves together with the kernel's build.

## Null-space constrained least squares

`solvers/linear_algebra/null_space/` solves

```math
\min_{\mathbf{x}}\ \lVert \mathbf{K}\mathbf{x} - \mathbf{r}\rVert^2 + \lambda\lVert\mathbf{x}\rVert^2 + \lVert \mathrm{diag}(\sqrt{\mathbf{w}})\,\mathbf{x}\rVert^2 \quad \text{subject to}\quad \mathbf{C}\mathbf{x} = \mathbf{d}
```

by the null-space method: $\mathbf{C}$ compressed to full row rank (SVD), a particular solution in the range of $\mathbf{C}^{\mathsf T}$, an orthonormal basis $\mathbf{Z}$ of the null space of $\mathbf{C}$ from a complete QR of $\mathbf{C}^{\mathsf T}$, and the reduced least-squares problem solved by LSMR (Python specification) or by a complete orthogonal decomposition (C++ `SolveBackend::NullSpace`). `solve_null_space_lapack` applies the Householder reflectors directly (LAPACK `dormqr`, `gelsy`). The C++ also keeps the source's bordered (KKT) LU. It came from the crack model in 0.3.0 with the arithmetic unchanged; the model still compiles `constrained_least_squares.cpp` into its own module from this folder. `NullSpaceSolver` (`linear_algebra.null_space`, `method="null_space"` or `"null_space_lapack"`) is the contract over it.

## Sparse assembly

`SparseAssembly(rows, cols, shape)` sorts and merges a COO pattern once; `assemble(values)` and `assemble_into(matrix, values)` are then one weighted `bincount`. The matrix equals `scipy.sparse.coo_matrix((values, (rows, cols))).tocsr()` exactly, data bit for bit (duplicates summed in SciPy's order).

## Files

| File | Contents |
|---|---|
| `solvers/deterministic/nonlinear/quasi_steady/quasi_steady_field.py` | `QuasiSteadyField`, `QuasiSteadyResult` (`values`, `converged`, `iterations`, `errors`, `floored_unknowns`) |
| `solvers/deterministic/nonlinear/quasi_steady/two_level_preconditioner.py` | `TwoLevelPreconditioner`, `solve_two_level_gmres` |
| `solvers/deterministic/nonlinear/network_equilibrium/network_equilibrium.py` | `solve_network_equilibrium`, `EquilibriumResult` |
| `solvers/deterministic/nonlinear/material_point_update/hybrid_trust_region_dogleg.py` | `HybridTrustRegionDogleg` |
| `material_models/continua/polycrystal_plasticity/model/nonlinear_solve.py` | `trust_region_dogleg(residual, x0, tolerance, maximum_iterations=200, polishing_iterations=8)` |
| `…/polycrystal_plasticity/model/nonlinear_solver_library/` | SNLS, with its `LICENSE` and `NOTICE` |
| `solvers/linear_algebra/null_space/constrained_least_squares.{py,cpp,h}`, `contract_solvers.py` | the null-space solve and `NullSpaceSolver` |
| `solvers/linear_algebra/sparse_assembly.py` | `SparseAssembly` |

## Tested by

- `validation/tests/test_reaction_diffusion_equations.py`: Newton on linear and nonlinear problems, the floor, the iteration cap.
- `validation/tests/solvers/deterministic/pde/anisotropic_reaction_diffusion/test_python_specification_agreement.py`: the C++ fast step against `QuasiSteadyField` (direct and two-level GMRES) on the unit cube.
- Until 1.0.56, `validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/test_spatial_march.py`: `test_fast_solve_reproduces_ddomp` (Newton with two-level GMRES on 47,828 nodes); the test was deleted with the zirconium spatial model and is kept at the git tag `archive/spatially-resolved-cluster-dynamics`.
- `validation/tests/solvers/deterministic/nonlinear/`: `test_quasi_steady_solver.py`, `test_network_equilibrium_parity.py`, `test_hybrid_dogleg_material_point_update.py`, `test_march_nonlinear_registry_modules.py`.
- `validation/tests/solvers/linear_algebra/`: `test_null_space_solve.py` (eight problems against `reference/null_space_solve.npz`, locked before the move), `test_sparse_assembly.py`.
- `validation/tests/continua/polycrystal_plasticity/test_material_point_update.py` and `test_simulation_driver.py`: the Python solve against the kernel.

## Read more

- [Operator-Splitting](Operator-Splitting.md), [Jacobians](Jacobians.md), [Crystal-Plasticity](Crystal-Plasticity.md), [Event-Driven-March](Event-Driven-March.md), [Solvers](Solvers.md).
- `solvers/deterministic/nonlinear/README.md`, `solvers/linear_algebra/README.md` and their `PLAN.md`.
- `docs/development_plans/applications/IMPLEMENTATION_PLAN.md`, Stage 7; `docs/development_plans/applications/MECHANICS_OF_MATERIALS_PLAN.md` §9.8.
- Y. Saad and M. H. Schultz, "GMRES: A generalized minimal residual algorithm for solving nonsymmetric linear systems," *SIAM Journal on Scientific and Statistical Computing* 7 (1986) 856–869.
