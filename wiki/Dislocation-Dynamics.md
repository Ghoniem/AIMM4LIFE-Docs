# Dislocation dynamics

`material_models/dislocation_dynamics/`

The class of dislocation lines and their densities. Two models:

| Model | Path | Method | Status |
|---|---|---|---|
| discrete DD (AIMMS-DD) | `discrete_DD/` | PT–DET: deterministic coordinate flow of the line nodes, event-driven graph rewrites; cross slip and surface nucleation stochastic | ported in 0.2.0 from ENNDS application B (`application_fields/mechanics_of_materials/crystal_plasticity_dislocation_dynamics`, tag `aimms-freeze`) without a change of physics; the 10.x code of ENNDS 10.14.4 added in 0.4.3; in development |
| continuum DD | `continuum_DD/` | density-based continuum dislocation dynamics on the finite-element library | planned, phase 7 (skeleton: README, PLAN, empty `ports.yaml`) |

## Climb of discrete lines

The opt-in vacancy-climb law supplies linear and diffusion-limited kinetics and records vacancy exchange per step. [Climb law, verification and execution limits](Theory-Dislocation-Dynamics.md#vacancy-mediated-climb-of-dislocation-lines)

## The vocabulary

`material_models/classes/dislocation_dynamics/vocabulary/README.md`: the dislocation-network column of the ENNDS
mechanics-of-materials vocabulary, split by class in 0.2.0. There is no vocabulary code yet: by the promotion rule the
line objects stay in `discrete_DD/model/` (`dislocation_network.py` and `.cpp/.h`, `junction_classification.py`)
until a second model of the class needs them.

| Engine kind | Dislocation networks |
|---|---|
| state | a node, a segment (Burgers vector **b**, slip plane **n**), a loop |
| inflow | loop nucleation (Frank–Read, surface) |
| conversion | cross slip; transmission at a grain boundary |
| interaction | junction formation (b₁ + b₂ → b₃); annihilation |
| outflow | exit through a free surface |
| conserved | Σ **b** = 0 at every node (Frank's rule) |
| auxiliary variables | node positions and velocities |

## Discrete DD (AIMMS-DD)

`material_models/microstructure/discrete_DD/` (package `material_models.microstructure.discrete_DD`) is
three-dimensional discrete dislocation dynamics written on the engine's graph. The code is called **AIMMS-DD**. It
came from ENNDS, where it was called ENNDS-DD: the freeze (`aimms-freeze`) in 0.2.0, and ENNDS 10.0.0 to 10.14.4
in 0.4.3. The rest of this page lists what the code does now, what is planned, what came from MoDELib, what was
developed for it, how it compares with the established codes, and how to run it.

### Scene export and the rendered movie (1.7.4)

Since 1.7.4 a run kept with `OUTPUT.animation_states` is exported as a scene stage
(`postprocessing/scene_export.py`, the scene export `dislocation_network`; [Geometry-IO](Geometry-IO.md)): the network's
unique segments as two-point curves (never one curve a loop, which would draw a junction twice) with the net Burgers
vector, the glide plane, the slip family, the loops, the junction, annihilated and prescribed flags and the march's
vertex velocities; the pinned vertices; a pillar's body. The kept state of the compiled march now holds those
velocities (the solver's rate at the snapshot, copied read only; with the option off a run writes what it wrote
before), and `states.json` the units of length and velocity. The display layer carries the MP4's colors by glide plane
and Burgers vector, junctions red and wider, tubes 4 b wide, nothing magnified. A run in reduced units is written in
b, said in the stage and the caption. The `closed_source` Frank-Read source's 501 states were rendered with Cycles as
a turning movie, which was removed from the repository (author decision 2026-11-13: the tracked movies are the ones made the
original way; the model's Frank-Read movie is `frank_read_source_copper_absorbing.mp4`, [Animations](Animations.md)).

### Since 0.4.3

Release 0.4.3 brought the 10.x discrete DD of ENNDS 10.14.4 into AIMMS, with no kernel, parameter
or lock changed (plan: `docs/development_plans/dislocation dynamics/Architecture/ennds_10_migration.md`). It added the GPU work
packages WP1 to WP10, the domain decomposition of the force evaluation (with the MPI executable
`dislocation_dynamics_march`), the junction plan J4 to J8 and Phase F (the network declared to the engine, loop
absorption at a stated radius, the 10 b rule of junction strength, the F8 acceptance record that closes stages B3
and B4), the tungsten cross-slip law, relativistic drag, the population step, subcycling, the eigenstrain
coupling, the pillar standard and the zirconium pillar studies; 30 new test modules; and the DD papers and plans of
ENNDS 10.x. Four pages give the detail:

| Page | What it covers |
|---|---|
| [Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md) | junction names, multijunctions, yield surfaces, interaction coefficients; the network declaration, loop absorption, the 10 b rule, the F8 acceptance record |
| [Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md) | the pillar standard, the zirconium pillar and cell studies, the tungsten cross-slip law, relativistic drag, the population step, subcycling, eigenstrain coupling |
| [Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md) | the GPU plan WP1 to WP10 on Kokkos devices |
| [Domain Decomposition](Dislocation-Dynamics-Domain-Decomposition.md) | the force evaluation divided among domains, threads and MPI ranks |

Sources for this page: the model's `README.md`, `APPLICATION.md`, `PLAN.md`, `physics.yaml`, `ports.yaml` and
`model_card.yaml`; the plans in `docs/development_plans/dislocation dynamics/` (`basic plan/ENNDS_Dislocation_Dynamics_Plan.pdf`,
`scaleup/ENNDS_Dislocation_Dynamics_Completion_and_Scale_Plan.pdf`, `acceptance/DISLOCATION_DYNAMICS_NOTEBOOK_PLAN.md`,
`acceptance/DISLOCATION_DYNAMICS_ACCEPTANCE.md`, `PHASE_F_AND_J_PLAN.md`, `ennds_10_migration.md`); the model's
`simulations/PILLAR_STANDARD.md` and `simulations/README.md`; the provenance record
`docs/development_plans/applications/modelib_provenance.md`; and the reports in
`docs/Papers/crystal_plasticity_dislocation_dynamics/`.

### The idea

| Object | In the graph |
|---|---|
| dislocation node | vertex, with a position and a kind (discretization, physical, pinned, boundary) |
| segment | directed edge, with a glide-plane normal in Miller indices |
| loop | cycle, with an integer Burgers vector in units of a/2 |

A segment's Burgers vector is not stored. It is `L @ beta`, the sum of the Burgers vectors of the loops that traverse it, so Frank's rule is the integer identity `D L = 0` (`D` the incidence matrix, `L` the loop matrix). Every rewrite of the graph keeps it, and every run reports it: the residual is zero, not small.

### 1. Current features

Status words: **validated** means a test compares the feature with an independent reference; **runs** means it executes with its conservation checks but has no external comparison yet.

#### Crystals, materials and elasticity

| Feature | Status |
|---|---|
| Face-centered cubic crystals, twelve {111}<110> systems; body-centered cubic crystals, twelve {110}<111> systems | validated (integer lattice arithmetic) |
| Isotropic linear elasticity with the non-singular core of Cai et al. (2006) | validated against Hirth and Lothe's closed forms (1e-8) and MoDELib's kernel (2e-10) |
| Anisotropic elasticity (`MATERIAL.elasticity="anisotropic"`): Mura's line integral with Barnett's angular integral, added to the isotropic field as a regularized correction | validated against Kelvin's Green's function (1e-16), finite differences (1e-10), the isotropic kernel on a closed loop (1e-5), the Stroh solution for <110> lines in copper (4e-4 screw, 2e-3 edge) and the <110> screw closed form (1e-15); report *Anisotropic Dislocation Dynamics* |
| Named materials (`MATERIAL.name`, files in `parameters/`): copper, iron, tungsten, `tungsten_li2026`, zirconium, `zirconium_li2023`, `zirconium_akhtar_fit` (a kink-pair law refitted to Akhtar and Teghtsoonian's measurements for the zirconium cell runs; not a measured set), which set the structure, Poisson's ratio and the screw-to-edge drag ratio; the march runs in reduced units (b, μ, B/μ) | runs; the copper, iron and tungsten values from MoDELib's material files |
| Hexagonal crystal frames: `MATERIAL.crystal_frame` (`"c_along_z"`, or `"c_along_x"` with z = [0 1 -1 0], for a pillar loaded where prismatic slip has a Schmid factor) and `MATERIAL.crystal_rotation` (any orientation, nine numbers) | runs; used by the zirconium pillar studies ([Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md)) |
| Linear viscous drag, blended between edge and screw | validated (τb/B) |
| Relativistic drag (`MARCH.velocity_limit = "relativistic"`, `model/mobility_laws/relativistic_drag.py` and `.h`): a smooth limit at the shear-wave speed, $`v = v_{\rm free}/\sqrt{1+v_{\rm free}^2/c_s^2}`$, in place of the hard cap (2026-10-20) | validated against its specification (`test_population_step.py`); an option, the default stays `"hard"` |
| Kink-pair laws of zirconium for prismatic and basal screws (Li et al. 2023, Table A1), with a screw capture angle | validated against the paper's table and curves (`test_zirconium_prismatic_basal.py`) |
| MoDELib's kink-pair mobility for the screw dislocations of body-centered cubic metals (`MATERIAL.mobility="kink_pair"`): thermally activated below the athermal temperature, with the non-Schmid stress ratio of Po et al. (2016), blended with the viscous edge law by the character | validated against the law's formula on long straight screw and edge lines (3 %); its nodal form (the glide force per length as the resolved stress, the non-Schmid terms from the external stress) is ENNDS's |

#### Forces

| Feature | Status |
|---|---|
| Peach–Koehler nodal forces by composite Gauss–Legendre quadrature | validated (parallel edges 1e-8; closed loops) |
| Cancellation-free evaluation of the segment stress (`"split_at_foot"`) | validated: keeps plane strain at 1e-10 where the direct form loses it at 1e-2 |
| Distance-graded quadrature (`force_near_field_factor`) | validated: changes the largest force by 6e-15 |
| Truncation at a distance (`force_distance_cutoff`), linear neighbor search | validated against the full sum |
| Spectral far field of a periodic cell (grid solve by FFT plus a near-field bracket), every image included | validated against a direct image sum (4e-6) |
| Boundary elements: the far field of the boundary sources by the same multipole expansion, a matrix-free GMRES form (for meshes the dense factorization cannot hold; slower below 1e4 nodes), and discontinuous linear elements (0.96 to 0.995 of a bending stress where constant elements carry 0.39 to 0.78) | verified against direct integration, the dense factorization and a finite element solution |
| Multipole far field, refinements: the dual tree's cell-to-cell transfer by total order (5.8 to 7.6 times fewer products at orders 4 to 6), the order of each expansion from its terms (`multipole_tolerance`, a bound per expansion), the octree kept between evaluations (measured to buy nothing: the build is under 1 % of an evaluation; off), the target tree's expansions in Kokkos device form (host spaces only; never run on a graphics processor), and the moments as output (`solver.multipole_cells()`, `coarse_grained_fields.py`: Nye's tensor and the higher moments per cell, the lattice of a level, the window statistics of the statistical projection plan) | verified against direct summation and the host form; every default bit-identical; no physical result |
| Analytic half-space image of every loop (a regular kernel from Mindlin's solution, the loop's cut integrated; the free surface's singular part carried analytically) with the residual by boundary elements or by the engine's finite elements (`DOMAIN.image_singularity = "half_space"`, `finite_element_image_field.py`) | verified: the free-surface condition to 1e-6, the screw's image force mu b^2 / 4 pi d within 2 %; the four pillar runs are an exercise, not a result |
| Multipole far field in open space and finite bodies (Wang, Ghoniem and LeSar 2004, on an octree; `MARCH.far_field = "multipole"`) | verified against direct summation: whole nodal force within 7e-4 of the largest at order 4 (target tree, N log N) and 6e-5 with cell-to-cell local expansions (`multipole_traversal = "dual_tree"`, faster from about 1e5 segments); also used for the image tractions and the kink-pair stress; pillar runs with it are an exercise |
| Applied stress: resolved shear on a slip system, axial stress along a direction, a tensor, or an affine field | validated |
| Near field completed (plan item S2): neighbor lists kept across force evaluations with a skin and rebuilt when a segment end has moved half the skin (`MARCH.neighbor_lists = "kept"`, `neighbor_skin`), a Morton ordering of the segments at every rebuild (`edge_ordering = "morton"`), a batched quadrature loop (`force_loop = "batched"`) | validated: the kept lists and the batched loop give the fresh search's forces to the bit; the Morton ordering within 1e-12; no speed-up measured beyond the scatter under shared load |
| Distributed memory (S6, stage B7): the force evaluation divided among domains by recursive bisection of equal work with a ghost layer one cutoff thick, the graph replicated and marched on every rank, the per-segment forces gathered through one message layer (threads in the library, `MARCH.domains`; MPI in the executable `dislocation_dynamics_march`), re-partition as migration and rebalancing, checkpoint and restart | validated: within 1e-12 of the single-domain kernel and identical between numbers of domains; two MPI ranks equal two threads to the bit; a restart reproduces the march to the bit; scaling measured on one shared machine only ([Domain Decomposition](Dislocation-Dynamics-Domain-Decomposition.md)) |
| Eigenstrain coupling to the engine's finite elements (M6, stage B10): the slipped area deposited on the elements (`model/eigenstrain_coupling.py`, `LinearElasticity.set_eigenstrain`), the image stress of a finite body as the difference of two solves on one mesh, handed to the march | runs; a loop in a box recovers its stress with an error falling from 0.73 to 0.26 of the largest stress as the elements shrink from 40 to 16 b (about first order); the pillar image within 0.5 of the boundary element image; no run uses it ([Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md#eigenstrain-coupling-to-the-finite-elements)) |

#### Motion and time integration

| Feature | Status |
|---|---|
| Nodal velocity solve and consistent (Galerkin) drag solve, with glide constraints | validated |
| Heun's method with error control, cut at the first swept contact | validated (second order) |
| Linearly implicit step for the short-range forces (ROS2, matrix-free) | runs; checked on one configuration, not for production |
| Remeshing: uniform or curvature-adaptive | validated (closure, length bounds) |
| Load control: constant stress, constant stress rate, a stress history table; strain-rate control of a periodic cell | validated (Orowan's relation within 0.1 %; the table within 1e-12) |
| Subcycling of the near group (stage B9; Sills, Aghaei and Cai 2016, two groups): `integrator = "subcycling"`, the near group at `short_range_radius` substepped, the far group held over a global step of Heun's length; open space or a periodic cell; viscous drag | runs; with the near group at the force cutoff it is the Heun march to the bit; measured once on a small forest cell (105 segments: 2.3 to 5.2 times less wall time, plastic strain within 1.6 %); an option, not a default (the author's decision of October 9 delays its use) |
| The population displacement step (`MARCH.f_pop`, `model/population_step.py` and `.h`, 2026-10-20): the step set by a quantile of the vertex speeds, the selected vertex and every faster one moving exactly `max_displacement` | validated against its specification (`test_population_step.py`); on one zirconium pillar the same stress–strain curve as the standard's march within 1 to 3 % but three to four times slower in flow, so the pillar standard keeps its march (author, 2026-10-21); an option |
| The unloaded relaxation before a run: `MARCH.relaxation_stop` (`"steps"`, or `"plateau"`: the line and junction lengths inside the body each change by less than `relaxation_tolerance` of the line over `relaxation_window` steps), `relaxation_chunk`, `relaxation_temperature` | validated (`test_pillar_standard.py`); the pillar standard's relaxation |
| The pillar standard (`model/pillar_standard.py`, `simulations/PILLAR_STANDARD.md`, author 2026-10-17): one setup of geometry, junction-network start, relaxation, march, reactions, cross slip, surfaces and loading for every pillar | its values held in both pillar studies (`test_pillar_standard.py`); no run under it compared with a paper ([Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md)) |
| The two-clock march for laboratory strain rates under a thermally activated law (fast relaxation phases, slow steps of the waiting screws), with a limit on the thermal factor for what counts as waiting and a rest criterion on the speeds (2026-10-15) | checked on one screw and a cell of screws; on a network every fast phase rests and the slow step reaches 1.2e-6 s, two to three decades short of the laboratory clock |
| The carrier share of the strain rate: the share carried by the waiting screws against the drag-limited motion, recorded by every run (2026-10-14) | validated (a straight screw: 1; the parts sum to the march's rate to 1e-6) |

#### Reactions

| Feature | Status |
|---|---|
| Swept (continuous) contact detection between moving segments | validated on a constructed crossing |
| Annihilation by reconnection; partial collinear annihilation | validated |
| Junction formation by Frank's criterion in integers, or by the whole elastic potential | validated: Lomer and glissile junction lengths within 3 % and 6 % of the line-tension model where it predicts a substantial junction |
| Junction zipping and dissolution; a ternary reaction in body-centered cubic crystals | validated against the locked outputs of the Python reference, which was removed on 2026-10-15 |
| Energy-selected splitting of multinodes | in the C++ march (both direction searches); the candidates and graph equal the locked outputs of the (removed) Python reference on degree four, six, eight and a sessile ternary junction; selection by the whole potential at a finite separation, not ParaDiS's maximum power; not validated against a published result |
| Junction names by geometry (BCC) and by family (HCP); the ternary reaction under Frank's rule (`REACTIONS.multijunction_criterion = "frank"`, an option); yield surfaces of twelve reactions on four rays; interaction-coefficient study (2026-10-15) | names are data; the strengths are 0.05 to 0.88 of the line-tension model's, a ratio to a model and not an agreement; the ternary strength and every interaction coefficient are not yet results ([Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md); [report](../media/docs/Papers/crystal_plasticity_dislocation_dynamics/junction_plan_completion.pdf)) |
| Junction overlap (`REACTIONS.junction_overlap`: `"formed"`, `"refused"`, `"by_crystal"`, the default since ENNDS 10.x: refused in BCC and HCP crystals, formed in FCC); an annihilation is also refused where an annihilated stretch of the same loops already covers the line (the fix of the collinear knot, 2026-10-17) | validated (`test_junction_overlap.py`) |
| Junction strength measured with segments of at least 10 b (author, 2026-10-21; `studies/junction_strength.py` refuses shorter) | the Lomer strength converged in loading rate (1.1 to 2.7 % a halving) and between 10 and 14 b (0.6 and 2.3 %); `test_junction_strength_convergence.py` |
| Loop absorption at a stated radius (`GlideControls.absorption_radius`, `absorption_center`; C++ march; open space only): a free piece wholly beyond the radius is removed as a rewrite (2026-10-21) | validated (`test_loop_absorption.py`); defines the emission period of a source at 500 b |
| Cross slip of screw chains by a deterministic force rule | validated on a screw dipole (the critical height within 8 %) |
| Thermally activated cross slip from the material file (`REACTIONS.cross_slip = "thermally_activated"`): zirconium's prismatic–basal barriers (Li et al. 2023) and, from 2026-10-17, tungsten's law in `parameters/tungsten_li2026.json`; the real clock (`REACTIONS.cross_slip_clock = "real"`: a draw over each quiescent jump) | validated against the law's formula (`test_cross_slip_clock.py`, `test_zirconium_prismatic_basal.py`); tungsten's parameters are provisional estimates, not a validated law |

#### Domains and initial microstructures

| Feature | Status |
|---|---|
| Infinite crystal | validated |
| Periodic orthorhombic cell: lines react with images, their own included, and may thread the cell | validated |
| Frank–Read sources (open, or closed by fixed return arms), several in one network, each at a position on a slip system | validated: a source pair forms one Lomer junction on the line of the two planes (2e-13 b) |
| Random glide loops; random threading lines of a periodic cell (the forest, with a relaxation stage before loading); a prismatic hexagon | runs; the notebook's forest preset equals the forest study exactly |
| Interstitial loops imported from the EUROFER 97 cluster dynamics, through the exchange file (`MICROSTRUCTURE` entry `imported_loops`, preset `irradiated_iron`) or, since 0.4.0, the typed port `initial_loops`: 1/2<111> loops glissile on their glide prism, <100> loops sessile | validated for the loops themselves (area, planes, closure, the sign and size of the central stress) and for the counts; loops below about 2 nm and cavities are left out and reported; reactions with a gliding line not compared with any reference |
| A cylindrical micropillar (`DOMAIN.kind="cylinder"`): vertices stop on the free surface and glide along it, segments along the surface become the virtual closure of their loop (MoDELib's construction, so every loop stays a closed cycle), the image stress of the free surface by the boundary element method of `solvers/deterministic/pde/boundary_elements` (El-Awady's superposition), single-arm sources, strain-rate control on the body's volume, and the deformed shape from the slip steps of the loops that left (2026-10-10) | validated: the virtual closure keeps every loop one closed walk with its surface vertices on the surface (1e-9); the loop displacement field gives the stress kernel through Hooke's law (2e-3) and jumps by b across the slipped area; the image field of a coaxial screw is a pure twist with Eshelby's sign, 0.65 of his magnitude with 40 x 40 elements (the constant elements' first-order convergence on torsion, recorded as a limitation); the 900 K tungsten case of Li et al. (2026) run with and without the image stress: report *Micropillar image stress* |
| Pillar starts for any crystal (`MICROSTRUCTURE` entries `pillar_junction_network`, `pillar_screw_lines`, `prismatic_glide_loops`): straight lines from surface to surface with built junctions (`b₃ = b₁ + b₂` on the line where the planes meet), closed outside by virtual routes | validated: the junctions obey Frank's rule and lie on their planes (`test_pillar_junction_network.py`) |
| Zirconium in periodic cells and pillars under held-stress ladders (`studies/zirconium_forest_hardening.py --structure glide_loops`, `studies/zirconium_pillar_ladder.py`), with the share of the strain rate carried by the waiting screws recorded (`model/carrier_share.py`) | the cells flow at their kink-pair law plus 0.35 to 0.65 MPa; the pillars flow at every level; nothing validated ([Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md)) |
| Surface nucleation in a micropillar (`DOMAIN.surface_nucleation`, 2026-10-11): thermally activated half loops at sites on the side surface, the rate from the local resolved stress (linear or barrier closure), seeded Poisson draws; loading through a machine of finite stiffness (`LOADING.machine_stiffness_ratio`); the quiescent jump of the elastic intervals (`MARCH.quiescent_speed`); every exit recorded as a slip step, with a ledge factor on the site stress and the image field on the moved surface mesh as options; single-arm sources that keep turning about their pin | validated against their formulas: the rate to round-off, the Poisson counts, the machine relation to 1e-9, the nucleation stresses of the jump against the survival function (Kolmogorov distance within the 1 % point), a source that turns more than three times; the runs are an exercise with a chosen prefactor |
| Nucleation avalanches (2026-10-12): the site stress averaged over a nucleus, a ledge on the applied stress alone, a clearance for new loops; the loading control of Cui, Po and Ghoniem (2017), Eq. (1) (`machine_stiffness_ratio`, `open_loop_stress_rate`); bursts identified as in that paper (`avalanche_statistics.strain_bursts`) | one loop at 400 MPa relieves 4.4, 1.47 and 0 MPa under strain control, alpha = 0.5 and stress control; three 8-hour runs: bursts fewer and larger as the machine softens, almost no nucleation; a basis for validation, not a validation |
| Precipitates, voids, bubbles and point defects (`inclusions=` on the solver, 2026-10-11): Eshelby's spherical inclusion with misfit, other moduli (the equivalent inclusion; cell by cell where a dislocation's field is not uniform over the sphere) and gas pressure; force multipoles for point defects after Seif's thesis; impenetrable particles passed by the Orowan mechanism | fields validated (Eshelby, Goodier, the Gerold force, the series of Gavazza and Barnett within 2 %, Seif's tables); critical stresses of rows reproduce the published forms and trends but are 0.55 to 0.83 of the published values (one period of the row); very soft precipitates and voids did not finish; not in periodic cells |

#### Accounts kept during a run

- Integer closure of every cycle after every rewrite.
- The slip balance: glide flux plus the area transferred by each rewrite equals the change of the network's area content (residuals near 1e-10 of the flux).
- Optionally the elastic energy and the drag work, with an independent balance residual.
- The network declared to the engine (item F3, `model/network_declaration.py`): vertices by kind and degree,
  segments, and the 13 rewrites of the C++ march as transitions with zero kernels; a run records only declared
  rewrites, and the handshake identity and Frank's rule are checked in integers at every step
  (`test_network_declaration.py`). See [Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md).

#### Software

- **The solver is C++** (`model/glide_march.cpp` on `model/dislocation_network.cpp`), bound with pybind11. Python builds the initial network and reads the result. The Python solver modules that once specified it were removed on 2026-10-15; the tests compare the C++ solver with locks of their outputs (`validation/tests/microstructure/discrete_DD/reference/python_solver_*.npz`, with a manifest of the commit and hashes that made them), with analytic references and with internal balances. `MARCH.solver="python_reference"` and `engine="python"` raise an error that says so.
- **Parallel execution.** OpenMP loops, or the same loops through Kokkos on a host execution space (`MARCH.execution = "kokkos"`; Serial, Threads, OpenMP). The two give identical bits, and so do the Visual C++ and Clang builds. The force quadrature also exists in device form (`"kokkos_device"`: flat arrays and a device-callable segment stress); it gives the same bits on host spaces and has not yet been built for a GPU. In a periodic cell the spectral far field's grid part (deposit, radix-2 transform, Fourier-space stress, read-back) also runs as Kokkos kernels under both Kokkos executions (step K2); Kokkos's Serial space gives the native bits, and the deposit has two strategies, `colored` (deterministic, the default) and `atomic`. Step K3 adds the march's vector operations, the nodal and Galerkin velocity solves, the swept contact search and the short-range force in the same way (`model/march_operations.h`); the graph stays in the memory of the space and is copied again only after a reaction. Tested on Serial and OpenMP; not built for a GPU. Step K4 adds `MARCH.execution_space` (`"serial"`, `"openmp"`, `"threads"`, `"cuda"`; unset keeps the defaults, bit for bit): the Kokkos space of all of these kernels chosen by name, checked against the spaces the build holds (a missing one, `"cuda"` on a CPU build included, raises a `ValueError` that lists what the build has), refused with `"native"`, and recorded with the Kokkos version, the backends and the thread count in the run's provenance.
- **GPU acceleration (WP1 to WP10, October 2026).** The GPU plan (`docs/development_plans/dislocation dynamics/scaleup/GPU_Maximum_Acceleration_Plan.md`) put the dislocation dynamics step on a Kokkos device in ten work packages. WP1 to WP7 (October 16 and 17) were built with `nvcc` and measured on a Colab A100 (CUDA 13.0, parity arithmetic `-fmad=false`): the network and the quadrature layout kept on the device, the force lists, the step and image fields inside the force kernel, the velocity solve and the Heun stages, the stress at the nucleation sites and the collision candidates. A step of the 900 K reference pillar fell from 0.260 s to 0.0295 s, of the 300 K pillar from 0.577 to 0.052 s and of the 2.5 micrometer pillar from 0.275 to 0.061 s, with every array of a 200-step march equal to the native march's (`gpu_measurements/wp7/`). WP8 to WP10 (October 21) are built and checked on host spaces only (Kokkos Serial and Threads on an Apple M3) and have NOT been compiled for or run on a GPU; each has a Colab notebook for its A100 measurement. WP8, the periodic forest: the near field with the exact or tabulated smooth kernel in device form, a spectral deposit gathered per grid point in the native order (no atomics), and the grid kept on its space between calls; a 200-step copper forest march equals the native one in all 47 arrays. WP9, several runs on one GPU: `studies/concurrent_pillar_runs.py` starts pillar runs as separate processes with their own threads, device options and GPU-sharing settings (MPS recorded, never assumed), and checks every run against the same run started alone; on host spaces they are equal to the bit. WP10, image stress: the tractions at the boundary elements, the boundary solution's stress at the vertices, sites and load field, and the analytic half-space image, in the host's summation order (the back-substitution stays on the host, under 1 % of an update); a 200-step image-stress pillar march is the native one to the bit on Serial, and on Threads in every array but the power sum `energy_rate`. Every option is off by default and the default path is bit-identical. Since 0.4.3 the Colab notebooks clone AIMMS `main` (secret `AIMMS_TOKEN`). Detail: [Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md).
- **The build.** `model/CMakeLists.txt`, built through `solvers/compiled_solver_bridge` by `simulation_driver.build()` (`model/application_paths.build()`) into `build/`: the pybind11 module `compiled_kernels`, with OpenMP when available. Kokkos execution spaces need a build with `GSD_KOKKOS_BACKENDS` (`model/kokkos/`); the CUDA kernels are built only with `GSD_ENABLE_CUDA=1`. The standalone march executable `dislocation_dynamics_march` links MPI when the optional library is found (`backend/libraries/manifest.yaml`, entry `mpi`: the system's Open MPI, MPICH or Microsoft MPI) and otherwise runs its domains as threads. Every in-process C++ module is built with `default_toolchain()` (Clang unless `GSD_CXX_COMPILER` names another; since 0.4.3).
- **Run description.** Seven dictionaries: `MARCH`, `REACTIONS`, `DOMAIN`, `MICROSTRUCTURE`, `LOADING`, `MATERIAL`, `OUTPUT` (below, and in `physics.yaml`). Each run writes a timestamped directory with its provenance.
- **Measured cost.** One force evaluation takes 41 microseconds per segment on one thread and 4 on sixteen with a cutoff, from 1,000 to 100,000 segments. The periodic far field gives the forces of 100,000 segments in 17 s on sixteen threads. A 10,000-step Frank–Read run takes 75 s.

#### What the code has not shown

- **No strain-hardening result.** Forest-hardening trials reached about 0.1 b√ρ of plastic shear and no flow stress.
- **No validated zirconium stress.** The comparison with the measured critical stresses of prismatic slip (78, 294, 623 K) was rerun in October 2026 on periodic cells of straight screws and glide loops and on pillars, with the carrier share recorded (`zirconium_screw_cell_flow_stress.pdf`, `zirconium_cells_and_pillars.pdf`; the earlier `zirconium_plan_completion.tex` and `zirconium_crss_against_temperature.pdf`). The cells flow at their kink-pair law plus 0.35 to 0.65 MPa (14.0 MPa at 294 K with Li et al.'s law against 10.9 measured; the refitted law's agreement at 78 and 294 K is built into the fit); the pillars flow at every level and give only upper bounds; none is a validation. The zirconium pillars under the pillar standard reached 0.27 % (298 K) and 0.21 % (923 K) total strain and have not been compared with Li et al. (2023). The first athermal forest run of zirconium gives a coefficient with no measured value to compare it with.
- **No multijunction strength and no interaction coefficient.** The ternary cases of J5 did not reach their strength, and seed 0 of the J8 cells stopped unleveled ([Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md)).
- **The Frank–Read rows rest on the author's definitions.** Foreman's coefficient from the slope of the critical stress is 4.7 % low (edge) and 3.3 % high (screw), from two lengths, and was declared met; the emission period is defined with loops absorbed at 500 b and is 8 to 9 % longer at 1,000 b (F8 acceptance record).
- **Finite bodies only as cylinders**, with a dense boundary element solve: the image field's global torsional mode converges at first order (0.65 of Eshelby's twist at 40 x 40 side elements) and the image force within about one element of the surface is not resolved. The stress identity is not converged within a quarter of an element of the surface, so the image stress is evaluated no closer than half an element (2026-10-11). The micropillar runs are a first exercise, not a validation against Li et al. (2026); the nucleation runs use a chosen prefactor, a strain rate a hundred times the paper's and a pillar half its diameter.
- **No partial dislocations, no climb; anisotropic elasticity in open crystals only.** Anisotropic elasticity (2026-10-09) is not available in periodic cells (the spectral far field is isotropic) nor on the device kernel, and its non-singular core is a construction (the isotropic Cai field plus a regularized anisotropic correction), not a published model. Hexagonal crystals have perfect <a> and <c+a> dislocations with viscous drag only; their junction products are named by family as data (2026-10-15) but the march does not tell them apart, and threading-line forests are built for cubic crystals only.
- **GPU runs on one A100 session only.** WP1 to WP7 of the GPU plan were measured on a Colab A100 with parity arithmetic (the 900 K pillar step 8.8 times faster than the native one, every array of 200 steps equal); WP8 to WP10 (forest, concurrent runs, image stress) are checked on host spaces only and have not been built for a GPU; no simulation result has been obtained on a GPU yet; the multipole far field's device sum has not been run on one.
- Two comparisons of the C++ march with the Python reference missed their 1e-10 criterion on the Windows build. The reference was removed on 2026-10-15; the comparisons are now with its locked outputs, with tolerances set by what the lock allows on each platform.

### 2. Plans

| Area | Planned | Where |
|---|---|---|
| Notebook | imported zirconium microstructures (the hexagonal crystal is there; the importer for its loops is not); an obstacle model for loops below the line resolution and for cavities | notebook plan, §7c |
| Kokkos engine | steps K2 to K4 are in the code and tested on host spaces; the device paths of the GPU plan were measured on an A100 for WP1 to WP7 only, and the forest, concurrent-run and image-stress paths (WP8 to WP10) are not yet built for or run on a GPU | notebook plan, K1 to K4; [Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md) |
| GPUs | the A100 measurements of WP8 to WP10 (`studies/colab_a100_wp8.ipynb` to `_wp10`); production campaigns on the device, several runs per GPU (WP9) | GPU maximum acceleration plan; [Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md) |
| Time integration | settled for now (author, 2026-10-09): the march of fixed step length, the fastest vertex moving 10 b per step (6 b under the pillar standard). The two-group subcycling is built as an option (stage B9); its use, the groups by distance with their own steps and a production implicit step are delayed until the forest runs show whether they are needed. The population step stays an option (author, 2026-10-21) | scale plan, S4 |
| Hardening targets | interaction coefficients, the forest test, tensile tests of copper along [001], [111] and [112], stage II hardening, and a second reference from the ParaDiS copper database | scale plan, H0 to H5 |
| Acceptance closed (author, 2026-10-09) | The flexible dipole's shape: meshes agree within 0.0005 h beyond 400 b of the pins (budget 0.01 h). The line within about 100 b of a pinned corner depends on the mesh and is not a result; the dipole's passing stress was not measured | acceptance record |
| Acceptance of B3 and B4 (author, 2026-10-21) | Every row of V2 and V3 with its test (F8 acceptance record). Foreman's critical stress, the junction maps and lengths: declared met as recorded (edge slope 4.7 % low, 11 of 18 maps beyond one cell, lengths 7 to 36 % from the line-tension model). The emission period: defined with loops absorbed at 500 b. Junction strength: converged in rate and between 10 and 14 b, segments of at least 10 b. The periodic dipole rests at 45.05 degrees; the energy identity holds at second order. The native MoDELib binary junction is not made (author) | `docs/Papers/crystal_plasticity_dislocation_dynamics/f8_acceptance_record.pdf` |
| Network declaration (F3, 2026-10-21) | done: `model/network_declaration.py`: vertices by kind and degree, segments, the thirteen rewrites as transitions; Frank's rule and the handshake identity checked in integers at every step | `test_network_declaration.py` |
| Phase F (status of 2026-10-22) | complete: F1, F3, F4, F6, F8 done or met; F2 baseline recorded (`march_profile.json`; a rerun within 10 % not shown); F5 closed by the author; F7 decided (the disk lock bound to Windows x86-64) | `PHASE_F_AND_J_PLAN.md` §0 |
| Pillars and zirconium | test the surface mechanism of the zirconium pillars and decide a surface law; a watchdog against junction tangles; reach a strain of $10^{-3}$ with the two-clock march; more seeds; compare a pillar run of the standard with Li et al. (2023) or (2026) | `zirconium_cells_and_pillars.pdf`, `PILLAR_STANDARD.md` §6 |
| Junctions (status of 2026-10-22) | the multi-junction's strength against its binaries (J5, a longer or slower ternary run); eight rays per yield surface (J7); the maps of the mixed BCC geometries and {110}–{112} pairs, and Wu et al.'s seven zirconium cases with their ranking (J4, J6); a separate drag for {112}; interaction coefficients run to a flow stress with seeds and densities (J8, H1 to H3), which waits on two author decisions (a moving or static forest; the compute) and on WP8 measured on an A100 | `PHASE_F_AND_J_PLAN.md` §0; [Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md) |
| Crystals and mobility | for hexagonal crystals: the families of junction products, a kink-pair law for prismatic and basal screws, partials and stacking faults; a thermally activated mobility law for body-centered cubic screws; a drag of their own for {112} planes (the planes exist, `MATERIAL.slip_families`, with the {110} drag) | stage B5, item M7 |
| Finite bodies | micropillars in three steps (notebook plan, §7e): surface exit with closed circuits and no image stress; image stresses through the engine's finite elements or boundary elements; platen loading | stage B6 |
| Physics beyond glide | calibrated parameters for the stochastic cross-slip rule (it is built; its rate, activation volume and stage-III stress are inputs); climb from the zirconium cluster dynamics by data exchange; anisotropic elasticity; glide-plane noise, grain boundaries and inclusions | items S5, M2, M8 to M10; stage B10 |
| Scale | the domain decomposition of the force evaluation is built (S6, threads and MPI on one machine); its scaling targets (efficiency 0.8 to 64 processes) not measured, and the periodic near field, multipole far field, image fields and rewrites not distributed; runs of 1e5 to 1e7 segments; hierarchical matrices for the boundary element system | scale plan, S3, S6, S9; [Domain Decomposition](Dislocation-Dynamics-Domain-Decomposition.md) |
| Data-driven kernels | mobility learned from atomistic data, with exported weights | stage B9 |
| Software | a standalone executable; checkpoints | application notes |

### 3. What comes from MoDELib

MoDELib (`github.com/MechanicsOfDefects/MoDELib`, v2.2.0, commit `e8f7238`), by G. Po and coworkers, is used with G. Po's written permission of October 1, 2026 and full acknowledgment ([License and permission](License-and-Permission.md)). The plan lists 123 MoDELib files as candidates for porting. **One kernel has been ported so far.**

| In `discrete_DD/` | From MoDELib | What was taken |
|---|---|---|
| `model/segment_stress_field.cpp`, `.h` | `src/DislocationDynamicsBase/StressStraight.cpp`, `nonSymmStress_kernel` (G. Po; Y. Cui in the 2018 copyright line) | the arrangement of the closed form of Cai et al. (2006) for the stress of a straight segment. AIMMS-DD adds the cancellation-free evaluation and keeps MoDELib's as `"direct"` |
| `model/mobility_laws/viscous_drag.py` | the `edgeScrew` blend of two `viscousDrag` laws | the form of the law (Po et al. 2016), not code |
| `parameters/copper.json`, `iron.json`, `tungsten.json` | `Library/Materials/Cu.txt`, `FeCrAl_Fe.txt`, `W.txt` | numbers: Burgers magnitude, shear modulus, Poisson's ratio, drag coefficients |
| locked references in the validation folder | MoDELib's own outputs, made in a scratch build | `modelib_segment_stress.npz` (200 segments, 20 points, 3 core widths) and three short runs, as test data |

Everything else on this page is AIMMS-DD's own code, written in ENNDS up to the freeze and on to 10.14.4, and carried into AIMMS without a change of physics. Two designs follow MoDELib's without its code: the crystal module is organized like its `PolycrystallineMaterials`, and carrying the Burgers vector on loops is the idea of its `LoopNetwork`.

### 4. Methods developed for AIMMS-DD

**Topology**

- The loop-incidence form of the network on the engine's embedded graph: `b = L β`, `D L = 0` in integers, with rewrites (split, merge, reconnect, junction, dissolve) that keep it by construction.
- Stable vertex identifiers that survive remeshing, so that a source's emissions can be told from the breakup of a loop.

**Forces**

- The cancellation-free (`"split_at_foot"`) evaluation of the non-singular segment stress.
- The distance-graded force quadrature: interval counts in powers of two, so that distant sources share points.
- The spectral far field's splitting: the smooth part replaces r by S = P + (a²/4)∇²P with P = r erf(r/w), which matches the non-singular core to order a²; the near field is the bracket of the non-singular and smooth stresses. (The class of method, a grid solve by FFT for a periodic cell, is that of Bertin et al. 2015 and Bertin 2019.)

**Periodic cells**

- A stateless minimum-image convention: positions are never wrapped and nothing is stored per segment, so every rewrite is the open-space rewrite.
- The slip account of threading lines, including the quantum of slip when lines annihilate through a face.

**Reactions**

- Swept contact detection by an interval search on the distance of two moving segments.
- Junction selection by the whole elastic potential, with an estimate of the quadrature uncertainty, beside Frank's criterion in integers.
- Zipping of the bound arms between junction pieces; compatible pairing of contacts; the ternary reaction.
- The deterministic cross-slip rule on chains of screw segments.
- Junction names computed from the integers of the two systems (BCC geometry, HCP family, the product's plane);
  the ternary reaction under Frank's rule at the contact of a line with a junction; the refusal of an
  annihilation on a stretch already annihilated.
- Loop absorption as a rewrite, so that a removed loop's slip content goes to the topology transfer.
- The network declared to the engine as a Graph State Network whose transitions are the march's rewrites.

**Accounts**

- The slip ledger: glide flux, the area transferred by each rewrite, and their residual.
- The independent energy and drag-work balance.

**Time integration and loading**

- The linearly implicit short-range step: ROS2 with a matrix-free Jacobian of the line tension and the restoring close pairs only.
- Strain-rate control with the load stress in the predictor stage; stress-rate control.
- The lower bound of about three core widths on segment length, found from the sawtooth instability.
- The two-clock march and the carrier share of the strain rate; the population displacement step; the real clock
  of thermally activated cross slip over the quiescent jumps.

**Software**

- The parallel-execution switch whose loop bodies write their own index and sum in a fixed order, so that OpenMP, Kokkos and two compilers give identical bits.
- The run description by microstructure entries, domain, loading and material.
- The embedded graph and the particle-resolved formulation are in the engine and are shared with the woven-composite and crack models.

### 5. Comparison with existing codes

The entries for other codes are from their publications. Those that the scale plan cites were read for it; the others are from general knowledge of the literature and have not been checked line by line. AIMMS-DD is the youngest and smallest code in this table, and the comparison is of methods, not of results: none of AIMMS-DD's runs is at the scale the other codes publish.

| | AIMMS-DD | ParaDiS, ExaDiS | MoDELib | microMegas | Others |
|---|---|---|---|---|---|
| Origin | DMS, 2026 | Lawrence Livermore National Laboratory; ExaDiS is its GPU successor | G. Po and coworkers (UCLA, Miami) | CNRS–ONERA (Devincre, Kubin, Madec and coworkers) | NUMODIS (CEA, CNRS, INRIA); TRIDIS (Grenoble); micro3d/MDDP (Zbib, Rhee, Hirth); parametric dislocation dynamics (Ghoniem, Tong, Sun) |
| Line discretization | straight segments between nodes in continuous space | straight segments between nodes | segments on loops, with a Galerkin solve for nodal velocities | segments on a lattice homothetic to the crystal, with a finite set of line directions | NUMODIS: nodal; TRIDIS: edge and screw segments on a lattice; parametric: cubic splines |
| Burgers vector conservation | structural: integer loop matrix, `D L = 0` | enforced by the topological operators at each node | structural: loops carry the Burgers vector | by the lattice rules of segment connection | by each code's topological rules |
| Core treatment | non-singular (Cai et al. 2006) | non-singular (Cai et al. 2006) | non-singular; strain-gradient elasticity also (Po et al. 2014) | core cutoff with local line tension | varies |
| Long-range field | all pairs, truncation, or a spectral far field for periodic cells | fast multipole; spectral (FFT) far field in ExaDiS | field summation over particles and cells; finite elements for image stresses | a cell method for remote stresses; discrete–continuous model with finite elements | varies |
| Time integration | explicit Heun with error control, or of fixed step length; options: an implicit short-range step under test, two-group subcycling (Sills et al. 2016), a population displacement step, the two-clock march | implicit trapezoid; subcycling of force groups (Sills et al. 2016) | not surveyed here | explicit, on the lattice | varies |
| Reactions | annihilation, junctions (Frank or potential), zipping, dissolution, the ternary reaction (by the potential, or by Frank's rule as an option), deterministic, stochastic and thermally activated cross slip | collisions and node splitting; multi-junctions; cross slip | junctions, cross slip, node contraction, nucleation, grain-boundary transmission | local rules on the lattice; Monte Carlo cross slip with an activation energy | NUMODIS: used for interactions with irradiation loops in zirconium |
| Boundaries | infinite; periodic orthorhombic cell; cylindrical micropillar with free surfaces | periodic; free surfaces in extensions | periodic; finite bodies with finite-element image stresses; polycrystals | periodic (cells with unequal edges); finite bodies through the discrete–continuous model | TRIDIS and micro3d couple to finite elements |
| Crystals | fcc, bcc ({110}, and {112} by option), hcp (perfect dislocations) | fcc, bcc; hcp in later versions | fcc, bcc, hcp, with partials and gamma surfaces | fcc, bcc, hcp and others | varies |
| Elasticity | isotropic; anisotropic (Barnett integral tabulated on the sphere) in open crystals | isotropic and anisotropic (spherical harmonics) | isotropic; anisotropic in parts | isotropic; anisotropic through the discrete–continuous model | varies |
| Parallelism | OpenMP, or Kokkos host spaces; the force evaluation divided by domains on threads or, in a standalone executable, on MPI ranks (one shared machine measured); Kokkos CUDA: the step of a pillar on one A100 (WP1 to WP7 measured) | MPI at very large scale; ExaDiS: Kokkos (OpenMP, CUDA, HIP) | OpenMP, MPI | not surveyed here | varies |
| Published scale | 100,000 segments for one force evaluation; marches of a few thousand | millions of segments to percent strains; a database of more than 200 copper runs | micropillars, polycrystals, irradiated microstructures | forest hardening, storage rates and mean free paths of fcc crystals | varies |
| Conservation checks in every run | integer closure, slip balance, optional energy balance | not reported as run-time checks | closure through the loop structure | not reported as run-time checks | not known |
| Availability | in the AIMMS repository (`material_models/microstructure/discrete_DD/`); its source in ENNDS | ParaDiS on request from LLNL; ExaDiS open, BSD-3-Clause | open; file headers state GPL v2 | open source | NUMODIS open source |

What distinguishes AIMMS-DD is narrow: the integer loop-incidence graph shared with other models of the same engine, conservation residuals reported in every run, bit-identical results across thread counts, execution layers and compilers, and a record of every validation with its reference. What it lacks is equally clear: the scale, the crystal structures, the finite bodies and the hardening results of the established codes.

### 6. Options and presets

The driver's `DEFAULTS` (`model/simulation_driver.py`), every option mirrored with its unit and choices in
`physics.yaml`. Lengths are in Burgers vectors b, stresses in the shear modulus μ and times in B/μ unless `MATERIAL`
names a material. The main switches:

| Dictionary | Main options (default) |
|---|---|
| `MARCH` | `end_time` (1e7), `steps` (60), `solver` and `engine` (`"cpp"` only), `execution` (`"native"`, `"kokkos"`, `"kokkos_device"`), `execution_space` (None, `"serial"`, `"openmp"`, `"threads"`, `"cuda"`), `velocity_solve` (`"nodal"`, `"galerkin"`), `integrator` (`"heun"`, `"implicit_short_range"`, `"subcycling"` with `short_range_radius`, `subcycle_tolerance`, `subcycle_max_substeps` 64), `energy_evaluation` (`"none"`, `"total_energy"`), remeshing lengths (`min_length` 4, `max_length` 10), `force_distance_cutoff` (None), `far_field` (`"none"`, `"multipole"`) and the multipole settings, `remesh_policy` (`"uniform"`, `"curvature_adaptive"`); among the options of the 10.x driver (declared in `physics.yaml` since 0.4.3): `velocity_limit` (`"hard"`, `"relativistic"`), `f_pop` (None, or 0 to 1), the relaxation before the run (`relaxation_steps` 0, `relaxation_stop` `"steps"` or `"plateau"`, `relaxation_window` 500, `relaxation_tolerance` 0.05, `relaxation_chunk` 40, `relaxation_temperature`), `two_clock` (None), the near field (`neighbor_lists` `"rebuilt"` or `"kept"`, `neighbor_skin`, `edge_ordering` `"given"` or `"morton"`, `force_loop` `"points"` or `"batched"`), `domains` (1) and `domain_rebalance_every` (1) |
| `REACTIONS` | `collision_detection` (`"swept"`, `"endpoint"`), `collision_pairing`, `junction_criterion` (`"frank"`, `"total_energy"`, `"line_tension"`), junction zipping, mobility and unzipping, `junction_overlap` (`"by_crystal"`; `"formed"`, `"refused"`), `multijunction_criterion` (`"total_energy"`, `"frank"`), `capture_radius`, `junction_length`, `cross_slip` (`"none"`, `"deterministic"`, `"stochastic"`, `"thermally_activated"`), `cross_slip_clock` (`"steps"`, `"real"`), `multinode_events` |
| `DOMAIN` | `kind` (`"infinite"`, `"periodic"`, `"cylinder"`), the cell size and far-field grid, the cylinder's radius, height, image stress, surface nucleation and load application |
| `MICROSTRUCTURE` | `entries` (`frank_read_source`, `single_arm_sources`, `glide_loops`, `threading_lines`, `imported_loops`; for pillars `prismatic_glide_loops`, `pillar_screw_lines`, `pillar_junction_network`), `minimum_separation` |
| `LOADING` | `load_control` (`"stress"`, `"stress_rate"`, `"stress_history"`, `"strain_rate"`), `resolved_shear` (0.005) on `slip_system` (0), `axial_stress`, a stress tensor, `load_direction`, machine stiffness and controller |
| `MATERIAL` | `name` (`reduced_units`, or a file of `parameters/`), `temperature` (300 K), `structure`, elastic constants, drags, `core_width`, `elasticity` (`"isotropic"`, `"anisotropic"`), `mobility` (`"viscous_drag"`, `"kink_pair"`), `axial_ratio` and `slip_families`, and (10.x) `crystal_frame` (None, `"c_along_z"`, `"c_along_x"`) and `crystal_rotation` |
| `OUTPUT` | `tag`, `figures`, `snapshot_every`, `source_observation`, `coarse_grained_level` |

| Preset | What it runs |
|---|---|
| `reference` | the defaults: a pinned Frank–Read source in reduced units, 60 steps |
| `smoke` | the same, 3 steps |
| `galerkin` | the Galerkin velocity solve |
| `closed_source` | a coplanar closed source at 0.016 μ, 500 steps, with capture and free-piece cleanup |
| `closed_energy` | a closed source with the elastic energy tracked (`total_energy`) |
| `source_pair_junction` | two sources on (111)[10-1] and (11-1)[011] that form a Lomer junction |
| `periodic_forest` | threading lines at 1e12 m⁻² in copper in a periodic cube, strained along [001]: a trial of the combined march, not a hardening result |
| `irradiated_iron` | a Frank–Read source in iron among the interstitial loops of the EUROFER 97 cluster dynamics at 2 dpa (`data/eurofer97_2dpa_microstructure_exchange.json`); shows the import, with no reference for the reactions |
| `micropillar_900K`, `micropillar_900K_no_image` | the 900 K tungsten micropillar with and without the image stress |

**Model-builder contract** (`physics.yaml`, written from the driver's `DEFAULTS` and `PRESETS` and held to them by
`validation/tests/model_builder/test_physics_contracts.py`): the component kinds `network` (a generated cell: `infinite_medium`, `periodic_cell` with its size, or `cylinder` with radius and height) and, since 0.4.7, `material_point` (a cell standing for the volume of a material point in a coupled chain); the condition `temperature`; study types
`quasi_static_loading` and `time_dependent`; the ten presets above; the observables of section 7. Since 0.4.3 it
declares the 20 options the 10.x driver added (two-clock relaxation, kept neighbor lists, Morton ordering, batched
force loop, domains, velocity limit, population step, subcycling, the multijunction criterion, the cross-slip
clock, the crystal frame and rotation), each with the driver's default, and `junction_overlap` with the default
`by_crystal`. The `integrator` choices in `physics.yaml` list `heun` and `implicit_short_range`; the driver also
accepts `"subcycling"`.

### 7. Ports, observables and couplings

`ports.yaml` declares the run's inputs (`loop_distribution` as `MICROSTRUCTURE.entries`, `initial_network`,
`material`, `loading`, `domain`, `march_controls`, `reaction_controls`) and outputs (`junction_table`
`junction_decisions.json`, `topology_events` `events.json`, `final_network`, `plastic_distortion`, `load_stress`,
`plastic_strain` in `trajectory.npz`, `integer_cycle_residual` in `summary.json`, `coarse_grained_fields`
`coarse_grained_fields.npz`), and two typed ports (0.4.0):

| Direction | Port | Payload | Content |
|---|---|---|---|
| in | `initial_loops` (optional) | `discrete_loops/1` | prismatic loops in the march's unit b, built into the initial network (`microstructure_import.build_loops`); fed from EUROFER 97's `loop_distribution` by the adapter `size_distribution_to_discrete_loops`, which calls `draw_loops` and records both Burgers magnitudes |
| out | `forest_hardening` | `forest_hardening/1` | Taylor coefficient, friction and obstacle stresses of a run, τ = α μ b √ρ, in SI units (`model/hardening_measures.py`); fed to the material point's `hardening` by `forest_hardening_to_law_parameters` |

The 0.4.0 acceptance: cluster dynamics → discrete DD through the schedule equals the `irradiated_iron` preset reading
the same record from its file (trajectory, history, junction decisions and events bit for bit, 25 loops). The
model-builder chain example of MB-2 (release 0.4.7) passes on an assumed hardening (α_obstacle = 0.4), not a
measured one, until discrete DD measures the loops' obstacle strength. See [Internal interfaces](Internal-Interfaces.md).

Observables (`physics.yaml`): `time`, `max_speed`, `load_stress`, `plastic_strain`, `plastic_distortion` against time;
`line_length`, `line_density`, `junction_density`, `end_time` and `integer_cycle_residual` of the final network.

### 8. Run it

From the model document (`examples/smoke.aimms`; `examples/reference.aimms`):

```bash
aimms new-project discrete_DD_smoke --from microstructure/discrete_DD/examples/smoke.aimms
aimms run ~/AIMMS_projects/discrete_DD_smoke/discrete_DD_smoke.aimms
```

With the driver alone (what `simulations/run_simulation.ipynb` calls):

```python
from material_models.microstructure.discrete_DD.model import (
    simulation_driver as driver)

driver.build()                                   # the C++ module (pybind11; OpenMP when available)
cfg = driver.configure(
    "closed_source", MARCH={"steps": 200},
    MICROSTRUCTURE={"entries": [{"kind": "frank_read_source", "slip_system": 0, "closure": "normal"}]},
    LOADING={"resolved_shear": 0.016, "slip_system": 0}, MATERIAL={"name": "copper"},
    OUTPUT={"figures": False})
print(driver.preview_text(cfg))                  # the network, the resolved shears, the units
result = driver.run(cfg, None)                   # no run directory; driver.create_output(cfg) makes one
print(result["network"].n_vertices, result["record"].annihilations)
```

A driver run with an output writes `<projects>/scratch/discrete_DD/runs/<UTC time>_<commit>[-dirty]_<tag>/` (a
project run, `<projects>/<project>/runs/`) with `provenance.json`, `provenance.md`, `summary.json`,
`trajectory.npz`, `history.csv`, `events.json`, `energy_events.json`, `junction_decisions.json` and
`parameters_used.json`. The tracked finished runs are in `simulations/reference_output/` (`ce`, `fr`, `sp`).

The studies in `studies/` are run as modules (`python -m material_models.microstructure.discrete_DD.studies.<name>`)
and write to `<projects>/scratch/discrete_DD/runs/` or to the folder they are given; the pillar, zirconium and
junction studies and their command lines are on [Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md)
and [Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md).

### 9. Tests and locked references

`validation/tests/microstructure/discrete_DD/` (`reference/`): the whole suite is the acceptance of the port
(515 passed, 52 skipped on the development machine at 0.2.0: 51 need a Kokkos build, 1 the CUDA kernels). The
retired Python solver is locked in `reference/python_solver_*.npz` with `python_solver_manifest.json`; MoDELib's
outputs in `modelib_*_manifest.json` and their data. Some tests and study producers keep the ENNDS import string
`application_fields.mechanics_of_materials.crystal_plasticity_dislocation_dynamics`, because their bytes are
hash-locked by retained records; a test-side alias (`ennds_import_alias.py`, installed by the `conftest.py` beside it)
maps it onto the AIMMS modules. Three producers that also read files at ENNDS paths
(`studies/repeated_source_report.py`, `studies/repeated_source_progress.py`, `scripts/render_junction_multinode.py`)
cannot regenerate their reports in AIMMS and are kept as historical records (`PLAN.md`).

**Since 0.4.3** the folder holds 99 test modules (30 new with the 10.x code) and
`reference/copper_hardening_targets.json` (the interaction-coefficient targets). The tests that hold the work of the
four detail pages:

| Area | Test modules |
|---|---|
| Junctions (J4 to J8) | `test_junction_names.py`, `test_multijunction.py`, `test_interaction_coefficients.py`, `test_junction_overlap.py`, `test_crystal_junctions.py` |
| Phase F and the F8 record | `test_network_declaration.py`, `test_loop_absorption.py`, `test_source_critical_stress.py`, `test_source_emission_period.py`, `test_junction_map.py`, `test_junction_strength_convergence.py`, `test_periodic_dipole.py`, `test_v2_energy_identity.py`, `test_reference_output_replay.py`, `test_march_profile_record.py` |
| Pillars, zirconium, tungsten | `test_pillar_standard.py`, `test_pillar_junction_network.py`, `test_cross_slip_clock.py`, `test_carrier_share.py`, `test_two_clock_march.py`, `test_zirconium_prismatic_basal.py`, `test_zirconium_mobility.py` |
| March options | `test_population_step.py` (relativistic drag and the population step), `test_subcycling.py`, `test_eigenstrain_coupling.py`, `test_near_field_neighbor_lists.py`, `test_domain_decomposition.py`, `test_concurrent_pillar_runs.py` |
| GPU work packages | `test_device_flow.py`, `test_device_force_layout.py`, `test_device_forest.py`, `test_device_image.py`, `test_device_point_field.py`, `test_device_react.py`, `test_cuda_kernels.py` |

The acceptance tests that read records (maps, strength, critical stress, emission period) read them from
`validation/validation_test_results/mechanics_of_materials/crystal_plasticity_dislocation_dynamics/` and skip with
a stated reason when a record is absent.

At 0.4.3, on macOS arm64 with Kokkos 4.7.01 (serial and OpenMP), the DD suite with the coexistence test and
`interfaces` gave 860 passed, 20 skipped and 1 failed. The failure,
`test_source_regrowth.py::test_topology_only_reattachment_does_not_count_as_source_regrowth` (a slip residual of
1.46e-10 against a 1e-12 bound), is inherited from ENNDS 10.14.0, which records the same failure on macOS arm64; no
tolerance was loosened. The four discrete-DD lock failures of 0.4.1 on that machine pass with the 10.x code. The
full suite on the Windows lock machine was listed as to be run before the tag (Version 0.4.3).
See Locked References and [Validation and Reports](Validation-and-Reports.md).

Next (`PLAN.md`): the validity range of the model card (phase 6); the Colab CUDA and Kokkos notebooks in `studies/`
are retargeted to AIMMS but not yet run from it.

### The obstacle strength of irradiation loops (releases 0.4.44 and 0.5.7)

The loop-obstacle-strength work package (`docs/development_plans/dislocation dynamics/loop_obstacle_strength_plan.md`)
measures what the coupled chain needs from DD: the strength alpha of the dispersed-barrier law
tau = alpha mu b sqrt(N d) for the 1/2<111> and <100> loops cluster dynamics publishes.

- **L1 (0.4.44):** loops as obstacles of the row study (`studies/obstacle_row_strength.py`, kind "loop"), with the
  reaction of each passage recorded (`sessile_junctions="frank"`).
- **L2 (0.5.7):** `studies/loop_obstacle_strength.py` measures alpha_row = A + B ln(L / d) per family and line
  character, from rows at L = 150, 250 and 400 b and anchor rows at the real 2 dpa spacing; the strength is a
  function of L / d, so it holds at any state (author decision, 2026-10-27). At 2 dpa: 1/2<111> edge 0.235, screw
  0.346 (sessile <100> junctions); <100> edge 0.386, screw 0.445 (glissile 1/2<111> junctions).
- **L4 (0.5.7):** `model/loop_obstacle_hardening.py` evaluates the fit per family at the loops a cell receives, times
  Foreman and Makin's 0.81, edge and screw averaged, the families combined as the root-sum-square; the DD participant
  publishes it as
  `forest_hardening/1` when given loops and no measure, and the chain document uses it. At 2 dpa: alpha_obstacle =
  0.275 over both families, 18.0 MPa resolved (the assumed value before: 0.4 on the 1/2<111> loops, 21.2 MPa).

- **L2b (1.0.1):** five passages through each row; alpha_n = alpha_1 within the brackets, the loops whole.
- **L3 (1.0.1):** `studies/loop_field_strength.py`, 24 random fields of six loops (each family alone and both, edge
  and screw, four seeds). Statistical factors against the rows: 1/2<111> 1.20 (edge) and 0.87 (screw), <100> 0.89 and
  0.80; F stays 0.81 (author decision, 2026-10-29). The mixed fields give 0.350 +- 0.026 against 0.354 for the
  root-sum-square and 0.500 for the linear sum: the families combine as the root-sum-square. Every field run records
  its configurations and gets its stills and movie; two are in the report.
- **L5 (1.0.1):** the chain's DD runs at the material point's temperature (823.15 K), set through the ports.

The report is [`docs/Papers/loop_obstacle_strength/loop_obstacle_strength.pdf`](../media/docs/Papers/loop_obstacle_strength/loop_obstacle_strength.pdf). The theory is in
[Dislocation dynamics: theory](Theory-Dislocation-Dynamics.md#the-obstacle-strength-of-irradiation-loops).

## Continuum DD (planned, phase 7)

`material_models/dislocation_dynamics/continuum_DD/` is a skeleton: `README.md`, `PLAN.md` and an empty
`ports.yaml`. The development plan describes a new model, not a port: a density-based formulation on the slip
systems (the continuum dislocation dynamics of Hochrainer and co-workers, with the Arsenlis–Parks density measures as
the link to the material-point model), solved on the finite-element library. Its acceptance (`PLAN.md`): a new
locked reference (a published continuum-DD benchmark, or the coarse-grained densities of a discrete-DD run,
reproduced to a stated tolerance) and a test that compares against it. The coarse-grained fields that discrete DD
already writes (`coarse_grained_fields.npz`: Nye's tensor and line density per octree cell, `OUTPUT.coarse_grained_level`)
are the kind of densities the second option names.

## References

Checked for the scale plan:

- A. Arsenlis, W. Cai, M. Tang, M. Rhee, T. Oppelstrup, G. Hommes, T. G. Pierce, V. V. Bulatov, Enabling strain hardening simulations with dislocation dynamics, *Modelling and Simulation in Materials Science and Engineering* 15 (2007) 553–595.
- N. Bertin, M. V. Upadhyay, C. Pradalier, L. Capolungo, A FFT-based formulation for efficient mechanical fields computation in isotropic and anisotropic periodic discrete dislocation dynamics, *Modelling and Simulation in Materials Science and Engineering* 23 (2015) 065009.
- N. Bertin, Connecting discrete and continuum dislocation mechanics: a non-singular spectral framework, *International Journal of Plasticity* 122 (2019) 268–284.
- N. Bertin, ExaDiS (Exascale Dislocation Simulator), Lawrence Livermore National Laboratory, `github.com/LLNL/exadis`.
- W. Cai, A. Arsenlis, C. R. Weinberger, V. V. Bulatov, A non-singular continuum theory of dislocations, *Journal of the Mechanics and Physics of Solids* 54 (2006) 561–587.
- B. Devincre, R. Madec, G. Monnet, S. Queyreau, R. Gatti, L. Kubin, Modeling crystal plasticity with dislocation dynamics simulations: the microMegas code, in *Mechanics of Nano-Objects*, Presses de l'École des Mines de Paris, 2011.
- N. M. Ghoniem, S.-H. Tong, L. Z. Sun, Parametric dislocation dynamics: a thermodynamics-based approach to investigations of mesoscopic plastic deformation, *Physical Review B* 61 (2000) 913–927.
- J. P. Hirth, J. Lothe, *Theory of Dislocations*, 2nd ed., Wiley, 1982.
- G. Po, M. S. Mohamed, T. Crosby, C. Erel, A. El-Azab, N. Ghoniem, Recent progress in discrete dislocation dynamics and its applications to micro plasticity, *JOM* 66 (2014) 2108–2120.
- G. Po, M. Lazar, D. Seif, N. Ghoniem, Singularity-free dislocation dynamics with strain gradient elasticity, *Journal of the Mechanics and Physics of Solids* 68 (2014) 161–178.
- G. Po, Y. Cui, D. Rivera, D. Cereceda, T. D. Swinburne, J. Marian, N. Ghoniem, A phenomenological dislocation mobility law for bcc metals, *Acta Materialia* 119 (2016) 123–135.
- R. B. Sills, A. Aghaei, W. Cai, Advanced time integration algorithms for dislocation dynamics simulations of work hardening, *Modelling and Simulation in Materials Science and Engineering* 24 (2016) 045019.

From memory of the literature, not checked against the publisher's record:

- M. Verdier, M. Fivel, I. Groma, Mesoscopic scale simulation of dislocation dynamics in fcc metals: principles and applications, *Modelling and Simulation in Materials Science and Engineering* 6 (1998) 755–770 (TRIDIS).
- H. M. Zbib, M. Rhee, J. P. Hirth, On plastic deformation and the dynamics of 3D dislocations, *International Journal of Mechanical Sciences* 40 (1998) 113–127 (micro3d).
- J. Drouet, L. Dupuy, F. Onimus, F. Mompiou, S. Perusin, A. Ambard, Dislocation dynamics simulations of interactions between gliding dislocations and radiation induced prismatic loops in zirconium, *Journal of Nuclear Materials* 449 (2014) 252–262 (NUMODIS).
