# Spatial cluster dynamics of zircaloy

`material_models/microstructure/spatially_resolved_cluster_dynamics/` (named `zircaloy_spatial_cluster_dynamics` until
1.0.58) · **Status:** in development, steps 0 to 8 of
eleven built (1.0.46); the calibration (step 5) run and stopped at a provisional estimate

The spatially resolved cluster dynamics (SRCD) of the manuscript *Spatially Resolved Cluster Dynamics of Irradiated
Zirconium*, built from the start on AIMMS. The plan is
`docs/development_plans/spatial_CD_for_zircaloy/PLAN.md`;
every step's commit, benchmarks and decisions are in its
`DEVELOPMENT_LOG.md`,
written as anchor points for a later implementation on MoDELib.

## Formulation and calibration

See the [current zircaloy SRCD theory](Theory-Zircaloy-Spatial-Cluster-Dynamics.md) for finite-radius loop traffic near absorbing faces, the calibration bands and the device-resident march.

## The model

- **Effective zirconium.** It is calibrated on zirconium and alloy data and not resolved by alloy; solute chemistry is a
  later option.
- **Four mobile species,** v, i, 2i and 3i. Their diffusion tensors come from an effective migration energy and an anisotropy
  split, rotated by each grain's orientation.
- **Ten immobile families,** each a single log-normal bin with three moments. Six are prismatic loops (three interstitial
  variants and three vacancy variants). Four are basal: a vacancy pyramid and bipyramid, which collapse into faulted and
  perfect c-loops. The network density is one more unknown.
- **Processes P1-P15:** recombination, clustering, cascade production and nucleation, capture, emission (averaged over
  each family by Gauss-Hermite quadrature), coalescence, the network, the basal collapses, and removal at boundaries.
  Five amendments of 2026-11-03 to 05 (the author's decisions, each written into the manuscript first) added the
  dissolution of compact vacancy families, the removal of vacancy loops of one or two vacancies, the search of epsilon and
  rho_N^0, temperature-dependent nucleation and network density, and the empty-family rule.
- **The state** has 43 entries per node: 35 unknowns, 6 accumulators of a Frenkel-pair ledger, and 2 boundary ledgers.
- **Two branches.** Branch A is a uniform surrogate, calibrated against 78 loop measurements. Branch B is an operator-split
  march on a tetrahedral mesh of a crystal: a fast steady step for the mobile species, then a slow integration of the
  immobile state at every node, the nodes independent and dispatched over threads.

Table F.11's lattice constants hold everywhere: a = 0.3232 nm and c = 0.5147 nm, so kappa_p = 0.535.

## Built

| Step | What | Benchmarks |
|---|---|---|
| 0 (1.0.31) | parameter file, measurement table with checksum, acceptance thresholds, derived quantities | B01, B02 |
| 1 (1.0.31) | declared network, state layout, generated rate-equation structure; closure, geometry, capture; kinetic core and its dual-number Jacobian | B03-B07 |
| 2 (1.0.31) | basal energies, collapse gates and rates, Gauss-Hermite emission; diffusion tensors | B08-B14 |
| 3 (1.0.37) | the surrogate on CVODE with the exact Jacobian, batched cases, the driver, `physics.yaml` and documents | B15-B17 |
| 4 (1.0.31, 1.0.37) | the optimizer (`model_optimizer/`: differential evolution, staged simplex, the log-residual objective, acceptance, escalation, Laplace estimate) and the surrogate's adapter with a step budget | B18-B20 |
| 5 (1.0.46) | the calibration against the 78 measurements through the adapter (`studies/calibration_against_measurements.py`), rerun at each amendment; stopped at amendment 5's estimate (J 0.3482), labeled provisional and not frozen (Appendix `app:fit`); the band calibration (1.0.49, `studies/band_calibration.py`): the surrogate inside the Section 6 bands, centered and smooth, J_band 0.757, whose estimate the Section 6 figures show | B21 (the author's review pending); with ten searched parameters (1.0.50: fourteen held fixed, J_band 0.718 inside all 13 bands) |
| 6 (1.0.31) | the fast step: steady anisotropic reaction-diffusion on quadratic tetrahedra in C++ (`solvers/deterministic/pde/anisotropic_reaction_diffusion/`), and the zircaloy meshes | B22, B23 |
| 7 (1.0.38) | the payload `zircaloy_state/1`, the driver's one nodal buffer and its views, checkpoints through Arrow IPC that restart bit for bit | B24 |
| 8 (1.0.46) | the B1 march in C++ (`model/march/`): the fast step every `n_fast`-th substep, the slow step as the surrogate's integrator with the mobile block frozen on OpenMP threads, identical nodes integrated once, a failed node integrated on the fitted boundary profile; `RUN.mode B1`, the 200 nm cube and hexagonal prism, the timing record after every interval, the first pictures; the timing study against the inherited zirconium march | B25-B28 |

Not yet built: production (step 9) and modes B2 and B3 (step 10). The parameters of the march are amendment 5's
provisional estimate, laid over the reference values and labeled as such in every record; the manuscript's full-model
results section waits on the frozen set.

## The march in numbers (1.0.46)

On the 200 nm cube (47 413 quadratic nodes, 43 entries each) at 573 K and 1e-7 dpa/s with 24 threads, a fast solve costs
about 15 s (2.5 Newton iterations, 125 GMRES) and a slow step about 17 s (37 194 distinct cases, about 160 CVODE steps
each), so the march reaches 2 dpa in about 11 minutes against 8 for the inherited march with 38 unknowns a node and a
quarter of the solves, at a quarter of the memory (0.62 against 2.65 GB). Two things found by the timing study are
fixed in 1.0.46: CVODE's "t + h = t" warning, written 74 388 times from the threads at the 1 dpa interval (where the reset
accumulators make the first step 2e-10 s, below the resolution of the time), cost 1270 s of a 17 s step and is now
counted in the record instead; and a case creeping at the onset of its c-loop family in the boundary layer, where the
nonlinear solver fails at most steps, is refused after 20 000 steps (seconds) and completed on the boundary profile
(milliseconds) instead of running to 500 000 (minutes). The slow entries below the kernel's representation floor
(1e-100 per host atom) are zeroed at the write-back, so the states hold no denormals.

## Amendment 6 (1.0.47): the boundary layer's loops

The pictures of the 2 to 5 dpa cube run raised three questions, answered in the manuscript first and then in the code (Version 1.0.47): the rate of P14 beside an absorbing face climbs on the traffic across the layer a loop spans, (c + R |grad c|) / 2 at the face (`eq:boundary-traffic`), where the pinned nodal values had made it zero and let the face nodes accumulate loops in proportion to the dose; every free node's immobile state is relaxed toward its element patch's average after each slow step (`eq:neighbor-average`, `MARCH.neighbor_averaging` = 0.1); and the size distributions of a march are mixtures of the nodal log-normals for the interior and the whole crystal (`eq:mixture`, `OUTPUT.boundary_layer_nm`).

## The march on a GPU (pull request #250, stages G1 to G4)

The objective (the author, 2026-11-07; `docs/development_plans/spatial_CD_for_zircaloy/GPU_PLAN.md`, decisions D1 to D7,
the manuscript's amendment 8): the B1 march on one NVIDIA A100 for problems of 0.5 to 1 million quadratic nodes, the
first a polycrystal of about 27 grains in a 900 nm periodic cell, with the whole march on the device and the host only
orchestrating, writing records and taking the rare cases the device hands back. Moving the slow step's batch alone was
estimated to give no gain over the 24-thread desktop, because the fast step and the retries of the creeping cases would
stay on the host.

| Stage | What was built | Verified |
|---|---|---|
| G1 | the batched variable-order BDF of `solvers/deterministic/ode/batched_bdf/` on Kokkos (one case a lane, CVODE's form brought to CVODE's steps), the slow step's retries on the threads and the march's slow-step backends; the kinetics made device-ready bit for bit | parity with CVODE on 200 real cases of a 3 dpa slow step (short of the step criterion, recorded) |
| G2 | the polycrystal (`MESH.generator`): grains grown by normal grain growth in the continuum grain model and replaced by the Laguerre tessellation that keeps each grain's centroid and volume (`"grown"`, the default), or `"laguerre"`, or `"cubic"` 300 nm grains; random orientations from a fixed seed with the diffusion tensors rotated into each grain; every grain boundary an absorbing (interior Dirichlet) face, `d(x)` the distance to the nearest one by a bounding-volume hierarchy; periodic outer faces meshed as whole grains; graded conforming quadratic meshes by Gmsh; small polycrystals in the mesh library | the host march on the small polycrystal, locked (`reference/march_polycrystal_grown_smoke.json`) |
| G3 | Ginkgo 1.10.0 in the manifest; the fast step on a Kokkos execution space with the coarse correction by an algebraic multigrid V-cycle (`solvers/deterministic/pde/anisotropic_reaction_diffusion_device`, `FAST_STEP.coarse_solver` = `"direct"` or `"algebraic_multigrid"`) | Kokkos Serial and OpenMP against the host fast step |
| G4 | the device-resident march (`model/march/device_resident_march.hpp`, `RUN.execution` = `"host"` or `"device"`, `MARCH.execution_space`): the nodal buffer lives on the device for the whole march; the fast step, the gradients of `eq:boundary-traffic`, the slow step's batch and the averaging of `eq:neighbor-average` run there; cases past the batch's cutoff go back to the host's CVODE path; the buffer is copied to the host only at a snapshot. `MARCH.deduplication` (`"within_tolerance"`, the default, or `"none"`) | below |

`RUN.execution = "host"` stays the default and the reference: every host record is unchanged bit for bit. The device
march on Kokkos Serial and OpenMP is held to the host march without deduplication (`test_device_resident_march.py`): on
the smoke case the volume means within 2.1e-6 and every Newton and GMRES count equal; on the grown 27-grain polycrystal's
smoke case within 7.1e-8, Serial and OpenMP bit for bit; a restart from a snapshot bit for bit; the handed-back path's
failures and retries equal to the host's. On the 200 nm cube at 3 dpa eight creeping nodes 4 to 6 nm from a face, whose
outcome round-off decides, carry nearly all of a 4e-4 difference in the volume means; the host against itself shows the
same, so the 1e-5 of the smoke record does not hold on that state and no test holds it there. On the desktop, Kokkos
OpenMP is not faster than the host march (1.1 to 1.2 times its wall per substep, measured on a shared machine).

Stage G5, the timing on an A100, is the Colab notebook `studies/colab_device_march_a100.ipynb` (CUDA build, parity on the
small polycrystal, timing on 0.5 M and 1 M nodes, records into `gpu_measurements/`): built and **not yet run**; the CUDA
tolerances against OpenMP are to be set from its first run. The author's open decision that bounds the speed-up: the
creeping cases at the closure's width clamp are handed back to the host until a closure smooth near Delta = 1 is written
into the manuscript.

## The movie and the scene export (1.7.5)

`OUTPUT.animation_states` (false by default) makes the B1 march keep its mesh with the ten-node connectivity
(`animation/mesh.npz`) and the nodal buffer at every snapshot (`animation/state_<k>.npz`, copies); with it on every other
output of a run is the same, exactly. The model then animates (`cluster_fields`: the mid-plane maps of the vacancy site
fraction and the prismatic loop number density, base-10 logarithms, limits fixed over all states) and exports a scene
stage (`cluster_fields`, the visualization plan's stage V5, Version 1.7.5): the crystal's outer faces
and grain boundaries, the nodes with the four fields, and, with volumes, the vacancy and interstitial site fractions and
the prismatic and basal loop number densities **resampled from the nodes by the elements' own quadratic interpolation**
(`postprocessing/nodal_resampling.py`; nothing extrapolated) to two nested grids, the resampling's error measured at
every state and written into the export's record. No physics changed and the manuscript is unchanged.

## The manuscript is the source of truth (1.0.37)

The manuscript lives on Overleaf. Every change of the model is described there first, then
`backend/tools/sync_manuscript.py` copies the project into `docs/development_plans/spatial_CD_for_zircaloy/source/` with the
commit it came from (`OVERLEAF.md`). The code cites the manuscript by its labels (`eq:growth`, `tab:S-params-fid`,
`sec:S-basal-data`), never by line or printed number, and `test_manuscript_references.py` fails on a copy edited outside
Overleaf or on a cited label the manuscript no longer defines.
