# Zirconium spatial cluster dynamics: theory

> **Retired in 1.0.56** (author decision, 2026-11-09). The spatially resolved zirconium model whose theory this page
> records was removed with its tests; it is superseded by [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md)
> (`material_models/microstructure/spatially_resolved_cluster_dynamics/`), built fresh from the manuscript. Its code,
> tests and records stay at the git tag `archive/spatially-resolved-cluster-dynamics`. The theory below is kept as the record of the model as it
> stood in 1.0.55; the mean-field zirconium model (the slow step) and the manuscripts in `docs/Papers/spatial_cluster_dynamics/`
> stay in AIMMS, and the paths into the spatial model's folder or its tests are at the tag.

The model describes hexagonal close-packed zirconium under irradiation, resolved in space on a finite-element mesh: four mobile point-defect species diffuse anisotropically and react, and nine immobile loop families (prismatic a-loops of both characters, and a basal vacancy chain) grow, shrink, coalesce and leave at the boundary at every node. It is the self-consistent spatially resolved cluster dynamics of the manuscript in `docs/Papers/spatial_cluster_dynamics/SC_manuscript/`. Model page: [Zirconium spatial cluster dynamics](Zirconium-Spatial-Cluster-Dynamics.md). Code: `material_models/microstructure/spatially_resolved_cluster_dynamics/zirconium/` (the march; at the tag since 1.0.56), with the immobile operator in `material_models/microstructure/mean_field_cluster_dynamics/zirconium/`.

The equations below are those of the manuscript (`sections/defect_classes.tex`, `formulation.tex`, `operator_split.tex`), which was copied from DisloCluster `735c552`, the commit the code was ported from. Where the AIMMS code records a different choice, the difference is stated.

## State and variables

**Mobile species.** $`\mathcal M=\{C_v,C_i,C_{2i},C_{3i}\}`$: the monovacancy and the mono-, di- and tri-interstitial, with signed defect contents $m=(-1,+1,+2,+3)$ and polarity $\varsigma^m=m/\lvert m\rvert$. They are carried in per-atom units as $`\mathbf c_M=(c^v,c^i,c^{2i},c^{3i})`$. In the code the columns are `Cv`, `Ci`, `C2i`, `C3i`, in MoDELib's units ($\lvert m\rvert$ times the cluster atom fraction).

**Immobile families.** With character $`s\in\{i,v\}`$ and habit $`k\in\{a_1,a_2,a_3,c_0,c_f,c_p\}`$, the families are

```math
\mathcal F=\{(i,a_1),(i,a_2),(i,a_3)\}\cup\{(v,a_1),(v,a_2),(v,a_3)\}\cup\{(v,c_0),(v,c_f),(v,c_p)\}
```

nine in all: three prismatic interstitial variants, three prismatic vacancy variants, and the basal vacancy chain, whose $`c_0`$ is the stacking-fault pyramid (not a loop) and whose $`c_f`$ and $`c_p`$ are the faulted and perfect basal loops. $`\mathcal F_L=\mathcal F\setminus\{(v,c_0)\}`$ is the set of eight loop families. There is no basal interstitial family. The character sign is $`\eta_s=+1`$ for interstitial and $-1$ for vacancy. In the code the families are `a1`, `a2`, `a3`, `a1v`, `a2v`, `a3v`, `c_0`, `c_f`, `c_p`.

**Moments.** Each family carries three dimensionless fields at every node, the first three moments of its size distribution $`f_k(m)`$:

```math
n^k_{sL}=\int f_k\,dm,\qquad c^k_{sL}=\int m\,f_k\,dm,\qquad q^k_{sL}=\int m^2 f_k\,dm
```

the cluster density per host atom, the stored defects per host atom, and the second content that carries the width of the distribution (columns `n_*`, `c_*`, `q_*`). Number densities per volume are $n/\Omega$, with $\Omega$ the atomic volume.

**Geometry of a family.** For a planar loop, with $`(\mathbf b\cdot\mathbf n)_k`$ the edge component of the Burgers vector,

```math
R^k_{sL}=\lambda_k\sqrt{\frac{c^k_{sL}}{n^k_{sL}}},\qquad \lambda_k=\sqrt{\frac{\Omega}{\pi(\mathbf b\cdot\mathbf n)_k}},\qquad \bar m^k_{sL}=\frac{c^k_{sL}}{n^k_{sL}},\qquad \rho^k_{sL}=2\pi R^k_{sL}\,n^k_{sL}
```

are the mean radius, the mean size and the line density. The pyramid is volumetric, $`R^{c_0}_{vL}=(m^{c_0}_{vL}\Omega/\sqrt8)^{1/3}`$, and has no $`\lambda_k`$ and no line density.

| Family | Habit | $\mathbf b$ | Character | $`\lambda_k`$ (nm) |
|---|---|---|---|---|
| $`a_1,a_2,a_3`$ | $`\{10\bar10\}`$ | $\tfrac13\langle11\bar20\rangle$ | $i$ and $v$ | 0.151 |
| $`c_f`$ | $(0001)$ | $\tfrac16\langle20\bar23\rangle$ | $v$ | 0.170 |
| $`c_p`$ | $(0001)$ | $`[0001]`$ | $v$ | 0.120 |
| $`c_0`$ | $(0001)$ base | partials | $v$ | none |

The lattice constants are $a=0.323$ nm and $c=0.515$ nm, and $\Omega=(\sqrt3/4)a^2c=2.3266\times10^{-29}\ \mathrm{m^3}$ (manuscript, table of families).

**Other state.** The network dislocation density $`\rho_N`$, and six point-defect accumulators (`cum_prod_i`, `cum_recomb_i`, `cum_sink_i` and the vacancy counterparts) that are reset at the start of every dose interval. A node carries 40 values: 4 mobile, 27 immobile, the 6 accumulators, $`\rho_N`$, and two grain-boundary accumulators.

## Governing equations

**Mobile block.** The mobile species relax on $`\tau_M\sim(k^2D)^{-1}`$, of order microseconds, while the loops evolve on the dose scale ($1$ dpa $=10^7$ s at $10^{-7}$ dpa/s). The mobile block is therefore solved as a steady reaction-diffusion problem at the immobile state currently held:

```math
\mathbf 0=-\nabla\cdot\mathbf J+\mathbf P_M+\tfrac12\,(\mathbf I\otimes\mathbf c_M^{T})\,\mathbf R_2\,\mathbf c_M+(\mathbf E-\boldsymbol{\mathcal D})\,\mathbf c_M+\mathbf S_{vL}
```

with $\mathbf J^x=-\mathbf D^x\nabla c^x$ the flux of each species ($\mathbf D^x$ a Cartesian diffusion tensor), $`\mathbf P_M=G\varepsilon\mathbf f`$ the cascade production ($G$ the displacement rate, $\varepsilon$ the surviving efficiency, $\mathbf f$ its partition among the species), $`\mathbf R_2`$ the second-order reaction rates, $\mathbf E$ the thermal emission matrix, $\boldsymbol{\mathcal D}$ the absorption matrix, and $`\mathbf S_{vL}`$ the vacancies returned by peripheral emission from vacancy loops.

The absorption matrix separates the network from the loops so that no defect is counted twice:

```math
\boldsymbol{\mathcal D}=\mathrm{diag}\{\boldsymbol\omega\odot\mathbf C_s\}+\mathbf D_d\,\mathbf K_{\mathcal L},\qquad \mathbf D_d=\mathrm{diag}\{\overline D^v,\overline D^i,\overline D^{2i},\overline D^{3i}\}
```

```math
k_m^2=\sum_{(s,k)\in\mathcal F_L}Z_{sk,m}\,\rho^k_{sL}+Z_{vc_0,m}\,\alpha_{\mathrm{sfp}}\,\pi R^{c_0}_{vL}\,\frac{n^{c_0}_{vL}}{\Omega}+Z_{N,m}\,\rho_N
```

with $`\mathbf K_{\mathcal L}=\mathrm{diag}\{k_m^2\}`$, $`Z_{sk,m}`$ the capture efficiency of family $(s,k)$ for species $m$, $`\alpha_{\mathrm{sfp}}`$ the capture cross-section factor of the pyramid, and $`Z_N`$ the network bias. The network term reduces to $`\overline D^m Z_{N,m}\rho_N`$; $\boldsymbol\omega$ is the jump frequency $`\omega^m=z_c\nu^m\exp(-E^m_{\mathrm{mig}}/k_BT)`$, tied to the averaged diffusivity by $`\overline D^m=(a^2/z_c)\omega^m`$, with $`z_c`$ the coordination number.

**Boundary.** On a free surface or grain boundary the manuscript pins the mobile species at equilibrium, $`c^v=\exp(-E^f_v/k_BT)`$ and $c^i=c^{2i}=c^{3i}=0$; periodic faces carry periodic conditions. The AIMMS fast step fixes every boundary node at the zero-stress thermal equilibrium $`c_k=\lvert m_k\rvert\exp(-E_{f,k}/kT)`$ for all four species, which is what DDomp (MoDELib3) does (`APPLICATION.md`, "Findings").

**Immobile block.** The loops do not diffuse, so this block is pointwise. For each family at each node,

```math
\dot n^k_{sL}=J^k_{sL}-\Delta N-\Phi^k_{\min}\pm\Gamma^n_\theta-\nu_{gb}\Theta^k_0-\nu_{\mathrm{van}}\Xi^k_0
```

```math
\dot c^k_{sL}=\dot c^k_{sL}\big|_{\mathrm{growth}}+G_k-\Delta C-m_{\min}\Phi^k_{\min}\pm\Gamma^c_\theta-\nu_{gb}\Theta^k_1-\nu_{\mathrm{van}}\Xi^k_1
```

```math
\dot q^k_{sL}=\dot q^k_{sL}\big|_{\mathrm{FP}}+J^k_{sL}(m^{\mathrm{nuc}}_k)^2+\Delta Q-m_{\min}^2\Phi^k_{\min}\pm\Gamma^q_\theta-\nu_{gb}\Theta^k_2-\nu_{\mathrm{van}}\Xi^k_2
```

Each channel enters with the weights $1$, $m$, $m^2$ at the size where it acts. The terms:

- *Growth*, the only term through which the mobile field enters:

```math
\begin{gathered}
\dot c^k_{sL}\big|_{\mathrm{growth}}=\Pi^k_{sL}\,\eta_s\sum_{m\in\{v,i,2i,3i\}}\lvert m\rvert\,\overline D^m Z_{sk,m}\,c^m\,\varsigma_s(m), \\
\Pi^k_{sL}=\frac{\lambda_k}{\ell}\xi_k\sqrt{n^k_{sL}c^k_{sL}}=\xi_k\frac{\rho^k_{sL}}{2\pi\ell}, \\
\ell=\frac{z_c\Omega}{2\pi a^2}
\end{gathered}
```

  with $`\varsigma_s(m)=\varsigma^s\varsigma^m`$ ($+1$ when absorbing species $m$ grows the family) and $`\xi_k`$ a fitted sink scale per habit. The identity $`\Pi^k_{sL}=\xi_k\rho^k_{sL}/2\pi\ell`$ makes the growth law and the sink strength $`k_m^2`$ two readings of one quantity.
- *Nucleation*: cascade deposits $`G_k=G\epsilon_k`$ per family at size $`m^{\mathrm{nuc}}_k`$, so $`J^k_{sL}=G_k/m^{\mathrm{nuc}}_k`$. The interstitial prismatic families also nucleate homogeneously, with variant weights $`w_{a_k}`$ ($`\sum_k w_{a_k}=1`$) and $`R_{x,y}`$ the mobile-mobile reaction rates:

```math
J^{a_k}_{iL}\big|_{\mathrm{hom}}=w_{a_k}\left(R_{i,3i}+\tfrac12R_{2i,2i}+R_{2i,3i}\right),\qquad \dot c^{a_k}_{iL}\big|_{\mathrm{hom}}=w_{a_k}\left(4R_{i,3i}+2R_{2i,2i}+5R_{2i,3i}\right)
```

- *Coalescence* ($\Delta N,\Delta C,\Delta Q$): Avrami overlap of loops with loops and with the network, with $N=n/\Omega$, capped radii $`R_{LL}=\min(R,(\Omega/n)^{1/3})`$ and $`R_{LN}=\min(R,\rho_N^{-1/2})`$, and $`v_{\mathrm{abs}}`$ the absorbed-flux climb speed:

```math
\varphi_{LL}=1-e^{-\kappa_{LL}\frac43\pi R_{LL}^3N},\quad \varphi_{LN}=1-e^{-\kappa_{LN}\pi R_{LN}^2\rho_N},\quad \nu_{LL}=c_{LL}v_{\mathrm{abs}}N^{1/3},\quad \nu_{LN}=c_{LN}v_{\mathrm{abs}}\sqrt{\rho_N}
```

```math
\Delta N=\nu_{LL}\varphi_{LL}n+\nu_{LN}\varphi_{LN}n,\qquad \Delta C=\nu_{LN}\varphi_{LN}c,\qquad \Delta Q=\Delta_k\left(\bar m^2\Delta N-2\bar m\,\Delta C\right)
```

  Loop-loop merging conserves content and raises $q$; loop-network removal removes content, booked as network absorption.
- *Floor current* $`\Phi^k_{\min}`$: the Fokker-Planck flux out through the lower size bound $`m_{\min}`$.
- *Basal chain* $`\Gamma_\theta`$: the one-way transfers $`c_0\xrightarrow{\nu_{\mathrm{col}}}c_f\xrightarrow{\nu_{\mathrm{uf}}}c_p`$, conserving vacancies; zero for prismatic families. The manuscript's calculation switches the chain off because its barriers are not calibrated; the AIMMS reference preset has `basal_chain` 1 with `nu_col` 1e-6 and `nu_uf` 3e-7.
- *Grain-boundary absorption* $`\nu_{gb}\Theta^k_j=\nu_{gb}\Phi^{(j)}_k(m_{gb})\{n,c,q\}`$, with $`m_{gb}(x)=(x/\lambda_k)^2`$ at distance $x$ from the face and $`\nu_{gb}`$ large; the defects leave the crystal. Off by default in the code (`gb_absorption` 0).
- *Vanishing* $`\nu_{\mathrm{van}}\Xi^k_j=\nu_{\mathrm{van}}[1-\Phi^{(j)}_k(m_{\mathrm{van}})]\{n,c,q\}`$: loops below $`m_{\mathrm{van}}`$ dissolve, returning their defects to the mobile pool.

The gated fractions use the log-normal closure:

```math
\Phi^{(j)}_k(m_\theta)=\tfrac12\,\mathrm{erfc}\left(\frac{\ln m_\theta-\mu_k-j\,s_k^2}{s_k\sqrt2}\right),\qquad \Delta_k=\frac{q^k_{sL}n^k_{sL}}{(c^k_{sL})^2}=e^{s_k^2}\ge1
```

The Fokker-Planck part of $\dot q$ is $`2\Pi^k_{sL}[\Sigma^{\mathrm{net}}_k\bar m^k_{sL}\Delta_k^{3/8}+\tfrac12\Sigma^{\mathrm{gro}}_k\Delta_k^{-1/8}]`$, a drift plus a spreading term that broadens the distribution even at a stationary mean. $`\Sigma^{\mathrm{net}}_k`$ and $`\Sigma^{\mathrm{gro}}_k`$ are the net and gross flux sums of the manuscript's appendix (`appendices.tex`), not repeated here. Vacancy-loop emission across the perimeter uses a size-dependent binding energy from the anisotropic loop self-energy (`appendices.tex`, emission appendix; `emission_model` 1 in the code).

## Rate laws, constitutive laws and parameters

**Second-order reactions** among mobile species:

```math
\beta^{m,n}=\frac{A^{m,n}}{\Omega}\left(\overline D^m+\overline D^n\right)\left(r^m+r^n\right),\qquad r^m=\begin{cases}(3\Omega/4\pi)^{1/3}, & \lvert m^m\rvert=1\\ (\lvert m^m\rvert\Omega/\pi b)^{1/2}, & \lvert m^m\rvert\gt 1\end{cases}
```

with $A^{m,n}$ the combinatorial factors and the recombination-volume factor $`\beta_r`$ on the interstitial-vacancy channel. Emission: $`\alpha^{m,n}=\beta^{m,n}\exp(-E^b_{m,n}/k_BT)`$, with $`E^b_{m,n}`$ the binding energy.

**Anisotropic diffusion.** Each species has a tensor $`D^x_{ij}=D^x_{0ij}\exp(-E^{xm}_{ij}/k_BT)`$, diagonal in the crystal frame. The anisotropy is one number per species, $`p^m=(D^m_\parallel/D^m_{\mathrm{basal}})^{1/6}`$, and the migration energies are split at fixed effective diffusivity,

```math
E^m_{\langle11\rangle}=E^m_{\langle22\rangle}=E^m_{\mathrm{eff}}+2k_BT\ln p^m,\qquad E^m_{\langle33\rangle}=E^m_{\mathrm{eff}}-4k_BT\ln p^m
```

so that $\overline D^m=(\det\mathbf D^m)^{1/3}$ equals the scalar diffusivity of the mean-field kinetics.

**Capture efficiencies.** One factor per degeneracy broken:

```math
Z_{sk,m}=Z^0_m\,A_{h(k)}(p^m)\,X_{s,m}\left[1+\frac{\Delta Z^{\mathrm{SIPA}}_{h(k),m}(\sigma_{kk})}{Z^0_mA_{h(k)}(p^m)}\right],\qquad A_a(p)=\frac{p+p^{-2}}{2},\qquad A_c(p)=p
```

with $`Z^0_m`$ the elastic bias, $`A_{h(k)}`$ Woo's diffusional-anisotropy factor for habit $`h(k)\in\{a,c\}`$, $`X_{s,m}`$ the character factor (coexistence window $\ln\chi$, $`\chi=X_{iI}X_{vV}/(X_{iV}X_{vI})`$), and the bracket the stress-induced preferential absorption under the resolved stress $`\sigma_{kk}`$. With $`x=\Phi_V/\Phi_I`$ the ratio of vacancy to interstitial flux, an interstitial family grows when $`x\lt Z_{s,I}/Z_{s,V}`$ and a vacancy family when $`x\gt Z_{s,I}/Z_{s,V}`$; anisotropy separates the prismatic and basal thresholds so that prismatic interstitial and basal vacancy loops can grow together.

**Parameter values.** The code reads the fast-step parameters from the material file `mean_field_cluster_dynamics/zirconium/parameters/Zr3d_ghoniem.txt` (byte-exact; its SHA-256 is part of the locked reference) and the slow-step parameters from the workbook `parameters/Zr_input_parameters.xlsx`; the mesh case is `geometry/library/meshes/zirconium/cube_200nm/polycrystal.txt`. Model switches and the size-chain constants (`eps_sfp`, `n_sfp_nuc`, `tau_sfp`, `nu_col`, `nu_uf`, `alpha_sfp`, `m_min`, `m_col`, `m_uf`) are the driver's `MODEL` defaults, listed on the [model page](Zirconium-Spatial-Cluster-Dynamics.md). The reference case runs at 573 K and $10^{-7}$ dpa/s.

The manuscript's calibrated set (`sections/calibration.tex`, fitted to 78 TEM measurements of loop density and diameter in neutron-irradiated Zr) has, among others, $p^v=1.02$, $p^i=p^{2i}=p^{3i}=0.70$ (inputs, not fitted), $`Z^0_v=1.30`$, $`Z^0_i=0.8935`$, $`Z_N=1.01`$, $`\xi_c=2.0`$, $`E^m_i=0.897`$ eV, $\chi=1$, $`\kappa_{LL}=20`$, $`\kappa_{LN}=4`$, $`m^{\mathrm{nuc}}_a=53.79`$, $`m^{\mathrm{nuc}}_c=400`$, $`m_{\min}=5.83`$ and $`m_{\mathrm{van}}=14.04`$. Four of these sit on bounds of the search. Whether the material file and workbook carry exactly this set is not documented; the model's `APPLICATION.md` states that the calibration of the code is stale and awaits a refit after three corrections.

## Numerical formulation

**Operator splitting.** The two blocks are advanced by first-order Lie splitting (`model/spatial_march.py` on `OperatorSplitMarch` from `solvers/deterministic/operator_split`). With the immobile state $`\mathbf Q_n`$ fixed, the fast step solves $`\mathcal R_M(\mathbf c^\star_M;\mathbf Q_n)=\mathbf 0`$ (the singular limit of the mobile block, with no time derivative); with $`\mathbf c^\star_M`$ frozen, the slow step integrates every node over the substep. Over a dose interval, $`\Delta t=(\gamma_{n+1}-\gamma_n)/G`$. The splitting error is $O(\Delta\gamma)$ per step and one-sided; the accuracy dial is the fast-solve cadence (`substeps_per_interval` 3, `fast_every` 3 in the reference preset, counted over the whole march).

**Fast step.** Galerkin weak form on ten-node tetrahedra with a four-point rule; at each free node $a$ and species $k$,

```math
F_{ak}(\mathbf c)=s_k\left[-\int\nabla N_a\cdot\mathbf D_k\nabla c_k\,dV+\int N_a\left(r_k(\mathbf c)+g_k\right)dV\right]=0,\qquad s_k=\frac{3}{\mathrm{tr}\,\mathbf D_k/\Omega}
```

with $`N_a`$ the shape functions, $`g_k`$ the source, and $`r_k`$ the reaction $`\mathbf R_1\mathbf c+\tfrac12\mathbf M(\mathbf c)\mathbf c+\mathbf R_I\mathbf c`$ (first-order operator, second-order reactions, and the loop-sink operator evaluated at each quadrature point from the immobile state). `QuasiSteadyField` (`solvers/deterministic/nonlinear/quasi_steady`) runs Newton from the pure-diffusion solve, without the floor, to a relative increment of $10^{-5}$ in at most 50 iterations, and applies the floor $10^{-20}$ once at the end. The linear solve is GMRES with a two-level preconditioner (node-block Jacobi smoothing and a linear-element coarse correction per field). The operators are transcribed from MoDELib3's `ClusterDynamicsParameters`, `SecondOrderReaction` and `ImmobileSinks`; no MoDELib3 code is in AIMMS.

**Slow step.** `mean_field_cluster_dynamics/zirconium/model/immobile_population_step.py` integrates each node with the compiled C++ right-hand side (`model/uniform_rate_equations_core.h`) and SUNDIALS CVODES (BDF, dense, $\mathrm{rtol}=10^{-6}$, $\mathrm{atol}=10^{-20}$), with the four mobile derivatives zeroed after the reaction terms are evaluated. Identical nodes are deduplicated (`dedup_rtol` 1e-8). Nodes that fail are retried on a fitted boundary-layer profile; the march stops if more than `max_failed_nodes` still fail.

## Verification

Tests in `validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/` (references in `reference/`; deleted in 1.0.56 and kept at the tag) and `validation/tests/microstructure/mean_field_cluster_dynamics/zirconium/` (still in AIMMS). The two locked 200 nm records, `spatial_march_cube_200nm.json` and `dislocluster_march_cube_200nm.json`, were copied unchanged into `validation/tests/microstructure/spatially_resolved_cluster_dynamics/reference/` as `inherited_spatial_march_cube_200nm.json` and `inherited_dislocluster_march_cube_200nm.json`:

| Test | What it checks |
|---|---|
| `test_spatial_march.py::test_fast_solve_reproduces_ddomp` | fast step on the 200 nm cube (47,828 nodes) against DDomp at 5 dpa (`ddomp_fast_solve.npz`, material `ddomp_fast_solve_material.txt`), within 5.0e-6 relative in all four species, the bound of DDomp's 6-digit record |
| `test_spatial_march.py::test_mobile_kernels_conserve_point_defects` | the mobile kernels conserve point defects except the network sink and loop nucleation, to round-off |
| `test_spatial_march.py::test_zirconium_operator_reduces_to_the_well_mixed_limit` | the steady field without spatial variation equals the pointwise root |
| `test_spatial_march.py::test_boundary_outflow_equals_net_production` | boundary outflow equals the net production over the volume at steady state |
| `test_spatial_march.py::test_march_reproduces_its_locked_first_interval` | the first interval against `spatial_march_cube_200nm.json` (needs the compiled solver) |
| `test_march_against_dislocluster.py` | the 200 nm march to 10 dpa against DisloCluster's own march at `735c552` (`dislocluster_march_cube_200nm.json`), volume means within 1.3e-6 |
| `test_run_report.py` | run files and report layout against DisloCluster's format |
| `mean_field_cluster_dynamics/zirconium/test_dislocluster_migration.py` | the immobile operator on 512 nodes over 8 intervals, bit for bit against `immobile_operator_trajectory.npz` (skipped with a reason when the SUNDIALS build is not the lock-time one); the forward-mode Jacobian against central differences |

Conservation is carried by the six accumulators; see [Conservation laws](Conservation-Laws.md) and Locked references.

## Assumptions and limits

- The mobile ladder is truncated at three interstitials; larger clusters are immobile loops. No helium and no three-dimensional voids are carried.
- The immobile families are reduced to three moments with a log-normal closure; sizes are not resolved.
- The mobile field is quasi-steady; the split is first order and slightly over-grows loops when sinks strengthen.
- The model is not declared to the engine as a state network: the slow step is a compiled kernel and the fast step receives the mobile operators as a reaction callable.
- The calibration is stale (`APPLICATION.md`). The basal-chain barriers are not calibrated (manuscript).
- At `735c552` the interior loop densities stay near 1e-9 after about 1e-4 dpa while loops grow near the surface, so the volume means are carried by near-surface nodes (model page).
- The discrete-loop coupling to dislocation dynamics described in the manuscript (`continuum_discrete.tex`) was not brought; the run only writes MoDELib-format snapshots.
- The validity range of the model card is not yet declared (phase 6).

## References

From `docs/Papers/spatial_cluster_dynamics/SC_manuscript/self-consistent.bib` (DOIs where the file has them):

- N. M. Ghoniem and co-authors, Self-consistent spatially resolved cluster dynamics of zirconium, J. Nucl. Mater., in preparation (`SC_manuscript/`).
- N. M. Ghoniem, A generalized graph-based cluster dynamics framework for irradiated materials, J. Nucl. Mater. (2026).
- C. H. Woo, Theory of irradiation deformation in non-cubic metals: effects of anisotropic diffusion, J. Nucl. Mater. 159, 237-256 (1988).
- C. H. Woo, The sink strength of a dislocation loop in the effective medium approximation, J. Nucl. Mater. 98, 279-294 (1981). doi:10.1016/0022-3115(81)90154-9
- G. Po, A tensorial derivation of the DAD effect (2026).
- J. F. March-Rico, B. D. Wirth, Stress states and point defect capture radii of dislocation a-loops and c-loops in alpha-zirconium, J. Nucl. Mater. 587, 154752 (2023). doi:10.1016/j.jnucmat.2023.154752
- J. F. March-Rico, S. Blondel, B. D. Wirth, Atomistically-informed cluster dynamics modeling of concurrent interstitial and vacancy a-loop evolution in irradiated alpha-zirconium, Acta Mater. 288, 120777 (2025). doi:10.1016/j.actamat.2025.120777
- C. Varvenne, O. Mackain, E. Clouet, Vacancy clustering in zirconium: an atomic-scale study, Acta Mater. 78, 65-77 (2014).
- S.-M. Liu, I. J. Beyerlein, W.-Z. Han, Two-dimensional vacancy platelets as precursors for basal dislocation loops in hexagonal zirconium, Nat. Commun. 11, 5766 (2020).
- A. Jostsons, P. M. Kelly, R. G. Blake, The nature of dislocation loops in neutron irradiated zirconium, J. Nucl. Mater. 66, 236-256 (1977).
- M. Griffiths, A review of microstructure evolution in zirconium alloys during irradiation, J. Nucl. Mater. 159, 190-218 (1988).
- R. A. Holt, R. W. Gilbert, c-component dislocations in annealed Zircaloy irradiated at about 570 K, J. Nucl. Mater. 137, 185-189 (1986).
- F. Onimus, J.-L. Béchade, Radiation effects in zirconium alloys, Comprehensive Nuclear Materials, 1-31 (2012). doi:10.1016/B978-0-08-056033-5.00064-4
- Q. Fu, N. M. Ghoniem, Parallel optimization of the DisloCluster coupled march (2026); also `Reports/Optimization/parallel_optimization.tex`.
