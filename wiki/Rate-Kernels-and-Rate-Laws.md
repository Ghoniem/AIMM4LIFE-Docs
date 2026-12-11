# Rate kernels and rate laws

The flux of a transition is a product of two factors:

```text
J = K · φ
```

- **K, the rate kernel,** is a coefficient. It may depend on the member of the family, on the parameters and on time. It does not depend on the state.
- **φ, the rate law,** is how the flux depends on the state. Mass action is the default.

They are separate objects, so a kernel can be reused under a different law, and a law under a different kernel. The theory is on [Rate laws](Rate-Laws.md). This page is the usage.

## RateKernel

```text
RateKernel(name, function, unit=None, time_dependent=False, description="", parameter=None)
function(arguments, parameters, t) -> one value per member, or a scalar for all members
```

| Argument of `function` | Contents |
|---|---|
| `arguments` | the family's `kernel_arguments`: each name mapped to an array with one value per member |
| `parameters` | the network's parameter table |
| `t` | the time |

There are three ways to make a kernel.

| Constructor | The coefficient is |
|---|---|
| `RateKernel.constant(name, parameter=None, unit=None, description="")` | one named parameter; by default the parameter with the kernel's own name |
| `RateKernel.tabulated(name, argument="tabulated_value", unit=None, description="")` | given per member in `kernel_arguments[argument]` |
| `RateKernel(name, function, ...)` | computed by `function` |

```python
import numpy as np
from aimms.engine import (ConservationLaw, GraphStateNetwork, MeanFieldRateEquations, Parameter,
                                  ParameterTable, RateKernel, RateLaw, Simulation, StateFamily, Transition,
                                  TransitionFamily)

parameters = ParameterTable([Parameter("k_out", 0.5, "s^-1"), Parameter("k_in", 3.0, "m^-3 s^-1"),
                             Parameter("period", 4.0, "s")])

constant = RateKernel.constant("k_out", unit="s^-1")                   # reads parameters["k_out"]
renamed = RateKernel.constant("loss", parameter="k_out", unit="s^-1")  # another name, the same parameter
tabulated = RateKernel.tabulated("step_probability")                   # reads kernel_arguments["tabulated_value"]
pulsed = RateKernel(
    "pulsed_inflow",
    lambda arguments, parameters, t: parameters["k_in"] * (1.0 + np.sin(2 * np.pi * t / parameters["period"])),
    unit="m^-3 s^-1", time_dependent=True)

constant.evaluate({}, parameters, 0.0, 3)      # array([0.5, 0.5, 0.5])
pulsed.evaluate({}, parameters, 1.0, 1)        # array([6.])
```

Rules:

- **A kernel is evaluated once,** when the equations are formulated, unless it is declared `time_dependent=True`. A kernel whose function uses `t` must set that flag.
- **A kernel is finite and non-negative.** `evaluate` raises `ValueError` otherwise. The sign of a change is in the stoichiometry, not in the kernel.
- **The unit is optional.** When it is given, `network.validate()` checks it against the flux of every mass-action transition that uses the kernel (see [Declaring a network](Declaring-a-Network.md)).
- **A tabulated kernel's values travel with the members.** When inadmissible members are excluded, their values are removed with them.
- **A kernel name is registered once per network.** Two transitions that share a coefficient share the kernel object.

`validation/benchmarks/discrete_markov_chain.py` uses `RateKernel.tabulated`; `validation/benchmarks/constant_kernel_coagulation.py` uses a function of two kernel arguments.

## RateLaw

```text
RateLaw(name, function, derivative=None, description="", families=(), auxiliaries=())
function(reactants, modifiers, t, parameters) -> φ for every member
```

| Argument of `function` | Contents |
|---|---|
| `reactants` | a tuple with one array per reactant: its population at every member |
| `modifiers` | the same for the modifiers |
| `t` | the time |
| `parameters` | the parameter table |

`derivative` is optional and has the same signature. It returns the partial derivatives of φ with respect to each reactant, then each modifier, in that order. When every rate law of a network has a derivative, the mean-field system has an analytic Jacobian; otherwise the Jacobian is formed by finite differences on the sparsity pattern (see [Jacobians](Jacobians.md)).

### Mass action is the default

A transition declared without `rate_law` uses `"mass_action"`: the product of the reactant populations, and 1 for an inflow. Two rate laws are registered in every network:

| Name | φ |
|---|---|
| `"mass_action"` | the product of the reactant populations; 1 for an inflow |
| `"nonnegative_mass_action"` | the same on populations clamped at zero, so a negative population produced by integration error drives no flux |

Both have analytic derivatives. Either is selected by its name: `Transition(..., rate_law="nonnegative_mass_action")`.

### A rate law of its own

```python
def saturating(reactants, modifiers, t, parameters):
    return reactants[0] / (1.0 + reactants[0])

def saturating_derivative(reactants, modifiers, t, parameters):
    return (1.0 / (1.0 + reactants[0]) ** 2,)

def build(rate_law):
    network = GraphStateNetwork("saturating_chain", parameters)
    A = network.add_family(StateFamily("A", unit="m^-3"))
    network.add_transition(Transition("inflow", [], [A], pulsed))
    network.add_transition(Transition("outflow", [A], [], constant, rate_law=rate_law))
    return network

with_derivative = build(RateLaw("saturating", saturating, saturating_derivative))
without_derivative = build(RateLaw("saturating", saturating))

MeanFieldRateEquations().compile(with_derivative).has_analytic_jacobian        # True
MeanFieldRateEquations().compile(without_derivative).has_analytic_jacobian     # False

record = Simulation(with_derivative).run(end_time=8.0, n_points=5)
record.manifest["solver_statistics"]["jacobian"]                               # 'analytic'
record = Simulation(without_derivative).run(end_time=8.0, n_points=5)
record.manifest["solver_statistics"]["jacobian"]                               # 'finite_difference'
```

Like a kernel, a rate-law name is registered once per network.

### Modifiers

A modifier is a state the rate law reads but the transition does not consume. It is listed in the transition's `modifiers` and arrives in the second argument. An inflow whose rate depends on existing populations is declared this way.

```python
network = GraphStateNetwork("catalysis", ParameterTable([Parameter("k", 2.0), Parameter("k_x", 0.3)]))
S = network.add_family(StateFamily("S"))
P = network.add_family(StateFamily("P"))
E = network.add_family(StateFamily("E"))
X = network.add_family(StateFamily("X", {"level": range(3)}))
network.add_conservation_law(ConservationLaw("substrate", {"S": 1.0, "P": 1.0}))

catalyzed = RateLaw("catalyzed",
                    lambda reactants, modifiers, t, parameters: reactants[0] * modifiers[0],
                    lambda reactants, modifiers, t, parameters: (modifiers[0], reactants[0]))
network.add_transition(Transition("conversion", [S], [P], RateKernel.constant("k"),
                                  rate_law=catalyzed, modifiers=[E]))
```

`E` is read and stays constant: no column of the stoichiometric matrix touches it.

### RateLaw(families=...)

A rate law that needs an aggregate over a whole family (a total, a maximum) names the family in `families`. Its function, and its derivative if it has one, then receive a fifth argument: a mapping from each named family to that family's populations.

```python
def crowded(reactants, modifiers, t, parameters, read):
    return reactants[0] / (1.0 + read["X"].sum(axis=-1, keepdims=True))

level = np.arange(2)
network.add_transition(TransitionFamily("climb", "conversion", [X.at(level)], [X.at(level + 1)],
                                        kernel=RateKernel.constant("k_x"),
                                        rate_law=RateLaw("crowded", crowded, families=("X",))))

system = MeanFieldRateEquations().compile(network)
y = system.initial_state({"S": 1.0, "E": 0.5, "X": [1.0, 0.0, 0.0]})
system.fluxes(0.0, y)               # array([1.  , 0.15, 0.  ])
```

Two consequences:

- The sparsity pattern of the finite-difference Jacobian includes every state of a family that is read whole.
- An analytic `derivative` gives the partials with respect to the reactants and modifiers only. The analytic Jacobian therefore treats the whole-family read as frozen; it is an approximate Newton matrix.

### RateLaw(auxiliaries=...)

A rate law reads [auxiliary variables](Auxiliary-Variables.md) by naming them in `auxiliaries`. They arrive in the same fifth argument, under their own names, as arrays whose last axis is the variable's components:

```python
scaled = RateLaw("scaled_outflow",
                 lambda reactants, modifiers, t, parameters, read: reactants[0] * read["s"][..., 0],
                 auxiliaries=("s",))
```

The Jacobian's sparsity pattern includes the auxiliary variables a rate law reads. `network.validate()` raises `KeyError` when a rate law names a family or an auxiliary variable that is not declared.

## Index state arrays with `[..., k]`

The stochastic solvers advance all trajectories of an ensemble together, as rows of one array. A rate law then receives arrays with a leading trajectory axis:

| Array | Shape in a mean-field run | Shape in an ensemble |
|---|---|---|
| each entry of `reactants` and `modifiers` | (members,) | (trajectories, members) |
| each entry of the fifth argument | (states of the family,) | (trajectories, states of the family) |

So a rate law, and the rate of an auxiliary variable, must index the **last** axis: `read["X"][..., k]`, never `read["X"][k]`. Reductions take `axis=-1`. Arithmetic on `reactants[0]` alone needs no indexing and works in both cases.

The engine checks this before every stochastic run: it evaluates two different states together and one at a time, and the results must agree. A rate law that fails raises `ValueError`.

```python
from aimms.engine import GillespieDirect, StochasticJumpProcess

def network_reading_x(function):
    network = GraphStateNetwork("indexing", ParameterTable([Parameter("k", 1.0)]))
    A = network.add_family(StateFamily("A"))
    network.add_family(StateFamily("X", {"level": range(2)}))
    network.add_transition(Transition("outflow", [A], [], RateKernel.constant("k"),
                                      rate_law=RateLaw("reads_x", function, families=("X",))))
    return network

right = lambda reactants, modifiers, t, parameters, read: reactants[0] * read["X"][..., 1:2]
wrong = lambda reactants, modifiers, t, parameters, read: reactants[0] * read["X"].ravel()[1]

times = np.linspace(0.0, 1.0, 3)
initial = {"A": 1.0, "X": [0.5, 0.5]}
formulation, solver = StochasticJumpProcess(system_size=50.0), GillespieDirect(seed=1)

ensemble = Simulation(network_reading_x(right), formulation, solver).run_ensemble(times, 20, initial)
ensemble.samples.shape              # (3, 20, 3): times, trajectories, unknowns

try:
    Simulation(network_reading_x(wrong), formulation, solver).run_ensemble(times, 20, initial)
except ValueError as error:
    print(error)
```

```text
the rate laws of ['A -> ∅'] do not evaluate stacked trajectories row by row; index the state arrays with [..., k] rather than [k]
```

In a stochastic run, a mass-action transition does not call its rate law: its propensity is the count of reactant combinations (see [Stochastic formulation](Stochastic-Formulation.md)). Every other rate law is called with the densities X/Ω.

## In the material models

| Feature | Where it is used |
|---|---|
| `RateKernel.tabulated` with `nonnegative_mass_action` | the EUROFER-97 production network (`production_network.py`) and the radiation-damage vocabulary (`transition_families.py`): every coefficient is computed by the model and handed to the engine per member |
| a time-dependent kernel | the fiber bundle of the woven composite: the Weibull hazard is a function of the strain, the march variable (`declare_fibre_bundle`) |
| `RateLaw(families=...)` | EUROFER-97 vacancy emission and helium uptake read the whole `VAC` family; the Hillert grain-growth network reads the whole `grains` family for its critical radius |
| `RateLaw(auxiliaries=...)` | the Burke–Turnbull and Zener grain-growth networks read the mean radius; the crystal-plasticity network reads the subgrain radius, and the dislocation-density networks read their auxiliary variables |
| modifiers | the dislocation-density and crystal-plasticity networks read densities that a transition does not consume |

## Read more

- Code: `network/rate_kernel.py`, `network/rate_law.py`
- Benchmarks: `constant_kernel_coagulation.py`, `discrete_markov_chain.py`, `auxiliary_variable_decay.py`
- Wiki: [Declaring a network](Declaring-a-Network.md), [Auxiliary variables](Auxiliary-Variables.md), [Mean-field formulation](Mean-Field-Formulation.md), [Stochastic formulation](Stochastic-Formulation.md), [Rate laws](Rate-Laws.md), [Jacobians](Jacobians.md)
