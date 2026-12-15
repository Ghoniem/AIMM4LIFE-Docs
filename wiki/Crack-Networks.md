# Fracture: crack networks

`material_models/networks/brittle_fracture/`

## Coupled compression in 2.1.22

The new `pilot_lognormal_coupled_compression` case retains all 64 seed 1 flaws from the earlier
compression movie. The 0.4 mm exclusion distance used to place flaws is independent of the smaller
0.1984375 mm coalescence tolerance during growth.

The disk and cracks now share one solve in this case. Linear boundary elements refine near cracks.
A virtual extension closes the dislocation content at each mouth. Unilateral contact allows sliding
and a closed tip can kink under nonzero shear. A first rim arrival alone allows the run to continue.
The prescribed arcs stop at a spanning separation. Further crushing requires equilibrium and contact
of the separate pieces. The study saves checkpoints every two steps and records the stress field for
the movie. The earlier demonstration remains available for comparison.

## Growth rules in 2.1.21

Crack growth now uses straight segments, distributes panels by length and evaluates each tip on the
solved polyline. The direction corrector is on and the loading margin is 1%.

A closed tip kinks when the magnitude of its mode II stress intensity exceeds
`MODEL["shear_kink_toughness"]` in Pa√m. The default threshold is zero. Either sign can cause growth,
with the sign setting the kink direction. At zero onset the quasi-static program keeps the current load.

A tip now snaps to the rim only when it grows outward and finishes within 1% of the disk diameter.
For the 25.4 mm disk, that leaves a gap of at most 0.254 mm. The previous 5% band could pull a tip
back to the rim even when the crack grew inward.

The model counts a peripheral chip as a fragment. With snapping enabled, the disk separates when
two or more pieces touch the rim and one connected crack network spans more than 90° of the rim.
The separation stop and the recorded statistics use the same rule. Setting
`MARCH["rim_snap_fraction"]` to `None` retains the earlier loaded-arc test.

Three of the four single-crack references split into two fragments. In the fourth, the inclined
quarter-radius crack, both tips stopped 0.683 mm from the rim at step 53. The next increment
required 13.94 times the reference load, above the prescribed limit of 10. The disk remained intact.

To vary opening toughness, set `MODEL["toughness_field"]` to a CSV grid with columns
`x_m,y_m,K_c_Pa_sqrt_m`. The model interpolates bilinearly and uses the workbook value at zero-valued
nodes and outside the grid. The run summary records the file's SHA-256 digest.

Use the `inherited_tip_evaluation` preset to reproduce earlier marches. Start fresh designs for the
corrected simulations. Earlier pilot checkpoints belong to the previous method.

## Model

The fracture class: cracks and, in the plan, voids, as networks that grow, join and reach the boundary. It has one built model and one planned:

| Model | System | Formulation | Status |
|---|---|---|---|
| `brittle_fracture` | crack networks in a brittle elastic solid in plane strain, by the variational crack element method (VCEM) | PT–DET, event driven | ported in release 0.2.0 (phase 2) from ENNDS application D, `application_fields/mechanics_of_materials/brittle_solid_crack_network_variational` (tag `aimms-freeze`), without a change of physics |
| `ductile_fracture` | void nucleation, growth and coalescence as a network on a porosity axis (a Gurson–Tvergaard–Needleman-type law recast as declared transitions), fed by the polycrystal-plasticity models and by the cavity populations of cluster dynamics | — | planned, phase 7: a skeleton (`README.md`, `PLAN.md`, an empty `ports.yaml`); acceptance is a published GTN porosity-evolution case reproduced to a stated tolerance |

## Compressed-disk fragmentation study

The opt-in `fragmentation/crack_network` study includes seeded flaw populations, exact face reconstruction and stick-percolation statistics. Since 2.0.80 an ensemble of realizations runs from a design file (paused with `--pause`, restarted by the same command, a movie of each run with `--movies`), with power-law statistics of the fragments; the march can use a piecewise-linear dislocation density, cut closed loops out as holes (islands) and fit the tip on four computed points (B-FR13 met at 16 elements a crack). Since 2.0.104 the quench can be driven at a fixed severity (`LOADING["program"] = "fixed_severity"`: the load is set once, to a multiple of the realization's own onset, and held until every crack has arrested), and `studies/few_fragments.py` reads the measures of a few fragments from a run's records (the resolved fragments and their shares, the rim-spanning angle of the crack graph). Since 2.1.15 one or more dominant cracks can be laid over a drawn flaw population (`POPULATION["dominant_cracks"]`: flaws touching a dominant crack are removed, the others stay as drawn), `studies/splitting_measures.py` reads whether a compressed disk split or fragmented (the dominant crack's share of the added length, the other clusters that grew, the separation and its path), and the designs `fr3_splitting_compression` and `fr3_splitting_onsets` hold the series that varies the dominant crack against the flaws; its runs follow the release. Since 2.1.17 the series' case evaluates the tips of a kinked crack on straight segments with the panels shared by length (`MODEL["panel_allocation"] = "by_length"`) and each tip's side read from the solved polyline (`MODEL["tip_side"] = "solver_polyline"`), after three inherited defects of the default path were found in the first reference run (the two ends of a symmetric crack read differently on the spline geometry, a grown crack's first segment left with two panels, and the kink turned to the wrong side for some numberings), and a direction corrector (`MODEL["direction_corrector"] = "new_tip_symmetry"`) that solves once more on the predicted increments so that the path does not zig-zag; the defaults are unchanged and earlier disk runs on them are to be made again before any number is claimed. The four-flaw regression records a topology mismatch after the second growth increment. [Fragmentation theory and benchmark](Theory-Crack-Networks.md#fragmentation-of-a-compressed-disk)

## The vocabulary

`fracture/vocabulary/README.md` is the "Crack networks" column of the ENNDS mechanics-of-materials vocabulary, split by class in 0.2.0, to be extended with damage states. It has no code yet (the promotion rule).

| Engine kind | Crack networks |
|---|---|
| state | a crack branch, a junction, a tip |
| inflow | flaw nucleation |
| conversion | tip advance; branching |
| interaction | coalescence of two branches |
| outflow | a crack reaching the boundary |
| conserved | closure of the net Burgers vector |
| auxiliary variables | panel geometry |

## `brittle_fracture`

`material_models/networks/brittle_fracture/`

A brittle elastic solid in plane strain with one crack or a network of cracks: unbounded under remote stress, or a diametrically compressed (Brazilian) disk. The question is how a population of cracks grows, kinks, joins and reaches the free surface, and when the network spans the body (fragmentation).

| | |
|---|---|
| Import | `material_models.networks.brittle_fracture.model` |
| Model-builder contract | `physics.yaml` (component kind `network`; study type `quasi_static_loading`) |
| Ports | `ports.yaml` |
| Model card | `model_card.yaml` |
| Model documents | `examples/smoke.aimms`, `examples/reference.aimms` |
| Tests and locked references | `validation/tests/networks/brittle_fracture/` |
| Paper | `docs/Papers/brittle_solid_crack_network_variational/` |
| Source | `github.com/Ghoniem/Fracture`, tag `v4.1.1` (`32d6e2d`): `vcem/` and `tutorials/`, migrated into ENNDS in stages D0 to D4 |

The method is that of N. M. Ghoniem, *J. Mater. Sci.: Mater. Theory* **10**, 6 (2026) (the method) and **10**, 9 (2026) (finite domains); the fragmentation study is in preparation.

### The method

- **A crack is a distribution of edge dislocations.** Each crack element carries an opening density $`b_I`$ and a sliding density $`b_{II}`$.
- **Constrained least squares.** The densities minimize the traction on the crack faces, subject to closure: no net Burgers vector in a connected crack, no jump at a tip, the jumps of the branches at a junction summing to zero.
- **A finite body** enters through constant-element boundary elements (Kelvin kernels); the field of the disk is corrected for the cracks.
- **Growth.** A tip whose stress intensity exceeds the toughness advances in the direction of the maximum hoop stress.

### The network as a state graph (PT–DET)

`model/network_declaration.py` declares five states and eight events of the four transition kinds:

- **States.** `vertex[degree]`: degree 1 is a tip, degree 2 a kink inside a branch, degrees 3 and 4 a junction; `segment`, a straight piece of crack between two vertices.
- **Events.** inflow: `nucleation`; conversion: `tip_advance`, `tip_branching`; interaction (coalescence): `vertex_meets_segment`, `vertices_coalesce`, `segments_cross`, and the numerical `kink_removal`; outflow: `boundary_arrival`.
- **Conserved.** On the graph, the engine law `segment_ends` (the sum of vertex degrees minus twice the segments), which only nucleation and boundary arrival change; the engine checks that every conversion and interaction conserves it. Physically, closure, which is a property of the solution and is measured after every event (`model/closure_residuals.py`).

Events are not drawn from rates: the growth march (`model/crack_network_march.py`, on `solvers.deterministic.event_driven.EventDrivenMarch`) produces them from the stress intensity factors and the geometry, records the events of every step and checks that they account for the change of the census. See [Event-driven march](Event-Driven-March.md).

### Two engines and the solvers they use

`ENGINE["engine"]` is `"python"` (the specification) or `"cpp"` (the production kernels, a pybind11 module built from `model/CMakeLists.txt`, about a hundred times faster). The twelve parity tests of the source hold them together. The pieces live in three places since release 0.3.0:

| Piece | Location |
|---|---|
| crack solver, panel discretization, closure constraints, propagation, topology, the edge-dislocation kernel | `model/` (`crack_solver/`, `propagation/`, `network_generation/`, `elasticity_kernels/`) |
| the constrained least-squares solve (null-space method, Python and C++) | `solvers/linear_algebra/null_space/constrained_least_squares.{py,cpp,h}`; `model/constrained_least_squares.py` is an alias. See [Nonlinear and linear solvers](Nonlinear-and-Linear-Solvers.md) |
| the plane boundary-element solver and the Kelvin kernels | `solvers/deterministic/pde/boundary_elements/plane/`; the disk, its coupling with the cracks and the topology update stay in `model/boundary_elements/`. See [Boundary elements](Boundary-Elements.md) |

The model's `CMakeLists.txt` compiles the solver sources it needs into its own module. The compiled constrained solve has two methods:

| `constraint_solver` | Method | Note |
|---|---|---|
| `"null_space"` | the specification's null-space method, in C++ | the default since 2026-10-02; takes the rank-deficient systems too (the junction unknowns make the matrix two columns wider than tall) |
| `"bordered_lu"` | the source's: LU of the bordered system on the normal equations | preset `frozen_source`, with which the source's runs were locked; sends rank-deficient systems to Python; wrong on ill-conditioned systems |

### Presets

The driver has the dictionaries `CASE` (problem `"disk_compression"`, `"kinking_growth"` or `"inclined_crack"`, its workbook in `parameters/` and the network sheet), `ENGINE`, `MODEL` (the repaired-or-source settings below), `MARCH`, `PARAMETER_OVERRIDES` and `OUTPUT`.

| Preset | Problem | Time |
|---|---|---|
| `reference` | the workbook's disk case (a vertical crack with two branches), grown until no tip has a driving force: 19 growth steps with the defaults of 2026-10-03 (the source's settings, `frozen_source`, take 27), the null-space solve | under 1 min |
| `frozen_source` | the same case with the source's bordered solve and every source setting: the run locked from the source | under 1 min |
| `closure_conserving` | equal to the defaults since 2026-10-03 (junction model `"closed"`, null-space solve, crack ends that stay on the free surface); the name is kept for the runs that used it | about 1 min |
| `flaw_population` | 21 flaws in the same disk (sheet `CRACK_NETWORK_RANDOM_1`); 50 steps do not fragment it | 13 min |
| `kinking_growth`, `inclined_crack` | the two tutorials of the source, on the Python engine | 1 min each |
| `smoke` | two growth steps of the reference case | 10 s |

**Observables** (`physics.yaml`): `L_total` (total crack length), `alpha` (crack density), `Q` (alignment with the load), `P_infinity` (fraction of the length in the longest spanning component), the closure residuals `closure_crack_burgers_vector` and `closure_tip_jump` (all per step, `step_history.csv`); `delta_a` and `theta` per growth increment (`growth_reports.csv`); `steps` and `first_step_with_spanning_cluster`. **Ports** (`ports.yaml`, initial declaration): the case workbook, problem, network sheet, engine, constraint solver, model settings, steps and overrides in; total crack length, crack density, connectivity, spanning fraction, the state-graph census, closure residuals, tip stress intensities, growth reports, events, the final network and the state graph out.

### Validation

| Comparison | Result |
|---|---|
| The source's twelve C++-against-Python and regression tests | all pass |
| Growth of a branched crack in the disk (27 steps), against the run locked from the source | order parameters and total length to the last digit; K_I of every tip to 1e-6 |
| The disk growth with the null-space default | its own lock: the same network, spanning step and stop; order parameters within 1e-4 of the source's run |
| The two tutorials (kinking crack, inclined crack) | the source's committed tables reproduced |
| The analytic validation set (straight, inclined, arc, branched cracks; Brazilian disk) | reproduced. At the source's settings: K_I of a straight crack within 2.3–6.9 % of $\sigma\sqrt{\pi a}$ by the tip fit; the inclined crack within 2.1 % at 120 elements; the first kink angle −53.13° exact |
| Closure with the junction model `"closed"` and the null-space solve | all three residuals below 1e-11 through the disk growth |

At the move to AIMMS the tests passed with the ENNDS baseline counts: 112 passed, 2 skipped (the two arc-crack sweeps behind `GSD_FRACTURE_FULL=1`). With `GSD_FRACTURE_FULL=1` one inherited failure remains (`test_compiled_engine_reproduces_locked_case[stress_intensity_estimators]`: under the full flag it runs a wider element sweep than the compiled lock holds); it is left as it is and reported for a decision. The historical Brazilian-disk source lock uses a recovered 24-thread BLAS setting in reference-only validation (`reference/source_arithmetic.json`); the lock test passes at its unchanged 1e-9 tolerance.

### Limitations of the source, and their repair

Fifteen limitations of the source were found and recorded in `APPLICATION.md`. By the author's decision of 2026-10-03 each is repaired; a repair that is a setting defaults to the repaired form, and the preset `frozen_source` restores the source's (its locks are still reproduced). `test_source_repairs.py` holds the repairs. Among them: junction models that do not close every crack (now `MODEL["junction_model"] = "closed"`); growth when $`K_I \le 0`$ (now `"arrest"`); the compiled bordered solve on ill-conditioned systems (now the null-space solve); the snap undoing an arrival at the free surface (now `MARCH["boundary_ends"] = "permanent"`); the Peach–Koehler estimate of K, 18–30 % high (a new estimator $`K_{\rm eff} = \sqrt{E' J}`$, within 1 % on a Griffith crack). One item found during the repair is open: the true-arc representation (`edge_kinds=["arc"]`) is 10 to 45 % high with the J estimate; the polyline representation is accurate.

### Acceleration

Measured on the disk growth (27 steps): before the work, 40 % of the time went to evaluating crack splines one position at a time, 26 % to single-point calls into the boundary-element stress and 13 % to the constrained solve. Vectorizing the spline frames and evaluating the disk's stress grid in one parallel call changed no locked number; with the null-space default as well, the disk growth took 31 s instead of 104 s in one measurement. `studies/solver_profile.py` and its recorded profiles hold the measurement. The next steps in the ENNDS plan (column scaling, a sparse null-space basis, reassembly of only what a growth step changes, parallel assembly) are in `docs/development_plans/applications/MECHANICS_OF_MATERIALS_PLAN.md`, sections 7.4 and 7.5.

### The scene export (1.7.1)

A march run with `OUTPUT.animation_states` can be exported as a scene stage for the rendered animations (visualization plan, stage V1; Version 1.7.1): the model's scene adapter is `postprocessing/scene_export.py`, declared in `physics.yaml` as the scene export `crack_network`.

```python
from aimms.results.scene_exports import make_scene_export
made = make_scene_export(run_directory, project_directory, "networks/brittle_fracture")
print(made["stage"])          # <project>/results/<UTC>_<commit>_<name>_scene/scene/scene.usda
```

| Item | What it is, at the true scale (the stage is in micrometers) |
|---|---|
| `crack_ribbons` | the mid-surface of every crack polyline through the disk's thickness, on the model's own midline (the panel midpoints `x_mid`); per point the `jump`, the `opening`, the `sliding`, `closed`, the dislocation densities `bI` and `bII` and `jump_without_overlap`; per face its `polyline` |
| `crack_fronts` | points at the ribbons' ends at leaf vertices, with the vertex's number and a flag for a vertex at or beyond the rim |
| `disk` | the specimen |

- The jump is the plotter's own reconstruction: `polyline_nodal_jump` and `interpolate_nodal_jump` of `model/plotting/face_reconstruction.py`, which the plotter's function is now made of (it equals the inherited function bit for bit).
- In the display layer only: the two crack faces at the midline plus and minus 50 J / 2, the movie's factor. A closed crack is not drawn open.
- The parametrized crack overshoots the path of its network vertices once it has kinked (0.48 mm at most in the reference march, on a disk of 12.7 mm radius). The scene reproduces the crack as the model computes it; the distance is measured at every state and written into the provenance.
- A kept state gained what the adapter reads (the crack mode, the panel nodes and midpoints in arc length, the frames at the collocation points, each polyline's path, the disk's thickness), still under the same option; a run without the option writes what it wrote before.

### The volumes (1.7.2)

`make_scene_export(run_directory, project_directory, "networks/brittle_fracture", volumes=True)` also writes the cracks
as fracture mechanics stores them (`postprocessing/scene_volumes.py`; Version 1.7.2); it needs the
sparse-volume writer ([Geometry-IO](Geometry-IO.md)).

| Field | Lattice | What it is |
|---|---|---|
| `specimen` | 50 µm | the disk's level set (one file for the run) |
| `phi` | 10 µm, near the cracks | the signed distance to the crack surface |
| `psi` | 10 µm, near the cracks | the front level set: minus the distance along the cracks to the nearest front, positive ahead of a front |
| `opening` | 10 µm, near the cracks | the true opening at the nearest crack point |
| `gap_cutter` (display) | 10 µm | max(\|φ\| - k max(δ, 0)/2, ψ) with its own k = 20 (an opening of 1 µm shows two voxels wide); a closed crack is never cut |

The reference march's export is 2.09 GB (81 files). Locked in `reference/scene_volumes_reference.json`.

### The rendered movie (1.7.3)

The adapter's `render_look` draws, in the final tier, the specimen less the gap cutter (carved by Blender from the two
level sets), the display layer's crack faces as lines on the upper face and the fronts as red rods through the
thickness; `render_caption` writes the factors (20 and 50), the floor (1 µm) and the overshoot. The reference march's
rendered movie (30 s at 30 fps, 512 samples, 8.3 min; Version 1.7.3) was removed from the repository
(author decision 2026-11-13: the tracked movies are the ones made the original way); the model's movie is
[`animation_brittle_crack_growth.mp4`](../media/visualization/animations/networks/brittle_fracture/animation_brittle_crack_growth.mp4). After break-through the constant factors carve gaps millimeters wide
and draw the faces beyond the disk.

### Run it

**From a model document:**

```bash
aimms new-project crack_smoke --from networks/brittle_fracture/examples/smoke.aimms
aimms run ~/AIMMS_projects/crack_smoke/crack_smoke.aimms
```

**From the driver:**

```python
from material_models.networks.brittle_fracture.model import (
    simulation_driver as driver)

executables = driver.build()
cfg = driver.configure("reference")
output = driver.create_output(cfg, executables)
summary = driver.gather(cfg, driver.run(cfg, output), output)
output.finish(summary)
```

The build needs a C++17 compiler, Eigen 3.4 and pybind11 (found or fetched through `backend/libraries/`); the Python engine needs no build. A driver run outside a project writes to `<projects>/scratch/brittle_fracture/runs/`. The tracked finished runs are `simulations/reference_output/disk_reference/` and `disk_closure_conserving/`. See [Running a simulation](Running-a-Simulation.md).

### Long runs: checkpoint and resume (2.0.59)

A realization of the fragmentation study can take many hours. One step of the quenched disk with 60 rim flaws takes
11 to 22 minutes. Set `MARCH["checkpoint_interval_steps"]` to k, and the march then saves its state after every k-th
growth step. When the run receives SIGINT, SIGTERM or SIGHUP, it saves a checkpoint at the next safe point between two
steps and the command exits with 75. To continue the run in its own directory, give

```bash
python -m material_models.networks.brittle_fracture.studies.crack_network_ensemble --resume RUN
```

The resumed run's record equals the record of an uninterrupted run bit for bit. A run whose configuration differs from
its checkpoint's is refused. A run under other code is resumed only with `--allow-other-code`, and the resumption is
recorded. Without the setting (None, the default) nothing changes. See Version 2.0.59.

## Read more

- `brittle_fracture/APPLICATION.md`, `README.md` and `PLAN.md`; `ductile_fracture/PLAN.md`; `vocabulary/README.md`
- `docs/development_plans/crack_networks/CRACK_NETWORK_PLAN.md`, the ENNDS plan of application D
- [Event-driven march](Event-Driven-March.md); [Boundary elements](Boundary-Elements.md); [Mechanical properties](Mechanical-Properties.md) (where the other ENNDS mechanics applications went)
