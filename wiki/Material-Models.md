# Material models

AIMMS organizes its physics by material class: `material_models/<class>/<model>/` (since 0.2.0). A class owns a
`vocabulary/` (what a state and a transition mean in that class); a model is one system, one formulation and one
publication. The models came from the materials part of ENNDS at tag `aimms-freeze` (commit `eaae7e1e`), moved
without a change of physics, or are new in AIMMS. The class list and the port map are in the development plan,
`docs/AIMMS_Architecture/AIMMS_Development_Plan.tex`, "The material classes and their models" and "Port map from
ENNDS".

Models never import one another. They exchange data through typed ports and the adapters of
`interfaces/internal/` (since 0.4.0; see [Internal interfaces](Internal-Interfaces.md)). A declared exception is listed
under `depends_on` in the importing model's `model_card.yaml` and checked by `validation/tests/test_tier_rules.py`: the
tungsten recrystallization model calls the recrystallization-kinetics network, and the zinc stent network calls the
biodegradable-metals data set. The first exception, the spatially resolved zirconium model calling the mean-field
zirconium model's immobile operator, ended when that model was retired in 1.0.56.

Abbreviations of the method column: MF (mean field), SP (spatially resolved), PT (particle-resolved), PR
(population or jump process), DET (deterministic), STOCH (stochastic). See the [Glossary](Glossary.md).

## Radiation damage

`material_models/radiation_damage/`. Vocabulary: the Reaction Admissibility Graph with its eleven reaction classes.
Class page: [Radiation damage](Radiation-Damage.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| [EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md) | `mean_field_cluster_dynamics/eurofer97/` | MF–DET, discrete or bin-moment size axes | C++ CVODE driver `solvers/deterministic/ode/cvode` with the model's `rate_kernels.cpp` behind the kernel C ABI; the declared networks as the Python specification | out: `loop_distribution` (`size_distribution/1`) | ported 0.2.0 |
| Zirconium uniform loop model | `mean_field_cluster_dynamics/zirconium/` | MF–DET, 40 equations, three loop variants | C++ CVODES driver in `model/stiff_ode_integration.cpp` (not yet on the ABI), forward-mode AD Jacobian | none (it was the immobile operator of the spatial zirconium model, retired in 1.0.56) | ported 0.2.0; no notebook or run of its own; its DisloCluster-migration test runs on the five modules moved to it in 1.0.56 |
| [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md) | `spatially_resolved_cluster_dynamics/` | MF–DET surrogate (Branch A) and SP–DET operator-split march (Branch B, mode B1) | surrogate on CVODE with the exact Jacobian; march in C++ (`model/march/`): fast step `solvers/deterministic/pde/anisotropic_reaction_diffusion` on quadratic tetrahedra, slow step the surrogate's integrator on OpenMP threads | out: `loop_distribution` (`size_distribution/1`), `nodal_state` (`zircaloy_state/1`) | in development (steps 0 to 8 of eleven); supersedes the [zirconium spatial model](Zirconium-Spatial-Cluster-Dynamics.md), retired in 1.0.56 (code at the tag `archive/spatially-resolved-cluster-dynamics`) |

## Dislocation dynamics

`material_models/dislocation_dynamics/`. Vocabulary: line objects (nodes, segments, loops; Frank's rule in
integers). Class page: [Dislocation dynamics](Dislocation-Dynamics.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| AIMMS-DD | `discrete_DD/` | PT–DET (coordinate flow, event-driven graph rewrites) | C++ glide march and kernels (pybind11 module), optional Kokkos; boundary and finite elements from `solvers/deterministic/pde/` for finite bodies | in: `initial_loops` (`discrete_loops/1`); out: `forest_hardening` (`forest_hardening/1`) | ported 0.2.0; in development |
| continuum DD | `continuum_DD/` | density-based continuum DD on the finite-element library | — | none | planned, phase 7 |

## Mechanical properties

`material_models/mechanical_properties/` (`polycrystal_plasticity` until release 1.19.12). Vocabulary: dislocation-density
kinetics, the hardening-law interface, the Taylor polycrystal. Class page: [Mechanical properties](Mechanical-Properties.md).
Since 1.19.12 the class holds a third model, `empirical_models/`: the mechanical properties of any material with a report at
one or several independent variables, the report's three stress-strain models and its three-line creep curves, every number
the report's ([Mechanical properties](Mechanical-Properties.md), [Fusion materials database](Fusion-Materials-Database.md)).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| [Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md) | `mean_field_dislocation_density/` | MF–DET with auxiliary variables (subgrain radius, strain, backstress) | C++ SUNDIALS CVODE (`model/creep_solver.cpp`, `viscoplasticity_solver.cpp`) | in: `hardening` (`hardening_parameters/1`) | ported 0.2.0 |
| [Crystal plasticity](Crystal-Plasticity.md) | `continua/polycrystal_plasticity/` | MF–DET; held slip rates, implicit local stress update | C++ kernels from ExaCMech v0.4.3 and SNLS v0.4.2 (no external library); UMAT and COMSOL External Material in `model/finite_element_interfaces/` | none | ported 0.2.0 |

## Polycrystal grain dynamics

`material_models/polycrystal_grain_dynamics/`. Vocabulary: the grain network (total area conserved), with
orientations, misorientation, boundary energy and mobility. Class page:
[Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| Boundary-network vertex dynamics | `polycrystal_boundary_network_vertex_dynamics/` | MF–DET mean-field laws (stage 0); PT–DET vertex dynamics (stages 1, 2) | C++ march `solvers/deterministic/event_driven/vertex_march` with the model's physics kernels | none (file outputs) | stages 0 to 2 built (0.2.1 to 0.3.2); 3D (stage 6) planned |
| Stochastic lattice dynamics | `polycrystal_stochastic_lattice_dynamics/` | PR–STOCH (Potts and kinetic Monte Carlo) | C++ `solvers/stochastic/monte_carlo/lattice_march` (residence-time march, colored parallel update) | none (file outputs) | stage 3 built (0.2.5, records 0.3.2) |
| Tungsten recrystallization | `tungsten_recrystallization_vertex_dynamics/` | PT–DET | — | none | planned (description, ports and model card only); phase-7 work |

## Fracture

`material_models/fracture/`. Vocabulary: cracks as distributions of edge dislocations, the crack network as a state
graph. Class page: [Crack networks](Crack-Networks.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| Variational crack element method | `brittle_fracture/` | PT–DET, event-driven march on a state graph | C++ kernels (pybind11); `solvers/deterministic/pde/boundary_elements/plane` and `solvers/linear_algebra/null_space`; march `solvers/deterministic/event_driven` | none (file outputs) | ported 0.2.0 |
| Ductile fracture | `ductile_fracture/` | void nucleation, growth and coalescence on a porosity axis (GTN-type law as declared transitions) | — | none | planned, phase 7 |

## Woven textiles

`material_models/woven_textiles/`. Class and model page: [Woven composite damage network](Woven-Composite-Damage-Network.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| Woven carbon–carbon composite damage network | `woven_carbon_composite_damage_network/` | PT–DET coupon; MF–DET conduction and fiber bundle; PR–STOCH bundle | Python (no compiled code): Newton with line search then L-BFGS for equilibrium, `solvers/deterministic/event_driven` for the march | none (file outputs) | ported 0.2.0 |

## Plasma–material interaction

`material_models/plasma_material_interaction/`. Models are grouped by what the plasma delivers to the surface.
Class page: [Plasma–material interaction](Plasma-Material-Interaction.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| [Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md) | `heat_flux/z_pinch_heat_flux_model/` | MF–DET with auxiliary variables (0-D); model-owned axial finite volumes | Python (scipy stiff integration) for the lumped cases; C++ SUNDIALS for the axial case | `cathode_heat_flux`: `surface_heat_flux_history/1` (1.6.0) | ported 0.2.0; reconciled with its paper 1.6.0 |
| [Cathode model](Cathode-Model.md) | `cathode_model/` | a parametric solid model (two designs, each from one parametric design table) and its discretizations (a conforming tetrahedral mesh, the insert's beam network, the pore network, channel stations); since 1.6.3 the hydraulic network of the lithium; since 1.6.4 the nose's energy balance with lithium evaporation under the heat-flux model's pulse; since 1.6.5 the transient heat transfer through the skin, the insert's struts and lithium and the solids; since 1.6.6 the quasi-static thermoelastic response of the solids, the skin (a layered shell) and the struts, tied; planned: inertia (C5b) | `solvers/linear_algebra/graph_channel_flow` on the C++ graph Laplace; `solvers/deterministic/pde/stokes_flow` for the window calibration (geometry and meshing through `geometry.solid_modeling`) | `heat_pulse` (`surface_load_history/1`), `nose_film_state`, `nose_surface_state` (`cathode_surface_return/1`) since 1.6.4 | solid model and assembly 1.6.1; meshes and networks 1.6.2; hydraulic network 1.6.3; heat-flux port and nose energy balance 1.6.4; coupled pulse and trains of pulses 1.6.7 |

## Database

`aimms/materials/data/` (until release 2.0.29 the class `material_models/database/`; AIMMS 2, stage R3b). Vocabulary: entities (material, property, condition, source, dataset), units, aliases and
nineteen model forms. Page: [Fusion materials database](Fusion-Materials-Database.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| Fusion materials properties | `fusion_materials/` | fit records evaluated, never fitted at query time | evaluate-only engine (registry, evaluator, design rules); eight tools, MCP server, `aimms-db` | out: `property_evaluation` | content since 0.2.0 (PDF reports 0.2.6) |

## Printed materials

`material_models/printed_materials/`. Model page: [Printed lattices](Printed-Lattices.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| Printed lattice ligament network | `printed_lattice_ligament_network/` | PT–DET lattice of corotational ligaments with fiber sections; failure as events at frozen load; thermal network on the same stations (uncoupled or staggered) | C++ modules `ligament_kernels` (kernels, march, arc length) and `thermal_network_kernels`; MFEM continuum J2 for comparison | in: `alloy_law`; out: `homogenized_response` | application (stages L0–L11; L9 in part: V1–V7, V9.3, V10 and V11 recorded, V8 not run) |

## Porous materials

`material_models/porous_materials/`. Model page: [Porous materials](Porous-Materials.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| Grain-edge foam ligament network | `grain_edge_foam_ligament_network/` | PT–DET foam on a polycrystal's triple lines: struts of chosen section, profile and density, failure as events at frozen load | the C++ lattice march of `solvers/deterministic/nonlinear/ligament_network/` | in: `grain_edge_network`; out: `homogenized_response` | application (stages F0–F4, 0.4.37) |

## Aggregate materials

`material_models/aggregate_materials/`. Model page: [Aggregate materials](Aggregate-Materials.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| Packed particle network | `packed_particle_network/` | PT–DET packing: rigid spheres or deformable superquadrics slaved to their internal networks, Hertz-Mindlin-Coulomb contacts, fracture by bond strengths, heat on the contact network coupled to the mechanics | C++ modules `particle_kernels` (geometry, contact, the marches, fracture, conductances), `packing_kernels` and `thermal_network_kernels` | out: `homogenized_response`, `effective_conductivity` | application (stages A0–A10, A11a and A12; report 0.5.14) |

## Fusion structures

`material_models/fusion_structures/` (since 1.8.0; author decision 2026-11-12). No vocabulary yet: its first model is a
solid model. Class page: [Fusion structures](Fusion-Structures.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| [Fusion blanket](Fusion-Blanket.md) | `fusion_blanket/` | a parametric solid model of the blanket and first wall of the Fusion Nuclear Science Facility (two designs, each from one parametric design table; prisms over plan loops of lines and arcs, through `geometry.solid_modeling`); geometry only | none (Open CASCADE through `geometry.solid_modeling`) | none yet | the plan and the inboard mid-plane section 1.8.0 |
| [First wall creep-fatigue](First-Wall-Creep-Fatigue.md) | `first_wall_creep_fatigue/` | the creep-fatigue lifetime of the first wall under pulsed operation: a damage law in the dislocation-density material point and its calibration, the thermal cycle of the first wall's slice (built), structural cycles, cycle jumps (planned) | none yet | none yet | stopped after stage F4 (1.9.4): the structural model of the slice and the swept first-wall submodel (lives extrapolated from the first pulses); next, the irradiated first wall |

## Aerospace structures

`material_models/aerospace_structures/` (since 1.12.0; the hypersonic leading-edge plan's decision H-D10 of
2026-11-16). No vocabulary yet: its first model has no physics before stage H4. Class page:
[Aerospace structures](Aerospace-Structures.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| [Hypersonic leading edge](Hypersonic-Leading-Edge.md) | `hypersonic_leading_edge/` | the nose leading edge of a vehicle based on the X-43A in two options (coated carbon-carbon; printed tungsten with a graded Kelvin lattice cooled by evaporating lithium): transient conduction, the lithium loop and evaporation, the structural response (planned) | none yet | none yet | stage H0 (1.12.0): the skeleton, the parameter files and design tables, B-H01 |

## Corrosion

`material_models/corrosion/` (since 1.11.0; the corrosion plan's decisions K1-K6 and N1-N8 of 2026-11-15). Vocabulary:
environments, walls with their scales and layers, a crack's length; reaction, dissolution, deposition, precipitation,
crack advance. Class page: [Corrosion](Corrosion.md).

| Model | Path | Method | Solver | Typed ports | Status |
|---|---|---|---|---|---|
| Gas-phase corrosion | `gas_phase_corrosion/` | a wall's recession under a hot gas: the edge gas (frozen, and its equilibrium) and the surface kinetics of carbon; since 1.11.2 the film with blowing (Bartz's coefficient, the heat-mass analogy), the surface balances, the paralinear scale and the march of a receding wall along a nozzle's contour | `solvers/deterministic/nonlinear/gas_equilibrium` (C++ headers, Python specification, NASA CEA where built), the Gibbs-energy minimizer, `solvers/deterministic/ode/surface_kinetics` (CVODE), `solvers/deterministic/nonlinear/boundary_layer_mass_transfer` and the receding-surface kernel of `solvers/deterministic/pde/heat_conduction` (C++ equal to their Python specifications) | in `gas_edge_state/1` (filled by the model since 1.11.1, every station since 1.11.2); out `surface_recession/1` (since 1.11.2) | stage G1 (1.11.1): the study `nozzle_edge_gas`; stage G2 (1.11.2): the study `nozzle_throat_firing` of `carbon_carbon_nozzle_throat` |
| Liquid-metal corrosion | `liquid_metal_corrosion/` | dissolution and deposition along a sodium loop (the sodium's chemistry, the reference laws, the loop's mass transfer with a cold trap), the chromite's threshold; since 1.11.4 interdiffusion of Fe, Cr, Ni and Mn in the wall under the surface law, the depleted layer, carbon exchange, and the ferrite layer on a synthetic description | `solvers/linear_algebra/graph_mass_transfer` and `solvers/deterministic/pde/multicomponent_diffusion` (C++ kernels, Python specifications), the Gibbs-energy minimizer | out `liquid_metal_chemistry/1` (published since 1.11.3), `wall_corrosion_state/1` (published since 1.11.4) | stage L1 (1.11.3): the loop study of `steel_316_in_sodium_loop` (STCL-1), runs R1 to R6; stage L2 (1.11.4): the wall study, runs R7 to R14 |
| Stress-corrosion cracking | `stress_corrosion_cracking/` | the reactor water, oxide growth, hydrogen pickup, hydrogen transport with thermal diffusion and hydrides (since 1.11.5); the mixed potential, the charge balance of a crack, slip-dissolution, and crack growth by delayed hydride cracking or the plateau law (since 1.11.6) | `aqueous_speciation` (IPhreeqc 3.9.0, linked), `oxidation_and_hydrides`, `electrochemical_kinetics` and `environmental_crack_growth` (C++ with their Python specifications) | in `water_chemistry/1` (read, or computed and written); `crack_stress_intensity/1` (read); out `crack_environment/1` (published since 1.11.6) | stage S2 (1.11.6): the example `zircaloy_cladding_in_water` complete (oxide and hydrogen in the cladding wall, the hydride rim; the pin-loaded cracking test), the turbine-disc variant |

Since 1.11.7 (stage K7) each of the three models has a driver with the presets `reference` and `smoke`, a model card whose validity gates read what a run uses, example documents, a run notebook and a movie of its example; the class's README has a guide per model for copying the example to another system. See Version 1.11.7.

## Planned classes

`aggregate_materials/` has its first
model (above) and keeps the rest of its plan;
`porous_materials/` has its first model (above) and keeps the rest of its plan; `printed_materials/` has its first
model (above) and keeps Track B (the layer-by-layer thermal
history) planned. See Planned material classes.

## Couplings

Two couplings run through the internal interfaces since 0.4.0, and MB-2 (0.4.7) runs them from one model document
(`model_builder/examples/eurofer97_dd_material_point_chain.aimms`):

| From | To | Adapter | Run mode |
|---|---|---|---|
| EUROFER 97 `loop_distribution` | discrete DD `initial_loops` | `size_distribution_to_discrete_loops` | synchronous, staggered |
| discrete DD `forest_hardening` | material point `hardening` | `forest_hardening_to_law_parameters` | synchronous, staggered |

In that example the cluster-dynamics step is recorded (the 2 dpa exchange record in
`material_models/microstructure/discrete_DD/data/`), and the discrete-DD hardening it feeds onward is
the loops' obstacle hardening from their measured row strength (loop-obstacle-strength steps L2 and L4: `data/loop_obstacle_strength.json`, evaluated by discrete DD at the loops it receives; at 2 dpa alpha_obstacle = 0.275 over both loop families, 18.0 MPa resolved), with the statistical factor 0.81 and the root-sum-square of the two families assumed until the random fields (L3) measure them (CHANGELOG 0.5.7; before, the assumed
`data/forest_hardening_assumed_eurofer97_2dpa.json`).

## What every model has

| Item | Location |
|---|---|
| short entry and plan | `README.md`, `PLAN.md` (inherited models also keep the ENNDS `APPLICATION.md`) |
| model-builder contract | `physics.yaml`: options with defaults, units and choices; presets; observables; geometry and conditions where declared |
| typed ports | `ports.yaml` (schema `interfaces/internal/schemas/port.json`) |
| model card | `model_card.yaml` (lineage, solvers, conserved quantities, locked references; validity in phase 6) |
| model code | `model/`, with `simulation_driver.py` (`DEFAULTS`, `PRESETS`, `build`, `configure`, `run`, `gather`) |
| inputs | `parameters/` and, for some models, `data/` |
| model documents | `examples/smoke.aimms` and `examples/reference.aimms` (the driver's presets as documents) |
| notebook and reference run | `simulations/run_simulation.ipynb`; one tracked finished run in `simulations/reference_output/<short name>/` |
| studies | `studies/`, where a model has them |
| tests and locked references | `validation/tests/<class>/<model>/` (references in `reference/`) |

## Running a model

Three ways, which give the same run:

```bash
aimms new-project eurofer97_smoke --from microstructure/mean_field_cluster_dynamics/eurofer97/examples/smoke.aimms
aimms run ~/AIMMS_projects/eurofer97_smoke/eurofer97_smoke.aimms
```

(`--from` takes a path relative to `material_models/`, or any document path; `new-project` prints the path of the
document it writes.)

```python
from aimms.builder import Model
m = Model("eurofer97_smoke")
cd = m.components.material_point("point").physics.add(
    "microstructure/mean_field_cluster_dynamics/eurofer97", id="cd")
study = m.studies.add("smoke", physics=cd, type="time_dependent", preset="smoke")
m.check()
runs = study.run()
```

```python
from material_models.microstructure.mean_field_cluster_dynamics.eurofer97.model import simulation_driver as driver
cfg = driver.configure("smoke")
output = driver.create_output(cfg, driver.build())
output.finish(driver.gather(cfg, driver.run(cfg, output), output))
```

A project run writes to `<projects>/<project>/runs/`; a driver run outside a project writes to
`<projects>/scratch/<model>/runs/`, where `<projects>` is `AIMMS_PROJECTS` (default `~/AIMMS_projects`). See
[Running a simulation](Running-a-Simulation.md) and [Model builder](Model-Builder.md).

## Read more

- [Adding a material model](Adding-a-Material-Model.md), [Migrating an existing code](Migrating-an-Existing-Code.md)
- Locked references, [Validation and reports](Validation-and-Reports.md)
