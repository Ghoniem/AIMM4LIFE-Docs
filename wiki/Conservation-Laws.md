# Conservation laws

This page covers how the engine states a conservation law, how it checks the law when the network is declared, how it measures the law during a run, and what a residual above round-off means. The notation is that of [The state-transition network](The-State-Transition-Network.md).

## The structural condition

A conservation law is a weight vector $\mathbf{w}$ over the states. The conserved total is $`\mathbf{w}^{\top}\mathbf{c}=\sum_v w_v c_v`$.

One occurrence of transition $e$ changes that total by $`\mathbf{w}^{\top}\boldsymbol\nu_e`$, where $`\boldsymbol\nu_e`$ is the column of the stoichiometric matrix $\mathbf{S}$. The law holds **structurally** when

```math
\mathbf{w}^{\top}\boldsymbol\nu_e=0\quad\text{for every conversion and every interaction } e
```

Inflows and outflows are exempt: they are how the total is allowed to change. With the source $\mathbf{P}$ and the diagonal loss $\mathbf{D}$ of the specification, the total then obeys

```math
\frac{d}{dt}\left(\mathbf{w}^{\top}\mathbf{c}\right)=\mathbf{w}^{\top}\mathbf{P}-\mathbf{w}^{\top}\mathbf{D}\,\mathbf{c}
```

The condition is a property of the stoichiometry alone. It does not depend on the kernels, the rate laws or the state.

## The check at declaration

Conservation laws are declared before the transitions. Each member of each transition family is checked when the family is added. For a conversion or an interaction the code computes

```math
\mathbf{w}^{\top}\boldsymbol\nu_e=\sum_{\text{products } p}\nu_p\,w_p-\sum_{\text{reactants } r}w_r
```

and accepts the member when its magnitude is at most $`10^{-12}\max(s_e,1)`$, where $`s_e`$ is the sum of the magnitudes of the same terms.

A member that fails is an error under `inadmissible="raise"` (the default). Under `inadmissible="exclude"` it is dropped and counted. A transition that would lose a conserved quantity therefore cannot be declared. A law that is declared after transitions is checked against the transitions already present.

## Accumulators

Each law adds one unknown to the mean-field system, the accumulator $`A_w`$, with

```math
\frac{dA_w}{dt}=\left(\mathbf{w}^{\top}\mathbf{S}\right)\mathbf{J},\qquad A_w(0)=0
```

Its row of $\mathbf{S}$ is $\mathbf{w}^{\top}\mathbf{S}$. In the columns of conversions and interactions the code sets that row to exactly zero, since those columns were validated structurally. The row is non-zero only in the columns of inflows and outflows. $`A_w(t)`$ is therefore the net inflow minus outflow of the weighted quantity up to time $t$.

For the linear chain $\varnothing\to A\to B\to\varnothing$ with $\mathbf{w}=(1,1)$, the accumulator row is $`(1,\,0,\,-1)`$ and $`dA_w/dt=k_{\mathrm{in}}-k_{\mathrm{out}}B`$.

## The residual

The conservation residual of a run is

```math
r_w(t)=\mathbf{w}\cdot\mathbf{c}(t)-\mathbf{w}\cdot\mathbf{c}(0)-\left(A_w(t)-A_w(0)\right)
```

It is reported for every declared law of every run. The reported relative value is the largest $`\lvert r_w\rvert`$ over the output times, divided by the larger of the largest $\lvert\mathbf{w}\cdot\mathbf{c}\rvert$ and the largest $`\lvert A_w(t)-A_w(0)\rvert`$.

## Why the residual is at round-off

The quantity $`\mathbf{w}\cdot\mathbf{c}-A_w`$ is a linear function of the unknown vector $\mathbf{y}$. Its rate under $d\mathbf{y}/dt=\mathbf{S}\mathbf{J}$ is

```math
\frac{d}{dt}\left(\mathbf{w}\cdot\mathbf{c}-A_w\right)=\mathbf{w}^{\top}\mathbf{S}_{\mathrm{pop}}\,\mathbf{J}-\left(\mathbf{w}^{\top}\mathbf{S}\right)\mathbf{J}=0
```

where $`\mathbf{S}_{\mathrm{pop}}`$ denotes the population rows of $\mathbf{S}$. The two terms are the same combination of the same fluxes, so the rate vanishes for every state and every $\mathbf{J}$, whatever the kernels and rate laws are. The quantity is a linear invariant of the assembled system.

A linear multistep integrator preserves linear invariants. The integration error of the populations and the integration error of the accumulator therefore cancel in $`r_w`$, and what remains is floating-point round-off. The residual does not measure the accuracy of the solution. It measures whether the assembly and the integration are consistent.

| Formulation | Residual |
|---|---|
| MF–DET | at round-off (the benchmarks report about $10^{-15}$) |
| PR–STOCH | exactly zero along every trajectory: the accumulator is a count, and every event adds $`\mathbf{w}\cdot\boldsymbol\nu_e`$ to it |
| MF–DET with a bin-moment reduction | reported for every law whose weight is constant or affine in the index within every bin; see [Size-space reduction](Size-Space-Reduction.md) |
| MF–DET, discrete time | each substep updates the accumulator rows by the same formula as the populations; see [Discrete-time maps](Discrete-Time-Maps.md) |

## What a non-zero residual diagnoses

For a declared network, a residual above round-off signals an assembly error or an integration error and nothing else. The physics cannot cause it, because a transition that breaks a law was rejected at declaration.

A hand-written kernel has no such guarantee. A balance residual of such a code can expose a transition that loses content.

### Example: the SIA emission monomer of EUROFER-97

The frozen production code of the EUROFER-97 material model (RadCluster at commit `cf62e56`) carries its own diagnostic, the Frenkel-pair residual

```math
\delta_{\mathrm{FP}}(t)=\frac{\left\lvert S(t)-S_I(t)-\Delta J_i^{\mathrm{fix}}(t)+\Delta J_v^{\mathrm{fix}}(t)\right\rvert}{S(t)+S_I(t)+\Delta J_i^{\mathrm{fix}}(t)+\Delta J_v^{\mathrm{fix}}(t)}
```

| Symbol | Meaning |
|---|---|
| $`S_I=\sum_n n\,c_n`$ | total self-interstitial (SIA) content of the SIA clusters |
| $`S=\sum_m m\,\bar c_m`$ | total vacancy content of the vacancy clusters |
| $`\Delta J_i^{\mathrm{fix}}`$, $`\Delta J_v^{\mathrm{fix}}`$ | cumulative SIA and vacancy content delivered to fixed sinks, integrated as extra unknowns |

The source states that the residual should stay below about $10^{-6}$ and that a value above $10^{-3}$ almost always signals an error.

| Case (regression case im5vm2, at 0.01 s) | $`\delta_{\mathrm{FP}}`$ |
|---|---|
| frozen arithmetic | $1.24\times10^{-2}$ |
| with the emitted monomer returned | $2.9\times10^{-7}$ |

The finding, made in ENNDS before the freeze and recorded in `docs/development_plans/applications/IMPLEMENTATION_PLAN.md` and in the model's `APPLICATION.md`:

- **Where.** The fault was in the SIA ledger alone. The SIA arm of the residual was $2.5\times10^{-2}$, and the vacancy arm closed to $10^{-12}$.
- **Cause.** In the frozen C++, thermal emission from an SIA cluster moved the emitting cluster down one size but never added the emitted monomer to $`I_1`$. That transition, $`I_{n+1}\to I_n`$ with one interstitial lost, has $`\mathbf{w}^{\top}\boldsymbol\nu_e\ne 0`$ for signed defect content.
- **Proof.** The time integral of the missing monomer flux equals the deficit of the SIA ledger at every output time, so the omission is the whole residual.
- **What the declaration did.** The transition could not be declared to the engine, because the structural check rejects it. The declared network has the monomer returned, and its own residual for signed defect content on the same case is $4\times10^{-16}$.
- **Fix.** The C++ now returns the monomer (`sia_emission_monomer = 1` in its input). The option is `sim.input_data.reactions["sia_emission_monomer"]`: `"returned"` is the default, and `"dropped"` reproduces the frozen arithmetic. With the monomer returned, the helium residual is $2\times10^{-14}$ and the total SIA content rises by 0.5 %.

### Laws declared by the material models

| Model | Law | Weights |
|---|---|---|
| EUROFER-97 cluster dynamics; radiation-damage vocabulary | `signed_defect_content` | $+n$ on an interstitial cluster of size $n$, $-m$ on a vacancy cluster of size $m$ (and $\pm1$ on the content beyond the grids in EUROFER-97) |
| EUROFER-97 cluster dynamics | `helium_in_cavities` | the helium held in cavities |
| crack networks | `segment_ends` | the vertex degree on each vertex, $-2$ on each segment: the handshake identity |
| woven composite, fiber bundle | `fibre_count` | 1 on `intact` and on `broken` |
| woven composite, heat conduction | `thermal_energy` | 1 on the stored energy of every site; only the boundary inflows and outflows change it |

A second, smaller residual remains in long loop-coarsening runs. It is leakage across the upper size boundary, described in [Size-space reduction](Size-Space-Reduction.md).

## In the code

| Object | File |
|---|---|
| `ConservationLaw`, weights per family (scalar, array or a function of the axis indices) | `aimms/engine/network/conservation_law.py` |
| the structural check (`structural_change`, `CONSERVATION_TOLERANCE`) | `aimms/engine/network/graph_state_network.py` |
| the accumulator rows of $\mathbf{S}$ | `aimms/engine/formulation/mean_field_rate_equations.py` |
| the accumulators as counts | `aimms/engine/formulation/stochastic_jump_process.py` |
| the residual $`r_w`$ | `aimms/engine/observation/conservation_residuals.py` |
| the EUROFER-97 production equations and their option | `material_models/microstructure/mean_field_cluster_dynamics/eurofer97/model/production_network.py`, `APPLICATION.md` |

Usage: [Declaring a network](Declaring-a-Network.md), [Mean-field formulation](Mean-Field-Formulation.md). Numerical methods: [Stiff integration](Stiff-Integration.md).

## Tested by

| Test | What it checks |
|---|---|
| `test_transition_violating_a_conservation_law_is_rejected_or_excluded` in `validation/tests/test_network_declaration.py` | the structural check |
| `test_inflow_and_outflow_may_change_a_conserved_quantity`, `test_conservation_law_declared_late_is_checked_against_existing_transitions` (same file) | the exemption of inflow and outflow; a late law |
| `test_accumulator_rows_are_zero_for_closed_transitions` in `validation/tests/test_mean_field_rate_equations.py` | the accumulator row has no entry in a closed network |
| `test_inflow_and_outflow_move_the_accumulator`, `test_benchmark_matches_exact_solution_and_conserves` in `validation/tests/test_benchmarks.py` | the accumulator and the residual on the benchmarks |
| `test_frenkel_pair_and_helium_residuals` in `validation/tests/microstructure/mean_field_cluster_dynamics/eurofer97/test_production_equations.py` | the frozen and the corrected $`\delta_{\mathrm{FP}}`$ |

Any change to a rate kernel or to stoichiometry ships with the conservation residual it produces.

## Read more

- The specification, "Conservation laws" (in Section 2) and "Verification": `docs/ENNDS Architecture/GSD_Strategy_Architecture_and_Integration.tex`.
- The framework paper, "Conservation laws and admissibility" in `concepts.tex`, and "A finding made by the declaration" in `field_applications.tex`.
- The swelling identity and $`\delta_{\mathrm{FP}}`$: `docs/Papers/eurofer97_cluster_dynamics/text/supp_conservation_laws.tex`.
- The record of the finding: `docs/development_plans/applications/IMPLEMENTATION_PLAN.md`, "Finding: the Frenkel-pair residual", and the model's `APPLICATION.md`. See also [EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md).
- On linear invariants and multistep methods, as cited by the framework paper (`graph_state_dynamics.bib`): E. Hairer, C. Lubich and G. Wanner, *Geometric Numerical Integration: Structure-Preserving Algorithms for Ordinary Differential Equations*, 2nd ed., Springer, Berlin, 2006, doi:10.1007/3-540-30666-8.
