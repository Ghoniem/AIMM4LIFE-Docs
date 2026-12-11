# Mechanical properties

`material_models/mechanical_properties/`

The class of the mechanical properties of a material (`polycrystal_plasticity` until release 1.19.12, renamed by the author's decision of 2026-12-05 when the empirical models joined it): the dislocation content of a material point, mobile, static and boundary dislocation densities that are created, stored and recovered under creep and cyclic loading, at one point or on the slip systems of every grain of a polycrystal. The grains themselves (their sizes and boundaries) are another class, [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md). The two classes are meant to meet through the stored energy of deformation, an output of this class and an input of that one (planned; see "Couplings" below).

The class was filled in release 0.2.0 (phase 2) by moving two applications of the ENNDS field `mechanics_of_materials` (tag `aimms-freeze`, commit `eaae7e1e`) without a change of physics.

## Models

| Model | System | Formulation | Solvers | Page |
|---|---|---|---|---|
| `mean_field_dislocation_density` | EUROFER 97 and ferritic–martensitic steels at a material point, under creep and cyclic loading | MF–DET with auxiliary variables (subgrain radius, strain, backstress) | C++ on SUNDIALS CVODE (`creep_solver`, `viscoplasticity_solver`); the declared networks on the engine as the executable specification | [Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md) |
| `polycrystal_plasticity` | a Taylor polycrystal at a material point, with three hardening laws | MF–DET with the slip rates held over a step; an implicit local stress update | C++ kernels from LLNL ExaCMech `v0.4.3` and SNLS `v0.4.2` (BSD-3-Clause), or the Python specification | [Crystal plasticity](Crystal-Plasticity.md) |
| `empirical_models` | any material of the database with a report: its mechanical (or any section's) properties at one or several independent variables, the report's three stress-strain models (linear hardening, Ramberg-Osgood, the monotone cubic interpolation; engineering and true) and its three-line creep curves | none of its own: every number is the report's, evaluated by the report's own evaluator inside the range it states (release 1.19.12, the material reports plan's stage MR12) | none (NumPy, SciPy on the report's functions) | [Fusion materials database](Fusion-Materials-Database.md), [AI interface](AI-Interface.md) |
| `zirconium_mechanical_properties` | Alpha zirconium and alpha-matrix Zircaloys in thermal creep | Extended GMA kinetics for dislocation line and walls with resolved HCP slip, back stress, and glide histories | C++ with the shared GMA and CVODE kernels | Zirconium mechanical properties |

Models never import one another. The first two share the dislocation-density kinetics through the class vocabulary; `empirical_models` (since 1.19.12) reads a material's report alone through `aimms.results.material_reports.answers`, computes no physics and is reached by its driver and notebook, the model builder's operations `empirical_variables`, `empirical_table`, `empirical_stress_strain` and `empirical_creep` (the Reports pane's part "Empirical models") and Ask AIMMS (the extension `empirical_models`, on by default in a dialogue). A material without a report is refused with the names of those that have one. Since 1.19.13 the stress-strain curves are given at several temperatures at once, superposed (a list of temperatures to the operation, "300, 500, 700" in the pane, `STRESS_STRAIN.temperatures` in the driver).

## States and transitions

The vocabulary table (`vocabulary/README.md`) has one column, the dislocation populations:

| Engine kind | Dislocation populations (creep, viscoplasticity, crystal plasticity) |
|---|---|
| state | a population density: mobile, static or boundary dislocations |
| inflow | multiplication; storage; emission from subgrain walls |
| conversion | immobilization (mobile → static); trapping by the forest (mobile → immobile); knitting into walls (static → boundary) |
| interaction | dynamic recovery (annihilation of mobile with mobile or static) |
| outflow | climb recovery; loss of boundary dislocations as subgrains grow |
| conserved | none exact: line length is created and destroyed. Each transfer still appears once, with matched gain and loss |
| auxiliary variables | subgrain radius, strain, backstress, viscoplastic strain, accumulated shear |

Auxiliary variables are unknowns that are not populations: a length, a strain, a signed internal variable. The engine carries them beside the populations; their rates are callables that may read the populations. See [Auxiliary variables](Auxiliary-Variables.md).

## The vocabulary tier

| Module | Contents | Used by |
|---|---|---|
| `vocabulary/dislocation_density_kinetics.py` | the mobile, static and boundary populations: obstacle and subgrain stresses, the glide law (linear or thermally activated), the recovery quantities (climb velocities, wall spacing, subgrain-boundary mobility and pressure), the nine transitions with their fluxes, and the subgrain-radius rate. It does not know how the driving stress arises | `mean_field_dislocation_density` (one uniaxial stress); `polycrystal_plasticity` (the resolved shear stress on each slip system of each grain) |

Import it as `material_models.classes.mechanical_properties.vocabulary.dislocation_density_kinetics`. It was promoted from the uniaxial model when the crystal model became the second to need it (the promotion rule). Every expression keeps the order it has in the uniaxial C++ kernel, so the uniaxial model still equals its kernel at round-off: do not reorder its expressions. Its tests are those of the two models.

## Where the ENNDS mechanics-of-materials applications went

AIMMS has no mechanics-of-materials class. In release 0.2.0 the ENNDS field was split by material class (development plan, "Port map from ENNDS"); its vocabulary table was split column by column with it.

| ENNDS application (`application_fields/mechanics_of_materials/...`) | AIMMS model | Page |
|---|---|---|
| `dislocation_density_viscoplasticity` | `material_models/microstructure/mean_field_dislocation_density/` | [Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md) |
| `polycrystal_elastoviscoplastic_crystal_plasticity` (with the ABAQUS UMAT, the COMSOL External Material and their verification driver) | `material_models/continua/polycrystal_plasticity/` (the interfaces in `interfaces/external/` since 0.5.0) | [Crystal plasticity](Crystal-Plasticity.md); [External interfaces](External-Interfaces.md) |
| `woven_carbon_composite_damage_network` | `material_models/networks/woven_carbon_composite_damage_network/` | [Woven composite damage network](Woven-Composite-Damage-Network.md) |
| `brittle_solid_crack_network_variational` (application D) | `material_models/networks/brittle_fracture/`; its null-space solve went to `solvers/linear_algebra/null_space/` in 0.3.0 | [Crack networks](Crack-Networks.md) |
| `crystal_plasticity_dislocation_dynamics` (application B; its DD code, ENNDS-DD, is now AIMMS-DD) | `material_models/microstructure/discrete_DD/` | [Dislocation dynamics](Dislocation-Dynamics.md) |

The planned ENNDS application `tungsten_recrystallization_vertex_dynamics` (field `materials_science`) went to `material_models/polycrystal_grain_dynamics/` ([Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md)).

The tests and locked references moved with their models, from `validation/tests/mechanics_of_materials/<application>/` to `validation/tests/<class>/<model>/`. Run directories and reference outputs made before the move keep the ENNDS names they recorded (history is not edited), and the drivers of this class still record the ENNDS `field` and `application` in `APPLICATION` beside the AIMMS `class` and `model`.

## Couplings

- **Discrete DD → material point (release 0.4.0).** The input port `hardening` of `mean_field_dislocation_density` (`kind: port`, `payload: hardening_parameters/1`, optional) takes the law parameters $\xi$, $`\sigma_o`$, $`N_p`$ and $`r_p`$ from the `forest_hardening/1` output of `discrete_DD` through the adapter `interfaces/internal/adapters/forest_hardening_to_law_parameters.py` (the Taylor relation $\sigma = M\alpha\mu b\sqrt{\rho}$ and the dispersed-barrier law; the law itself is not changed). They are applied after the calibrated variant and before `PARAMETER_OVERRIDES`. The model document `model_builder/examples/eurofer97_dd_material_point_chain.aimms` runs the chain cluster dynamics → discrete DD → material point (synchronous, staggered); its DD hardening is the loops' obstacle hardening from their measured row strength (loop-obstacle-strength steps L2 and L4: `data/loop_obstacle_strength.json`, evaluated by discrete DD at the loops it receives; at 2 dpa alpha_obstacle = 0.275 over both loop families, 18.0 MPa resolved), with the statistical factor 0.81 and the root-sum-square of the two families assumed until the random fields (L3) measure them. See [Internal interfaces](Internal-Interfaces.md).
- **Finite-element hosts.** The ABAQUS UMAT and the COMSOL External Material of the crystal-plasticity kernel are in `interfaces/external/abaqus` and `interfaces/external/comsol` (moved in 0.5.0); the dislocation-density law is their material model 3. They are compiled and checked by the verification driver (`interfaces/external/host_verification/`), not run inside the hosts. The dislocation-density law also reaches COMSOL 6.2 through the C ABI of 0.5.0, run live ([External interfaces](External-Interfaces.md)).
- **Planned.** The stored energy per grain to [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md) and the grain size back as a Hall–Petch term (class plan of polycrystal grain dynamics); input to `fracture/ductile_fracture` (phase 7).

## Tests

`validation/tests/microstructure/mean_field_dislocation_density/` and `validation/tests/continua/polycrystal_plasticity/` (with `kernel_tests/` and `reference/`). Both are in the CI fast list; tests that need a compiled solver skip without it. See Locked references.

## Read more

- `material_models/classes/mechanical_properties/vocabulary/README.md`
- The development plan, `docs/AIMMS_Architecture/AIMMS_Development_Plan.pdf`, "The material classes and their models" and "Port map from ENNDS"
- `docs/development_plans/applications/MECHANICS_OF_MATERIALS_PLAN.md`: the ENNDS plan of the field and its decisions (§11), kept as history
