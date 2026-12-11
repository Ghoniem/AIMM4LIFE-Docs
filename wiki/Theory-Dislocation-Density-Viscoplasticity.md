# Dislocation-density viscoplasticity: theory

The model describes EUROFER 97, and ferritic–martensitic steels like it, at a material point under creep and cyclic loading. Its unknowns are three dislocation densities (mobile, static and in the subgrain walls), the subgrain radius, and the strain and backstress they produce. It has two loading cases: the Ghoniem–Matthews–Amodeo (GMA) creep model at constant stress, and its cyclic viscoplastic extension on a prescribed strain or stress history. Since release 0.5.0 the cyclic law also exists in three dimensions, as a backward-Euler material-point update with an exact consistent tangent, behind the C ABI used by external finite-element hosts. For the code, the presets and how to run it, see [Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md). Code: `material_models/microstructure/mean_field_dislocation_density/`.

## Mean-field hardening, creep relaxation and the J4 calibration

In tension, an unrestricted saturation back stress allowed the earlier J2 set to continue hardening above the measured EUROFER 97 curve. The revised law bounds the saturation stress by the capacity of a dislocation pile-up over one lath width. It uses a single-obstacle energy scale for bowing. The reversal rule accounts for the slow and fast back stresses. In J4, diffusion relaxes the pile-up constraint when climb is fast compared with plastic straining.

```math
X_b=k_{Xb}\mu b/w,\qquad E_b=k_{Eo}\mu b^3
```

```math
\frac{1}{X_{\rm sat,b}}=\frac{1}{X_{\rm sat}}+\frac{\phi}{X_b}
```

```math
\phi=\frac{\dot p}{\dot p+k_{Xbr}D_s/w^2}
```

Here $w$ is the lath width, $D_s$ is the diffusivity entering the head-climb law, and $\dot p$ is the accumulated plastic strain rate. At high strain rate the lath contributes its full inverse-stress bound. At low strain rate its contribution decreases, allowing recovery of the creep stress dependence. PR #401, PR #402

The adopted J4 set covers creep, cycles, holds and tension. All 20 assessed fatigue lives fell within a factor of two. The creep-rate RMS errors ranged from 0.030 to 0.078 decade over 450–650 °C. Two creep-rate criteria still failed, and the damage exponent was unidentified at 623 and 723 K. The named J2 set and the driver’s alloy mappings remain available. PR #403

## State and variables

| Symbol | Meaning | Unit | Creep | Cyclic | 3D update |
|---|---|---|---|---|---|
| $`\rho_m`$ | mobile dislocation density: glides inside subgrains and carries the strain | m⁻² | yes | yes | yes |
| $`\rho_s`$ | static density: held at the subgrain walls, not yet part of them | m⁻² | yes | yes | yes |
| $`\rho_b`$ | boundary density: the dislocations that make up the walls | m⁻² | yes | yes | yes |
| $`R_{sb}`$ | subgrain radius | m | yes | yes | yes ($R$) |
| $\varepsilon$ | creep strain | 1 | yes | | |
| $`\varepsilon_{vp}`$, $\boldsymbol\varepsilon^{vp}$ | viscoplastic strain (scalar, or tensor in Voigt order 11, 22, 33, 23, 13, 12) | 1 | | yes | yes (6) |
| $p$ | accumulated viscoplastic strain | 1 | | yes | yes |
| $X$, $\mathbf X$ | backstress (scalar, or deviatoric tensor) | Pa | | yes | yes (6) |

In the network declaration (`model/network_declaration.py`) the three densities are populations and the other unknowns are auxiliary variables: `subgrain_radius` and `strain` in the creep model, `viscoplastic_strain`, `accumulated_strain`, `backstress` and `subgrain_radius` in the cyclic one ([Auxiliary variables](Auxiliary-Variables.md)). The 3D state has 17 entries, in the order of `StateIndex` in `solvers/deterministic/nonlinear/material_point_update/material_point_update.hpp`, listed in `model_card.yaml` (`state_layout`). The model is thermal: it has no irradiation term.

## Governing equations

### Stresses

The obstacle spacing $\lambda$ combines the dislocation spacing and the precipitate spacing, with $`N_p`$ the number density and $`r_p`$ the mean radius of the precipitates:

```math
\frac{1}{\lambda}=\sqrt{\rho_{obs}}+\sqrt{N_p\,r_p},\qquad
\rho_{obs}=\begin{cases}\rho_m & \text{(mobile spacing)}\\ \rho_m+\rho_s & \text{(forest spacing)}\end{cases}
```

The option `lambda_forest` selects the spacing (`"mobile"` or `"forest"`); the creep model uses the mobile spacing.

The long-range internal stress is the bowing stress between obstacles plus the field of the static dislocations, with the shear modulus $`\mu=E/[2(1+\nu)]`$, the Burgers vector $b$ and the coefficient $\xi$:

```math
\sigma_i=\frac{\mu b}{2\pi\lambda}+\xi\,\mu b\sqrt{\rho_s}
```

In the creep model the effective stress is $`\sigma_e=\tau_{oct}-\sigma_i-\sigma_o`$, with $`\tau_{oct}`$ the applied octahedral shear stress and $`\sigma_o`$ the friction stress. In the cyclic model the stress follows Hooke's law under strain control, $`\sigma=E(\varepsilon-\varepsilon_{vp})`$ (under stress control $`\varepsilon=\sigma/E+\varepsilon_{vp}`$), and the thermal stress is taken relative to the backstress:

```math
\eta=\sigma-X,\qquad \sigma^{*}=\lvert\eta\rvert-\sigma_i-\sigma_{sb}-\sigma_o,\qquad \sigma_{sb}=k_{sb}\,\frac{\mu b}{R_{sb}}
```

### Glide and climb

Glide is linear in the driving stress (the creep model, and `glide_law` = `"linear"`) or a hyperbolic sine on the obstacle spacing (`"thermally_activated"`), with $\Omega$ the atomic volume, $`k_BT`$ the thermal energy, $`a_1`$ and $`W_g`$ the prefactor and activation energy of the linear law, $`\nu_D`$ the attempt frequency, $`U_g`$ the activation energy and $V$ the activation volume:

```math
\begin{gathered}
v_g=a_1\,e^{-W_g/k_BT}\,\frac{\sigma^{*}\Omega}{k_BT}, \\
\text{or}\quad v_g=\nu_D\,\lambda\,e^{-U_g/k_BT}\sinh\!\left(\frac{\sigma^{*}V}{k_BT}\right),\quad V=\tfrac12\,k_V\,b^2\lambda
\end{gathered}
```

The creep model uses $`\sigma_e`$ in place of $`\sigma^*`$. In the cyclic model $`v_g=0`$ for $`\sigma^*\le 0`$. The flow is Orowan's, $`\dot p=\rho_m b\,v_g`$, with $`\dot\varepsilon_{vp}=\mathrm{sgn}(\eta)\,\dot p`$ (and $\mathrm{sgn}(0)=+1$); in creep the strain rate is $`d\varepsilon/dt=\rho_m b\,v_g`$.

Climb is limited by jogs (concentration $`c_{jog}`$) and by self-diffusion ($`D_s`$):

```math
\begin{gathered}
v_{cs}=c_{jog}\,2\pi\,\frac{D_s}{b}\,\frac{\Omega\sigma_s}{k_BT}\,\frac{1}{\ln\!\big(1/\sqrt{b/R_{sb}}\big)}, \\
v_{cm}=c_{jog}\,2\pi\,\frac{D_s}{b}\,\frac{\Omega\sigma_m}{k_BT}\,\frac{1}{\ln\!\big(1/\sqrt{b^2\rho_m}\big)}
\end{gathered}
```

with $`\sigma_s=\alpha\mu b\sqrt{\rho_s}`$, $`\sigma_m=\alpha\mu b\sqrt{\rho_m}`$ and $`\alpha=1/[\pi(1-\nu)]`$. Three diffusivities share the pre-exponential $`D_o`$: pipe $`D_p=D_oe^{-E_{core}/k_BT}`$, $`D_v=D_oe^{-E_m/k_BT}`$ and self-diffusion $`D_s=D_oe^{-E_s/k_BT}`$.

### Subgrain walls

The spacing of dislocations in a wall, the wall energy, the pressure that drives subgrain growth, and the wall mobility (a pipe channel plus a lattice channel, with $`\gamma_{SF}`$ the stacking-fault energy) are

```math
h=\frac{1}{R_{sb}(\rho_s+\rho_b)},\qquad \gamma_{sb}=\tfrac13\,\mu b^2\rho_bR_{sb},\qquad p_s=\tfrac43\,\mu b^2\rho_b,
```

```math
\begin{gathered}
M_{sb}=\frac{2\pi\,b\,D_p\,\Omega}{h^2\,k_BT}+\frac{2\pi\,\eta_v\,D_v\,\Omega}{b\,k_BT}, \\
\eta_v=10^{3}\,c_{jog}\,b\left(\frac{\gamma_{SF}}{\mu b}\right)^{2}, \\
\Delta p=p_s-2\pi r_p^2N_p\,\gamma_{sb}
\end{gathered}
```

where $\Delta p$ is the net pressure after pinning by precipitates.

### Rate equations

The cyclic model (the creep model has $`k_{gen}=1`$, $`k_b=0`$, $`k_R=k_{Rlin}=0`$, and writes its climb terms divided by $`v_g`$ inside the bracket that $`v_g`$ multiplies, which is the same product except at $`v_g=0`$):

```math
\frac{d\rho_m}{dt}=v_g\left[k_{gen}\,\rho_m^{3/2}+\frac{\beta}{h^2R_{sb}}-\frac{\rho_m}{2R_{sb}}-\delta\,\rho_m(\rho_m+\rho_s)\right]-8\,\rho_m^{3/2}\,v_{cm}
```

```math
\frac{d\rho_s}{dt}=v_g\left[\frac{\rho_m}{2R_{sb}}-\delta\,\rho_m\rho_s\right]-\frac{8\,\rho_s\,v_{cs}}{h}
```

```math
\frac{d\rho_b}{dt}=8(1-2\zeta)\,\frac{\rho_s\,v_{cs}}{h}-\frac{\rho_b}{R_{sb}}\,M_{sb}\,\Delta p-k_b\,\rho_b\,\dot p
```

```math
\begin{gathered}
\frac{dR_{sb}}{dt}=M_{sb}\,\Delta p \\
{}-\mu\,\eta_vK_c\,R_{sb}\left[\sqrt{\rho_m+\rho_s}-\frac{K_c}{2R_{sb}}\right]\frac{\Omega D_s}{k_BT} \\
{}+k_R\,\dot p\,(R_{eq}-R_{sb})+k_{Rlin}\,\dot p, \\
R_{eq}=\frac{K_c}{2\sqrt{\rho_m+\rho_s}}
\end{gathered}
```

The terms are, in order: multiplication by sources inside the subgrain; emission from sources in the walls (coefficient $\beta$); immobilization at the walls (mobile becomes static); dynamic recovery by annihilation on glide within the capture distance $\delta$; climb recovery of the mobile population; climb of static dislocations into the walls, of which the boundary gains the fraction $1-2\zeta$; loss of wall dislocations as subgrains grow; strain-driven erosion of the walls; subgrain growth under the net pressure; nucleation of new subgrains toward the Holt size $`R_{eq}`$ ($`K_c`$ is the Holt constant); and the two strain-driven coarsening terms.

The backstress (cyclic model) is of Armstrong–Frederick form, with a saturation value set by the subgrain size and static recovery by climb:

```math
\begin{gathered}
\frac{dX}{dt}=C_X\,\dot\varepsilon_{vp}-\frac{C_X}{X_{sat}}\,X\,\dot p-r_X\,X, \\
X_{sat}=k_X\,\frac{\mu b}{R_{sb}}, \\
r_X=k_{rX}\,\frac{D_s}{b^2}
\end{gathered}
```

It is zero unless $`C_X\gt 0`$ and $`k_X\gt 0`$.

### The law in three dimensions

The 3D update (`solvers/deterministic/nonlinear/material_point_update/material_point_update.hpp`, promoted from the model in 1.3.0) is the $`J_2`$ generalization of the cyclic law, small strain, with isotropic elasticity $\mathbb C$:

```math
\begin{gathered}
\boldsymbol\sigma=\mathbb C:(\boldsymbol\varepsilon-\boldsymbol\varepsilon^{vp}), \\
\boldsymbol\eta=\mathrm{dev}\boldsymbol\sigma-\mathbf X, \\
q=\sqrt{\tfrac32\,\boldsymbol\eta:\boldsymbol\eta}, \\
\mathbf n=\tfrac32\,\boldsymbol\eta/q
\end{gathered}
```

```math
\begin{gathered}
\sigma^*=q-\sigma_i-\sigma_{sb}-\sigma_o, \\
\dot{\boldsymbol\varepsilon}^{vp}=\dot p\,\mathbf n, \\
\dot{\mathbf X}=\tfrac23C_X\dot{\boldsymbol\varepsilon}^{vp}-\frac{C_X}{X_{sat}}\mathbf X\dot p-r_X\mathbf X
\end{gathered}
```

The scalar microstructure $`(\rho_m,\rho_s,\rho_b,R)`$ follows the uniaxial rate equations term for term (`microstructure_rates`). Under uniaxial stress with $`\mathbf X=x\,\mathrm{diag}(\tfrac23,-\tfrac13,-\tfrac13)`$ the equations reduce to the uniaxial ones: $q=\lvert\sigma-x\rvert$ and $`\dot\varepsilon^{vp}_{11}=\dot p\,\mathrm{sgn}(\sigma-x)`$.

## Rate laws, constitutive laws and parameters

Every term above is one declared transition of the network, with kernel 1 and the whole flux in a rate law that reads the three density families as modifiers and the auxiliary variables by name, because the glide velocity couples all populations through the internal stress ([Rate laws](Rate-Laws.md)). The transitions are tabulated on [Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md). There is no conservation law: line length is created and destroyed, and the structural guarantee is that each transfer between populations is declared once with matched loss and gain.

**Creep parameters.** Workbook `parameters/creep_parameters.xlsx`, sheet `steel` (the source's creep notebook): among them $`\tau_{oct}=150`$ MPa, $`\sigma_o=20`$ MPa, $E=177$ GPa, $\nu=0.3$, $b=2.0\times10^{-10}$ m, $\Omega=1.19\times10^{-29}$ m³, $`D_o=2.0\times10^{-5}`$ m²/s, $`E_{core}`$, $`E_m`$, $`E_s`$ = 1.30, 1.40, 2.80 eV, $`W_g=3.74`$ eV, $`a_1=10^{11}`$ m/s, $`c_{jog}=0.0389`$, $`\gamma_{SF}=0.2`$ J/m², $`N_p=1.63\times10^{16}`$ m⁻³, $`r_p=40.5`$ nm, $\delta=4$ nm, $\xi=1$, $\beta=1.15\times10^5$, $\zeta=0.425$, $`K_c=10`$. The initial state is fixed in the kernel: $`\rho_m=10^{14}`$, $`\rho_s=\rho_b=10^{11}`$ m⁻², $`R_{sb}=10`$ µm, $\varepsilon=0$.

**Cyclic parameters.** Workbook `parameters/viscoplasticity_parameters.xlsx`, sheet `EUROFER97_550C`, 38 parameters with unit, description and source: the constants of the creep model, the elastic constants of EUROFER 97 at 550 °C ($E=153.89$ GPa, $\nu=0.3$, from Aktaa and Schmitt), bcc Fe lattice constants ($b=2.48\times10^{-10}$ m), an assumed tempered-martensite microstructure ($`N_p=10^{20}`$ m⁻³, $`r_p=20`$ nm, $`\rho_m(0)=10^{14}`$, $`\rho_b(0)=2\times10^{14}`$ m⁻², $`R_{sb}(0)=0.25`$ µm) and the starting values of the calibration. The options `glide_law` and `lambda_forest` are named strings.

**Calibrated variants.** `parameters/viscoplasticity_calibrated.json` (byte-exact) holds four sets laid over the workbook, a nested ablation: A (`creep_model_recalibrated`, GMA with Hooke's law and signed flow), B (`thermally_activated_glide`), C (`backstress`) and D (`subgrain_coarsening`, the default). They were fitted by bounded least squares (SciPy `least_squares`, trust-region reflective) to seven strain-controlled targets at 823.15 K computed by a Chaboche model of EUROFER 97 (Aktaa and Schmitt): three first-cycle loops at strain ranges 0.6, 1.0 and 1.5 %, two strain rates, a 600 s hold, and the peak stresses over 500 cycles. In variant D: $`U_g=4.957\times10^{-19}`$ J, $`k_V=0.273`$, $\xi=0.00281$, $\delta=1.86\times10^{-8}$ m, $`k_{gen}=0.283`$, $\beta=9.07\times10^{-4}$, $`\rho_s(0)=10^{13}`$ m⁻², $`C_X=55.5`$ GPa, $`k_X=2.287`$, $`k_{rX}=3.20\times10^{-5}`$, $`k_R=4.62`$. $`k_{sb}`$, $`k_b`$ and $`k_{Rlin}`$ are zero in every variant.

**Hardening port.** Since release 0.4.0 the typed port `hardening` (`hardening_parameters/1`) can set $\xi$, $`\sigma_o`$, $`N_p`$ and $`r_p`$ from discrete DD; the value it passes is an assumed one (see [Internal interfaces](Internal-Interfaces.md)).

**Range of validity.** `model_card.yaml` declares 773 to 873 K, an author judgment around the single calibration temperature of 823.15 K, not a calibrated range. Outside it the 3D update is computed and counted, not refused.

## Numerical formulation

| Path | Discretization and solver |
|---|---|
| creep kernel, `model/creep_solver.cpp` | SUNDIALS CVODE (variable-order BDF, Newton, dense direct linear solver); relative tolerance $10^{-3}$ and scalar absolute tolerance $10^{-6}$, set in the code; output at linearly spaced times |
| cyclic kernel, `model/viscoplasticity_solver.cpp` | CVODE, relative tolerance an argument ($10^{-7}$ in calibration and in the driver), absolute tolerances per variable; one segment of the piecewise-linear history at a time, with `CVodeReInit` at each break point; a root function stops the run at $`\lvert\varepsilon_{vp}\rvert=0.5`$; a non-finite right-hand side (an overflowing sinh) is a recoverable error |
| specification, `model/network_declaration.py` | the declared networks, compiled by the engine's mean-field formulation and integrated by `StiffOdeIntegration` (SciPy BDF, finite-difference Jacobian on the declared sparsity); `model/control_path.py` marches the loading history segment by segment as the kernel does, reading the same 12-digit history text |
| 3D update, `solvers/deterministic/nonlinear/material_point_update/material_point_update.hpp` | backward Euler over an increment $\Delta\boldsymbol\varepsilon$, $\Delta t$; see below |

Both C++ kernels are built with CMake through the compiled-solver bridge ([Compiled kernels](Compiled-Kernels.md)), and both take `--evaluate_rhs=<state file>` to print one right-hand side with 17 significant digits, the comparison target of the declaration.

**Backward Euler and the local problem.** With the trial deviatoric stress $\mathbf s^{tr}$ and

```math
\theta=\Big(1+\frac{C_X}{X_{sat}}\Delta p+r_X\Delta t\Big)^{-1},\qquad
\mathbf X_{n+1}=\theta\big(\mathbf X_n+\tfrac23C_X\Delta p\,\mathbf n\big),
```

the overstress at the end of the step is parallel to $`\boldsymbol\xi=\mathbf s^{tr}-\theta\mathbf X_n`$, so a radial return gives

```math
\begin{gathered}
\mathbf n=\tfrac32\,\boldsymbol\xi/q_\xi, \\
q=q_\xi-(3G+\theta C_X)\Delta p, \\
\boldsymbol\sigma_{n+1}=\boldsymbol\sigma^{tr}-2G\Delta p\,\mathbf n
\end{gathered}
```

with $G=\mu$ the shear modulus. The local unknowns are $`\mathbf z=(\Delta p,\ln\rho_m,\ln\rho_s,\ln\rho_b,\ln R)`$ at the end of the step, with residuals

```math
\begin{gathered}
r_0=\frac{\Delta p-\Delta t\,\rho_mb\,v_g(\sigma^*)}{\varepsilon_0}, \\
r_k=1-\frac{y_{k,n}}{y_k}-\Delta t\,\frac{\dot y_k}{y_k}\quad(y_k=\rho_m,\rho_s,\rho_b,R), \\
\varepsilon_0=10^{-6}
\end{gathered}
```

Newton's method with backtracking solves $\mathbf r(\mathbf z)=\mathbf 0$ on a Jacobian from forward-mode automatic differentiation (`solvers/include/aimms/forward_dual.hpp`) and stops when the full correction is below $10^{-11}$. An increment whose iteration fails is split in halves, up to $2^{12}$ parts.

**Consistent tangent.** In each part one forward-mode pass seeds 28 directions (the five unknowns, the six strain increments and the 17 state entries $\mathbf u$ at the part's start). The implicit-function theorem gives

```math
\frac{d\mathbf z}{d\mathbf u}=-\Big(\frac{\partial\mathbf r}{\partial\mathbf z}\Big)^{-1}\frac{\partial\mathbf r}{\partial\mathbf u},\qquad
\frac{d\boldsymbol\sigma}{d\mathbf u}=\frac{\partial\boldsymbol\sigma}{\partial\mathbf u}+\frac{\partial\boldsymbol\sigma}{\partial\mathbf z}\frac{d\mathbf z}{d\mathbf u}
```

and the derivatives are chained over the parts of a split increment (part $k$ of $m$ sees the strain $`\boldsymbol\varepsilon_n+\tfrac{k+1}{m}\Delta\boldsymbol\varepsilon`$). The result is the derivative of the discrete update, the consistent tangent of Simo and Taylor. At the ABI strains carry engineering shears and stresses tensor shears; the COMSOL socket doubles the tangent's shear columns and forms $\Delta t$ and $\Delta\boldsymbol\varepsilon$ from the last converged step kept in the state ([External interfaces](External-Interfaces.md)).

## Verification

| Test | What it checks |
|---|---|
| `test_cyclic_plasticity_migration.py` in `validation/tests/microstructure/mean_field_dislocation_density/` | the C++ kernels on 39 runs (creep curve, 35 calibration runs, 3 validation runs) against the locked output of Cyclic-Plasticity `v1.2.1`, by SHA-256, character for character; the parameter files and histories are the frozen ones. With another SUNDIALS build the rows are compared to $10^{-3}$ |
| `test_dislocation_network.py` (same folder) | every term declared once; one right-hand side of the declared creep and cyclic networks against `--evaluate_rhs` within $10^{-12}$ relative (measured $1.8\times10^{-13}$ creep, $3.8\times10^{-15}$ cyclic); the engine's creep curve against the locked curve (within $4\times10^{-3}$); the engine's first-cycle loops against the locked loops (stress within 0.02 MPa bound, measured at most 0.0026 MPa) |
| `test_calibration_errors.py` (same folder) | the calibration RMS errors of variants A to D (35.3, 31.5, 14.0, 12.7 MPa) and the validation errors on three 300-cycle histories not used in the fit (11.0, 5.6, 18.5 MPa), against the locked Chaboche responses |
| `test_simulation_driver.py` (same folder) | named-string options, the layering workbook → variant → overrides, the smoke and creep presets, a constant-stress history on the cyclic solver |
| `test_material_point_abi.py` in `validation/tests/interfaces/` | the 3D update: the elastic response at $\Delta t=0$ against isotropic elasticity ($10^{-13}$); the AD tangent against central differences for four calibrated sets ($10^{-7}$; measured $1.4\times10^{-10}$ to $1.2\times10^{-9}$); one ±1 % uniaxial cycle against the uniaxial CVODE solver at rtol $10^{-9}$ ($4\times10^{-3}$ at 1200 steps, first order); the locked non-proportional path `reference/material_point_abi_nonproportional.json` ($10^{-12}$); the card's state layout; out-of-range updates counted |
| `test_comsol_external_material.py`, `test_comsol_live_run.py` (same folder) | the COMSOL socket equals the ABI at round-off; `Jac` against central differences with tensor shears ($10^{-6}$); a free-sided bar by Newton on `Jac`; the recorded COMSOL 6.2 single-element run `reference/comsol_live_single_element.json` against the ABI ($2\times10^{-6}$, measured $5.5\times10^{-7}$ with manual steps) |

Locked references: `reference/creep_reference.npz`, `viscoplasticity_calibration.npz`, `viscoplasticity_validation.npz`, `chaboche_loops.npz` and `reference_manifest.json`, locked by `scripts/lock_cyclic_plasticity_reference.py`. See Locked references.

## Assumptions and limits

These are recorded in the paper as properties of the migrated kernels, not corrected (physics does not change in a move):

- **No sign guard in the creep kernel.** $`v_g`$ is evaluated for any $`\sigma_e`$; a negative effective stress would give negative glide fluxes. In the reported runs $`\sigma_e`$ stays positive. The cyclic kernel has the guard.
- **Climb divided by $`v_g`$ in the creep kernel**, which is $0/0$ at $`v_g=0`$; the declaration repeats the order of operations.
- **Loose fixed tolerances in the creep kernel** ($10^{-3}$, one scalar absolute tolerance $10^{-6}$, which controls $`R_{sb}`$ only to about a tenth of its initial value per step); the engine at $10^{-8}$ differs by up to $4\times10^{-3}$. The initial state is fixed in the code and output times are linear.
- **Dimensional form of $`\eta_v`$.** As coded $`\eta_v`$ is a length, so the lattice term of $`M_{sb}`$ is not homogeneous with the core term and the nucleation term of $`dR_{sb}/dt`$ is not a velocity. Both are negligible with the workbook values; the intended form is to be checked against Ghoniem, Matthews and Amodeo (1990).
- **Identifiability.** $`k_{gen}`$, $\beta$ and $\delta$ are correlated, and $`\rho_s(0)`$ trades off against $\xi$; values move by orders of magnitude between variants, and $`\rho_s(0)`$ went to a bound of the fit.
- **The calibration target is a model.** The Chaboche responses (deformation only, no damage) are the reference, not experiments; the Chaboche solver is not in AIMMS.
- **One temperature.** Calibration at 550 °C only. The C++ kernels are uniaxial; the 3D update is small strain, isotropic, $`J_2`$. No damage, no irradiation term.
- **Slow rates and holds** carry the largest errors (26 MPa at $3\times10^{-5}$ s⁻¹; 78 MPa with a hold in every cycle at $N=8$); softening starts early and saturates slowly.
- **Creep and cyclic parameter sets are not one set.** The creep results are those of the GMA model with its own parameters, not a prediction for EUROFER 97.
- **Exact text depends on the SUNDIALS build**; the 500-cycle run differed by $5\times10^{-5}$ with another build.
- The 3D update against COMSOL with adaptive steps differs by 0.44 %, a difference of time discretization.

## References

From `dislocation_density_viscoplasticity.bib` and the reference list of `external_interfaces.tex`:

- N. M. Ghoniem, J. R. Matthews, R. J. Amodeo, "A dislocation model for creep in engineering materials", *Res Mechanica* 29 (1990) 197–219.
- J. Aktaa, R. Schmitt, "High temperature deformation and damage behavior of RAFM steels under low cycle fatigue loading: Experiments and modeling", *Fusion Engineering and Design* 81 (2006) 2221–2231, doi:10.1016/j.fusengdes.2006.03.002.
- J. J.-K. Chiu, *Dislocation-Based Finite Element Modelling of Elasto-plastic Material Deformation*, M.S. thesis, University of California, Los Angeles (2004).
- D. L. Holt, "Dislocation cell formation in metals", *Journal of Applied Physics* 41 (1970) 3197–3201, doi:10.1063/1.1659399.
- E. Orowan, "Problems of plastic gliding", *Proceedings of the Physical Society* 52 (1940) 8–22, doi:10.1088/0959-5309/52/1/303.
- P. J. Armstrong, C. O. Frederick, "A mathematical representation of the multiaxial Bauschinger effect" (CEGB report RD/B/N731, 1966), reprinted in *Materials at High Temperatures* 24 (2007) 1–26, doi:10.3179/096034007X207589.
- J.-L. Chaboche, "A review of some plasticity and viscoplasticity constitutive theories", *International Journal of Plasticity* 24 (2008) 1642–1693, doi:10.1016/j.ijplas.2008.03.009.
- A. C. Hindmarsh et al., "SUNDIALS: Suite of nonlinear and differential/algebraic equation solvers", *ACM Transactions on Mathematical Software* 31 (2005) 363–396, doi:10.1145/1089014.1089020.
- L. F. Shampine, M. W. Reichelt, "The MATLAB ODE suite", *SIAM Journal on Scientific Computing* 18 (1997) 1–22, doi:10.1137/S1064827594276424.
- M. A. Branch, T. F. Coleman, Y. Li, "A subspace, interior, and conjugate gradient method for large-scale bound-constrained minimization problems", *SIAM Journal on Scientific Computing* 21 (1999) 1–23, doi:10.1137/S1064827595289108.
- J. C. Simo, R. L. Taylor, "Consistent tangent operators for rate-independent elastoplasticity", *Computer Methods in Applied Mechanics and Engineering* 48 (1985) 101–118, doi:10.1016/0045-7825(85)90070-2.
- J. C. Simo, T. J. R. Hughes, *Computational Inelasticity*, Springer, New York (1998), doi:10.1007/b98904.
- M. Ortiz, E. P. Popov, "Accuracy and stability of integration algorithms for elastoplastic constitutive relations", *International Journal for Numerical Methods in Engineering* 21 (1985) 1561–1576, doi:10.1002/nme.1620210902.
- N. M. Ghoniem, *Cyclic-Plasticity*, version 1.2.1, https://github.com/Ghoniem/Cyclic-Plasticity (2026), tag `v1.2.1`.

Papers: `docs/Papers/dislocation_density_viscoplasticity/` (the creep model and the cyclic extension) and `docs/Papers/external_interfaces/` (the 3D update, the tangent, the COMSOL run).
