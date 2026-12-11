# First wall creep-fatigue

`material_models/continua/first_wall_creep_fatigue/` (package
`material_models.continua.first_wall_creep_fatigue`), a model of the class [Fusion structures](Fusion-Structures.md).

**Status:** stopped after stage F4 (1.9.4; the author's decision F-D36 of 2026-11-16), to be taken up again later for major improvements; the next study is the irradiated first wall (F-D37, below). Before it: stage F3 (1.9.3), on stages F2 (1.9.2) and F1
(1.9.1): the inputs (stage F0, 1.9.0), the damage law on the material point and Aktaa
and Schmitt's model as a specification, the damage law's calibration, the creep law and the default damage set (the
author's decisions of 2026-11-14), and the thermal model of the first wall's slice. Temperatures of the slice are
computed, and since 1.9.4 the stresses, inelastic strains and damage of its first pulses; no run reaches end of life. `physics.yaml`, `ports.yaml` and the model card come
with the stage that has a driver to declare.

## What it is

The creep-fatigue lifetime study of the first wall and blanket structure of the Fusion Nuclear Science Facility under
pulsed operation. Its question is how the pulse profile, above all the duty cycle and the number of cycles, sets the
lifetime. The geometry is the mid-plane slice of the [fusion blanket](Fusion-Blanket.md)'s reference design with EUROFER 97 in
place of F82H and a tungsten layer of 1 mm on the plasma side.

The model's document is the Overleaf project `6af644e6b06094553071040a` (the blanket's document), copied into
`docs/development_plans/fusion_blanket/source/`: `sec:creep-fatigue-plan` is the plan, `sec:cf-inputs` the inputs of
stage F0 and `sec:cf-material-point` the material point with damage of stage F1. It is the source of truth, and it is written to be complete: the author will build a journal article and a
conference presentation from it.

## The author's decisions (2026-11-13)

| | Decision |
|---|---|
| F-D1 | a new study on the parameters of Alabdullah and Ghoniem 2025, not a replication |
| F-D2 | EUROFER 97; its properties and tungsten's from the AIMMS database |
| F-D3 | AIMMS's own C++ solvers; one pulse in COMSOL 6.2 as an independent check |
| F-D4 | the dislocation-density model of Ghoniem, Matthews and Amodeo with the damage law of Aktaa and Schmitt, multiaxial |
| F-D5 | calibration in two steps: to Aktaa's model, then against test data |
| F-D6 | creep-fatigue test data digitized from the figures of the two Aktaa papers, each point labeled |
| F-D7 | irradiation staged: unirradiated first, then with dose |
| F-D8 | the scenario grid of pulse length and duty cycle; hot standby between pulses; a cold shutdown once per operating year |
| F-D9 | the nuclear heating from the literature of the facility, scaled to the wall load |
| F-D10 | a tungsten layer of about 1 mm, perfectly bonded, bulk properties with a porosity factor |
| F-D11 | two routes to lifetime: a reduced model with plate elements, and a fine submodel of the first wall |
| F-D12 | lifetime by the damage variable, by design-rule usage, as maps and against deformation limits |
| F-D13 | this model; the version line 1.9 |
| F-D14 | Aktaa's model implemented inside AIMMS for comparison |
| F-D15 | off-normal events excluded for now |
| F-D16 | the largest principal stress drives the damage by default, the von Mises stress is the bound |
| F-D17 | the tungsten layer's porosity is 10 % by default (confirmed with the decisions below) |
| F-D18 | the operating year is 365 days with a cold shutdown of 30 days |
| F-D19 | a grid point that its ramps make not realizable is run at its largest duty cycle, with zero dwell, and labeled so |
| F-D20 | above 550 °C the damage parameters are extrapolated |
| F-D21 | any missing EUROFER 97 datum is taken from F82H's data |

F-D18 to F-D21 are the author's answers to the open items of stage F0 (their numbers were given by AIMMS).

## The inputs (stage F0)

| File of `parameters/` | Rows | What |
|---|---|---|
| `operating_conditions.yaml` | 23 | surface heat flux 0.25 MW/m^2, wall load 1.2 MW/m^2, helium at 8 MPa with a toroidal inlet of 350 °C and 30 m/s, fin factor 1.5, lead-lithium at 1.6 MPa, dose rates 14.82 and 0.24 dpa/year, each read in the 2025 paper; the cold shutdown (30 days by the author's decision; first wall to 150 °C, lead-lithium above 235 °C as in the paper, whose 55 days are kept as its value) |
| `pulse_scenarios.yaml` | 13 | the grid: flat tops, duty cycles, ramp times, the operating year, the rule for a point that is not realizable |
| `damage_law.yaml` | 18 | D_c = 0.1; `damage_stress` = `"largest_principal"` (default) or `"von_mises"`; the sets that give A, r and kappa; the rules below 450 and above 550 °C; the admissible range |
| `nuclear_heating.yaml` | 10 | the inboard peaks of Table 4 of UWFDM-1421 and its wall load of 1.13 MW/m^2 |
| `tungsten_layer.yaml` | 33 | thickness, porosity, the porosity relations and the measurements on sprayed tungsten |
| `material_sources.yaml` | 15 | the database record of each property, the rule for a missing EUROFER 97 datum (F82H's), and the gaps |
| `benchmark_readings.yaml` | 18 | what was read in the figures of Aktaa and Schmitt 2006 for benchmark B-F03, each with its figure and reading uncertainty |
| `published_parameter_sets.yaml` | 4 tables | Aktaa and Schmitt 2006, Führer and Aktaa 2018, Liu et al. 2025, as printed |

A row is `{value, unit, status, source, label}` with the status `measured`, `database`, `assumed`, `chosen`,
`substituted` (F82H's datum used for a missing EUROFER 97 datum; since 1.9.1) or `gap`.
`model/parameter_files.py` reads and checks the files (typed access; a gap is refused; an override is a copy that a study
records). The tables of the document are written from the files by `model/document_tables.py`.

## The scenarios

A scenario is a flat top t_f, a duty cycle δ = t_f / P and a ramp time. The dwell is t_f (1/δ - 1) less the two ramps;
when that is negative the scenario is not realizable at its nominal duty cycle, and it is run at its largest one, with
zero dwell and the same ramps (F-D19). An operating year of 365 days ends with its cold shutdown of 30 days (F-D18);
whole pulses fill the other 335 days.

```python
from material_models.continua.first_wall_creep_fatigue.model import pulse_scenarios

times = pulse_scenarios.expand("one_day", 0.85)       # ramps of 100 s
times.dwell, times.period                             # 15047 s, 101647 s
times.pulses_per_operating_year, times.availability   # 284, 0.7781
pulse_scenarios.expand("one_hour", 0.95).realizable   # False at 0.95 (largest duty cycle 0.947)
run = pulse_scenarios.expand_as_run("one_hour", 0.95) # what is run in its place
run.duty_cycle, run.capped, run.dwell                 # 0.9474, True, 0.0
pulse_scenarios.expand("steady").flat_top / 86400     # 335 days less the ramps
```

## The tungsten layer

Density in proportion to the solid fraction; conductivity k/k_s = (1 - p)/(1 + p/2) (Maxwell-Eucken); Young's modulus
E/E_s = (1 - p/0.818)^1.65 and Poisson's ratio ν = ν_s + (p/0.840)(0.221 - ν_s) (Roberts and Garboczi, overlapping
spherical pores). At p = 0.10: 0.90, 0.857 and 0.806. These are for spherical pores and bound a sprayed coating from
above; no relation measured on sprayed tungsten was found, so they are labeled assumed, and the measured ratios (about
half of bulk at 4 % porosity) are a second named option, `"measured_sprayed_fraction"`.

## The material point with damage (stage F1)

The damage law of Aktaa and Schmitt, dD/dt = <chi/A>^r dp/dt (1 - D)^(-kappa), acts through the effective stress
sigma/(1 - D) on the three-dimensional dislocation-density point. It is C++
(`solvers/deterministic/nonlinear/material_point_update/material_point_damage.hpp`) behind the C ABI of the material
points (the model `mean_field_dislocation_density_damage`), and it is opt-in: the point without damage returns what it
returned before, bit for bit.

- **Two steps.** Under a prescribed strain the effective stress does not depend on the damage, so an increment is the
  update without damage followed by a closed-form step of the damage: with u = 1 - D,
  u^(kappa+1) - u_old^(kappa+1) + (kappa+1) <chi(effective stress)/A>^r dp u^r = 0, one root in (0, u_old].
- **The driving stress** chi = alpha_1 sigma_I + alpha_2 tr(sigma) + (1 - alpha_1 - alpha_2) sigma_eq:
  `"largest_principal"` (the default) or `"von_mises"` (with chi = 0 where the trace is not positive).
- **The parameters against temperature** (`model/damage_parameters.py`): held below 450 °C, interpolated to 550 °C,
  extrapolated above (F-D20), each evaluation counted by its regime. The straight line ends where kappa reaches zero, at
  607.6 °C; from there the parameters are refused.
- **Thermal strain and temperature-dependent properties** are properties of an increment
  (`aimms_update_with_properties`).

| | A (MPa) | r | kappa | |
|---|---|---|---|---|
| 450 °C | 2202 | 2.91 | 33.51 | printed (Aktaa and Schmitt 2006, Table 2) |
| 550 °C | 2057 | 2.25 | 12.25 | printed |
| 559 °C | 2044 | 2.19 | 10.3 | extrapolated (the first wall's corners in the 2025 paper) |
| 600 °C | 1985 | 1.92 | 1.62 | extrapolated |
| 607.6 °C and above | | | | refused: kappa would not be positive |

**The model of Aktaa and Schmitt** itself is `model/aktaa_schmitt_model.py`, an executable specification in Python
(decision F-D14), to set beside every result of the study at 450 and 550 °C.

Results on the strain-controlled test of 1.0 % at 3e-3 1/s, 550 °C, without hold (measured life about 1800 cycles, read
in the paper's Fig. 4):

| | cycles to D = 0.1 | cycles to the end |
|---|---|---|
| Aktaa and Schmitt's model, EUROFER 97 | 1293 | 1913 (the paper's own calculation: about 1890, its Fig. 10) |
| Aktaa and Schmitt's model, F82H mod | 1251 | 1877 (the paper's Fig. 8: about 1770; 6 % apart, not explained) |
| the dislocation-density point with damage, EUROFER 97 (no calibration of the study's own yet) | 1093 | 1609 |

What the stage found: the law as printed produces almost no damage in monotonic creep; the von Mises option gives no
damage in pure shear and less than the default in triaxial tension, so it is not a bound on every path; the extrapolated
kappa is steep. These are open for the author (Version 1.9.1).

## Stage F2: the calibration (`sec:cf-calibration`)

**The method.** Each test is run once by the dislocation-density point with its damage off, increment by increment
(`material_point_histories.strain_cycles(record=...)`, which changes no number). Along such a history the closed-form step
of the damage telescopes, so the life to D_c at any (A, r) is read from the record without a run (`eq:cf-decoupled-life`).
The damage does change the stress, so each life carries the ratio of the point's life with the damage on to its decoupled
life at the previous fit (`eq:cf-coupling-correction`); the fit is made three times, and the lives reported are the
point's own with the damage on at the final values. A and r are fitted by `model_optimizer` (the staged simplex, ln A and
r), kappa held at its printed value, with standard errors from the Laplace estimate scaled by the residual variance
(`eq:cf-standard-errors`). The adapter is `model/damage_calibration.py`; the study `studies/damage_calibration_study.py`
(22 processes); the data and settings `parameters/calibration_data.yaml`; the fitted values
`parameters/calibrated_damage_parameters.yaml` (the new status `fitted`).

**The fits** (`parameters/calibrated_damage_parameters.yaml`, status `fitted`; standard errors from the Laplace
estimate scaled by the residual variance):

| Step | T (°C) | A (MPa) | s(ln A) | r | s(r) | corr(ln A, r) | n | rms log10 N |
|---|---|---|---|---|---|---|---|---|
| 1 (to Aktaa's model) | 450 | 20000 (on the bound) | 0.540 | 1.455 | 0.183 | -0.998 | 5 | 0.041 |
| 1 | 550 | 2445.2 | 0.488 | 2.150 | 0.452 | -1.000 | 8 | 0.030 |
| 2 (to the tests) | 450 | 20000 (on the bound) | 2.197 | 1.257 | 0.648 | -0.997 | 5 | 0.157 |
| 2 | 550 | 474.2 | 0.064 | 7.094 | 0.747 | -0.992 | 8 | 0.078 |

kappa is held at its printed value (33.51 at 450 °C, 12.25 at 550 °C). At 550 °C step 1 returns nearly the printed set
(2057 MPa, 2.25), and step 2 a much stronger dependence on stress. At 450 °C neither step identifies A and r: the point
is close to its elastic limit there, its stress changes little across the strain ranges, and the lives fix only
(sigma/A)^r along a ridge (both fits end on the bound of the search).

**The criteria** (fixed in `calibration_data.yaml` before the runs):

- Step 2's lives within a factor of two of the measured ones: **met** (0.65 to 1.70 at 450 °C, 0.72 to 1.22 at 550 °C),
  but for one test: at 450 °C and 0.35 % the point shakes down (inelastic strain 1.9e-7 a cycle by cycle 50869) and
  never fails, where the specimen failed at 36334 cycles; a run-out, excluded from both fits by a criterion chosen
  after the first run met it (said so), a strict expected failure.
- B-F04, the hold-time tests of Aktaa and Schmitt's Fig. 4: **met** (tension 0.52 to 0.68, symmetrical 0.64 to 0.90,
  compression 1.13 to 1.18 of the measured lives).
- The 500 °C tests with the step-2 sets interpolated: **not met** (A = 10237 MPa, r = 4.18: no failure within 12000 to
  105840 cycles where the tests failed at 389 to 18900); a strict expected failure.
- Steady creep at 550 °C: **not met**. The point never reaches D_c: it passes 30 % strain first (at 0.014 to 0.59 of
  the Larson-Miller rupture time) with damage below 0.006, and the deformation set D creeps 7 to 162 times faster than
  the measured minimum rates. A strict expected failure.

The coupling corrections converged to 2 %; twice the increments a ramp moves a life by 0.4 to 0.9 %.

Open for the author after stage F2:

1. Which damage set the later stages run: the printed sets (still the default), step 1's, or step 2's.
2. The temperature dependence between 450 and 550 °C: linear interpolation of A and r fails at 500 °C because 450 °C
   is not identified; another rule (one r for both, interpolation of log N) or more data at 450 °C.
3. A creep term of the damage law and a deformation set fitted to creep, before stages with long flat tops.
4. The run-out at 450 °C and 0.35 % (the deformation set near its elastic limit at 450 °C).
5. Still from stage F1 and F0: the straight line above 550 °C; F82H's elastic modulus; the von Mises option's rule for
   compression; tungsten's molar mass and unsourced records; the layer's heating with porosity; the 30-day month.
6. Assumed in this stage: the tests' strain rate (3e-3 1/s) and failure criterion (D_c), the symmetrical hold as half at
   each end, the Larson-Miller master curve at 550 °C, the 30 % strain stop, the search ranges and nominal scatter.

## The creep law and the default damage set (the author's decisions of 2026-11-14, `sec:cf-creep-law`)

The author answered the open items of stage F2 (F-D22 to F-D26): the damage set closest to the tests becomes the
default; more data at 450 °C; a creep law; run-outs kept; open items closed by best estimates with recorded comments.
Released with no version (the stage numbers own 1.9.k).

- **Variant E of the deformation law.** Set D refitted with the seven minimum creep rates of EUROFER 97 at 550 °C as
  an eighth target, the friction stress free as well (`eq:cf-deformation-creep-objective`). Its least creep rates are
  0.78 to 1.65 of the measured ones (set D: 6 to 165 times); the cost is the cyclic responses (the 600 s hold 6.6 to
  31.6 MPa rms from the reference). Kept in its own file, so sets A to D and their locks are untouched.
- **The creep term of the damage law**, <chi/B>^m (1 - D)^(-kappa) beside the fatigue term (Rabotnov's form, Askes et
  al. 2020), opt-in on the material point (`damage_creep_B`, 0 by default). From the Larson-Miller rupture times:
  B = 762 MPa s^(1/m), m = 13.1 +/- 1.1 at 550 °C; B = 1370, m = 14.9 +/- 1.2 at 450 °C.
- **Ten more tests at 450 °C** (Zhang, Walter and Aktaa's manuscript, Fig. 3, read from its vector drawing).
- **The calibration repeated** (run `20261114_133323_71e4c406_damage_calibration_creep_law`): at 550 °C step 2 gives
  A = 447 MPa, r = 8.33 (lives 0.70 to 1.24 of the measured); 450 °C is still not identified (A on the bound) with 15
  tests, the three series disagreeing by more than a factor of two.
- **The default set is step 2** with the creep term on variant E (rms of log10(N / N_test) 0.222 decade over 23 tests,
  against 0.264 for the printed sets; `tab:cf-damage-set-comparison`), read by `damage_parameters.default_damage_set`.
- **Not met** (strict expected failures in `test_creep_law_calibration.py`): step 2 at 450 °C (five of 15 outside a
  factor of two), the 500 °C interpolation, the tension and symmetrical holds (0.12 to 0.79 of the measured lives: the
  creep term over-damages a hold that variant E relaxes too little), two of nine rupture points. **Met**: 550 °C, the
  compression holds, seven of nine rupture points, the minimum creep rates (0.94 to 1.76).
- What a run of the calibration is (`sec:cf-calibration-runs`): one material point standing for a test's gauge section
  (no specimen geometry), uniaxial and strain-controlled with R_eps = -1, the holds at constant total strain, creep at
  constant nominal stress; each condition with its source or the reason it is assumed.

## Stages

| Stage | Release | Content | State |
|---|---|---|---|
| F0 | 1.9.0 | the plan, the skeleton, the parameter files, the database's gaps | built (the tungsten row of the blanket's design tables left for later) |
| F1 | 1.9.1 | the damage law in the material point (opt-in); Aktaa's model as a specification | built (B-F03 not met for one of its two tests; no non-isothermal run yet) |
| F2 | 1.9.2 | calibration in two steps | built (550 °C identified, 450 °C not; B-F04 met; the 500 °C check and steady creep not met) |
| F3 | 1.9.3 | the thermal model | built (steel 482.3 °C at full power; B-F06 part 1 met, part 2 a comparison with the paper) |
| F4 | 1.9.4 | the thermo-viscoplastic solver, the fine slice, the COMSOL check | built as far as the study went (the swept submodel's lives extrapolated from a pulse; the fine slice not finished; B-F07 met) |
| F5 | 1.9.5 | the cycle jump | not built: the study stopped (F-D36) |
| F6, F7 | 1.9.6, 1.9.7 | route A (first-wall submodel) and route B (plate elements) | not built (F-D36) |
| F8 | 1.9.8 | the duty-cycle study, unirradiated | not built (F-D36) |
| F9 | 1.9.9 | irradiation | moved to the next study (F-D37) |

## Stage F4: the structural model (`sec:cf-structural`)

The thermo-viscoplastic solid (`solvers/deterministic/pde/thermo_viscoplastic`) puts the dislocation-density point with
damage at every quadrature point, with generalized plane strain coupled with the large scale as a beam (F-D34) and
hexahedra and prisms beside tetrahedra (F-D35). Deformation variant F and the refitted 450 °C fatigue set make the creep
laws depend on temperature (F-D30, F-D32, F-D33). The swept, layered first-wall submodel runs the tungsten layer bonded
and segmented: bonded, dD = 3.1e-12 a pulse at the interior (9.7e9 to 3.2e10 pulses); segmented, 2.2e-10 (1.4e8 to 4.5e8); the von Mises bound 6.5e-11 (4.9e8 to 1.5e9); layers doubled 1.2e-11, the stress converged to 0.1 % (`tab:cf-swept-results`, extrapolated from the second pulse). The coarse whole
slice's largest damage a pulse lies deep in the side wall (3.7e5 to 1.3e6 pulses), an observation not verified. B-F07, the
single-element check against COMSOL 6.2, is met.

## The next study: the irradiated first wall (F-D37, `sec:irradiated-first-wall`)

The relation between the applied neutron wall load and the lifetime; the design of the tungsten layer and its
attachment; the effects of irradiation on the mechanical properties and the inelastic strain (swelling and irradiation
creep), to find the behavior at midlife and end of life. Its plan is a first draft; what the author settles first is in
`sec:iw-open`.

## Stage F3: the thermal model of the slice (`sec:cf-thermal`)

The blanket's section with a 1 mm tungsten layer, one conforming tetrahedral mesh of 746,476 elements, on the
heat-conduction solver of `solvers/deterministic/pde/heat_conduction` (an opt-in power per element): the nuclear heating
digitized from Huang et al. 2018 Fig. 5 and anchored to UWFDM-1421, helium by Dittus-Boelter (Karditsas 1994) with the fin
factor and the energy balance iterated, the cells' insert and lead-lithium in series, the pulse and the cold shutdown
(`model/thermal_slice.py`, `model/thermal_inputs.py`, `parameters/thermal_model.yaml`, `studies/thermal_pulse_study.py`).

| Quantity (run `20261114_145910_26a464b6_thermal_pulse`) | Value |
|---|---|
| Hottest steel, full power, steady | 482.3 °C (near the first wall's corners) |
| Tungsten surface | 484.6 °C |
| First wall at the sector's middle: plasma side, channel front, channel back, rib | 477.2, 438.6, 399.4, 370.5 °C |
| Toroidal channel: power, outlet | 17.2 kW, 380.0 °C |
| Settling after a ramp of 10 or 100 s, of 1000 s | 171 s, 113 s |
| Steel in cold shutdown | 149.3 to 161.8 °C |
| B-F06 part 2 (the paper's F82H conductivity, no tungsten): corners, middle | 537.6 °C (paper 559), 534.1 °C (paper 500) |

B-F06 part 1 (the energy identity of a pulse, about 4e-12) is met. The open items of F0 and F1 are closed by best
estimates, each an assumed row (F-D27). Open for the author (`sec:cf-f3-open`): the back of the slice, the coolants'
transit times, Pb-17Li's conductivity, the return from cold shutdown, and whether the plan allows the slice to import the
blanket model's section functions.

## Tests

`validation/tests/continua/first_wall_creep_fatigue/`: 131 cases in eight files (since the creep law of 2026-11-14 also `test_creep_law.py` and `test_creep_law_calibration.py`, since stage F3 `test_thermal_model.py`; 115 pass, 11 are strict expected failures, 5 skip without the opt-in full runs, as run on Windows on 2026-11-14). The material point's tests need the C ABI
built; the lives are read from locked records and recomputed with `AIMMS_CREEP_FATIGUE_FULL=1`.
