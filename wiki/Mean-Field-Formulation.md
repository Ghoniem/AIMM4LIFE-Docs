# Mean-field formulation

MF–DET keeps the mean population of every state and neglects correlations. The engine assembles the rate equations of a declared network as

```text
dy/dt = S @ J(y, t),        J = K · φ
```

with S the stoichiometric matrix and J the flux of every transition member. The derivation is on [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md). This page is the usage.

## Compile

`MeanFieldRateEquations().compile(network, parameters=None)` validates the network and returns a `MeanFieldSystem`: the equations of that network with one parameter table, ready for a solver.

```python
import numpy as np
from aimms.engine import (ConservationLaw, GraphStateNetwork, MeanFieldRateEquations, Parameter,
                                  ParameterTable, RateKernel, Simulation, StateFamily, StiffOdeIntegration,
                                  Transition)

network = GraphStateNetwork("chain", ParameterTable([Parameter("k_in", 3.0, "m^-3 s^-1"),
                                                     Parameter("k_1", 2.0, "s^-1"),
                                                     Parameter("k_out", 0.5, "s^-1")]))
A = network.add_family(StateFamily("A", unit="m^-3"))
B = network.add_family(StateFamily("B", unit="m^-3"))
network.add_conservation_law(ConservationLaw("total", {"A": 1.0, "B": 1.0}))
network.add_transition(Transition("inflow", [], [A], RateKernel.constant("k_in", unit="m^-3 s^-1")))
network.add_transition(Transition("conversion", [A], [B], RateKernel.constant("k_1", unit="s^-1")))
network.add_transition(Transition("outflow", [B], [], RateKernel.constant("k_out", unit="s^-1")))

system = MeanFieldRateEquations().compile(network)
system.describe()
# {'unknowns': 3, 'populations': 2, 'auxiliary_variables': [], 'transitions': 3,
#  'stoichiometry_nonzeros': 6, 'analytic_jacobian': True}
```

| Option of `MeanFieldRateEquations` | Default | Meaning |
|---|---|---|
| `conservation_accumulators` | `True` | add one accumulator per conservation law |
| `reductions` | none | bin-moment reductions of a family's index axis, by family name (`formulation/state_reduction/`) |

The second argument of `compile` overrides parameter values for this system only: `compile(network, {"k_1": 4.0})`. The network's own table is unchanged, and the system's table records the names in `overridden`.

## The layout of the state vector

The populations come first, family by family, in the order the families were declared. The accumulators follow, then the [auxiliary variables](Auxiliary-Variables.md).

```python
print(system.layout.describe())
system.layout.slice("B")            # slice(1, 2, None)
system.accumulator_index()          # {'total': 2}
```

```text
StateVectorLayout: size = 3 (2 populations)
  [      0:      1] A                            state_family  length=1
  [      1:      2] B                            state_family  length=1
  [      2:      3] accumulator:total            auxiliary     length=1
```

| Member | Returns |
|---|---|
| `system.layout.slice(name)` | the slice of a family, of `"accumulator:<law>"`, or of an auxiliary variable |
| `system.layout.block(name)` | the block: `start`, `stop`, `length`, `kind` |
| `system.layout.state_size` | the number of populations; they are the leading entries |
| `system.layout.size`, `system.size` | the number of unknowns |
| `system.populations(y, family)` | one family's populations from a state vector or a trajectory |

Inside a family, the states are in the family's position order (row-major over its axes; see [Declaring a network](Declaring-a-Network.md)).

## The stoichiometric matrix and the accumulators

`system.stoichiometry` is a sparse matrix with one row per unknown and one column per transition member. A column holds −1 for each reactant and the coefficient for each product. Inflows and outflows are columns like every other kind.

```python
system.transition_family_names      # ['∅ -> A', 'A -> B', 'B -> ∅']
system.stoichiometry.toarray()
# [[ 1., -1.,  0.],      A
#  [ 0.,  1., -1.],      B
#  [ 1.,  0., -1.]]      accumulator:total
```

Each conservation law adds one unknown, its **accumulator**, and one row of S. The row holds the weighted change `w·ν` of each member. It is exactly zero in the columns of conversions and interactions, because those were checked when the transitions were added. The accumulator therefore integrates the net inflow minus outflow of the conserved quantity.

## The right-hand side

```python
y = system.initial_state({"A": 1.0, "B": 4.0})      # array([1., 4., 0.]); accumulators start at zero
system.kernel_values(0.0)                           # array([3. , 2. , 0.5])   K of every member
system.fluxes(0.0, y)                               # array([3., 2., 2.])      J of every member
system.rhs(0.0, y)                                  # array([1., 0., 1.])      S @ J
system.jacobian(0.0, y).toarray()                   # S @ dJ/dy
```

| Method | Returns |
|---|---|
| `system.initial_state(populations, auxiliaries)` | the state vector; for each family a scalar, an array of the family's size, or a callable of the axis values; every population not named is zero |
| `system.rhs(t, y)` | `dy/dt` |
| `system.fluxes(t, y)` | J, in the column order of S |
| `system.fluxes_of(names, t, y)` | J of the named transition families only, zero elsewhere |
| `system.kernel_values(t)` | K, in the column order of S |
| `system.jacobian(t, y)` | the analytic Jacobian; available when `system.has_analytic_jacobian` |
| `system.jacobian_sparsity()` | the sparsity pattern, for a finite-difference Jacobian |

A kernel that is not time dependent is evaluated once, at compile time. The analytic Jacobian needs a derivative from every rate law and no auxiliary variables; see [Jacobians](Jacobians.md).

## Simulation

`Simulation(network, formulation=None, solver=None, parameters=None)` binds a network to a formulation and a solver. The defaults are `MeanFieldRateEquations()` and `StiffOdeIntegration()`.

```python
simulation = Simulation(network)
record = simulation.run(end_time=10.0, initial={"A": 1.0}, n_points=6)

record.times                        # array([ 0.,  2.,  4.,  6.,  8., 10.])
record.populations("A")[-1]         # array([1.5])    the steady value k_in / k_1
record.manifest["solver_statistics"]
# {'rhs_evaluations': ..., 'jacobian_evaluations': ..., 'lu_decompositions': ..., 'jacobian': 'analytic'}
```

| Argument of `run` | Default | Meaning |
|---|---|---|
| `end_time` | required | the last time |
| `initial` | none | family populations, as for `initial_state` |
| `start_time` | 0.0 | the first time |
| `times` | none | the output times; overrides `n_points` and `spacing` |
| `n_points` | 101 | the number of output times |
| `spacing` | `"linear"` | or `"logarithmic"`, which also includes `start_time` |
| `auxiliaries` | none | starting values of auxiliary variables |

Another solver setting or another parameter value changes one argument:

```python
tight = Simulation(network, MeanFieldRateEquations(),
                   StiffOdeIntegration(rtol=1e-10, atol=1e-14, jacobian="finite_difference"),
                   parameters={"k_out": 1.0})
record_tight = tight.run(end_time=10.0, initial={"A": 1.0}, n_points=4, spacing="logarithmic")
record_tight.manifest["parameters_overridden"]      # ['k_out']
```

`simulation.system` is the compiled system. `StiffOdeIntegration` lives in the solver library, `solvers.deterministic.ode.bdf`; `aimms.engine` re-exports it, so both imports give the same class. Model code never imports it from the alias shim `aimms.engine.solver.stiff_ode_integration`, which is kept only for engine synchronization with ENNDS. Its options are on [Solvers](Solvers.md) and [Stiff integration](Stiff-Integration.md).

`Simulation.run` returns a `RunRecord` in memory and writes nothing. A run that is stored goes to the user's projects folder with its provenance (see [Observation and provenance](Observation-and-Provenance.md)).

## Conservation residuals

For each law with weights w and accumulator A_w, the residual is

```text
r(t) = w·c(t) − w·c(0) − (A_w(t) − A_w(0))
```

It is a linear combination of unknowns whose time derivative is identically zero in a correct assembly, so it stays at round-off. A residual that is not at round-off exposes an assembly or integration error.

```python
residual = record.conservation_residuals["total"]
residual.max_relative               # of the order of 1e-16
residual.total[-1]                  # w·c at the last time
residual.accumulated[-1]            # what inflow and outflow added in net
```

| Member of `ConservationResidual` | Contents |
|---|---|
| `total` | w·c(t) |
| `accumulated` | A_w(t) − A_w(0) |
| `residual` | r(t) |
| `max_absolute`, `max_relative` | the largest \|r\|, and the same divided by the larger of max \|w·c\| and max \|A_w\| |

With `conservation_accumulators=False` there are no accumulator rows, and `record.conservation_residuals` is empty.

Any change to a rate kernel or to stoichiometry ships with the conservation residual it produces.

## In the material models

MF–DET is the formulation of the EUROFER-97 production network, whose right-hand side is held to the C++ `rhs_case2` at round-off; of the dislocation-density and crystal-plasticity networks; of the mean-field grain-growth networks (Burke–Turnbull, Hillert, Zener); and of the woven composite's fiber bundle, integrated in strain (`bundle_response_by_rate_equations`), and its heat-conduction network, whose steady state is the zero of the same rate equations. The production runs of EUROFER-97 use the compiled CVODE solver (`solvers/deterministic/ode/cvode/`); the engine's equations are its executable specification. See [EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md) and [Compiled kernels](Compiled-Kernels.md).

## Read more

- Code: `formulation/mean_field_rate_equations.py`, `formulation/state_vector_layout.py`, `simulation.py`, `observation/conservation_residuals.py`
- Benchmarks: `linear_chain.py`, `reversible_association.py`, `constant_kernel_coagulation.py`
- Tests: `validation/tests/test_mean_field_rate_equations.py`, `validation/tests/test_benchmarks.py`
- Wiki: [Declaring a network](Declaring-a-Network.md), [Solvers](Solvers.md), [Observation and provenance](Observation-and-Provenance.md), [Conservation laws](Conservation-Laws.md), [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md), [Stiff integration](Stiff-Integration.md), [Jacobians](Jacobians.md), [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md)
