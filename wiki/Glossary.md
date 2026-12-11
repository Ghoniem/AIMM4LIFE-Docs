# Glossary

## Abbreviations

These are the only abbreviations used in names (naming rule N8; see Naming rules).

| Abbreviation | Meaning |
|---|---|
| ENNDS | Evolutionary Neural Network Dynamics of States: the framework and repository AIMMS was created from |
| AIMMS | AI-assisted Material Models |
| GSN | Graph State Network: the declared network |
| MF | mean field |
| SP | spatial |
| PR | probability-resolved |
| PT | particle-resolved (each entity with its geometry) |
| DET | deterministic |
| STOCH | stochastic |
| HYB | hybrid |
| CD | cluster dynamics |
| SRCD | spatially resolved cluster dynamics |
| SCD | stochastic cluster dynamics |
| RAG | Reaction Admissibility Graph: the vocabulary of the radiation-damage class |
| DD | dislocation dynamics (`discrete_DD`, `continuum_DD`) |
| AIMMS-DD | the discrete dislocation dynamics code of AIMMS (`material_models/microstructure/discrete_DD/`); called ENNDS-DD in ENNDS, from which it came (10.14.4, release 0.4.3) |
| UMAT | the ABAQUS user material subroutine (VUMAT: its explicit form) |
| ABI | application binary interface |
| FMI | Functional Mock-up Interface |

## Engine terms

| Term | Meaning |
|---|---|
| state | a vertex of the network: something that has a population |
| state family | states that differ only by an index along one or more axes |
| transition | a hyperedge {reactants} → {products}: inflow, conversion, interaction or outflow |
| transition family | one declaration for many transitions, with index arrays |
| rate kernel | the coefficient of a transition |
| rate law | how the flux depends on the state; mass action by default |
| modifier | a state a rate law reads but the transition does not consume |
| conservation law | a weighted sum of populations that conversions and interactions keep |
| accumulator | the extra unknown of a conservation law that collects inflow and outflow, so the residual is at round-off |
| conservation residual | w·c(t) − w·c(0) − (A_w(t) − A_w(0)); shipped with any change to a rate kernel or to stoichiometry |
| auxiliary variable | an unknown that is not a population, with its own rate |
| formulation | the mathematical form of the declared network (MF-DET, SP-DET, PR-STOCH, PT-DET, HYB) |
| system size Ω | the factor that converts a population unit to a count, X = Ω c |
| run record | a trajectory with its manifest and provenance (`RunRecord`) |

## Architecture terms

| Term | Meaning |
|---|---|
| tier | engine (`aimms/engine/`), class vocabulary (`material_models/<class>/vocabulary/`) or model (`material_models/<class>/<model>/`) |
| material class | a directory of `material_models/` (twelve: eight with content, four planned) holding one vocabulary and its models |
| material model | one system, one model, one publication: `material_models/<class>/[<group>/]<model>/[<material>/]` |
| vocabulary | what a state and a transition mean in one material class, and the code two of its models share |
| promotion rule | code lives in the model that first needs it and moves to the engine or to `solvers/` when a second model needs it |
| shim | an engine module under its ENNDS name (`aimms.engine.solver.*`) that resolves to its new home in `solvers/` or `geometry/` |
| solver contract | the one interface of every solver: `configure → bind → step` or `advance` `→ state, statistics` (`solvers/contract.py`, `solver_contract.hpp`) |
| solver registry | `solvers/registry.py`: a solver found by name (`ode.bdf`, `stochastic.gillespie.compiled`, ...) or by capability |
| executable specification | a Python solver or kernel that defines the algorithm and carries the locked reference; the C++ production code is tested against it |
| compiled-solver bridge | `solvers/compiled_solver_bridge/`: finds or builds the libraries, configures and builds a C++ program with CMake, and starts it once |
| engine tree hash | the SHA-256 that identifies the content of the engine tree (`aimms/engine/` in AIMMS, `graph_state_dynamics/` in ENNDS), recorded in the engine-sync log |

## Interface and model-builder terms

| Term | Meaning |
|---|---|
| `MaterialState` | one per region: named, typed, unit-carrying columns that a producer writes and a consumer reads in place, published as immutable, versioned snapshots |
| port | a model's typed input or output, declared in `ports.yaml`; it names a payload (`payload: <name>/<version>`) |
| payload | the columns and units a port carries (`size_distribution/1`, `discrete_loops/1`, `forest_hardening/1`, `hardening_parameters/1`); a change of columns or units is a new version |
| connection | an output port bound to an input port, with its adapter and its run mode |
| adapter | the code of a coupling where its physics assumptions are written, with a reference and a test (`interfaces/internal/adapters/`) |
| run mode | per connection: synchronous (`staggered`, or `iterated` to a tolerance) or asynchronous (within `max_lag`); an asynchronous run records every read and replays synchronously, bit for bit |
| model document | a `.aimms` file (YAML): parameters, components, physics, couplings, studies, results; with a hash and a journal of every edit |
| `physics.yaml` | a model's contract for the model builder: every driver option with its default, choices and unit; component kinds, study types, presets, observables |
| `model_card.yaml` | a model's identity for the AI interface |
| driver | `model/simulation_driver.py` of a model: `build`, `describe`, `configure`, `create_output`, `run`, `gather` |
| preset | a named configuration of a driver (`"reference"`, `"smoke"`, ...) |
| project | `<projects>/<project>/`: a model document with its inputs, runs and documents, on the user's side |
| projects folder | `AIMMS_PROJECTS`, or `~/AIMMS_projects`; also holds `scratch/<model>/runs/` for runs outside a project |
| provenance | what a run records about its settings, inputs, code and machine (`provenance.json`, `provenance.md`) |

## Validation terms

| Term | Meaning |
|---|---|
| frozen source | the commit of the code a model was migrated from |
| locked reference | outputs of the frozen source or of a validated run, kept with a manifest in `validation/tests/<class>/<model>/reference/` for the tests |
| reference output | one finished run of a model, tracked in `simulations/reference_output/` |
| benchmark | an engine test problem with an analytic answer (`validation/benchmarks/`) |

## Names kept from ENNDS

The engine was called Graph State Dynamics (GSD) in ENNDS through version 2.4.1. Its package is `graph_state_dynamics`, inherited settings keep the `GSD_` prefix, and the earlier library cache `~/.gsd/libraries` is still read. AIMMS's own settings use `AIMMS_`, its environment is `.venv/`, and its library cache is `~/.aimms/libraries`.
