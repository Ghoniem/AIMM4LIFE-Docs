# Auxiliary variables

A population is changed only by transitions, through the stoichiometric matrix. Some models carry other unknowns beside their populations: a length that coarsens, an accumulated strain, a signed internal variable. Such an unknown is declared as an **auxiliary variable** with its own rate:

```text
dx/dt = rate(t, populations, auxiliaries, parameters)
```

Auxiliary variables are outside the conservation laws. No transition produces or consumes them, so the structural guarantees of the network are unchanged.

## AuxiliaryVariable

```text
AuxiliaryVariable(name, rate, size=1, unit=None, description="", initial=0.0)
```

| Argument | Meaning |
|---|---|
| `name` | unique among the network's families and auxiliary variables |
| `rate` | the callable above; it returns a scalar or an array of length `size` |
| `size` | the number of components under this name (at least 1) |
| `unit`, `description` | recorded with the variable |
| `initial` | the value a simulation starts from unless another is given; a scalar or one value per component |

The rate receives:

| Argument | Contents |
|---|---|
| `t` | the time |
| `populations` | every state family mapped to its populations |
| `auxiliaries` | every auxiliary variable mapped to its value |
| `parameters` | the parameter table |

The arrays may carry leading axes, so the rate indexes the last axis only: `populations["A"][..., 0]`.

## Declaring one

`network.add_auxiliary_variable(variable)` adds it. A rate law reads auxiliary variables by naming them in `RateLaw(auxiliaries=...)`; they arrive in the rate law's fifth argument (see [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md)).

The example is the engine's benchmark. `s` grows at a constant rate and multiplies the outflow of `A`; `x` is the time integral of `A`.

```python
import numpy as np
from aimms.engine import (AuxiliaryVariable, ConservationLaw, GraphStateNetwork, MeanFieldRateEquations,
                                  Parameter, ParameterTable, RateKernel, RateLaw, Simulation, StateFamily,
                                  Transition)

network = GraphStateNetwork("auxiliary_decay", ParameterTable([Parameter("k", 0.8, "s^-1"),
                                                               Parameter("r", 1.5, "s^-1")]))
A = network.add_family(StateFamily("A", unit="m^-3"))
network.add_conservation_law(ConservationLaw("total", {"A": 1.0}))
network.add_auxiliary_variable(AuxiliaryVariable(
    "s", lambda t, populations, auxiliaries, parameters: parameters["r"]))
network.add_auxiliary_variable(AuxiliaryVariable(
    "x", lambda t, populations, auxiliaries, parameters: populations["A"][..., 0], unit="m^-3 s"))

scaled = RateLaw("scaled_outflow",
                 lambda reactants, modifiers, t, parameters, read: reactants[0] * read["s"][..., 0],
                 auxiliaries=("s",))
network.add_transition(Transition("outflow", [A], [], RateKernel.constant("k", unit="s^-1"), rate_law=scaled))
```

A name already used by a family or by another auxiliary variable raises `ValueError`. A rate law that names an undeclared auxiliary variable raises `KeyError` when the network is validated.

## Where they sit in the state vector

MF–DET places the auxiliary variables after the conservation accumulators. The indices of the populations and of the accumulators therefore do not depend on them.

```python
system = MeanFieldRateEquations().compile(network)
print(system.layout.describe())
```

```text
StateVectorLayout: size = 4 (1 populations)
  [      0:      1] A                            state_family  length=1
  [      1:      2] accumulator:total            auxiliary     length=1
  [      2:      3] s                            auxiliary_variable length=1
  [      3:      4] x                            auxiliary_variable length=1
```

The block kind `auxiliary` is a conservation accumulator; `auxiliary_variable` is a declared auxiliary variable. `system.layout.slice("s")` is the slice of `s`.

## The Jacobian

With auxiliary variables the system has no analytic Jacobian. The integrator forms it by finite differences on the declared sparsity pattern:

```python
system.has_analytic_jacobian            # False
system.jacobian_sparsity().toarray()
# rows and columns: A, accumulator:total, s, x
# [[1, 0, 1, 0],     dA/dt depends on A and on s (the rate law reads s)
#  [1, 0, 1, 0],     the accumulator of 'total' follows the outflow
#  [1, 1, 1, 1],     an auxiliary rate may read every unknown
#  [1, 1, 1, 1]]
```

- The row of a population includes the auxiliary variables its rate laws name.
- The row of an auxiliary variable is full: its rate may read every population and every auxiliary variable.

`StiffOdeIntegration(jacobian="analytic")` raises `ValueError` for such a system; `"automatic"` (the default) and `"finite_difference"` both use the pattern. See [Jacobians](Jacobians.md).

## Initial values and results

```python
system.initial_state({"A": 2.0})                     # array([2., 0., 0., 0.]): s and x start at `initial`
system.initial_state({"A": 2.0}, {"s": 0.5})         # array([2. , 0. , 0.5, 0. ])

record = Simulation(network).run(end_time=3.0, initial={"A": 2.0}, n_points=4)
record.auxiliary("s")[:, 0]                          # array([0. , 1.5, 3. , 4.5])
record.populations("A")[:, 0]                        # 2 exp(-k r t^2 / 2), to the integration tolerance
record.conservation_residuals["total"].max_relative  # round-off

shifted = Simulation(network).run(end_time=3.0, initial={"A": 2.0}, auxiliaries={"s": 1.0}, n_points=4)
shifted.auxiliary("s")[:, 0]                         # array([1. , 2.5, 4. , 5.5])
```

| Call | Meaning |
|---|---|
| `system.initial_state(populations, auxiliaries)` | the state vector; each auxiliary variable starts at its declared `initial` unless `auxiliaries` names it |
| `Simulation.run(..., auxiliaries={...})` | starting values that differ from the declared ones |
| `record.auxiliary(name)` | the values, times × components; raises `KeyError` when `name` is not an auxiliary variable |
| `system.auxiliary(y, name)` | the same from a state vector or a trajectory |

Naming an unknown auxiliary variable in `auxiliaries` raises `KeyError`.

## Formulations that refuse them

Only the plain MF–DET system carries auxiliary variables. The others raise `NotImplementedError` when they compile a network that has them:

| Formulation | Auxiliary variables |
|---|---|
| `MeanFieldRateEquations()` | carried |
| `MeanFieldRateEquations(reductions=...)` | refused |
| `StochasticJumpProcess` | refused |
| `DiscreteTimeMap` | refused |
| `ReactionDiffusionEquations` | refused |

```python
from aimms.engine import StochasticJumpProcess

try:
    StochasticJumpProcess(system_size=10.0).compile(network)
except NotImplementedError as error:
    print(error)            # PR-STOCH does not carry auxiliary variables (['s', 'x'])
```

## Where they are used

| Material model | Auxiliary variables | Declaration |
|---|---|---|
| [Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md) | subgrain radius, creep strain; in the viscoplastic network also the viscoplastic and accumulated strains and the backstress, beside the dislocation populations | `material_models/microstructure/mean_field_dislocation_density/model/network_declaration.py` |
| [Crystal plasticity](Crystal-Plasticity.md) | the accumulated shear (or strain), and in one network the subgrain radius and a five-component deviatoric backstress | `material_models/continua/polycrystal_plasticity/model/network_declaration.py` |
| [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md) | the mean grain radius of the Burke–Turnbull and Zener networks | `material_models/networks/polycrystal_boundary_network_vertex_dynamics/model/mean_field_grain_growth.py` |
| [Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md) | `physical_auxiliaries`: the native mixed-unit physical variables and energy integrals, read by its rate laws | `material_models/transport/z_pinch_heat_flux_model/model/network_declaration.py` |

## Read more

- Code: `network/auxiliary_variable.py`, `formulation/mean_field_rate_equations.py`
- Benchmark: `validation/benchmarks/auxiliary_variable_decay.py`, with its exact solution
- Tests: `validation/tests/test_auxiliary_variables.py`
- Wiki: [Declaring a network](Declaring-a-Network.md), [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md), [Mean-field formulation](Mean-Field-Formulation.md), [Jacobians](Jacobians.md), [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md)
