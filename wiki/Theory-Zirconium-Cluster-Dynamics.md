# Zirconium cluster dynamics (mean field): theory

The mean-field zirconium model is a uniform (0-D) rate theory of hexagonal close-packed zirconium under irradiation. It follows four mobile species (vacancies and interstitial monomers, dimers and trimers), dislocation loops in up to nine families with up to three size moments each, and an evolving network dislocation density. It has no notebook of its own. Its main use was as the immobile operator of the spatially resolved march, which called it at every mesh node with the mobile concentrations held fixed; that march was retired in 1.0.56 (code at the git tag `archive/spatially-resolved-cluster-dynamics`) and superseded by [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md), which imports nothing of this model. Five modules of the retired model moved here unchanged in 1.0.56 (`model/run_configuration.py`, `model/integration_options.py`, `model/boundary_stress.py`, `model/field_export.py`, `studies/immobile_operator_baseline.py`), because the inherited DisloCluster-migration test uses them. See [Zirconium spatial cluster dynamics](Zirconium-Spatial-Cluster-Dynamics.md) and [Radiation damage](Radiation-Damage.md). Code: `material_models/microstructure/mean_field_cluster_dynamics/zirconium/`. On the C++ side the physics is written once, in `model/uniform_rate_equations_core.h`, and the Python kernels (`model/rate_kernels.py`, `model/parameter_workbook.py`) compute the coefficients the solver is given.

## State and variables

Every concentration is an atom fraction (number per lattice site). The number density is $C/\Omega$, with $\Omega$ the atomic volume. The state has at most $`N_{\mathrm{EQ}}=40`$ components (`model/solver_parameters.h`):

| Indices | Symbols | Meaning |
|---|---|---|
| 0-3 | $`C_v, C_i, C_{2i}, C_{3i}`$ | mobile species: vacancy, interstitial, di- and tri-interstitial |
| 4-7, 19-23 | $`n_k`$ | loop number of family $k$ (atom fraction of loops) |
| 8-11, 24-28 | $`c_k`$ | loop content of family $k$ (point defects stored in the loops, per site) |
| 12-17 | $`I^{\mathrm{prod}}_{i}, I^{\mathrm{rec}}_{i}, I^{\mathrm{sink}}_{i}, I^{\mathrm{prod}}_{v}, I^{\mathrm{rec}}_{v}, I^{\mathrm{sink}}_{v}`$ | accumulators: time integrals of production, recombination and network absorption |
| 18 | $`\rho_N`$ | network dislocation density (m$^{-2}$) |
| 29-37 | $`q_k`$ | second content moment of family $k$ |
| 38-39 | $`I^{\mathrm{gb}}_{i}, I^{\mathrm{gb}}_{v}`$ | accumulators of loop content lost to a grain boundary |

The model has two loop layouts, selected by the option `loop_model`:

- `loop_model = 0` (the legacy layout): four families $iL, aiL, vL, avL$, interstitial and vacancy loops split into non-aligned and aligned fractions. This is the layout the 28-parameter 0-D calibration was fitted with.
- `loop_model = 1` (the self-consistent layout): one basal $\langle c\rangle$ vacancy family $`c_f`$ and three prismatic $\langle a\rangle$ interstitial variants $`a_1, a_2, a_3`$ (`n_fam = 4`). With `n_fam` raised, five slots are added: the three prismatic vacancy variants, a perfect basal state $`c_p`$ and the stacking-fault pyramid $`c_0`$, which is a compact cluster and not a loop.

The second moments $`q_k`$ are carried only with `moments` on. The README's "nine families with three moments" and "40 equations" are this ceiling; the locked immobile-operator trajectory uses `loop_model = 1` with the 19-component state (four families, no moments).

From the moments of family $k$ the code forms the mean size, the dispersion and the loop radius:

```math
\bar m_k=\frac{c_k}{n_k},\qquad \Delta_k=\frac{q_k\,n_k}{c_k^{2}}\ge 1,\qquad R_k=\lambda_k\sqrt{\bar m_k},\qquad \lambda_k=\sqrt{\frac{\Omega}{\pi b_k}}
```

with $`b_k`$ the Burgers-vector magnitude of the habit ($`b_a`$ for prismatic families; $`b_{cL}=c/2`$ for basal $\langle c\rangle$ loops). The pyramid has the volumetric size $`R=(\bar m\,\Omega/\sqrt 8)^{1/3}`$.

## Governing equations

**Mobile species.** With $`G_x`$ the production rates, $`R_{xy}`$ the reaction rates, $`e_{2i}, e_{3i}`$ the thermal dissociation rates of di- and tri-interstitials, $`R_{xs}`$ the network absorption rates and $`L_v, L_i`$ the absorption by all loop families:

```math
\begin{aligned}
\frac{dC_v}{dt}&=G_v+A_v-\left(R_{iv}+R_{2iv}+R_{3iv}+R_{vs}+L_v\right)\\
\frac{dC_i}{dt}&=G_i+R_{2iv}+2e_{2i}+3e_{3i}-\left(R_{iv}+R_{ii}+R_{i,2i}+R_{i,3i}+R_{is}+L_i\right)\\
\frac{dC_{2i}}{dt}&=G_{2i}+\tfrac12R_{ii}+R_{3iv}-\left(R_{2iv}+R_{i,2i}+R_{2i,2i}+R_{2i,3i}+R_{2is}\right)-e_{2i}\\
\frac{dC_{3i}}{dt}&=G_{3i}+R_{i,2i}-\left(R_{3iv}+R_{i,3i}+R_{3is}+R_{2i,3i}\right)-e_{3i}
\end{aligned}
```

$`A_v`$ is the vacancy content released by loop annealing or dissolution (net of content moved between families). Clusters of four or more interstitials leave the mobile block and nucleate prismatic loops.

**Loop families.** For each active family the number and content obey

```math
\frac{dn_k}{dt}=J_k-A^{n}_k-\Gamma^{n}_k,\qquad
\frac{dc_k}{dt}=\left(g_k-\ell_k\right)+J^{c}_k-A^{c}_k-\Gamma^{c}_k
```

where $`J_k, J^c_k`$ are nucleation into number and content, $`A^n_k, A^c_k`$ are annealing, dissolution and transfer out of the family, $`\Gamma^n_k, \Gamma^c_k`$ are coalescence losses, and $`g_k`$ and $`\ell_k`$ are the absorption of same-polarity and opposite-polarity defects (growth and shrinkage). In the self-consistent layout the capture of species $`m\in\{v,i,2i,3i\}`$ by family $k$ is

```math
\phi_{km}=\Pi_k\,Z_{h(k),m}\,X_{s(k),m}\,\bar D_m\,|m|\,\delta c_{km},\qquad
\Pi_k=\frac{\lambda_k}{\ell}\,\xi_k\sqrt{n_kc_k}\,\Delta_k^{-1/8},\qquad
\ell=\frac{z_c\Omega}{2\pi a^{2}}
```

with $|m|$ the defects per mobile cluster (1, 1, 2, 3), $`\bar D_m`$ the orientation-averaged jump frequency of species $m$ (the code uses $`\omega_m`$ below), $`\xi_k`$ the per-family sink scale `loop_sink_scale`, $a$ the lattice constant and $`z_c`$ the coordination number. The factor $`\Delta_k^{-1/8}`$ is applied only with moments on. The drive is $`\delta c_{km}=c_m`$ for interstitial species and $`\delta c_{kv}=C_v-C^{v,\mathrm{eq}}_k`$ for vacancies, where $`C^{v,\mathrm{eq}}_k=0`$ unless peripheral emission is on (`emission_model = 1`). Species of the family's own polarity add to $`g_k`$, the others to $`\ell_k`$. On prismatic families a smoothstep gate $g(x)=x^2(3-2x)$, $`x=(R_k/r_{\min,a}-1)/w`$, multiplies $`\ell_k`$ so a loop stops shrinking at the minimum radius $`r_{\min,a}`$.

In the legacy layout the interstitial species are lumped into one flux, $`F_i=\omega_i(C_i+2C_{2i}+3C_{3i})`$, $`F_v=\omega_vC_v`$, and the growth of an interstitial family is $`\Pi_k(Z_{i,a}F_i-Z_{v,a}F_v)`$ and of a vacancy family $`\Pi_k Q(Z_{v,c}F_v-Z_{i,c}F_i)`$, with $`\Pi_k=(\lambda_c/\ell)\sqrt{n_kc_k}`$ and $Q$ the absorption efficiency of $\langle c\rangle$ loops.

**Nucleation.** Homogeneous interstitial nucleation counts one loop per clustering event and deposits the defects the event removes from the mobile block:

```math
J_{\mathrm{hom}}=R_{i,3i}+\tfrac12R_{2i,2i}+R_{2i,3i},\qquad
J^{c}_{\mathrm{hom}}=4R_{i,3i}+2R_{2i,2i}+5R_{2i,3i}
```

It is shared among the prismatic variants by the weights $`w_{a_k}`$ (`variant_frac`, default $1/3$ each), or between non-aligned and aligned families by $`f_{na}=1-f_a`$ and $`f_a`$ in the legacy layout. Cascade nucleation adds $`G_{iL}/m^{\mathrm{nuc}}_{i}`$ loops carrying $`G_{iL}`$ interstitials, and $`G_{vL}/m^{\mathrm{nuc}}_{v}`$ vacancy loops carrying $`G_{vL}`$ vacancies (`n_iL_nuc`, `n_vL_nuc`).

**Coalescence and the network.** With $N=n/\Omega$, the radii capped at the spacings $`R_{LL}=\min(R,(\Omega/n)^{1/3})`$ and $`R_{LN}=\min(R,\rho_N^{-1/2})`$, and $v=\max(0,\dot R)$ the growth speed of the radius from absorption alone:

```math
\varphi_{LL}=1-e^{-\kappa_{LL}\frac43\pi R_{LL}^3N},\quad
\varphi_{LN}=1-e^{-\kappa_{LN}\pi R_{LN}^2\rho_N},\quad
\nu_{LL}=c_{LL}\,v\,N^{1/3},\quad
\nu_{LN}=c_{LN}\,v\,\sqrt{\rho_N}
```

```math
\Gamma^{n}_k=\nu_{LL}\varphi_{LL}n_k+\nu_{LN}\varphi_{LN}n_k,\qquad
\Gamma^{c}_k=\nu_{LN}\varphi_{LN}c_k
```

Loop-loop coalescence conserves content; loop-network coalescence passes content to the network, which grows and recovers toward its seed $`\rho_{N,0}`$:

```math
\frac{d\rho_N}{dt}=c_{\rho_N}\frac{2\pi}{\Omega}\sum_kR_k\,\nu_{LN,k}\varphi_{LN,k}\,n_k-k^{\mathrm{rec}}_{\rho_N}\left(\rho_N-\rho_{N,0}\right)
```

**Second moment.** With moments on, $`q_k`$ follows a Fokker-Planck drift and spreading term plus the second moment of each other channel:

```math
\frac{dq_k}{dt}=2(g_k-\ell_k)\,\bar m_k\sqrt{\Delta_k}+\Sigma^{\mathrm{gro}}_k+J_k\left(m^{\mathrm{nuc}}_k\right)^2-A^{n}_k\,\bar m_k^2\Delta_k+\Delta_k\left(\bar m_k^2\Gamma^{n}_k-2\bar m_k\Gamma^{c}_k\right)-m_{\min}^2\Phi_{\min,k}
```

$`\Sigma^{\mathrm{gro}}_k`$ is the gross capture traffic weighted by $|m|^2$ (with $`C_v+C^{v,\mathrm{eq}}_k`$ on the vacancy channel), and $`\Phi_{\min,k}`$ is the flux of loops through the minimum size $`m_{\min}`$, which also removes $`\Phi_{\min,k}`$ from $`n_k`$ and $`m_{\min}\Phi_{\min,k}`$ from $`c_k`$. The distribution is closed by a log-normal with $`s_k^2=\ln\Delta_k`$; every size-threshold fraction of the $j$-th moment is then

```math
\Phi^{(j)}_k(m_\theta)=\tfrac12\,\mathrm{erfc}\!\left[\frac{\ln m_\theta-\mu_k-j s_k^2}{s_k\sqrt2}\right],\qquad \mu_k=\ln\bar m_k-\tfrac12 s_k^2
```

which gates the basal chain ($`c_0\to c_f\to c_p`$, rates `nu_col`, `nu_uf`), the disappearance of small loops (`nu_vanish`, `m_vanish`) and grain-boundary absorption of loops whose radius reaches the face distance `x_gb`. These channels are off unless their options are set.

**Accumulators.** The accumulators integrate production $`G_i+2G_{2i}+3G_{3i}+G_{iL}+G_{aiL}`$ (and $`G_v+G_{vL}+G_{avL}`$), recombination (one interstitial and one vacancy per event, including recombination at loops), and network absorption plus loop-network content. Nothing reads them back, so they are integrated as quadratures. Thermal Frenkel-pair generation by an interstitial loop emitting a vacancy is added equally to both production integrals.

## Rate laws, constitutive laws and parameters

Jump frequencies and diffusion (`rate_kernels.py`, Section 2.1 of the ZrMicro formulation):

```math
\omega_m=z_c\,\nu_m\,e^{-E^{m}_{m}/k_BT}\ (m=i,2i,v),\qquad \omega_{3i}=\omega_{2i},\qquad D_m=\frac{a^2}{z_c}\,\omega_m
```

Second-order rate constants, $`R_{xy}=k_{xy}C_xC_y`$:

| Reaction | $`k_{xy}`$ | Reaction | $`k_{xy}`$ |
|---|---|---|---|
| $i+v$ | $`\beta_r(\omega_i+\omega_v)`$ | $i+i$ | $`2\omega_i`$ |
| $2i+v$ | $`\omega_{2i}+\omega_v`$ | $i+2i$ | $`\omega_i+\omega_{2i}`$ |
| $3i+v$ | $`\omega_{3i}+\omega_v`$ | $i+3i$ | $`\omega_i+\omega_{3i}`$ |
| $2i+2i$ | $`4\omega_{2i}`$ | $2i+3i$ | $`2\omega_{2i}`$ |

$`\beta_r`$ is the recombination volume factor `recom`. Network absorption uses sink concentrations of the network alone, $`C^v_s=a^2\rho_N/z_c`$ and $`C^i_s=a^2Z_N\rho_N/z_c`$, with $`R_{vs}=\omega_vC_vC^v_s`$ and $`R_{xs}=\omega_iC_xC^i_s`$ for $x=i,2i,3i$ (the code uses $`\omega_i`$ for all three). Loops are not in the sink concentration, so their absorption is counted once. Dissociation: $`e_{2i}=\omega_{2i}e^{-E^b_{2i}/k_BT}C_{2i}`$ and $`e_{3i}=\omega_{2i}e^{-E^b_{3i}/k_BT}C_{3i}`$.

Production from the displacement rate $G$ (dpa/s) and the cascade fractions $\varepsilon$: $`G_v=G(1-\varepsilon_{vL})`$, $`G_i=G(1-\varepsilon_{2i}-\varepsilon_{3i}-\varepsilon_{iL})`$, $`G_{2i}=G\varepsilon_{2i}/2`$ and $`G_{3i}=G\varepsilon_{3i}/3`$ (cluster rates), $`G_{iL}=G\varepsilon_{iL}(1-f_a)`$, $`G_{aiL}=G\varepsilon_{iL}f_a`$, and the vacancy-loop rates likewise from $`\varepsilon_{vL}`$. The aligned fraction is $`f_a=(1+2f)/3`$ with $`f=(e^{\sigma_n\Omega/k_BT}-1)/(e^{\sigma_n\Omega/k_BT}+2)`$ and $`\sigma_n`$ the normal stress.

Capture efficiencies. In the self-consistent layout they are Woo's diffusional-anisotropy factors from the same $`p_m`$ that sets the diffusion tensor of the spatial model, times the character factor:

```math
Z_{c,m}=Z^0_m\,p_m,\qquad Z_{a,m}=Z^0_m\,\frac{p_m+p_m^{-2}}{2},\qquad
X_{s,m}=\chi^{\pm1/4}
```

with $+$ for a like pair (the species has the polarity the family stores) and $-$ for an unlike pair, so that $`\chi=X_{iI}X_{vV}/(X_{iV}X_{vI})`$. In the legacy layout $`Z_{i,a}=1+\delta_i`$, $`Z_{v,a}=1-\delta_v`$, $`Z_{i,c}=1-\delta_i`$, $`Z_{v,c}=1+\delta_v`$, with $`\delta_i`$ interpolated in temperature between the anchors `delta_DAD_i_300` and `delta_DAD_i_600` and $`\delta_v`$ = `delta_DAD`.

Vacancy-loop removal. With `emission_model = 0`, vacancy loops dissolve on a lifetime $`\tau_{vL}(T)=\tau_{vL0}\,e^{E_{a,vL}/k_BT}`$, returning $`m^{\mathrm{nuc}}_v`$ vacancies per loop. With `emission_model = 1` the lifetime is replaced by the equilibrium concentration of each family,

```math
C^{v,\mathrm{eq}}_k=\exp\!\left(-\frac{E_b}{k_BT}\right),\qquad
E_b=E^f_v-\varsigma_k\left[\frac{\gamma_k\Omega}{(b\cdot n)_k}+\frac{\bar K_k\,b_k^2\lambda_k^2}{4R_k}\left(1+\ln\frac{\alpha R_k}{b_k}\right)\right]-\sigma_k\Omega
```

with $\alpha=8/e^2$, $`\varsigma_k=+1`$ for a vacancy family and $-1$ for an interstitial one, $`\gamma_k`$ the fault energy, $`\bar K_k`$ the orientation-averaged elastic factor and $`\sigma_k`$ the resolved normal stress on the habit plane. The exchange $`\propto C_v-C^{v,\mathrm{eq}}_k`$ vanishes at equilibrium. Thermal interstitial emission is neglected.

Where the values come from:

- `parameters/Zr_input_parameters.xlsx`, sheets `Material_Environment`, `Physical_Properties` and `Model_Parameters`, read by `parameter_workbook.InputData`.
- `parameters/Zr3d_ghoniem.txt`, the MoDELib-format material file (capture efficiencies and loop families); byte-exact, its SHA-256 is part of the lock.
- `model/calibration.py`, `REFERENCE_OVERRIDES`: the fitted set of the 0-D reference run, applied on top of the workbook, which has drifted from it (28 values differ, 11 are absent). Examples: $`E^m_i=0.759101`$ eV, $`E^m_{2i}=1.36292`$ eV, $`E^b_{2i}=0.957033`$ eV, $`Z_N=1.01`$, $Q=0.287931$, $`\varepsilon_{iL}=0.00211286`$, $`\varepsilon_{vL}=0.005`$, $`\varepsilon_{2i}=\varepsilon_{3i}=0.01`$, $`m^{\mathrm{nuc}}_i=300`$, $`m^{\mathrm{nuc}}_v=400`$, $`\tau_{vL0}=1.05145`$ s, $`E_{a,vL}=0.470079`$ eV, $`\kappa_{LL}=2`$, $`\kappa_{LN}=0.4`$, $`c_{\rho_N}=0.001`$, $`k^{\mathrm{rec}}_{\rho_N}=3.47726\times10^{-5}`$. The experimental data this set was fitted to are not listed in the model folder.
- The self-consistent calibration of the spatial model (its transport anisotropies $p^v=1.02$, $p^i=p^{2i}=p^{3i}=0.70$, $`Z^0_m`$, $`\xi_c`$, $`m_{\min}`$ and the rest) is the table `tab:fitted` of `docs/Papers/spatial_cluster_dynamics/SC_manuscript/sections/calibration.tex`.

`parameter_workbook.check_atomic_volume` reports that the stored $\Omega$ is not the hcp value $\tfrac{\sqrt3}{4}a^2c$; correcting it halves the loop number densities of the calibrated set, so the correction is opt-in (`calibration.build_sim(physical_omega=True)`), not the default.

## Numerical formulation

- **Right-hand side.** One templated function, `zrcore::rhs_core`, instantiated for `double` (the residual) and for a forward-mode dual number (`model/forward_mode_dual.h`), which gives the exact Jacobian in one sweep. Concentrations are floored at `C_floor` before use, and a component at the floor cannot decrease.
- **Integrator.** `model/stiff_ode_integration.cpp` (targets `solver` and `jacobian_check` of `model/CMakeLists.txt`) drives SUNDIALS 7.1.1 CVODES, BDF of order 1 to 5 by default (Adams and ARKODE DIRK tables are options), with dense, band or SPGMR linear solvers. The accumulators are CVODES quadratures, which shrinks the implicit system from 19 to 13 unknowns standalone and to 9 with the mobile species frozen. A batch mode integrates many independent cases on OpenMP threads, each with its own SUNDIALS context.
- **Immobile operator.** `model/immobile_population_step.run_immobile_step` sets `freeze_mobile=1` ($`dC_m/dt=0`$ for the four mobile species), puts the mobile concentrations of the fast spatial solve into $`y_{0..3}`$ at every node, and advances the loop populations over one dose interval with each node a batch case. A failed case is retried with tighter `rtol`. This is the slow sweep of the operator-split march.
- **Not yet on `solvers/`.** The driver still creates CVODE itself; its move onto `solvers/deterministic/ode/cvode` (`CvodeDriver`) is listed as later work in `solvers/deterministic/ode/PLAN.md`, to be done with the bit-for-bit lock held. The C++ core is not declared to the engine as a network.
- **Python.** DisloCluster's 12-state `RateEquations.ode_system` (`model/uniform_rate_equations.py`) is an earlier form, not a specification of the C++ core.

## Verification

Tests: `validation/tests/microstructure/mean_field_cluster_dynamics/zirconium/test_dislocluster_migration.py`. Both skip when the solver is not built.

| Test | What it checks | Criterion |
|---|---|---|
| `test_immobile_operator_reproduces_locked_trajectory` | the immobile operator on 512 nodes of DisloCluster's 500 nm hexagonal self-consistent run (`loop_model = 1`), 8 dose intervals from 0 to 10 dpa at $10^{-7}$ dpa/s, against `reference/immobile_operator_trajectory.npz` (inputs in `reference/immobile_operator_inputs.npz`), locked from DisloCluster `735c552` | trajectory SHA-256 bit for bit (8 intervals x 512 nodes x 19 states); solver arguments rebuilt identically; material-file SHA-256 equal |
| `test_automatic_differentiation_jacobian_matches_central_differences` | `jacobian_check` at the locked case's initial state and at sampled trajectory states | exit code 0 at the initial state; each flagged entry agrees within 1e-4 at some central-difference step between 1e-4 and 1e-8 |

The bit-for-bit lock holds only with the SUNDIALS build it was made with. The test hashes the linked libraries against `reference/immobile_operator_sundials.json` and skips with that reason otherwise; another 7.1.1 build differs by at most 5e-12 absolute.

The point-defect balance is available through the accumulators (`immobile_population_step.ACCUMULATOR_SLICE`), but no test in this folder asserts a conservation residual of the uniform model. The retired spatial model's tests (`validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/`, at the tag since 1.0.56) exercised the operator inside the march.

## Assumptions and limits

- Uniform (0-D) mean field: no spatial gradients; in the spatial march the mobile field is held fixed over each dose interval (first-order splitting error).
- Tri-interstitials have the migration energy of di-interstitials ($`\omega_{3i}=\omega_{2i}`$), and network absorption of $2i$ and $3i$ uses $`\omega_i`$.
- Clusters of four or more interstitials are loops; there is no explicit size grid. Without moments every loop in a family has the mean size; with moments the size distribution is closed as a log-normal, inverted as if untruncated even when a cap `r_max_loop` truncates it.
- Thermal interstitial emission is neglected. The lifetime law for vacancy loops (`emission_model = 0`) does not satisfy detailed balance.
- The legacy layout has the phenomenological $(1\pm\delta)$ efficiencies and lumped interstitial fluxes; the 28-parameter calibration belongs to it. Results computed without `calibration.py`'s overrides are a different model.
- The atomic volume of the calibrated set is not the hcp value (see above).
- Validity range: `model_card.yaml` says "to be declared (phase 6)". Irradiation hardening of zirconium is not built.

## References

- C. H. Woo, "The sink strength of a dislocation loop in the effective medium approximation," J. Nucl. Mater. 98 (1981) 279-294. doi:10.1016/0022-3115(81)90154-9
- C. H. Woo, "Theory of irradiation deformation in non-cubic metals: effects of anisotropic diffusion," J. Nucl. Mater. 159 (1988) 237-256.
- G. Po, "A tensorial derivation of the DAD effect," internal technical note, University of Miami (2026).
- J. F. March-Rico, B. D. Wirth, "Stress states and point defect capture radii of dislocation a-loops and c-loops in alpha-zirconium," J. Nucl. Mater. 587 (2023) 154752. doi:10.1016/j.jnucmat.2023.154752
- J. F. March-Rico, S. Blondel, B. D. Wirth, "Atomistically-informed cluster dynamics modeling of concurrent interstitial and vacancy a-loop evolution in irradiated alpha-zirconium," Acta Mater. 288 (2025) 120777. doi:10.1016/j.actamat.2025.120777
- A. C. Hindmarsh et al., "SUNDIALS: Suite of nonlinear and differential/algebraic equation solvers," ACM Trans. Math. Softw. 31 (2005) 363-396. doi:10.1145/1089014.1089020
- N. M. Ghoniem, "A generalized graph-based cluster dynamics framework for irradiated materials," J. Nucl. Mater. (2026), submitted.
- N. M. Ghoniem and co-authors, "Self-consistent spatially resolved cluster dynamics of zirconium," J. Nucl. Mater., in preparation: `docs/Papers/spatial_cluster_dynamics/SC_manuscript/` (bibliography `self-consistent.bib`) and the expanded document `self_consistent_SRCD/`.
