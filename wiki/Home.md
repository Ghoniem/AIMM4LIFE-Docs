<p align="center"><img src="https://raw.githubusercontent.com/Ghoniem/AIMM4LIFE-Docs/main/media/docs/wiki/images/aimms_logo.png" alt="AIMMS logo" width="220"></p>

# AIMM4LIFE: AI-assisted Material Models for product LIFE prediction

<table><tr><td><a href="https://drive.google.com/drive/folders/1mHDQFAgjwGWFyT_T2TgZ0xOwhiPWDtEq?usp=drive_link"><strong>▶ Watch AIMM4LIFE™ simulation animations</strong></a></td><td><a href="https://drive.google.com/file/d/12RywmrYZhEqfu0iaFx_rjXsUj_9x-2yb/view?usp=drive_link" title="Manual"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f4da.png" width="48" height="48" align="middle" alt=""> <strong>Manual</strong></a></td><td><a href="https://drive.google.com/file/d/12u-5eS78tYpba2FdlKkKcsPEIG4IuL4c/view?usp=drive_link" title="Fragmentation of a compressed disk: the crack network grows from a population of flaws (the brittle fracture model)"><img src="https://raw.githubusercontent.com/Ghoniem/AIMM4LIFE-Docs/main/media/docs/wiki/images/compressed_disk_loop.webp" width="340" align="middle" alt="A compressed disk, its cracks growing"></a></td><td valign="middle"><details><summary><img src="https://raw.githubusercontent.com/Ghoniem/AIMM4LIFE-Docs/main/media/docs/wiki/images/material_model_descriptions.svg" width="56" align="middle" alt="Material Model Descriptions" title="Material Model Descriptions: open the tree of classes and models"> <strong>Material Model Descriptions</strong></summary><details><summary><b>Networks</b></summary><ul><li><a href="Material-Model-Descriptions#printed-lattices">Printed lattices</a></li><li><a href="Material-Model-Descriptions#metal-foams">Metal foams</a></li><li><a href="Material-Model-Descriptions#woven-composites">Woven composites</a></li><li><a href="Material-Model-Descriptions#pebble-and-particle-beds">Pebble and particle beds</a></li><li><a href="Material-Model-Descriptions#bioresorbable-stents">Bioresorbable stents</a></li><li><a href="Material-Model-Descriptions#grain-growth-by-boundary-networks">Grain growth by boundary networks</a></li><li><a href="Material-Model-Descriptions#tungsten-recrystallization">Tungsten recrystallization</a></li><li><a href="Material-Model-Descriptions#fracture-and-fragmentation">Fracture and fragmentation</a></li></ul></details><details><summary><b>Continua</b></summary><ul><li><a href="Material-Model-Descriptions#liquid-metal-cathode">Liquid-metal cathode</a></li><li><a href="Material-Model-Descriptions#fusion-blanket">Fusion blanket</a></li><li><a href="Material-Model-Descriptions#first-wall-creep-fatigue-life">First-wall creep-fatigue life</a></li><li><a href="Material-Model-Descriptions#hypersonic-leading-edge">Hypersonic leading edge</a></li><li><a href="Material-Model-Descriptions#pitting-corrosion-of-implants">Pitting corrosion of implants</a></li><li><a href="Material-Model-Descriptions#grain-growth-by-phase-field">Grain growth by phase field</a></li><li><a href="Material-Model-Descriptions#grain-growth-by-monte-carlo">Grain growth by Monte Carlo</a></li><li><a href="Material-Model-Descriptions#solidification">Solidification</a></li><li><a href="Material-Model-Descriptions#crystal-plasticity">Crystal plasticity</a></li></ul></details><details><summary><b>Kinetics and Thermodynamics</b></summary><ul><li><a href="Material-Model-Descriptions#hot-gas-corrosion">Hot-gas corrosion</a></li><li><a href="Material-Model-Descriptions#liquid-metal-corrosion">Liquid-metal corrosion</a></li><li><a href="Material-Model-Descriptions#stress-corrosion-cracking">Stress corrosion cracking</a></li><li><a href="Material-Model-Descriptions#oxide-scale-growth">Oxide scale growth</a></li><li><a href="Material-Model-Descriptions#zinc-transport-in-the-artery-wall">Zinc transport in the artery wall</a></li><li><a href="Material-Model-Descriptions#recrystallization-kinetics">Recrystallization kinetics</a></li><li><a href="Material-Model-Descriptions#phase-diagrams">Phase diagrams</a></li></ul></details><details><summary><b>Microstructure</b></summary><ul><li><a href="Material-Model-Descriptions#radiation-damage">Radiation damage</a></li><li><a href="Material-Model-Descriptions#radiation-damage-in-space">Radiation damage in space</a></li><li><a href="Material-Model-Descriptions#mechanical-properties">Mechanical properties</a></li><li><a href="Material-Model-Descriptions#zirconium-mechanical-properties">Zirconium mechanical properties</a></li><li><a href="Material-Model-Descriptions#dislocation-dynamics">Dislocation dynamics</a></li><li><a href="Material-Model-Descriptions#properties-from-material-reports">Properties from material reports</a></li></ul></details><details><summary><b>Transport</b></summary><ul><li><a href="Material-Model-Descriptions#plasma-heat-flux">Plasma heat flux</a></li><li><a href="Material-Model-Descriptions#ion-collisions-in-solids">Ion collisions in solids</a></li></ul></details><a href="Material-Model-Descriptions">All descriptions on one page</a></details></td></tr></table>

**AIMM4LIFE™ helps engineers predict how a material changes in service and what those changes mean for the life of a component.** Two parts made from the same alloy can have different service lives. The way each was processed, the temperatures it reached, and the loads and environments it experienced all leave a record in its microstructure. AIMM4LIFE uses that evolving internal structure to predict how the material will respond to the next load, thermal cycle, or period of exposure.

![Networks, continua and state transitions share an abstract graph. Microstructure, multiphysics and multiscale modeling combine to predict time or cycles to a damage limit.](../media/docs/wiki/images/aimm4life-graph-to-life.svg)

Developed by Digital Materials Solutions, Inc., AIMM4LIFE (AIMMS in the code) brings together **three M’s — Microstructure, Multiphysics, and Multiscale**.

- **Microstructure** gives the material a memory. Models track features such as dislocations, grain boundaries, defect clusters, voids, and cracks that govern strength, deformation, and damage.
- **Multiphysics** connects interacting processes. In a hot component under cyclic loading, for example, temperature gradients generate thermal stresses, creep relaxes those stresses during a hold, and the resulting stress history influences fatigue damage.
- **Multiscale** connects mechanisms to engineering predictions. In irradiated steel, nanometer-sized defect clusters impede dislocation motion. Their sizes and number densities help determine the increase in yield strength, which in turn affects where a component begins to deform plastically.

## 3M Simulation of a Hypersonic Leading Edge at Mach 10

<p align="center"><a href="https://drive.google.com/file/d/1xv4AhmTo6Sbo96tTYnxsZQXdHwJ25lDj/view?usp=drive_link" title="The full movie (3.5 minutes)"><img src="https://raw.githubusercontent.com/Ghoniem/AIMM4LIFE-Docs/main/media/docs/wiki/images/hypersonic_leading_edge_mach_10_loop.webp" width="75%" alt="The printed tungsten leading edge cooled by lithium at Mach 10: its assembly, the lithium fill, the evaporating film, the heat and the structural response"></a></p>

## One graph framework, three ways to represent a material

AIMM4LIFE uses an **abstract graph** to describe what interacts with what. The model specifies the physical laws for those interactions separately from the numerical solver. A node can represent a physical junction, a region of space, or a species or cluster size. A connection can carry force, transfer heat or mass, or describe a reaction.

| Representation | What the graph describes | Examples |
| --- | --- | --- |
| **Physical networks** | How actual connections transmit loads and how damage redistributes them | Ligaments in a metal foam, yarns in a woven composite, contacts between particles |
| **Continua** | How neighboring regions exchange quantities when a continuous field is discretized | Heat conduction through a wall, diffusion of atoms, deformation of a polycrystal |
| **States and reactions** | How populations change as reactions consume some species and produce others | Chemical reaction networks, vacancy–interstitial recombination, growth and dissolution of defect clusters |

In a diffusion model, an atom moves from one location to another. In a cluster model, a cluster that captures one atom moves from size *n* to size *n* + 1 without changing location. The [same balance principles](Continuum‐Graph-Network-Duality.md) describe both changes. This lets researchers combine spatial transport and local reactions, check conservation, and choose a mean-field, stochastic, or spatially resolved treatment where the model supports it.

## Where AIMM4LIFE fits in engineering design

**SOLIDWORKS Simulation, Ansys Mechanical, Abaqus, and COMSOL Multiphysics** help engineers analyze how a part or system responds under specified conditions. **Ansys Granta** helps them manage materials data and compare candidates. **CALPHAD** is a computational thermodynamics methodology used to predict phase equilibria and properties from composition and temperature.

**AIMM4LIFE builds the material model that connects these activities.** It predicts how the relationship between stress, strain, temperature, and damage evolves throughout service. Engineers can use the platform’s own solvers to study this evolution, trace a predicted change in performance back to a physical mechanism, or supply a supported material model to [Abaqus as a UMAT or COMSOL as an External Material](External-Interfaces.md).

Users can start with a plain-language request through the [AI interface](AI-Interface.md), build a [model document](Model-Builder.md), or work directly in Python or the graphical interface. The AI helps select and run models. The physics calculations and documented materials data supply the numerical results. For supported workflows, a model card records the results, their sources, and the checks performed before delivery.

**Current version:** 2.1.107

AIMMS was created from the materials part of ENNDS, frozen at tag `aimms-freeze` (commit `eaae7e1e`, ENNDS v9.10.0, engine 4.0.0). The non-materials fields of ENNDS (epidemiology, chemical reactions, genealogy, financial markets) stayed in ENNDS. The architecture specification is the AIMMS 2 plan ([AIMMS 2](AIMMS-2.md), `docs/development_plans/layered_architecture/`), whose stages R0 to R25 are built (all but R24c, the data packs and the license); the development plan of the 1.x architecture, `docs/AIMMS_Architecture/AIMMS_Development_Plan.pdf`, is kept as its record.

**Run a model:** since 1.13.0 the folder `simulations/` holds one Python program and one notebook per material model
(every driver model since 1.13.1; the others follow by stage), and since 1.13.1 `simulations/reports/` a report of each
one's reference case: `python simulations/python/<class>/<model>.py` runs the model's quick
case, `--scale reference` its reference run, and section 5 of the notebook holds its controls
(`simulations/README.md`). Since 1.13.6 the desktop model builder's Studies pane runs the same reference
simulation of any model, chosen by class and model, with its controls in a form, and writes a report of the run into
the project's `results/` ([Model builder](Model-Builder.md)).

The zirconium mechanical properties model extends the dislocation-density approach to thermal creep in alpha zirconium and its alloys.

## What AIMMS is made of

| Layer | Directory | What it holds | Status |
|---|---|---|---|
| AI interface | `ai_interface/` | LLM orchestrator, tool manifest, providers, model-card schema and store, validation gates | phase 6: 0.5.22 to 1.0.0 ([AI interface](AI-Interface.md)) |
| Model builder | `model_builder/`, `aimms/` | `.aimms` model documents, `physics.yaml` contracts, the `aimms.builder.Model` API (`aimms.Model` until 2.0.2), the `aimms` command, projects, results | MB-1 in 0.3.1, MB-2 in 0.4.7, MB-3 in 0.5.10 and 0.5.12, MB-4 (the GUI) in 0.5.18 to 0.5.21 |
| Interfaces | `interfaces/internal/`, `interfaces/external/` | `MaterialState`, typed ports, adapters and the coupling schedule; exports to finite-element hosts | internal in 0.4.0; external in 0.5.0; the UMAT from a card in 0.5.25 |
| Material models | `material_models/<group>/<model>/` | thirty-two material models in five model groups, each with its Studies (`studies/reference_simulation/`, locked on macOS arm64); the former classes' vocabularies, shared modules and documents in `material_models/classes/<class>/` | since 0.2.0; groups since 2.0.58 to 2.0.65 (stage R23) |
| Multiphysics | `aimms/multiphysics/`, `aimms/physics/<provider>/services.py` | the coupling nodes (`couplings.yaml`, one per adapter) and the adapters (`aimms/multiphysics/adapters/`); the declared services between physics modules | since 2.0.19 (stage R18) |
| Physics modules | `aimms/physics/<module>/` | the nine modules, each with its declaration: `heat_transport`, `fluid_flow`, `solid_mechanics`, `microstructure_evolution`, `mass_transport`, `thermodynamics`, `kinetics`, `damage_mechanics`, `radiation_transport` | packages since 2.0.1; filled by stages R9 to R17, 2.0.10 to 2.0.18 |
| Materials | `aimms/materials/`, `data/materials/` | material data under each material's name with one access (`aimms.materials.data`, `aimms-db`, the MCP server), the database's code, material laws with their contract `laws/material_laws.yaml`, exported through the C interface | since 2.0.4 (R3), 2.0.29 (R3b), 2.0.6 and 2.0.45 (R5) |
| Results | `aimms/results/` | animations, datasets, host exports, plots and reports, scene exports and render tiers, the material reports, the appearance library | since 2.0.7 (stage R6); appearances since 2.0.30 |
| Discretization | `aimms/discretization/` | meshes, the Gmsh session and the solid modeler's meshing, mesh files, the registry and the stored meshes (Gmsh imported only here); the meshing `meshing/` (mesh sequence, presets, the mesher in process or as a separate process, `MeshedComponent`, 2.0.40) | since 2.0.30 (stage R17b) |
| Geometry | `aimms/geometry/` | representations, fields, generators, the solid modeler on OCP with the parametric design table, the geometry library's solids, the sketcher `sketching/` (2.0.31) | since 2.0.30 (stage R17b) |
| Methods | `aimms/methods/` | the methods that name no physics: graph operators, sparse linear algebra, nonlinear solvers (with the geometric constraint solver), automatic differentiation, time integration, stochastic methods, the finite-element core with the MFEM solvers | since 2.0.8 and 2.0.9 (stages R7, R8) |
| Solvers | `solvers/` | the solver contract and registry and the solvers no stage moved (the spectral micromechanics and its periodic grid, the anisotropic reaction-diffusion device kernel) | since 0.3.0 |
| Platform | `aimms/platform/` | the layer map and rules, provenance, the graceful stop and checkpoints, the projects folder, the compiled-solver bridge (since 2.0.9) | since 2.0.1 to 2.0.3 |
| Engine | `aimms/engine/` (`aimms.engine`; ENNDS's `graph_state_dynamics/`, no shim since 2.0.96) | the field-neutral state-transition framework of ENNDS, with the graph conservation core `graph_conservation/` (header-only C++) since 1.0.35 (version `4.0.0+aimms.6` since 2.0.96) | inherited |
| Backend | `backend/` | the third-party library manifest, the engine-sync tool, the projects folder | since 0.1.0 |
| Validation | `validation/` | engine benchmarks, the tests and locked references of every model, the validation reports | inherited, extended |

The old paths (`geometry/`, `model_builder/results/`, `interfaces/internal/adapters/`, the moved `solvers/` folders) were shims until stage R25 removed them (2.0.78 and 2.0.83); the old module names are frozen in `aimms/platform/old_module_names.json`, and the layer allowance list is empty (2.0.105). See [Architecture](Architecture.md) for the dependency rules and [AIMMS layers](AIMMS-Layers.md) for each directory; [AIMMS 2](AIMMS-2.md) is the plan that reorganizes them.

## The engine

`aimms/engine/` (the package `aimms.engine`; the ENNDS name `graph_state_dynamics` was its shim from 1.0.0 to 2.0.96, which removed it from AIMMS) is the ENNDS engine, kept identical with ENNDS through engine synchronization. It evolves systems described by **states** (vertices) and **admissible transitions** between them (edges), each with a rate kernel. A model is the tuple G = (V, E, K, C, O): states, transitions (a directed hypergraph), rate kernels, conservation laws and observables. Transitions are of four kinds: inflow, conversion, interaction and outflow. The engine never names a cluster, a defect or a dislocation; it says state, transition, kernel and conservation law.

> Declare the network once; choose its mathematical formulation and its numerical solver afterward.

| Label | Retained information | Status |
|---|---|---|
| MF-DET | mean populations c_i(t) | implemented |
| SP-DET | fields c_i(x, t) on a finite-element mesh | implemented |
| PR-STOCH | the distribution P(N, t), sampled as trajectories | implemented |
| SP-STOCH | the same, with transport events between cells | planned |
| PT-DET | each entity with its geometry | in models (discrete DD, the vertex model, the woven composite); planned in the engine |
| HYB | a partition of the above | deterministic–stochastic and discrete–continuum along an index axis ([Hybrid execution](Hybrid-Execution.md)) |

Since 0.3.0 the solvers themselves live outside the engine (since AIMMS 2 in `aimms/methods/` and the physics modules); since 2.0.2 the engine imports nothing outside itself and keeps no solver shims (D31).

## Where to go

| To | Read |
|---|---|
| install and run | [Installation](Installation.md), [Quick start](Quick-Start.md), [Running a simulation](Running-a-Simulation.md), [Frequently asked questions](Frequently-Asked-Questions.md) |
| understand the structure | [Architecture](Architecture.md), [AIMMS layers](AIMMS-Layers.md), [Observation and provenance](Observation-and-Provenance.md), Engine synchronization, [Third-party libraries](Third-Party-Libraries.md) |
| use the engine | [The state-transition network](The-State-Transition-Network.md), [Declaring a network](Declaring-a-Network.md), [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md), [Auxiliary variables](Auxiliary-Variables.md), the formulations ([mean field](Mean-Field-Formulation.md), [stochastic](Stochastic-Formulation.md), [hybrid](Hybrid-Execution.md), [discrete time](Discrete-Time-Formulation.md), [spatial](Spatial-Formulation.md)) |
| read the theory | [Continuum–network duality](Continuum‐Graph-Network-Duality.md), [Conservation laws](Conservation-Laws.md), [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md), [Rate laws](Rate-Laws.md), [Reaction–diffusion theory](Reaction-Diffusion-Theory.md), [Discrete-time maps](Discrete-Time-Maps.md), [Size-space reduction](Size-Space-Reduction.md) |
| choose a solver | [Solvers](Solvers.md), [Stiff integration](Stiff-Integration.md), [Jacobians](Jacobians.md), [Stochastic simulation](Stochastic-Simulation.md), [Finite elements](Finite-Elements.md), [Boundary elements](Boundary-Elements.md), [Nonlinear and linear solvers](Nonlinear-and-Linear-Solvers.md), [Operator splitting](Operator-Splitting.md), [Event-driven march](Event-Driven-March.md), [Constitutive integration](Constitutive-Integration.md), [Compiled kernels](Compiled-Kernels.md) |
| work with meshes and fields | [Geometry](Geometry.md) |
| find a material model | [Material model descriptions](Material-Model-Descriptions.md) (what each does, where it applies, how to extend it); [All material models](Material-Models.md); [Radiation damage](Radiation-Damage.md), [Dislocation dynamics](Dislocation-Dynamics.md), [Mechanical properties](Mechanical-Properties.md), [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md), [Crack networks](Crack-Networks.md), [Woven composite damage network](Woven-Composite-Damage-Network.md), [Plasma–material interaction](Plasma-Material-Interaction.md), [Fusion materials database](Fusion-Materials-Database.md), Planned material classes (among them the [hypersonic leading edge](Hypersonic-Leading-Edge.md)) |
| couple models and build studies | [Internal interfaces](Internal-Interfaces.md), [External interfaces](External-Interfaces.md), [Model builder](Model-Builder.md), [Model optimizer](Model-Optimizer.md) |
| ask in plain words | [AI interface](AI-Interface.md) |
| check the validation | [Validation and reports](Validation-and-Reports.md), Locked references, [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md), [Results summary](Results-Summary.md) |
| work on the code | [Adding a material model](Adding-a-Material-Model.md), [Migrating an existing code](Migrating-an-Existing-Code.md), [Writing a compiled kernel](Writing-a-Compiled-Kernel.md), Naming rules, Release procedure, Code reference |
| see what is planned | Roadmap, Planned material classes, [Hypersonic leading edge](Hypersonic-Leading-Edge.md) |
| look something up | [Glossary](Glossary.md), [Publications](Publications.md), [License and permission](License-and-Permission.md) |

## Getting started

```bash
git clone https://github.com/Ghoniem/AIMMS.git
cd AIMMS
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt   # pinned; tested on Python 3.14
.venv/Scripts/python -m pip install -e .                  # AIMMS, the engine, and the aimms command
.venv/Scripts/aimms new-project first --from continua/polycrystal_plasticity/examples/smoke.aimms
.venv/Scripts/aimms run ~/AIMMS_projects/first/first.aimms
```

On Linux and macOS use `.venv/bin/`. Runs are written to your projects folder (`AIMMS_PROJECTS`, default `~/AIMMS_projects`), never into the repository. See [Installation](Installation.md) and [Running a simulation](Running-a-Simulation.md).

## Where to read more

- README: what each release added, the layout and the phases.
- CHANGELOG: every change, newest first.
- docs/development_plans/layered_architecture: the AIMMS 2 plan, the architecture specification; docs/AIMMS_Architecture: the 1.x development plan, kept as its record.
- docs/ENNDS Architecture: the ENNDS architecture document of the inherited engine.
- docs/Papers: one folder per material model, with its paper, figures and sources.
- validation: benchmarks, tests and the validation reports.

## License

AIMMS Restricted License (the ENNDS Restricted License adapted to AIMMS). No use without written permission; see LICENSE, PERMISSION_REQUEST.md and [License and permission](License-and-Permission.md).

**Citation:** N. M. Ghoniem, *AIMMS: AI-assisted Material Models — Strategy, Architecture, and Development Plan*, Digital Materials Solutions, Inc. (DMS), 2026 (CITATION.cff, which also cites ENNDS 4.0.0).
