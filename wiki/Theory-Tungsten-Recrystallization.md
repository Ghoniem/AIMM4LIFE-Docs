# Tungsten recrystallization: theory

This page covers the theory of the cold-worked tungsten application. It models the static recrystallization of 90 % hot-rolled tungsten annealed at 1200 to 1350 °C, and compares it with the measured kinetics of Yu et al. (2017). Irradiated tungsten appears only as a parametric pinning case. The model is stage 7 of the grain-growth plan (release 0.4.19). Its class page is [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md), and the code is in `material_models/networks/tungsten_recrystallization_vertex_dynamics/`.

**The name is not the method.** The vertex form the name promises is not built: the 3D vertex network lacks the I–H transitions. The anneal is mean-field and deterministic (MF-DET). It is the recrystallization network of stage 4 ([Recrystallization kinetics network](Theory-Recrystallization-Kinetics-Network.md)), given tungsten inputs and a stored-energy history. A 3D stochastic lattice anneal ([Stochastic lattice grain dynamics](Theory-Stochastic-Lattice-Grain-Dynamics.md)) checks the grain sizes.

## State and variables

The model's unknown is the recrystallized volume fraction $`X_r(t)`$. The deformed fraction is $`X_d=1-X_r`$. Each variable below is listed with where it comes from.

| Symbol | Meaning | Unit | Status |
|---|---|---|---|
| $`X_r`$, $`X_d`$ | recrystallized and deformed fractions; the network's one conservation law is $`X_d+X_r=1`$ | 1 | evolved |
| $\rho(t)$ | dislocation density of the deformed matrix | m$^{-2}$ | closed form (recovery) |
| $`e_s(t)=\alpha\mu b^2\rho(t)`$ | stored energy per volume, the driving pressure | J m$^{-3}$ | from $\rho$ |
| $G(t)$ | speed of every recrystallization front | m s$^{-1}$ | from $`e_s`$ |
| $R(t)$ | radius of a nucleus born at $t=0$ | m | closed form |
| $`X_{\mathrm{ext}}`$ | extended fraction, $`-\ln(1-X_r)`$ | 1 | Cahn's integral |
| $`N_V`$, $`n_s`$ | nuclei per volume, and per area of prior boundary | m$^{-3}$, m$^{-2}$ | from $`d_{rx}`$ and $`S_V`$ |

The model has no spatial state. The only grain-resolved state belongs to the V7.3 lattice check: site labels on a $96^3$ lattice.

## Governing equations

**Nucleation on the prior boundaries.** Nucleation is Cahn's site saturation on the prior (deformed) grain boundaries. With $`S_V`$ the boundary area per volume and $`n_s`$ the nuclei per boundary area, the 3D extended fraction for a nucleus radius $R$ is

```math
X_{\mathrm{ext}}=2S_V\int_0^R\left(1-e^{-Y(y)}\right)dy,\qquad Y(y)=\pi n_s\left(R^2-y^2\right)
```

Here $Y(y)$ is the extended area with which the nuclei of one boundary cover a point at distance $y$ from it. The KJMA impingement correction gives

```math
X_r=1-e^{-X_{\mathrm{ext}}}
```

The nucleus density comes from the measured recrystallized grain size $`d_{rx}`$. Site saturation needs $`N_V=6/(\pi d_{rx}^3)`$ nuclei per volume to give grains of that mean size. Placed on the prior boundaries, they have the density $`n_s=N_V/S_V`$.

**Front speed and recovery.** Every front moves at

```math
G(t)=M(T)\,\alpha\mu b^2\rho(t),\qquad M(T)=M_0\,e^{-Q_m/RT}
```

| Symbol | Meaning |
|---|---|
| $M(T)$ | Arrhenius boundary mobility |
| $`M_0`$ | mobility prefactor |
| $`Q_m`$ | mobility activation energy |
| $R$ (in an exponent) | gas constant |
| $T$ | annealing temperature |
| $\alpha$ | stored-energy coefficient |
| $\mu$ | shear modulus |
| $b$ | Burgers vector magnitude |

The matrix recovers statically by a second-order law, $`d\rho/dt=-k_r\rho^2`$, so that

```math
\rho(t)=\frac{\rho_0}{1+k_r(T)\,\rho_0\,t},\qquad k_r(T)=k_r(T_r)\exp\left[-\frac{Q_r}{R}\left(\frac{1}{T}-\frac{1}{T_r}\right)\right]
```

where $`\rho_0`$ is the density at the start of the anneal, $`k_r(T_r)`$ the recovery coefficient at the reference temperature $`T_r`$, and $`Q_r`$ the recovery activation energy. The class paper writes $m=2$ of Part I's general law $`d\rho/dt=-k_r\rho^m\exp(-Q_r/k_BT)`$, with $m=1$ to 2.

**The radius.** The class paper derives the radius of a nucleus born at $t=0$:

```math
R(t)=\frac{M\alpha\mu b^2}{k_r}\ln\left(1+k_r\rho_0 t\right)
```

$`X_r(t)`$ is Cahn's integral evaluated at this $R(t)$. The front slows logarithmically as the matrix recovers. Part I of the plan names this stagnation, measured by Ciucani and Pantleon (2019), as the feature a tungsten model must show.

**What is left out.** The capillary term $2\gamma/R$ of the front speed is omitted. Part I estimates it at 0.13 to 0.33 MPa for 30 µm grains, against $`e_s`$ of 0.6 to 6 MPa.

**Half time, calibration and activation energy.** In Cahn's form $X$ depends on $R$ alone. The half radius $`R_{50}`$, where $`X_r=1/2`$, therefore does not depend on $T$. The half time follows by inverting $R(t)$:

```math
t_{50}=\frac{\exp\left(R_{50}\,k_r/(M\alpha\mu b^2)\right)-1}{k_r\rho_0}
```

It is infinite when recovery stops the front first; the code returns infinity when the exponent exceeds 700. Setting $`R(t_{50})=R_{50}`$ at a measured half time fixes $M$ at that temperature. Two temperatures then fix $`(M_0,Q_m)`$ exactly (`calibrate`). The apparent activation energy is the Arrhenius slope of the half times, $`Q_{\mathrm{app}}=R\,d\ln t_{50}/d(1/T)`$, fitted over the four temperatures.

**Zener pinning (task 7.4, parametric).** Bubbles or particles of volume fraction $f$ and radius $r$ exert the Zener pressure $`P_Z=3f\gamma/(2r)`$, where $\gamma$ is the boundary energy. The front then moves at $`G=M\,(e_s(t)-P_Z)`$, so

```math
R(t)=M\left[\frac{\alpha\mu b^2}{k_r}\ln\left(1+k_r\rho_0 t\right)-P_Z\,t\right]
```

This holds until $\rho$ falls to $`P_Z/(\alpha\mu b^2)`$, where the front stops (derived in the class paper). The retarded $`t_{50}`$ is found by root finding. It is infinite if $R$ at the stopping time is below $`R_{50}`$.

**Measured kinetics.** The data are the JMAK fits of Yu et al. (2017) as Part I records them:

```math
X(t)=1-\exp\left[-b_J\,(t-t_i)^n\right]
```

with $t$ in hours. The table gives the fitted constants at each temperature.

| $T$ (°C) | $n$ | $`b_J`$ | incubation $`t_i`$ (h) |
|---|---|---|---|
| 1200 | 0.90 | 0.30 | 2.0 |
| 1250 | 0.84 | 0.48 | 1.5 |
| 1300 | 0.81 | 0.54 | 0.5 |
| 1350 | 0.81 | 0.70 | 0.0 |

The measured half time is $`t_i+(\ln 2/b_J)^{1/n}`$. The reported apparent activation energy is 203 kJ/mol.

## Rate laws, constitutive laws and parameters

The constitutive content is in the four relations above:

- the Arrhenius mobility;
- the stored energy $`e_s=\alpha\mu b^2\rho`$, written $`E_s=\tfrac12\rho\mu b^2`$ in Part I after Humphreys and Hatherly;
- second-order recovery with an Arrhenius coefficient;
- Cahn's boundary nucleation.

The inputs are in `parameters/tungsten_cold_worked.json`. Each row carries its source as Part I of the plan records it, and the range that the sensitivity study samples.

| Symbol | Value | Range | Source |
|---|---|---|---|
| $\gamma$ | 2.5 J m$^{-2}$ | 2.0–3.2 | Frolov et al. 2018 via Part I: 2.49 to 3.17 J m$^{-2}$ for [110]-axis boundaries, two EAM potentials (interatomic-potential values, high) |
| $\mu$ | 1.6e11 Pa | 1.4e11–1.6e11 | Part I, from the arithmetic of Yu et al. 2026 (unverified); $\mu(T)$ at the annealing temperatures not obtained |
| $b$ | 2.74e-10 m | fixed | $a\sqrt3/2$ with $a=0.3165$ nm (Yu et al. 2026 via Part I) |
| $\alpha$ | 0.5 | fixed | Part I after Humphreys and Hatherly; Yu et al. 2026 use 1, the convention risk Part I names |
| $`\rho_0`$ | 5.0e14 m$^{-2}$ | 1e14–1e15 (log) | assumed: Part I gives 8.8e14 for severely cold-rolled W (Bonnekoh et al. 2020); the plate of Yu et al. 2017 was not measured |
| $`k_r(T_r)`$ | 2.4e-18 m$^2$ s$^{-1}$ | 5e-19–5e-18 (log) | Part I from Bonnekoh et al. 2020, $`1/\rho(6\,\mathrm{h})-1/\rho(0)`$ over 6 h at 1300 K; an early-stage bound (the real decay is slower) |
| $`T_r`$ | 1300 K | fixed | Bonnekoh et al. 2020 via Part I |
| $`Q_r`$ | 300 kJ/mol | 200–460 | assumed: no value for W found; the range spans 377 to 460 kJ/mol (boundary diffusion, quoted by Ciucani and Pantleon 2019) down to the 203 kJ/mol of Yu et al. 2017 |
| $`Q_m`$ | 200 kJ/mol (start of fit) | 150–300 | calibrated; no curvature-driven mobility of W found |
| $`M_0`$ | 1e-5 m$^4$ J$^{-1}$ s$^{-1}$ (start of fit) | 1e-7–1e-3 | calibrated with $`Q_m`$ |
| $`d_{rx}`$ | 32 µm | 28–35 µm | Yu et al. 2017 via Part I: 35, 32, 28 µm at 1200, 1300, 1350 °C |
| $`S_V`$ | 2.0e5 m$^{-1}$ | 5e4–5e5 (log) | assumed: $`S_V=2/d`$ with pancake thicknesses of 4 to 40 µm |

The recorded calibration on the half times at 1200 and 1350 °C gives:

- $`Q_m=285`$ kJ/mol and $`M_0=3.14\times10^{-4}`$ m$^4$ J$^{-1}$ s$^{-1}$;
- $`N_V=5.83\times10^{13}`$ m$^{-3}$;
- $`R_{50}=14.5`$ µm.

These values are from `reference/tungsten_kinetics.json`.

**Options.** The model-builder options (`physics.yaml`) are:

- `ANNEAL`: the temperature (default 1523.15 K, that is 1250 °C), the end time in hours, and the number of samples;
- `CALIBRATION.temperatures`: two of the four temperatures of Yu et al.;
- `MATERIAL.parameters`: the parameter file;
- `PARAMETER_OVERRIDES`;
- `OUTPUT`.

The observables are the fraction, `half_time_hours` and `avrami`. The Avrami exponent is the least-squares slope of $\ln(-\ln(1-X))$ against $\ln t$ over $`0.05\lt X\lt 0.95`$.

## Numerical formulation

**Closed form.** The production path is the closed form (`model/tungsten_kinetics.py`, class `TungstenAnneal`), written in Python with no compiled code. Cahn's integral is evaluated by Gauss quadrature on $`[0,R]`$ in `vocabulary/recrystallization_kinetics.py` (`cahn_extended_fraction`). $`R_{50}`$ and the pinned half times are found by Brent's method (`scipy.optimize.brentq`).

**Network check.** `network_fraction` runs the stage-4 network (`material_models/classes/polycrystal_grain_dynamics/kjma_network.py`, the class's since 2.0.98) in its boundary-nucleation mode, with a stored-energy history:

- the history is $`e_s(t)`$ sampled at 4000 knots spaced logarithmically in time, linear between knots;
- the network is integrated by the engine's `StiffOdeIntegration` with rtol $10^{-10}$ and atol $10^{-14}$;
- the history has three parameters: the mobility $M(T)$, $`S_V`$ and $`n_s`$.

The model card declares this dependency as an exception to the tier rule. It declares the lattice model too, for V7.3.

**Sensitivity analysis.** The Sobol analysis is `model/sensitivity.py`. The inputs are uniform on their ranges, or uniform in the logarithm for log-scaled ranges. A scrambled Sobol sequence of $2k$ columns is split into matrices $A$ and $B$. The first-order and total indices use the estimators of Saltelli et al. (2010) and Jansen (1999):

```math
S_i=\frac{\overline{f_B\,(f_{AB_i}-f_A)}}{\mathrm{Var}f},\qquad S_{Ti}=\frac{\overline{(f_A-f_{AB_i})^2}}{2\mathrm{Var}f}
```

$N(k+2)$ evaluations are made, with $N=1024$ base samples and $k=6$ inputs: $`\rho_0`$, $`k_r`$, $`Q_r`$, $\mu$, $`S_V`$ and $`d_{rx}`$. Every sample is recalibrated.

**Lattice anneal (V7.3).** The 3D lattice anneal uses the stage-3 Potts/kinetic Monte Carlo lattice (`polycrystal_stochastic_lattice_dynamics/model/recrystallization.py`) with these settings:

- 40 prior Voronoi grains on $96^3$ sites;
- 300 nuclei placed on the prior boundaries;
- a stored energy of 20 in lattice units;
- the run ends at $X=0.999$.

The class paper's figure of the same nucleation uses another configuration, 150 nuclei on 30 prior grains. That figure is drawn by a separate picture script.

**Study and driver.** The study is `studies/tungsten_kinetics.py`. The driver (`model/simulation_driver.py`, presets `reference` at 1250 °C for 100 h and `smoke` at 1350 °C for 10 h) calibrates and computes $X(t)$, $`t_{50}`$ and $n$. When the temperature is one of Yu's, it compares them with the measured fit.

## Verification

The tests are in `validation/tests/networks/tungsten_recrystallization_vertex_dynamics/test_tungsten_kinetics.py`. The locked record is `reference/tungsten_kinetics.json` in the same folder, written by `studies/tungsten_kinetics.py`.

| Test | What it checks | Criterion | Recorded |
|---|---|---|---|
| `test_the_calibration_gives_the_two_measured_half_times` | the calibrated model reproduces $`t_{50}`$ at 1200 and 1350 °C | relative 1e-10 | met |
| `test_the_network_reproduces_the_closed_form` | the stage-4 network with the recovery history against the closed form, 30 times from 60 s to 20 h | $\max\lvert\Delta X\rvert\le10^{-5}$ | 1.8e-6 (1200 °C), 1.9e-6 (1350 °C) |
| `test_the_measured_curves_and_half_times` | the JMAK fits of Yu et al., including zero before the incubation time | exact | met |
| `test_pinning_retards_and_none_changes_nothing` | $f=0$ gives the unpinned $`t_{50}`$; $`t_{50}`$ grows with $f$ | relative 1e-9; ordering | met |
| `test_v7_1_to_v7_4_are_recorded` | the record is completed and not dirty; the recalibrated $`Q_m`$ equals the recorded one | relative 1e-9 | met |

**Recorded results.** The verdicts recorded by the study and listed in `APPLICATION.md` and the class paper:

| Case | Criterion | Result | Verdict |
|---|---|---|---|
| V7.1 held-out half times, 1250 and 1300 °C | model/measured within a factor 1.5 (set after one probe) | 0.858, 0.847 (2.62 h against 3.05 h; 1.58 h against 1.86 h) | met |
| V7.1 Avrami exponents | recorded against the measured 0.81 to 0.90 | 0.43 to 0.47 | recorded (the class paper: short) |
| V7.2 apparent activation energy | recorded against 203 kJ/mol | 202 kJ/mol; 95 % interval 202.0 to 202.2 over 1024 samples | recorded |
| V7.3 recrystallized grain sizes (3D lattice) | qualitative | coefficient of variation 0.14; largest over mean 1.38 | recorded |
| V7.4 Sobol indices of the held-out error | recorded | $`Q_r`$ carries a total index of 0.98 | recorded |
| V7.4 Sobol indices of the Avrami exponent | recorded | total indices: $`Q_r`$ 0.50, $`\rho_0`$ 0.25, $`k_r`$ 0.24, $`S_V`$ 0.12 | recorded |
| Task 7.4, Zener pinning by 5 nm bubbles | recorded, not compared | $`t_{50}`$ +16 % (1200 °C) and +49 % (1350 °C) at $f=10^{-6}$; the front stops at $f\ge3\times10^{-6}$ | recorded |

**What the results say.** V7.1 is the one validation in the class report: a prediction compared with measurements the calibration did not use. The interval of V7.2 is narrow by construction, because the calibration fixes the half times at the two end temperatures.

The Avrami exponents are low for a physical reason. With Part I's recovery coefficient, which is an upper bound, the matrix recovers about 500-fold before half the volume has recrystallized: $`\rho(t_{50})/\rho_0`$ is 0.0009 to 0.0020 in the record. The fronts then creep on logarithmically. The measured exponents point to slower recovery.

Inputs that enter only through quantities the calibration absorbs, $\mu$ and $`d_{rx}`$, have total indices of zero to round-off for the held-out error.

**Reference run.** A reference run of the driver at 1250 °C is tracked in `simulations/reference_output/tungsten_reference/`, with `summary.json`, `record.npz` and provenance.

## Assumptions and limits

- **One data set.** The data are one data set (Yu et al. 2017): the mobility is calibrated on two of its temperatures, and the prediction covers the other two.
- **Unmeasured tungsten inputs.** No measured or computed boundary mobility, recovery activation energy or nucleation site density of tungsten was found.
  - $`Q_r`$, $`\rho_0`$ and $`S_V`$ are assumed and sampled.
  - V7.4 names $`Q_r`$ as the input that decides the predictions.
- **Recovery coefficient.** $`k_r`$ is an early-stage upper bound. With it the Avrami exponents come out at about half the measured ones.
- **Deformation.** The deformation step (task 7.2) is an assumed dislocation density with its range, not a crystal-plasticity field:
  - AIMMS's plasticity models have no tungsten law;
  - the Taylor aggregate is too uniform to give a heterogeneous stored energy (V5.6).
- **Neglected effects.** The model neglects:
  - texture;
  - the capillary term of the front speed;
  - the stored energy of sub-boundaries;
  - a grain-resolved tungsten anneal (the lattice check is qualitative and in lattice units).
- **Irradiation.** The irradiated case is parametric Zener pinning. AIMMS has no tungsten cluster-dynamics model, and no calibrated pinning law of tungsten was found (Part I cites Guo et al. 2018 and Song et al. 2019).
- **Stored-energy convention.** Part I flags the convention as a risk: $\alpha=1/2$ here, while Yu et al. 2026 use a factor 2 larger in the dislocation term.
- **Validity.** The model card's statement of validity is a calibration plus a held-out prediction at two temperatures of one data set.

## References

From the plan's bibliography (`docs/development_plans/grain_growth_and_recrystallization/bibliography.tex`) and the class paper's `docs/Papers/polycrystal_grain_dynamics/references.tex`:

- J. W. Cahn, "The kinetics of grain boundary nucleated reactions", *Acta Metall.* 4 (1956) 449–459, doi:10.1016/0001-6160(56)90041-4.
- M. Yu, K. Wang, X. Zan, W. Pantleon, L. Luo, X. Zhu, Y. Wu, "Hardness loss and microstructure evolution of 90% hot-rolled pure tungsten at 1200–1350 C", *Fusion Eng. Des.* 125 (2017) 531–536, doi:10.1016/j.fusengdes.2017.05.072.
- C. Bonnekoh, P. Lied, W. Pantleon, T. Karcher, H. Leiste, A. Hoffmann, J. Reiser, M. Rieth, "The brittle-to-ductile transition in cold-rolled tungsten sheets: On the loss of room-temperature ductility after annealing and the phenomenon of 45 deg embrittlement", *Int. J. Refract. Met. Hard Mater.* 93 (2020) 105347, doi:10.1016/j.ijrmhm.2020.105347.
- U. M. Ciucani, W. Pantleon, "Stagnant recrystallization in warm-rolled tungsten in the temperature range from 1150 C to 1300 C", *Fusion Eng. Des.* 146 (2019) 814–817, doi:10.1016/j.fusengdes.2019.01.088.
- T. Frolov, Q. Zhu, T. Oppelstrup, J. Marian, R. E. Rudd, "Structures and transitions in bcc tungsten grain boundaries and their role in the absorption of point defects", *Acta Mater.* 159 (2018) 123–134, doi:10.1016/j.actamat.2018.07.051.
- F. J. Humphreys, M. Hatherly, *Recrystallization and Related Annealing Phenomena*, 2nd ed., Elsevier (2004), doi:10.1016/b978-0-08-044164-1.x5000-2.
- J. Yu, S. He, G. Po, J. R. Trelewicz, T. J. Rupert, J. Marian, "Irradiation-driven recrystallization in fusion-grade tungsten: A mesoscale, microstructure-aware model", *Acta Mater.* 320 (2026) 122703, doi:10.1016/j.actamat.2026.122703.
- C. McElfresh, J. Marian, "Initial grain orientation controls static recrystallization outcomes in cold-worked iron: Insight from coupled crystal plasticity/vertex dynamics modeling", *Acta Mater.* 245 (2023) 118631, doi:10.1016/j.actamat.2022.118631.
- W. Guo, L. Cheng, G. De Temmerman et al., "Retarded recrystallization of helium-exposed tungsten", *Nucl. Fusion* (2018), doi:10.1088/1741-4326/aad2b0.
- K. Song, M. Thompson, G. De Temmerman, C. S. Corr, "Temperature dependence of retarded recrystallisation in helium plasma-exposed tungsten", *Nucl. Fusion* 59 (2019) 096031, doi:10.1088/1741-4326/ab2e3c.
- A. Saltelli, P. Annoni, I. Azzini, F. Campolongo, M. Ratto, S. Tarantola, "Variance based sensitivity analysis of model output. Design and estimator for the total sensitivity index", *Comput. Phys. Commun.* 181 (2010) 259–270, doi:10.1016/j.cpc.2009.09.018.
- M. J. W. Jansen, "Analysis of variance designs for model output", *Comput. Phys. Commun.* 117 (1999) 35–43, doi:10.1016/S0010-4655(98)00154-4.
- I. M. Sobol', "Global sensitivity indices for nonlinear mathematical models and their Monte Carlo estimates", *Math. Comput. Simul.* 55 (2001) 271–280, doi:10.1016/S0378-4754(00)00270-6.
