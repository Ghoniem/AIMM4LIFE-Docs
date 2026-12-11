# Discrete-time maps

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

Some models are defined as maps and not as rate equations: one step of the model is a fixed sequence of operations, each acting on the state the previous one left. This page gives the map the engine builds from a declared network, its relation to the continuous-time equations, and its use for the fiber bundle of the woven composite, marched in strain. The notation is that of [The state-transition network](The-State-Transition-Network.md).

## A network as a map

The discrete-time formulation advances the state by a fixed step of length $h$:

```math
\mathbf{c}_{n+1}=F(\mathbf{c}_n)
```

The map $F$ is built from the same stoichiometric matrix $\mathbf{S}$, kernels and rate laws as the mean-field equations. Every transition family is assigned to exactly one **substep**. The substeps form an ordered list of groups $`g_1,g_2,\ldots,g_m`$.

One substep updates the state with the fluxes of its group only:

```math
\Phi_g(\mathbf{y})=\mathbf{y}+h\,\mathbf{S}_g\,\mathbf{J}_g(\mathbf{y})
```

| Symbol | Meaning |
|---|---|
| $\mathbf{y}$ | the unknown vector: populations, then accumulators |
| $h$ | the step length (`step`; a strain increment for the fiber bundle) |
| $`\mathbf{J}_g(\mathbf{y})`$ | the flux vector with the fluxes of the families in group $g$ and zero elsewhere |
| $`\mathbf{S}_g\mathbf{J}_g`$ | written this way for clarity; the code multiplies the full $\mathbf{S}$ by $`\mathbf{J}_g`$ |

A step applies the substeps in order, each evaluated at the state left by the previous one:

```math
F=\Phi_{g_m}\circ\cdots\circ\Phi_{g_2}\circ\Phi_{g_1}
```

The order matters. Two substeps do not commute in general.

**Optional normalization.** After the last substep the populations may be clipped at zero and rescaled so that the total of one named conservation law returns to its value at the start of the step:

```math
\mathbf{c}\leftarrow\max(\mathbf{c},0),\qquad\mathbf{c}\leftarrow\mathbf{c}\,\frac{\mathbf{w}\cdot\mathbf{c}_n}{\mathbf{w}\cdot\mathbf{c}}
```

The rescaling is skipped if the clipped total is not positive.

## Relation to the continuous-time equations

**One substep has the form of an explicit Euler step.** $`\Phi_g`$ is the explicit Euler step of length $h$ of $`d\mathbf{y}/dt=\mathbf{S}_g\mathbf{J}_g`$. If all families are in one group, one step of the map is one explicit Euler step of the mean-field equations $d\mathbf{y}/dt=\mathbf{S}\mathbf{J}$. With several groups, a step is a sequence of Euler steps of the parts, applied one after another.

**But the map is the model.** In this formulation the update is not an approximation of a differential equation whose step should be refined. The model is defined by the map, with its step and its order of substeps, and each substep is the exact update of its group. The kernels are amounts per step, not rates to be integrated.

**Units.** A kernel of the map multiplies $h$. For a conversion, $`h\,K_e`$ is the fraction of the reactant population moved in one step.

## A Markov matrix as one substep

Let $\mathbf{T}$ be a row-stochastic matrix: $`T_{ij}\ge0`$ is the probability of moving from state $i$ to state $j$ in one step, and $`\sum_jT_{ij}=1`$. Declare one conversion $i\to j$ for every off-diagonal entry, with kernel $`T_{ij}/h`$. The diagonal is implied by the row sums. The substep then gives, for state $j$,

```math
y_j\leftarrow y_j+\sum_{i\ne j}T_{ij}\,y_i-\Big(\sum_{k\ne j}T_{jk}\Big)y_j=\sum_iT_{ij}\,y_i
```

since $`1-\sum_{k\ne j}T_{jk}=T_{jj}`$. One substep is exactly

```math
\mathbf{y}\leftarrow\mathbf{T}^{\top}\mathbf{y}
```

The benchmark declares two such matrices on four states as two substeps, with $h=1$. After $n$ steps,

```math
\mathbf{y}_n=\left((\mathbf{T}_1\mathbf{T}_2)^{\top}\right)^n\mathbf{y}_0
```

exactly, and the total $`\sum_jy_j`$ is conserved.

## Conservation

Each substep updates the accumulator rows by the same formula as the populations. The update is linear in those rows, so the conserved quantities are carried through a substep as in the continuous formulation: the change of $\mathbf{w}\cdot\mathbf{c}$ equals the change of the accumulator. See [Conservation laws](Conservation-Laws.md).

Normalization acts on the populations after the substeps and is not a transition.

## Parameters that change from step to step

A model may be driven from outside, or controlled by its own state at the start of a step. The solver calls a **step hook** before step $n$ with the state at its start. The hook returns parameter overrides for that step. The rate laws and the kernels marked time-dependent are evaluated with those parameters. A kernel that is not time-dependent was evaluated once, when the map was compiled, and does not see them.

The parameters are therefore constant within a step and may differ between steps. This is the discrete-time counterpart of an input held over a step ([Rate laws](Rate-Laws.md)).

## The fiber bundle in discrete strain

The woven-composite model carries an equal-load-sharing bundle of Weibull fibers: two populations, `intact` and `broken` (fractions of the fibers), one conversion `intact -> broken`, and the fiber count as a conservation law. The march variable is the strain $\varepsilon$, not time. In continuous strain the conversion has the Weibull hazard as kernel,

```math
h(\varepsilon)=\frac{m}{\varepsilon_0}\Big(\frac{\varepsilon}{\varepsilon_0}\Big)^{m-1},\qquad \frac{dN_{\mathrm{intact}}}{d\varepsilon}=-h(\varepsilon)\,N_{\mathrm{intact}} ,
```

and the stress of the bundle is $`E\varepsilon N_{\mathrm{intact}}`$, whose exact value is Daniels' law $`E\varepsilon\exp[-(\varepsilon/\varepsilon_0)^m]`$.

As a map, one substep of strain step $h$ moves the conditional failure probability of the step. With the Weibull exposure $`u(\varepsilon)=(\varepsilon/\varepsilon_0)^m`$, a fiber intact at $\varepsilon$ fails before $\varepsilon+h$ with probability $`1-\exp[u(\varepsilon)-u(\varepsilon+h)]`$, so the kernel is that probability divided by $h$, declared time-dependent so that it follows the strain. Each substep is then the exact update of the step, not an Euler step of the hazard: the map reproduces Daniels' law to round-off whatever the step (the test uses 30 and 120 steps), while the rate equations integrated in strain are accurate only to the integrator's tolerance. This is the point of the section above: the map is the model.

| Run | Formulation and solver | Accuracy against Daniels' law |
|---|---|---|
| `bundle_response_by_strain_steps` | `DiscreteTimeMap([["fibre_failure"]], step=h)` with `MapIteration()` | round-off, at 30 and at 120 steps |
| `bundle_response_by_rate_equations` | `MeanFieldRateEquations()` with `StiffOdeIntegration` | follows `rtol` (about $3\times10^{-12}$ of the peak at `rtol=1e-13`) |

The fiber-count residual is at round-off in both.

## In the code

| Object | File |
|---|---|
| `DiscreteTimeMap(substeps, step, normalize)`, `DiscreteMapSystem.advance` | `aimms/engine/formulation/discrete_time_map.py` |
| `MapIteration(step_hook)` | `solvers/deterministic/map_iteration/` (registry name `map_iteration`; `aimms.engine.solver.map_iteration` is an alias shim) |
| `fluxes_of` (the fluxes of named families only) | `aimms/engine/formulation/mean_field_rate_equations.py` |
| the two-matrix Markov chain | `validation/benchmarks/discrete_markov_chain.py` |
| the fiber bundle as a map in strain | `declare_fibre_bundle(strain_step=h)`, `bundle_response_by_strain_steps` in `material_models/networks/woven_carbon_composite_damage_network/model/network_declaration.py` |

The formulation refuses a network that declares auxiliary variables. Its label is "MF-DET (discrete time)".

Usage: [Discrete-time formulation](Discrete-Time-Formulation.md).

## Tested by

| Test | What it checks |
|---|---|
| `test_markov_chain_matches_matrix_powers` in `validation/tests/test_discrete_time_map.py` | the map against $`((\mathbf{T}_1\mathbf{T}_2)^{\top})^n\mathbf{y}_0`$ |
| `test_substep_order_matters` (same file) | the order of the substeps |
| `test_every_family_belongs_to_exactly_one_substep` (same file) | the assignment of families to substeps |
| `test_step_hook_sets_parameters_each_step` (same file) | the step hook |
| `test_daniels_law_by_the_discrete_strain_map` in `validation/tests/networks/woven_carbon_composite_damage_network/test_bundle_and_conduction_networks.py` | the bundle map against Daniels' law, and its fiber-count residual, to round-off |
| `test_daniels_law_by_the_rate_equations_in_strain` (same file) | the same bundle by the rate equations: the error follows the tolerance |

See also [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md).

## Read more

- The framework paper, the "Discrete-time map" paragraph of `concepts.tex`. The discrete-time formulation was added to the engine in ENNDS for a monthly market-regime map, a model of another field that AIMMS does not carry.
- The specification, the finding "Not every flux is mass action": `docs/ENNDS Architecture/GSD_Strategy_Architecture_and_Integration.tex`.
- The woven-composite model: [Woven composite damage network](Woven-Composite-Damage-Network.md).
