# Model optimizer

A material model has parameters that are not exactly known. `model_optimizer/` varies them to bring the model
nearest the experimental data, says how sure of them the data allows us to be, and records what was assumed
along the way.

**Status (0.5.27):** the first step. The contract, the declarations, the objective, the screening, the method
advisor, the staged session and the record are in place and tested; samplers, the surrogate path and the model
adapters are not written yet. The plan is
`docs/development_plans/model_optimizer/PLAN.md`.

## It imports no model

The optimizer sits beside [solvers](Solvers.md) and [geometry](Geometry.md) as a field-neutral module. It reaches a
model through four functions and nothing else, so a model is calibratable whether it integrates ordinary
differential equations, marches a dislocation network, flips a lattice or solves a finite-element problem:

| The contract | What the model answers |
|---|---|
| `parameters()` | the declared set: name, unit, bounds, transform, prior |
| `observables()` | what it can be scored on, and the kind of each |
| `run(values, case)` | one case at those values |
| `observe(result, name, control)` | the observation operator: the run reduced to something comparable with data |
| `character()` | the cost of a run, whether it is deterministic and smooth |

What differs between models is the shape of the answer and the cost of getting it, not the equations. Cost
decides the method, a stochastic model carries its seed scatter into the likelihood, a model that is not
smooth in its parameters rules out derivatives, and a refused run is missing rather than a bad fit.

## A session of stages, each one approved

```
declare  ->  screen  ->  recommend a method  ->  run  ->  record
            (prune to k)   (user approves)             (model card)
```

Nothing is automatic that changes the meaning of a result.

**Declare.** The model declares its parameters; the user declares what the data is worth. The experimental
database carries no error bars, so the uncertainty is an assumption, stated as a fraction of the value
(20 % on a loop size), a number of decades (one order of magnitude on a density), an absolute width, or a
nuisance parameter to be inferred. It is part of every record: a calibration made with one order of magnitude
on the density is not the same result as one made with a factor of two.

**Screen.** Morris elementary effects rank every parameter, Sobol indices refine the survivors, and a
correlation screen finds the pairs the data cannot separate. The user gives a target count and the optimizer
proposes a set, automatically, manually, or — the default — as a ranked proposal to edit and approve. It may
return **fewer** than asked: carrying a parameter only to reach a count manufactures precision the data does
not support.

**Recommend.** The cost of a run is **measured**, not assumed, and a method is proposed with its reasons, its
number of runs and its wall time, and the alternatives with theirs. The user approves or overrides, and the
decision is recorded.

**Record.** The result, the diagnostics, the data, every decision the user took, and the model's commit. A
later change of a kernel or a constant then invalidates the calibration loudly rather than silently.

## What is assumed is always visible

- a prior that rests on no citation is declared as such, and named in every record;
- the parameters held fixed, and the value each is held at, are stated;
- a run that is refused — a march that did not converge, a packing that jammed, a guard that said no — is
  recorded as missing, never scored as a bad fit, because that would steer the search away from regions that
  are merely expensive, invisibly;
- a value outside its declared bounds is refused, never clipped.

## The two fidelities

For a model too expensive to sample directly, the cheap fidelity is a reduced **physics** rather than a
fitted emulator: the same model with its diffusion operator set to zero, which collapses the spatial problem
to a small set of ordinary differential equations. The parameters mean the same thing in both, there is no
training set, and the two cannot drift apart because they are one code path.

They are used together rather than one standing in for the other: screening on the reduced model with a few
full runs to confirm the ranking, and delayed-acceptance sampling, which proposes with the reduced model and
accepts with the full one so the chain targets the full model's posterior exactly while most evaluations stay
cheap.

A parameter that acts only through transport is invisible at zero diffusion and would rank as insensitive
there. Such a parameter is declared transport-coupled and is never pruned on reduced-model evidence alone.
