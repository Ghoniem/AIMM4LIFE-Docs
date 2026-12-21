# AIMMS 2: the layered multiphysics architecture

AIMMS 2 reorganizes AIMMS along the lines of commercial multiphysics codes, without changing any physics or loosening
any locked reference. The plan is the Overleaf project `6afba95b62f40c39abb83be7`, its source of truth, copied into
`docs/development_plans/layered_architecture/source/`.

## What it built

The stages R0 to R25 are built (the plan's capabilities as built, `sec:capabilities`).

- **Nine physics modules**: solid mechanics, damage mechanics, fluid flow, heat transport, mass transport, radiation
  transport, thermodynamics, kinetics, microstructure evolution, each with its declaration read by one reader and its
  implementations moved into it; an implementation whose separation would change locked arithmetic stays in its model
  with its reason. Declared and not built: porous flow, particle contact, continuum dislocations, neutral-particle
  transport.
- **A materials layer of two sublayers**: material laws (one contract, exported through the C interface) and data
  (every material datum under the material's name, one record format, one access; every model's material data in the
  store).
- **Geometry and discretization**: the sketcher, the row-driven features, named selections, the lattice branch, and the
  mesh sequence with the meshed component; Gmsh in a separate process by default; every model's meshing on the mesh
  sequences (the meshing plan's M1 to M5). Since 2.1.55 a model document says a load as a function of position, a
  material per region with factors on its records, and the form of a thermal expansion
  (Version 2.1.55); since 2.1.58 a region's material carries its own law, the dislocation-density
  point takes a set of the mean-field model by its name with its temperature laws, and the structure reads the heat
  march's history (Version 2.1.58).
- **Material models and Studies**: thirty-two material models in five model groups, each of one of three kinds since
  2.1.45 (six properties models, sixteen microstructure simulations and ten systems;
  Version 2.1.45); the first properties model, the mean-field cluster dynamics of EUROFER 97,
  callable at a material point since 2.1.47 (Version 2.1.47), its loops read by the
  dislocation-density law since 2.1.53, as an obstacle term of their own since 2.1.54
  (Version 2.1.54), stopped gracefully inside a step and the content leaving its size axis counted
  since 2.1.57 (Version 2.1.57), its axis doubled as the content reaches its end, its narrow last bin
  merged, the dense solver on the analytic Jacobian by default and its exported size distributions holding its content
  since 2.1.59 (Version 2.1.59); each model with a simulation entry
  has its Study `reference_simulation` with a default case and a lock made on macOS arm64. The Windows x64, Linux x64
  and Colab GPU locks are not made.
- **The multiscale-multiphysics procedure** and **the simulation layer**: couplings declared as nodes with the run mode
  the simulation's; six scale links with measured errors; use, emulate or build a material model; the assistant's
  proposals of a model's numerical controls; loops and sweeps.
- **Bundled packages**: every distribution a wheel, the bundles assembled from them. The data packs and the license
  (R24c) are not built.
- **The old names removed**: the Python shims (2.0.78) and the C++ forwarders (2.0.83); the old module names are frozen
  in `aimms/platform/old_module_names.json`, and the layer allowance list is empty (2.0.105). Version 2 model documents
  are read and migrated, as since R22 (`decision:document-two` taken by its recommendation, a working assumption
  pending the author).

## Releases

The stages were first numbered 2.0.1 to 2.0.28 in advance. Since the author's decision of 2026-12-06 there is one
sequence for all new AIMMS work: every release, an AIMMS 2 stage or another plan's work, takes the next free 2.0.k
when its pull request is opened, in merge order, and the 1.x line is closed. The stages kept the versions they
were released with (below); every stage of the plan but R24c is built. The release that completes the plan is 2.1.0; by
the author's decision of 2026-12-10 it may come before R24c. The GitHub releases `v2.0.4` and `v2.0.6` to `v2.0.31` were published on 2026-12-06; every AIMMS 2 version is now released on GitHub automatically (`.github/workflows/release.yml`, PR #560, merged 2026-12-06).

| stage | release | pull request | status |
|---|---|---|---|
| R0: inventory, layer rules, empty packages | 2.0.1 | #345 | first part released; the changelog and rules-file split to follow |
| R1: the violations V1 to V7 (the engine, the methods, the build bridge, the builder and the assistant, the movie studies, test imports, Gmsh) | 2.0.2 | #348 | released: the engine imports nothing outside itself (D31); the user's API is `aimms.builder` (D32) |
| R2: platform services (parameter rows, provenance, build bridge, checkpoints) | 2.0.3 | #351 | released: `aimms.definitions.parameter_rows`, `aimms.platform.provenance`, the three private bridges on the shared one, `graceful_stop`, `checkpoint_files`, `user_projects` in `aimms/platform/` |
| R3: shared materials data | 2.0.4 | #423 | records in `data/materials/`, one Python, CLI and MCP access, and versioned data packs |
| R4: move model-local material data into the store | 2.0.5 | #461 (and the migrations #424 to #515) | closed 2026-12-08 (two stated exceptions: the zircaloy SRCD's parameter table and the binary-collision tables); released with cathode lithium constants, sodium-loop materials, Zircaloy cladding properties, turbine-disc steel fits, and tungsten oxide diffusion, uptake, interface and stoichiometry inputs, tungsten densities, tungsten dioxide vacancy diffusion inputs, the leading edge's tungsten creep and rupture inputs and carbon-carbon material records, the material inputs from the EUROFER-97 and zirconium cluster dynamics workbooks, the first wall's published constitutive sets and tungsten coating data, the packed-particle model's solid and gas inputs, the Z-pinch model's cathode erosion properties, the discrete dislocation model's named material sets, the mean-field creep and cyclic workbook parameters, the EUROFER 97 J1–J5 fitted sets, the A–D ablation fits, the E, F and G–G9 creep fits and the labeled G4p, O46, G8 and G9 variants, and the EUROFER 97 bases of G10 and G10v, the per-heat mappings from G10 through the 700 °C rupture clock and the J2, J4 and J5 comparison mappings, and the H, H2 and H3 cyclic fits, the zinc stent's fiber material tables, the coronary wall and plaque coefficients, the brittle-fracture workbooks' elastic and toughness values, alpha-iron's single-crystal elastic constants, the printed-lattice and foam ligament material tables, the graphite and carbon–carbon wall conductivity, the cold-worked tungsten recrystallization properties, and eight woven-carbon tensile fits migrated |
| R5: material-law contract and C export | 2.0.6 (first part), 2.0.45 (second part) | #526 (and #554), the 2.0.45 pull request | its first part released as 2.0.6 (tag on `222a491fc`, the GitHub release of 2026-12-06): the dislocation-density material-point and damage headers moved byte for byte to `aimms/materials/laws/material_point_update/`, forwarding headers at the old paths; its second part built in 2.0.45: the ligament, J2, crystal plasticity and Prony laws in `aimms/materials/laws/`, the crystal's tensor algebra and nonlinear library in `aimms/methods/`, the contract `material_laws.yaml` that the C interface and the UMAT and COMSOL generators read; see Version 2.0.6 and Version 2.0.45 |
| R3b: the database's code into the materials layer (added 2026-12-05) | 2.0.29 | #533 | released: `material_models/database/` moved to `aimms/materials/data/`, the old package an alias until stage R25; `database` no longer a class of `material_models/` |
| R6: the results layer | 2.0.7 | #537 | released: `model_builder/results/`, `geometry/io/scene_stage.py`, `scene_rendering/`, `sparse_volume/` and the shared movie scripts that import no model moved to `aimms/results/`, every old path an alias until stage R25 on `aimms.platform.module_aliases`; the registry of the models' drawings `aimms.results.drawings` reads each model's `physics.yaml` declarations as they are |
| R7: methods I (graph operators, nonlinear and automatic differentiation, time integration) | 2.0.8 | #538 | released: the methods that name no physics moved from `solvers/` into `aimms/methods/` (`graph_operators`, `sparse_linear_algebra`, `nonlinear`, `automatic_differentiation`, `include/aimms`, `time_integration` with its interface and the present integrators registered by name), every old `solvers.*` path a shim until stage R25 (`aimms.platform.moved_modules`, forwarding headers, sources and CMake files); see Version 2.0.8 |
| R8: methods II (the finite-element core, the eight MFEM solvers onto it, the build bridge) | 2.0.9 | #540 | released: the core `aimms/methods/finite_elements/core/` on MFEM; the eight MFEM solvers moved under `aimms/methods/finite_elements/` one at a time (`elasticity_and_diffusion`, the former `finite_elements`, renamed; `elastoplastic`, `thermo_viscoplastic`, `heat_conduction`, `stokes_flow`, `dissolution_phase_field`, `allen_cahn` onto the core; `layered_shell` as it is), every old path a shim until stage R25; the build bridge `aimms/platform/compiled_solver_bridge/` with the old name an alias and R2's two open items closed; see Version 2.0.9 |
| R9: the heat transport module | 2.0.10 | #543 | released: `aimms/physics/heat_transport/` with its declaration (four interfaces, the boundary features, the eleven implementations of C1); moved into it: `heat_conduction` (the enthalpy solver, H6c's coupled graph, the receding-surface kernel), `thermal_network`, `graph_heat_exchange`, `graph_joule_heating`, the cathode's surface balance and nose columns, the particles' conduction; staying with reasons: MFEM scalar diffusion, `graph_laplace`, the Z-pinch axial solver, the woven graph conduction; every lock as before; see Version 2.0.10 |
| R10: the fluid flow module | 2.0.11 | #542 | released: `graph_channel_flow` and `stokes_flow` moved into `aimms/physics/fluid_flow/` and renamed to the interfaces they implement, `channel_network` and `laminar_flow`; the module's declaration (`declaration.yaml`, three interfaces, `porous_flow` declared and not built); the channel network's Python specification; `ChannelGraph` into geometry; `graph_advection` and the cathode's and the hypersonic leading edge's own networks stay, each with its reason; every old path a shim until stage R25; see Version 2.0.11 |
| R11: the solid mechanics module | 2.0.12 | #548 | released: the MFEM J2 solid, the thermo-viscoplastic solid, the layered shell, the boundary elements, the ligament network and the corotational and curved beams moved into `aimms/physics/solid_mechanics/`; the module's declaration (`declaration.yaml`, five interfaces, `particle_contact` declared and not built, the cathode's `beam_solid_tie` a coupling feature); the laws stay in the materials layer's places; `BoundarySurface` into `geometry/representations/`; linear elasticity, the woven equilibrium, the cathode's tie and C4's second kernels stay, each with its reason; every old path a shim until stage R25; see Version 2.0.12 |
| R12: the microstructure evolution module | 2.0.13 | #545 | released: `aimms/physics/microstructure_evolution/` with its declaration (six interfaces; eleven implementations moved, three staying with their reasons); moved into it: `phase_field` (the grand-potential and sparse-grain marches, spectral Cahn-Hilliard and Allen-Cahn, threshold dynamics), `allen_cahn`, `dissolution_phase_field`, `polycrystal_oxidation` (solver S11), `vertex_march`, `surface_march`, `lattice_march`; discrete DD's march stays in its model; shims at every old path; every lock as before (Version 2.0.13) |
| R13: the mass transport module | 2.0.14 | #549 | released: `aimms/physics/mass_transport/` with its declaration (three interfaces, eight implementations); moved into it: `graph_diffusion_reaction`, `graph_mass_transfer`, `multicomponent_diffusion`, `boundary_layer_mass_transfer`; staying with reasons: the hydrogen transport of `oxidation_and_hydrides` (R15), the anisotropic reaction-diffusion march (fully coupled with kinetics), MFEM scalar diffusion; every lock as before; see Version 2.0.14 |
| R14: the thermodynamics module | 2.0.15 | #550 | released: `aimms/physics/thermodynamics/` with its declaration (four interfaces: `phase_equilibrium`, `equilibrium_maps`, `gas_equilibrium`, `aqueous_speciation`); moved into it from `solvers/deterministic/nonlinear/`: `gibbs_energy_minimization`, `gas_equilibrium`, `aqueous_speciation`; staying with reasons: the Scheil paths, the phase-field march, the equilibrium air, the chromite threshold, TiC in the melt, the reactor water, R13's ablation and interface equilibrium; every lock as before; see Version 2.0.15 |
| R15: the kinetics module | 2.0.16 | #552 | released: `aimms/physics/kinetics/` with its declaration (five interfaces, eight implementations); moved into it: `surface_kinetics`, `electrochemical_kinetics`, `oxidation_and_hydrides` (fully coupled with mass transport); the stochastic solvers moved to `aimms/methods/stochastic/` as methods of `reaction_system`; every lock as before; see Version 2.0.16 |
| R16: the damage mechanics module | 2.0.17 | #551 | released: the environmental crack growth solver moved into `aimms/physics/damage_mechanics/`; the module's declaration (`declaration.yaml`: `member_failure`, `crack_network`, `crack_growth_law`); the brittle fracture model's crack network (one user) and the members' failure inside the ligament march (locked arithmetic) stay, each with its reason; the old path a shim until stage R25; see Version 2.0.17 |
| R17: the radiation transport module | 2.0.18 | #547 | released: `aimms/physics/radiation_transport/` with its declaration (charged-particle transport built, its outputs `implantation_source/1` and `surface_response/1`, heating, displacement and transmutation planned; neutral-particle transport declared, not built); moved into it: `binary_collision` (the binary-collision approximation, its CPU, OpenMP and Kokkos kernels) and `condensed_history` (fast protons) from `solvers/stochastic/monte_carlo/`; staying with reasons: the cascade model's cases, tables, RustBCA harness and runner, the counter-based generator; He on W at 3 keV replayed bit for bit; see Version 2.0.18 |
| R18: the multiphysics layer, with the services between physics modules | 2.0.19 | #557 | released: five `services.py` modules and the declared `services:` of four modules, held by the layer rule `module_to_module` (no cycle); the 16 adapters moved to `aimms/multiphysics/adapters/` (old path a shim) and declared as coupling nodes in `couplings.yaml`; the run mode `RunMode` given to the schedule by the simulation; participants and coupled studies stay for R20 and R21; see Version 2.0.19 |
| R17b: the geometry and discretization layers (added 2026-12-06) | 2.0.30 | #553 | released: `geometry/` moved into `aimms/geometry/` and `aimms/discretization/` (meshes, Gmsh, mesh files, registry, stored meshes), the appearance library into `aimms/results/appearance/`; Gmsh only in discretization, OCP only in geometry; every old name a shim until stage R25; the allowance list 310 to 295; see Version 2.0.30 |
| R17c: the geometry module's sketcher (added 2026-12-06) | 2.0.31 | #556 | released: `aimms/geometry/sketching/` (work planes, entities, constraints and dimensions whose values are rows of a parametric design table, operations, regions with holes, the 1D, planar and axisymmetric components, the sketch document) and the C++ geometric constraint solver `aimms/methods/nonlinear/geometric_constraints/` with its Python specification; B-GM01 to B-GM04 met; see Version 2.0.31 |
| R18b: one declaration reader for the nine physics modules (added 2026-12-06) | 2.0.36 | #563 | released: `aimms/definitions/physics_declaration.py` reads both forms of a declaration with the union of the nine copies' checks; each module's `declaration.py` a thin caller keeping its names; the declarations unchanged (locked) but for fluid flow's port `velocity_field`, which names the new payload `velocity_field/1` by the author's decision (`decision:velocity-field-payload`); see Version 2.0.36 |
| R17h: CAD interaction in the model builder (added 2026-12-06, built before R17g) | 2.0.37 | | released: the GUI's mouse presets (SolidWorks by default; COMSOL, Onshape, Fusion 360, each checked against its documentation), selection of a part's bodies, faces, edges and vertices with the kernel's names and measures, context toolbars and menus of the operations that exist, and the sketch canvas on R17c's sketcher with driving dimensions as rows of the parametric design table; ten GUI-only operations (manifest 7 unchanged); see Version 2.0.37 |
| R17d: the features | 2.0.39 | | released: 17 features whose dimensions are rows of the parametric design table (primitives, extrusion's variants, holes, mirror, patterns, assemblies with their pairs and conforming unions, partition, draft, thicken, offset, defeature), names at four levels, selections, measurements, STEP with names, the sequence document's version 2 and the context menu's features (`cad_add_feature`); B-GM05 to B-GM08 met; see Version 2.0.39 |
| R17e: meshing and the meshed component | 2.0.40 | #574 | released: `aimms/discretization/meshing/`: the mesh sequence (size with nine presets, distributions, free, mapped, swept, 2D boundary layers, extrude, revolve, convert, refine, element order, copy) on named selections, the narrow mesher interface of GM-2 (in process or a separate process, the same mesh), `MeshedComponent` with quality and conversions; B-GM11 to B-GM14 met, B-GM09 and B-GM10 met but for one part each (strict expected failures); see Version 2.0.40. Open items decided by the author on 2026-12-07 and built in Version 2.0.42: the two misses accepted as limits of the mesher, the geometry's point sizes counted by default (`point_sizes`), regions named by their solids |
| R17f: the lattice branch | 2.0.43 | #577 | released: `aimms/geometry/lattice/` (a lattice in any envelope with its rows; grading by a table, an expression, a distance or a conformal map; the beam network, the channel network, the kernel and implicit solids with STL and 3MF, the meshed form; the STL entry; the cross-checks); B-GM15 to B-GM18 met |
| R17g: the model builder's geometry and mesh nodes | 2.0.47 | #580 | released: version 3's geometry node (feature sequence, sketches, named selections, the parametric design table by path) and mesh node (the mesh sequence), the compile path to a meshed component, nine GUI-only operations (manifest 7 unchanged; the opt-in extension `geometry_sequences`), the mesher's sweep among several regions, and the GUI's geometry panel, transparency, cut plane and mesh view by region and quality (vtk.js kept); B-GM19 and B-GM20 met; see Version 2.0.47 |
| R19: multiscale | 2.0.38 | #569 | released: `aimms/multiscale/` with the six scale links declared (kind, mode, range, error), the error of `eq:coarse-error` measured on each link's present locks (five met; the pinning particles' section radius 0.40 against 0.05, a strict expected failure), and the cell average as the first shared operator with its Python specification (the perforated cell computes through it, to the bit); see Version 2.0.38 |
| R20: the simulation layer I | 2.0.41 | #573 | released: `aimms/simulation/` with the environment's set-up, the catalogs (materials, material models, physics interfaces, methods, couplings, scale links, coupled studies) read by name from declarations with no model imported, steps, the solver configuration, loops and sweeps (each realization a record); `model_optimizer` moved to `aimms/simulation/optimization/` (an alias until stage R25); the four scheduled coupled studies give the schedule their run mode; see Version 2.0.41. Open items decided by the author on 2026-12-07 and built in Version 2.0.42: the strategy `sequential` for the coupled studies that run no connection, mixed run modes in a feedback loop |
| R21: the simulation layer II | 2.0.44 | #576 | released: `aimms/simulation/material_model_supply/` (use a Study through its entry point; emulate it for another system, the rows that differ as gaps; build a model by the eight steps; store in the project or prepare `material_models/<class>/<model>/` for a pull request) and `setup_proposals.py` (candidates of the numerical controls, trial runs on the default case, wall time and error against the reference, the gates by name, the record and its replay without the assistant) |
| R22: document version 3, the GUI tree | 2.0.46 | #578 | released: version 3's nodes (`model_builder/document/interface_nodes.py`), the lossless migration of every tracked document and its lowering to version 2 (the compile form, read and migrated after 2.1.0 too), the interfaces' contracts from the declarations and the applications' from `physics.yaml`, option aliases, the operations and the GUI tree with *add physics*; see Version 2.0.46 |
| R23: model groups, material models and Studies (preparation) | 2.0.58 | | first part: the decision (`decision:model-groups`), `material_models/model_groups.yaml` with its test, the three placeholders removed; second part (2.0.66): the classes' vocabularies and shared modules into `material_models/classes/`, the move tool's pseudo-group `classes`; see Version 2.0.66; the grain models' label drawings promoted to `aimms/results/grain_labels/` (2.0.67) |
| R23b: the continua group (first part, the move) | 2.0.60 | #596 | the nine models moved into `material_models/continua/` with their tests, entries, reports and movies, the old names kept until stage R25, `backend/tools/model_group_move.py` for every group; second part (each model's Studies) not built; see Version 2.0.60 |
| R23b: the continua group (second part, the Studies) | 2.0.72 | | four models' Study `reference_simulation` with its macOS arm64 lock (five await their simulation entries); every group now has its Studies; see Version 2.0.72 |
| R23a: the networks group (first part, the move) | 2.0.61 | #597 | the eight models moved into `material_models/networks/` with their tests, entries, reports and movies, the old names kept until stage R25; the move tool also rewrites the animation data's movie paths and registers a former class's moved models |
| R23a: the networks group (second part, the Studies) | 2.0.68 | | each model's Study `reference_simulation` (`studies/reference_simulation/study.yaml`) with its macOS arm64 lock, made and checked by `python -m aimms.simulation.reference_studies`; Windows, Linux and Colab locks next; see Version 2.0.68 |
| R23c: the kinetics and thermodynamics group (first part, the move) | 2.0.62 | #598 | the seven models moved into `material_models/kinetics_and_thermodynamics/` with their tests, entries, reports and movies, the old names kept until stage R25; the corrosion and phase-equilibria class checks find each model at its place; the composed registers written again (paths and hashes only); see Version 2.0.62 |
| R23c: the kinetics and thermodynamics group (second part, the Studies) | 2.0.70 | | six models' Study `reference_simulation` with its macOS arm64 lock (the arterial zinc transport awaits its simulation entry); see Version 2.0.70 |
| R23d: the microstructure group (first part, the move) | 2.0.64 | #600 | the six models moved into `material_models/microstructure/` with their tests, entries, reports and movies, the old names kept until stage R25; see Version 2.0.64 |
| R23d: the microstructure group (second part, the Studies) | 2.0.71 | | five models' Study `reference_simulation`, four with their macOS arm64 lock (the empirical models wait for a new EUROFER 97 report; the zirconium mechanical properties for a simulation entry); see Version 2.0.71 |
| R23e: the transport group (first part, the move) | 2.0.65 | #601 | the two models moved into `material_models/transport/` with their tests, entries and reports, the old names kept until stage R25; every model now stands in its group; see Version 2.0.65 |
| R23e: the transport group (second part, the Studies) | 2.0.69 | | each model's Study `reference_simulation` with its macOS arm64 lock, by the networks' method; see Version 2.0.69 |
| R24a: bundled packages (first part, the declarations) | 2.0.73 | | the distributions, each Study's requirements, the example bundles (six of nine miss what their Studies require) and the rule that the core imports no add-on; see Version 2.0.73 |
| R24b: bundled packages (second part, the packages and the jobs) | 2.0.75 | | one wheel a distribution, each bundle's folder, its completed form installed in a clean environment with its Studies held to their locks, one CI job a bundle; see Version 2.0.75 |
| R24c: the data packs and the license | next free 2.0.k | | not built (waits for the author and counsel); 2.1.0 may be released before it (the author's decision of 2026-12-10) |
| R25a: the old names' importers rewritten | 2.0.77 | | every import of an old module name rewritten to the module it is (158 in 99 files); see Version 2.0.77 |
| R25b: the Python shims removed | 2.0.78 | | the old module names frozen with the module each is, rewritten in every live file and their shims removed; see Version 2.0.78 |
| The former classes' documents moved | 2.0.79 | | each former class's README and PLAN in `material_models/classes/<class>/`, so that `material_models/` holds the five groups and `classes`; see Version 2.0.79 |
| R25c: the C++ forwarders removed | 2.0.83 | | the 236 forwarding headers and sources and the forwarding CMake files removed, every CMake file and include naming the moved path; see Version 2.0.83 |
| Every Study locked | 2.0.85 | | the empirical models' Study locked on EUROFER 97's new report and the arterial zinc transport's on its example: every model with a simulation entry has a locked Study (macOS arm64); see Version 2.0.85 |
| The materials store's last exceptions closed | 2.0.86, 2.0.89 | | the binary-collision tables (2.0.86) and the zircaloy SRCD's parameters (2.0.89) as records of the store |
| Meshing onto the sequences, M1 to M5 | 2.0.91 to 2.0.94, 2.0.101 | | the legacy settings in the sequence (M1), the conversions on it (M2), the models calling it (M3), the legacy solids on the kernel (M4), the last legacy meshes with new locks and the legacy meshing removed (M4b, M5) |
| R25d: the allowance lists | 2.0.97 | | a model reached by a literal name through `aimms/platform/named_modules.py`, read by the bundles as the import it stands for; the layer list 23 findings; see Version 2.0.97 |
| R25e, first part: the layer findings outside the meshing plan | 2.0.99 | #637 | the layer list 12 findings; shared code promoted to `material_models/classes/<class>/`, comparisons between models as coupled studies; see Version 2.0.99 |
| R25e, second part: the layer list emptied | 2.0.105 | | the mesh object in the geometry layer; the layer allowance list empty; see Version 2.0.103 |
| R25e: release 2.1.0 | 2.1.0 | | the documents as built, the whole matrix by hand, then the release |

**The author's decisions of 2026-12-06** (the plan's `sec:decisions`):

- **One physics module calling another** (`decision:physics-services`, `sec:physics-services`): state between modules
  goes through ports; a function a module evaluates inside its own solve is reached through the other module's declared
  service interface (`aimms.physics.<module>.services`, versioned, declared by the caller, acyclic, with a locked test),
  and a bundle holding the caller holds the provider. Built in R18 (2.0.19).
- **R18's open items answered** (`decision:r18-answers`, recorded in the plan's copy on #563): the coupling kinds
  `microstructure_transfer` and `species_exchange` are added; a module that serves another only a C++ header keeps a
  `services` module listing the header; the coupled studies set their run mode through the simulation node in stage
  R20; the nine declaration readers are merged into one in a stage of its own, R18b (2.0.36), before R19.
- **The geometry and meshing module** (`decision:geometry-module`, `sec:geometry-modeling`): the move of `geometry/`
  into `aimms.geometry` and `aimms.discretization` is stage R17b (2.0.30); the module is built as a stand-alone solid
  modeler and mesher delivering a 1D, 2D or 3D meshed component, in stages R17c to R17g (R17b and R17c released as 2.0.30 and 2.0.31, the rest the next free 2.0.k: the sketcher,
  the features, meshing, the lattice branch, the builder's nodes). GM-1 and GM-3 to GM-7 are working assumptions at their
  recommendations.
- **GM-2, Gmsh's license**: in on-premise distributions Gmsh runs as a separate process installed side by side with
  AIMMS, never linked or imported; the discretization layer is the one place that calls Gmsh, through one narrow
  interface (the mesh sequence in, the mesh with its named groups out), built in R17e. Since 2.0.48
  (`decision:mesher-process-default`) the separate process is the default in every install, development included
  ("separate proesses should be default"); in process only when `AIMMS_MESHER=in_process` asks for it.
- **One version sequence** (`decision:one-version-sequence`): every release, an AIMMS 2 stage or another plan's work,
  takes the next free 2.0.k when its pull request is opened, in merge order; the 1.x line is closed.
- **The payload of fluid flow's velocity field** (`decision:velocity-field-payload`): `velocity_field/1` is registered
  and named by `laminar_flow`'s output port (R18b, 2.0.36).

## Materials data

In a checkout, the database reads `data/materials/`. Ask for a record by name from Python, on the command line, or
through the stdio server with the database extra installed.

```sh
aimms-db evaluate lithium density --conditions '{"T": 800, "T_unit": "K"}'
aimms-db read-record lithium/density/expression_00
python -m aimms.materials.data.mcp_server
```

To use selected materials with an installed AIMMS, build a pack from a checkout and point the installation at the
pack directory. An installation selects one pack at a time, and a pack can hold multiple materials.

```sh
aimms-db build-pack /path/to/lithium_pack --name lithium --version 1.0.0 --material lithium
AIMMS_MATERIALS_DATA=/path/to/lithium_pack aimms-db sources lithium --property density
```

In PowerShell, set `$env:AIMMS_MATERIALS_DATA` to the pack directory before running the command. Each record has an
address and a file hash. Installed records also report the pack name and version. An ungraded source has a null
data tier.

## The layer rules today

`aimms/platform/architecture.py` gives every tracked path its layer of AIMMS 2 and reads every Python file's imports.
`python backend/tools/architecture_inventory.py report` prints files and lines per layer and the findings by rule;
`check` compares them with `validation/tests/architecture/layer_allowance.json`, which may only shrink and is empty
since 2.0.105. A new upward import, an
import between two models or between two physics modules, or a production import of a test fails
`validation/tests/architecture/test_layer_rules.py`.

## For your scripts since 2.0.2

- `from aimms.builder import Model` (and `load`, `load_document`); `aimms.Model` was a deprecated alias until 2.0.78, which removed it.
- Since 2.0.3: `from aimms.platform import user_projects, graceful_stop, checkpoint_files` (the `backend.` paths were
  removed in 2.0.78); a new model reads its parameter rows with `aimms.definitions.parameter_rows` and writes its run
  records with `aimms.platform.provenance`.
- The engine no longer re-exports the solvers: `from aimms.methods.time_integration.bdf import StiffOdeIntegration`,
  `from aimms.methods.stochastic.gillespie import GillespieDirect`, `from solvers.deterministic.pde.quadratic_tetrahedra
  import QuadraticTetrahedralSpace`, `from aimms.geometry.representations.tetrahedral_mesh import TetrahedralMesh, box_mesh`, `from aimms.discretization.mesh_files import
  read_gmsh`. A `Simulation` given no solver needs the BDF imported first (or pass `solver=`).
