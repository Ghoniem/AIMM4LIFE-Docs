# Z-pinch heat flux model: theory

The model describes a circuit-driven Z-pinch plasma column and the heat flux and erosion it delivers to the cathode. The discharge circuit drives a radially compressing plasma column, and the computed plasma state supplies a Bohm-sheath heat flux and a material-dependent erosion estimate. There are two model families. The **lumped compression model** has one radius, line densities and two temperatures. The **axial finite-volume model** resolves cells between the anode and the cathode around a common current. The model page is [Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md); the code is `material_models/transport/z_pinch_heat_flux_model/`. The equations are those of the frozen source, ZapRepo `HeatFluxModel/` at `8352c90`. This page follows the technical documentation `docs/Papers/z_pinch_heat_flux_model/z_pinch_heat_flux_model.tex`, which states that its equations describe the physical terms only: the source's floors, bounds, derivative guards and conditional branches are kept in the executable specification (`model/compression_solver.py`, `model/axial_solver.py`) and are not written out here.

## State and variables

**Lumped model.** For a column of length $\ell$ and radius $`r_p`$, the cross-section is $`A=\pi r_p^2`$. The electron and neutral line densities are $`N_e=A n_e`$ and $`N_n=A n_n`$ (m⁻¹), with $`n_e`$, $`n_n`$ the volume densities. The native state has 13 entries:

```math
\mathbf{y}_0=(I,N_e,N_n,T_e,T_i,r_p,v_r,E_{\mathrm{in}},E_{\mathrm{ext}},E_{\mathrm{rad}},E_{\mathrm{tr}},E_{\mathrm{visc}},E_{\mathrm{ion}})
```

- $I$ is the current (A).
- $`T_e`$ and $`T_i`$ are the electron and ion temperatures (eV).
- $`v_r`$ is the radial velocity.
- The $`E_k`$ are cumulative energies (J): source input, external Ohmic loss, radiation, transport, viscous dissipation, and the ionization term.

An optional snubber voltage $`V_C`$ follows $I$, giving 14 entries. $e$ is the elementary charge, so $`eT_e`$ is an energy in joules.

**Axial model.** Cell centers run from the anode at $z=0$ to the cathode at $z=\ell$. Cell $j$, of width $`\Delta z_j`$, carries

```math
\mathbf{y}_j=(G_{f,j},G_{n,j},G_{Z,j},M_j,W_{e,j},E_{i,j},r_{p,j},v_{r,j})
```

| State | Units | Definition |
|---|---|---|
| $`G_f`$ | m⁻¹ | fuel-ion line density, $`A n_f`$ |
| $`G_n`$ | m⁻¹ | fuel-neutral line density, $`A n_n`$ |
| $`G_Z`$ | m⁻¹ | impurity-ion line density, $`A n_Z`$ |
| $M$ | kg/s | axial momentum line density, $A\rho u$ |
| $`W_e`$ | J/m | electron internal line energy, $`\tfrac32 A n_e eT_e`$ |
| $`E_i`$ | J/m | ion total line energy, $`A U_i+\tfrac12 A\rho u^2`$ (includes axial kinetic energy) |
| $`r_p`$, $`v_r`$ | m, m/s | local radius and radial velocity |

Here $\rho$ is the mass density, $u$ the axial velocity, and $`U_i`$ the ion internal energy density. The cell entries are followed by the current, the optional snubber voltage and seven cumulative energy channels: $`8N_z+8`$ unknowns for $`N_z`$ cells, or $`8N_z+9`$ with a snubber.

**Engine declaration.** In the lumped graph, the populations are $`N_e`$ and $`N_n`$. In the axial graph, they are $`G_f`$, $`G_n`$ and $`G_Z`$ per cell. Everything else (current, temperatures or line energies, geometry, velocities, energy channels) is an auxiliary variable. The assembled system is MF–DET:

```math
\dot{\mathbf{x}}=S\,\mathbf{J}(t,\mathbf{x},\mathbf{a}),\qquad \dot{\mathbf{a}}=\mathbf{f}_a(t,\mathbf{x},\mathbf{a}),
```

with $\mathbf{x}$ the populations, $\mathbf{a}$ the auxiliary variables, $S$ the stoichiometric matrix and $\mathbf{J}$ the transition rates.

## Governing equations

**Circuit.** The total inductance is $`L_{\mathrm{tot}}=L_{\mathrm{ext}}+L_p(r_p)`$ and the total resistance is $`R_{\mathrm{tot}}=R_{\mathrm{ext}}+R_p(T_e,r_p)`$, with $`L_p`$ and $`R_p`$ the plasma inductance and resistance. Away from the current quench and the optional compression-work correction,

```math
\frac{dI}{dt}=\frac{V_b(t)-V_C-I R_{\mathrm{tot}}-I\dot L_p}{L_{\mathrm{tot}}},\qquad
\dot L_p=-\frac{\mu_0\ell}{2\pi r_p}v_r,
```

with $`V_b(t)`$ the drive voltage and $`\mu_0`$ the vacuum permeability. With a snubber, $`\dot V_C=I/C_{\mathrm{snub}}`$; otherwise $`V_C=0`$.

**Ionization and recombination.** The net volume chemistry rate is

```math
\mathcal{R}=\nu_{\mathrm{ion}}n_n-\nu_{\mathrm{rec}}n_e,\qquad
\nu_{\mathrm{ion}}=\min\{k_{\mathrm{ion}}(T_e)\,n_e,\ \nu_{\max}\},\qquad
\nu_{\mathrm{rec}}=\alpha_{\mathrm{rec}}(T_e,n_e)\,n_e,
```

with $`k_{\mathrm{ion}}`$ the ionization rate coefficient, $`\nu_{\max}`$ its cap, and $`\alpha_{\mathrm{rec}}`$ the recombination coefficient. Then

```math
\dot N_e=A\mathcal{R},\qquad \dot N_n=-A\mathcal{R},\qquad \frac{d}{dt}(N_e+N_n)=0 .
```

The sum is a fuel inventory, not a charge conservation law.

**Temperatures.** The Ohmic power is $`P_\Omega=I^2R_p`$. With the plasma volume $`V_p=A\ell`$ and the electron heating fraction $`f_{\Omega e}`$, the Ohmic heating rates are $`q_{\Omega e}=f_{\Omega e}P_\Omega/(eV_p)`$ and $`q_{\Omega i}=(1-f_{\Omega e})P_\Omega/(eV_p)`$, in eV m⁻³ s⁻¹. Before derivative clipping,

```math
\dot T_e=\frac{q_{\Omega e}-q_{ei}-q_{\mathrm{rad}}-q_{\mathrm{loss},e}-E_{\mathrm{ion}}^{\mathrm{eff}}\mathcal{R}}{\tfrac32\tilde n_e}-(\gamma_e-1)\,T_e\frac{d\ln V_p}{dt},
```

```math
\dot T_i=\frac{q_{\Omega i}+q_{ei}-q_{\mathrm{loss},i}}{\tfrac32\tilde n_e}-(\gamma_i-1)\,T_i\frac{d\ln V_p}{dt}.
```

The terms are:

- $`q_{ei}`$: the electron–ion exchange;
- $`q_{\mathrm{rad}}`$: the enabled radiation terms (bremsstrahlung, enhanced, or impurity line radiation);
- $`q_{\mathrm{loss},e}`$, $`q_{\mathrm{loss},i}`$: the transport losses on the loss timescale;
- $`E_{\mathrm{ion}}^{\mathrm{eff}}`$: the effective ionization energy (eV), an input. It is not the cumulative channel $`E_{\mathrm{ion}}`$;
- $`\gamma_e`$, $`\gamma_i`$: the compression exponents;
- $`\tilde n_e=\max(n_e,10^{16}\ \mathrm{m^{-3}})`$: a guard on the denominator.

The compression terms act only when their switch is on.

**Radial motion.** The azimuthal field, magnetic pressure and thermal pressure are $`B_\theta=\mu_0|I|/(2\pi r_p)`$, $`p_{\mathrm{mag}}=B_\theta^2/(2\mu_0)`$ and $`p_{\mathrm{th}}=n_e e(T_e+T_i)`$. With the line mass $`m_\ell=(n_e+n_n)m_iA`$ and ion mass $`m_i`$,

```math
\dot r_p=v_r,\qquad
m_\ell\dot v_r=2\pi r_p(p_{\mathrm{th}}-p_{\mathrm{mag}})-\gamma_{\mathrm{eff}}m_\ell v_r-c_{\mathrm{drag}}v_r|v_r|+F_{\mathrm{wall}},
```

with $`\gamma_{\mathrm{eff}}`$ an effective damping rate (which can increase during compression), $`c_{\mathrm{drag}}`$ a quadratic drag coefficient, and $`F_{\mathrm{wall}}`$ a repulsive wall force with a stored wall energy. A radius-floor arrest and acceleration clipping back up this closure. The wall is a reduced-model and numerical device, not a resolved surface. The cumulative channels obey $`\dot E_k=P_k`$, with $`P_k`$ the corresponding power.

**Axial finite volumes.** Every conserved transport quantity $`U_j`$ obeys

```math
\dot U_j=-\frac{F_{j+1/2}-F_{j-1/2}}{\Delta z_j}+Q_j,
```

with $`F_{j\pm1/2}`$ the face fluxes and $`Q_j`$ the sources.

- **Fluxes:** particle and momentum fluxes are first-order upwind in the interior, and energy fluxes are in enthalpy form. The neutral axial velocity is zero.
- **Sources:** chemistry, gas feed, optional cross-field particle loss, impurity injection, and distributed electrode collection.
- **Cathode outflow:** a smoothed velocity floored at the Bohm speed, with depletion limiting.
- **Options:** conduction and viscosity can enter the energy and momentum equations.
- **Radial closures:** two are carried. `dynamic` resolves the radial motion; `equilibrium` relaxes the radius toward pressure balance. A one-cell `compat_0d` mode restores the lumped closures for regression.

**Graph transitions.** Lumped: with $g=A\mathcal{R}$ and $`[x]_+=\max(x,0)`$, two conversions $`N_n\to N_e`$ at rate $`J_+=[g]_+`$ and $`N_e\to N_n`$ at rate $`J_-=[-g]_+`$. Together they recover $`\dot N_e=-\dot N_n=g`$. Axial: with $`g_{s,j}`$ the native derivative of species $s$ in cell $j$, an inflow $`J^{\mathrm{in}}_{s,j}=[g_{s,j}]_+`$ and an outflow $`J^{\mathrm{out}}_{s,j}=[-g_{s,j}]_+`$. There are six families of $`N_z`$ members. Kernels equal one, and the rate laws read the full native state (see [Rate laws](Rate-Laws.md)). These are net channels, not a process-by-process decomposition of feed, chemistry, advection and loss.

**Inventories.** The lumped law has weights $(1,1)$ on $`(N_e,N_n)`$. The axial inventories are

```math
\mathcal{N}_f=\sum_j\Delta z_j\,(G_{f,j}+G_{n,j}),\qquad \mathcal{N}_Z=\sum_j\Delta z_j\,G_{Z,j}.
```

An engine accumulator $`A_{\mathcal{N}}`$ integrates the weighted assembled derivative. The residual $`R_{\mathcal{N}}(t)=\mathcal{N}(t)-\mathcal{N}(0)-[A_{\mathcal{N}}(t)-A_{\mathcal{N}}(0)]`$ checks assembly and integration. It is not an independent ledger of feed, electrode and boundary terms.

**Energy diagnostic.** The energy is nonlinear in the state and is not an engine law. With $`E_{\mathrm{stored}}=E_{\mathrm{mag}}+E_{\mathrm{th}}+E_{\mathrm{kin}}+E_{\mathrm{wall}}+E_{\mathrm{snub}}`$ and $`E_{\mathrm{lost}}=E_{\mathrm{ext}}+E_{\mathrm{rad}}+E_{\mathrm{tr}}+E_{\mathrm{visc}}+E_{\mathrm{ion}}`$ (the axial ledger adds the sheath loss),

```math
R_E^{0\mathrm{D}}=E_{\mathrm{in}}-(E_{\mathrm{stored}}+E_{\mathrm{lost}}),\qquad
R_E^{1\mathrm{D}}=E_{\mathrm{in}}-[E_{\mathrm{stored}}-E_{\mathrm{stored}}(0)]-E_{\mathrm{lost}} .
```

The lumped form keeps the initial stored energy, so its residual need not be zero at $t=0$. This is a source limitation that the model keeps.

## Rate laws, constitutive laws and parameters

**Cathode heat flux, lumped.** The calibrated fractions $`f_n`$ and $`f_T`$ estimate the sheath-edge state from the core:

```math
n_{\mathrm{edge}}=f_n n_{\mathrm{core}},\qquad T_{\mathrm{edge}}=f_T\,(T_e+\gamma_i^{\mathrm{edge}}T_i),\qquad c_s=\sqrt{eT_{\mathrm{edge}}/m_i},
```

```math
q_c=f_B\,n_{\mathrm{edge}}\,c_s\,(\alpha_e+\alpha_s)\,eT_{\mathrm{edge}}\quad[\mathrm{W/m^2}],
```

with a deuterium ion mass, $`\gamma_i^{\mathrm{edge}}`$ the ion weight in the edge temperature, $`c_s`$ the sound speed, $`f_B`$ a transport factor, and $`\alpha_e`$, $`\alpha_s`$ energy-transmission factors.

**Cathode heat flux, axial.** The axial model uses the last cell's computed state, without the edge fractions:

```math
u_B=\sqrt{e(T_e+\gamma_i^{\mathrm{edge}}T_i)/m_i},\qquad q_c=f_B\,n_e\,u_B\,e\,(\alpha_eT_e+\alpha_sT_i).
```

The two forms use different conventions for the transmission factors, and they are kept apart on purpose.

**Fluence and erosion.** The fluence is a cumulative trapezoidal integral, $`\Phi(t)=10^{-4}\int_0^t q_c\,\mathrm{d}s`$ (J/cm²). With $`H_{\mathrm{tot}}`$ the vaporization enthalpy (J/kg) and $`\alpha_{\mathrm{eff}}`$ the material efficiency,

```math
\varepsilon=\frac{10^6\,\alpha_{\mathrm{eff}}}{H_{\mathrm{tot}}}\ [\mathrm{mg/J}],\qquad \dot m''=10^{-4}\,\varepsilon\,q_c\ [\mathrm{mg/(cm^2\,s)}].
```

The source's `model/cathode_erosion.py` defines

```math
H_{\mathrm{tot}}=c_p\,(T_{\mathrm{boil}}-T_{\mathrm{room}})+\frac{H_{\mathrm{fus}}}{M}+\frac{H_{\mathrm{vap}}}{M},
```

with $`c_p`$ the specific heat, $`T_{\mathrm{boil}}`$ and $`T_{\mathrm{room}}`$ the boiling and room temperatures, $`H_{\mathrm{fus}}`$ and $`H_{\mathrm{vap}}`$ the molar heats of fusion and vaporization, and $M$ the molar mass. $`\alpha_{\mathrm{eff}}`$ is calibrated against Kimblin's (1973) vacuum-arc weight-loss data. The high-current correction is $`\varepsilon(I)=\varepsilon_{\mathrm{ref}}(I/I_{\mathrm{ref}})^{n_{\mathrm{hc}}}`$, with $`\varepsilon_{\mathrm{ref}}`$ the erosion coefficient at the reference current $`I_{\mathrm{ref}}`$. For Cu, $`n_{\mathrm{hc}}=\ln(7000/40)/\ln(400)\approx0.862`$; for materials without high-current data it is 0.70. The default cathode material is Cu (`ports.yaml`).

**Parameters.** FuZE reads `parameters/fuze_parameters.xlsx`, and Century reads `parameters/pinch_parameters.xlsx`. The six input files are byte-identical to the source and checked by SHA-256. Selected FuZE inputs, from the published run's `parameters_used.json`:

| Parameter | Value | Role |
|---|---|---|
| column length $\ell$ | 0.5 m | geometry |
| wall radius | 0.1 m | outer scale |
| initial radius $`r_{p,0}`$; minimum radius | 0.05 m; 0.001 m | initial state; guard |
| drive peak | 19 kV | applied voltage |
| external inductance; resistance | 80 nH; 12 mΩ | circuit |
| initial current | 35.8266 kA | breakdown handoff |
| initial $`T_e`$; $`T_i`$ | 20 eV; 10 eV | initial state |
| electron heating fraction $`f_{\Omega e}`$ | 0.85 | Ohmic partition |
| $`\gamma_e`$; $`\gamma_i`$ | 2; 5/3 | compression closure |
| $`E_{\mathrm{ion}}^{\mathrm{eff}}`$ | 40 eV | chemistry energy term |
| duration; output points | 32.75 µs; 1000 | run |
| relative; absolute tolerance | $10^{-6}$; $10^{-9}$ | LSODA |

The Century axial lock uses the frozen workbook defaults on 50 cells. The values of $`f_n`$, $`f_T`$, $`f_B`$, $`\alpha_e`$, $`\alpha_s`$, $`\gamma_i^{\mathrm{edge}}`$, $`k_{\mathrm{ion}}`$, $`\alpha_{\mathrm{rec}}`$ and the resistivity, exchange, radiation and loss closures are in the workbooks and the source code; the paper does not tabulate them. The documentation calls the edge and sheath factors assumptions or calibration inputs.

## Numerical formulation

- **Breakdown.** Stages 0 to 2 (capacitor charge, breakdown, ringing, column formation) are run by `model/electrical_breakdown.py`. They supply the handoff state for compression.
- **Lumped compression.** The Python specification `model/compression_solver.py` integrates the ODEs with scipy `solve_ivp` (LSODA in the FuZE reference, rtol $10^{-6}$, atol $10^{-9}$). A C++ SUNDIALS ARKode driver (`compression_driver.cpp`) builds, but the driver refuses it, because it lacks later Python closures.
- **Axial.** The Python `model/axial_solver.py` (scipy `solve_ivp` with a vector absolute tolerance) or the compiled `axial_driver.cpp` on SUNDIALS CVODE (backend `"compiled"`, case `"century_axial"`). Both executables, `zpinch_solver` and `zpinch1d_solver`, are built from `model/CMakeLists.txt`. The CVODE driver is not yet split onto the solver ABI.
- **Surface response.** Post-processing in `model/response_processing.py` and `model/cathode_erosion.py`. The erosion is not fed back to the plasma.
- **Engine declaration.** `model/network_declaration.py` wraps the native right-hand side as rate laws. It does not substitute new kernels.

## Verification

Tests are in `validation/tests/transport/z_pinch_heat_flux_model/`, and references in its `reference/`.

| Test | What it checks | Reference, tolerance |
|---|---|---|
| `test_migration.py` | FuZE and Century axial trajectories and responses; the lumped initial-store convention; SHA-256 of the six inputs; source manifest; rejection of invalid controls; smoke preset and overrides; the contact-study baseline with its failed goal flags | `fuze.npz`, `century_axial.npz`, `contact_study.npz` with JSON companions, `source_manifest.json`; bit-exact, NaNs in the same positions |
| `test_network_declaration.py` | declared against migrated and independent frozen right-hand sides (both snubber modes, both radial closures); axial C++ against Python right-hand sides; a short engine BDF trajectory and its fuel inventory; energy conventions and the axial accumulators | rtol $2\times10^{-14}$ (declared), $2\times10^{-12}$ (C++ against Python); inventory residual $`\lt 2\times10^{-14}`$ |

The right-hand-side error is $`\epsilon_{\mathrm{RHS}}=\max_k|f_k^{\mathrm{declared}}-f_k^{\mathrm{reference}}|/\max(|f_k^{\mathrm{reference}}|,1)`$, over the derivative components $`f_k`$. The recorded values are zero for the declared forms and $1.22\times10^{-15}$ for C++ against Python. The engine fuel inventory residual is $1.70\times10^{-16}$. The independent frozen checks skip when the ZapRepo export `frozen_source/HeatFluxModel` is absent (4 skipped at the 0.2.0 move).

The locked outputs are:

| Quantity | FuZE (lumped) | Century (axial, 50 cells) |
|---|---|---|
| end time | 32.75 µs | 310 µs |
| peak current | 466.49 kA | 104.83 kA |
| peak heat flux | 13.640 GW/m² | $2.8198\times10^4$ GW/m² |
| final fluence | 10.468 J/cm² | $1.8957\times10^5$ J/cm² |
| surface mass loss | 4.0705 mg/cm² | $7.3711\times10^4$ mg/cm² |
| raw final energy residual | −12.111 J | −248.22 J |

These checks verify the implementation, not experimental accuracy.

## Assumptions and limits

- **Geometry.** The plasma is cross-section averaged, with one radius per lumped region or axial cell. Full three-dimensional plasma and electrode geometry and plasma instabilities are not resolved.
- **Surface loading.** Edge fractions and sheath coefficients are closure parameters that need independent calibration. The heat flux comes from a sheath closure, not a kinetic sheath calculation.
- **Erosion.** It extrapolates vacuum-arc data with a high-current correction. There is no material temperature, melting or evolving geometry, and no feedback of mass loss to the plasma.
- **Energy.** The lumped and axial residuals use different initial-store conventions, and guards and reduced closures affect the ledger.
- **Graph.** The axial channels are net derivatives. A physical decomposition into gross chemistry, transport, feed and electrode channels does not exist yet.
- **Calibration.** Century's very large loading is a frozen-model result, not a prediction. The contact baseline (3 cm attachment, 24 cells) completes but misses all three calibration goals (current, temperature, heat flux). The seven studies' full sweeps have not been replayed.
- **Compiled backend.** The compiled lumped backend is refused; only the axial compiled backend is supported.
- **Validity.** The model card's range of validity is "to be declared (phase 6)".

## References

The paper's bibliography cites only the source code and project documents. It has no `.bib` file and gives no DOIs.

- N. M. Ghoniem, *HeatFluxModel*, ZapRepo, frozen commit `8352c90` (2026). https://github.com/Ghoniem/ZapRepo/tree/8352c90/HeatFluxModel
- N. M. Ghoniem, *ENNDS: Strategy, Architecture, and Integration*, repository specification (2026).
- N. M. Ghoniem, *Lumped Z-pinch compression equations*, frozen-source specification, `model/compression_solver.py`.
- N. M. Ghoniem, *Quasi-one-dimensional axial Z-pinch equations*, frozen-source specification, `model/axial_solver.py`.
- N. M. Ghoniem, *ENNDS declaration of the frozen plasma equations*, `model/network_declaration.py` (2026).
- N. M. Ghoniem, *Cathode response and erosion processing*, `model/response_processing.py` and `model/cathode_erosion.py`.
- N. M. Ghoniem, *Z-pinch migration validation record*, `validation/validation_test_results/plasma_material_interaction/z_pinch_heat_flux_model/` (2026).
- C. W. Kimblin, *J. Appl. Phys.* **44**(7), 3074 (1973). This one is cited in `model/cathode_erosion.py`, not in the paper.
