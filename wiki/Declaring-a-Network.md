# Declaring a network

A model is declared once, as a `GraphStateNetwork`. The declaration says what the states are, which transitions connect them, which coefficient each transition has, and which weighted sums are conserved. It does not say how the equations are solved: that is chosen afterward (see [Mean-field formulation](Mean-Field-Formulation.md), [Stochastic formulation](Stochastic-Formulation.md), [Discrete-time formulation](Discrete-Time-Formulation.md) and [Spatial formulation](Spatial-Formulation.md)).

The theory is on [The state-transition network](The-State-Transition-Network.md) and [Conservation laws](Conservation-Laws.md). This page is the usage.

## The objects

| Object | Role |
|---|---|
| `Parameter`, `ParameterTable` | named values, each with a unit, a symbol, a description and a source |
| `StateFamily` | states that share index axes; a family with no axes is one state |
| `Transition`, `TransitionFamily` | one transition, or one transition applied to many members with index arrays |
| `RateKernel`, `RateLaw` | the coefficient of a transition, and how its flux depends on the state (see [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md)) |
| `ConservationLaw` | a named weight for every state |
| `AuxiliaryVariable` | an unknown that is not a population (see [Auxiliary variables](Auxiliary-Variables.md)) |
| `GraphStateNetwork` | holds all of the above and checks them |

All are imported from `aimms.engine` (`graph_state_dynamics`, its name in ENNDS, has no shim in AIMMS since 2.0.96).

## The order of a declaration

1. State families.
2. Conservation laws.
3. Transitions.

The network enforces the first step: `add_family` raises once a transition exists. The second step matters because each transition is checked against the conservation laws that exist when it is added. A law added after a transition that violates it is rejected.

## A small network

```python
import numpy as np
from aimms.engine import (ConservationLaw, GraphStateNetwork, Parameter, ParameterTable,
                                  RateKernel, StateFamily, Transition, TransitionFamily)

parameters = ParameterTable([Parameter("k_in", 3.0, "m^-3 s^-1", description="inflow rate"),
                             Parameter("k_1", 2.0, "s^-1"),
                             Parameter("k_out", 0.5, "s^-1")])

network = GraphStateNetwork("chain", parameters, time_unit="s")
A = network.add_family(StateFamily("A", unit="m^-3"))
B = network.add_family(StateFamily("B", unit="m^-3"))
network.add_conservation_law(ConservationLaw("total", {"A": 1.0, "B": 1.0}))
network.add_transition(Transition("inflow", [], [A], RateKernel.constant("k_in", unit="m^-3 s^-1")))
network.add_transition(Transition("conversion", [A], [B], RateKernel.constant("k_1", unit="s^-1")))
network.add_transition(Transition("outflow", [B], [], RateKernel.constant("k_out", unit="s^-1")))
network.validate()
print(network.summary())
```

```text
GraphStateNetwork 'chain': 2 states in 2 families, 3 transitions in 3 families
  transitions by kind: inflow=1, conversion=1, outflow=1
  kernels: 3; rate laws: ['mass_action', 'nonnegative_mass_action']; conservation laws: ['total']
```

## ParameterTable

A `Parameter` has a `name`, a `value`, and optionally a `unit` (default `"1"`), a `symbol`, a `description` and a `source`. A `ParameterTable` is a read-only mapping from name to value that keeps the full record.

```python
parameters["k_1"]                              # 2.0
parameters.parameter("k_in").description       # 'inflow rate'
changed = parameters.with_overrides(k_1=4.0)   # a new table; the original is unchanged
sorted(changed.overridden)                     # ['k_1']
```

| Method | Returns |
|---|---|
| `table[name]` | the value |
| `table.parameter(name)` | the `Parameter` record |
| `table.unit(name)` | the unit |
| `table.with_parameters(*parameters)` | a new table with parameters added |
| `table.with_overrides(mapping, **values)` | a new table with values replaced; `overridden` records which |
| `table.to_list()`, `ParameterTable.from_list(rows)` | the records as dictionaries, and back |

Overriding a name that was not declared raises `KeyError`. Declaring a name twice raises `ValueError`.

**Units.** A unit is a product of symbols with integer powers, such as `"m^-3 s^-1"` or `"1/s"`. Symbols are compared, never converted: `m^-3` and `cm^-3` are different units. A network therefore uses one consistent system.

## StateFamily and its axes

`StateFamily(name, axes=None, unit="1", description="", metadata=None)`.

- Without axes, the family is one state.
- With axes, it holds one state for every combination of the axis values. The values of an axis are integers and strictly increasing. They need not be contiguous.
- The states are ordered row-major over the axes. That order is the family's position order, and it is the order of the family's block in the state vector.

```python
X = StateFamily("X", {"size": range(1, 6)}, unit="m^-3")
X.size, X.shape, X.axis_names        # 5, (5,), ('size',)
X.lookup([1, 5, 6])                  # array([ 0,  4, -1]): there is no state at size 6
X[3]                                 # State('X', (3,)), printed as X[3]

G = StateFamily("G", {"size": range(1, 4), "level": [0, 1]})
G.size                               # 6
G.lookup(size=[1, 3], level=[1, 0])  # array([1, 4])
```

| Method | Returns |
|---|---|
| `family.at(*indices, coefficient=1.0, **named)` | a reference to states, one per transition member (below) |
| `family[index]` | one `State`; raises `KeyError` when it does not exist |
| `family.lookup(...)` | positions, with `-1` where no state exists |
| `family.positions(...)` | positions; raises `KeyError` where no state exists |
| `family.index_values()` | for each axis, its value at every position |
| `family.index_of(positions)` | the axis values at the given positions |
| `family.states()` | an iterator over the states |

Axis indices are given either by position or by name, not both.

## Transition and TransitionFamily

Every transition is a `TransitionFamily`. A `Transition` is the case of one member.

```text
TransitionFamily(name, kind, reactants=(), products=(), kernel=None, rate_law="mass_action",
                 modifiers=(), kernel_arguments=None, metadata=None)
Transition(kind, reactants=(), products=(), kernel=None, rate_law="mass_action",
           name=None, modifiers=(), metadata=None)
```

A `Transition` without a name is named after its form, for example `'A -> B'`.

### The four kinds

| Kind | Form | Reactants | Products |
|---|---|---|---|
| `"inflow"` | ∅ → products | 0 | at least 1 |
| `"conversion"` | v → products | 1 | at least 1 |
| `"interaction"` | v + w → products | 2 | any number |
| `"outflow"` | v → ∅ | 1 | 0 |

A reactant is consumed once. A reactant that is consumed twice is listed twice. Reactants and modifiers carry no coefficient. A product carries a positive stoichiometric coefficient, 1 by default.

### What can name a state

| Item | Meaning |
|---|---|
| a family with no axes, or its name as a string | its one state |
| `family[index]` | one state |
| `family.at(index arrays)` | one state per member |
| `(item, coefficient)` or `family.at(..., coefficient=c)` | a product with a coefficient; `c` is a scalar or one value per member |

### Index arrays

A family of transitions is declared with one index array per axis. Each array has one entry per member, or one entry that applies to all members.

```python
ladder = GraphStateNetwork("ladder", ParameterTable([Parameter("beta", 1.0, "m^3 s^-1")]))
X = ladder.add_family(StateFamily("X", {"size": range(1, 6)}, unit="m^-3"))
ladder.add_conservation_law(ConservationLaw("content", {"X": lambda size: size}))

n = np.arange(1, 6)
growth = TransitionFamily(
    "growth", "interaction",
    reactants=[X.at(n), X.at(1)], products=[X.at(n + 1)],
    kernel=RateKernel("growth_kernel",
                      lambda arguments, parameters, t: parameters["beta"] * arguments["n"] ** (1 / 3),
                      unit="m^3 s^-1"),
    kernel_arguments={"n": n})
growth.size                          # 5 members
```

The member with `n = 1` is `X[1] + X[1] → X[2]`: the same state listed twice.

### kernel_arguments

`kernel_arguments` maps names to arrays with one value per member (or one value for all). The kernel's function receives them as its first argument, and returns the coefficient of every member. In the example the kernel reads `arguments["n"]`. When members are excluded (next section), their entries are removed from the arguments as well, so the two stay aligned.

### inadmissible="exclude"

The member with `n = 5` needs the product `X[6]`, which does not exist.

```python
from aimms.engine.network import InadmissibleTransitionError

try:
    ladder.add_transition(growth)                         # inadmissible="raise" is the default
except InadmissibleTransitionError as error:
    print(error)

resolved = ladder.add_transition(growth, inadmissible="exclude")
resolved.size, resolved.excluded                          # 4 members kept, 1 dropped
print(ladder.summary())
```

```text
transition 'growth': 1 member(s) reference states that do not exist
GraphStateNetwork 'ladder': 5 states in 1 families, 4 transitions in 1 families
  transitions by kind: interaction=4
  kernels: 1; rate laws: ['mass_action', 'nonnegative_mass_action']; conservation laws: ['content']
  inadmissible members excluded: {'growth': 1}
```

Use `"exclude"` for an axis that is truncated on purpose. The number of dropped members is recorded on the resolved family (`excluded`) and printed by `summary()`. Members that violate a conservation law are dropped in the same way, so check the count.

## ConservationLaw

`ConservationLaw(name, weights, unit=None, description="")`. `weights` maps a family name to one of:

- a scalar, the weight of every state of the family;
- an array with one weight per state;
- a callable that takes the family's axis values as keyword arrays, such as `lambda size: size`.

A family that is not named has weight zero. A law that names an undeclared family raises `KeyError`.

A law holds structurally when every conversion and every interaction leaves the weighted sum unchanged. Inflows and outflows are allowed to change it; the [mean-field formulation](Mean-Field-Formulation.md) accumulates what they add and remove, so the balance can be checked at every output time.

## The checks made when a transition is added

**When the `Transition` or `TransitionFamily` is constructed:**

| Check | Error |
|---|---|
| the kind is one of the four | `ValueError` |
| a kernel is given | `ValueError` |
| the number of reactants matches the kind; an outflow has no products; an inflow or a conversion has at least one | `ValueError` |
| reactants and modifiers carry no coefficient; product coefficients are positive | `ValueError` |
| index arrays and kernel arguments have the same length, or length 1 | `ValueError` |

**When it is added with `network.add_transition`:**

| Check | Error |
|---|---|
| the transition name is new | `ValueError` |
| a kernel object with the same name as a registered one is the same object | `ValueError` |
| a rate-law object with the same name as a registered one is the same object | `ValueError` |
| every family it names is declared | `KeyError` |
| every member names states that exist | `InadmissibleTransitionError`, or the member is excluded |
| every conversion and interaction member conserves every declared law (relative tolerance 1e-12) | `InadmissibleTransitionError`, or the member is excluded |
| at least one member remains | `InadmissibleTransitionError` |

```python
try:
    ladder.add_transition(Transition("conversion", [X[1]], [X[2]], RateKernel.constant("beta"), name="bad"))
except InadmissibleTransitionError as error:
    print(error)            # transition 'bad': 1 member(s) violate 'content'
```

A conversion of one `X[2]` into two `X[1]` conserves the content:

```python
split = Transition("conversion", [X[2]], [(X[1], 2.0)], RateKernel.constant("split_rate", "beta"), name="split")
ladder.add_transition(split)
```

**When the network is validated** (`network.validate()`, which every formulation calls before it compiles):

- the network has at least one state;
- every transition's kernel and rate law are registered;
- every family and auxiliary variable a rate law reads is declared;
- every reference is inside its family, and every conservation law holds;
- every constant kernel reads a declared parameter;
- units agree (`check_units`): for a mass-action transition whose kernel declares a unit, the flux `K · Π c_reactant` must have the unit of population per time of every family the transition changes. A mismatch raises `DimensionError`.

## Kernel names are registered once

A kernel is registered in the network's library under its name when its transition is added. Two transitions that share a coefficient share the kernel object:

```python
shared = RateKernel.constant("shared_rate", "beta")
# Transition(..., kernel=shared) in one transition and again in another: allowed.
```

A second, different kernel object with a registered name is refused:

```python
try:
    ladder.add_transition(Transition("outflow", [X[1]], [],
                                     RateKernel("growth_kernel", lambda arguments, parameters, t: 1.0),
                                     name="loss"))
except ValueError as error:
    print(error)            # a different kernel named 'growth_kernel' is already registered
```

A transition may also name a kernel by its string name, once the kernel is in the library (`network.add_kernel(kernel)`). The same rule holds for rate laws (`network.add_rate_law`).

## Inspecting a network

| Member | Contents |
|---|---|
| `network.families`, `network.transitions`, `network.kernels`, `network.rate_laws`, `network.conservation_laws`, `network.auxiliary_variables`, `network.observables` | dictionaries by name |
| `network.n_states`, `network.n_transitions` | counts over all families |
| `network.states()` | an iterator over every state |
| `network.summary()` | the text shown above |
| `network.validate()` | checks the whole declaration and returns the network |

`network.transitions[name]` is the resolved family: positions instead of indices, with inadmissible members already removed.

## Declarations in the material models

Each material model that runs on the engine keeps its declaration in its own `model/` folder:

| Model | Declaration |
|---|---|
| EUROFER-97 cluster dynamics | `material_models/microstructure/mean_field_cluster_dynamics/eurofer97/model/production_network.py` (size ladders, tabulated kernels, products beyond the grid kept in their own families, a weighted conservation law) |
| radiation-damage vocabulary | `material_models/classes/radiation_damage/vocabulary/transition_families.py` (a reaction admissibility graph declared as transition families, with `inadmissible="exclude"` at the top of each size axis) |
| dislocation-density viscoplasticity | `material_models/microstructure/mean_field_dislocation_density/model/network_declaration.py` |
| crystal plasticity | `material_models/continua/polycrystal_plasticity/model/network_declaration.py` |
| mean-field grain growth | `material_models/networks/polycrystal_boundary_network_vertex_dynamics/model/mean_field_grain_growth.py` |
| crack networks | `material_models/networks/brittle_fracture/model/network_declaration.py` |
| woven composite (fiber bundle, heat conduction) | `material_models/networks/woven_carbon_composite_damage_network/model/network_declaration.py` |
| Z-pinch heat flux | `material_models/transport/z_pinch_heat_flux_model/model/network_declaration.py` |

To add one, see [Adding a material model](Adding-a-Material-Model.md).

## Read more

- Code: `network/graph_state_network.py`, `network/state.py`, `network/transition.py`, `network/conservation_law.py`, `network/parameter_table.py`, `network/units.py`
- Benchmark: `validation/benchmarks/constant_kernel_coagulation.py` (one family of transitions over all pairs of an axis, with exclusion and a weighted law)
- Tests: `validation/tests/test_network_declaration.py`
- Wiki: [Quick start](Quick-Start.md), [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md), [Auxiliary variables](Auxiliary-Variables.md), [The state-transition network](The-State-Transition-Network.md), [Conservation laws](Conservation-Laws.md), [Glossary](Glossary.md)
