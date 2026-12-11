# Quick start

Two starting points: run an existing material model from a model document, or declare a network on the engine and run it.

## Run a material model

After [Installation](Installation.md):

```bash
aimms new-project first --from continua/polycrystal_plasticity/examples/smoke.aimms
aimms run ~/AIMMS_projects/first/first.aimms
```

The first command makes the project `~/AIMMS_projects/first/` (or under `AIMMS_PROJECTS`) from the model's example document; the second checks it, builds the model's C++ kernel if needed, runs the study and prints the run directory. The same from Python:

```python
from aimms.builder import load
from aimms.platform.user_projects import projects_root

m = load(projects_root() / "first" / "first.aimms")
m.check()
runs = m.run()
```

[Running a simulation](Running-a-Simulation.md) shows the document, the Python API and the driver run; [Model builder](Model-Builder.md) has the rest.

## Declare a network and run it

```python
from aimms.engine import (ConservationLaw, GraphStateNetwork, Parameter, ParameterTable,
                                  RateKernel, Simulation, StateFamily, Transition)

network = GraphStateNetwork("chain", ParameterTable([Parameter("k_in", 3.0, "m^-3 s^-1"),
                                                     Parameter("k_1", 2.0, "s^-1"),
                                                     Parameter("k_out", 0.5, "s^-1")]))
A = network.add_family(StateFamily("A", unit="m^-3"))
B = network.add_family(StateFamily("B", unit="m^-3"))
network.add_conservation_law(ConservationLaw("total", {"A": 1.0, "B": 1.0}))
network.add_transition(Transition("inflow", [], [A], RateKernel.constant("k_in", unit="m^-3 s^-1")))
network.add_transition(Transition("conversion", [A], [B], RateKernel.constant("k_1", unit="s^-1")))
network.add_transition(Transition("outflow", [B], [], RateKernel.constant("k_out", unit="s^-1")))

record = Simulation(network).run(end_time=10.0)
record.conservation_residuals      # {"total": ConservationResidual(max_relative≈1e-15)}
record.save()                      # runs/<UTC time>_chain/ under the current directory
```

Declare the families first, then the conservation laws, then the transitions. Each transition is checked as it is added: every state it names must exist, and every conversion and interaction must conserve every law.

`Simulation(network)` uses the mean-field formulation and the stiff BDF integrator by default. The solver classes are imported from `aimms.engine` under their ENNDS names; since 0.3.0 they live in `solvers/` (see [Solvers](Solvers.md)).

## A transition along a whole axis

A transition that applies to many states is declared once, with index arrays:

```python
X = network.add_family(StateFamily("X", {"size": range(1, 201)}, unit="m^-3"))
i, j = ...                                    # all pairs i <= j
network.add_transition(TransitionFamily("coalescence", "interaction",
                                        reactants=[X.at(i), X.at(j)], products=[X.at(i + j)],
                                        kernel=kernel, kernel_arguments={"i": i, "j": j}),
                       inadmissible="exclude")  # pairs with i + j > 200 have no product state
```

`validation/benchmarks/constant_kernel_coagulation.py` is the complete example.

## The same network as a stochastic process

Only the formulation and the solver change:

```python
import numpy as np
from aimms.engine import GillespieDirect, Simulation, StochasticJumpProcess, TauLeaping

stochastic = Simulation(network, StochasticJumpProcess(system_size=100.0), GillespieDirect(seed=1))
ensemble = stochastic.run_ensemble(np.linspace(0.0, 10.0, 11), n_trajectories=1000)
ensemble.mean, ensemble.variance   # densities X/Ω
ensemble.counts()                  # integer counts X, one row per trajectory

TauLeaping(epsilon=0.03, seed=2)   # or a fixed leap, tau=0.05
```

The Python Gillespie and tau-leaping solvers are the executable specifications; the C++ production versions are registered as `stochastic.gillespie.compiled` and `stochastic.tau_leaping.compiled` in `solvers/registry.py`.

## A rate that is not mass action

The rate kernel is a coefficient; the rate law is how the flux depends on the state. Mass action is the default. Any other dependence is a `RateLaw`. In the chain above, declare the outflow this way instead:

```python
from aimms.engine import RateLaw

saturating = RateLaw("saturating", lambda reactants, modifiers, t, parameters: reactants[0] / (1.0 + reactants[0]))
network.add_transition(Transition("outflow", [B], [], RateKernel.constant("k_out", unit="s^-1"),
                                  rate_law=saturating, name="saturating_loss"))
```

A kernel name is registered once per network: two transitions that share a coefficient share the kernel object. A rate law may also read states it does not consume (`modifiers`), whole families (`RateLaw(families=...)`) and auxiliary variables (`RateLaw(auxiliaries=...)`).

## Unknowns that are not populations

A length that coarsens, a strain, a signed internal variable: declare it as an auxiliary variable with its own rate.

```python
from aimms.engine import AuxiliaryVariable

network.add_auxiliary_variable(AuxiliaryVariable(
    "strain", lambda t, populations, auxiliaries, parameters: 1e-3 * populations["A"][..., 0], initial=0.0))
record = Simulation(network).run(end_time=10.0)
record.auxiliary("strain")
```

`validation/benchmarks/auxiliary_variable_decay.py` is the benchmark.

## What a run records

`Simulation.run` returns a `RunRecord`. `record.save()` writes `runs/<UTC time>_<network>/` with the trajectory (`trajectory.npz`) and a manifest (`manifest.json`): the network, the formulation, the solver settings, every parameter and override, the solver statistics, the conservation residuals, and the provenance (time, engine version, git commit, library versions). `RunRecord.load` reads it back. Pass `root=` to save elsewhere, for example under your projects folder. See [Observation and provenance](Observation-and-Provenance.md).

Next: [Running a simulation](Running-a-Simulation.md), [Declaring a network](Declaring-a-Network.md).
