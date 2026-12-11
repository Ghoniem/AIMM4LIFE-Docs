# AIMMS layers

AIMMS 0.1.0 put the layers of the development plan in place around the inherited ENNDS engine; 0.2.0 moved the inherited applications from `application_fields/` into `material_models/`; 0.3.0 collected the solvers in `solvers/`, the shared geometry in `geometry/` and the library recipes in `backend/libraries/`; 0.3.1 and 0.4.7 added the model builder; 0.4.0 the internal interfaces. The external interfaces (phase 5) and the AI interface (phase 6) are still skeletons: each module directory has a `README.md` and a `PLAN.md` that give the phase in which its content arrives, its ENNDS sources, and its acceptance test against a locked reference.

| Layer | Directory | Content | Status |
|---|---|---|---|
| AI interface | `ai_interface/` (`orchestrator/`, `providers/`, `tools/`, `schemas/`, `prompts/`, `validation_gates/`) | LLM orchestrator (`aimms-ask`), typed tool manifest, providers and replay, model-card schema and store (`<projects>/cards/`), validation gates, the 1.0.0 demonstration | done: 0.5.22, 0.5.23, 0.5.25, 1.0.0 ([AI interface](AI-Interface.md)) |
| Model builder | `model_builder/` (`document/`, `physics/`, `compile/`, `api/`, `results/`, `widgets/`, `examples/`, `schemas/`, `tools/`, `projects.py`), `aimms/` | `.aimms` model documents, the `physics.yaml` contract of each model, resolve → check → compile → run, the `aimms.builder.Model` API, the `aimms` command, coupled studies, geometry and conditions, results, the notebook panel, the model server (MCP, HTTP, WebSocket), the GUI | MB-1 in 0.3.1, MB-2 in 0.4.7, MB-3 in 0.5.10 and 0.5.12, MB-4 in 0.5.18 to 0.5.21 ([Model builder](Model-Builder.md)) |
| Internal interfaces | `interfaces/internal/` (`material_state.py`, `ports.py`, `schedule.py`, `payload_io.py`, `participants.py`, `adapters/`, `schemas/`, `include/aimms/`, `buffers/`) | `MaterialState` per region, typed ports, connections with their run mode, adapters, the coupling schedule and its replay, the C++ view of a snapshot | done in 0.4.0 ([Internal interfaces](Internal-Interfaces.md)) |
| External interfaces | `interfaces/external/` (`c_abi/`, `abaqus/`, `comsol/`, `ansys/`, `moose/`, `fmi/`, `tabulated/`, `granta/`, `python/`) | C ABI with UMAT/VUMAT, COMSOL External Material, USERMAT, MOOSE, FMI, tabulated and surrogate export | done in 0.5.0 (the C ABI, COMSOL live, the tabulated law), the UMAT from a card in 0.5.25 ([External interfaces](External-Interfaces.md)); ANSYS, MOOSE, FMI open; the fusion materials database's exports of fit records (Granta MI Pro template, a Python module, a COMSOL material library XML) are in place ([External interfaces](External-Interfaces.md)) |
| Material models | `material_models/` | twelve material classes; the eight with content have a `vocabulary/` (tier 2) beside their models (tier 3) | port done in 0.2.0; new classes in phase 7 ([Material models](Material-Models.md)) |
| Solvers | `solvers/` (`contract.py`, `registry.py`, `include/aimms/`, `deterministic/{ode,pde,nonlinear,map_iteration,operator_split,event_driven}`, `stochastic/{common,gillespie,tau_leaping,hybrid,monte_carlo}`, `linear_algebra/`, `compiled_solver_bridge/`) | every solver by method, behind one registry, one contract (Python and C++) and the ODE kernel C ABI | done in 0.3.0 ([Solvers](Solvers.md)) |
| Geometry | `geometry/` (`mesh/` with `generation/` and `library/`, `io/`, `fields/`, `representations/`, `generators/`, `cad/`, `registry.py`) | the `Mesh` and `Field` objects, mesh and field I/O (Gmsh, VTK, VTU, VTI, VTKHDF, MFEM, ABAQUS, COMSOL, STL, MoDELib), representations, a Voronoi generator, CAD through Gmsh OCC | done in 0.3.0 ([Geometry](Geometry.md)) |
| Engine | `aimms/engine/` (`aimms.engine` since 1.0.0; `graph_state_dynamics` is its shim): `network/`, `formulation/`, `solver/` shims, `observation/`, `graph_conservation/` (the graph conservation core, header-only C++, since 1.0.35), `simulation.py` | the ENNDS engine: declare, formulate, observe; version `4.0.0+aimms.4` | inherited (phase 0) ([Architecture](Architecture.md)) |
| Backend | `backend/` (`libraries/`, `tools/`, `user_projects.py`, `cmake/`, `bindings/`, `kokkos/`, `containers/`, `ci/`) | the third-party library manifest and `FindOrFetch.cmake`, the engine synchronization tool, the user's projects folder | phase 1, phase 3 ([Third-party libraries](Third-Party-Libraries.md)) |
| Validation | `validation/` (`benchmarks/`, `tests/`, `validation_test_results/`) | engine benchmarks with analytic answers, the tests and locked references of every model, the validation reports | inherited, extended in every release ([Validation and reports](Validation-and-Reports.md)) |

## Material classes

```
material_models/
├── radiation_damage/             mean_field_cluster_dynamics/{eurofer97, zirconium},
│                                 spatially_resolved_cluster_dynamics
├── dislocation_dynamics/         discrete_DD, continuum_DD
├── mechanical_properties/        mean_field_dislocation_density, polycrystal_plasticity
├── polycrystal_grain_dynamics/   polycrystal_boundary_network_vertex_dynamics,
│                                 polycrystal_stochastic_lattice_dynamics,
│                                 tungsten_recrystallization_vertex_dynamics
├── fracture/                     brittle_fracture, ductile_fracture
├── woven_textiles/               woven_carbon_composite_damage_network
├── plasma_material_interaction/  heat_flux/z_pinch_heat_flux_model
├── database/                     fusion_materials
├── porous_materials/             planned (phase 7)
├── aggregate_materials/          planned (phase 7)
└── printed_materials/            planned (phase 7)
```

By the author's decisions, the z-pinch heat-flux model sits in `plasma_material_interaction/heat_flux/`, and the tungsten recrystallization vertex dynamics in `polycrystal_grain_dynamics/` (revised 2026-10-16), with the grain-growth models. `continuum_DD`, `ductile_fracture` and `tungsten_recrystallization_vertex_dynamics` are planned models (a `README.md`, a `PLAN.md` and a `ports.yaml`).

## A model directory

Each model keeps the ENNDS internal layout: `model/` (the declaration, the physics kernels and, where there is one, the C++ kernel with its `CMakeLists.txt` and the driver `simulation_driver.py`), `parameters/`, `data/`, `studies/`, `postprocessing/`, `simulations/run_simulation.ipynb` and `simulations/reference_output/`. New in AIMMS:

| File | Since | Content |
|---|---|---|
| `ports.yaml` | 0.2.0 (typed in 0.4.0) | the model's typed inputs and outputs, validated by `interfaces/internal/schemas/port.json` |
| `model_card.yaml` | 0.2.0 | the model's identity, for the AI interface |
| `physics.yaml` | 0.3.1 | the model-builder contract: every driver option with its default, choices and unit; component kinds, study types, presets, observables |
| `examples/smoke.aimms`, `examples/reference.aimms` | 0.3.1 | the driver's presets as model documents |

The seventeen models with a driver have `physics.yaml` and `examples/`: EUROFER 97 cluster dynamics, zircaloy spatial cluster dynamics (which superseded the zirconium spatial model, retired in 1.0.56), discrete DD, the dislocation-density material point, polycrystal plasticity, the vertex, stochastic lattice, phase-field, recrystallization and tungsten recrystallization grain models, brittle fracture, the woven composite, the printed lattice, the grain-edge foam, binary collision cascades, the packed-particle aggregate model (its driver since 0.5.13), and the z-pinch heat-flux model.

## The rules

Dependencies point toward the engine only: models depend on the solvers, the geometry, the internal-interface state and the engine, and the engine depends on none of them. Models never import one another; they couple through ports. A simulation is five choices: the network, the representation, the dynamics, the solver and the coupling. The Python BDF, Gillespie and tau-leaping codes are executable specifications and locked references; the production solvers are C++. See [Architecture](Architecture.md).

`validation/tests/test_skeleton.py` checks that every layer and every class is present, that every model has its `ports.yaml`, that every ported model has a `model_card.yaml` and the common layout, that every vocabulary exists, that the ENNDS layout (`application_fields/`) is retired, and that the geometry submodules exist.
