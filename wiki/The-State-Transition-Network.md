# The state-transition network

This page defines the object that every AIMMS material model built on the engine declares, the Graph State Network (GSN), and the equation the mean-field formulation assembles from it. The other theory pages build on it: [Conservation laws](Conservation-Laws.md), [Rate laws](Rate-Laws.md), [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md), [Reaction–diffusion theory](Reaction-Diffusion-Theory.md), [Discrete-time maps](Discrete-Time-Maps.md) and [Size-space reduction](Size-Space-Reduction.md). To declare a network in code, see [Declaring a network](Declaring-a-Network.md).

## The network

A model is the tuple

```math
\mathcal{G}=\left(\mathcal{V},\mathcal{E},\mathcal{K},\mathcal{C},\mathcal{O}\right)
```

| Symbol | Meaning |
|---|---|
| $\mathcal{V}$ | the states (vertices): things that have a population |
| $\mathcal{E}$ | the admissible transitions (edges) |
| $\mathcal{K}$ | the rate kernels, one coefficient $`K_e`$ per transition |
| $\mathcal{C}$ | the conservation laws, each a weight vector $\mathbf{w}$ over the states |
| $\mathcal{O}$ | the observables: what is measured on a trajectory |

The kernels also read a table of named parameters $\boldsymbol\theta$.

## A directed hypergraph

A transition may have several reactants and several products:

```math
e:\ \{v_{i_1},\ldots,v_{i_p}\}\longrightarrow\{v_{j_1},\ldots,v_{j_q}\},\qquad K_e=K_e(\mathbf{x},t;\boldsymbol\theta)
```

An edge that joins a set of vertices to another set is a hyperedge, so $\mathcal{E}$ is in general a directed hypergraph. A transition with one reactant and one product is an ordinary directed edge.

States that share index axes form a **state family**, for example a size ladder $`X_n`$, $n=1,\ldots,N$. A **transition family** applies one transition along such axes: it has $M$ members, declared at once with index arrays. A single transition is a family with $M=1$.

A member is **admissible** if every state it references exists and it conserves every declared law. An inadmissible member is excluded when the network is built. It is not suppressed at run time.

## Fluxes

Each transition $e$ carries a flux

```math
J_e = K_e(t)\,\phi_e(\mathbf{c},t)
```

| Symbol | Meaning |
|---|---|
| $\mathbf{c}$ | the vector of populations (densities), one entry per state |
| $`K_e\ge 0`$ | the rate kernel: a non-negative coefficient |
| $`\phi_e`$ | the rate law: how the flux depends on the state |
| $`J_e`$ | the flux: the number of times the transition occurs per unit time, per unit of the population measure |

The kernel and the law are separate objects. Mass action is the default law. See [Rate laws](Rate-Laws.md).

## The stoichiometric matrix

Each transition also carries a stoichiometric vector $`\boldsymbol\nu_e`$: the change one occurrence makes to every population. The stoichiometric matrix $\mathbf{S}$ has one row per state and one column per transition member, and its columns are the $`\boldsymbol\nu_e`$.

The code builds a column as follows.

- Each reactant contributes $-1$ to its row. A reactant consumed twice, as in $A+A$, is listed twice and contributes $-2$.
- Each product contributes its stoichiometric coefficient, which must be positive.
- A modifier (a state the rate law reads but the transition does not consume) contributes nothing.

## Four kinds of transition

Transitions are classified by the number of states that enter the rate law.

| Kind | Form | Reactants | Products | Default rate law $`\phi_e`$ | Column of $\mathbf{S}$ |
|---|---|---|---|---|---|
| inflow | $\varnothing\to$ products | 0 | at least 1 | $1$ | positive entries only |
| conversion | $v\to$ products | 1 | at least 1 | $`c_v`$ | $-1$ at $v$, positive at the products |
| interaction | $v+w\to$ products | 2 | 0 or more | $`c_v c_w`$ | $-1$ at $v$ and at $w$ ($-2$ if $v=w$), positive at the products |
| outflow | $v\to\varnothing$ | 1 | 0 | $`c_v`$ | $-1$ at $v$ only |

## The evolution equation

The specification writes the mean-field evolution with a source and a loss set apart:

```math
\frac{d\mathbf{c}}{dt}=\mathbf{P}(t)+\mathbf{S}\,\mathbf{J}(\mathbf{c},t)-\mathbf{D}(t)\,\mathbf{c}
```

Here $\mathbf{P}$ is a source vector and $\mathbf{D}$ a diagonal loss matrix. In the code, inflows and outflows are columns of $\mathbf{S}$ like every other transition. The terms $\mathbf{P}$ and $\mathbf{D}\mathbf{c}$ are then the inflow and outflow columns of $\mathbf{S}\mathbf{J}$, and the equation the engine assembles is

```math
\frac{d\mathbf{y}}{dt}=\mathbf{S}\,\mathbf{J}(\mathbf{y},t)
```

The unknown vector $\mathbf{y}$ holds the populations first. One accumulator per conservation law follows (see [Conservation laws](Conservation-Laws.md)), and then any auxiliary variables. An auxiliary variable is an unknown that is not a population. It has its own rate $dx/dt=g(t,\mathbf{c},\mathbf{x};\boldsymbol\theta)$, and no column of $\mathbf{S}$ touches it.

## Example: the linear chain

The benchmark $\varnothing\to A\to B\to\varnothing$ has one inflow, one conversion and one outflow. With the states ordered $(A,B)$ and the transitions ordered (inflow, conversion, outflow):

```math
\mathbf{S}=\begin{pmatrix}1&-1&0\\0&1&-1\end{pmatrix},\qquad
\mathbf{J}=\begin{pmatrix}k_{\mathrm{in}}\\k_1 A\\k_{\mathrm{out}}B\end{pmatrix}
```

so that $`dA/dt=k_{\mathrm{in}}-k_1A`$ and $`dB/dt=k_1A-k_{\mathrm{out}}B`$.

## Examples in the material models

| Model | States | Transitions |
|---|---|---|
| EUROFER-97 cluster dynamics (`declare_production_network`) | size ladders `SIA` and `VAC` of interstitial and vacancy clusters, helium in cavities, and the defect content beyond the grids | defect production as inflows, monomer emission as conversions, coalescence and annihilation as interactions, fixed sinks as outflows; signed defect content is a conservation law |
| Radiation-damage vocabulary (`declare_graph_state_network`) | one size ladder per population of a reaction admissibility graph | the eleven reaction classes of the graph, each declared as transition families with tabulated kernels |
| Mean-field grain growth (`hillert_network`) | grain size classes $`R_k`$ | growth $k\to k+1$ and shrinkage $k+1\to k$ as conversions, vanishing grains as an outflow |
| Fiber bundle of the woven composite (`declare_fibre_bundle`) | `intact` and `broken` fibers | one conversion `intact -> broken` with the Weibull hazard as kernel; the fiber count is conserved |

See [Material models](Material-Models.md) for the classes, and [Declaring a network](Declaring-a-Network.md) for the files.

## The same network under other formulations

The matrix $\mathbf{S}$, the kernels and the rate laws are built once. Every formulation uses them.

| Formulation | What it does with $\mathbf{S}$ and $\mathbf{J}$ | Theory page |
|---|---|---|
| MF–DET | integrates $d\mathbf{y}/dt=\mathbf{S}\mathbf{J}$ | this page |
| PR–STOCH | each column is a jump channel with change $`\boldsymbol\nu_e`$ and a propensity built from $`K_e`$ and $`\phi_e`$ | [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md) |
| SP–DET | $\mathbf{S}\mathbf{J}$ is the reaction term of a reaction–diffusion equation | [Reaction–diffusion theory](Reaction-Diffusion-Theory.md) |
| MF–DET, discrete time | groups of columns are applied in order as substeps of a map | [Discrete-time maps](Discrete-Time-Maps.md) |

## In the code

| Object | File |
|---|---|
| the network container and its admissibility checks | `aimms/engine/network/graph_state_network.py` |
| states and state families | `aimms/engine/network/state.py` |
| the four kinds, `TransitionFamily`, `Transition` | `aimms/engine/network/transition.py` |
| assembly of $\mathbf{S}$ (`MeanFieldSystem.stoichiometry`), `fluxes`, `rhs` | `aimms/engine/formulation/mean_field_rate_equations.py` |
| the order of the unknowns | `aimms/engine/formulation/state_vector_layout.py` |

Usage: [Declaring a network](Declaring-a-Network.md), [Mean-field formulation](Mean-Field-Formulation.md). Numerical methods: [Stiff integration](Stiff-Integration.md), [Jacobians](Jacobians.md).

## Tested by

| Test | What it checks |
|---|---|
| `test_four_kinds_enforce_their_form` in `validation/tests/test_network_declaration.py` | each kind accepts only its own numbers of reactants and products |
| `test_missing_product_state_raises_or_is_excluded` (same file) | a member that references a missing state is rejected or excluded |
| `test_linear_chain_rhs_by_hand` in `validation/tests/test_mean_field_rate_equations.py` | $\mathbf{S}\mathbf{J}$ of the linear chain against the equations written by hand |
| `test_self_interaction_consumes_two` (same file) | the column of $`X_1+X_1\to X_2`$ is $(-2,1,0,0)$ |
| `validation/tests/test_benchmarks.py` | the benchmark networks against their exact solutions; see [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md) |

## Read more

- The specification, Section 2: `docs/ENNDS Architecture/GSD_Strategy_Architecture_and_Integration.tex`.
- The framework paper, "Concepts: the Graph State Network and its formulations": `docs/Papers/graph_state_dynamics_paper/text/concepts.tex`.
- The AIMMS development plan, "A simulation as five choices": `docs/AIMMS_Architecture/AIMMS_Development_Plan.tex`.
- [Architecture](Architecture.md) and [Glossary](Glossary.md) in this wiki.
