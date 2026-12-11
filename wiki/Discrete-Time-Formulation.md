# Discrete-time formulation

Some models are defined as maps, not as rate equations: a step is one operation, then another, then another, each acting on the state the previous one produced. `DiscreteTimeMap` expresses such a model with the same declared network, and `MapIteration` advances it. Its label is `MF-DET (discrete time)`.

The theory is on [Discrete-time maps](Discrete-Time-Maps.md). This page is the usage.

## The map

- Every transition family belongs to exactly one **substep**.
- A step applies the substeps in order. Each substep is the update `y ← y + h S_g J_g(y)` over its group g of families, evaluated at the state the previous substep left.
- Optionally, after each step, the populations are clipped at zero and rescaled so that the total of one named conservation law returns to its value at the start of the step.

For a conversion family whose kernels are the off-diagonal entries of a row-stochastic matrix T, divided by the step h, one substep is exactly `y ← Tᵀ y`. The accumulator rows are carried in the same way as in the continuous formulation, so conserved quantities are carried exactly.

## DiscreteTimeMap

```text
DiscreteTimeMap(substeps, step=1.0, normalize=None)
```

| Argument | Meaning |
|---|---|
| `substeps` | a list of groups; each group is a list of transition-family names; the groups are applied in order |
| `step` | the length h of one step |
| `normalize` | the name of a conservation law whose total is restored after each step, or `None` |

`compile(network, parameters=None)` returns a `DiscreteMapSystem`. It raises:

| Condition | Error |
|---|---|
| a family is in no substep, in two substeps, or a substep names an unknown family | `ValueError` |
| `normalize` names no conservation law | `KeyError` |
| the network declares auxiliary variables | `NotImplementedError` |

## MapIteration

```text
MapIteration(step_hook=None)
step_hook(n, t, y, system) -> parameter overrides for step n
```

`MapIteration` (in `solvers.deterministic.map_iteration`, re-exported by `aimms.engine`) advances a `DiscreteMapSystem` step by step. The output times must be consecutive steps of length `step`; anything else raises `ValueError`. Pass them explicitly with `times=`.

The hook is called before step `n`, with the time and the state at its start. It returns a mapping of parameter overrides for that step: an external driver, or a control law that depends on the state. The overrides are applied to the network's parameter table for that step, and the table is restored when the iteration ends. A kernel that should follow them must be declared `time_dependent=True`, because other kernels are evaluated once at compile time.

## Example: two transition matrices

Two row-stochastic matrices on three states are declared as two conversion families. The off-diagonal entries are the kernels; the diagonal is implied by the row sums.

```python
import numpy as np
from aimms.engine import (ConservationLaw, DiscreteTimeMap, GraphStateNetwork, MapIteration,
                                  ParameterTable, RateKernel, Simulation, StateFamily, TransitionFamily)

T1 = np.array([[0.7, 0.2, 0.1], [0.1, 0.8, 0.1], [0.0, 0.2, 0.8]])
T2 = np.array([[0.9, 0.0, 0.1], [0.3, 0.6, 0.1], [0.1, 0.1, 0.8]])

def matrix(name, T, X):
    i, j = np.nonzero(T - np.diag(np.diag(T)) > 0)
    return TransitionFamily(name, "conversion", [X.at(i)], [X.at(j)],
                            kernel=RateKernel.tabulated(name + "_probability"),
                            kernel_arguments={"tabulated_value": T[i, j]})

network = GraphStateNetwork("two_matrices", ParameterTable(), time_unit="step")
X = network.add_family(StateFamily("X", {"state": range(3)}))
network.add_conservation_law(ConservationLaw("total", {"X": 1.0}))
network.add_transition(matrix("first_matrix", T1, X))
network.add_transition(matrix("second_matrix", T2, X))

formulation = DiscreteTimeMap([["first_matrix"], ["second_matrix"]], step=1.0)
simulation = Simulation(network, formulation, MapIteration())

y0 = np.array([0.5, 0.3, 0.2])
record = simulation.run(end_time=10, initial={"X": y0}, times=np.arange(11.0))

exact = np.linalg.matrix_power((T1 @ T2).T, 10) @ y0
np.abs(record.populations("X")[-1] - exact).max()         # at round-off
record.conservation_residuals["total"].max_relative       # at round-off
```

After n steps the state is `((T1 T2)ᵀ)ⁿ y0`. The order of the substeps matters: `[["second_matrix"], ["first_matrix"]]` is a different map.

One step by hand:

```python
system = formulation.compile(network)
y = system.initial_state({"X": y0})          # the populations, then the accumulator of 'total'
system.advance(0.0, y)[:3]                   # array([0.48 , 0.252, 0.268])
T2.T @ (T1.T @ y0)                           # the same
```

| Member of `DiscreteMapSystem` | Meaning |
|---|---|
| `advance(t, y)` | one step from `t` to `t + step` |
| `initial_state(populations)` | as for the mean-field system |
| `set_parameters(table)` | replace the parameter table used by the next step (the solver's hook does this) |
| `step`, `substeps`, `normalize` | as given to the formulation |
| `full` | the mean-field system it is built on |
| `layout`, `populations(y, family)`, `accumulator_index()` | as for the mean-field system |

## Example: a step hook and normalization

```python
calls = []

def hook(n, t, y, system):
    calls.append((n, float(y[:3].sum())))    # the state at the start of step n
    return {}                                # no overrides in this example

normalized = Simulation(network, DiscreteTimeMap([["first_matrix"], ["second_matrix"]], normalize="total"),
                        MapIteration(hook))
record = normalized.run(end_time=10, initial={"X": y0}, times=np.arange(11.0))
len(calls)                                   # 10: one call per step
record.manifest["solver"]                    # {'class': 'MapIteration', 'step_hook': 'hook'}
record.manifest["solver_statistics"]         # {'steps': 10}
```

## Where it is used

The fiber bundle of the woven composite runs on `DiscreteTimeMap` and `MapIteration` in discrete strain steps (`bundle_response_by_strain_steps` in `material_models/networks/woven_carbon_composite_damage_network/model/network_declaration.py`). The march variable is the strain, and the one conversion `intact -> broken` has as kernel the conditional failure probability of a step divided by the step,

```math
K(\varepsilon)=\frac{1-\exp\!\big[u(\varepsilon)-u(\varepsilon+h)\big]}{h},\qquad u(\varepsilon)=(\varepsilon/\varepsilon_0)^m ,
```

declared `time_dependent=True` so that it follows the strain. Each step is then exact, and Daniels' law $`\sigma=E\varepsilon\exp[-(\varepsilon/\varepsilon_0)^m]`$ is reproduced to round-off. The same declaration, with the Weibull hazard as kernel, is integrated by MF–DET and sampled by PR–STOCH (see [Stochastic formulation](Stochastic-Formulation.md) and [Woven composite damage network](Woven-Composite-Damage-Network.md)).

## Read more

- Code: `aimms/engine/formulation/discrete_time_map.py`, `solvers/deterministic/map_iteration/map_iteration.py` (`MapIteration`; registry name `map_iteration`)
- Benchmark: `validation/benchmarks/discrete_markov_chain.py`
- Tests: `validation/tests/test_discrete_time_map.py`
- Wiki: [Declaring a network](Declaring-a-Network.md), [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md), [Mean-field formulation](Mean-Field-Formulation.md), [Solvers](Solvers.md), [Discrete-time maps](Discrete-Time-Maps.md), [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md)
