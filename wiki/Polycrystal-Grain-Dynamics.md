# Polycrystal grain dynamics

`material_models/polycrystal_grain_dynamics/`

A polycrystal seen as a **grain network** whose boundaries migrate: grain growth, recrystallization of deformed grains, and the evolution of the grain-size distribution under annealing (and, in the plan, irradiation). The class is separate from [Mechanical properties](Mechanical-Properties.md), whose state is the dislocation content of the grains, not the grains themselves; the two are planned to meet through the stored energy of deformation.

The class was opened in release 0.2.0 by author decision, from the ENNDS field `materials_science` (its vocabulary table and the planned `tungsten_recrystallization_vertex_dynamics`). ENNDS had no code or tests for that field. Everything built here is new in AIMMS, from the grain-growth and recrystallization plan in `docs/development_plans/grain_growth_and_recrystallization/` (Part I surveys five model families; Part II stages the work).

## Models

| Model | Formulation | Solver | Status |
|---|---|---|---|
| `polycrystal_boundary_network_vertex_dynamics` | PT–DET: vertex positions of a two-dimensional boundary network, with T1, T2 and remeshing events; MF–DET mean-field laws (stage 0) | C++ `vertex_dynamics_kernels` (pybind11); the march in `solvers/deterministic/event_driven/vertex_march/` | stages 0, 1 and 2 built (releases 0.2.1 to 0.2.4; study records and report in 0.3.2) |
| `polycrystal_stochastic_lattice_dynamics` | PR–STOCH: a grain label per lattice site, flip channels with physical rates (Potts and kinetic Monte Carlo), 2D and 3D | C++ `lattice_dynamics_kernels` (pybind11); the marches in `solvers/stochastic/monte_carlo/lattice_march/` | stage 3 built (release 0.2.5; records and report in 0.3.2) |
| `recrystallization_kinetics_network` | MF–DET: deformed and recrystallized fractions and the moments of the extended nuclei (KJMA); Cahn's boundary nucleation; first-order recovery | the engine's StiffOdeIntegration | stage 4 built (release 0.4.6): V4.1, V4.2, V4.3, V4.5, V4.6 met |
| `polycrystal_phase_field_dynamics` | PF–DET: a grain map (threshold dynamics) or one order parameter per grain (multi-order-parameter Allen–Cahn) on a periodic 2D or 3D grid | C++ `phase_field_kernels` (pybind11, pocketfft); the marches in `solvers/deterministic/pde/phase_field/` | stage 6, task 6.3 (release 0.4.10): the continuum reference; V6.1 and V6.5 met |
| `tungsten_recrystallization_vertex_dynamics` | MF–DET (the vertex form not built) | Python | stage 7 (0.4.19): the anneal of cold-worked tungsten on the stage-4 network, calibrated on Yu et al. 2017; driver, notebook, recorded study (V7.1 to V7.4). After McElfresh and Marian, *Acta Mater.* 245 (2023) 118631 |

By the author's decisions on the plan (2026-10-16; `tungsten_recrystallization_vertex_dynamics/PLAN.md`) the class holds four models: the vertex, lattice, recrystallization and tungsten models above (`recrystallization_kinetics_network` created in 0.4.6, stage 4). By the decisions of 2026-10-23 a fifth, `polycrystal_phase_field_dynamics`, holds the continuum reference of stage 6. Solvers go to `solvers/`, not the models; the models keep their physics kernels (forces, rates, energies) and bindings and compile the solver sources they need.

## The vocabulary

`vocabulary/README.md` holds the grain-network table, ported from ENNDS unchanged:

| Engine kind | Grain network (recrystallization, grain growth) |
|---|---|
| state | grain: deformed or recrystallized; size, orientation, stored energy |
| inflow | none in a closed sample |
| conversion | nucleation of strain-free grains, recovery |
| interaction | boundary migration between neighboring grains |
| outflow | none; volume is conserved |

It is the first class in which the network is embedded in space and its topology changes during a run. Total area (volume) is the conserved quantity.

The stage-0 grain-boundary code is in the vocabulary tier (moved there from `mechanical_properties/vocabulary/` in release 0.2.1, author decision):

| Module | What it declares |
|---|---|
| `crystal_orientation.py` | unit-quaternion orientations (crystal to sample), uniform random orientations from a seed, the cubic (24) and hexagonal (12) rotation groups, misorientation and disorientation angle and axis |
| `grain_boundary_laws.py` | Read–Shockley energy with a high-angle plateau, Arrhenius mobility (optionally with Humphreys's low-angle factor), stored energy $\alpha\mu b^2\rho$ and the driving pressure between two grains |

Every law is built from an engine `ParameterTable` (value, unit, symbol, description, source); no value is held in the code, and the units of the inputs are checked. Tests: `validation/tests/polycrystal_grain_dynamics/vocabulary/` (V0.1, V0.2).

## The stages

| Stage | Content | Where | Release |
|---|---|---|---|
| 0 | vocabulary; Voronoi and Laguerre tessellations (2D and 3D); the measurement library; Burke–Turnbull, Hillert and Zener laws as MF–DET networks | vocabulary; vertex model | 0.2.0 (pull request #6), moved to this class in 0.2.1 |
| 1 | the C++ two-dimensional vertex dynamics: line tension with lumped boundary drag, T1 and T2 events, integer grain labels, an adaptive Heun march, periodic cells | vertex model | 0.2.2 (pull request #8); the V1.7 study from 4×10⁴ grains in 0.2.3 |
| 2 | misorientation-dependent energy and mobility, triple-junction mobility, second-phase particle pinning, the T1 "pinch" option (every option off by default) | vertex model | 0.2.4; study records and report in 0.3.2 |
| 3 | the stochastic lattice model: residence-time (n-fold way) march, colored parallel update, orientation classes, stored energy, a rate-theory clock | lattice model | 0.2.5; records of V3.4 to V3.7 and report in 0.3.2 |
| 4 | recrystallization kinetics: the MF–DET KJMA network (site saturation, constant rate, Cahn's boundary nucleation, first-order recovery; V4.1 to V4.6 met); nucleation and growth into the stored energy on the lattice (V4.1, V4.2 short there: the Eden growth law; V4.4 against KJMA with the lattice's own growth law, short by its 0.01 rule, within 1 to 3 standard errors in 2D) | `recrystallization_kinetics_network`; lattice model | 0.4.6 |
| 5 | coupling to crystal plasticity and to defect kinetics through the 0.4.0 ports: the stored-energy pressure in the vertex model (V5.1, V5.4, V5.5 met), a deformed polycrystal into the vertex and lattice models, the annealed material point into the recrystallization network, irradiation clusters as Zener particles (V5.2, V5.3 met); V5.6 qualitative: the direction of motion met, the Taylor aggregate too uniform for the cold-worked case | vertex, lattice and recrystallization models; `interfaces/internal/` | 0.4.8 |
| 6 | three-dimensional networks and a continuum reference, done: the continuum by FFT (threshold dynamics and Allen–Cahn, 0.4.10; many grains and V6.6, 0.4.15) and by finite elements (0.4.18); the engine's two-complex (V6.2 exact) and the 3D boundary network of triangulated sheets (0.4.18: V6.1 met; V6.3 and V6.4 short, first order; I–H transitions not implemented) | `polycrystal_phase_field_dynamics`; vertex model; engine | 0.4.10, 0.4.15, 0.4.18 |
| 7 | cold-worked tungsten against measured kinetics, done: Cahn boundary nucleation with a recovering stored energy, (M_0, Q_m) calibrated on two anneals of Yu et al. 2017; V7.1 met at 1250 and 1300 C (0.86, 0.85); the Avrami exponent short; Q_app 202 kJ/mol; Sobol indices; Zener retardation for irradiated W | tungsten model, lattice model | 0.4.19 |

Release 0.3.0 moved the vertex march and its topological events to `solvers/deterministic/event_driven/vertex_march/`, and the two lattice marches to `solvers/stochastic/monte_carlo/lattice_march/` (git mv, code unchanged; the locked runs hold). The grain-growth work runs as its own release track beside phases 4 to 6, so its releases take patch numbers of the current minor version.

## `polycrystal_boundary_network_vertex_dynamics`

| | |
|---|---|
| Import | `material_models.networks.polycrystal_boundary_network_vertex_dynamics.model` |
| Contract | `physics.yaml` (component kind `network`; study type `time_dependent`; conditions `anneal` and `pinning_particles`) |
| Build | `driver.build()` (the compiled-solver bridge, into the per-user cache), or the top-level CMake option `AIMMS_BUILD_VERTEX_DYNAMICS` |
| Tests and locks | `validation/tests/networks/polycrystal_boundary_network_vertex_dynamics/` |
| Reports | `docs/Papers/polycrystal_boundary_network_vertex_dynamics/`: `grain_boundary_benchmarks.pdf` (stage 0), `two_dimensional_vertex_dynamics.pdf` (stage 1), `anisotropy_junction_mobility_and_pinning.pdf` (stage 2) |

**Conserved.** The total area of a periodic cell (to round-off) and the closure $`D\,L = 0`$ of the boundary network (in integers, checked at every event).

**Layout.** `model/polycrystal_tessellation.py` (the tessellation generator; by the plan it moves to `geometry/generators/`, which is still a placeholder), `model/mean_field_grain_growth.py`, the C++ physics kernels `model/boundary_network.*`, `vertex_velocity.*`, `boundary_properties.*`, `particle_pinning.*` and the bindings; `model/compiled_vertex_dynamics.py` (pre- and post-processing); `postprocessing/` (`grain_statistics.py`, the measurement library; `self_similarity.py`, the V1.7 criterion fixed before the large runs were analyzed; `analytic_growth_laws.py`, the closed forms of V2.1 to V2.4; pictures and movie); `studies/` (`normal_growth.py`, `junction_mobility.py`, `zener_pinning.py`, `abnormal_growth.py`, `anisotropic_growth.py` on `case_runner.py`, a process per case, resumable).

**Driver.** Dictionaries `NETWORK` (kind `"voronoi"`, `"lognormal_laguerre"` or `"perturbed_lattice"`; 400 grains; seed; boundary spacing 0.25), `MATERIAL` (`benchmark_units`, $\gamma = M = 1$; `misorientation_benchmark`; temperature), `BOUNDARIES` (energy law `"uniform"` or `"read_shockley"`, mobility law `"uniform"` or `"humphreys"`, tilt symmetry `"cubic"` or `"hexagonal"`, floors, a special grain), `PARTICLES` (area fraction, 0 by default; radius; release angle), `MARCH` (tolerance 1e-3, junction drag, junction mobility), `EVENTS` and `OUTPUT`. With every stage-2 setting off, the march is the stage-1 march bit for bit.

| Preset | Meaning |
|---|---|
| `reference` | a 400-grain periodic Voronoi network to t = 4 |
| `smoke` | 60 grains to t = 0.5 |
| `stage_two_smoke` | 100 grains with Read–Shockley energy, Humphreys mobility and particles (fraction 0.01), to t = 0.5 |

Observables (`physics.yaml`): `grains` (against time), `grains_end`, `aboav_weaire_a`, `largest_area_deviation`, `largest_closure_residual`. Ports (`ports.yaml`): outputs `polycrystal_tessellation` and `grain_statistics`; no typed connection yet.

### Validation records

| Test | Acceptance | Measured | Verdict |
|---|---|---|---|
| V0.3 tessellation | areas sum to the domain; three edges per interior vertex; $`D\,L = 0`$ | exact checks, with the locked tessellations (`reference/tessellation_cases.*`), platform-independent since 0.2.1 (canonical vertex order) | tested |
| V0.4 Burke–Turnbull network | $`\langle R\rangle^2 - R_0^2 \propto t`$ | against its closed form; the mean-field lock (`reference/mean_field_cases.*`) within 200 integrator tolerances | passes |
| V0.5 Hillert distribution | normalization and moments | analytic | passes |
| V1.1 shrinking 100-gon | ≤ 1e-6 | 1.43e-10 | met |
| V1.2 triple junction | 120 ± 1°; ≤ 1e-3° | 5.1e-5° | met |
| V1.3 von Neumann–Mullins, 144 grains | ≤ 1 % | 0.227 % (n ≠ 6), 0.326 % overall | met |
| V1.4 total area, 2751 steps, 311 T1, 222 T2 | < 1e-12 | 1.33e-15 | met |
| V1.5 closure $`D\,L`$ | exact | 0 violations | met |
| V1.6 time-step convergence | order ≥ 1.9 (20-gon), ≥ 1.5 (lattice) | 3.31, 1.94 | met |
| V1.7 growth exponent | n = 0.5 ± 0.02 | 10⁴ grains: 0.608 [0.578, 0.637]; three seeds of 4×10⁴ grains: steady windows in two (0.454/0.486 and 0.485/0.545, log-log/offset), none in the third | short by its fixed rule; the growth itself is parabolic (d⟨A⟩/dt constant at 1.11 to 1.12) |
| V2.1 Young–Herring angles; anisotropic von Neumann–Mullins | 1° | 2.1e-4°; rate within 0.13 % | met |
| V2.2 boundary- against junction-controlled shrinkage (72 cases) | collapse over eleven $`M_j`$ | 0.5 % (n = 4), 0.02 % (n = 5), 29 % (n = 3, start-up); $`\Lambda^*`$ fitted and reported | met for n = 4, 5; short for n = 3 |
| V2.3 pinned limiting size (15 cases of 10⁴ grains) | fit $`R_{\lim} = a\,r^p f^{-b}`$ | b = 0.497 ± 0.005, p = 0.915 ± 0.012; release-force exponent 1.44 ± 0.18 | stated: b is the 2D simulations' 1/2, not Zener's 1; release exponent short of the 2.8 relayed |
| V2.4 abnormal growth (22 cases, 4000 grains) | wetting threshold g = 1/2 | runaway in 4 of 4 below, 0 of 10 above (f = 1) | threshold reproduced |
| Task 2.4 anisotropic growth (4 cases of 10⁴ grains) | recorded | isotropic 0.473 / 0.559; anisotropic cases slower, no self-similar window; one case failed at t = 3.18 on an inverted three-sided grain that the T2 rule exempts | recorded; one case failed (a correction of the shared solver, left to the author) |

The locks compare integer outcomes (grain labels, sides, event counts, T2 records) exactly and areas and T2 times within a factor of the march tolerance (200, or 400 for the anisotropic lock) that is at least twice the measured global error; a test checks that error on every platform. The study records are `reference/*_study.json`, `reference/normal_growth_10000.json` and `reference/growth_40k.json`; the tests recompute each recorded analysis. The task-2.4 offset-power exponent is held to 3e-6 (ten times the measured difference between CI runners), the windows exactly and the log-log fits to 1e-9 (author decision of 2026-10-22). `AIMMS_VERTEX_FULL=1` adds the longer cases.

## `polycrystal_stochastic_lattice_dynamics`

| | |
|---|---|
| Import | `material_models.continua.polycrystal_stochastic_lattice_dynamics.model` |
| Contract | `physics.yaml` (component kind `mesh`; study type `time_dependent`; condition `anneal`, the lattice temperature) |
| Build | `driver.build()` (the compiled-solver bridge), or the top-level CMake option `AIMMS_BUILD_STOCHASTIC_LATTICE` (OFF by default) |
| Tests and locks | `validation/tests/continua/polycrystal_stochastic_lattice_dynamics/` |
| Report | `docs/Papers/polycrystal_stochastic_lattice_dynamics/stochastic_lattice_grain_growth.pdf` |

**The method.** Periodic square or simple cubic lattices with neighbor shells `first`, `second`, `third` and their colorings (`model/site_lattice.*`); flip channels (site, new label) with the Potts energy change, orientation-class tables and stored energy, proposals `neighbor_labels` or `all_labels`, rate laws `metropolis`, `glauber`, `symmetric`, and a frozen interior (`model/flip_rates.*`); splitmix64, counter-based draws and exp and log in IEEE operations only, so the same bits on every platform (`model/portable_arithmetic.*`). Two marches: the residence-time march with composition-rejection selection, and the colored update (a Lie–Trotter split by color, OpenMP, bit-identical for any thread count). The physical clock $\nu = M\gamma/(k a^2)$ uses the reduced mobilities calibrated in V3.3 (`parameters/lattice_mobility_calibration.json`). **Conserved:** the number of sites; with stored energy, the energy left equals the stored energy of the unswept sites exactly.

**Driver.** Dictionaries `MICROSTRUCTURE` (`"voronoi"`, `"random"` or `"spherical_grain"`; dimension; size; grains; seed), `LATTICE` (shell `"second"`, rate law `"metropolis"`, proposal `"neighbor_labels"`, temperature 0.5, interior), `MARCH` (method `"residence_time"` or `"colored_sweep"`; seed; time step; threads), `MATERIAL` and `OUTPUT`.

| Preset | Meaning |
|---|---|
| `reference` | a 2D 256² lattice from 2000 Voronoi grains to a lattice time of 200 |
| `smoke` | 64² from 150 grains to 10 |

Observables: `grains`, `mean_area`, `aboav_a`, `grains_end`, `mean_sides_end`, `events`, `end_time_seconds`. Ports (`ports.yaml`): inputs `grain_map`, `site_fields`, `boundary_parameters`; outputs `grain_map`, `grain_statistics`; no typed connection yet.

### Validation records

| Test | Measured | Verdict |
|---|---|---|
| V3.1 master equation (10⁵ trajectories, five cases) | Pearson chi-square p = 0.43 to 0.97 (acceptance p > 0.01) | met |
| V3.2 detailed balance | paired rate ratios exact; Boltzmann stationary with `all_labels` (with `neighbor_labels` a single-site island has no reverse flip, recorded) | met |
| V3.3 shrinking grain (2D and 3D, kT/J = 0 to 0.75) | R²(t) linear; extended-shell runs within 1.7 % (2D) and 0.8 % (3D) of $`R_0^2`$ and inside the anisotropy band; the colored update first order in its step | met |
| V3.4 normal growth (2D 2048², 3D 256³, three seeds each) | 2D log-log 0.477, 0.463, 0.467 and offset 0.538, 0.437, 0.480 against 0.49 ± 0.02; 3D log-log 0.468, 0.465 and offset 0.638, 0.557 against 0.48 ± 0.04; no steady window in 3D seed 1 | short in both dimensions by its rule |
| V3.5 lattice pinning (18 runs) | pinned at kT = 0 for the 2D first and third and the 3D first shells; exponents 0.44 to 0.50 for the extended shells at kT > 0 | recorded |
| V3.6 against the vertex model on the same microstructures | area rate 1.6 to 3.9 % above the vertex model's with nothing fitted; size distributions within L1 0.086; $`\sigma_n`$ 0.09 to 0.10 higher, cause not established | reported |
| V3.7 parallel scaling | identical labels and flips on 1, 2 and 4 threads; speedup 1.45 to 1.67 on 2 cores | met |

Eleven locked runs of both marches cover every option path (`reference/lattice_locks.*`). The recorded studies are recomputed by `test_recorded_studies.py`: windows exactly, float measures and log-log exponents to 1e-9, and the V3.4 offset-power exponent (an iterative fit) to 1e-4 of each fit's standard error (author decision of 2026-10-22). `AIMMS_LATTICE_FULL=1` reruns the shrinking-grain calibration of one setting.

**Open.** The lattice model holds verbatim copies of the vertex model's measurement library and self-similarity criterion; their promotion to the class tier (move, imports, deletion of the copies, as three commits) is an open item for the author.

## `polycrystal_phase_field_dynamics`

| | |
|---|---|
| Import | `material_models.continua.polycrystal_phase_field_dynamics.model` |
| Contract | `physics.yaml` (component kind `mesh`; study type `time_dependent`) |
| Build | `driver.build()` (the compiled-solver bridge), or the top-level CMake option `AIMMS_BUILD_PHASE_FIELD` (OFF by default); pocketfft is fetched at its pinned commit |
| Tests and locks | `validation/tests/continua/polycrystal_phase_field_dynamics/` |

**Threshold dynamics** (Merriman–Bence–Osher) convolves each grain's indicator with the heat kernel of time
$`M\gamma\,\Delta t`$ and gives each cell to the largest; **Allen–Cahn** carries one order parameter per grain with the
Moelans energy ($m = 6\sigma/\ell$, $\kappa = 3\sigma\ell/4$, $L = 4\mu/3\ell$), semi-implicit in Fourier space and first
order in $\Delta t$. Both give $v = M\gamma K$ for isotropic boundaries. A shrinking sphere follows
$`R^2 = R_0^2 - 4M\gamma t`$ within 0.48 % (threshold dynamics, $128^3$) and 0.62 % (Allen–Cahn, $64^3$); the Allen–Cahn
rate converges as the square of the width over the radius, threshold dynamics below 1 % as the grid and step shrink
(not monotonically in 2D). Four locked runs: label maps exactly, order parameters to $10^{-10}$.

**Many grains (0.4.15).** `METHOD.convolution = "local"` convolves each grain only in its own padded periodic box, and
`METHOD.time_step_rule = "grain_size"` sets $`M\gamma\,\Delta t = \alpha h \bar R`$ ($\alpha = 0.5$) so that the boundaries
keep moving as the grains grow. The recorded study (`studies/normal_growth.py`; three seeds of $256^3$ from 80,000 to
2,000 grains, 5.5 minutes each) gives 13.72 to 13.78 faces per grain (theory 13.766), a Weibull shape of 2.82 to 2.99
(2.762) and a self-similar distribution (KS distance at most 0.025 across the window). Its growth exponent is 0.46 to 0.48
by the log-log slope, as on the 3D lattice; by Elsey's offset power law it is 0.46 to 0.56, against their 0.501 to 0.518,
a fit too loose over 25 samples to separate the methods. In 2D, von Neumann–Mullins holds to 1 % at $\bar R = 15h$ and
4 % at $29h$. The 3D rate of MacPherson and Srolovitz (V6.4) needs mean widths and triple lines, which the boundary
network of task 6.2 will have.

## The three-dimensional boundary network (vertex model, 0.4.18)

The engine's `TwoComplex` (vertices, edges, faces, 3-cells; integer boundary operators, closure exact) is meshed into
triangulated sheets in a periodic box (`model/surface_network.py`) and marched in C++
(`solvers/deterministic/event_driven/surface_march/`): area-gradient forces with lumped drag (v = MγK in a sheet), Heun
steps at Δt ∝ h², smoothing, flips, splits, collapses and the removal of a vanishing four-faced grain. The mean width and
triple-line length of every grain are mesh sums, so MacPherson–Srolovitz is a direct check. A sphere shrinks within
0.11 %; Kelvin's packing relaxes to 1.3° RMS of 120° and the MacPherson–Srolovitz rate is met to 87 % at the finer
spacing, both converging at first order (the lumped drag of the triple lines). The I–H transitions are not implemented:
the march stops with that reason, so 3D coarsening runs on the continuum.

## Cold-worked tungsten (stage 7, 0.4.19)

The anneal is mean-field: nuclei on the prior boundaries at saturation (Cahn), every front at G = M(T) αμb²ρ(t) with
second-order static recovery, so the closed form R(t) = (Mαμb²/k_r) ln(1 + k_r ρ₀ t) holds and the stage-4 network
reproduces it to 2e-6. No source gives a boundary mobility of tungsten, so (M₀, Q_m) are fitted exactly to the half
times of Yu et al. (2017) at 1200 and 1350 °C; at the held-out 1250 and 1300 °C the model's half times are 0.86 and
0.85 of the measured (V7.1, within 1.5). The Avrami exponents, 0.43 to 0.47 against the measured 0.81 to 0.90, are short:
the plan's recovery coefficient is an upper bound and recovery is too fast. Sobol indices put 98 % of the held-out error
on the recovery activation energy. Irradiation is a parametric case: Zener pinning by 5 nm bubbles raises the half time
16 to 49 % at f = 1e-6 and stops the front above 3e-6. Run it from `simulations/run_simulation.ipynb`.

## Tests and CI

`validation/tests/polycrystal_grain_dynamics/` is in the CI fast list; at release 0.3.2 the class ran 138 passed and 3 skipped. CI builds the compiled solvers (vertex, lattice and, since 0.4.10, phase field) and runs their tests on Linux, macOS and Windows; every compiled test skips with a stated reason when its solver is not built.

## Run it

**From a model document:**

```bash
aimms new-project grains_smoke --from networks/polycrystal_boundary_network_vertex_dynamics/examples/smoke.aimms
aimms run ~/AIMMS_projects/grains_smoke/grains_smoke.aimms
```

The lattice model's example is `continua/polycrystal_stochastic_lattice_dynamics/examples/smoke.aimms`; each model also has `examples/reference.aimms`.

**From the driver:**

```python
from material_models.networks.polycrystal_boundary_network_vertex_dynamics.model import (
    simulation_driver as driver)

executables = driver.build()
cfg = driver.configure("stage_two_smoke")
output = driver.create_output(cfg, executables)
summary = driver.gather(cfg, driver.run(cfg, output), output)
output.finish(summary)
```

The lattice driver (`...polycrystal_stochastic_lattice_dynamics.model.simulation_driver`) has the same functions. A driver run outside a project writes to `<projects>/scratch/<model>/runs/`; the tracked finished runs are `simulations/reference_output/vertex_reference/` and `lattice_reference/`. Each model also has the eight-section notebook `simulations/run_simulation.ipynb`. See [Running a simulation](Running-a-Simulation.md) and [Model builder](Model-Builder.md).

## 3D pictures and ParaView files

A 3D run of the lattice or phase-field model writes, for each pictured sample:
- `figures/volume_<k>.png`: the grain map with one octant cut away so the interior shows, drawn off screen by PyVista
  (`aimms/results/grain_labels/volume_pictures.py`, shared by the class's models);
- `vtk/labels_<k>.vti`: the map as VTK image data (`geometry/io/vti.py`), to open in ParaView and rotate, slice or
  threshold by label.

`OUTPUT.volume_pictures` and `OUTPUT.vtk_files` (both on by default) turn them off; a 2D run writes neither. Without
PyVista (the extra `visualization`) the pictures are skipped and `summary.json` says so. Since 0.4.12.

## Scene exports (1.7.5)

The lattice and phase-field models export their kept label maps (`OUTPUT.animation_states`) as scene stages for the
rendered animations (the scene export `grain_map`; one adapter of the class, `postprocessing/label_scene_export.py`;
the labels on both sides and, with volumes, as an Int32 grid of every state; in benchmark units the stage is in lattice
sites or grid cells (`metersPerUnit` 1, nominal). The display is the MP4's: every grain in the fixed color of its label
(`volume_pictures.grain_colors`; `label_colors` gives the same numbers as before), the final tier drawing the voxels
with the far octant cut away and the boundary cells darkened, the isometric view turning. The rendered movie of that release was removed from the repository (author decision 2026-11-13: the tracked movies are the ones made the original way); the model's movie is 
[`grain_growth_3d_cutaway.mp4`](../media/visualization/animations/continua/polycrystal_stochastic_lattice_dynamics/grain_growth_3d_cutaway.mp4).

## Couplings (planned)

Input: the stored energy per grain from the dislocation densities of the [Mechanical properties](Mechanical-Properties.md) models. Output: the grain-size distribution, which sets the grain-boundary sink strength of the [Radiation damage](Radiation-Damage.md) models and the Hall–Petch term of the plasticity models. These are the plan's stage 5, through the internal-interface ports of release 0.4.0 ([Internal interfaces](Internal-Interfaces.md)); no grain-dynamics port is connected yet.

## Grain-edge networks for foams (0.4.25)

The vertex and continuum models publish their grain-edge (triple-line) networks through the port
`grain_edge_network/1` (`geometry/generators/grain_edge_network.py`): a Voronoi or Laguerre tessellation, the relaxed
3D boundary network, or a grown microstructure replaced by its fitted Laguerre tessellation. The
[porous foam model](Porous-Materials.md) turns them into open-cell foams (the printed lattice did until 0.4.37); the
grain-growth report shows four, Section 6.8.

## Read more

- `material_models/classes/polycrystal_grain_dynamics/README.md`, the class `PLAN.md`, and each model's `README.md`, `APPLICATION.md` and `PLAN.md`
- The plan: `docs/development_plans/grain_growth_and_recrystallization/grain_growth_and_recrystallization_plan.pdf`
- [Event-driven march](Event-Driven-March.md); [Stochastic simulation](Stochastic-Simulation.md); [Geometry](Geometry.md)

## Scene export of the 2D vertex model (1.7.6)

The vertex model's kept networks are exported as scene stages (the scene export `boundary_network`;
the march's, its junctions its kept number of sides, checked at every state), cut into its pieces in the periodic cell,
and the boundaries clipped to the cell; benchmark units; the grains colored by number of sides as the model's pictures,
extruded by a display thickness in the render only. The rendered movie of that release was removed from the repository (author decision 2026-11-13: the tracked movies are the ones made the original way); the model's movie is 
[`grain_growth_2d_vertex_reference.mp4`](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/grain_growth_2d_vertex_reference.mp4).
