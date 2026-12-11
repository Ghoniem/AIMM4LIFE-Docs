# Hybrid execution

HYB divides one network between treatments. The code is in the solver library, `solvers/stochastic/hybrid/` (registry name `stochastic.hybrid`). It was Stage 8 of ENNDS (the engine package `graph_state_dynamics/solver/hybrid_partition/`) and moved unchanged to AIMMS in release 0.3.0; the old module paths remain as alias shims for engine synchronization, and `graph_state_dynamics` still re-exports the names. It has two partitions:

- **Deterministic and stochastic** (`HybridEventSimulation`). Channels whose populations are large, or which fire often, are followed **deterministically**, as a flow (optionally with chemical Langevin noise). The others fire as single **stochastic** events.
- **Discrete and continuum along an index axis** (`ContinuumIndexPartition`). The states with a small index are kept as discrete states. Above a boundary the populations are carried as a density evolved by a Fokker–Planck equation. See [the continuum partition](#the-continuum-partition-of-an-index-axis) below.

The specification also speaks of "continuum regions coupled to trajectory regions". In its spatial sense, a field coupled to individually tracked entities, that needs the particle formulation (PT–DET) in the engine and is not built. The index-axis partition is the state-space form of that idea.

## What is partitioned

Nothing is declared twice. `StochasticJumpProcess(Ω)` compiles the network into jump channels, as on [Stochastic formulation](Stochastic-Formulation.md). `HybridEventSimulation` is a solver of that system, like `GillespieDirect` and `TauLeaping`. At every moment the channels form two sets:

- the **deterministic set** D moves the counts continuously:

```math
\frac{d\mathbf{X}}{dt} = \sum_{j\in D} \boldsymbol\nu_j\, r_j(\mathbf{X}, t);
```

- the **stochastic set** S fires as single events. Between two events the counts follow the flow, so the events form a Poisson process whose intensity $`a_S(t) = \sum_{j\in S} a_j(\mathbf{X}(t))`$ varies along it. The next event is at

```math
\int_{t_0}^{t_1} a_S\big(\mathbf{X}(s)\big)\,ds = E, \qquad E \sim \text{Exp}(1),
```

  and its channel is $j \in S$ with probability $`a_j/a_S`$ at that instant (Haseltine and Rawlings, 2002; Salis and Kaznessis, 2005).

## The criteria

`PartitionCriteria(thresholds, fixed=None)`. A channel is deterministic when it meets **every** criterion given.

| Criterion | Threshold | A channel meets it when |
|---|---|---|
| `"population"` | N (units) | every population it changes, and each of its reactants, holds at least N units |
| `"propensity"` | a* (events per unit time) | its rate is at least a* |

- A threshold of **0** accepts every channel and an **infinite** one none, whatever the state. Moving the threshold from 0 to ∞ therefore moves the run from the mean field to the exact jump process.
- `fixed={"family name": "deterministic" | "stochastic"}` assigns whole transition families and overrides the criteria.
- Unknown criteria, negative or NaN thresholds, unknown families and unknown treatments raise `ValueError`.
- The partition is a property of the state. It is evaluated again at every event, every output time and after every accepted integration step.

A mapping can stand in for the object: `HybridEventSimulation({"population": 12.0})`.

## The solver

`HybridEventSimulation(criteria, deterministic_rate="mean_field", rtol=1e-6, atol=1e-6, max_step=inf, max_iterations=10_000_000, seed=None, integrator="explicit_runge_kutta", deterministic_noise="none", noise_step=None, max_halvings=30)`

Every option added after the first version has a default that reproduces the first version's results bit for bit.

| Option | Values | Meaning |
|---|---|---|
| `deterministic_rate` | `"mean_field"` (default) | r_j = Ω K φ(X/Ω): with every channel deterministic, the flow is exactly the MF–DET system |
| | `"propensity"` | r_j = a_j(X), with falling factorials: a channel loses only its fluctuations when it joins the flow. It differs from `"mean_field"` only for repeated reactants (`A + A`), by a relative 1/X |
| `integrator` | `"explicit_runge_kutta"` (default) | the Dormand–Prince 5(4) pair |
| | `"rosenbrock"` | the linearly implicit, L-stable pair of Shampine and Reichelt (MATLAB's `ode23s`), for stiff deterministic sets |
| `deterministic_noise` | `"none"` (default) | the deterministic set is a flow |
| | `"langevin"` | the deterministic set follows the chemical Langevin equation; needs `noise_step` |
| `noise_step` | time | the Euler–Maruyama step of the Langevin flow |
| `max_halvings` | count | halvings of a Langevin step that would make a count negative |
| `rtol`, `atol` | numbers | step control of the flow (populations, `atol` in counts) and of the event clock |
| `max_step` | time | the largest step, and with it how far the state moves between evaluations of the partition |

`HybridSolver` (`solvers/stochastic/hybrid/solver.py`) puts `HybridEventSimulation` behind the common solver contract (`configure`, `bind`, `advance`); its first `advance` from the bound state is `HybridEventSimulation(...).ensemble(...)` draw for draw. There is no C++ hybrid solver yet.

**How it runs.**

- **Segments.** A trajectory is a sequence of segments, each with a fixed partition and a fresh clock $g$, with $`dg/dt = a_S`$ and $`g(t_0) = -E`$. A segment ends at a stochastic event, at an output time, or after a step at whose end the partition changed. Redrawing the clock there is exact: after such a point the events are again a Poisson process along the flow.
- **Integration.** The flow and the clock are integrated together by the Dormand–Prince 5(4) pair. The event is at the clock's zero, which the pair's continuous extension locates inside the step. The trajectories of an ensemble advance together, as rows, each with its own time and step.
- **No deterministic channel.** When the kernels do not depend on time, the clock's zero is $`t_0 + E/a_S`$, which is one step of Gillespie's direct method with the same random numbers in the same order. With an infinite threshold the solver therefore reproduces `GillespieDirect` sample path by sample path.
- **Time-dependent kernels.** The clock integrates the propensity along time, so events follow a time-varying kernel exactly. By default `GillespieDirect` holds the kernel at its value at the last event; `GillespieDirect(time_dependence="integrated")` uses the same clock (see [below](#time-dependent-kernels)).
- **Reuse.** A row that continues after a plain step reuses the evaluation at the end of that step as the first of the next. Propensities are not evaluated when no flowing row has a stochastic channel. Neither changes a number.
- **Integers.** The flow makes counts fractional. Each deterministic channel carries the fractional part ρ of its extent. When the channel leaves the flow, the extent is rounded at random: up with probability ρ, down otherwise. The rounding has mean zero, so a population whose channels are all stochastic is an integer count again. A stochastic channel fires only when its reactants hold the units it consumes.
- **Conservation.** Every increment, event and rounding is a combination of the channels' change vectors, accumulators included. The residual $`\mathbf{w}\cdot\mathbf{X} - \mathbf{w}\cdot\mathbf{X}(0) - A_w`$ is at round-off along every trajectory, and exactly 0 when every channel is stochastic.

## Example

```python
import numpy as np
from aimms.engine import (ConservationLaw, GillespieDirect, GraphStateNetwork, HybridEventSimulation,
                                  Parameter, ParameterTable, PartitionCriteria, RateKernel, Simulation, StateFamily,
                                  StochasticJumpProcess, Transition)

network = GraphStateNetwork("reversible_association", ParameterTable([Parameter("k_f", 1.5, "m^3 s^-1"),
                                                                      Parameter("k_r", 0.4, "s^-1")]))
A = network.add_family(StateFamily("A", unit="m^-3"))
B = network.add_family(StateFamily("B", unit="m^-3"))
C = network.add_family(StateFamily("C", unit="m^-3"))
network.add_conservation_law(ConservationLaw("A_content", {"A": 1.0, "C": 1.0}))
network.add_conservation_law(ConservationLaw("B_content", {"B": 1.0, "C": 1.0}))
network.add_transition(Transition("interaction", [A, B], [C], RateKernel.constant("k_f", unit="m^3 s^-1")))
network.add_transition(Transition("conversion", [C], [A, B], RateKernel.constant("k_r", unit="s^-1")))

initial = {"A": 2.0, "B": 1.0}
times = np.linspace(0.0, 5.0, 6)

# One network, one jump process, a solver that partitions its channels.
hybrid = Simulation(network, StochasticJumpProcess(system_size=50.0),
                    HybridEventSimulation({"population": 12.0}, seed=1))
record = hybrid.run_ensemble(times, 1000, initial)
c = hybrid.system.layout.slice("C")
record.mean[:, c].ravel()                  # [0, 0.7677, 0.8139, 0.8175, 0.8166, 0.8174]
record.variance[-1, c] * 50.0 ** 2         # [4.946]  (counts^2; the exact value is 6.64)
record.statistics["jumps_per_trajectory"]  # 106.1
record.statistics["deterministic_event_fraction"]          # 0.452 of the events carried by the flow
record.statistics["deterministic_fraction"]                # per output time: [0, 0.893, 0.238, 0.238, 0.245, 0.221]

# The two limits.
system = hybrid.system
y0 = system.initial_state(initial)
flow = HybridEventSimulation({"population": 0.0}, rtol=1e-9, atol=1e-9).ensemble(system, y0, times, 1)
flow.samples[:, 0, c].ravel()              # [0, 0.767871, 0.812106, 0.815808, 0.816127, 0.816154]: the rate equations
direct = GillespieDirect(seed=7).ensemble(system, y0, times, 200)
same = HybridEventSimulation({"population": np.inf}, seed=7).ensemble(system, y0, times, 200)
np.array_equal(direct.samples, same.samples)               # True

# Criteria: combined, and fixed by family.
criteria = PartitionCriteria({"population": 12.0, "propensity": 5.0}, fixed={"C -> A + B": "stochastic"})
criteria.bind(system).deterministic(np.array([[60.0, 20.0, 30.0, 0.0, 0.0]]),
                                    np.array([[1.5 * 60 * 20 / 50, 0.4 * 30]]))
# [[ True False]]: association meets both criteria; dissociation is fixed stochastic
```

At a population threshold of 12 the run starts stochastic (C = 0). It is mostly deterministic while every count exceeds 12, and mostly stochastic once B falls toward its equilibrium of about 9 units. The variance of C is about three quarters of the exact value. Raising the threshold to 20 recovers it, and lowering it to 0 removes it.

## Statistics

`EnsembleRecord.statistics` of a hybrid run:

| Key | Meaning |
|---|---|
| `jumps`, `jumps_per_trajectory` | stochastic events |
| `deterministic_extent_per_trajectory` | events carried by the flow (the sum of the deterministic extents) |
| `deterministic_event_fraction` | the share of all events carried by the flow |
| `deterministic_channel_time_fraction` | the share of channel-time spent deterministic |
| `deterministic_fraction` | the share of channels deterministic, at each output time (mean over trajectories) |
| `integration_steps`, `rejected_steps`, `segments`, `repartitions` | work of the integration |
| `roundings`, `rounding_redirected`, `rounding_deferred` | rounding of extents; redirected when one direction would make a population negative; deferred when both would |
| `reused_evaluations` | first evaluations of a step taken from the end of the previous one |
| `jacobian_evaluations` | (Rosenbrock) evaluations spent on the finite-difference Jacobian |
| `langevin_halvings`, `langevin_noise_dropped` | (Langevin) halved steps, and steps whose noise was dropped after `max_halvings` |

## The chemical Langevin flow

With `deterministic_noise="langevin"` the deterministic set keeps its fluctuations (D. T. Gillespie, J. Chem. Phys. 113 (2000) 297):

```math
d\mathbf{X} = \sum_{j\in D} \boldsymbol\nu_j\, r_j\, dt + \sum_{j\in D} \boldsymbol\nu_j \sqrt{r_j}\, dW_j .
```

- **Integration.** Euler–Maruyama with the fixed step `noise_step`. It has weak order 1, which is what the moments of an ensemble need. A method of higher strong order would only refine single paths. The clock uses the trapezoid rule, and an event inside a step is placed by linear interpolation.
- **Negative counts.** A step that would make a count negative is halved, with the Brownian increment of the half step drawn from the bridge of the full one, up to `max_halvings` times. A row still negative then takes the drift alone for that step. Both cases are counted.
- **Conservation.** The noise moves the extents of channels, so conservation is kept as for the flow.
- **Limit.** With every channel deterministic, the run is the chemical Langevin equation of the network, whose variance at large Ω is that of the linear-noise approximation (van Kampen).

## Stiff deterministic sets

`integrator="rosenbrock"` uses the pair of L. F. Shampine and M. W. Reichelt (SIAM J. Sci. Comput. 18 (1997) 1).

- **The method.** It is linearly implicit (one linear system per stage, no Newton iteration), L-stable and second order, with a third-order error estimate.
- **Events.** Its continuous extension places events inside a step.
- **Jacobian.** The Jacobian of the flow is formed by finite differences on the populations. Columns are grouped so that no two columns of a group feed the same channel, using the channel dependencies of the compiled formulation, at one evaluation per group.
- **Extents and clock.** The extents and the clock do not feed back into the flow, so they ride along without enlarging the linear systems.
- **Conservation.** With the exact Jacobian a Rosenbrock method preserves every linear invariant, so the accumulators stay at round-off.

Use it when the deterministic set has fast, damped modes. The explicit pair is then limited by stability, not accuracy, and takes a number of steps almost independent of the tolerance.

## Time-dependent kernels

- **`GillespieDirect(time_dependence=...)`.**
  - `"held"` (default) holds a kernel at its value at the last event. The locked references were made that way, so it stays the default.
  - `"integrated"` solves $`\int a_0(\mathbf{X}, s)\,ds = E`$ along time, with the event clock of this solver, to the relative tolerance `clock_tolerance` (default 1e-8).
  - For kernels that do not depend on time the two give the same sample paths.
- **`StochasticJumpProcess(Ω, kernel_evaluation=...)`.** When a solver asks for one time per trajectory row, a time-dependent kernel is evaluated as follows:
  - `"vectorized"` (default): one call with the row times as a column. The call is trusted for a kernel only after a probe shows it equal, bit for bit, to row-by-row evaluation; otherwise the kernel is evaluated row by row.
  - `"per_row"`: one call per row.

## The continuum partition of an index axis

`ContinuumIndexPartition(family, boundary, cell_width=1.0)` is a formulation, used with `Simulation` like `MeanFieldRateEquations`.

- **What it does.** It keeps every state of `family` whose index is at most `boundary` as a discrete MF–DET unknown. It carries the states above it as cells of width `cell_width`, evolved by the Fokker–Planck equation of the transitions that move a state along the axis:

```math
\frac{\partial f}{\partial t} = -\frac{\partial}{\partial x}\sum_g \Big[ A_g f - \frac{\partial (D_g f)}{\partial x} \Big] - \sum_{\text{sinks}} w f,
\qquad A_g = \Delta_g w_g(x),\quad D_g = \tfrac12 \Delta_g^2 w_g(x) .
```

- **Groups.** A group g is the members of one transition family that shift a state by $`\Delta_g`$. $`w_g`$ is their rate per unit population, interpolated linearly along the axis. A member that removes the state without a successor on the axis is a sink.
- **Discretization.** Finite volumes with the Scharfetter–Gummel flux, which is exact for constant coefficients and keeps populations non-negative. The top face carries no flux.
- **Interface.**
  - Members of a downward group whose reactant lies within $|\Delta|$ of the boundary fall into the discrete states at the rate $`w_g f_0 s`$ (flux continuity at the interface).
  - Discrete members that put a product above the boundary deposit it on the two neighboring nodes by the lever rule.
- **Conservation.** Every transfer is booked as the events it stands for. A conservation law affine in the index over the continuum (a count, an index-weighted content) is therefore kept exactly, and its residual is at round-off.
- **Refusals.** A law that is not affine in the index over the continuum is refused. So are members a Fokker–Planck description cannot carry: two reactants above the boundary (coagulation), modifiers above it, or a rate law that reads the whole family.
- **Limit.** With no state above the boundary the system is the discrete one.
- **Output.** `system.populations(record.values, family)` expands the cells back to the full axis, and `system.expand` gives the full state.

## Example: the options

```python
import numpy as np
from aimms.engine import (ConservationLaw, ContinuumIndexPartition, GillespieDirect, GraphStateNetwork,
                                  HybridEventSimulation, MeanFieldRateEquations, Parameter, ParameterTable, RateKernel,
                                  Simulation, StateFamily, StiffOdeIntegration, StochasticJumpProcess, Transition,
                                  TransitionFamily)

# 1. A stiff deterministic set: A <-> B fast, B -> C slow.
stiff = GraphStateNetwork("stiff_chain", ParameterTable([Parameter("k_ab", 1e4), Parameter("k_ba", 2e4),
                                                          Parameter("k_bc", 1.0)]))
A, B, C = (stiff.add_family(StateFamily(name)) for name in "ABC")
stiff.add_transition(Transition("conversion", [A], [B], RateKernel.constant("k_ab")))
stiff.add_transition(Transition("conversion", [B], [A], RateKernel.constant("k_ba")))
stiff.add_transition(Transition("conversion", [B], [C], RateKernel.constant("k_bc")))
system = StochasticJumpProcess(system_size=1000.0).compile(stiff)
y0, times = system.initial_state({"A": 1.0}), np.linspace(0.0, 0.5, 6)
for integrator in ("explicit_runge_kutta", "rosenbrock"):
    record = HybridEventSimulation({"population": 0.0}, integrator=integrator, rtol=1e-4, atol=1e-4).ensemble(
        system, y0, times, 1)
    print(integrator, record.statistics["integration_steps"], record.samples[-1, 0, :3].round(5))
# explicit_runge_kutta 4546 [0.56434 0.28215 0.15351]
# rosenbrock 43 [0.56433 0.28216 0.15351]

# 2. The chemical Langevin flow keeps the fluctuations of the deterministic set.
association = GraphStateNetwork("reversible_association", ParameterTable([Parameter("k_f", 1.5), Parameter("k_r", 0.4)]))
P, Q, R = (association.add_family(StateFamily(name)) for name in ("A", "B", "C"))
association.add_transition(Transition("interaction", [P, Q], [R], RateKernel.constant("k_f")))
association.add_transition(Transition("conversion", [R], [P, Q], RateKernel.constant("k_r")))
jump = StochasticJumpProcess(system_size=50.0).compile(association)
y0, times = jump.initial_state({"A": 2.0, "B": 1.0}), np.linspace(0.0, 5.0, 6)
for noise in ("none", "langevin"):
    options = {"deterministic_noise": "langevin", "noise_step": 0.005} if noise == "langevin" else {}
    record = HybridEventSimulation({"population": 12.0}, seed=11, **options).ensemble(jump, y0, times, 2000)
    print(noise, ((record.samples[-1, :, 2] * 50.0).var(ddof=1)).round(2))     # exact: 6.64
# none 4.66
# langevin 6.74

# 3. GillespieDirect along a time-dependent kernel.
pulsed = GraphStateNetwork("pulsed", ParameterTable([Parameter("k0", 2.0)]))
X = pulsed.add_family(StateFamily("X"))
pulsed.add_transition(Transition("inflow", [], [X], RateKernel(
    "pulsed", lambda arguments, p, t: p["k0"] * (1.0 + np.sin(2.0 * np.pi * t)), time_dependent=True)))
jump = StochasticJumpProcess(system_size=10.0).compile(pulsed)
times = np.linspace(0.0, 1.0, 9)
expected = 20.0 * (times + (1.0 - np.cos(2.0 * np.pi * times)) / (2.0 * np.pi))
for option in ("held", "integrated"):
    mean = GillespieDirect(seed=8, time_dependence=option).ensemble(jump, jump.initial_state({}), times, 2000).mean[:, 0]
    print(option, np.abs(mean * 10.0 - expected).max().round(3))
# held 0.708        (12 standard errors)
# integrated 0.158  (1.6 standard errors)

# 4. The continuum partition of an index axis.
growth = GraphStateNetwork("index_growth", ParameterTable([Parameter("k_n", 0.002), Parameter("k_g", 1.0),
                                                           Parameter("k_s", 0.2)]))
M = growth.add_family(StateFamily("M"))
Y = growth.add_family(StateFamily("Y", {"index": range(2, 251)}))
growth.add_conservation_law(ConservationLaw("content", {"M": 1.0, "Y": lambda index: index}))
n, m = np.arange(2, 250), np.arange(3, 251)
growth.add_transition(Transition("interaction", [M, M], [Y.at(2)], RateKernel.constant("k_n")))
growth.add_transition(TransitionFamily("grow", "interaction", reactants=[M, Y.at(n)], products=[Y.at(n + 1)],
                                       kernel=RateKernel("grow", lambda a, p, t: p["k_g"] * a["index"] ** (1 / 3)),
                                       kernel_arguments={"index": n}))
growth.add_transition(TransitionFamily("shrink", "conversion", reactants=[Y.at(m)], products=[Y.at(m - 1), M],
                                       kernel=RateKernel("shrink", lambda a, p, t: p["k_s"] * a["index"] ** (1 / 3)),
                                       kernel_arguments={"index": m}))
growth.add_transition(Transition("conversion", [Y.at(2)], [(M, 2.0)], RateKernel.constant("k_s")))
solver = StiffOdeIntegration(rtol=1e-10, atol=1e-12)
discrete = Simulation(growth, MeanFieldRateEquations(), solver).run(30.0, {"M": 100.0}, times=np.array([0.0, 30.0]))
for boundary in (40, 80, 160):
    hybrid = Simulation(growth, ContinuumIndexPartition("Y", boundary, cell_width=4.0), solver)
    record = hybrid.run(30.0, {"M": 100.0}, times=np.array([0.0, 30.0]))
    count = hybrid.system.populations(record.values, "Y").sum(axis=1)[-1]
    residual = record.conservation_residuals["content"].max_absolute
    print(boundary, hybrid.system.size, f"{abs(count / discrete.populations('Y').sum(axis=1)[-1] - 1):.1e}", f"{residual:.0e}")
# boundary, unknowns (251 discrete), relative error of the count, content residual
# 40 94 2.4e-03 2e-12
# 80 124 9.4e-05 2e-12
# 160 184 4.7e-11 3e-12
```

## Acceptance

The specification: "a hybrid solution converges to the fully deterministic or fully stochastic one as its partition threshold is moved." Tested in `validation/tests/test_hybrid_partition.py` (eleven tests, about 60 s) and `validation/tests/test_continuum_index_partition.py` (two tests, about 17 s):

| Test | Result |
|---|---|
| threshold 0, reversible association | within 1.2e-7 of the closed form at rtol 1e-6, and 1.0e-10 at rtol 1e-9 |
| threshold 0, coagulation (sizes 1–30) | within 1.4e-10 of the engine's BDF solution |
| infinite threshold | identical to `GillespieDirect`, every sample, on three benchmarks |
| thresholds 0, 10, 12, 15, 20, ∞ (association, Ω = 50) | Var C / exact: 0, 0.41, 0.75, 0.95, 1.01, 1.03; mean within sampling error plus the mean field's bias |
| thresholds 0, 2, 8, ∞ (coagulation of 50 particles) | variance of the number of clusters: 0, 0.63, 0.89, 1.02 of the exact value; mass to 3e-14 |
| linear chain, thresholds 5, 15, 40 | unbiased means at every threshold |
| pulsed inflow | Poisson counts along a time-dependent kernel (hybrid z ≤ 0.93; `GillespieDirect` integrated 1.65, held 12.1); identical samples with both kernel evaluations, 3.45 s → 0.21 s |
| stiff chain, Rosenbrock | 43 steps against 4,710 for the explicit pair, both within 1.4e-5 of $e^{Qt}$; mixed partition unbiased |
| Langevin, threshold 0 | Var C within 6.2 % of the linear-noise variance at every time (4 SE + 0.02 = 0.147) |
| Langevin, thresholds 10, 12, 15 | Var C / exact 0.996, 1.018, 1.007 against 0.41, 0.75, 0.95 without noise |
| continuum partition, boundaries 10, 40, 80, 160, 250 (cells of width 4) | count error 2.0e-3, 1.8e-3, 6.9e-5, 4.7e-11, 1.4e-13 with 72, 94, 124, 184, 251 unknowns; content residual ≤ 3.5e-12 |
| conservation | residuals ≤ 1e-12 counts; exactly 0 with every channel stochastic |

## Limits

- The Rosenbrock pair forms and inverts a dense matrix of the unknowns per row, and its finite-difference Jacobian costs one evaluation per column group. It suits networks of modest size.
- The Langevin flow uses a fixed step without error control. Its halvings against negative counts condition the noise slightly; they are counted.
- A mixed partition in which most steps end in an event costs about seven rate evaluations per event, against one for the direct method.
- The continuum partition holds one index axis of one family, for transitions first order in that family with small shifts. The spatial continuum–particle partition needs PT–DET in the engine.
- No AIMMS material model runs on these solvers yet. They are tested on the engine's benchmarks and on the cluster-growth network of the example above, the discrete-plus-Fokker–Planck treatment of a cluster size axis (Surh et al.; Golubov et al.).

## Read more

- Code: `solvers/stochastic/hybrid/partition_criteria.py`, `hybrid_event_simulation.py`, `flow_integrators.py`, `embedded_runge_kutta.py`, `continuum_index_partition.py`; the Rosenbrock pair is in `solvers/deterministic/ode/rosenbrock/rosenbrock_pair.py`
- Tests: `validation/tests/test_hybrid_partition.py`, `validation/tests/test_continuum_index_partition.py`, `validation/tests/solvers/stochastic/test_stochastic_contract_adapters.py` (the contract adapter)
- References:
  - E. L. Haseltine and J. B. Rawlings, J. Chem. Phys. 117 (2002) 6959;
  - H. Salis and Y. Kaznessis, J. Chem. Phys. 122 (2005) 054103;
  - J. R. Dormand and P. J. Prince, J. Comput. Appl. Math. 6 (1980) 19;
  - T. G. Kurtz, J. Chem. Phys. 57 (1972) 2976;
  - D. T. Gillespie, J. Chem. Phys. 113 (2000) 297;
  - L. F. Shampine and M. W. Reichelt, SIAM J. Sci. Comput. 18 (1997) 1;
  - N. G. van Kampen, *Stochastic Processes in Physics and Chemistry*;
  - D. L. Scharfetter and H. K. Gummel, IEEE Trans. Electron Devices 16 (1969) 64;
  - M. P. Surh, J. B. Sturgeon and W. G. Wolfer, J. Nucl. Mater. 325 (2004) 44;
  - S. I. Golubov, A. M. Ovcharenko, A. V. Barashev and B. N. Singh, Phil. Mag. A 81 (2001) 643.
- Wiki: [Stochastic formulation](Stochastic-Formulation.md), [Stochastic simulation](Stochastic-Simulation.md), [Mean-field formulation](Mean-Field-Formulation.md), [Solvers](Solvers.md), [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md), Roadmap
