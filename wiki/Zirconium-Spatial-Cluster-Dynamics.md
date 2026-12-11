# Zirconium spatial cluster dynamics

> **Retired in 1.0.56** (author decision, 2026-11-09). The spatially resolved model on this page
> (`material_models/microstructure/spatially_resolved_cluster_dynamics/zirconium/`) and its tests
> (`validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/`) were removed. It is superseded by
> [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md)
> (`material_models/microstructure/spatially_resolved_cluster_dynamics/`, named `zircaloy_spatial_cluster_dynamics` until
> 1.0.58, when it took this folder's name), built fresh from the manuscript. Its code,
> tests and records stay at the git tag `archive/spatially-resolved-cluster-dynamics`. Its two locked 200 nm records were copied unchanged
> into the zircaloy model's tests as `validation/tests/microstructure/spatially_resolved_cluster_dynamics/reference/inherited_spatial_march_cube_200nm.json`
> and `inherited_dislocluster_march_cube_200nm.json`. Five of its modules moved unchanged to the mean-field zirconium
> model, which stays: `model/run_configuration.py`, `model/integration_options.py`, `model/boundary_stress.py`,
> `model/field_export.py` and `studies/immobile_operator_baseline.py`. Its post-processing is not ported yet; step 9
> of the zircaloy plan ports what it needs from the tag. This page is kept as the record of the model as it stood in
> 1.0.55: the paths below that point into the spatial model's folder or its tests are at the tag.

Two models of one system, split in 0.2.0 from the ENNDS application `zirconium_spatial_cluster_dynamics`
(tag `aimms-freeze`; DisloCluster `735c552` lineage) by its import graph:

| Model | Path | Role |
|---|---|---|
| spatially resolved (retired in 1.0.56, at the tag) | `material_models/microstructure/spatially_resolved_cluster_dynamics/zirconium/` | the operator-split march, post-processing, studies, notebook and reference run |
| mean field | `material_models/microstructure/mean_field_cluster_dynamics/zirconium/` | the uniform loop model (40 equations), the immobile operator of the march, the workbook, the byte-exact material file and the one CMake project of the compiled solver; no notebook of its own. Since 1.0.56 it also holds the five modules moved from the spatial model |

Class: [Radiation damage](Radiation-Damage.md). The spatial model imported the mean-field one: the modules it could import
(`model.application_paths`, `field_exchange`, `immobile_population_step`, `compiled_solver_bridge`, `calibration`,
`derived_quantities`, `postprocessing.uniform_model_figures`) were listed under `depends_on` in its
`model_card.yaml`, and `validation/tests/test_tier_rules.py` fails on any other cross-model import. The mean-field
model never imported the spatial one.

## The system

Zirconium under irradiation, resolved in space on a finite-element mesh. The question is the self-consistent
evolution of the a-loop and c-loop populations, and irradiation growth. The mobile point defects diffuse and react
quickly; the loop populations at each point change slowly. The march alternates a quasi-steady solve of the mobile
field with a pointwise step of the loop populations.

In DisloCluster the model is also coupled to discrete dislocation dynamics (MoDELib3). None of that was brought; the
run writes MoDELib-format snapshots (`evl_coupled/`, `discrete_loops/`) for a dislocation-dynamics code to read.

## The network

The model is not yet declared to the engine as a state network. Its equations are a compiled kernel (the slow step)
and operators transcribed from MoDELib3 (the fast step), which the engine's SP–DET formulation receives as a reaction
callable. That is an open item, stated below.

**States.** A node of the mesh carries the following state (the columns of the locked march record):

| Group | Columns | Meaning |
|---|---|---|
| mobile species | `Cv`, `Ci`, `C2i`, `C3i` | the vacancy and the self-interstitial clusters of one, two and three atoms; species vector $m = (-1, 1, 2, 3)$. Values are in MoDELib's units, $\lvert m \rvert$ times the cluster atom fraction |
| loop families | `c_f`, `a1`, `a2`, `a3`, `a1v`, `a2v`, `a3v`, `c_p`, `c_0` | nine families, basal or prismatic, vacancy or interstitial |
| moments | `n_*`, `c_*`, `q_*` | three moments of each family |
| accumulators | `cum_prod_i`, `cum_recomb_i`, `cum_sink_i`, `cum_prod_v`, `cum_recomb_v`, `cum_sink_v` | the point-defect ledgers; reset at the start of every dose interval |
| network | `rho_N` | the network dislocation density |

**Transitions by kind.**

| Kind | In the model |
|---|---|
| inflow | the source $G$ of the mobile species |
| interaction | the second-order reactions among mobile species (`SecondOrderReaction`); they conserve point defects except through loop nucleation, which leaves the mobile ladder |
| conversion | first-order reactions among mobile species (`R1cd`); loop-character change, such as the threshold conversion `c_f` → `c_p` |
| outflow | the network sink in the first-order operator; absorption at loops (`ImmobileSinks`), whose strength varies in space through the immobile field; loss through the boundary |

**Conserved quantities.** Point-defect content, carried by the six accumulators
(`immobile_population_step.ACCUMULATOR_SLICE`).

**Auxiliary variables.** None are declared, because the model is not declared.

### Governing equations

The fast step solves, for the four mobile fields $`c_k`$ at fixed immobile state,

```math
F_{ak}(\mathbf{c}) = s_k \left[ -\int \nabla N_a \cdot \mathbf{D}_k \nabla c_k \, dV + \int N_a \left( r_k(\mathbf{c}) + g_k \right) dV \right] = 0
```

at every node $a$ that is not fixed, with $`N_a`$ the shape functions, $`\mathbf{D}_k`$ the diffusion tensor of species
$k$ (anisotropic, constant in each grain), $`g_k`$ the source, and $`s_k = 3/(\mathrm{tr}\,\mathbf{D}_k/\Omega)`$ the
scaling of each species' test function. The reaction is

```math
\mathbf{r}(\mathbf{c}) = \mathbf{R}_1 \mathbf{c} + \tfrac{1}{2}\,\mathbf{M}(\mathbf{c})\,\mathbf{c} + \mathbf{R}_I\,\mathbf{c},
```

with $`\mathbf{R}_1`$ the first-order operator, $\mathbf{M}(\mathbf{c})$ built from the second-order reactions, and
$`\mathbf{R}_I`$ the diagonal loop-sink operator evaluated from the immobile state at each quadrature point. Every
boundary node is fixed at the zero-stress thermal equilibrium

```math
c_k = \lvert m_k \rvert \exp\left(-E_{f,k}/kT\right).
```

The slow step integrates the immobile equations at every node with the mobile species frozen. With the mobile field
held, a node's equations depend only on its own loop populations and the four mobile values, so the nodes are
independent systems.

## Formulation and solvers

| Step | Formulation and solver |
|---|---|
| uniform model (mean-field instance) | [MF–DET](Mean-Field-Formulation.md): one templated C++ right-hand side of 40 equations with three loop variants (`model/uniform_rate_equations_core.h`), SUNDIALS CVODES (`model/stiff_ode_integration.cpp`, single case and OpenMP batch; not yet split onto the solver ABI), and a forward-mode exact Jacobian (`model/forward_mode_dual.h`; the target `jacobian_check` compares it with central differences). See [Jacobians](Jacobians.md) |
| fast step | [SP–DET](Spatial-Formulation.md) on ten-node tetrahedra with the four-point rule ([Finite elements](Finite-Elements.md), [Reaction–diffusion theory](Reaction-Diffusion-Theory.md)): `QuasiSteadyField` from `solvers/deterministic/nonlinear/quasi_steady` (Newton from the pure diffusion solve, without the floor; the floor 1e-20 applied once at the end; tolerance 1e-5 on the relative increment of the field norm; at most 50 iterations). The linear solve is GMRES with a two-level preconditioner (`two_level_preconditioner.py`). The mesh is read with `geometry.io` into a `geometry.mesh.Mesh` |
| slow step | `mean_field_cluster_dynamics/zirconium/model/immobile_population_step.py`: the compiled solver integrates every node, with duplicate nodes removed at `dedup_rtol` |
| march | `model/spatial_march.py`, a port of DisloCluster's `run_coupled` on `OperatorSplitMarch` from `solvers/deterministic/operator_split` (first-order Lie splitting); see [Operator splitting](Operator-Splitting.md) |

The order of the march: the seed (a pristine seed has every species at the 1e-20 floor); a first fast step that
relaxes the mobile field for the seed; then, in each dose interval, a reset of the accumulators and
`substeps_per_interval` equal substeps, with a fast step before every `fast_every`-th substep counted over the whole
march. Nodes that fail the slow step are solved again on a fitted boundary-layer profile; if more than
`max_failed_nodes` still fail, the march stops.

**Why its own linear solver.** scipy's direct factorization is impractical for three-dimensional quadratic elements:
one scalar field of 36,530 unknowns takes 13 s and 33 million entries of fill. GMRES with node-block Jacobi smoothing
and a linear-element coarse correction per field converges in about 14 iterations on the 200 nm cube.

**Geometry.** The case is a folder of `geometry/library/meshes/zirconium/` holding `polycrystal.txt`, the Gmsh mesh
and `case.json` (since 0.3.0; the mesh is byte-identical). The library has one case, `cube_200nm`; the 500 nm
hexagonal prism of DisloCluster is absent from the export. See [Geometry](Geometry.md).

## Options and presets

The driver's `DEFAULTS` (`spatially_resolved_cluster_dynamics/zirconium/model/simulation_driver.py`, at the tag), mirrored in
`physics.yaml`:

| Dictionary | Keys and defaults |
|---|---|
| `CASE` | `geometry` `"cube_200nm"` (a folder under `geometry/library/meshes/zirconium/`) |
| `MATERIAL` | `material_file` None (the mean-field model's `parameters/Zr3d_ghoniem.txt`), `temperature_K` None (the case's 573 K), `dose_rate_dpa_s` 1e-7 |
| `MATERIAL_OVERRIDES` | empty; keys of the material file (fast step), for example `{"dadZ0": "1.2 0.9 0.9 0.9"}` |
| `PARAMETER_OVERRIDES` | empty; symbols of the workbook `parameters/Zr_input_parameters.xlsx` (slow step), for example `{"rho": 2e14}` |
| `MARCH` | `doses` [0, 1e-4, 1e-3, 1e-2, 0.1, 1, 2, 5, 10] dpa, `substeps_per_interval` 3, `fast_every` 3 (must divide it), `dedup_rtol` 1e-8, `max_failed_nodes` 0, `variant_weights` [1/3, 1/3, 1/3] |
| `MODEL` | `loop_model` 1 (or 0), `n_fam` 9 (or 4, 8), `chi` 1.0, `emission_model` 1, `basal_chain` 1, `moments` 1, `gb_absorption` 0, `rtol` 1e-6, `atol` 1e-20, `model_params` {`eps_sfp` 1e-10, `n_sfp_nuc` 100, `tau_sfp` 1e6, `nu_col` 1e-6, `nu_uf` 3e-7, `alpha_sfp` 1.0, `m_min` 10, `m_col` 150, `m_uf` 400} |
| `FAST_STEP` | `tolerance` 1e-5, `max_iterations` 50 |
| `OUTPUT` | `tag` None (`"<geometry>_<preset>"`), `save_states` True, `figures` True, `movies` True, `movie_interp` 5, `discrete_loops` True, `n_doses` 6, `checkpoint` True |

| Preset | Changes | Meaning |
|---|---|---|
| `reference` | none | the locked 200 nm march: pristine seed to 10 dpa, nine families, emission, basal chain and moments. The march takes about 11 minutes, then the full report |
| `smoke` | `doses` [0, 1e-5, 1e-4], `substeps_per_interval` 1, `fast_every` 1; tag `smoke`, `movies` False, `discrete_loops` False | to 1e-4 dpa, about 2 minutes |

The material file `parameters/Zr3d_ghoniem.txt` must stay byte-exact (`.gitattributes`): its SHA-256 is part of the
locked reference.

**Model-builder geometry and conditions** (`physics.yaml`, MB-2): the component kind is `mesh`, its geometry a
library mesh (`zirconium/cube_200nm` sets `CASE.geometry`); the condition `irradiation` (uniform over the domain:
dose rate and temperature) and `surface_loop_absorption` (on the exterior; sets `MODEL.gb_absorption` to 1). The
example `model_builder/examples/zirconium_cube_irradiation.aimms` used them. In 1.0.56 it was replaced by
`model_builder/examples/zircaloy_cube_irradiation.aimms`, the zircaloy model's reference preset written through a mesh
component on the library mesh `zircaloy/cube_200nm`.

## Ports and observables

`ports.yaml` of the spatial model declares its inputs by name (`case`, `material`, `material_overrides`,
`parameter_overrides`, `march`, `model`, `fast_step`) and its outputs as files: `march_state` (`march_state.npz`),
`volume_means` (`volume_means.csv`), `fast_and_slow_steps` (`fast_steps.json`, `slow_steps.json`),
`dislocation_dynamics_exchange` (`evl_coupled/`, MoDELib format) and `report`. The mean-field model's `ports.yaml`
lists the inputs of the immobile operator (workbook, material file, temperature, dose rate, solver settings, the
per-node initial state, the dose interval) and its outputs (`immobile_state`, `uniform_trajectory`, `jacobian`).
Neither declares a typed port yet.

Observables (`physics.yaml`): `final_dose_dpa`; the volume means against dose `Cv`, `Ci`, `n_c_f`, `n_a1`, `c_c_f`,
`c_a1`, `rho_N`; `nodal_state` (the state at every node after each interval, from `march_state.npz`, for VTU and
VTKHDF exports, added in 0.4.7); and `max_outflow_vs_production`.

## Run it

Since 1.0.56 the commands below work only in a checkout of the tag `archive/spatially-resolved-cluster-dynamics`.

From the model document (`examples/smoke.aimms`; `examples/reference.aimms` for the locked march):

```bash
aimms new-project zirconium_smoke --from microstructure/spatially_resolved_cluster_dynamics/zirconium/examples/smoke.aimms
aimms run ~/AIMMS_projects/zirconium_smoke/zirconium_smoke.aimms
```

With the driver alone (what `simulations/run_simulation.ipynb` calls):

```python
from material_models.microstructure.spatially_resolved_cluster_dynamics.zirconium.model import (
    simulation_driver as driver)

executables = driver.build()
cfg = driver.configure("smoke", OUTPUT={"movies": False})
output = driver.create_output(cfg, executables)
summary = driver.gather(cfg, driver.run(cfg, output), output)
output.finish(summary)
```

`build` builds the mean-field model's CMake project (targets `solver` and `jacobian_check`) through
`solvers/compiled_solver_bridge` into `mean_field_cluster_dynamics/zirconium/build/`, passing `-DSUNDIALS_DIR`
from the `SUNDIALS_DIR` environment variable when it is set. By hand, from that folder: `cmake -S model -B build`
(SUNDIALS 7.1.1).

A driver run writes `<projects>/scratch/zirconium/runs/<UTC time>_<commit>[-dirty]_<tag>/` (a project run,
`<projects>/<project>/runs/`). It holds DisloCluster's layout (`config.json`, `march_state.npz`, `summary.json`,
`evl_coupled/`, `checkpoint/`, `uncalibrated_inputs.md`, `3d/`, `gb/`, `movies/`, `volume_average/`,
`size_distributions/`, `family_comparison/`, `discrete_loops/`, `tem_slices/`, `boundary_flux.md`, `report.md`) and
AIMMS's own files beside it (`volume_means.csv`, `fast_steps.json`, `slow_steps.json`, `states.npz`, `figures/`,
`provenance.json`, `provenance.md`). Runs made before 0.3.1 are still found in `simulations/output/` and `output/`
for post-processing. The tracked finished run was `simulations/reference_output/cube_200nm_10dpa/` (at the tag). See
[Running a simulation](Running-a-Simulation.md).

## Source and frozen commit

DisloCluster `main` at `735c552` (`https://github.com/Ghoniem/DisloCluster`). Only the files that the spatially
resolved march or its baseline test import were brought into ENNDS: 14 of its 96 Python modules and 7 C++ files.
Nothing from dislocation dynamics was taken.

By the author's decision of 2026-10-01, the fast mobile solve is the engine's own finite-element solver. It assembles
the discrete equations of MoDELib3's `ClusterDynamicsFEM::solveMobileClusters`; the operators are transcribed from
`ClusterDynamicsParameters`, `SecondOrderReaction` and `ImmobileSinks` at `735c552`. No MoDELib3 code is in AIMMS. The
report code in `postprocessing/` is transcribed from DisloCluster's `post/`. The lineage of each file is in the spatial
model's `APPLICATION.md` ("What was brought, and why").

## Validation results

Tests: `validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/` (deleted in 1.0.56, at the tag) and
`validation/tests/microstructure/mean_field_cluster_dynamics/zirconium/` (still in AIMMS: `test_dislocluster_migration.py`
runs on the modules moved to the mean-field model); see Locked references.

| Test file | Comparison | Result |
|---|---|---|
| `mean_field_cluster_dynamics/zirconium/test_dislocluster_migration.py` | immobile operator, 512 nodes of DisloCluster's 500 nm hexagonal run, 8 dose intervals to 10 dpa, against the trajectory locked from `735c552` (`reference/immobile_operator_trajectory.npz`, inputs in `immobile_operator_inputs.npz`) | bit for bit (8 intervals x 512 nodes x 19 states, SHA-256 of the trajectory); solver arguments identical; material file SHA-256 equal |
| | forward-mode Jacobian against central differences | within 1e-4 of the best central difference |
| `test_spatial_march.py` | fast step on the 200 nm cube (47,828 nodes) against DDomp's solve at 5 dpa (`reference/ddomp_fast_solve.npz`); all eight solves recorded in `ddomp_fast_solve_all_doses.json` | within 5.0e-6 relative in all four species at every node, the rounding bound of DDomp's 6-digit record; at most 8 Newton iterations |
| | mobile kernels: point-defect conservation except the network sink and loop nucleation | residuals at round-off |
| | well-mixed limit with the zirconium operator | the steady field is uniform and equals the pointwise root |
| | boundary outflow against the net production integrated over the volume | equal at steady state |
| | the first interval of the 200 nm march, rerun, against the locked record (`spatial_march_cube_200nm.json`) | needs the compiled solver |
| `test_march_against_dislocluster.py` | the 200 nm march, every state column at every snapshot to 10 dpa, against DisloCluster's own march at `735c552` (`dislocluster_march_cube_200nm.json`) | volume means within 1.3e-6 |
| `test_run_report.py` | a synthetic run directory against DisloCluster's layout | file names, `march_state.npz` keys and shapes, `evl` format |
| `test_application_paths.py` | the model's locations and output folders | added in 0.2.0 |

The locked march (`reference/spatial_march_cube_200nm.json`; since 1.0.56 kept unchanged as the zircaloy model's
`reference/inherited_spatial_march_cube_200nm.json`, which its study `studies/baseline_inherited_cube_200nm.py` compares
against, beside `inherited_dislocluster_march_cube_200nm.json`): 8 fast steps, 24 slow substeps, no failed node, about
11 minutes. A fast step on 47,828 nodes takes about 60 s.

**The bit-for-bit lock and SUNDIALS.** The immobile-operator lock reproduces with the SUNDIALS 7.1.1 build the 0.1.0
suite used (shared libraries, Debug configuration). Another build, such as the static one of the per-user cache,
differs from the lock by at most 5e-12 absolute. The test identifies the SUNDIALS libraries the solver uses (SHA-256,
against `reference/immobile_operator_sundials.json`) and, when they are not the lock-time build, skips the bit-for-bit
comparison with that reason; the lock and its criterion are unchanged. See the mean-field model's `README.md`, "Build".

**The reference from DisloCluster.** DisloCluster's recorded marches (26 to 28 August) predate slow-step and material
commits up to 5 September, so they are a different model. Its 200 nm march was therefore rerun at `735c552` from a
`git archive`, on the same mesh and material file, and locked as `reference/dislocluster_march_cube_200nm.json`.

## Known limits and open items

- **Not declared as a network.** DisloCluster's Python rate equations (12 states) are an earlier form of the uniform
  model and not a specification of the C++ core (40 equations). Declaring that core to the engine, as was done for
  EUROFER 97, is open. So is declaring the mobile operators, whose loop-sink kernel varies in space through the
  immobile field.
- **The calibration is stale.** It awaits a refit after three corrections. The migration reproduces the code as it is.
- **An observation on the frozen model.** At `735c552`, interior loop densities stay near 1e-9 after about 1e-4 dpa
  while loops grow within a few nanometers of the surface; the volume means are carried by the near-surface nodes.
  The port and DisloCluster agree on this node by node.
- **Agreement with DDomp is bounded by its record.** DDomp wrote its fields to 6 significant digits, so 5e-6 relative
  is the best possible agreement of the fast step.
- **No dislocation dynamics.** The discrete transition is not brought; `discrete_transition` raises a clear error.
- **Checkpoints.** A run writes DisloCluster's checkpoint, but the driver does not resume from it.
- **The march test needs** the compiled solver (`mean_field_cluster_dynamics/zirconium/build/Release/solver.exe`, or
  `build/solver`).
- **Console.** Set `PYTHONIOENCODING=utf-8`: the workbook reader prints non-ASCII characters.
- **Next** (the models' `PLAN.md`): the CVODES driver onto `solvers/deterministic/ode/cvode`; the imports of the
  mean-field model other than the immobile operator replaced by ports; the validity range of the model cards
  (phase 6).

## Read more

- `spatially_resolved_cluster_dynamics/zirconium/README.md`
  (at the tag) and its `APPLICATION.md`: the split, what was brought and why, the march
- [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md): the model that supersedes it
- `mean_field_cluster_dynamics/zirconium/README.md`:
  layout and build of the compiled solver
- Reports and manuscripts: `docs/Papers/spatial_cluster_dynamics/` (from DisloCluster `735c552`)
