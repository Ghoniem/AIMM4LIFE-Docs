# Architecture

> **Since 2.0.9 (AIMMS 2, stage R8, the plan's `sec:migration-r8-built`)** the finite-element core is `aimms/methods/finite_elements/core/` (C++ on MFEM 4.8, option `AIMMS_BUILD_FINITE_ELEMENT_CORE`, module `finite_element_core_kernels`), and the eight MFEM solvers live beside it in `aimms/methods/finite_elements/`: `elasticity_and_diffusion` (the former `solvers/deterministic/pde/finite_elements`), `elastoplastic` (with `continuum_solid/`), `thermo_viscoplastic`, `heat_conduction` (with the coupled graph and the receding-surface kernel), `stokes_flow`, `dissolution_phase_field`, `layered_shell` and `allen_cahn` (the MFEM march of `phase_field`). The build bridge is `aimms/platform/compiled_solver_bridge/` (`python -m aimms.platform.compiled_solver_bridge build-library <name>`). The old `solvers.*` paths named on this page, `python -m aimms.platform.compiled_solver_bridge ...` among them, are shims through 2.0.x (the same objects; forwarding headers at the old C++ paths); new code names the new paths. See Version 2.0.9.

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

The specification is the development plan, `docs/AIMMS_Architecture/AIMMS_Development_Plan.tex`. The inherited engine is specified in `docs/ENNDS Architecture/GSD_Strategy_Architecture_and_Integration.tex`. This page gives the tiers, the modules and the rules that connect them; [AIMMS layers](AIMMS-Layers.md) lists the content of each directory.

## Three tiers

| Tier | Location | Contents |
|---|---|---|
| 1: engine (field-neutral) | `aimms/engine/` (`aimms.engine`; `graph_state_dynamics` is its shim since 1.0.0) | declare, formulate, observe; the old solver modules as alias shims |
| 2: class vocabulary | `material_models/<class>/vocabulary/` | what a state and a transition mean in one material class; code that two models of the class share |
| 3: model | `material_models/<class>/[<group>/]<model>/[<material>/]` | one system, one model, one publication |

Before AIMMS 0.2.0, tiers 2 and 3 were the ENNDS directories `application_fields/<field>/vocabulary/` and `application_fields/<field>/<application>/`; phase 2 moved every application to its material class (see [Material models](Material-Models.md)). `application_fields/` is retired.

Around the tiers sit the modules AIMMS added: the solver library (`solvers/`), the geometry (`geometry/`), the interfaces (`interfaces/`), the model builder (`model_builder/`, with the user package `aimms/`), the AI interface (`ai_interface/`, planned for 1.0.0), the backend (`backend/`) and the validation (`validation/`).

## Dependencies

Dependencies point toward the engine only. An arrow reads "imports".

```mermaid
flowchart TD
    AI["ai_interface/ (phase 6, planned)"] --> MB
    MB["model_builder/ and aimms/"] --> IA
    MB --> MM
    MB --> G
    IA["interfaces/internal/ adapters, participants, schedule"] --> MM
    IA --> IS
    MM["material_models: the models"] --> V["material_models: each class's vocabulary/"]
    MM --> IS["interfaces/internal/ material_state, payload_io, schemas"]
    MM --> S["solvers/"]
    MM --> G["geometry/"]
    V --> E
    S --> E["aimms/engine/ (engine)"]
    S --> G
    E --> G
    MM --> E
    MM --> B["backend/ (libraries manifest, user_projects)"]
    S --> B
```

| Rule | Where it is enforced |
|---|---|
| The engine imports no material class and no benchmark; it never says cluster, defect, host, person or price. | `validation/tests/test_tier_rules.py` |
| Models never import one another; they exchange data through `interfaces/` (ports, adapters, `MaterialState`). | `test_material_models_do_not_import_one_another` in `validation/tests/test_tier_rules.py` |
| Models import `solvers.*` and `geometry.*`, never the engine shims (`aimms.engine.solver.*`). | `validation/tests/solvers/test_models_import_the_solver_layout.py` |
| `interfaces/internal/material_state.py`, `payload_io.py` and `schemas/` import no model, so a model may publish through them; adapters, participants and the schedule sit above the models. | `interfaces/internal/README.md`; `validation/tests/interfaces/` |
| Nothing below the model builder imports it. | `validation/tests/model_builder/test_model_builder_layer.py` |
| `geometry/` imports neither the engine, the solvers nor a model at import time; the engine imports `geometry.mesh` and `geometry.representations`. | `geometry/README.md`; `validation/tests/geometry/` |
| `solvers.contract` and `solvers.registry` import nothing from the engine; the engine resolves its solver names lazily (PEP 562). | `validation/tests/solvers/registry/` |

**Promotion rule.** Code lives in the model that first needs it and moves to the engine or to `solvers/` when a second model needs it. A within-class import of a shared operator is allowed when the plan says so.

## Five choices make a simulation

> Declare once, formulate and solve afterward.

1. **The network**: states, transitions, rate kernels, conservation laws, observables (the engine's `network/`).
2. **The representation**, with the geometry it lives on: what is retained about the system (mean field, spatial field, probability, particles), and the mesh or cell of `geometry/`.
3. **The dynamics**: deterministic, stochastic or hybrid (the engine's `formulation/`).
4. **The solver**: a method of `solvers/`, chosen by name or capability through `solvers/registry.py`.
5. **The coupling**: which models feed this one and which it feeds, declared through `ports.yaml` and connected in `interfaces/internal/`.

## The engine

| Package | Role | Main objects |
|---|---|---|
| `network/` | declare | `GraphStateNetwork`, `StateFamily`, `Transition`, `TransitionFamily`, `RateKernel`, `RateLaw`, `ConservationLaw`, `AuxiliaryVariable`, `ParameterTable` |
| `formulation/` | formulate | `MeanFieldRateEquations`, `StochasticJumpProcess`, `DiscreteTimeMap`, `ReactionDiffusionEquations` |
| `solver/` | alias shims since 0.3.0 | the ENNDS names (`StiffOdeIntegration`, `GillespieDirect`, `TauLeaping`, `MapIteration`, `QuasiSteadyField`, `OperatorSplitMarch`, ...) resolve to the modules in `solvers/` |
| `observation/` | observe | `RunRecord`, `SimulationOutput`, conservation residuals, observables ([Observation and provenance](Observation-and-Provenance.md)) |
| `simulation.py` | all four in one call | `Simulation` |

The four kinds of transition:

| Kind | Form | Example |
|---|---|---|
| inflow | ∅ → v | a source |
| conversion | v → … | a state changing into another |
| interaction | v + w → … | two states reacting |
| outflow | v → ∅ | a loss |

The **rate kernel** is a coefficient. The **rate law** says how the flux depends on the state; mass action is the default. They are separate, so a kernel can be reused under a different law.

**Mean field (MF-DET).** The engine assembles `dy/dt = S @ J`, with S the stoichiometric matrix and J the fluxes. Each conservation law adds an accumulator that collects the net inflow and outflow, so its residual is at round-off.

**Stochastic (PR-STOCH).** `StochasticJumpProcess(system_size=Ω)` compiles the same network into jump channels. Values are densities X/Ω; `record.counts()` gives counts.

**Spatial (SP-DET).** Ten-node tetrahedra (the mesh in `geometry/mesh/`, the space in `solvers/deterministic/pde/quadratic_tetrahedra/`), reaction–diffusion equations whose reaction comes from a network or a callable, a Newton quasi-steady solver with a two-level GMRES preconditioner, and an operator-split march.

| Label | Retained information | Status |
|---|---|---|
| MF-DET | mean populations c_i(t) | implemented |
| SP-DET | fields c_i(x, t) on a finite-element mesh | implemented |
| PR-STOCH | the distribution P(N, t), sampled as trajectories | implemented |
| SP-STOCH | the same, with transport events between cells | planned |
| PT-DET | each entity with its geometry | in models (discrete DD, the vertex model, the woven composite); planned in the engine |
| HYB | a partition of the above | deterministic–stochastic, and discrete–continuum along an index axis ([Hybrid execution](Hybrid-Execution.md)) |

The engine is kept identical with ENNDS; its version is `4.0.0+aimms.1` (see Engine synchronization).

## Solvers are C++

New solver work is C++ only; Python prepares inputs, drives runs, reads output, makes figures and reports, and tests. The Python BDF, Gillespie and tau-leaping implementations (and the other Python solvers inherited from ENNDS) are executable specifications and locked references, not production solvers. Every solver implements one contract (`solvers/contract.py`, C++ `solvers/include/aimms/solver_contract.hpp`) and is found through `solvers/registry.py`. Compiled solvers are built with CMake through the compiled-solver bridge (`solvers/compiled_solver_bridge/`) into a per-user cache; the top-level `CMakeLists.txt` has one `AIMMS_BUILD_*` option per component. See [Solvers](Solvers.md) and [Compiled kernels](Compiled-Kernels.md).

Third-party libraries are described once in `backend/libraries/` (`manifest.yaml`, `FindOrFetch.cmake`, `licenses/`); every `CMakeLists.txt` uses `aimms_find_or_fetch`. Visualization is headless Python post-processing; nothing graphical is linked into C++. See [Third-party libraries](Third-Party-Libraries.md).

## Where runs go

Runs, studies and projects write to the user's projects folder (`AIMMS_PROJECTS`, default `~/AIMMS_projects`; `backend/user_projects.py`), never into the repository: `<projects>/<project>/runs/...` for a model-builder project, `<projects>/scratch/<model>/runs/...` for a run outside a project. Every run directory carries `provenance.json` and `provenance.md`. Only reference runs (`simulations/reference_output/`) and locked references are tracked. See [Running a simulation](Running-a-Simulation.md).

## Migration rules

Most models were migrated from an existing code, first into ENNDS and then into AIMMS.

- **Physics does not change.** No kernel, parameter or stoichiometric coefficient is altered in a move.
- **Move, then rename, then refactor,** as three separate commits, with the regression tests run between them.
- **Source repositories are frozen, not edited.** The frozen commits are recorded in `docs/development_plans/applications/APPLICATIONS.md`, and their outputs are locked as references in `validation/tests/<class>/<model>/reference/`.
- Every migration is held to its locked reference: to round-off where the arithmetic is the same, to the digits of the record where it is not.

See [Migrating an existing code](Migrating-an-Existing-Code.md) and Locked references.

## Naming

Full lower-case words with underscores. No `utils`, `misc`, `common` or `_code`. No version or step numbers in names. Options are named strings, never integers. Abbreviations only from the [Glossary](Glossary.md). See Naming rules.
