# From the master equation to the mean field

This page relates the two descriptions the engine builds from one declared network: the jump process of integer counts (PR–STOCH) and the rate equations of mean populations (MF–DET). It gives the master equation, the propensities as the code defines them, the limit in which the two agree, and the conditions under which the mean field fails. The notation is that of [The state-transition network](The-State-Transition-Network.md).

## Counts and densities

The mean-field populations $\mathbf{c}$ are densities. The jump process evolves integer counts

```math
\mathbf{X}=\Omega\,\mathbf{c}
```

where $\Omega$ is the **system size**: the factor that converts the network's population unit to a count. For populations per unit volume it is the volume sampled; for a cluster-dynamics network in atomic fraction it is the number of lattice sites of that volume. For the fiber bundle of the woven composite, whose populations are fractions of the fibers, it is the number of fibers $N$. The system size is the only parameter the stochastic formulation adds.

The engine reports trajectories as densities $\mathbf{X}/\Omega$, in the units of the mean-field populations, so a stochastic run compares directly with a deterministic one.

## The master equation

Each transition member $e$ is one jump channel. An event of channel $e$ changes the counts by $`\boldsymbol\nu_e`$, the column of the stoichiometric matrix $\mathbf{S}$. The **propensity** $`a_e(\mathbf{X},t)`$ is the probability per unit time that the event occurs.

The probability $P(\mathbf{X},t)$ of finding the counts $\mathbf{X}$ at time $t$ obeys the master equation of this continuous-time Markov process:

```math
\frac{\partial P(\mathbf{X},t)}{\partial t}=\sum_{e}\Big[a_e(\mathbf{X}-\boldsymbol\nu_e,t)\,P(\mathbf{X}-\boldsymbol\nu_e,t)-a_e(\mathbf{X},t)\,P(\mathbf{X},t)\Big]
```

The first term is the gain from the state one event away. The second is the loss from the state itself.

## Propensities

The code defines the propensity in two ways, according to the rate law.

**Mass action.** The propensity counts the distinct tuples of reactants:

```math
a_e(\mathbf{X})=\Omega\,K_e\prod_{k}\frac{X_{r_k}-m_k}{\Omega}
```

| Symbol | Meaning |
|---|---|
| $`K_e`$ | the rate kernel of the member |
| $`r_k`$ | the $k$-th reactant of the member |
| $`m_k`$ | the number of earlier reactants of the member that are the same state as $`r_k`$ |

For distinct reactants every $`m_k`$ is zero and $`a_e=K_eX_iX_j/\Omega`$. For a self-interaction $A+A$ the second factor has $m=1$, so $`a_e=K_eX_A(X_A-1)/\Omega`$. This is the falling factorial. It vanishes for a single $A$: one member of a population cannot react with itself. The code clamps each factor $X-m$ at zero. See [Rate laws](Rate-Laws.md) for the counting convention behind this.

**Any other rate law.** The propensity is the scaled mean-field flux:

```math
a_e(\mathbf{X},t)=\Omega\,K_e(t)\,\phi_e(\mathbf{X}/\Omega,t)
```

A negative value is set to zero.

**An inflow** under mass action has no reactant, so $`a_e=\Omega K_e`$.

## Integer changes and branching products

An event changes every count by an integer. A member whose product coefficients are not integers is admitted in one case only: every coefficient $`p_k`$ is in $`(0,1]`$ and they sum to one. The coefficients are then branching probabilities. The member becomes one channel per product, with propensity $`p_k\,a_e`$ and a change that creates one unit of product $k$. By Poisson thinning, the superposition of these channels is the original event stream with each event's product chosen with probability $`p_k`$, and the mean field is unchanged. Any other non-integer change is rejected when the formulation is compiled.

## The mean-field limit

Multiply the master equation by $\mathbf{X}$ and sum over all states. The mean obeys

```math
\frac{d\langle\mathbf{X}\rangle}{dt}=\sum_e\boldsymbol\nu_e\,\langle a_e(\mathbf{X},t)\rangle
```

This equation is exact, but it is not closed: for a nonlinear propensity, $`\langle a_e(\mathbf{X})\rangle\ne a_e(\langle\mathbf{X}\rangle)`$. The mean-field closure neglects correlations, $`\langle N_iN_j\rangle\approx\langle N_i\rangle\langle N_j\rangle`$.

Both forms of the propensity satisfy

```math
\frac{a_e(\Omega\mathbf{c})}{\Omega}\longrightarrow K_e\,\phi_e(\mathbf{c})=J_e(\mathbf{c})\quad\text{as }\Omega\to\infty
```

so the family of processes is density dependent in Kurtz's sense, and $\mathbf{X}^{(\Omega)}(t)/\Omega$ converges to the solution of

```math
\frac{d\mathbf{c}}{dt}=\mathbf{S}\,\mathbf{J}(\mathbf{c},t)
```

The mean drift $`\sum_e a_e\boldsymbol\nu_e/\Omega`$ of the compiled process equals $\mathbf{S}\mathbf{J}$ identically when no reactant is repeated. With repeated reactants it differs by $O(1/\Omega)$, the falling-factorial correction.

Two cases follow.

| Network | Stochastic mean |
|---|---|
| linear (every propensity linear in $\mathbf{X}$) | $\langle\mathbf{X}\rangle/\Omega$ is exactly the rate-equation solution at every $\Omega$ |
| nonlinear | $\langle\mathbf{X}\rangle/\Omega$ differs from the rate-equation solution by a bias of order $1/\Omega$, the first correction of the system-size expansion |

The stochastic paper measures the bias with exact master-equation solutions, free of sampling error. The product $\Omega\times$ bias goes from 0.0848 at $\Omega=10$ to 0.0842 at $\Omega=10^{4}$ for the reversible association, and from 0.3676 to 0.3307 for the number of clusters of constant-kernel coagulation.

## The size of fluctuations

For a network of first-order transitions started from zero counts, the counts at every time are independent Poisson variables whose means are $\Omega$ times the rate-equation solution. A Poisson count has a variance equal to its mean, so for the density $`X_i/\Omega`$ of such a network

```math
\frac{\text{standard deviation}}{\text{mean}}=\frac{1}{\sqrt{\Omega\,c_i}}
```

The relative fluctuation of a state falls as the inverse square root of the number of members it holds. This is the scaling of the system-size expansion in general: fluctuations of the density are of order $\Omega^{-1/2}$, and the bias of the mean is of order $\Omega^{-1}$.

Two measured cases from the stochastic paper:

- **Coagulation of 100 primary particles.** At $t=T$ the exact $\langle M\rangle/\Omega$ is 0.5029, against 0.5 from Smoluchowski's solution. The finite system coagulates slightly more slowly, because $M$ clusters form $M(M-1)/2$ pairs and not $M^2/2$.
- **A fiber bundle of $N$ fibers.** Declared in the Weibull exposure, the bundle is a pure death process. Daniels' result is that the strength of a bundle is asymptotically normal, with mean the peak of the mean-field stress and standard deviation $E\varepsilon^{\star}\sqrt{F(1-F)/N}$, where $F$ is the failed fraction at the peak: the $N^{-1/2}$ of the system-size expansion. The woven-composite test samples 200 bundles of 2000 fibers by Gillespie's direct method and recovers the mean within 1 % and the deviation within 25 %.

## When the mean field fails

The mean field neglects two things: fluctuations and correlations between states. Both matter whenever a state holds few members.

- **Small counts.** The relative fluctuation $`1/\sqrt{\Omega c_i}`$ is not small when $`\Omega c_i`$ is of order one. Examples: the first clusters of a damage cascade, the large clusters at the tail of a size distribution, the last intact fibers of a small bundle.
- **Nonlinear propensities at small $\Omega$.** The bias of order $1/\Omega$ is then visible. For the reversible association at $\Omega=20$ the exact mean at $t=5$ s is 16.404 molecules and the rate equations give 16.323.
- **Self-interactions at small counts.** The mean field uses $c^2$ where the process has $X(X-1)/\Omega^2$.

A mean-field run cannot report its own error of this kind: its conservation residual stays at round-off. The check is a stochastic run of the same network.

## One declaration, two systems

The engine compiles the jump process from the mean-field system of the same network. Nothing is declared a second time.

| Shared | New in the jump process |
|---|---|
| the state-vector layout | the system size $\Omega$ |
| the compiled transition families | the channel table (one channel per member, or per product of a branching member) |
| the kernels and the rate laws | the change matrix: channels by unknowns, accumulator rows included |
| the conservation weights and accumulators | the repeat counts $`m_k`$ of the falling factorial |

Each conservation law keeps its accumulator as a count, and every event adds $`\mathbf{w}\cdot\boldsymbol\nu_e`$ to it. The residual $`\mathbf{w}\cdot\mathbf{X}(t)-\mathbf{w}\cdot\mathbf{X}(0)-A_w(t)`$ is therefore exactly zero along every trajectory. See [Conservation laws](Conservation-Laws.md).

The initial densities are rounded to counts, $`\mathbf{X}(0)=\mathrm{round}(\Omega\,\mathbf{c}(0))`$. The stochastic formulation refuses a network that declares auxiliary variables.

## In the code

| Object | File |
|---|---|
| `StochasticJumpProcess(system_size=Ω)`, `JumpProcessSystem.propensities`, the change matrix | `aimms/engine/formulation/stochastic_jump_process.py` |
| the mean-field system it is built on | `aimms/engine/formulation/mean_field_rate_equations.py` |
| the samplers `GillespieDirect` and `TauLeaping`, and their C++ production versions | `solvers/stochastic/gillespie/`, `solvers/stochastic/tau_leaping/` |
| a material model run as a jump process | `bundle_strength_ensemble` in `material_models/networks/woven_carbon_composite_damage_network/model/network_declaration.py` |
| exact master-equation references | `master_equation` in `validation/benchmarks/reversible_association.py`; `cluster_number_master_equation` in `validation/benchmarks/constant_kernel_coagulation.py` |

Usage: [Stochastic formulation](Stochastic-Formulation.md), [Mean-field formulation](Mean-Field-Formulation.md). Numerical methods: [Stochastic simulation](Stochastic-Simulation.md).

## Tested by

All in `validation/tests/test_stochastic_jump_process.py`, unless noted.

| Test | What it checks |
|---|---|
| `test_propensities_count_reactant_tuples` | the propensities, including the falling factorial |
| `test_branching_products_and_integer_changes` | branching channels; rejection of other non-integer changes |
| `test_linear_chain_counts_are_poisson` | the exact Poisson law of a linear network |
| `test_reversible_association_matches_master_equation` | a nonlinear network against its exact master equation |
| `test_stochastic_means_converge_to_mean_field` | the bias of the mean falls as $1/\Omega$ |
| `test_smoluchowski_coagulation_stochastic` | the number of clusters against its exact death chain |
| `test_bundle_strength_ensemble_by_the_jump_process` in `validation/tests/networks/woven_carbon_composite_damage_network/test_bundle_and_conduction_networks.py` | a material model run as a jump process: the strength of a fiber bundle against Daniels' asymptotic statistics |

See also [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md).

## Read more

- The stochastic paper: `docs/Papers/stochastic_dynamics/stochastic_dynamics.tex`, Section 3 (methodology) and Section 4 (validation).
- The specification, Section 3 (classification of formulations): `docs/ENNDS Architecture/GSD_Strategy_Architecture_and_Integration.tex`.

Literature, quoted from `docs/Papers/stochastic_dynamics/stochastic_dynamics.bib`:

- D. T. Gillespie, "A rigorous derivation of the chemical master equation", *Physica A* 188 (1992) 404–425, doi:10.1016/0378-4371(92)90283-V.
- D. T. Gillespie, "A general method for numerically simulating the stochastic time evolution of coupled chemical reactions", *Journal of Computational Physics* 22 (1976) 403–434, doi:10.1016/0021-9991(76)90041-3.
- T. G. Kurtz, "Solutions of ordinary differential equations as limits of pure jump Markov processes", *Journal of Applied Probability* 7 (1970) 49–58, doi:10.2307/3212147.
- T. G. Kurtz, "The relationship between stochastic and deterministic models for chemical reactions", *The Journal of Chemical Physics* 57 (1972) 2976–2978, doi:10.1063/1.1678692.
- N. G. van Kampen, *Stochastic Processes in Physics and Chemistry*, 3rd ed., Elsevier, Amsterdam, 2007, doi:10.1016/B978-0-444-52965-7.X5000-4.
- T. Jahnke and W. Huisinga, "Solving the chemical master equation for monomolecular reaction systems analytically", *Journal of Mathematical Biology* 54 (2007) 1–26, doi:10.1007/s00285-006-0034-x.
- A. H. Marcus, "Stochastic coalescence", *Technometrics* 10 (1968) 133–143, doi:10.1080/00401706.1968.10490541.
- A. A. Lushnikov, "Coagulation in finite systems", *Journal of Colloid and Interface Science* 65 (1978) 276–285, doi:10.1016/0021-9797(78)90158-3.
