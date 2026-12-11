# Operator splitting

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

Some systems have two time scales that no single integrator handles well: a fast field that diffuses and reacts across a mesh, and a slow state that evolves at each point. AIMMS splits them, with `OperatorSplitMarch` in `solvers/deterministic/operator_split/` (registry name `operator_split`). The fast field is held at its quasi-steady state; the slow state is advanced pointwise with the fast field frozen. This page describes the split, the order of the sub-steps as the code does them, and its measured accuracy in the zirconium march.

## The split

Write the unknowns as a fast field $\mathbf{u}(\mathbf{x}, t)$ and a slow state $\mathbf{v}(\mathbf{x}, t)$:

```math
\varepsilon\,\frac{\partial\mathbf{u}}{\partial t} = \nabla\cdot(\mathbf{D}\nabla\mathbf{u}) + \mathbf{r}(\mathbf{u}, \mathbf{v}) + \mathbf{g},
\qquad
\frac{\partial\mathbf{v}}{\partial t} = \mathbf{s}(\mathbf{u}, \mathbf{v}) ,
```

with $\varepsilon \ll 1$. The fast field relaxes in a time far shorter than the slow state changes, so it is replaced by its steady state for the current $\mathbf{v}$:

```math
\text{fast:}\quad \nabla\cdot(\mathbf{D}\nabla\mathbf{u}^{*}) + \mathbf{r}(\mathbf{u}^{*}, \mathbf{v}) + \mathbf{g} = 0 ;
\qquad
\text{slow:}\quad \frac{d\mathbf{v}}{dt} = \mathbf{s}(\mathbf{u}^{*}, \mathbf{v}) \ \text{at every node, } \mathbf{u}^{*} \text{ frozen} .
```

The fast step has no time derivative at all. The slow step has no spatial coupling, so it is a batch of independent integrations, one per node.

In the zircaloy spatial model ([Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md)) the fast field is the four mobile species (vacancies and three interstitial clusters) and the slow state is the immobile loop families with their moments and the network density. The same split was used by the zirconium spatial model, retired in 1.0.56 (code at the git tag `archive/spatially-resolved-cluster-dynamics`); the measurements below are that model's.

## The order of the sub-steps

`OperatorSplitMarch.march(slow_state, fast_field, output_times, substeps, ...)` does this:

1. **Record** the state at the first output time, before anything is solved.
2. For each output interval $`[t_0, t_1]`$:
   1. Call `begin_interval`, when given. It maps the slow state at the start of the interval (the zirconium march reset its six accumulators here).
   2. Divide the interval into `substeps` equal sub-steps.
   3. For each sub-step $`[a, b]`$:
      - **Fast step**, if the sub-step counter is a multiple of `fast_every`: `fast_field = fast(slow_state, fast_field)`.
      - **Slow step**: `slow_state = slow(slow_state, fast_field, a, b)`.
      - Increase the counter.
   4. **Record** the state at $`t_1`$.

The counter runs over the whole march, not per interval, and a resumed march passes it in so the cadence is kept. The first sub-step of a march therefore begins with a fast step: the field is relaxed on the seed before any slow marching.

Both steps are callables supplied by the model.

**On the common contract.** `OperatorSplitSolver` takes a formulation that supplies `fast`, `slow` and optionally `begin_interval`; `bind(formulation, initial=(slow_state, fast_field))`; settings `fast_every`, `substeps`, `output_times`, `record`. `advance(t_end)` is one `march` call, `step(t, dt)` one interval, and the substep counter is carried across calls. `state()` is the slow state and `fast_field` the fast one.

**Strang splitting** (half fast step, slow step, half fast step; second order) is not offered: the fast step is a quasi-steady solve, not a flow, so a "half step" has no meaning for it as written. A `scheme` setting is refused (`SettingsError`).

**In the zircaloy march** (`material_models/microstructure/spatially_resolved_cluster_dynamics/model/march/operator_split_march.hpp`, C++): the same order on the driver's nodal buffer. The fast step is `solvers/deterministic/pde/anisotropic_reaction_diffusion` warm-started from the buffer; the slow step is the surrogate's CVODE integrator at every node with the mobile block frozen, on OpenMP threads, with identical nodes integrated once and a failed node completed on the boundary profile fitted to the nodes that succeeded. `test_march_specification.py` holds the C++ loop to `OperatorSplitMarch`, bit for bit, with a resumed counter.

**In the zirconium march** (retired in 1.0.56; `material_models/microstructure/spatially_resolved_cluster_dynamics/zirconium/model/spatial_march.py`, at the tag, which ported DisloCluster's `run_coupled` and imported `solvers.deterministic.operator_split`):

- **Fast.** The immobile block is interpolated to the quadrature points, the steady mobile field is solved by Newton with two-level GMRES ([Nonlinear-and-Linear-Solvers](Nonlinear-and-Linear-Solvers.md)), and written into the mobile columns of the state. Each fast step starts from the diffusion-only solve, not from the previous field. Boundary nodes are fixed at the zero-stress thermal equilibrium.
- **Slow.** The compiled solver integrates the immobile equations at every node with the mobile species frozen (CVODE; [Stiff-Integration](Stiff-Integration.md)). Nodes whose initial states agree to `dedup_rtol` ($10^{-8}$) are integrated once.
- **Failed nodes.** A node that fails the slow step is retried with tighter tolerances, then re-solved on a boundary-layer profile fitted to the nodes that succeeded. If more than `max_failed_nodes` (default 0) still fail, the march stops. Otherwise those nodes take an identity step.

## Step control

The split step is not adaptive.

- The output times are given (the snapshot doses), and each interval has the same number of equal sub-steps.
- The retired zirconium model's reference preset used the doses 0, $10^{-4}$, $10^{-3}$, $10^{-2}$, 0.1, 1, 2, 5 and 10 dpa, `substeps_per_interval = 3` and `fast_every = 3`: 8 fast steps and 24 slow sub-steps. The intervals are roughly geometric in dose, so the sub-step grows with the dose.
- The driver requires `fast_every` to divide `substeps_per_interval`, so that every interval begins with a fast step.
- Inside a slow sub-step, CVODE controls its own step and order against `rtol` and `atol`.

## Error and stability

**Order.** The scheme is Lie splitting: first order in the sub-step $\tau$. It is exact when the fast field does not depend on the slow state.

A closed-form check (benchmark `steady_reaction_diffusion`): a fast field that relaxes to $`u^{*} = a\,v`$, and a slow state with $`dv/dt = -b\,u`$. The quasi-steady system decays as $`v_0 e^{-abt}`$. Refreshing $`u^{*}`$ at every sub-step gives

```math
v_n = v_0\,(1 - a\,b\,\tau)^n ,
```

which is the explicit Euler recursion. The march reproduces it to round-off, and its error against the exponential halves when the sub-step is halved (measured ratio 2.0).

**Stability.** The recursion above is stable for $`ab\tau \lt  2`$: the coupling between the two steps is explicit, even though each step is solved implicitly. A sub-step that is too long for the feedback between the fast field and the slow state is not detected by the march. The split also carries the modeling error of the quasi-steady assumption itself, which no sub-step removes.

**Conservation.** The fast step conserves point defects in its kernels (residuals $\le 10^{-14}$, except the network sink and loop nucleation, which remove them by design), and its boundary outflow equals the net production integrated over the volume to $10^{-9}$.

## Measured agreement

The zirconium spatial model's (retired in 1.0.56), all for the 200 nm cube (47,828 nodes) unless stated. Its tests are at the tag; the two locked marches were copied unchanged into `validation/tests/microstructure/spatially_resolved_cluster_dynamics/reference/` (`inherited_spatial_march_cube_200nm.json`, `inherited_dislocluster_march_cube_200nm.json`). The zircaloy march's timing against the inherited march is in its page.

| Comparison | Reference | Result |
|---|---|---|
| Fast step, the 8 recorded solves (inputs 0 to 5 dpa) | DDomp's output, written to 6 significant digits | $\le 5.0\times10^{-6}$ relative in all four species at every node: the rounding bound of the record |
| Fast step, 500 nm hexagonal prism (90,617 nodes), 5 dpa (measured in ENNDS; the mesh is not in AIMMS) | DDomp's output | $\le 5.0\times10^{-6}$ |
| The march, 8 snapshots to 10 dpa, every state column | DisloCluster's own march at the frozen commit `735c552` | volume means to $1.3\times10^{-6}$ or better ($`c_p`$: $2.6\times10^{-5}$ while it is near $10^{-13}$); node values to about $5\times10^{-6}$; interior nodes to $10^{-6}$ |
| The first interval of the march, rerun by the test | the locked march (made in ENNDS, carried over) | $10^{-8}$ |
| Slow step alone, 512 nodes, 8 dose intervals | trajectory locked from DisloCluster | bit for bit, 4,096 of 4,096 integrations |

DDomp wrote its fields with 6 significant digits, so $5\times10^{-6}$ relative is the best agreement the fast step can show against that record. The same rounding entered DisloCluster's march at every fast step, which is why node values of the two marches agree to about $5\times10^{-6}$ and not to round-off.

DisloCluster's march was rerun on 2026-10-01 from a `git archive` of `735c552`, because its recorded runs predate the freeze.

## Timing

The retired zirconium march's:

| Step | Time |
|---|---|
| one fast step, 47,828 nodes (191,312 unknowns) | about 60 s: 5 or 6 Newton iterations, about 14 GMRES iterations each |
| one node of the slow step | about 0.016 s for a healthy point |
| the march to 10 dpa: 8 fast steps, 24 slow sub-steps, no failed node | 11 min |
| the `reference` preset with the full report | about 40 min |

## Files

| File | Contents |
|---|---|
| `solvers/deterministic/operator_split/operator_split_march.py` | `OperatorSplitMarch(fast, slow, fast_every=1)`; `march(...)` returns the final slow state, fast field and counter (moved from the engine's `solver/operator_split_march/` in 0.3.0, code unchanged; the old path is an alias) |
| `solvers/deterministic/operator_split/solver.py` | `OperatorSplitSolver`, the common contract over the march |
| `material_models/microstructure/spatially_resolved_cluster_dynamics/model/march/operator_split_march.hpp` | the zircaloy march in C++ (module `zircaloy_march_kernels`, loaded by `model/march/compiled_march.py`) |
| `material_models/microstructure/spatially_resolved_cluster_dynamics/model/march_driver.py` | the zircaloy march's driver: the mesh, the seed, checkpoints and the timing record |
| `material_models/microstructure/mean_field_cluster_dynamics/zirconium/model/immobile_population_step.py` | the retired zirconium march's slow step: batches, deduplication, retries |
| `geometry/library/meshes/zirconium/cube_200nm/` | the inherited 200 nm cube (the zircaloy baseline study's mesh) |

The retired zirconium march (`model/spatial_march.py` and `model/quasi_steady_state_mobile_field.py`, the fast step transcribed from MoDELib3's operators on `solvers.deterministic.nonlinear.quasi_steady`) is at the tag `archive/spatially-resolved-cluster-dynamics`. No MoDELib3 code is in AIMMS.

The crystal-plasticity model has the same structure at one material point: the stress update at frozen densities is its fast step ([Constitutive-Integration](Constitutive-Integration.md)).

## Tested by

- `validation/tests/test_reaction_diffusion_equations.py`: `test_lie_splitting_follows_its_recursion_and_is_first_order`, `test_fast_step_cadence_counts_substeps_over_the_whole_march`.
- `validation/tests/solvers/deterministic/operator_split/test_operator_split_solver.py`: the contract against the legacy march.
- `validation/tests/microstructure/spatially_resolved_cluster_dynamics/test_march_specification.py`: the zircaloy C++ march against `OperatorSplitMarch`, bit for bit.
- `validation/tests/microstructure/mean_field_cluster_dynamics/zirconium/test_dislocluster_migration.py`: the retired march's slow step.
- Until 1.0.56, `validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/test_spatial_march.py` (the fast step against DDomp, conservation, the well-mixed limit, the locked first interval) and `test_march_against_dislocluster.py` (the two locked marches held together); deleted with the model and kept at the tag.

## Read more

- [Finite-Elements](Finite-Elements.md), [Nonlinear-and-Linear-Solvers](Nonlinear-and-Linear-Solvers.md), [Stiff-Integration](Stiff-Integration.md), [Reaction-Diffusion-Theory](Reaction-Diffusion-Theory.md), [Spatial-Formulation](Spatial-Formulation.md).
- `solvers/deterministic/operator_split/README.md` and `PLAN.md`; `docs/development_plans/applications/IMPLEMENTATION_PLAN.md`, Stages 6 and 7.
