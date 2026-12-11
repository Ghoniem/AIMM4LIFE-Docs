# Stochastic formulation

PR–STOCH keeps the distribution of the integer counts and samples it as trajectories. `StochasticJumpProcess` compiles the **same** declared network as the [mean-field formulation](Mean-Field-Formulation.md); nothing is declared a second time. Only the formulation and the solver change.

The theory is on [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md), and the algorithms on [Stochastic simulation](Stochastic-Simulation.md). This page is the usage.

## Compile

`StochasticJumpProcess(system_size=1.0, kernel_evaluation="vectorized")`. The system size Ω converts the network's population units to counts: `X = Ω c`. It must be positive.

`kernel_evaluation` matters only when a solver asks for propensities at one time per trajectory row (the [hybrid solver](Hybrid-Execution.md), and `GillespieDirect(time_dependence="integrated")`):
- `"vectorized"`: a time-dependent kernel is called once with the row times as a column. This is trusted only after a probe shows it equal, bit for bit, to one call per row.
- `"per_row"`: one call per row.

The results are identical. On a pulsed inflow with 300 trajectories the hybrid run takes 0.21 s instead of 3.45 s.

```python
import numpy as np
from aimms.engine import (ConservationLaw, GillespieDirect, GraphStateNetwork, Parameter, ParameterTable,
                                  RateKernel, Simulation, StateFamily, StochasticJumpProcess, TauLeaping,
                                  Transition)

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

system = StochasticJumpProcess(system_size=100.0).compile(network)
system.describe()
# {'unknowns': 5, 'populations': 3, 'channels': 2, 'transitions': 2, 'system_size': 100.0,
#  'time_dependent': False, 'branching_families': []}
```

Each transition member becomes one jump **channel**. The system shares its layout, kernels and rate laws with the mean-field system it is built on (`system.mean_field`).

| Member | Contents |
|---|---|
| `system.change` | sparse matrix, channels × unknowns: the change one event makes, accumulators included |
| `system.propensities(t, X)` | the propensity of every channel at counts `X` |
| `system.initial_state(populations)` | the initial densities, as for the mean-field system |
| `system.to_counts(y)` | `round(Ω y)`, and the largest change the rounding made |
| `system.to_densities(X)` | `X / Ω` |
| `system.n_channels`, `system.n_populations` | counts |

```python
X0, rounding = system.to_counts(system.initial_state(initial))
X0                                  # array([200., 100.,   0.,   0.,   0.])
system.propensities(0.0, X0)        # array([300.,   0.])
```

**Propensities.**

- For `"mass_action"` and `"nonnegative_mass_action"`, the propensity is the count of reactant combinations: `Ω K Π (X_r − m) / Ω`, where m is the number of earlier reactants of the member that are the same state. A member `A + A` therefore has the propensity `K X (X − 1) / Ω`.
- For any other rate law, it is `Ω K φ(X / Ω)`.

## Densities and counts

The solvers work on counts and report **densities** `X / Ω`, in the units of the mean-field populations. A stochastic record therefore compares directly with a deterministic one.

| Quantity | Unit | Where |
|---|---|---|
| `initial` populations | densities | `run`, `run_ensemble`, `initial_state` |
| `ensemble.samples`, `ensemble.mean`, `ensemble.variance`, `ensemble.standard_error` | densities | the ensemble record |
| `ensemble.counts()` | counts (integers stored as floats) | the ensemble record |
| `record.populations(family)` of a single trajectory | densities | the run record |

The initial counts are `round(Ω y)`. The largest change made by the rounding is recorded in the statistics as `initial_rounding`. A negative initial population raises `ValueError`.

## Ensembles

`Simulation.run_ensemble(times, n_trajectories, initial=None, seed=None)` samples independent trajectories from the same initial state and returns an `EnsembleRecord`.

```python
exact = Simulation(network, StochasticJumpProcess(system_size=100.0), GillespieDirect(seed=1))
ensemble = exact.run_ensemble(times, n_trajectories=1000, initial=initial)

c = exact.system.layout.slice("C")
ensemble.samples.shape              # (6, 1000, 5): times, trajectories, unknowns
ensemble.mean[:, c].ravel()         # the mean density of C at each time
ensemble.variance[:, c].ravel()     # unbiased, over the trajectories
ensemble.standard_error[-1, c]      # sqrt(variance / n_trajectories)
ensemble.counts()[-1, :3, c]        # integer counts of C in three trajectories at the last time
ensemble.statistics["events"]       # the number of events sampled
```

The mean tends to the mean-field solution as Ω grows:

```python
mean_field = Simulation(network).run(end_time=5.0, initial=initial, times=times)
difference = ensemble.mean[:, c].ravel() - mean_field.populations("C").ravel()
np.abs(difference).max() < 0.01     # True for this network at Ω = 100
```

| Member of `EnsembleRecord` | Contents |
|---|---|
| `times` | the output times |
| `samples` | densities, times × trajectories × unknowns |
| `mean`, `variance`, `standard_error` | over the trajectories, times × unknowns |
| `counts()` | `round(samples · Ω)` |
| `n_trajectories`, `system_size` | as given |
| `statistics` | the method, the seed, the number of trajectories, `initial_rounding`, the solver's counters; from `run_ensemble` also the network, formulation, solver, system and provenance |

The solver's own method is `solver.ensemble(system, initial_state, times, n_trajectories, seed=None)`; `run_ensemble` calls it and adds the context to the statistics. `run_ensemble` raises `TypeError` for a solver that does not sample ensembles.

**One trajectory.** `Simulation.run` works with a stochastic solver as well. It samples one trajectory and returns an ordinary `RunRecord`:

```python
one = exact.run(end_time=5.0, initial=initial, times=times)
one.populations("C").ravel()                                       # densities of one trajectory
{name: r.max_absolute for name, r in one.conservation_residuals.items()}
# {'A_content': 0.0, 'B_content': 0.0}
```

Every event adds `w·ν` to the accumulator of each law, so the conservation residual is exactly zero along every trajectory.

## GillespieDirect

`GillespieDirect(seed=None)` samples exact paths of the jump process, vectorized over the trajectories. It has no accuracy option.

- A waiting time that would pass the next output time is discarded; the state is recorded there and a new waiting time is drawn. This is exact, and it remains exact for kernels that are constant between output times.
- Kernels that vary within an output interval are held at their value at the last event.

Statistics: `events`, `events_per_trajectory`.

## TauLeaping

`TauLeaping(tau=None, epsilon=0.03, max_tau=inf, leap="binomial", max_halvings=60, seed=None)` fires many events per step, with the propensities frozen over the leap.

| Option | Meaning |
|---|---|
| `tau` | a fixed leap, or a function `tau(t)`; takes precedence over `epsilon` |
| `epsilon` | the bound of Cao, Gillespie and Petzold: no propensity changes by more than about this fraction over a leap; in (0, 1) |
| `max_tau` | an upper limit on the leap chosen from `epsilon` |
| `leap` | `"binomial"` (the default): a channel that consumes reactants cannot overdraw them; `"poisson"`: Poisson firings for every channel |
| `max_halvings` | a leap that would make a population negative is retried with half the step, at most this many times |
| `seed` | the seed of the random generator |

A leap never passes an output time. The ensemble shares one time grid.

```python
leap = TauLeaping(epsilon=0.03, seed=2)
leaping = Simulation(network, StochasticJumpProcess(system_size=100.0), leap)
leaped = leaping.run_ensemble(times, n_trajectories=1000, initial=initial)
leaped.statistics["leaps"], leaped.statistics["halvings"], leaped.statistics["smallest_leap"]

TauLeaping(tau=0.05, leap="poisson", seed=3)        # a fixed leap with Poisson firings
```

### expected_path

Tau-leaping has two errors: the sampling error of a finite ensemble, and the bias of the leap itself. `expected_path` separates them. It runs the leap recursion with every random draw replaced by its expectation, started from `Ω y` without rounding.

```python
path = leap.expected_path(leaping.system, leaping.system.initial_state(initial), times)
path.values[:, c].ravel()           # densities of C along the expected path
```

| Compare | It measures |
|---|---|
| the ensemble mean against `expected_path` | the sampling error (and terms of order 1/Ω) |
| `expected_path` against the mean-field solution | the bias of the leap |

Judge a tau-leaping ensemble in that way, not against the mean field directly.

## Branching probabilities

A jump changes every population by an integer. A member whose product coefficients are not integers is admitted in one case only: every coefficient is in (0, 1] and they sum to 1. The coefficients are then **branching probabilities**. The member becomes one channel per product, each with the member's propensity times the coefficient, and the mean field is unchanged.

```python
branching = GraphStateNetwork("branching", ParameterTable([Parameter("k", 1.0)]))
P = branching.add_family(StateFamily("P"))
L = branching.add_family(StateFamily("L"))
R = branching.add_family(StateFamily("R"))
branching.add_transition(Transition("conversion", [P], [(L, 0.3), (R, 0.7)], RateKernel.constant("k")))

split = StochasticJumpProcess(system_size=1000.0).compile(branching)
split.n_channels, split.split_families      # 2, ['P -> L + R']
split.change.toarray()                      # [[-1, 1, 0], [-1, 0, 1]]

sampled = GillespieDirect(seed=4).ensemble(split, split.initial_state({"P": 1.0}), np.array([0.0, 20.0]), 200)
sampled.mean[-1]                            # close to [0, 0.3, 0.7]
```

Any other non-integer stoichiometry raises `ValueError` at compile time.

## Rules

- **Rate laws index state arrays with `[..., k]`.** The trajectories of an ensemble are advanced together, as rows of one array. The engine checks every rate law before every run and raises `ValueError` if one does not evaluate stacked states row by row. See [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md).
- **No auxiliary variables.** `StochasticJumpProcess.compile` raises `NotImplementedError` for a network that declares them.
- **Parameter overrides** are given as for the mean field: `Simulation(network, formulation, solver, parameters={...})`.

## Where the solvers live, and the compiled variants

`GillespieDirect` and `TauLeaping` are in the solver library, `solvers.stochastic.gillespie` and `solvers.stochastic.tau_leaping`; `aimms.engine` re-exports them. They are the executable specifications and locked references of the methods. The production solvers are C++ (`CompiledGillespieSolver`, `CompiledTauLeapingSolver`, registry names `stochastic.gillespie.compiled` and `stochastic.tau_leaping.compiled`), built through the compiled-solver bridge. They cover mass-action channels with kernels constant in time (the compiled tau-leaping also needs a numeric `tau` or the `epsilon` bound) and refuse any other system at `bind`; the Python specification solves those. The two draw from different generators, so they are compared statistically, not trajectory by trajectory. See [Stochastic simulation](Stochastic-Simulation.md) and [Solvers](Solvers.md).

## In the material models

The fiber bundle of the woven composite runs as a jump process (`bundle_strength_ensemble` in `material_models/networks/woven_carbon_composite_damage_network/model/network_declaration.py`). Declared in the Weibull exposure $`u=(\varepsilon/\varepsilon_0)^m`$, every intact fiber has hazard 1, so the process is a pure death process and `GillespieDirect` samples the order of the fiber failures exactly. The system size is the number of fibers, and an ensemble of bundles gives the distribution of the bundle strength, compared with Daniels' asymptotic mean and standard deviation. See [Woven composite damage network](Woven-Composite-Damage-Network.md).

## Exact references

Two benchmarks carry the exact distribution from the master equation, for testing a sampler:

| Benchmark | Function |
|---|---|
| `validation/benchmarks/reversible_association.py` | `master_equation(t, system_size)` |
| `validation/benchmarks/constant_kernel_coagulation.py` | `cluster_number_master_equation` |

## Read more

- Code: `aimms/engine/formulation/stochastic_jump_process.py`, `solvers/stochastic/common/event_simulation.py`, `solvers/stochastic/gillespie/gillespie_direct.py`, `solvers/stochastic/tau_leaping/tau_leaping.py`
- Benchmarks: `reversible_association.py`, `constant_kernel_coagulation.py`
- Tests: `validation/tests/test_stochastic_jump_process.py` (the Python specification), `validation/tests/solvers/stochastic/test_stochastic_compiled_solvers.py` (the C++ solvers against it)
- Paper: `docs/Papers/stochastic_dynamics/`
- Wiki: [Declaring a network](Declaring-a-Network.md), [Mean-field formulation](Mean-Field-Formulation.md), [Solvers](Solvers.md), [Stochastic simulation](Stochastic-Simulation.md), [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md), [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md)
