# Size-space reduction

A state family with a long index axis, such as a cluster-size ladder of $10^4$ to $10^5$ sizes, gives one equation per size. This page covers how the engine shortens such an axis with bins that carry moments, what that reduction keeps exact, why the sources do not take a Fokker–Planck limit, and what happens at a truncated upper boundary. The reduction applies to any index axis; the engine calls it an index, and the radiation-damage models call it a size. The notation is that of [The state-transition network](The-State-Transition-Network.md).

## Discrete sizes

A family $`X_n`$, $n=1,\ldots,N$, has populations $`c_n(t)`$. The declared network gives the exact rate of every size,

```math
\frac{dc_n}{dt}=f_n(\mathbf{c})=\left(\mathbf{S}\,\mathbf{J}(\mathbf{c})\right)_n
```

This is the discrete system. It is the reference for everything below.

## Bins with moments

The axis $1,\ldots,N$ is split into a **discrete prefix** $`1,\ldots,n_d`$, kept size by size, and **geometric bins** $`\mathcal{B}_k=\lbrace n: s_k\le n\lt s_{k+1}\rbrace`$ above it. The bin edges follow

```math
\begin{gathered}
s_0=n_d+1, \\
s_{k+1}=\min\left(\max\left(\lfloor r\,s_k\rfloor,\ s_k+1\right),\ N+1\right), \\
r=\max\left[\left(N/n_d\right)^{1/n_{\mathrm{bins}}},\ 1.01\right]
\end{gathered}
```

| Symbol | Meaning |
|---|---|
| $N$ | the largest index of the full axis (`n_max`) |
| $`n_d`$ | the length of the discrete prefix (`n_discrete`) |
| $`n_{\mathrm{bins}}`$ | the target number of bins |
| $r$ | the bin ratio |
| $`\Delta_k=s_{k+1}-s_k`$ | the width of bin $k$; the rule keeps at least one integer per bin |

Each bin carries $P$ moments, with $P=1$, 2 or 3:

```math
\mu_k^{(p)}(t)=\sum_{n\in\mathcal{B}_k}n^p\,c_n(t),\qquad p=0,\ldots,P-1
```

$`\mu_k^{(0)}`$ is the number of members in the bin and $`\mu_k^{(1)}`$ is their content. The number of unknowns of the family falls from $N$ to $`n_d+P\,n_{\mathrm{bins}}`$.

## Reconstruct, evaluate, project

At every evaluation of the right-hand side the reduction does three things.

1. **Reconstruct.** Rebuild the populations $`c_n`$ on the full axis from the moments, under an intra-bin closure.
2. **Evaluate.** Compute the exact per-size rates $`f_n`$ of the full network, with the unaveraged kernels.
3. **Project.** Sum the rates onto the moments:

```math
\frac{d\mu_k^{(p)}}{dt}=\sum_{n\in\mathcal{B}_k}n^p\,f_n
```

The sizes of the discrete prefix are copied unchanged in steps 1 and 3.

No bin-averaged rate constant and no inter-bin flux is introduced. The full network's transitions, kernels and rate laws are used as declared. The EUROFER-97 paper describes this as a Galerkin projection of the exact discrete residual: the bins enter only through the test functions $n^p$ of step 3 and the trial functions of step 1. The closure is the only approximation.

## The closures

| Closure | $P$ | Reconstruction inside bin $k$ |
|---|---|---|
| `constant` | 1 | $`c_n=\mu_k^{(0)}/\Delta_k`$ |
| `linear` | 2 | $`c_n=\phi_{k,0}(n)\,\mu_k^{(0)}+\phi_{k,1}(n)\,\mu_k^{(1)}`$, the linear dual basis |
| `lognormal` | 3 | a log-normal profile in $n$ whose parameters come from the three moments |

**The linear dual basis.** $`\phi_{k,0}`$ and $`\phi_{k,1}`$ are the linear functions on the integers of the bin that satisfy

```math
\sum_{n\in\mathcal{B}_k}n^p\,\phi_{k,q}(n)=\delta_{pq},\qquad p,q\in\lbrace0,1\rbrace
```

so each returns its own moment and annihilates the other. In closed form,

```math
\phi_{k,0}(n)=\frac{S_2-S_1\,n}{\mathcal{N}_k},\qquad\phi_{k,1}(n)=\frac{\Delta_k\,n-S_1}{\mathcal{N}_k}
```

with $`S_1=\sum_{n\in\mathcal{B}_k}n`$, $`S_2=\sum_{n\in\mathcal{B}_k}n^2`$ and $`\mathcal{N}_k=\Delta_kS_2-S_1^2`$. The reconstruction reproduces both moments exactly. Negative reconstructed values are then clamped to zero, which breaks exact moment preservation for strongly skewed bins. A bin of unit width is assigned its single size, $`c_{s_k}=\mu_k^{(0)}`$.

**The log-normal closure.** With $\bar n=\mu^{(1)}/\mu^{(0)}$ and $\overline{n^2}=\mu^{(2)}/\mu^{(0)}$,

```math
\sigma^2=\ln\frac{\overline{n^2}}{\bar n^{\,2}},\qquad m=\ln\bar n-\tfrac12\sigma^2,\qquad c_n\propto\frac1n\exp\left[-\frac{(\ln n-m)^2}{2\sigma^2}\right]
```

normalized so that the reconstructed values sum to $`\mu_k^{(0)}`$. In the monodisperse limit, where the ratio is 1, the code falls back to the linear closure.

**Accuracy.** For a distribution and a kernel that are smooth on the scale of a bin, the linear closure has a truncation error of order $(r-1)^3$. The EUROFER-97 paper quotes a per-bin rate-constant error of about 12 % at $r=2$ and 1.5 % at $r=1.5$, and recommends $r$ between 1.5 and 2.

## What the reduction conserves

The projection sums the exact per-size rates. For any weight that is affine in the index within a bin, $`w_n=a_k+b_k\,n`$,

```math
\sum_{n\in\mathcal{B}_k}w_n\,c_n=a_k\,\mu_k^{(0)}+b_k\,\mu_k^{(1)}
```

so the conserved total is an exact linear function of the reduced unknowns, and its rate is the exact rate of the full network. The engine builds the reduced weight vector this way:

| Weight inside every bin | Reduced weights | Needs |
|---|---|---|
| constant, $`w_n=a_k`$ | $`a_k`$ on $`\mu_k^{(0)}`$ | any closure |
| affine, $`w_n=a_k+b_k\,n`$ | $`a_k`$ on $`\mu_k^{(0)}`$, $`b_k`$ on $`\mu_k^{(1)}`$ | $P\ge2$ |
| anything else | none: the residual of that law is not reported | |

A count ($`w_n=1`$) and an index-weighted content ($`w_n=n`$) are both of this kind. The accumulators are carried unchanged, so the residual is reported as for the full system. See [Conservation laws](Conservation-Laws.md).

## The Fokker–Planck limit is not taken

A Fokker–Planck treatment replaces the discrete equation by a drift–diffusion operator in size space. That requires the populations and the rates to be smooth in $n$. The EUROFER-97 paper notes that this is what fails at small sizes, where binding energies are irregular, and that matching a discrete core to a continuum tail repairs it at the cost of an interface condition.

The bin-moment reduction and its source do not take that limit. The tail remains the discrete master equation, and only the dimension of the state vector is reduced. No drift or diffusion coefficient in size space appears in the reduction.

The engine offers the other route separately: `ContinuumIndexPartition` keeps a discrete core and carries the states above a boundary as a Fokker–Planck density, with the interface condition the paper describes (see [Hybrid execution](Hybrid-Execution.md)). It is a different formulation, not a closure of the bins, and no material model uses it yet.

The same paper places the scheme among the other grouping methods. Conventional grouping integrates the master equation over a bin and closes the inter-bin fluxes with bin-averaged rate constants. Here the rates are evaluated at the physical sizes. The cost is a sweep over the full size range at each right-hand side.

## A truncated upper boundary

A size axis ends at $N$. A transition whose product would lie beyond $N$ has no product state.

**In a declared network.** Such a member is inadmissible. With `inadmissible="exclude"` it is dropped when the network is built, and it is not suppressed at run time. Content therefore cannot leave through the top of the axis, and every declared law stays structurally conserved. The price is that growth beyond $N$ is not represented. A result depends on $N$ once the distribution reaches the top.

The coagulation benchmark shows the safe case. With $N=200$ the truncated tail at $t=4T$ is below $`10^{-19}\,\nu_0`$, so the exact solution of the infinite ladder applies.

**In the EUROFER-97 production kernel.** Long loop-coarsening runs leak content across the upper size boundary when the loop distribution outgrows the axis. The leak appears in the kernel's Frenkel-pair residual $`\delta_{\mathrm{FP}}`$ (defined in [Conservation laws](Conservation-Laws.md)). The record in `docs/development_plans/applications/IMPLEMENTATION_PLAN.md` gives two cases, both with the emitted monomer returned:

| Case | Axis lengths $I=V=1000$ and $3000$ compared | Reading |
|---|---|---|
| im5vm2 at 0.01 s | the two runs agree to $10^{-6}$ | the boundary is not involved |
| loop coarsening at 0.01 dpa | $`\delta_{\mathrm{FP}}=6.9\times10^{-3}`$ at 1000 and $3.9\times10^{-3}$ at 3000 | the run is not converged in the domain size |

Here $I$ and $V$ are the lengths of the SIA and vacancy size axes. In the second case the SIA concentrations at the top of the axis are about $10^{-12}$, and the mean size of the ½⟨111⟩ loops grows from 197 to 445 with the axis.

**The rule.** Check $`\delta_{\mathrm{FP}}`$ against the axis length. A residual that changes when the axis is lengthened is boundary leakage. A residual that does not change has another cause: the frozen im5vm2 residual of $1.24\times10^{-2}$ was unchanged to five digits between an axis of 1000 and one of 3000, and its cause was a lost monomer, not the boundary.

**Changing the bins during a run.** The production driver can double the size domain and re-derive the bin edges. Its record notes that reconstructing and re-projecting onto the new bins is not conservative, because the clamp of the linear closure adds mass. It instead splits each old bin across the new bins it overlaps, by overlap fraction, with both moments on the same weights, which conserves $\sum\mu^{(0)}$ and $\sum\mu^{(1)}$ to round-off.

## In the code

| Object | File |
|---|---|
| `BinMomentReduction` (`reconstruct`, `project`, `moments_of`), `build_bins`, the three closures | `aimms/engine/formulation/state_reduction/bin_moment_reduction.py` |
| `ReducedMeanFieldSystem`, the reduced conservation weights | `aimms/engine/formulation/state_reduction/reduced_mean_field_system.py` |
| `MeanFieldRateEquations(reductions=...)` | `aimms/engine/formulation/mean_field_rate_equations.py` |
| exclusion of members beyond the axis | `aimms/engine/network/graph_state_network.py` |
| the EUROFER-97 graph with `equations="bin_moment"` | `material_models/microstructure/mean_field_cluster_dynamics/eurofer97/model/network_declaration.py` |
| the production equations, and the domain doubling | `production_network.py`, `production_run.py` |

A reduced system has no analytic Jacobian, and it does not carry auxiliary variables. The reduction needs a family with one axis whose length is the reduction's `n_max`.

Usage: [Mean-field formulation](Mean-Field-Formulation.md). Numerical methods: [Stiff integration](Stiff-Integration.md), [Jacobians](Jacobians.md).

## Tested by

| Test | What it checks |
|---|---|
| `test_engine_bin_moment_reduction_reproduces_frozen_bitwise` in `validation/tests/microstructure/mean_field_cluster_dynamics/eurofer97/test_radcluster_migration.py` | the engine's reduction against the frozen source's, for the three closures |
| `test_bin_moment_rhs_matches_radcluster_reconstruct_walk_project` (same file) | the reduced right-hand side against the source's reconstruct, walk and project |
| `test_bin_moment_without_bins_equals_discrete` in `test_production_equations.py` | the bin-moment equations without bins against the discrete equations |
| `test_frenkel_pair_and_helium_residuals` (same file) | $`\delta_{\mathrm{FP}}`$ and $`\delta_{\mathrm{He}}`$ |
| `test_coagulation_excludes_members_beyond_largest_size` in `validation/tests/test_benchmarks.py` | exclusion at a truncated axis |

The first two tests need the frozen RadCluster snapshot and skip without it.

## Read more

- The EUROFER-97 paper, "ODE System Size Reduction" and "Relation to Other Grouping Schemes": `docs/Papers/eurofer97_cluster_dynamics/text/bin_moments.tex`; the closure, its Galerkin setting and its truncation error: `supp_bin_closure.tex`.
- [EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md) in this wiki.
- The framework paper, the MF–DET paragraph of `concepts.tex`.
- The record of the boundary leakage (made in ENNDS before the freeze): `docs/development_plans/applications/IMPLEMENTATION_PLAN.md`, "Finding: the Frenkel-pair residual".
- The model card: `material_models/microstructure/mean_field_cluster_dynamics/eurofer97/APPLICATION.md`.

Literature, quoted from `docs/Papers/eurofer97_cluster_dynamics/bibliography/ClusterDynamicsRefs.bib`:

- M. Kiritani, "Analysis of the clustering process of supersaturated lattice vacancies", *Journal of the Physical Society of Japan* 35 (1973) 95–107, doi:10.1143/JPSJ.35.95.
- M. R. Hayns, "On the group method for the approximate solution of a hierarchy of rate equations describing nucleation and growth kinetics", *Journal of Nuclear Materials* 59 (1976) 175–182, doi:10.1016/0022-3115(76)90132-X.
- S. I. Golubov, A. M. Ovcharenko, A. V. Barashev and B. N. Singh, "Grouping Method for the Approximate Solution of a Kinetic Equation Describing the Evolution of Point-Defect Clusters", *Philosophical Magazine A* 81 (2001) 643–658, doi:10.1080/01418610108212164.
- T. Jourdan, G. Bencteux and G. Adjanor, "Efficient simulation of kinetics of radiation induced defects: A cluster dynamics approach", *Journal of Nuclear Materials* 444 (2014) 298–313, doi:10.1016/j.jnucmat.2013.10.009.
- A. A. Kohnert and B. D. Wirth, "Grouping techniques for large-scale cluster dynamics simulations of reaction diffusion processes", *Modelling and Simulation in Materials Science and Engineering* 25 (2017) 015008, doi:10.1088/1361-651X/25/1/015008.
