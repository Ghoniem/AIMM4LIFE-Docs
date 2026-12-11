# Event-driven march

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

In a damage network the state does not change at a rate. An element fails when its load reaches its capacity, and the network then moves to a new equilibrium. The woven carbon–carbon composite model advances a tensile test this way: equilibrium at frozen damage, then failure events, then equilibrium again. This page describes the shared march sequencer of the solver library, then the woven-composite march built on it and its known weakness after the peak load.

## The shared march: `solvers/deterministic/event_driven/`

The sequencing of flow steps and graph rewrites, one event step at a time, is shared by every event-driven model. It was promoted to the ENNDS engine in ENNDS 4.0 and moved to `solvers/deterministic/event_driven/` in AIMMS 0.3.0, code unchanged (the engine path `graph_state_dynamics/solver/event_driven_march/` is an alias).

| Name | What it does |
|---|---|
| `EventDrivenMarch(max_steps).run(advance, first_step=0, stop=None)` | calls `advance(step)` once per event step, up to `max_steps`; stops when `stop()` is true or when `advance` returns an `EventStep` with a `stopped_reason`; returns a `MarchOutcome(steps, stopped_reason)` |
| `EventStep(stopped_reason=None)` | what one step reports |
| `AdaptiveHeun`, `HeunStep` | a second-order coordinate flow between events, with error rejection and displacement control (the coordinates are rolled back if the rate fails) |
| `EventDrivenSolver` (`event_driven`) | the common contract over the march: time is the event-step index; `advance(t_end)` runs to step `t_end`, `step(t, n)` runs `n` more steps; a stopped march stays stopped; capabilities `kind="event_driven"`, `time_dependent=False`, `restart` |
| `vertex_march/` (C++) | `VertexMarch` and `apply_events`: the adaptive Heun march of two-dimensional grain-boundary networks with T1, T2 and remeshing between steps; compiled into the vertex-dynamics model's `vertex_dynamics_kernels` module, not registered |

| Model | Its march |
|---|---|
| `networks/woven_carbon_composite_damage_network` | `model/event_driven_march.py`, `run_tensile_test` (below) |
| `networks/brittle_fracture` | `model/crack_network_march.py`: crack growth, stopped when every $`K_{\text{eff}}`$ is below $`K_c`$, a spanning cluster forms, no tip grows, or a length limit is reached ([Crack-Networks](Crack-Networks.md)) |
| `networks/polycrystal_boundary_network_vertex_dynamics` | the C++ `VertexMarch` ([Polycrystal-Grain-Dynamics](Polycrystal-Grain-Dynamics.md)) |

The physics of each step (equilibrium, failure rules, growth laws) stays in the model. The discrete DD glide march is the DD model's own C++ (`glide_march.cpp`) and does not use this sequencer.

## The woven-composite march

## What it is for

A coupon of plain-weave cloth is a network of axial tow elements and crossover elements embedded in the plane. Each element is in a damage state (intact, shell cracked, core broken, pulled out; a crossover bridge intact or broken). The grip displacement $U$ is prescribed. The outputs are the stress–strain curve, the number of failure events at each load step (the avalanche size), and the damage populations.

A failure at fixed grip displacement moves the network onto a lower load. That is a discrete stress drop, so avalanches are produced by the march and are not read off a curve afterwards.

## Equilibrium between events

At frozen damage the node positions $\mathbf{X}$ minimize the stored energy $E(\mathbf{X}; U)$. The equilibrium equations are $\mathbf{G} = \partial E/\partial\mathbf{X} = 0$ on the free degrees of freedom. The reaction force at the driven grip is the gradient that remains on the constrained ones.

`solve_equilibrium` uses Newton's method on the analytic sparse tangent $\mathbf{K} = \partial\mathbf{G}/\partial\mathbf{X}$. The tangent of an axial element of length $l$, direction $\mathbf{n}$ and force $N$ has a material and a geometric part:

```math
\mathbf{K}_e = \frac{dN}{dl}\,\mathbf{n}\otimes\mathbf{n} + \frac{N}{l}\,(\mathbf{I} - \mathbf{n}\otimes\mathbf{n}) .
```

One Newton iteration:

1. **Test.** Stop if the largest free residual is below `force_tol`. The default is $10^{-7}$ of the largest fiber axial rigidity (in newtons), so the criterion scales with the model.
2. **Direction.** Solve $\mathbf{K}\mathbf{d} = -\mathbf{r}$ by sparse LU. If the result is not finite or not a descent direction, add a Levenberg shift $`\lambda\,\text{diag}\lvert\mathbf{K}\rvert`$ with $\lambda$ = $10^{-6}$, $10^{-3}$, $10^{-1}$, 1 in turn. If none works, take a small steepest-descent step.
3. **Line search.** Backtrack on the energy: halve the step, up to 30 times, until $E$ decreases by at least $10^{-4}$ of the predicted amount. If no step is accepted, leave the iteration.
4. **Second test.** Stop if the predicted decrease $\lvert\mathbf{d}\cdot\mathbf{r}\rvert$ is below $10^{-10}\lvert E\rvert$.

The iteration is capped at 60. If it ends without meeting either test, the state is passed to a limited-memory BFGS minimization of the energy (`L-BFGS-B`, at most 600 iterations), and its result is returned.

Each solve starts from the positions of the previous one.

The same algorithm, operation for operation, is the generic solver `nonlinear.network_equilibrium` (`solvers/deterministic/nonlinear/network_equilibrium/`), which gives the model's equilibrium bit for bit on its verification problems. The model keeps its own copy, `model/network_equilibrium.py`, by the promotion rule ([Nonlinear-and-Linear-Solvers](Nonlinear-and-Linear-Solvers.md)).

## The march

`run_tensile_test(net, p, strain_max, n_steps, thermal_every, max_avalanche, stop_fraction)` runs the avalanche of each load increment (step 2 below) as an `EventDrivenMarch(max_avalanche)`, whose step returns `EventStep("settled")` when no element is over capacity:

1. Divide the strain range into `n_steps` equal grip increments.
2. At each increment, set $`U = \varepsilon\,L_{\text{gauge}}`$ and repeat, at most `max_avalanche` (400) times:
   1. Solve equilibrium at the current damage.
   2. Compute the utilization (demand over capacity) of every element: the tensile strain of the shell and of the core over their critical strains; for a bridge, the mixed-mode junction force over its capacity.
   3. If no utilization is at or above 1, the increment is finished.
   4. Otherwise convert **every** element at or above 1: a broken core takes its shell with it and freezes the length at which its pull-out starts; a cracked shell and a broken bridge lose their stiffness. Count the events and solve again.
3. Record the strain, the stress, the events of the increment and the damage populations.
4. Every `thermal_every` increments, probe the heat conduction of the same graph at the frozen damage.
5. Stop when the load has fallen below `stop_fraction` (0.06) of its peak, past 20 % of the strain range.

An element that has failed has zero utilization, so no element fails twice inside one avalanche.

## The next event: what the code does and does not do

The march does **not** search for the load at which the next element fails. It advances the grip by fixed increments and, inside an increment, fails all over-capacity elements together.

Consequences:

- Events are resolved to one grip increment, not to their own load.
- Elements that would fail one after another, each redistributing load to the next, are failed in rounds. The count per increment is an avalanche size at that resolution.
- The result depends on `n_steps`.

An exact critical load multiplier on linear branches, and an event record per burst (element, kind, strain, stress drop, burst size), are planned (`docs/development_plans/woven composites/WOVEN_COMPOSITE_DAMAGE_NETWORK_PLAN.md`, Sections 3 and F4).

## Unconverged post-peak solves

**What one is.** A solve is counted as unconverged when the Newton iteration ends without meeting its force test or its energy test. The state returned is then the result of the fallback minimization, and it is not checked against the force tolerance. The march records the number of such solves, the largest residual, and the strain of the first one (`statistics["unconverged_solves"]`, `"max_residual_N"`, `"first_unconverged_strain"`).

**Why it happens after the peak.** A broken core is replaced by a pull-out element whose force falls with extension: its tangent stiffness is $`-P_0/L_e`$. With enough softening elements the tangent matrix is indefinite. A displacement-controlled Newton iteration then has no unique nearby minimum to converge to: the static path snaps back.

**Measured.** In the run `fine_seed10`, 73 of 263 equilibrium solves do not converge. The first is at strain 0.0369, three load increments after the peak at 0.0358. The peak is the last converged point.

**Why it is sensitive to round-off.** A converged equilibrium is determined by the equations to the solver tolerance, whatever path the iteration took. An unconverged state is determined by the path: which shift was accepted, where the line search stopped, where the minimizer gave up. A difference in the last digit of one linear solve changes that path. The march then amplifies it, because failure is a threshold: an element at utilization $1 - \delta$ survives and one at $1 + \delta$ fails, and the two networks differ from then on.

This was observed. Another processor (another code path of the linear-algebra library), another operating system, or another NumPy or SciPy build gives a different post-peak path.

**What follows for the results.**

- The strength and everything before the peak are results. The calibration targets are at or before the peak.
- The tail, the residual stress and the work of fracture are not trustworthy.
- Avalanche statistics are not measured until the post-peak path converges.

**What follows for the tests.**

| Platform | Comparison with the locked reference |
|---|---|
| the locking machine (its processor, Windows, the pinned NumPy and SciPy) | $10^{-12}$ relative over the whole trace; integers exactly |
| anywhere else, or with `GSD_REFERENCE_TOLERANT=1` | $10^{-4}$ relative, and only up to the first unconverged solve ($1.4\times10^{-5}$ was observed on Linux) |

**The planned remedy** (stage F1 of the plan) is dynamic relaxation with mass and damping, or arc-length continuation through the snap-back, as named solver options. The present behavior stays the default until the new path meets its acceptance test, so the locked references remain reproducible.

## Error

| Check | Result |
|---|---|
| analytic energy gradient against central differences (G1) | $1.7\times10^{-8}$ |
| analytic tangent against differences of the gradient (G2) | $5.2\times10^{-10}$ |
| three recorded tensile runs against the frozen source | identical in every response measure and solver count (strengths 73.17, 73.90 and 150.34 MPa) |

The strength of one coupon is a maximum over a jagged plateau and scatters by 12 to 14 % over seeds, so it is quoted with an ensemble.

## Files

| File | Contents |
|---|---|
| `solvers/deterministic/event_driven/event_driven_march.py`, `adaptive_heun.py`, `solver.py` | `EventDrivenMarch`, `EventStep`, `MarchOutcome`; `AdaptiveHeun`, `HeunStep`; `EventDrivenSolver` |
| `solvers/deterministic/event_driven/vertex_march/` | `vertex_march.{h,cpp}`, `topological_events.{h,cpp}` |
| `material_models/networks/woven_carbon_composite_damage_network/model/event_driven_march.py` | `run_tensile_test`, `TensileResult` |
| `…/model/network_equilibrium.py` | `solve_equilibrium(net, p, U, X_init, maxiter=60, ftol=1e-10, force_tol=None)`, `assemble_tangent`, `check_gradient`, `check_tangent` |
| `…/model/element_laws.py` | energy, gradient and utilization of each element |
| `…/model/simulation_driver.py` | `LOADING`: `strain_max`, `n_steps`, `max_avalanche`, `stop_fraction` |

The woven model is pure Python (NumPy, SciPy). Its tests take about 13 minutes.

## Tested by

- `validation/tests/test_event_driven_march.py` (inherited) and `validation/tests/solvers/deterministic/event_driven/test_event_driven_solver.py`: the sequencer and its contract.
- The vertex march: `validation/tests/networks/polycrystal_boundary_network_vertex_dynamics/`.

In `validation/tests/networks/woven_carbon_composite_damage_network/`:

- `test_fisher_migration.py`: the locked traces, with the two comparison modes above (`locking_machine.py` decides which).
- `test_woven_composite_damage_network.py`: `test_energy_gradient_matches_finite_differences`, `test_tangent_matches_gradient_differences`, `test_tensile_test_reports_computation_statistics`, and the physical checks of the curve.
- `test_simulation_driver.py`: the number of unconverged solves against the lock, on the locking platform.

## Read more

- `solvers/deterministic/event_driven/README.md` and `PLAN.md`; `APPLICATION.md` in the model folder ("Known limitations"); `docs/development_plans/woven composites/WOVEN_COMPOSITE_DAMAGE_NETWORK_PLAN.md`; the paper in `docs/Papers/woven_carbon_composite_damage_network/`.
- [Nonlinear-and-Linear-Solvers](Nonlinear-and-Linear-Solvers.md), [Validation-and-Reports](Validation-and-Reports.md).
- J. Nocedal and S. J. Wright, *Numerical Optimization*, Springer (2006).
- D. C. Liu and J. Nocedal, "On the limited memory BFGS method for large scale optimization," *Mathematical Programming* 45 (1989) 503–528.
- E. Riks, "An incremental approach to the solution of snapping and buckling problems," *International Journal of Solids and Structures* 15 (1979) 529–551.
- M. A. Crisfield, "A fast incremental/iterative solution procedure that handles 'snap-through'," *Computers & Structures* 13 (1981) 55–62.
- P. Underwood, "Dynamic relaxation," in *Computational Methods for Transient Analysis*, North-Holland (1983) 245–265.
