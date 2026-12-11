# EUROFER 97 cluster dynamics: theory

The model describes EUROFER 97, a reduced-activation ferritic-martensitic steel (body-centered cubic), under fission or fusion neutron irradiation. Its unknowns are the concentrations of self-interstitial (SIA) clusters and dislocation loops, vacancy clusters and cavities, and helium, and its questions are how the loop and cavity populations evolve and how much the material swells. It is a uniform (0-D) mean-field model (MF-DET) in the RadCluster lineage. The model page is [EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md). The code is in `material_models/microstructure/mean_field_cluster_dynamics/eurofer97/`. The theory below follows the paper *Graph-based cluster dynamics for irradiated materials* (`docs/Papers/eurofer97_cluster_dynamics/`, submitted to J. Nucl. Mater., 2026). Where the paper and the code differ, both are given.

## Bin-moment Jacobian and the production solver

The production bin-moment system uses a sparse Jacobian. A coarsening kernel samples a bin’s mean size at the nearest integer, giving a staircase as the distribution crosses a half-integer. The analytic-Jacobian configuration therefore differences the affected coarsening columns for the Newton solve. Automatic selection uses KLU when the build and the model support it, and otherwise uses GMRES with the Woodbury correction. On the reported smoke case to 2 dpa, the first KLU run took 55.6 s versus 512.6 s, with agreement within 1.3 × 10⁻⁵ on every reported observable. These timings refer to that preset and build. PR #176

## State and variables

All concentrations are atomic fractions and time is in seconds. The paper declares one population per polarity, so the evolved populations are:

| Symbol | Meaning | Range |
|---|---|---|
| $`c_n`$ | SIA clusters and loops of $n$ interstitials | $`n=1,\ldots,N_I`$ |
| $`c_{m,\ell}`$ | cavities of $m$ vacancies holding $\ell$ helium atoms: voids for $\ell=0$, bubbles for $\ell\ge1$ | $`m=1,\ldots,N_V`$, $`0\le\ell\le\ell_{\max}(m)`$ |
| $`c_h`$ | free (matrix) helium | one value |

Each state carries a signed defect content: $`q(I_n)=+n`$, $`q(V_m\mathrm{He}_\ell)=-m`$ and $q(\mathrm{He})=0$. The helium ladder of a cavity is bounded by a saturation rule:

```math
\ell_{\max}(m)=\left\lfloor \alpha_{\mathrm{He}}\,m^{2/3}\right\rfloor ,\qquad \alpha_{\mathrm{He}}\in[1.5,2.0]
```

The paper gives a range for $`\alpha_{\mathrm{He}}`$; the workbook sets 1.7.

**SIA mobility.** SIA clusters with $`n\le i_{\rm mobile}`$ are mobile: they move in 3D for $`n\lt 4`$ and glide in 1D along $\langle111\rangle$ for $n\ge4$. Larger SIA clusters are sessile loops. Vacancy clusters with $`m\le v_{\rm mobile}`$ move in 3D. Larger cavities change size only by absorbing or emitting monomers. The default cutoffs are $`i_{\rm mobile}=v_{\rm mobile}=5`$.

**Two SIA loop populations in the code.** The code divides the SIA axis into two populations. `bulk-111` holds the glissile $\tfrac12\langle111\rangle$ loops and the small mobile clusters (engine family `SIA`). `bulk-100` holds the sessile $\langle100\rangle$ loops from `n_loop_min` (default 4) up (family `SIA100`). The split is switched by `sia_loop_split`. With it on, content moves from the first population to the second by the loop-conversion kernels described below.

**Production declaration.** The production declaration (`model/production_network.py`) has the families `SIA[n]`, `VAC[m]` and `helium_in_cavities`, plus two accumulator families, `SIA_beyond_grid` and `VAC_beyond_grid`. The accumulators hold the defect content of products that fall beyond the end of the size axis.

**Size of the state.** The defaults are $`N_I=80\,000`$ and $`N_V=20\,000`$. In the `bin_moment` representation, sizes beyond `i_discrete` (100) and `v_discrete` (5) are carried as two moments per bin (see Numerical formulation).

## Governing equations

Every population is advanced by one vector rate equation over the edges $e$ of the reaction admissibility graph:

```math
\frac{d\mathbf{c}}{dt}=\mathbf{G}+\mathbf{S}\,\mathbf{J}(\mathbf{c})-\mathbf{D}\,\mathbf{c},\qquad \mathbf{D}=\mathrm{diag}(\mathcal{D}_1,\ldots,\mathcal{D}_{|V|})
```

The terms are:

- $\mathbf{G}$ is the cascade source.
- $\mathbf{S}$ is the stoichiometric matrix. Its column $e$ holds the changes that one firing of edge $e$ makes to the populations.
- $\mathbf{J}$ is the vector of edge fluxes.
- $`\mathcal{D}_v`$ is the first-order loss of vertex $v$ to unresolved fixed sinks.

An edge has at most two reactants. Its flux is $`J_e=k_e\,c_v`$ for a unary edge, $`k_e\,c_vc_w`$ for a binary edge, and $`k_e\,c_v^2`$ for identical reactants. Here $`k_e`$ is the rate kernel of the edge. In the engine's notation this is $`J_e=K_e\,\phi_e`$ with $`\phi_e=\prod_{v\in e}\max(c_v,0)`$ (see [Rate laws](Rate-Laws.md)).

**Physical processes.** The paper labels the processes P1 to P8:

| Label | Reaction | Flux |
|---|---|---|
| P1, P2i | $`I_n+V_{m,\ell}\to`$ survivor: $`I_{n-m}`$ if $`n\gt m`$, $`V_{m-n,\ell}`$ if $`m\gt n`$ (P1 is $n=m=1$) | $`\mathcal{K}^{ic}_{n,m}\,c_nc_{m,\ell}`$ |
| P2v | $`V_{m',0}+V_{m,\ell}\to V_{m+m',\ell}`$, $`m'\le v_{\rm mobile}`$ | $`\tfrac12\mathcal{K}^{vv}_{m',m}\,c_{m',0}c_{m,\ell}`$ |
| P2h | $`\mathrm{He}+V_{m,\ell}\to V_{m,\ell+1}`$, $`\ell\lt \ell_{\max}(m)`$ | $`A_{\rm sph}m^{1/3}\omega_h^{\rm eff}\,c_hc_{m,\ell}`$ |
| P3 | $`I_{n'}+I_{n''}\to I_{n'+n''}`$, $`n',n''\le i_{\rm mobile}`$ | $`\tfrac12\mathcal{K}^{ii}_{n',n''}\,c_{n'}c_{n''}`$ |
| P4 | loss to dislocations, grain (lath) boundaries and precipitates | $`\mathcal{D}_\alpha c_\alpha`$, mobile species only |
| P5i | $`I_n\to I_{n-1}+I_1`$ | $`\varepsilon_i(n)\,c_n`$ |
| P5v | $`V_{m,\ell}\to V_{m-1,\ell}+V_{1,0}`$ | $`\varepsilon_v(m,\ell)\,c_{m,\ell}`$ |
| P5h | $`V_{m,\ell}\to V_{m,\ell-1}+\mathrm{He}`$ | $`\varepsilon_h(m,\ell)\,c_{m,\ell}`$ |
| P6 | the 1D glide limit of the P2i kernel | carried on the P2i edge |
| P7 | trap mutation, $`\mathrm{He}_\ell V_m\to\mathrm{He}_\ell V_{m+1}+I_1`$ | $`\Gamma_{\rm TM}(m,\ell)\,c_{m,\ell}`$ |
| P8 | radiation re-solution, $`\mathrm{He}_\ell V_m\to\mathrm{He}_{\ell-1}V_m+\mathrm{He}`$ | $`b_0\dot\phi\,\ell\,c_{m,\ell}`$ |

The factor $\tfrac12$ on the coalescence of like-polarity clusters counts each pair of reactants once.

**The SIA balance.** For example, written out for one size $n$ (paper, Supplementary Material):

```math
\begin{aligned}
\frac{dc_n}{dt}={}&G_n+\frac12\sum_{n'=1}^{\min(n-1,\,i_{\rm mobile})}\mathcal{K}^{ii}_{n',n-n'}c_{n'}c_{n-n'} \\
&-c_n\sum_{n'=1}^{i_{\rm mobile}}\mathcal{K}^{ii}_{n,n'}c_{n'} \\
&+\varepsilon_i(n+1)\,c_{n+1}-\varepsilon_i(n)\,c_n\,\delta_{n\ge2}\\
&+\sum_{m'=1}^{v_{\rm mobile}}\mathcal{K}^{vi}_{m',n+m'}c_{m',0}\,c_{n+m'} \\
&-\sum_{m'=1}^{v_{\rm mobile}}\mathcal{K}^{vi}_{m',n}c_{m',0}\,c_n \\
&-\sum_{m=1}^{N_V}\mathcal{K}^{ic}_{n,m}c_n\bar c_m-\mathcal{D}_i(n)\,c_n\\
&+\delta_{n,1}\sum_{m=1}^{N_V}\sum_{\ell=1}^{\ell_{\max}(m)}\Gamma_{\rm TM}(m,\ell)\,c_{m,\ell}
\end{aligned}
```

The symbols are:

- $`\bar c_m=\sum_{\ell}c_{m,\ell}`$ is the total concentration of cavities of size $m$.
- $`\mathcal{K}^{vi}_{m,n}\equiv\mathcal{K}^{ic}_{n,m}`$ is the same capture kernel read from the vacancy side.

The cavity and helium balances are assembled in the same way from the table. They are written out in `docs/Papers/eurofer97_cluster_dynamics/text/rag_implementation_details.tex`.

**Conservation.** The paper states two exact identities, which the code monitors as diagnostics rather than imposing. Define:

- $`S_I=\sum_n n\,c_n`$, the SIA content of clusters and loops;
- $`S=\sum_m m\,\bar c_m`$, the vacancy content of cavities;
- $`\Delta J^{\rm fix}_\alpha`$, the cumulative content of species $\alpha$ delivered to the fixed sinks.

The two identities are then:

```math
\begin{gathered}
S(t)-S_I(t)-\Delta J^{\rm fix}_i(t)+\Delta J^{\rm fix}_v(t)=S(0)-S_I(0), \\
\frac{dS_{\rm He}}{dt}=G_{\rm He}-\mathcal{D}_h c_h-\mathcal{D}_{\rm vac}\sum_{m\le v_{\rm mobile}}\sum_\ell \ell\,c_{m,\ell}
\end{gathered}
```

Here $`S_{\rm He}=c_h+\sum_{m,\ell}\ell\,c_{m,\ell}`$ is the total helium. The engine form of the first identity is the signed defect content of the production declaration,

```math
Q=\sum_n n\,c^I_n-\sum_m m\,c^V_m+R_I-R_V ,
```

where $`R_I`$ and $`R_V`$ are the two beyond-grid reservoirs. Production and the fixed sinks change $Q$; no other transition does. Both conservation laws are accumulator rows of $\mathbf{S}$. The residuals are reported as $`\delta_{\rm FP}`$ and $`\delta_{\rm He}`$ (see [Conservation laws](Conservation-Laws.md)).

**Co-growth window.** Loops and cavities can grow together only while the ratio $`x=\Phi_V/\Phi_I`$ of the mobile vacancy flux to the mobile SIA flux lies in a window. The fluxes are $`\Phi_I=\sum_{n\le i_{\rm mobile}}nD_nc_n`$ and $`\Phi_V=\sum_{m\le v_{\rm mobile}}mD_mc_{m,0}`$, and the window is

```math
\begin{gathered}
1+\varepsilon_{m,\ell}-\gamma_v\lt x\lt Z_i^{\rm loop}+\gamma_i, \\
\gamma_i=\frac{f_i^{\rm cl}}{1-f_i^{\rm cl}}\frac{k_I^2}{k_L^2},\quad
\gamma_v=\frac{f_v^{\rm cl}}{1-f_v^{\rm cl}}\frac{k_V^2}{k_C^2}
\end{gathered}
```

The symbols are:

- $`\varepsilon_{m,\ell}`$ is the reduced thermal emission flux of the cavity;
- $`f^{\rm cl}_{i,v}`$ are the fractions of SIAs and vacancies that the cascade produces already clustered;
- $`k^2_{I,V,L,C}`$ are the total interstitial, total vacancy, loop and cavity sink strengths.

The derivation is in `supp_growth_conditions.tex`.

## Rate laws, constitutive laws and parameters

All kernels are written as reaction frequencies $`\omega_\alpha=D_\alpha/a^2`$, where $a$ is the lattice parameter and $`D_\alpha`$ is the diffusivity of species $\alpha$. They are in atomic-fraction units: a volumetric rate is divided by the atomic volume $\Omega$. The code computes every kernel once at setup, in `model/rate_kernels.py` and `binding_energies.py`, and the declaration derives no rate of its own.

**Diffusion-limited kernels (3D).** The kernels for capture by cavities and loops, and for two mobile clusters meeting, are

```math
\begin{gathered}
\mathcal{K}^{\rm void}_{\alpha,m}=A_{\rm sph}\,m^{1/3}\,\omega_\alpha, \\
\mathcal{K}^{\rm loop}_{i,n}=A_{\rm loop}\,n^{1/2}Z_i^{\rm loop}\omega_i, \\
\mathcal{K}^{\rm loop}_{v,n}=A_{\rm loop}\,n^{1/2}\omega_v,
\end{gathered}
```

```math
\begin{gathered}
\mathcal{K}^{ab}_{s,s'}=8\pi(\xi_s+\xi_{s'})(\omega^{\rm eff}_s+\omega^{\rm eff}_{s'}), \\
\mathcal{K}_{iv}=4\sqrt3\,\pi(\omega_i+\omega_v)\approx 21.8\,\omega_i
\end{gathered}
```

The symbols are:

- $`\xi_s=(3s/8\pi)^{1/3}`$ is the capture radius in units of $a$.
- $\omega^{\rm eff}$ is the 3D-equivalent frequency. For a 1D glider it is one third of its glide frequency, $`\omega^{\rm eff}_n=\omega^{1D}_n/3`$.
- $`A_{\rm loop}=8\sqrt{\pi/\sqrt3}\approx10.78`$.

In the network declaration, the coalescence kernel of like-polarity clusters is

```math
K_{n,n'}=\frac{8\pi(\xi_n+\xi_{n'})(D_n+D_{n'})}{\Omega^{2/3}},
```

where $`D_n`$ is zero for sessile sizes.

**The value of $`A_{\rm sph}`$ differs between the sources.** The workbook, the code and the paper's Table `tab:prefactors` use $`A_{\rm sph}=(48\pi^2)^{1/3}=7.818`$. The derivation in the paper's Supplementary Section on reaction rates writes $`A_{\rm sph}=(192\pi^2)^{1/3}\approx12.37`$ for $\Omega=a^3/2$, and notes that the value $(48\pi^2)^{1/3}$ corresponds to $\Omega=a^3$.

**Mixed 1D/3D capture of gliding clusters ($`4\le n\le i_{\rm mobile}`$).** The paper's closed form, the near-3D branch of the Trinkaus-Heinisch-Barashev-Golubov master curve, is

```math
\mathcal{K}^{\rm mixed}_{n,m}\simeq\frac{A_{\rm sph}\,m^{1/3}\,\omega^{\rm eff}_n}{\left[1+B_{\rm rot}(\ell_n/r_m)^2\right]^{1/2}},\qquad B_{\rm rot}=\frac29
```

Here $`\ell_n`$ is the glide flight length and $`r_m`$ is the cavity radius.

The code (`rate_kernels.py`, unchanged from RadCluster) evaluates a different form:

```math
K^{\rm eff}_{n,m}=\frac{A_{\rm sph}\,m^{1/3}\,\omega^{1D}_n}{1+B_{\rm rot}\hat L^2m^{-1/3}}
```

It uses $`B_{\rm rot}=(4/\pi)(8\pi/3)^{1/3}=2.627`$ and the workbook value $\hat L=L/a=1016$. The paper's parameter table instead lists $`B_{\rm rot}=2/9`$ and $\hat L=77$.

**Fixed sinks.** These are from the code's docstring:

```math
\mathcal{D}^d_\alpha=Z_\alpha\rho_d\,a^2\omega^{\rm eff}_\alpha,\qquad
\mathcal{D}^{gb}_\alpha=\frac{\pi^2D^{\rm eff}_\alpha}{d_g^2},\qquad
\mathcal{D}^p_\alpha=4\pi Z_p\rho_pr_pD^{\rm eff}_\alpha
```

The grain-boundary and precipitate sinks also carry the per-species biases `Z_gb_i`, `Z_gb_v`, `Z_p_i` and `Z_p_v`. The paper does not write these two sinks in closed form.

**Emission, trap mutation and re-solution.**

- **Emission** follows from detailed balance. The emission frequency is the capture kernel of the daughter cluster times a Boltzmann factor in the binding energy of the last defect:

  ```math
\begin{gathered}
\varepsilon_v(m,\ell)=A_{\rm sph}(m-1)^{1/3}\omega_v\,e^{-E^v_b(m,\ell)/k_BT}, \\
\varepsilon_h(m,\ell)=A_{\rm sph}m^{1/3}\omega_h\,e^{-E^{\rm He}_B(m,\ell)/k_BT}
\end{gathered}
  ```

  For SIA emission from a loop, $`A_{\rm sph}(n-1)^{1/3}`$ is replaced by $`A_{\rm loop}(n-1)^{1/2}`$.

- **Void binding energy.** The vacancy binding energy of a void is capillary with an atomistic correction:

  ```math
\begin{gathered}
E_b(m)=E^v_f-A_{\rm cap}\left[m^{2/3}-(m-1)^{2/3}\right]+A_{\rm void}(0)\,e^{-\lambda(m-1)}, \\
A_{\rm cap}=4\pi\gamma_sr_0^2,\quad r_0=(3\Omega/4\pi)^{1/3}
\end{gathered}
  ```

- **Bubble binding energy.** In a bubble, the binding energy gains the helium pressure work $`+P_{\rm He}(m,\ell)\,\Omega`$. The pressure comes from a virial equation of state with coefficients $`B_2`$ and $`B_3`$.

- **Trap mutation** is $`\Gamma_{\rm TM}=\nu_0\exp(-E_{\rm TM}/k_BT)`$.

- **Re-solution** is $`\Gamma_{\rm res}=b_0\dot\phi\,\ell`$, independent of temperature.

**Cascade source.** For $x=i,v$ (`RadClusterNovelty.tex`):

```math
G^x_1=\eta\dot d\,(1-f^x_{\rm cl}),\qquad G^x_n=\eta\dot d\,A_xn^{-s_x},\qquad\sum_n nG^x_n=\eta\dot d
```

Here $\eta$ is the cascade survival efficiency and $\dot d$ is the displacement rate. The sizes run up to a largest cascade cluster, 20 SIAs and 10 vacancies for fission and 50 and 20 for fusion.

**Loop character conversion and network loss.** The conversion kernels (Class V) transfer interstitial content from $\tfrac12\langle111\rangle$ to $\langle100\rangle$ loops by three routes:

- a thermally activated unary rotation weighted by the Dudarev driving force;
- a junction $`111_n+111_{n'}\to100_{n+n'}`$;
- absorption $`100_m+111_n\to100_{m+n}`$.

The network-loss kernels (Class VI) remove loops and immobile cavities by incorporation into the dislocation network. Their full forms are in `supp_reaction_rates.tex` and are not repeated here.

**Parameter values.** The values come from the workbook `parameters/input_parameters.xlsx` (sheets Production, Energetics, Diffusion, Dissociation and Reactions). `PARAMETER_OVERRIDES` can replace any symbol. The sources cited in the paper's table are largely first-principles: Fu, Willaime, Becquart, Olsson and others. Selected values:

| Quantity | Value | Note |
|---|---|---|
| $a$, $\Omega$ | 0.2867 nm, $1.18\times10^{-29}$ m³ ($a^3/2$) | bcc Fe |
| $`E^v_f`$, $`E^v_m`$ | 2.0 eV, 0.80 eV | DFT |
| $`E^i_f`$, $`E^i_m`$, $`E^{1D}_m`$ | 3.64 eV, 0.402 eV, 0.34 eV | DFT; the 1D value is a mid-range estimate |
| $`E^h_m`$, He-V binding (1st, 2nd He) | 0.0735 eV, 2.21 eV, 2.00 eV | Fu and Willaime 2005 |
| $`\nu_v`$, $`\nu_i`$, $`\nu_h`$ | $10^{13}$, $10^{13}$, $3\times10^{12}$ s⁻¹ | |
| $`\gamma_s`$ | 2.3 J/m² | DFT average |
| $`\rho_d`$, $`Z_i`$, $`Z_v`$ | $5\times10^{14}$ m⁻², 1.35, 1 | network sink |
| $`Z_i^{\rm loop}`$ | 1.181 | loop bias |
| $`d_g`$ | 1 µm | lath width |
| $`\rho_p`$, $`r_p`$ | $10^{20}$ m⁻³, 20 nm | single effective precipitate population |
| $\eta$; $`f^{\rm cl}_i`$, $`f^{\rm cl}_v`$ (fission) | 0.249; 0.124, 0.65 | Production sheet |
| $`b_0`$ | 0.01 (fission), 0.1 (fusion) dpa⁻¹ | the paper's table lists 1 dpa⁻¹ |
| $T$, $G$ | 603.15 K (330 °C), $10^{-7}$ dpa/s | BOR-60 condition S330 |

## Numerical formulation

**Size axes.** With `equations = "discrete"`, there is one equation per size. With `"bin_moment"`, the axis keeps discrete sizes up to `i_discrete` (or `v_discrete`) and continues with logarithmic bins. The bin edges are $`s_0=i_{\rm discrete}+1`$, $`s_{k+1}=\max(\lfloor rs_k\rfloor,s_k+1)`$ and $`r=\max[(I/i_{\rm discrete})^{1/I_{\rm bin}},1.01]`$. Each bin $`\mathcal{B}_k`$ carries two moments, $`\mu^{(0)}_k=\sum_{n\in\mathcal{B}_k}c_n`$ and $`\mu^{(1)}_k=\sum_{n\in\mathcal{B}_k}n\,c_n`$.

**Reconstruct, evaluate, project.** At every evaluation of the right-hand side, the code rebuilds $`c_n`$ inside each bin with a closure (`shape_function`: linear dual basis by default, or log-normal, or constant). It then evaluates the exact per-size equations and projects back onto the moments:

```math
\frac{d\mu^{(p)}_k}{dt}=\sum_{n\in\mathcal{B}_k}n^p\left(\frac{dc_n}{dt}\right)^{\rm full},\qquad p=0,1
```

Because the projection sums exact per-size rates, the conservation identities hold without modification, and the closure is the only approximation.

**Helium reduction.** The gas axis $\ell$ is collapsed in one of two ways:

- **Fission:** the decoupled inventory (case 2). The trapped helium is carried as one scalar, and the vacancy emission is corrected for the gas.
- **Fusion:** the fast-equilibration mean-field reduction (case 1). Each size carries $`\bar c_m`$ and the trapped inventory $`Q_m`$.

Free helium is quasi-steady by default (`he_kinetics`).

**Solver.** The production solver is C++. `model/stiff_ode_integration.cpp` passes the right-hand-side kernel of `rate_kernels.cpp` (`rhs_case2` for the declared case) to the AIMMS CVODE driver, `solvers/deterministic/ode/cvode`, through the C ABI `solvers/include/aimms/ode_kernel_abi.h`. The driver uses variable-order BDF with:

- GMRES and a Woodbury preconditioner (the default);
- or Jacobi, KLU, band or dense linear solvers;
- `rtol` $10^{-5}$ and `atol` $10^{-20}$.

**The Woodbury preconditioner.** It approximates the Jacobian as $\mathsf{T}+\mathsf{U}\mathsf{V}^{\mathsf{T}}$. $\mathsf T$ is banded with half-width $`b_w=\max(2i_{\rm mobile},2v_{\rm mobile})+1`$, and $\mathsf{U}\mathsf{V}^{\mathsf{T}}$ carries the dense columns of the $`i_{\rm mobile}+v_{\rm mobile}`$ mobile species. The system is solved through the Sherman-Morrison-Woodbury identity. Concentrations below `C_floor` ($10^{-25}$) are clamped before rates are evaluated. `solver_mode = "active_window"` integrates only a window that follows the growth front.

**Python specification.** The executable specification is the declared network integrated by the engine's stiff integrator. The locked reference is the Python BDF in `solvers/deterministic/ode/bdf`. See [Size-space reduction](Size-Space-Reduction.md), [Stiff integration](Stiff-Integration.md) and [Compiled kernels](Compiled-Kernels.md).

## Verification

The tests are in `validation/tests/microstructure/mean_field_cluster_dynamics/eurofer97/`, the locked references in `reference/`, and the check scripts in `scripts/`:

| Test | What it checks |
|---|---|
| `test_radcluster_migration.py` | The graph and layout against RadCluster's declaration (23 of 24 edges translated). The discrete right-hand side of im5vm2 ($I=V=1000$) against RadCluster's graph walker, within 3.8e-15 of the flux magnitudes. The bin-moment right-hand side, within 8.7e-15. The bin-moment reduction for all three closures, bitwise |
| `test_radcluster_comparison.py` | Trajectories on sizes 1 to 40, to $10^{-3}$ s, within 1e-5 on six observables |
| `test_production_solver.py` | The im5vm2 runs and variants ($I=V=3000$) with the frozen arithmetic, against `reference/im5vm2_production_runs.json`, every observable within 1e-5 |
| `test_production_equations.py` | The declared right-hand side against the C++ kernel, within 2.7e-15 on 2,001 components. A trajectory to 0.01 s. The Frenkel-pair residual: 1.24e-2 frozen (`im5vm2.json`), 2.9e-7 with the monomer returned (`im5vm2_corrected.json`). The helium residual, 2e-14. Bin-moment against discrete, within 1.9e-5 |
| `test_microstructure_exchange.py` | Binning in diameter: number density conserved to 1e-13 and mean size to 1e-12 |
| `scripts/check_he_conservation.py`, `check_loop_conversion_conservation.py`, `check_loop_network_loss.py`, `gate_im5vm2.py` | Check scripts for the helium and loop-conversion balances, the network-loss channel and the im5vm2 gate |

The tracked reference run is `simulations/reference_output/short_grid_2dpa/`. Tests that need the C++ solver skip without `build/Release/solver.exe`. The walker tests skip without the frozen RadCluster snapshot.

## Assumptions and limits

- **Model scope.** The model is uniform (0-D) and mean-field. The microstructural sinks (network, lath boundaries, precipitates) are fixed and not resolved.
- **Bias.** Bias is elastic and sits only at the network and at loops. Cavities, boundaries and precipitates are unbiased in the paper; the code allows biases at boundaries and precipitates.
- **Excluded kernels.** Reactions between two mutually 1D-mobile clusters (Class III) are excluded. The paper argues that solutes in EUROFER randomize the glide direction and that these terms are negligible. Helium-helium coalescence is omitted.
- **The SIA emission monomer.** RadCluster `cf62e56` does not return the emitted monomer to $`I_1`$, which is the whole of im5vm2's Frenkel-pair residual. `sia_emission_monomer = "returned"` (the default) conserves. `"dropped"` reproduces the frozen runs.
- **P7 and P8** are declared but not evaluated by the C++ kernel. The re-solution edge P8 is not translated to the engine.
- **The production declaration covers one case:** discrete sizes, fission, quasi-steady helium and the full system. Other options raise `NotImplementedError`.
- **The walker's equations are not the production equations.** RadCluster's Python walker gives 1.4 to 3.8 times the C++ total SIA concentration.
- **Leakage across the size boundary.** Long loop-coarsening runs leak content across the upper size boundary. The Frenkel-pair residual should be checked against the length of the axis.
- **Sources disagree on some values.** The paper and the code differ on $`A_{\rm sph}`$, on the mixed-kernel form and on $`B_{\rm rot}`$, $\hat L$ and $`b_0`$ (see above). The code is held to its locked references.
- **Validity range:** not declared (`model_card.yaml`: "to be declared (phase 6)").

## References

From `docs/Papers/eurofer97_cluster_dynamics/bibliography/ClusterDynamicsRefs.bib`:

- N. M. Ghoniem and contributors, *RadCluster: cluster dynamics modeling of EUROFER microstructure* (2026). No DOI in the .bib.
- M. von Smoluchowski, Z. Phys. Chem. 92, 129 (1917). doi:10.1515/zpch-1918-9209
- T. R. Waite, Phys. Rev. 107, 463 (1957). doi:10.1103/PhysRev.107.463
- A. Seeger and U. Gösele, Phys. Lett. A 61, 423 (1977). doi:10.1016/0375-9601(77)90355-3
- A. D. Brailsford and R. Bullough, Phil. Trans. R. Soc. Lond. A 302, 87 (1981). doi:10.1098/rsta.1981.0158
- T. Jourdan, J. Nucl. Mater. 467, 286 (2015). doi:10.1016/j.jnucmat.2015.09.046
- V. A. Borodin, Physica A 260, 467 (1998). doi:10.1016/S0378-4371(98)00338-0
- A. V. Barashev, S. I. Golubov and H. Trinkaus, Phil. Mag. A 81, 2515 (2001). doi:10.1080/01418610108217161
- H. Trinkaus, H. L. Heinisch, A. V. Barashev and S. I. Golubov, Phys. Rev. B 66, 060105(R) (2002). doi:10.1103/PhysRevB.66.060105
- C. H. Woo and B. N. Singh, Phil. Mag. A 65, 889 (1992). doi:10.1080/01418619208205596
- H. Trinkaus and B. N. Singh, J. Nucl. Mater. 323, 229 (2003). doi:10.1016/j.jnucmat.2003.09.001
- C.-C. Fu, F. Willaime and P. Ordejón, Phys. Rev. Lett. 92, 175503 (2004). doi:10.1103/PhysRevLett.92.175503
- C.-C. Fu and F. Willaime, Phys. Rev. B 72, 064117 (2005). doi:10.1103/PhysRevB.72.064117
- K. Morishita, R. Sugano, B. D. Wirth and T. Diaz de la Rubia, Nucl. Instrum. Methods B 202, 76 (2003). doi:10.1016/S0168-583X(02)01832-3
- N. Gao, H. Van Swygenhoven, M. Victoria and J. Chen, J. Phys.: Condens. Matter 23, 245403 (2011). The .bib's DOI is 10.1088/0953-8984/23/44/442201, which does not match its page number.
- S. L. Dudarev, C. R. Physique 9, 409 (2008). doi:10.1016/j.crhy.2007.09.019
- J. Marian et al., Phys. Rev. B 65, 144102 (2002). doi:10.1103/PhysRevB.65.144102
- M. Kiritani, J. Phys. Soc. Jpn. 35, 95 (1973). doi:10.1143/JPSJ.35.95
- S. I. Golubov, A. M. Ovcharenko, A. V. Barashev and B. N. Singh, Phil. Mag. A 81, 643 (2001). doi:10.1080/01418610108212164
- A. A. Kohnert and B. D. Wirth, Modelling Simul. Mater. Sci. Eng. 25, 015008 (2017). doi:10.1088/1361-651X/25/1/015008
- A. C. Hindmarsh et al., SUNDIALS, ACM Trans. Math. Softw. (2005). doi:10.1145/1089014.1089020
- W. W. Hager, SIAM Rev. 31, 221 (1989). doi:10.1137/1031049
- T. A. Davis and E. Palamadai Natarajan, ACM Trans. Math. Softw. 37, 36 (2010). doi:10.1145/1824801.1824814
