# Results summary

What each AIMMS material model reproduces or establishes, with the reference it is held to. Every model inherited
from ENNDS moved without a change of physics and is held to its locked reference, so the results it carried at the
freeze still hold; the results of the models and capabilities new in AIMMS are those of the release that added them.
How tests and reports are made is on [Validation and reports](Validation-and-Reports.md); the references are on

**Latest full suite** (Version 0.4.0, commit `a019906c`; Windows 11, Python 3.14.3, MSVC 2022, every
compiled model and solver built, discrete DD on Kokkos 4.7.01, `AIMMS_MODEL_BUILDER_FULL=1`): **2298 test cases,
2268 passed, 30 skipped, 0 failed** (6 h 17 min). CI at the same commit on Linux, macOS and Windows: fast tests 1168
passed, 217 skipped, 0 failed. The per-test reports and `validation_summary.pdf` in
`validation/validation_test_results/` were regenerated from that run. The full run of 0.4.7 is recorded with its
release.

| Release | Test cases | Passed | Skipped | Failed |
|---|---|---|---|---|
| 0.1.0 | 1312 | 1252 | 60 | 0 |
| 0.2.0 | 1496 | 1436 | 60 | 0 |
| 0.3.0 | 2116 | 2086 | 30 | 0 |
| 0.3.1 | 2256 | 2226 | 30 | 0 |
| 0.4.0 | 2298 | 2268 | 30 | 0 |

## Engine: benchmarks with exact solutions

| Benchmark | Exact solution | Result |
|---|---|---|
| `linear_chain`, 0 -> A -> B -> 0 | consecutive first-order steps, after Bateman (1910) | error <= 1.4e-10; residual about 1e-15 |
| `reversible_association`, A + B <=> C | opposing second- and first-order reaction | error <= 1.4e-10; residuals <= 1.3e-15 |
| `constant_kernel_coagulation`, sizes 1-200, to t = 4T | Smoluchowski (1917), Eqs. (23)-(24) and the maxima on p. 146 | nu_k to 1.2e-10 nu_0; sum of nu to 2.2e-10; mass residual 9e-16 |

See [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md).

## Engine and solvers: stochastic formulation (PR-STOCH)

| Comparison | Reference | Result |
|---|---|---|
| Linear chain, both solvers | exact Poisson law (Jahnke and Huisinga 2007) | means and dispersion within 4 SE; chi-square p >= 0.84; conservation residual exactly 0 |
| Reversible association, Omega = 20 | exact finite master equation | mean within 2.6 SE; distribution chi-square p = 0.83 |
| Stochastic -> mean field | exact master-equation means, Omega = 10 to 10^4 | bias falls as 1/Omega: Omega x bias -> 0.0842 (association), 0.3307 (coagulation) |
| Tau-leaping, fixed tau | exact master equation | bias first order in tau (ratio 1.93-2.05 per halving); direct method unbiased |
| Smoluchowski coagulation as a jump process (100 particles) | exact death chain of the cluster number | number of clusters within 1.9 SE, chi-square p >= 0.57; mass exact |
| C++ `stochastic.gillespie.compiled`, `stochastic.tau_leaping.compiled` (0.3.0) | the Python specification and exact solutions | exact propensities; two-sample and KS tests pass |

## Engine and solvers: spatial formulation (SP-DET) and the operator-split march

| Comparison | Reference | Result |
|---|---|---|
| Quadratic solution; slab profile; Jacobian | analytic; finite differences | 1e-12; third order, outflow to 1e-7; 1e-8 |
| Well-mixed limit, a declared network and the zirconium operator (the latter until 1.0.56, with the retired zirconium spatial model) | MF-DET steady state; the pointwise root | 1e-10 |
| Lie splitting | its closed-form recursion; first order | round-off; error ratio 2.0 on halving the substep |

The solver moves of 0.3.0 are each held to the pre-move lock: ten CVODE configurations of EUROFER 97 write
byte-identical output, the null-space solver is bit-identical in 8 cases, the Python copy of SNLS's trust-region
dogleg equals the compiled header bit for bit in 7 cases, and the CVODE runner reproduces `cvode_robertson.json`
with the same step counts. See [Solvers](Solvers.md).

## EUROFER 97 cluster dynamics

`microstructure/mean_field_cluster_dynamics/eurofer97`; source RadCluster `cf62e56`. See
[EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md).

| Comparison | Reference | Result |
|---|---|---|
| Graph and layout | RadCluster's EUROFER 97 declaration | identical; 23 of 24 edges translated |
| Right-hand side, discrete, im5vm2 (I = V = 1000) | RadCluster's graph walker | <= 3.8e-15 of the flux magnitudes |
| Right-hand side, bin-moment | RadCluster's reconstruct -> walk -> project | <= 8.7e-15 |
| Bin-moment reduction | RadCluster's reduction | bitwise, all three closures |
| im5vm2 and its variants, frozen arithmetic | frozen production runs | every observable within 1e-5 |
| Right-hand side, Python declaration | the C++ kernel | <= 2.7e-15 of \|S\|\|J\| on all 2001 components, three states |
| Trajectory to 0.01 s, both at rtol 1e-8 | C++ CVODE | <= 2e-7 |
| Frenkel-pair residual delta_FP, im5vm2 at 0.01 s | RadCluster's limits (about 1e-6; 1e-3 is an error) | frozen: 1.24e-2; with the SIA emission monomer returned: 2.9e-7. delta_He 2e-14 |
| Bin-moment without bins | discrete equations | within 1.9e-5 at 0.01 dpa (criterion 1e-4) |

## Zirconium cluster dynamics (mean-field and spatially resolved)

`microstructure/mean_field_cluster_dynamics/zirconium` and `.../spatially_resolved_cluster_dynamics/zirconium`;
source DisloCluster `735c552`. See [Zirconium spatial cluster dynamics](Zirconium-Spatial-Cluster-Dynamics.md). The
spatially resolved model was retired in 1.0.56 and superseded by
[Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md); its code and tests are at the git tag
`archive/spatially-resolved-cluster-dynamics`. The first two rows still run (the mean-field model's
`test_dislocluster_migration.py`); the others are the retired model's results as last recorded, and its two locked 200 nm
marches are kept unchanged as the zircaloy model's `reference/inherited_spatial_march_cube_200nm.json` and
`inherited_dislocluster_march_cube_200nm.json`.

| Comparison | Reference | Result |
|---|---|---|
| Immobile operator, 512 nodes, 8 dose intervals to 10 dpa | trajectory locked at Stage 0 | bit for bit (SHA-256 `da1b50ba...`), 4096 of 4096 integrations, with the lock-time SUNDIALS build |
| Forward-mode AD Jacobian | central differences | passes at the locked state (1.3e-10) |
| Fast step, 200 nm cube (47,828 nodes), all 8 recorded solves | DDomp's output, recorded to 6 significant digits | <= 5.0e-6 relative in all four species at every node |
| Fast step, 500 nm hexagonal prism (90,617 nodes), 5 dpa | DDomp's output | <= 5.0e-6; 8 Newton iterations |
| Mobile kernels | point-defect conservation except network sink and loop nucleation | residuals <= 1e-14 |
| Boundary outflow | the net production integrated over the volume | 1e-9 |
| The 200 nm march, 8 snapshots to 10 dpa, every state column | DisloCluster's march at `735c552` | volume means to 1.3e-6 or better (c_p 2.6e-5 while near 1e-13); node values to about 5e-6 |
| The 200 nm march after the mesh moved to `geometry/` (0.3.0) | its locked first interval | reproduced; every array of the quadratic space keeps its locked SHA-256 |

## Discrete dislocation dynamics

`microstructure/discrete_DD`. Validation units: lengths in Burgers vectors, stresses in shear moduli. See
[Dislocation dynamics](Dislocation-Dynamics.md).

| Comparison | Reference | Result |
|---|---|---|
| Infinite straight screw and edge dislocations | Hirth and Lothe | below 1e-8 relative |
| Circular glide and prismatic loops at the center | closed forms | second-order convergence; 1e-5 at 512 sides |
| Segment stress, 200 segments, 20 points, 3 core widths | MoDELib's locked `StressStraight` | 2e-10 at worst near the line |
| Frank's rule through every rewrite | D L = 0 | zero, in integers |
| Slip accumulated by the march | area between the initial and final lines | 1e-12 relative |
| Prismatic loop in an equilibrated stress gradient | analytic speed | position error below 1e-11 after time 100 |
| C++ march against the Python march (removed in ENNDS; its outputs are locked), eight runs of 60 to 2,000 steps | the locked Python march | identical graphs and rewrite sequences; coordinates identical or within 3e-12 |
| Junction length, Lomer lock and glissile junction, 210 relaxed cases | orientation-dependent line tension (Dupuy and Fivel 2002) | 3.2 % and 5.6 % on average where the junction exceeds 30 % of the line; Lomer within 1 % from 15 to 40 degrees |

Open: converged source periods, published junction strengths and maps, the far field; the obstacle strength of
irradiation loops is measured as rows since 0.5.7 and as random fields since 1.0.1 (below).

## Dislocation-density viscoplasticity (material point)

`microstructure/mean_field_dislocation_density`; source Cyclic-Plasticity `v1.2.1`. See
[Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md).

| Comparison | Reference | Result |
|---|---|---|
| Migrated C++ kernels, 39 runs | the locked output of the source | identical, character for character |
| Calibration error against the locked Chaboche response, variants A to D | the source's values | 35.3, 31.5, 14.0 and 12.7 MPa RMS over seven targets |
| Validation on three 300-cycle histories | the source's values | 11.0, 5.6 and 18.5 MPa |
| Declared creep network, one right-hand side at nine states | the creep solver's right-hand side | <= 1e-12 relative in all five rates |
| Declared cyclic network | the viscoplasticity solver's right-hand side | <= 1e-12 in all seven rates, the stress and the glide velocity |
| Engine's creep curve | the locked C++ curve (CVODE at reltol 1e-3) | within 4e-3 at every row |
| Engine's hysteresis loops, strain ranges 0.6, 1.0 and 1.5 % | the locked C++ loops | stress within 0.002 MPa |

## Crystal plasticity (polycrystal)

`continua/polycrystal_plasticity`; source ExaCMech `v0.4.3`. See [Crystal plasticity](Crystal-Plasticity.md)
and [External interfaces](External-Interfaces.md).

| Comparison | Reference | Result |
|---|---|---|
| The source's 18 test programs, built without RAJA | the outputs locked from the frozen source | every program passes; every output line identical |
| Slip rates and their derivatives, NumPy against the kernel | `kinetics_evaluation` | equal (the test allows 1e-13) |
| Declared density rates of both networks | the kernel's hardening rates | 1e-13 of the terms |
| Single-crystal stress-strain curve, 100 steps, Python specification | the kernel's locked curve | 3e-12 |
| Kocks-Mecking polycrystal (16 grains, 100 steps) | the locked trace | kernel march 6e-15; Python specification 4e-12 |
| Orowan polycrystal (16 grains, 1000 steps) | the locked trace | kernel march 8e-15; Python specification 1.3e-13 |
| Dislocation-density law, kernel against specification | each other | 2e-11 or better in extension and simple shear |
| Dislocation-density law, 16 grains, the 500 cycles of the uniaxial reference run | the uniaxial model | peak stress per cycle within 2.2 %; final densities and subgrain radius within 0.1 % |
| Stress through the ABAQUS and COMSOL entry points, called by a driver | the kernel's own march | 1e-15 |
| Returned tangents | finite differences of the stress | within 0.5 % of the largest entry |

The ABAQUS and COMSOL interfaces have not been run inside ABAQUS or COMSOL; the results are from a driver that calls
them as the hosts would.

## Polycrystal grain dynamics (new in AIMMS)

See [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md). Units are benchmark or lattice units.

**Boundary-network vertex dynamics** (`polycrystal_boundary_network_vertex_dynamics`):

| Stage, test | Acceptance | Obtained |
|---|---|---|
| 0: V0.4 Burke-Turnbull parabolic law; V0.5 Hillert distribution (0.2.1) | closed forms | pass |
| 1: V1.1 shrinking 100-gon (0.2.2) | <= 1e-6 | 1.43e-10 |
| 1: V1.2 triple junction | 120 +- 1 degree | 120.00005, 119.99999, 119.99995 |
| 1: V1.3 von Neumann-Mullins, 144 grains | <= 1 % | 0.227 % (n != 6); error ratio 5.37 between h = 0.1 and 0.05 |
| 1: V1.4 total area, 2751 steps; V1.5 closure D L | < 1e-12; exact | 1.33e-15; 0 violations |
| 1: V1.6 time-step convergence | order >= 1.9 (20-gon), >= 1.5 (lattice) | 3.31; 1.94 |
| 1: V1.7 growth exponent (0.2.3, three seeds of 4x10^4 grains) | n = 0.5 +- 0.02 | **short by its rule**: steady windows in two seeds (0.454/0.486 and 0.485/0.545), none in the third; growth parabolic (d<A>/dt 1.11 to 1.12) |
| 2: V2.1 Young-Herring angles; anisotropic von Neumann-Mullins (0.2.4) | 1 degree (plan) | 2.1e-4 degree; dA/dt within 0.13 % |
| 2: V2.2 junction mobility (record 0.3.2) | collapse over eleven mobilities | 0.5 % (n = 4), 0.02 % (n = 5); not for n = 3 (29 %, start-up) |
| 2: V2.3 Zener pinning, 15 networks of 10^4 grains | fit R_lim = a r^p f^(-b) | b = 0.497 +- 0.005 (the 2D simulations' 1/2, not Zener's 1) |
| 2: V2.4 abnormal growth | wetting threshold g = 1/2 | runaway in 4 of 4 cases below, 0 of 10 above |

**Stochastic lattice dynamics** (`polycrystal_stochastic_lattice_dynamics`, 0.2.5; records 0.3.2):

| Test | Result |
|---|---|
| V3.1 exact master equation of a small lattice | met: chi-square p = 0.43 to 0.97, five cases |
| V3.2 detailed balance | met: paired rate ratios to 2.2e-16; Boltzmann stationary to 3e-18 with all labels |
| V3.3 shrinking grain | met: 128/128 extended-shell runs linear within 1.7 % (2D) and 0.8 % (3D); the colored update first order in its step |
| V3.4 normal growth (2D 2048^2, 3D 256^3) | **short in both dimensions** by its rule: 2D log-log 0.463 to 0.477 against 0.49 +- 0.02; 3D 0.465 to 0.468 against 0.48 +- 0.04 |
| V3.5 lattice pinning | recorded (pinned at kT = 0 for some shells; 0.44 to 0.50 for extended shells at kT > 0) |
| V3.6 comparison with the vertex model | reported: area rate 1.6 to 3.9 % above the vertex model's with nothing fitted |
| V3.7 parallel scaling | met: identical labels on 1, 2 and 4 threads; speedup 1.45 to 1.67 on 2 cores |

Reports: `docs/Papers/polycrystal_boundary_network_vertex_dynamics/` (stages 1 and 2) and
`docs/Papers/polycrystal_stochastic_lattice_dynamics/stochastic_lattice_grain_growth.pdf` (stage 3).

## Crack networks

`networks/brittle_fracture`; source Fracture `v4.1.1`. See [Crack networks](Crack-Networks.md).

| Comparison | Reference | Result |
|---|---|---|
| The source's twelve C++-against-Python and regression tests | the frozen source | all pass |
| Disk growth, 27 steps, with the source's solve | the run locked from the source | to the last bit |
| Disk growth with the default null-space solve | its own lock; the source's run | to the last bit; the same network, spanning step and stop, order parameters within 1.02e-4 |
| Closure with the junction model `"closed"` and the null-space solve | zero | below 1e-11 through the disk run |
| Accelerated forms (spline and polyline frames, batched stresses) | the forms they replace | equal to the last bit |

## Woven carbon-carbon composite damage network

`networks/woven_carbon_composite_damage_network`; source Fisher `2aad261`. See
[Woven composite damage network](Woven-Composite-Damage-Network.md).

| Comparison | Reference | Result |
|---|---|---|
| The source's 24 tests and six verification cases | Fisher `2aad261` | 24 of 24; G1 1.7e-8, G2 5.2e-10, S1 4.2e-3, T1 1.3e-15, T2 1.1e-16, V2 9.0e-3 |
| Three recorded tensile runs | Fisher's provenance records | identical in every response measure and solver count (strengths 73.17, 73.90 and 150.34 MPa) |
| Fiber bundle as a network in strain, by the discrete-time map | Daniels' law | 3e-16 to 1e-15 of the peak |
| The same bundle by the rate equations and as a jump process | Daniels' law; its asymptotic strength statistics | 2.9e-12; mean 2077.7 against 2074.5 MPa for 200 bundles of 2000 fibers |
| Heat conduction declared as a network | series, parallel and bar solutions | round-off; below 1e-12 |
| Calibration against Table 3 of Heronimus et al. (2026), on eight held-out seeds | measured E_low, E_high, strength; strain at peak | root-mean-square errors 6.7 %, 7.7 %, 8.7 % and 11 % |

## Z-pinch heat flux model

`transport/z_pinch_heat_flux_model`; frozen source at `8352c90`. See
[Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md).

| Case | Reference | Result |
|---|---|---|
| FuZE, zero-dimensional, to 32.75 us | the frozen run | every numeric dynamics and surface-response output bit for bit (peak current 466.49 kA, peak heat flux 13.64 GW/m^2) |
| Century, axial, 50 cells, to 310 us | the frozen run | bit for bit |
| Century, lumped, to 400 us (1.6.0) | the lock `century_lumped` (AIMMS's run of the paper's case, macOS arm64) | bit for bit on macOS arm64 (peak current 103.50 kA, peak heat flux 2.336 GW/m^2, fluence 25.56 J/cm^2); 1e-6 of each array's largest magnitude elsewhere, not measured |
| The author's paper, FuZE and Century (1.6.0) | every parameter and result the paper prints (`parameters/paper_cases.yaml`) | parameters 17 of 17 for each case; results FuZE 27 of 30 rows, Century 23 of 27, ratios 5 of 6; the rows not met are reported with their causes (Version 1.6.0) |
| Contact-study baseline (study 7) | the frozen run | every array and metric exactly; its current, temperature and heat-flux goals are all false, and the replay preserves that |

These establish reproducibility, and since 1.6.0 a comparison with the author's paper of the model (with the rows not met reported), not experimental validation.

## Fusion materials database

`database/fusion_materials`. See [Fusion materials database](Fusion-Materials-Database.md).

| Comparison | Reference | Result |
|---|---|---|
| Fit records of the eight Fusion-Database workbooks | the seven frozen Fusion-Database property modules | 520 functions compared to 1e-6, with written reasons for every exclusion and tolerance; lithium locked on its first fits |
| Exports (Python module, COMSOL XML, Granta MI Pro cells) | golden files | equal |
| PDF report (0.2.6) | `pdf_report_yield_strength.json` | equal |

Found in the old pipeline and corrected in the records: "RT" read as 293 in Celsius sheets, only the first 400 rows
of a sheet read, a repeated p[0] in the exponential template, and a flipped sign of the dose term of every
irradiated-elongation surface.

## Couplings (internal interfaces, 0.4.0; model documents, 0.4.7)

See [Internal interfaces](Internal-Interfaces.md) and [Model builder](Model-Builder.md).

| Coupling | Reference | Result |
|---|---|---|
| EUROFER 97 cluster dynamics -> discrete DD, through the schedule | the `irradiated_iron` preset reading the same record from its file | trajectory, history, junction decisions and events bit for bit (25 loops) |
| discrete DD -> material point | the smoke run given the same law parameters by hand | every file bit for bit; dispersed-barrier stress to 1e-14 |
| The schedule | staggered by hand; the implicit coupled solution; replay | iterated to 1e-12; an asynchronous run replayed bit for bit |
| The chain from one model document (MB-2) | the same chain through the ports | bit for bit (25 loops); with cluster dynamics running, the document run equals its replay |
| Smoke runs from example documents (MB-1, all ten models with drivers) | each driver's own smoke run | file by file, bit for bit for arrays and character for character for text |

In the chain the discrete-DD hardening is the loops' obstacle hardening from their measured row strength (loop-obstacle-strength steps L2 and L4: `data/loop_obstacle_strength.json`, evaluated by discrete DD at the loops it receives; at 2 dpa alpha_obstacle = 0.275 over both loop families, 18.0 MPa resolved), with the statistical factor 0.81 and the root-sum-square of the two families assumed until the random fields (L3) measure them (before 0.5.7: an assumed alpha_obstacle = 0.4).
