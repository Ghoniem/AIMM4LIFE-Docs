# Rate laws

This page is the theory of the factor $`\phi_e`$ in the flux $`J_e=K_e\,\phi_e`$: where mass action comes from, the convention the code uses for identical reactants, laws that are not mass action, and the three ways a law reads something the transition does not consume. For the code interface, see [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md). The notation is that of [The state-transition network](The-State-Transition-Network.md).

## Kernel and law

The flux of a transition is a product of two separate objects:

```math
J_e=K_e(t;\boldsymbol\theta)\,\phi_e(\mathbf{c},t)
```

| Object | What it is | Depends on |
|---|---|---|
| rate kernel $`K_e`$ | a coefficient: one non-negative number per member of a transition family | the member's own arguments (for example the two sizes of a pair), the parameter table $\boldsymbol\theta$, and time if it is marked time-dependent |
| rate law $`\phi_e`$ | a function of the state | the populations of the reactants and of the modifiers, the time, the parameters |

The separation has consequences in the code.

- A kernel does not read the state. One that is not time-dependent is evaluated once, when the equations are formulated.
- The engine rejects a kernel that is negative or not finite. A sign that may change belongs in the rate law.
- The same kernel can be used under a different law, and the same law with a different kernel.
- A kernel can be data. A tabulated kernel carries one value per member: the EUROFER-97 production network and the radiation-damage vocabulary hand the engine every coefficient as a table computed by the model.

## Mass action from counting

Take a population of $`X_i=\Omega c_i`$ members in each state $i$, with $\Omega$ the system size. If every tuple of reactants reacts independently at the same rate, the number of events per unit time is proportional to the number of distinct reactant tuples.

**Distinct reactants.** For $v+w\to$ products with $v\ne w$ there are $`X_vX_w`$ pairs. The code's propensity is

```math
a_e=\frac{K_e}{\Omega}\,X_vX_w
```

so each pair reacts at the rate $`K_e/\Omega`$. Dividing by $\Omega$ gives the flux in density units, $`J_e=K_e\,c_vc_w`$.

**One reactant.** For $v\to$ products, $`a_e=K_eX_v`$ and $`J_e=K_ec_v`$.

**No reactant.** For an inflow, $`a_e=\Omega K_e`$ and $`J_e=K_e`$: the law is $`\phi_e=1`$.

The default law is therefore the product of the reactant populations,

```math
\phi_e(\mathbf{c})=\prod_{k}c_{r_k}
```

with $`r_k`$ the reactants of the member, and $`\phi_e=1`$ when there are none.

## Identical reactants: the code's convention

A reactant consumed twice, as in $A+A$, is listed twice. The code then does three things.

| Where | What the code does for $A+A\to$ products with kernel $K$ |
|---|---|
| stoichiometry | the column of $\mathbf{S}$ has $-2$ in the row of $A$ |
| mean-field law | $`\phi=c_A\cdot c_A=c_A^2`$, with no factor $\tfrac12$ |
| stochastic propensity | $`a=K\,X_A(X_A-1)/\Omega`$, the falling factorial, with no factor $\tfrac12$ |

The number of unordered pairs of $`X_A`$ members is $`X_A(X_A-1)/2`$. The propensity above therefore assigns the rate $2K/\Omega$ to each unordered pair. Compare a pair of distinct states with kernel $K'$, where each pair reacts at $K'/\Omega$.

**The rule that follows.** If every unordered pair of members reacts with the same pair coefficient $\kappa$, whether its two members are in the same state or not, then a member that joins two different states carries the kernel $\kappa$ and a member that joins a state with itself carries the kernel $\kappa/2$. The engine does not insert the factor $\tfrac12$. The declaration does.

**Example: Smoluchowski's coagulation.** The benchmark declares one member $`X_i+X_j\to X_{i+j}`$ for every unordered pair $i\le j$. Its pair coefficient is $2\alpha$, so the kernel is $2\alpha$ for $`i\lt j`$ and $\alpha$ for $i=j$. The member $`X_1+X_1\to X_2`$ then gives

```math
\frac{dc_1}{dt}=-2\,\alpha\,c_1^2+\ldots,\qquad\frac{dc_2}{dt}=+\alpha\,c_1^2+\ldots
```

which is Smoluchowski's equation term by term. As a jump process the same declaration gives the Marcus–Lushnikov rate $2\alpha/\Omega$ per pair of clusters, and the number of clusters $M$ is a pure-death chain with rate $\alpha M(M-1)/\Omega$.

**Mean field against counts.** The mean-field law uses $`c_A^2`$ and the propensity uses $`X_A(X_A-1)/\Omega^2`$ in density units. They differ by $`c_A/\Omega`$, which is the $O(1/\Omega)$ falling-factorial correction of [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md).

**Each unordered pair once.** A transition family lists members. If a declaration listed both $(i,j)$ and $(j,i)$ for $i\ne j$, both would be assembled and the pair would react twice. The coagulation benchmark lists the pairs with $i\le j$ only.

**In the radiation-damage vocabulary.** The declaration of a reaction admissibility graph (`transition_families.py`) applies the same rule to cluster coalescence. RadCluster's graph walker visited ordered pairs at half weight; the declaration gives each unordered pair $`i\lt j`$ the kernel $`(K_{ij}+K_{ji})/2`$, and $i=j$ the kernel $`K_{ii}/2`$ with two reactants consumed.

## Non-negative mass action

The engine provides a second built-in law, `nonnegative_mass_action`:

```math
\phi_e(\mathbf{c})=\prod_k\max(c_{r_k},0)
```

A negative population produced by integration error then drives no flux. The stochastic formulation treats both built-in laws combinatorially, with the falling factorial. It is the law of the cluster-dynamics declarations: the reproduction of RadCluster's walker clamps concentrations at zero, and so does the EUROFER-97 production network by default.

## Laws that are not mass action

Mass action is the default and not an assumption of the engine. A transition may carry any other law $`\phi_e`$. The rest of the network does not change: the stoichiometry, the conservation check and the assembly $\mathbf{S}\mathbf{J}$ are the same.

In the stochastic formulation the propensity of such a law is the scaled flux, $`a_e=\Omega\,K_e\,\phi_e(\mathbf{X}/\Omega,t)`$, with no combinatorial correction.

A law may supply its partial derivatives with respect to its reactants and modifiers. If every law of a network does, the mean-field formulation assembles the analytic Jacobian $`\mathbf{S}\,\partial\mathbf{J}/\partial\mathbf{c}`$. Otherwise it supplies the sparsity pattern for finite differences. See [Jacobians](Jacobians.md).

Examples in the material models:

| Law | Form | Where |
|---|---|---|
| helium-pressure corrected emission | $`c_m\exp\!\big(\min(-\ell_m\Delta E/k_BT,0)\big)`$, with $`\ell_m`$ from the helium in cavities and the total vacancy content | vacancy emission, EUROFER-97 |
| quasi-steady helium uptake | $`c_h\sum_m K^{\mathrm{He}V}_m c_m`$, with the free helium $`c_h`$ at quasi-steady state | helium in cavities, EUROFER-97 |
| gated loop pairs | $`c_ac_b`$, switched off when either loop population falls below a floor | loop coarsening, EUROFER-97 |
| upwind growth and shrinkage | the face velocity $`\alpha M\gamma(1/R_{\mathrm{cr}}-1/R)`$, with $`R_{\mathrm{cr}}`$ a ratio of moments of the whole distribution | Hillert grain growth |
| storage and dynamic recovery | $`k_1\sqrt{\rho}\,\dot\gamma`$ and $`k_2(\dot\gamma)\,\rho\,\dot\gamma`$ | Kocks–Mecking hardening, crystal plasticity |

## Reading what is not consumed

Three mechanisms extend what a law can read without changing the stoichiometry.

| Mechanism | What the law reads |
|---|---|
| modifiers | named states, member by member |
| whole families | every state of a family, for an aggregate such as a total or a peak |
| auxiliary variables | unknowns that are not populations, by name |

### Modifiers as catalytic states

A modifier is a state that the rate law reads but the transition does not consume. It has no entry in the column of $\mathbf{S}$. In chemical terms it is a catalyst.

The Kocks–Mecking network of the crystal-plasticity model is the example. Athermal storage creates dislocation line at the rate $`k_1\sqrt{\rho}\,\dot\gamma`$, and nothing is consumed. Storage is therefore an inflow,

```math
\varnothing\longrightarrow\rho
```

whose rate law reads the density $\rho$ through a modifier. Dynamic recovery, $`k_2(\dot\gamma)\,\rho\,\dot\gamma`$, is an outflow with $\rho$ as its reactant. In the Orowan network of the same model, multiplication of mobile dislocations is an inflow to the mobile density of each slip system that reads that density as a modifier, $`c_{\mathrm{mult}}\sqrt{F}\,\rho_M v`$, with $F$ the forest density.

Declaring the density as a modifier keeps the rate law apart from the stoichiometry: the column of $\mathbf{S}$ holds only the stored line, $+1$ at $\rho$, while the law reads $\sqrt{\rho}$, which no mass-action form of a reactant can give. These networks conserve nothing; line length is created and destroyed.

### Whole families

A law may name state families it reads whole. The analytic Jacobian treats these reads as frozen, which gives an approximate Newton matrix. The sparsity pattern of the finite-difference Jacobian includes every state of a family that is read whole.

### Auxiliary variables

A law may name auxiliary variables. With auxiliary variables the Jacobian is by finite differences on the declared sparsity. Only the plain mean-field formulation carries them.

## Held inputs

Some rates depend on a quantity that the network neither evolves nor computes: it is supplied from outside and is constant over a step. The crystal-plasticity model is the example.

The stress update of its kernel solves for the elastic strain and the lattice rotation at frozen densities. The dislocation densities then evolve with the slip rates of that solve. The slip rates are therefore an input held over the step. The model's `HeldInput` carries them: the slip rates $`\dot\gamma_\alpha`$ for the Kocks–Mecking law, and the velocities $`v_\alpha=\lvert\dot\gamma_\alpha\rvert/(\rho_M b)`$ at the start of the step for the Orowan law.

Within one step the network is an ordinary network with fixed coefficients. The caller sets the held values between steps. In these networks the kernel is the constant 1 and the whole rate is in the rate law, because the rate reads the held values.

`HeldInput` is a class of the model, not of the engine. By the promotion rule it stays there until a second model needs it. The comparable engine mechanism for a discrete-time map is the step hook, which sets parameters before each step ([Discrete-time maps](Discrete-Time-Maps.md)).

The Orowan network also shows the convention for identical reactants: its annihilation transition is mobile + mobile $\to\varnothing$ with the flux $`\tfrac12\,c_{\mathrm{ann}}\,d_{\mathrm{ann}}\,\rho_M^2\,v`$, where the factor $\tfrac12$ is written in the declaration.

## Units

A kernel may declare a unit. For a mass-action transition the engine then checks that the flux $K\prod c$ has the unit of population per time of every family the transition changes. The check does not cover other rate laws.

## In the code

| Object | File |
|---|---|
| `RateLaw`, `MASS_ACTION`, `NONNEGATIVE_MASS_ACTION` | `aimms/engine/network/rate_law.py` |
| `RateKernel`, `RateKernel.constant`, `RateKernel.tabulated` | `aimms/engine/network/rate_kernel.py` |
| reactants, products and modifiers of a transition | `aimms/engine/network/transition.py` |
| the flux $K\phi$ and the Jacobian | `aimms/engine/formulation/mean_field_rate_equations.py` |
| the falling factorial | `aimms/engine/formulation/stochastic_jump_process.py` |
| the pair kernel $2\alpha$ and $\alpha$ | `validation/benchmarks/constant_kernel_coagulation.py` |
| modifiers, held inputs, the factor $\tfrac12$ written in the declaration | `material_models/continua/polycrystal_plasticity/model/network_declaration.py` |
| tabulated kernels, whole-family laws, gated laws | `material_models/microstructure/mean_field_cluster_dynamics/eurofer97/model/production_network.py` |
| the unordered-pair convention for cluster coalescence | `material_models/classes/radiation_damage/vocabulary/transition_families.py` |
| laws that read the whole size distribution, or an auxiliary variable | `material_models/networks/polycrystal_boundary_network_vertex_dynamics/model/mean_field_grain_growth.py` |

Usage: [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md), [Declaring a network](Declaring-a-Network.md).

## Tested by

| Test | What it checks |
|---|---|
| `test_self_interaction_consumes_two` in `validation/tests/test_mean_field_rate_equations.py` | the $-2$ of a reactant listed twice |
| `test_custom_rate_law_and_modifier`, `test_rate_law_reading_a_whole_family`, `test_time_dependent_kernel_is_evaluated_at_each_call` (same file) | a custom law, a modifier, a whole-family read, a time-dependent kernel |
| `test_analytic_jacobian_matches_finite_differences_and_sparsity` (same file) | the law derivatives |
| `test_propensities_count_reactant_tuples` in `validation/tests/test_stochastic_jump_process.py` | the combinatorial propensities |
| `test_smoluchowski_total_number_and_landmarks` in `validation/tests/test_benchmarks.py` | the pair convention against Smoluchowski's exact solution |
| `test_kernel_with_wrong_unit_is_a_dimension_error`, `test_negative_kernel_is_rejected` in `validation/tests/test_network_declaration.py` | the unit check and the sign of a kernel |
| `test_kocks_mecking_declaration_equals_the_kernel`, `test_orowan_declaration_equals_the_kernel` in `test_kinetics_declaration.py` | the held-input networks against the C++ kernel |

## Read more

- The specification, "Four kinds of transition" and the finding "Not every flux is mass action": `docs/ENNDS Architecture/GSD_Strategy_Architecture_and_Integration.tex`.
- The framework paper, "Rate kernels and rate laws" in `concepts.tex`.
- The stochastic paper, Section 3.1: `docs/Papers/stochastic_dynamics/stochastic_dynamics.tex`.
- The crystal-plasticity paper: `docs/Papers/polycrystal_elastoviscoplastic_crystal_plasticity/`.

Literature, quoted from `docs/Papers/stochastic_dynamics/stochastic_dynamics.bib`:

- M. von Smoluchowski, "Versuch einer mathematischen Theorie der Koagulationskinetik kolloider Lösungen", *Zeitschrift für Physikalische Chemie* 92U (1918) 129–168 (received 1916; often cited as 1917), doi:10.1515/zpch-1918-9209.
- A. H. Marcus, "Stochastic coalescence", *Technometrics* 10 (1968) 133–143, doi:10.1080/00401706.1968.10490541.
- A. A. Lushnikov, "Coagulation in finite systems", *Journal of Colloid and Interface Science* 65 (1978) 276–285, doi:10.1016/0021-9797(78)90158-3.
