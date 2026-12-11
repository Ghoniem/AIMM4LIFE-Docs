# Solvers

> **Since 2.0.9 (AIMMS 2, stage R8, the plan's `sec:migration-r8-built`)** the finite-element core is `aimms/methods/finite_elements/core/` (C++ on MFEM 4.8, option `AIMMS_BUILD_FINITE_ELEMENT_CORE`, module `finite_element_core_kernels`), and the eight MFEM solvers live beside it in `aimms/methods/finite_elements/`: `elasticity_and_diffusion` (the former `solvers/deterministic/pde/finite_elements`), `elastoplastic` (with `continuum_solid/`), `thermo_viscoplastic`, `heat_conduction` (with the coupled graph and the receding-surface kernel), `stokes_flow`, `dissolution_phase_field`, `layered_shell` and `allen_cahn` (the MFEM march of `phase_field`). The build bridge is `aimms/platform/compiled_solver_bridge/` (`python -m aimms.platform.compiled_solver_bridge build-library <name>`). The old `solvers.*` paths named on this page, `python -m aimms.platform.compiled_solver_bridge ...` among them, are shims through 2.0.x (the same objects; forwarding headers at the old C++ paths); new code names the new paths. See Version 2.0.9.

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

A solver integrates the system a formulation compiled. The network does not change when the solver does. Since AIMMS 0.3.0 every solver lives in one library, `solvers/`, organized by method rather than by the model that first needed it. The solvers came from the ENNDS engine (`graph_state_dynamics/solver/`, tag `aimms-freeze`) and from the models (the CVODE driver of EUROFER 97, the null-space solve of the crack model, the grain-growth marches). Physics did not change in the move: every solver is held to its locked reference.

## Organization

```text
solvers/
  contract.py, registry.py            the common contract and the name -> class registry
  include/aimms/                      C++ headers: solver_contract.hpp, ode_kernel_abi.h, forward_dual.hpp
  compiled_solver_bridge/             CMake builds into the per-user cache (see Compiled kernels)
  deterministic/
    ode/                              bdf/, cvode/, rosenbrock/, jacobians/
    pde/                              finite_elements/, boundary_elements/ (plane/), quadratic_tetrahedra/, phase_field/ (planned)
    nonlinear/                        quasi_steady/, network_equilibrium/, material_point_update/
    map_iteration/, operator_split/, event_driven/ (vertex_march/)
  stochastic/
    common/, gillespie/, tau_leaping/, hybrid/, monte_carlo/ (lattice_march/)
  linear_algebra/                     null_space/, sparse_assembly.py
```

| Folder | Registry names | What | Language |
|---|---|---|---|
| `deterministic/ode/bdf/` | `ode.bdf` | variable-order BDF through SciPy (`StiffOdeIntegration`) | Python, executable specification |
| `deterministic/ode/cvode/` | `ode.cvode` | SUNDIALS CVODE 7.1.1 driver (dense, band, GMRES with Jacobi or Woodbury preconditioner, KLU); the model's right-hand side enters through the C ABI `include/aimms/ode_kernel_abi.h` | C++ production solver |
| `deterministic/ode/rosenbrock/` | `ode.rosenbrock` | Shampine–Reichelt Rosenbrock pair and an adaptive `ode23s`-type integrator | Python |
| `deterministic/ode/jacobians/` | | forward-mode automatic differentiation (`Dual`, `jacobian`, colored sparse Jacobians); C++ twin `include/aimms/forward_dual.hpp` | Python and C++ |
| `deterministic/pde/finite_elements/` | `pde.finite_elements.linear_elasticity`, `pde.finite_elements.scalar_diffusion` | MFEM 4.8 elasticity and diffusion | C++ (pybind11) |
| `deterministic/pde/quadratic_tetrahedra/` | | the ten-node space and its CSR assembly for the SP–DET formulation | Python |
| `deterministic/pde/boundary_elements/` (`plane/`) | `pde.boundary_elements`, `pde.boundary_elements.plane` | 3D and plane elastostatics by boundary elements | C++ with Python specifications |
| `deterministic/pde/phase_field/` | | Allen–Cahn, Cahn–Hilliard, multi-order-parameter grain growth | planned (phase 7) |
| `deterministic/nonlinear/` | `nonlinear.quasi_steady`, `nonlinear.network_equilibrium`, `nonlinear.material_point_update` | Newton quasi-steady field with two-level GMRES; Newton / Levenberg / L-BFGS equilibrium of embedded networks; SNLS hybrid trust-region dogleg | Python |
| `deterministic/map_iteration/` | `map_iteration` | discrete-time maps | Python |
| `deterministic/operator_split/` | `operator_split` | Lie splitting of a fast quasi-steady field and a slow pointwise state | Python |
| `deterministic/event_driven/` | `event_driven` | event-driven march (`EventDrivenMarch`, `AdaptiveHeun`) | Python |
| `deterministic/event_driven/vertex_march/` | not registered | `VertexMarch`, `apply_events`: grain-boundary vertex dynamics | C++, compiled into the model |
| `stochastic/gillespie/` | `stochastic.gillespie`, `stochastic.gillespie.compiled` | Gillespie's direct method | Python specification and C++ production solver |
| `stochastic/tau_leaping/` | `stochastic.tau_leaping`, `stochastic.tau_leaping.compiled` | binomial tau-leaping with the Cao–Gillespie–Petzold step | Python specification and C++ production solver |
| `stochastic/hybrid/` | `stochastic.hybrid` | hybrid partition of channels into flow and events | Python (no C++ yet) |
| `stochastic/common/` | (base classes) | `EventSimulation`, `EnsembleRecord`, `EnsembleSolverAdapter`; C++ jump-process tables and random variates | Python and C++ headers |
| `stochastic/monte_carlo/lattice_march/` | not registered | `ResidenceTimeMarch` (n-fold way), `ColoredSweep` | C++, compiled into the model; object kMC and Metropolis are phase 7 |
| `linear_algebra/null_space/` | `linear_algebra.null_space` | constrained least squares by the null-space method | Python and C++ |
| `linear_algebra/sparse_assembly.py` | | COO to CSR assembly with a cached position map | Python |
| `linear_algebra/graph_channel_flow/` (1.6.3) | not registered | flow in a network of channels: closed-form conductance laws (`conductance_laws.py`), `channel_network.solve_network` (threshold outlets on their active set, inertial losses by iteration on effective conductances), and the printed lattice's flow channel (`lattice_channel_flow.py`), promoted when the cathode model became its second user | Python around the C++ graph Laplace solves |
| `linear_algebra/graph_heat_exchange/` (1.6.5) | not registered | the printed lattice's conduction graph, enthalpy channel and coupled steady and transient marches with their ports, promoted; a fluid's conduction, ports as edges and the exchanger on one graph (`joined_transport`, `joined_steady`) | Python over the graph solvers |
| `linear_algebra/constrained_linear_system/` (1.6.6) | not registered | linear constraints (ties, fixes) eliminated from a sparse symmetric system, direct (LDL^T) or conjugate-gradient (incomplete Cholesky) solves with the residual as reactions and tie forces, shift-invert Lanczos modes (`AIMMS_BUILD_CONSTRAINED_LINEAR_SYSTEM`, OFF by default; SciPy specification) | C++ on Eigen |
| `deterministic/pde/stokes_flow/` (1.6.3) | not registered | steady Stokes flow, Taylor–Hood elements on MFEM 4.8, the Schur complement by conjugate gradients; periodic pairs, symmetry planes, quadratic geometry (`AIMMS_BUILD_STOKES_FLOW`, OFF by default) | C++ (pybind11) |
| `deterministic/pde/heat_conduction/` (1.6.5) | not registered | nonlinear transient heat conduction in enthalpy form on MFEM 4.8 tetrahedra of order 1 or 2: tabulated k(T), c(T) per region, fluxes, exchanges, radiation, tabulated surface laws, point terms; backward Euler and TR-BDF2 with Newton on the consistent tangent; direct or GMRES linear solves (`AIMMS_BUILD_HEAT_CONDUCTION`, OFF by default) | C++ (pybind11) |
| `deterministic/pde/layered_shell/` (1.6.6) | not registered | flat three-node layered shell triangles: membrane, bending and DSG3 transverse shear from eight section integrals per node over a column of layers, a drilling penalty, homogenized factors, layer stresses in the caller's node frames, lumped mass (`AIMMS_BUILD_LAYERED_SHELL`, OFF by default; NumPy specification) | C++ on Eigen |

## One contract for every solver

`solvers/contract.py` (Python) and `solvers/include/aimms/solver_contract.hpp` (C++17, header only) define the same interface:

```text
configure(settings) -> bind(formulation[, initial, t0]) -> step(t, dt) | advance(t_end) -> state(), statistics()
```

- `configure` merges the settings with the solver's `default_settings` and raises `SettingsError` on an unknown key or on a value whose type differs from the default's, before any work.
- `bind` checks admissibility: the formulation's optional `solver_requirements` (capability names mapped to booleans) against the solver's `Capabilities`, then the solver's own `accepts(formulation)`. A refusal raises `AdmissibilityError` naming the solver, the formulation and what is missing.
- `Capabilities` has the flags `stiff`, `analytic_jacobian`, `sparsity`, `restart`, `ensemble`, `gpu`, `compiled`, `time_dependent`, and a free label `kind` (`"ode"`, `"stochastic"`, `"pde"`, `"nonlinear"`, `"map"`, `"event_driven"`, ...). A misspelled requirement is reported as missing, not ignored.
- `state()` returns a view of the unknowns, not a copy; `statistics()` returns a dictionary of counters.
- `TrajectorySolverAdapter` lifts an inherited `integrate(system, initial, times) -> Trajectory` solver onto the contract without touching its arithmetic: one `advance` over `[t0, t_end]` is the legacy call bit for bit.

The ENNDS contract is kept unchanged beside it (`Trajectory` and the `Solver` protocol, moved from `graph_state_dynamics/solver/solver_interface.py`). It is what `Simulation.run` calls:

```text
integrate(system, initial, times) -> Trajectory
describe() -> dict
```

`Trajectory` holds `times`, `values` (one row per time), `success`, `message` and `statistics`. `describe()` goes into the run's manifest. `StiffOdeIntegration`, `GillespieDirect`, `TauLeaping` and `MapIteration` satisfy it. The stochastic solvers also have `ensemble(system, initial, times, n_trajectories, seed=None)`, which `Simulation.run_ensemble` calls. `QuasiSteadyField` and `OperatorSplitMarch` are called directly (`solve`, `march`), or through their contract classes.

## The registry

`solvers/registry.py` maps a name to its class. `REGISTERED_MODULES` is the fixed list of modules; each defines `SOLVER_CLASSES`. Loading is lazy and loud: a registered module that is missing or fails to import raises `RegistryError`. The one exception is a compiled variant (a name ending in `.compiled`) whose extension is not built on this machine: it registers with `available=False` and the reason.

```python
from solvers import registry

registry.names()                                         # every registered name
registry.select(stiff=True)                              # names whose capabilities satisfy the requirements
registry.select(kind="stochastic", ensemble=True)
solver = registry.create("ode.bdf", {"rtol": 1e-8}).bind(system, y0)
registry.admissible("stochastic.gillespie", formulation)  # (True, None) or (False, reason)
registry.describe()                                      # JSON table: name, module, class, capabilities, defaults, availability
```

`registry.describe()` is the table the AI interface reads to choose a solver by capability.

## Executable specifications and production solvers

New solver work is C++. The Python BDF, Gillespie and tau-leaping implementations inherited from ENNDS are **executable specifications and locked references**: they define the algorithm, carry the locked references of the inherited tests, and are the oracle against which the C++ production solvers are tested. They are not deleted as a side effect of other work.

| Method | Executable specification | Production solver | How they are held together |
|---|---|---|---|
| stiff ODE | `ode.bdf` (`StiffOdeIntegration`, SciPy BDF) | `ode.cvode` (`aimms::solvers::ode::CvodeDriver`) | the CVODE driver's C ABI on a Robertson kernel against its locked reference; the EUROFER 97 outputs bit for bit across the 0.3.0 split |
| Gillespie direct | `GillespieDirect` | `CompiledGillespieSolver` (`compiled/gillespie_direct.hpp`) | propensities equal bit for bit; ensembles against exact master-equation solutions and the specification's ensembles within declared tolerances; fixed-seed C++ counts locked |
| tau-leaping | `TauLeaping` | `CompiledTauLeapingSolver` (`compiled/tau_leaping.hpp`) | the same, statistically |
| plane boundary elements | `plane/boundary_element_solver.py`, `plane/kelvin_kernel.py` | the `.cpp` beside them, compiled into the fracture model | parity tests of the fracture model |
| null-space solve | `constrained_least_squares.py` | `constrained_least_squares.cpp` | eight problems against `reference/null_space_solve.npz` |
| implicit material-point update | `HybridTrustRegionDogleg` | SNLS `hybrid_trust_region_dogleg_dense.h` (in the polycrystal model) | bit for bit against a reference written by the C++ header |

The two stochastic implementations draw from different generators (NumPy's PCG64 in Python; one `std::mt19937_64` per trajectory, seeded by SplitMix64, in C++), so they are compared statistically, not draw for draw. The C++ stochastic solvers cover mass-action channels with kernels constant in time; a system they cannot compile is refused at `bind`, and the Python specification solves it.

## Which material model uses which solver

Models import `solvers.*` (and `geometry.*`), never the engine shims; `validation/tests/solvers/test_models_import_the_solver_layout.py` checks this. A model that needs C++ solver sources compiles them into its own target, reaching them as `${AIMMS_ROOT}/solvers/...` from its `model/CMakeLists.txt`.

| Material model | Solvers it uses |
|---|---|
| `microstructure/mean_field_cluster_dynamics/eurofer97` | `deterministic/ode/cvode`: the C++ `solver` links `aimms_cvode_driver` and hands its rate kernel (`rate_kernels.cpp`) to the driver through `ode_kernel_abi.h`; the declared network runs on `StiffOdeIntegration` through `Simulation` |
| `microstructure/mean_field_cluster_dynamics/zirconium` | its own C++ CVODE / ARKODE solver (`stiff_ode_integration.cpp`, `jacobian_check.cpp`); not yet moved onto the shared driver |
| `microstructure/spatially_resolved_cluster_dynamics` | `deterministic/ode/cvode`: its surrogate (`model/surrogate/`) and its march (`model/march/`) link `aimms_cvode_driver`; `pde/anisotropic_reaction_diffusion` (header only, compiled into the march module) for the fast step; its C++ march is held to `operator_split` (`OperatorSplitMarch`) bit for bit. It superseded `microstructure/spatially_resolved_cluster_dynamics/zirconium` (retired in 1.0.56, code at the tag `archive/spatially-resolved-cluster-dynamics`), which used `operator_split`, `nonlinear.quasi_steady` with two-level GMRES and `pde/quadratic_tetrahedra` directly |
| `microstructure/discrete_DD` | `pde/boundary_elements` (C++ compiled into its `compiled_kernels` module), `pde/finite_elements` (the MFEM image field, `finite_element_image_field.py`); its glide march is its own C++ (`glide_march.cpp`) |
| `networks/brittle_fracture` | `event_driven` (crack network march), `pde/boundary_elements/plane` and `linear_algebra/null_space` (both C++ compiled into its `compiled_kernels` module) |
| `networks/woven_carbon_composite_damage_network` | `event_driven` (the tensile march); its own `network_equilibrium.py`, of which `nonlinear.network_equilibrium` is a generic copy; `StiffOdeIntegration`, `MapIteration` and `GillespieDirect` for its verification networks |
| `continua/polycrystal_plasticity` | the vendored SNLS dogleg in the model (`nonlinear_solver_library/`); `nonlinear.material_point_update` is the Python specification of SNLS's hybrid solver |
| `microstructure/mean_field_dislocation_density` | its own C++ CVODE solvers (`creep_solver.cpp`, `viscoplasticity_solver.cpp`); `StiffOdeIntegration` for the declared network |
| `networks/polycrystal_boundary_network_vertex_dynamics` | `deterministic/event_driven/vertex_march` (C++ compiled into `vertex_dynamics_kernels`) |
| `continua/polycrystal_stochastic_lattice_dynamics` | `stochastic/monte_carlo/lattice_march` (C++ compiled into `lattice_dynamics_kernels`) |
| `transport/z_pinch_heat_flux_model` | its own C++ SUNDIALS solvers (`zpinch_solver`, `zpinch1d_solver`) |

The zirconium, z-pinch and material-point CVODE drivers are to move onto the shared driver later; their locks are bit for bit. `stochastic.hybrid`, `ode.rosenbrock` and `map_iteration` have no model user beyond the engine's own formulations and tests.

## The engine shims

The engine `graph_state_dynamics/` stays identical in ENNDS and AIMMS (Engine synchronization), so the old module paths remain as alias shims: `aimms.engine.solver.stiff_ode_integration`, `stochastic_simulation`, `hybrid_partition`, `map_iteration`, `operator_split_march`, `event_driven_march`, `continuum_solvers`, `mesh_generation` and `compiled_solver_bridge` are the moved modules themselves (same objects, not copies). The engine resolves its solver names lazily (PEP 562), so a `solvers.*` module may be imported before or after the engine; `validation/tests/solvers/registry/test_solver_import_order.py` checks this in fresh processes.

| ENNDS class (importable from `aimms.engine`) | AIMMS package | Registry name |
|---|---|---|
| `StiffOdeIntegration` | `solvers/deterministic/ode/bdf/` | `ode.bdf` |
| Rosenbrock pair of the hybrid flow | `solvers/deterministic/ode/rosenbrock/` | `ode.rosenbrock` |
| `GillespieDirect` | `solvers/stochastic/gillespie/` | `stochastic.gillespie` |
| `TauLeaping` | `solvers/stochastic/tau_leaping/` | `stochastic.tau_leaping` |
| `HybridEventSimulation`, `PartitionCriteria`, `ContinuumIndexPartition` | `solvers/stochastic/hybrid/` | `stochastic.hybrid` |
| `EventSimulation`, `EnsembleRecord` | `solvers/stochastic/common/` | (base classes) |
| `MapIteration` | `solvers/deterministic/map_iteration/` | `map_iteration` |
| `OperatorSplitMarch` | `solvers/deterministic/operator_split/` | `operator_split` |
| `QuasiSteadyField`, `TwoLevelPreconditioner` | `solvers/deterministic/nonlinear/quasi_steady/` | `nonlinear.quasi_steady` |
| `EventDrivenMarch`, `AdaptiveHeun` | `solvers/deterministic/event_driven/` | `event_driven` |
| finite and boundary elements | `solvers/deterministic/pde/{finite_elements,boundary_elements[/plane]}/` | `pde.*` |

## Named options

Options are named strings, never integers.

| Solver | Option | Values |
|---|---|---|
| `StiffOdeIntegration` | `jacobian` | `"automatic"`: analytic when the system provides it, otherwise finite differences; `"analytic"`: the system's exact Jacobian (raises `ValueError` when there is none); `"finite_difference"`: column-grouped differences over the system's sparsity pattern. `ode.bdf` also takes `"forward_mode"` (automatic differentiation) |
| `StiffOdeIntegration` | `backend` | `"scipy_bdf"` only |
| `ode.cvode` | `linear_solver`, `preconditioner`, `jacobian` | `"dense"`, `"band"`, `"gmres"`, `"klu"`; `"jacobi"`, `"woodbury"`; `"automatic"`, `"finite_difference"`, `"kernel"` |
| `TauLeaping` | `leap` | `"binomial"`, `"poisson"` |
| `HybridEventSimulation` | `deterministic_rate` | `"mean_field"`: Ω K φ(X/Ω), so threshold 0 is MF–DET exactly; `"propensity"`: the jump propensity, falling factorials included |
| `HybridEventSimulation` | `integrator` | `"explicit_runge_kutta"` (default): Dormand–Prince 5(4); `"rosenbrock"`: Shampine–Reichelt, for stiff deterministic sets |
| `HybridEventSimulation` | `deterministic_noise` | `"none"` (default); `"langevin"`: the chemical Langevin flow by Euler–Maruyama with `noise_step` |
| `GillespieDirect` | `time_dependence` | `"held"` (default): a time-dependent kernel is held at its value at the last event; `"integrated"`: exact, the waiting time from the integral of the propensity along time |
| `StochasticJumpProcess` (formulation) | `kernel_evaluation` | `"vectorized"` (default): time-dependent kernels for all rows in one call, after a bit-for-bit probe; `"per_row"` |
| `ContinuumIndexPartition` (formulation) | `family`, `boundary`, `cell_width` | discrete states up to `boundary` on the index axis of `family`, Fokker–Planck cells above; solved by `StiffOdeIntegration` |
| `PartitionCriteria` | criteria (keys) | `"population"`, `"propensity"`; `fixed` treatments `"deterministic"`, `"stochastic"` |
| `QuasiSteadyField` | `start` | `"diffusion_only"`, `"given"` |
| `QuasiSteadyField` | `error_measure` | `"field_norm"` only |
| `QuasiSteadyField` | `linear_solver` | `"direct"`: sparse factorization, for small meshes; `"two_level_gmres"`: GMRES with the two-level preconditioner, for production meshes |
| `NullSpaceSolver` | `method` | `"null_space"` (LSMR), `"null_space_lapack"` |

An unknown value raises `ValueError` (or `SettingsError` on the contract) when the solver is constructed or configured.

## Example

```python
from aimms.engine import (GillespieDirect, GraphStateNetwork, Parameter, ParameterTable, RateKernel,
                                  Simulation, StateFamily, StiffOdeIntegration, StochasticJumpProcess, Transition)

network = GraphStateNetwork("decay", ParameterTable([Parameter("k", 0.5, "s^-1")]))
A = network.add_family(StateFamily("A", unit="m^-3"))
network.add_transition(Transition("outflow", [A], [], RateKernel.constant("k", unit="s^-1")))

deterministic = Simulation(network, solver=StiffOdeIntegration(rtol=1e-10, atol=1e-14))
record = deterministic.run(end_time=4.0, initial={"A": 1.0}, n_points=5)
record.manifest["solver"]
# {'class': 'StiffOdeIntegration', 'backend': 'scipy_bdf', 'method': 'BDF', 'rtol': 1e-10, 'atol': 1e-14,
#  'jacobian': 'automatic', 'max_step': None}
record.manifest["solver_statistics"]["jacobian"]        # 'analytic'

stochastic = Simulation(network, StochasticJumpProcess(system_size=200.0), GillespieDirect(seed=1))
trajectory = stochastic.run(end_time=4.0, initial={"A": 1.0}, n_points=5)
trajectory.manifest["solver"]                           # {'class': 'GillespieDirect', 'method': 'Gillespie direct', 'seed': 1}
```

The same classes are importable from their AIMMS homes (`from aimms.methods.time_integration.bdf import StiffOdeIntegration`), which is how a material model imports them.

## Notes on each solver

**StiffOdeIntegration (`ode.bdf`).** Variable-order backward differentiation through SciPy. `atol` is a scalar or one value per unknown. The output times must be strictly increasing, with at least two values. The statistics are `rhs_evaluations`, `jacobian_evaluations`, `lu_decompositions` and which Jacobian was used. CVODE is not a backend of this class; it is the separate solver `ode.cvode`. Details: [Stiff integration](Stiff-Integration.md), [Jacobians](Jacobians.md).

**CvodeSolver (`ode.cvode`).** The C++ driver on the contract, for a formulation that carries a compiled kernel (`compiled_kernel = CompiledOdeKernel(library, symbol)`). The runner library is built once with `solvers.deterministic.ode.cvode.build_runner()`. Details: [Stiff integration](Stiff-Integration.md), [Writing a compiled kernel](Writing-a-Compiled-Kernel.md).

**GillespieDirect.** Exact, and vectorized over the trajectories of an ensemble. By default, kernels that vary within an output interval are held at their value at the last event; `time_dependence="integrated"` makes it exact for them too. Details: [Stochastic simulation](Stochastic-Simulation.md).

**TauLeaping.** `tau` (a number or a function of time) takes precedence over `epsilon`. A leap that would make a population negative is halved and retried, at most `max_halvings` times, then `RuntimeError`. Judge an ensemble against `expected_path`, and that path against the mean field.

**HybridEventSimulation.** Threshold 0 gives the mean field, an infinite threshold `GillespieDirect` sample path by sample path. Use `integrator="rosenbrock"` for a stiff deterministic set, and `deterministic_noise="langevin"` to keep its fluctuations. Details: [Hybrid execution](Hybrid-Execution.md).

**MapIteration.** The output times must be consecutive steps of the formulation's `step`. `step_hook(n, t, y, system)` returns parameter overrides for step n.

**QuasiSteadyField.** Returns a `QuasiSteadyResult`; when the iteration cap is reached, the best iterate is returned with `converged=False`. The two-level preconditioner needs every node wholly free or wholly fixed. Details: [Nonlinear and linear solvers](Nonlinear-and-Linear-Solvers.md).

**OperatorSplitMarch.** First order in the substep (Lie). Strang splitting is not offered: a `scheme` setting is refused. `march(..., counter=...)` resumes a march with the same cadence of fast steps. Details: [Operator splitting](Operator-Splitting.md).

**EventDrivenMarch.** Sequences flow steps and graph rewrites one event step at a time. Details: [Event-driven march](Event-Driven-March.md).

## Building the C++ solvers

- `python -m aimms.platform.compiled_solver_bridge status` shows where SUNDIALS, MFEM and Kokkos are found; `build-library <name>` builds one into the per-user cache; `build <module:attribute>` builds a `CompiledProgram`. Library versions, URLs and SHA-256 come only from `backend/libraries/manifest.yaml` ([Third-party libraries](Third-Party-Libraries.md)).
- `solvers/CMakeLists.txt` (added by the root `CMakeLists.txt`) defines `aimms::solver_contract` and adds `deterministic/ode/cvode` (`AIMMS_BUILD_CVODE`), `deterministic/pde/finite_elements` (`AIMMS_BUILD_MFEM`), `deterministic/pde/boundary_elements` (`AIMMS_BUILD_BEM`), and `stochastic/gillespie` and `stochastic/tau_leaping` (`AIMMS_BUILD_STOCHASTIC`). It configures with every option OFF, as CI does.
- Each Python package that wraps C++ builds its own module on first use (`build()` in `pde/finite_elements` and `pde/boundary_elements`, `CompiledGillespieSolver.module()`, `build_runner()`), through the bridge into the per-user cache or a `build/` folder beside the package.

## Tested by

- `validation/tests/solvers/registry/`: the contract in Python and C++, the registry API, the import order, the generalized bridge.
- `validation/tests/solvers/deterministic/`, `stochastic/`, `linear_algebra/`: each solver on the contract against its legacy class (bit for bit) and its locked references; the old and new module paths are the same objects.
- The inherited engine tests (`test_benchmarks.py`, `test_stochastic_jump_process.py`, `test_hybrid_partition.py`, `test_discrete_time_map.py`, `test_reaction_diffusion_equations.py`, `test_event_driven_march.py`, ...) run unchanged against the moved modules.

## Read more

- Code: `solvers/README.md`, `solvers/contract.py`, `solvers/registry.py`, the README and `PLAN.md` of every solver folder.
- Plan: `docs/AIMMS_Architecture/AIMMS_Development_Plan.tex`, section "The solver library".
- Benchmarks: `validation/benchmarks/`
- Wiki: [Mean-field formulation](Mean-Field-Formulation.md), [Stochastic formulation](Stochastic-Formulation.md), [Discrete-time formulation](Discrete-Time-Formulation.md), [Spatial formulation](Spatial-Formulation.md), [Compiled kernels](Compiled-Kernels.md), [Stiff integration](Stiff-Integration.md), [Jacobians](Jacobians.md), [Stochastic simulation](Stochastic-Simulation.md), [Hybrid execution](Hybrid-Execution.md), [Finite elements](Finite-Elements.md), [Boundary elements](Boundary-Elements.md), [Nonlinear and linear solvers](Nonlinear-and-Linear-Solvers.md), [Operator splitting](Operator-Splitting.md), [Event-driven march](Event-Driven-March.md), [Geometry](Geometry.md), [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md)
