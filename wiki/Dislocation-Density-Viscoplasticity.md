# Dislocation-density viscoplasticity

`material_models/microstructure/mean_field_dislocation_density/`

Since release 1.15.20 the model is named `mean_field_dislocation_density` (until then `material_point_dislocation_density`): the model folder, its tests, its entries under `simulations/` and the C interface's model names. The user's projects folder keeps the project's old name (`Eurofer/material_point_dislocation_density`, `scratch/material_point_dislocation_density`), where the run records named in the locks are.

Class: [Mechanical properties](Mechanical-Properties.md). Status: ported in release 0.2.0 (phase 2) from ENNDS `application_fields/mechanics_of_materials/dislocation_density_viscoplasticity` (tag `aimms-freeze`), without a change of physics. In ENNDS the application was first called `eurofer97_dislocation_viscoplasticity`; locked references, reference outputs and run records made before the moves keep the names they recorded.

| | |
|---|---|
| Import | `material_models.microstructure.mean_field_dislocation_density.model` |
| Model-builder contract | `physics.yaml` (component kind `material_point`; study types `quasi_static_loading`, `time_dependent`) |
| Ports | `ports.yaml` |
| Model card | `model_card.yaml` (validity range in phase 6) |
| Model documents | `examples/smoke.aimms`, `examples/reference.aimms` |
| Tests and locked references | `validation/tests/microstructure/mean_field_dislocation_density/` |
| Paper | `docs/Papers/dislocation_density_viscoplasticity/` |

## The system

EUROFER 97, and ferritic–martensitic steels like it, at a material point under creep and cyclic loading. The question is the creep curve and the cyclic stress–strain response, computed from the evolution of three dislocation densities and the subgrain size. The model has two loading cases:

| Case | Model | Unknowns |
|---|---|---|
| `"creep"` | the Ghoniem–Matthews–Amodeo creep model at constant stress | $`\rho_m`$, $`\rho_s`$, $`\rho_b`$, $`R_{sb}`$, $\varepsilon$ |
| `"cyclic"` | its cyclic extension, on a piecewise-linear history of prescribed strain or stress | $`\varepsilon_{vp}`$, $p$, $X$, $`\rho_m`$, $`\rho_s`$, $`\rho_b`$, $`R_{sb}`$ |

The Chaboche model and the COMSOL External Material of the uniaxial source stay in Cyclic-Plasticity (author's decision of 2026-10-01); the Chaboche responses used for calibration are locked reference data here. The model has no finite-element interface of its own: its law, resolved on slip systems, is material model 3 of the ABAQUS UMAT and COMSOL External Material of [Crystal plasticity](Crystal-Plasticity.md) (`polycrystal_plasticity/model/finite_element_interfaces/`).

## The network

`model/network_declaration.py`: `declare_creep_network(parameters, temperature)` and `declare_viscoplasticity_network(parameters, history)`. They are the Python specification of the two C++ kernels.

**States.** Three populations, each a dislocation density in m⁻²: `mobile` ($`\rho_m`$), `static` ($`\rho_s`$) and `boundary` ($`\rho_b`$).

**Transitions.** Every term of the rate equations is one declared transition, so each transfer between populations appears once, with matched loss and gain.

| Transition | Kind | Flux | Stoichiometry |
|---|---|---|---|
| `multiplication` | inflow | $`v_g\,k_{\rm gen}\,\rho_m^{3/2}`$ | → mobile |
| `emission_from_walls` | inflow | $`v_g\,\beta/(h^2 R_{sb})`$ | → mobile |
| `immobilization` | conversion | $`v_g\,\rho_m/(2R_{sb})`$ | mobile → static |
| `annihilation_of_mobile_pairs` | interaction | $`v_g\,\delta\,\rho_m^2/2`$ | mobile + mobile → ∅ |
| `annihilation_of_mobile_with_static` | interaction | $`v_g\,\delta\,\rho_m\,\rho_s`$ | mobile + static → ∅ |
| `climb_recovery_of_mobile` | outflow | $`8\,\rho_m^{3/2}\,v_{cm}`$ | mobile → ∅ |
| `climb_of_static_into_walls` | conversion | $`8\,\rho_s\,v_{cs}/h`$ | static → $(1-2\zeta)$ boundary |
| `loss_of_boundary_to_growth` | outflow | $`(\rho_b/R_{sb})\,M_{sb}\,(p_s - 2\pi r_p^2 N_p \gamma_{sb})`$ | boundary → ∅ |
| `erosion_of_boundary_by_strain` | outflow | $`k_b\,\rho_b\,\dot p`$ (cyclic model only) | boundary → ∅ |

Each flux reads the internal stress, which depends on all three populations and on the subgrain radius. The kernel of every transition is therefore 1, and the whole flux is in a rate law that reads the three families as modifiers and the auxiliary variables by name (`RateLaw(auxiliaries=(...))`). The creep model has no $`k_{\rm gen}`$: its multiplication flux is $`v_g\,\rho_m^{3/2}`$.

**Conservation laws.** None. Line length is created and destroyed, so no quantity is conserved exactly.

**Auxiliary variables.**

| Model | Auxiliary variables |
|---|---|
| creep | `subgrain_radius`, `strain` |
| cyclic | `viscoplastic_strain`, `accumulated_strain`, `backstress`, `subgrain_radius` |

See [Auxiliary variables](Auxiliary-Variables.md).

### Governing equations

The populations:

```math
\frac{d\rho_m}{dt} = v_g \left[ k_{\rm gen}\,\rho_m^{3/2} + \frac{\beta}{h^2 R_{sb}} - \frac{\rho_m}{2R_{sb}} - \delta\,\rho_m(\rho_m + \rho_s) \right] - 8\,\rho_m^{3/2}\,v_{cm},
```

```math
\frac{d\rho_s}{dt} = v_g \left[ \frac{\rho_m}{2R_{sb}} - \delta\,\rho_m\,\rho_s \right] - \frac{8\,\rho_s\,v_{cs}}{h},
```

```math
\frac{d\rho_b}{dt} = (1-2\zeta)\,\frac{8\,\rho_s\,v_{cs}}{h} - \frac{\rho_b}{R_{sb}}\,M_{sb}\left(p_s - 2\pi r_p^2 N_p\,\gamma_{sb}\right) - k_b\,\rho_b\,\dot p ,
```

with $`h = 1/[R_{sb}(\rho_s + \rho_b)]`$ the spacing of dislocations in the walls, $`p_s = \tfrac{4}{3}\mu b^2 \rho_b`$ the pressure on the subgrain boundary, $`\gamma_{sb} = \mu b^2 \rho_b R_{sb}/3`$, $`M_{sb}`$ the mobility of the boundary, and $`v_{cm}`$, $`v_{cs}`$ the climb velocities of mobile and static dislocations.

The stress that moves dislocations, in the cyclic model:

```math
\sigma^{*} = \lvert \sigma - X \rvert - \sigma_i - \sigma_{sb} - \sigma_o, \qquad
\sigma_i = \frac{\mu b}{2\pi\lambda} + \xi\,\mu b\sqrt{\rho_s}, \qquad
\sigma_{sb} = \frac{k_{sb}\,\mu b}{R_{sb}},
```

with $\lambda$ the obstacle spacing. Under strain control $`\sigma = E(\varepsilon - \varepsilon_{vp})`$. The glide velocity is zero for $`\sigma^{*} \le 0`$; otherwise it is linear (`glide_law` `"linear"`) or thermally activated (`glide_law` `"thermally_activated"`):

```math
v_g = a_1\,e^{-W_g/kT}\,\frac{\sigma^{*}\Omega}{kT}
\qquad\text{or}\qquad
v_g = \nu_D\,\lambda\,e^{-U_g/kT}\,\sinh\left(\frac{\sigma^{*}V}{kT}\right), \quad V = \frac{k_V\,b^2\lambda}{2}.
```

The auxiliary variables of the cyclic model, with $`\dot p = \rho_m\,b\,v_g`$:

```math
\dot\varepsilon_{vp} = \mathrm{sign}(\sigma - X)\,\dot p, \qquad
\dot X = C_X\,\dot\varepsilon_{vp} - \frac{C_X}{X_{\rm sat}}\,X\,\dot p - r_X\,X, \quad X_{\rm sat} = \frac{k_X\,\mu b}{R_{sb}}, \quad r_X = \frac{k_{rX}\,D_s}{b^2},
```

```math
\begin{gathered}
\frac{dR_{sb}}{dt} = M_{sb}\left(p_s - 2\pi r_p^2 N_p\,\gamma_{sb}\right)
  \\
{}- \mu\,\eta_v K_c\,R_{sb}\left(\sqrt{\rho_m+\rho_s} - \frac{K_c}{2R_{sb}}\right)\frac{\Omega D_s}{kT}
  \\
{}+ k_R\,\dot p\,(R_{\rm eq} - R_{sb}) + k_{R{\rm lin}}\,\dot p, \\
R_{\rm eq} = \frac{K_c}{2\sqrt{\rho_m+\rho_s}} .
\end{gathered}
```

In the creep model the effective stress is $`\sigma_e = \tau_{\rm oct} - \sigma_i - \sigma_o`$, the glide law is the linear one, the creep strain rate is $`\rho_m\,b\,v_g`$, and the subgrain radius has only the first two terms.

## Formulation and solver

| Item | Choice |
|---|---|
| formulation | [MF–DET](Mean-Field-Formulation.md) with auxiliary variables. The auxiliary unknowns follow the accumulators in the state vector; the Jacobian is finite-difference on the declared sparsity |
| production kernels | `model/creep_solver.cpp` and `model/viscoplasticity_solver.cpp`, both on SUNDIALS CVODE, one `model/CMakeLists.txt`; built by `driver.build()` through the compiled-solver bridge (`solvers.compiled_solver_bridge`) into the per-user cache; see [Compiled kernels](Compiled-Kernels.md). The creep solver integrates at a relative tolerance of 1e-3, set in the C++; the cyclic runs at 1e-7 |
| specification | the declared networks, integrated by the engine's stiff integrator ([Stiff integration](Stiff-Integration.md)) |
| loading | `model/control_path.py` marches a network along a loading history, segment by segment. The cyclic kernel reads its history from text with 12 digits; `history_rows` gives the declaration the same numbers |
| agreement | both solvers take `--evaluate_rhs=<state file>` and print the rates with 17 significant digits |

## Parameters and presets

The driver's `DEFAULTS`:

| Dictionary | Keys and defaults |
|---|---|
| `CASE` | `loading` `"cyclic"` (or `"creep"`) |
| `LOADING` | `temperature_K` 823.15, `history` `"strain_controlled_cycles"` (or `"stress_controlled_cycles"`, `"constant_stress"`), `cycles` 500, `strain_amplitude` 0.005, `strain_rate_per_s` 0.003, `mean_strain` 0.0, `hold_tension_s` 0.0, `hold_compression_s` 0.0, `hold_log_segments` 0, `mean_stress_MPa` 50.0, `stress_amplitude_MPa` 200.0, `stress_rate_MPa_per_s` 100.0, `hold_maximum_s` 0.0, `stress_MPa` None, `duration_s` 3.6e6, `log_segments` 30 |
| `SOLVER` | `points_per_segment` 6, `rtol` 1e-7, `t_start_s` 1e-10, `time_points` 1000 |
| `MATERIAL` | `workbook` None, `parameter_set` None, `calibrated_variant` `"subgrain_coarsening"` |
| `PARAMETER_OVERRIDES` | empty; any parameter of the workbook, by name, applied last |
| `OUTPUT` | `tag` None, `figures` True, `loop_cycles` None |

| Preset | Changes | Meaning |
|---|---|---|
| `reference` | none | the calibrated model (variant D) through 500 strain-controlled cycles at Δε = 1.0 %, 3e-3 s⁻¹, 550 °C: the cyclic-softening target of the calibration. About a second |
| `creep_reference` | `loading` `"creep"`, `temperature_K` 823.0, `duration_s` 4e7 | the creep curve of the source notebook: 150 MPa at 823 K to 4e7 s |
| `smoke` | `cycles` 3 | three cycles of the reference history |

**The material is layered:** the workbook (`parameters/creep_parameters.xlsx`, sheet `steel`; `parameters/viscoplasticity_parameters.xlsx`, sheet `EUROFER97_550C`), then the calibrated variant from `parameters/viscoplasticity_calibrated.json`, then the law parameters arriving on the `hardening` port (when it is connected), then the overrides. The calibrated variants are named strings:

| Name | Label of the variant in the source's file |
|---|---|
| `"creep_model_recalibrated"` | `A: GMA + P1` |
| `"thermally_activated_glide"` | `B: + P2 (sinh glide)` |
| `"backstress"` | `C: + P3 (backstress)` |
| `"subgrain_coarsening"` | `D: + P6 (coarsening)` |

## Ports, observables and loading conditions

**Ports** (`ports.yaml`). Inputs: the loading case, the temperature, the loading history and its numbers, the parameter set, the calibrated variant, the overrides, and, since release 0.4.0, the typed port `hardening` (`kind: port`, `payload: hardening_parameters/1`, not required): $\xi$, $`\sigma_o`$, $`N_p`$ and $`r_p`$ of the viscoplastic law, fed by the adapter `interfaces/internal/adapters/forest_hardening_to_law_parameters` from the `forest_hardening` output of [discrete DD](Dislocation-Dynamics.md). Outputs: stress, strain, the three dislocation densities, the subgrain radius, the backstress and the per-cycle summary (`cycles.csv`). See [Internal interfaces](Internal-Interfaces.md).

**Observables** (`physics.yaml`, read by the model builder's results pipeline):

| Case | Observables |
|---|---|
| creep | `creep_strain` (against time, `creep_curves.csv`), `minimum_creep_rate` |
| cyclic | `stress` and `viscoplastic_strain` (against time, `trajectory.csv`); `peak_stress`, `backstress`, `mobile_dislocation_density`, `static_dislocation_density`, `boundary_dislocation_density`, `subgrain_radius` (per cycle, `cycles.csv`) |

**Loading conditions** (`physics.yaml`, model builder MB-2): a document places one of `strain_controlled_cycles`, `stress_controlled_cycles`, `constant_stress` (the cyclic solver) or `creep` (the creep solver) on the material point; each fixes the case and history and sets the named `LOADING` options. See [Model builder](Model-Builder.md).

## Source and frozen commit

Cyclic-Plasticity, tag `v1.2.1` (`df52292`): its `Creep/` and `DislocationVP/` modules, migrated into ENNDS in stages C0 and C1 and declared to the engine in C2; then moved from ENNDS (`aimms-freeze`, `eaae7e1e`) to AIMMS in release 0.2.0. The reference of the creep model is Ghoniem, Matthews and Amodeo, *Res Mechanica* 29 (1990) 197–219. The Chaboche model and the COMSOL External Material of the source stay in Cyclic-Plasticity.

## Validation results

Tests: `validation/tests/microstructure/mean_field_dislocation_density/`; see Locked references. The solver tests skip without the two executables.

| Test file | Comparison | Result |
|---|---|---|
| `test_cyclic_plasticity_migration.py` | the migrated C++ kernels on 39 runs (the creep curve, 35 calibration runs, 3 validation runs) against the locked output of Cyclic-Plasticity `v1.2.1` | identical, character for character |
| | the parameter files and the loading histories | the frozen ones |
| `test_calibration_errors.py` | calibration error against the locked Chaboche response (EUROFER 97, 550 °C), variants A to D | 35.3, 31.5, 14.0 and 12.7 MPa root-mean-square over seven targets, as the source reports |
| | validation on three 300-cycle histories not used in the calibration | 11.0, 5.6 and 18.5 MPa |
| `test_dislocation_network.py` | the declared creep network, one right-hand side at nine states, against `creep_solver --evaluate_rhs` | within 1e-12 relative in all five rates |
| | the declared cyclic network along a loop, a fast ramp and a 600 s hold, against `viscoplasticity_solver --evaluate_rhs` | within 1e-12 in all seven rates, the stress and the glide velocity (4e-16 typical) |
| | the engine's creep curve against the locked C++ curve | within 4e-3 at every row |
| | the engine's hysteresis loops at strain ranges 0.6, 1.0 and 1.5 % against the locked C++ loops | stress within 0.002 MPa |
| `test_simulation_driver.py` | configuration by named strings; the layering of the material; the smoke and creep presets | pass; outputs and provenance written |

At the move to AIMMS (release 0.2.0) the tests passed with the baseline counts of ENNDS (63 passed, 0 skipped). The coupling through the `hardening` port is tested in `validation/tests/interfaces/test_couplings.py` and, as a model document, in `validation/tests/model_builder/test_coupled_documents.py`.

The mobile-density rate is a small difference of large terms (the fluxes cancel to 1 part in 1e3), so its round-off is a few 1e-13 of the rate.

In the 500-cycle reference run the peak stress softens from 378 to about 252 MPa. The [crystal-plasticity](Crystal-Plasticity.md) model follows that run with the same law on slip systems.

## The common set for creep, cycles and holds (releases 1.15.19 to 1.15.22)

Since release 1.15.22 the model's set is `common_set_creep_cyclic_and_holds` (`parameter_workbook.CREEP_SET`, the variant `creep_set`): one set of constants for EUROFER 97 in creep at 450 to 650 °C, in strain-controlled cycles at 250 to 450 °C and in cycles with tension holds. It is the author's decision of 2026-11-24; the creep set G12r and the cyclic set H3 stay named sets. The physics is that of the manuscript on Overleaf (`6b02333024b84befa24f2599`, `main.tex`), copied into the plan's `paper/` folder.

**Why one set works.** A particle or a low-angle boundary can be passed in two ways: by climb and detachment below a threshold, or by bowing above it. Creep at its minimum rate runs with an effective stress of a few MPa, below the threshold; a fatigue test runs at the threshold, which needs no diffusion. Four opt-in options of the shared update carry this (each off by default; the kernel's output is the same bytes without them):

| Option | What it adds |
|---|---|
| `particle_bypass = "orowan"` (`k_Or`, `k_E`, `k_w`) | bowing above the threshold σ_Or = k_Or M_T F μ b √(2 N_p r_p) + k_w μ b / R_sb |
| `loop_backstress = "orowan_loops"` (`C_Xl`, `k_Xl`, `k_rXl`) | the back stress of the loops left around the particles; absent in creep |
| `wall_mobility_factor` | a factor of the walls' mobility in the subgrain growth |
| `dissolution_end = "steady_radius"` | the reversed-strain dissolution ends at the radius of the cyclic steady state |

**How well it fits** (the locked records `reference/common_set_calibration.json` and `reference/common_set_damage_and_lives.json`):

| Data | Result |
|---|---|
| 55 minimum creep rates (CIEMAT) | 0.26 decade rms; stress exponents 20.3 to 5.0 against 22.0 to 6.8; four of five activation energies within 20 % |
| Rupture times (Larson-Miller master curve) | within 0.01 to 0.08 decade rms by temperature |
| Times to 5 % and 1 % strain (held out) | 5 %: 97 % within a factor of five; 1 %: 0.8 decade early on average |
| 19 fatigue tests (stress amplitude against cycles) | median 12.9 MPa rms, softening slopes 0.83 to 1.44 of the measured |
| 20 fatigue lives | all within a factor of two |
| A test with a 10 min tension hold at 550 °C | five of six stresses within 15 MPa; the end of the hold in cycle 400 is 56 MPa high |

The criteria that are not met are strict expected failures in the model's tests, each with its measured value and cause.

**Studies.** `studies/common_set_calibration_study.py` (the fit), `studies/common_set_damage_and_lives_study.py` (the creep damage, the rupture rule, the fatigue lives), `studies/cyclic_holds_study.py`; each keeps checkpoints, stops on a signal and resumes with `--resume`.

## A hardening that saturates and a rate-dependent bowing: the set J3 (release 1.15.23)

Stage MF4 follows three decisions of the author (2026-11-25), made after the crystal model on the common set came out too strong in tension. In a tensile test the common set hardens without limit: 1260 MPa at 10 % strain at 300 °C against 587 MPa in the record. The cause is the back stress, whose fitted saturation is 1.2 to 1.9 times the applied stress, so its dynamic recovery never balances the hardening. The bowing law is also a threshold in effect: its energy is about 10^5 kT, and the stress exponent of the glide velocity is about 10^4.

| Option | What it adds |
|---|---|
| `bowing_energy = "obstacle"` (`k_Eo`) | the bowing's energy is the unpinning at one particle, k_Eo μ b³ (about 100 kT), so the bowing is thermally assisted and the flow stress depends on the strain rate |
| `backstress_bound = "lath_pile_up"` (`k_Xb`) | the back stress saturates at what a pile-up against a lath boundary holds, k_Xb μ b / λ_L, combined harmonically with the fitted saturation |
| `reversal_rule = "slow_and_fast_backstress"` | the reversed plastic strain is counted where the flow opposes the sum of the slow and the fast back stresses |

Each is off by default, and the kernel's output is then the same bytes as before. The set J3, `saturating_set_creep_cyclic_holds_and_tension`, is the common set with the three options, fitted again on the common set's data and on the tensile curve of the database's EUROFER 97 record at 300 and 400 °C.

| Measure | J3 | Common set J2 |
|---|---|---|
| true stress at 2, 5, 10 % strain, 300 °C (record 495, 547, 587 MPa) | 501, 550, 584 MPa | 610, 879, 1260 MPa |
| true stress at 2, 5, 10 % strain, 400 °C (record 475, 516, 543 MPa) | 475, 521, 553 MPa | 581, 832, 1177 MPa |
| stress at 10 % over stress at 5 % | 1.06 to 1.07 | 1.40 to 1.43 |
| rate sensitivity of the glide law at 300 and 400 °C | 0.0082, 0.0097 | 0.00008, 0.00009 |
| test with a 10 min hold at 550 °C, six stresses within 30 MPa | 6 of 6 | 5 of 6 |
| 19 fatigue tests, median and largest rms | 12.0 and 16.8 MPa | 12.9 and 31.4 MPa |
| 19 fatigue tests, first point within 30 MPa | 12 of 19 | 19 of 19 |
| 55 minimum creep rates, rms | 0.60 decade | 0.26 decade |

J3 loses the creep rates at 450 and 500 °C (1.2 and 0.6 decade too fast): at the highest creep stresses the thermally assisted bowing passes the particles without diffusion. By the rule fixed before the runs J3 is therefore not adopted. The model's set stays the common set, J3 is a named set that can be run by its name, and whether it replaces the common set is the author's decision. The crystal model does not use J3 yet.

## The lath bound relaxed in creep: the set J4 (release 1.15.24)

Stage MF5 follows the author's decision on J3 (2026-11-25): keep the common set and open one more stage to meet tension and creep together. The diagnosis: J3's lath bound acts in creep as well, so a creep test's back stress stays near 100 MPa (the common set's: 300 MPa at 450 °C and 340 MPa), the effective stress sits at 0.6 of the bowing's threshold and the bowing passes the particles. Removing the bowing from creep altogether (the limit of any change of its profile) leaves the creep exponents at 4.5 to 5.3 against 15 to 22; lifting the bound in creep brings them back. The addition:

| Option | What it adds |
|---|---|
| `bound_relaxation = "head_climb"` (`k_Xbr`) | the lath bound acts only where the pile-up is built faster than its head relaxes by climb into the boundary: 1/X_sat,b = 1/X_sat + φ/X_b, φ = ṗ/(ṗ + k_Xbr D_s/λ_L²) |

It is off by default, and the kernel's output is then the same bytes as before; it is in the uniaxial kernel and the three-dimensional update, not in the C interface's table. The set J4, `relaxing_bound_creep_cyclic_holds_and_tension`, is J3 with the option, fitted again on J3's objective (k_Xbr = 1.0 × 10⁸).

| Measure | J4 | J3 | Common set J2 |
|---|---|---|---|
| true stress at 2, 5, 10 % strain, 300 °C (record 495, 547, 587 MPa) | 502, 546, 581 MPa | 501, 550, 584 MPa | 610, 879, 1260 MPa |
| true stress at 2, 5, 10 % strain, 400 °C (record 475, 516, 543 MPa) | 473, 515, 549 MPa | 475, 521, 553 MPa | 581, 832, 1177 MPa |
| stress at 10 % over stress at 5 % | 1.065 to 1.097; 1.22 at 550 °C and 10⁻⁴ s⁻¹ | 1.06 to 1.07 | 1.40 to 1.43 |
| rate sensitivity of the glide law at 300 and 400 °C | 0.0086, 0.0103 | 0.0082, 0.0097 | 0.00008, 0.00009 |
| 55 minimum creep rates, rms | 0.24 decade | 0.60 decade | 0.26 decade |
| stress exponents at 450, 550 °C (data 22.0, 15.4) | 22.7, 14.3 | 13.6, 7.4 | 20.3, 12.9 |
| activation energies within 20 % | 5 of 5 | 0 of 5 | 4 of 5 |
| 19 fatigue tests, median and largest rms | 9.8 and 13.3 MPa | 12.0 and 16.8 MPa | 12.9 and 31.4 MPa |
| 19 fatigue tests, first point within 30 MPa | 19 of 19 | 12 of 19 | 19 of 19 |
| test with a 10 min hold at 550 °C, six stresses within 30 MPa | 6 of 6 | 6 of 6 | 5 of 6 |

J4 misses one criterion: at 550 °C and 10⁻⁴ s⁻¹ the bound's relaxation (by the lattice diffusivity, 305 kJ/mol) is already fast enough to lift it, and the hardening resumes; at 600 °C the tensile curve is 33 to 90 % above the record. By the rule fixed before the runs J4 is not adopted: the model's set stays the common set, J4 is a named set, and whether it replaces the common set is the author's decision. A second step with the 500 °C tensile record in the objective was recorded and is not the set (it met fewer criteria).

## J4 adopted: its damage, lives and mappings, and the paper with tension (release 1.15.25)

The author adopted J4 on 2026-11-25 ("adopt J4, update the overleaf paper, add the tension results to the paper"). J4 is the model's set (`CREEP_SET`) by that decision, not by the rule: its one miss, at 550 °C and 10⁻⁴ s⁻¹, stays a strict expected failure. The damage, lives and mappings were made again on J4 with stage MF3's criteria unchanged:

| Measure | J4 | Common set J2 |
|---|---|---|
| 55 creep runs ending by the rupture rule | 55 (50 by the collapse of the section) | 55 (33) |
| rupture times against the master curve, rms at 450 to 650 °C | 0.030, 0.030, 0.033, 0.035, 0.078 decade | 0.009, 0.031, 0.033, 0.035, 0.078 decade |
| mean at 450 °C (criterion ±0.02 decade) | −0.022 decade | 0.000 decade |
| fatigue lives within a factor of two | 20 of 20 | 20 of 20 |
| A, r at 523, 623, 723 K | 852, 807, 970 MPa; 5.68, 5.57, 4.39 | 602, 610, 624 MPa; 8.50, 7.96, 7.08 |
| times to 1 % strain (Rieth et al., held out), mean | 1.33 decades early | 0.82 decades early |
| test with a hold, relaxation in cycle 400 (measured 98 MPa) | 121 MPa | 48 MPa |

The mappings fitted on J4 are named beside the driver's (`parameter_workbook.relaxing_set_alloy_mappings`): the T91 plate and HT9's glide-only mapping lose B-MP41 on J4, as on J2. The paper (`mean_field_plasticity.tex`) is written again on J4, with a subsection on tensile flow: at 300 and 400 °C the model is within 1.5 % of the database's Granta record to 10 % strain, the hardening saturating at the lath pile-up's bound; at 500 °C it is 4 to 9 % above the record, held out; at 600 °C 33 to 90 % above, where the bound's relaxation by self-diffusion lets the hardening resume. J2, J3, G12r and H3 stay named sets; the crystal model starts from J2 by name until its stage S9.

## The steels: choose one, and its parameters are filled in (release 2.1.140)

The law of the mean-field paper's version 5 is in the model: the glide memory, the cavities' strain rate and the upper limit
of the precipitates' strengths, each off unless asked for. **EUROFER 97 is the default steel; every other steel is EUROFER
97's parameters with its own values over them.** The lists are in the model's `STEELS.md`:

| Steel | Names | Calibrated for |
| --- | --- | --- |
| EUROFER 97 | `eurofer97` | tension, cycles, holds, tubes; creep at 450 to 650 °C |
| F82H | `f82h_tamura_plate`, `f82h_iea_heat`, `f82h_iae` | creep, 550 to 750 °C |
| T91 and Grade 91 | `t91_plate`, `grade91_nims_tubes`, `grade91_nims_plates`, `grade91_ornl_heats`, `t91_plate_minimum_rates` | creep, 450 to 704 °C |
| Grade 92 | `optimized_grade92` | creep, 550 to 700 °C |
| HT9 | `ht9_sandvik`, `ht9_tubes`, `ht9_tubes_minimum_rates` | creep, 500 to 600 °C |

In the window, open *Material Models*, choose this model and one of two studies:

1. **A steel of the mean-field paper: all of its calculated figures** (`paper_figures`). Choose the steel from the list. Its
   parameters fill the table below, in groups; a value you change is marked and *default* puts it back. *Run as a study* makes
   every calculated figure of the paper for that steel (EUROFER 97 about 10 minutes, the other steels seconds).
2. **A property of a steel at your conditions** (`requested_property`): one of 16 properties in tension, creep, cycling, holds
   and tension-torsion, for example stress and strain of EUROFER 97 at 300 K. The plot opens in Graphics. Under *Use this result* are the files (CSV; `*ELASTIC` with `*PLASTIC` or
   `*CREEP` for ABAQUS; an interpolation table and parameters for COMSOL) and *Use in the open model*, which puts the result
   into the open document as a material and lets its solid mechanics read it.

A model document takes a steel too: the option `MATERIAL.steel` fills the same table, and the run adds the paper's figures.
What is handed to the solid mechanics is a closed form of the curve at one temperature (linear hardening for a tensile curve,
a power law of the minimum rate with power hardening for creep); its largest departure from the curve is written beside it.
The steels other than EUROFER 97 are calibrated in creep only, so a tensile or cyclic property of them is refused.

**Or ask for it in words.** Ask AIMM4LIFE gives any property of any of these steels, for example "the minimum creep rate of F82H
at 650 °C and 100 MPa". It runs this study for what the model calculates and reads the steel's material report for the rest (physical,
irradiated and other reported properties), and says which each number is. Where neither has the property it names what is missing;
it never gives one steel's value as another's.

![The result of a requested property: its files, its material and its plot](../media/docs/wiki/images/steel_requested_property.png)

## The mechanical properties from the model builder (release 1.15.27)

Stage MF8 (`sec:mp-mf8-proposal`): six studies of the model, declared in its `physics.yaml` and listed by the model
builder, run the model's set J5 and draw its predictions:

| Study | What it computes | Options |
| --- | --- | --- |
| `tension` | true stress-strain curves, the 0.2 % offset stress, the stress at 2, 5, 10 %, the work-hardening rate | temperatures, strain rate, end strain |
| `creep` | creep strain and rate against time to the end of the life, the minimum rate, the life | temperatures, stresses |
| `fatigue` | stress amplitude, peak, valley and plastic strain range against the cycle; the loops | temperatures, strain ranges, cycles, rate |
| `creep_fatigue` | cycles with tensile strain holds: the peak and the end of the hold, the relaxation | temperatures, hold times, strain range, cycles, rate |
| `creep_fatigue_interaction` | the paper's usages U_f and U_c, the creep share, the endpoint N_* and the creep axis W | as `creep_fatigue` |
| `mechanical_properties` | any of the five in one run | every option above |

From Python: `python -m material_models.microstructure.mean_field_dislocation_density.studies.mechanical_property_predictions
--properties tension creep`. The runs go to `<projects>/Eurofer/material_point_dislocation_density/runs/`. Limits: the
deformation at and above 650 C is a stated limit (O141); the fatigue damage above 450 C is held at its 450 C values; the
fatigue axis V of the interaction diagram is a gap (no reference fatigue life in AIMMS).

## The lath bound's crossover on the climb diffusivity: the set J5 (release 1.15.26)

Stage MF7, a working assignment pending the author. J4's bound relaxes where the head of the lath pile-up relaxes by climb, at a crossover rate that took the lattice self-diffusivity (305 kJ/mol): the crossover spanned six decades between 450 and 700 °C and lifted the bound at tensile rates above 550 °C, where the hardening then had no limit. Addition 24 (`bound_relaxation` = `"head_pipe_climb"`) takes the crossover on the set's own climb diffusivity, lattice and pipe at the current obstacle density (no new constant). The set J5 is J4 with it and k_Xbr = 0.30 (the fit's search did not move from that start). Its criteria were fixed before the runs; J5 meets all of them that enter the rule and is the model's set (`CREEP_SET`) by the rule:

| Measure | J5 | J4 |
|---|---|---|
| true stress at 2, 5, 10 % strain, 500 °C, against the Granta record | +4, +7, +9 % | +4, +7, +9 % |
| the same at 600 °C (not part of the rule) | +21, +27, +30 % | +33, +61, +90 % |
| stress at 10 % over stress at 5 %, 300 to 650 °C, 10⁻³ and 10⁻⁴ s⁻¹ | 1.065 to 1.090 | up to 1.33 |
| the bound's share φ at 10 % strain, 600 °C and 10⁻³ s⁻¹ | 0.96 | 0.095 |
| 55 minimum creep rates, rms | 0.236 decade | 0.238 decade |
| 19 fatigue tests, median rms | 9.85 MPa | 9.85 MPa |
| rupture times at 450 °C against the master curve, mean | −0.054 decade | −0.022 decade |
| fatigue lives within a factor of two | 20 of 20 | 20 of 20 |

The excess that remains at 600 °C is in the yield, which is carried by thermally assisted bowing; the climb's breakdown at high effective stress (addition 25) is named in the plan and not built. The damage, lives and mappings were made again on J5 with stage MF3's criteria unchanged, and the paper was written again on it. J4 stays a named set and the crystal model keeps J4 by name; the crystal names the new code and refuses it until one of its own stages builds it.

## Known limits and open items

- **J5's limits** (since release 1.15.26 the model's set). Those of J4 but the hardening at slow rates; the tensile curve 21 to 30 % high at 600 °C from yield on; the ruptures at 450 °C 0.054 decade early on the master curve, where the tertiary's rate passes the crossover.
- **J4's limits** (the model's set in release 1.15.25). The primary creep strain is too large (the times to 1 % strain 1.3 decades early); the tensile hardening resumes at slow rates from about 550 °C up; the mean of the rupture times at 450 °C is 0.022 decade off the master curve, because the projection's rule reads the largest rms only.
- **The common set's limits.** The primary creep strain is too large; between the tested creep stresses and the yield the rate rises too slowly with stress; the relaxation in a hold late in a cycled life is half the measured; the hold response rests on one test with an assumed strain rate; nothing is fitted above 650 °C. The four additions are in the uniaxial kernel only (not in the three-dimensional update or the C interface's table). The alloy mappings fitted on the common set are named beside the driver's, which run on the creep set G12r.

- **The calibration target is a model.** The dislocation model is calibrated and validated against the response of the Chaboche model for EUROFER 97 at 550 °C, which is locked data here; the Chaboche model itself is not in AIMMS.
- **Exact text depends on the SUNDIALS build that loads.** With another SUNDIALS 7.1.1 on the same machine the one-cycle runs and the creep curve were identical, but the 500-cycle run differed by 5e-5 relative. Set `GSD_REFERENCE_TOLERANT=1` (the default off Windows) to compare to 1e-3.
- **No conservation law.** The structural guarantee here is that each transfer is declared once.
- **Two kernels of one law.** The uniaxial C++ kernel and the crystal-plasticity C++ kernel of this law do not share code. They share the Python kinetics of the class vocabulary.
- **Expression order.** The equality with the C++ at round-off depends on the order of every expression in `network_declaration.py` and in the class vocabulary's `dislocation_density_kinetics.py`.
- **Irradiation hardening.** Since release 0.4.0 the chain cluster dynamics → discrete DD → material point exists (`model_builder/examples/eurofer97_dd_material_point_chain.aimms`), and since 0.5.7 the DD hardening it passes is the loops' obstacle hardening from their measured row strength (loop-obstacle-strength steps L2 and L4: `data/loop_obstacle_strength.json`, evaluated by discrete DD at the loops it receives; at 2 dpa alpha_obstacle = 0.275 over both loop families, 18.0 MPa resolved), with the statistical factor 0.81 and the root-sum-square of the two families assumed until the random fields (L3) measure them (before, an assumed `alpha_obstacle` = 0.4).
- **Validity range.** Not yet declared in `model_card.yaml` (phase 6).
- **Publication.** The cyclic extension is in preparation.

## Run it

**From a model document.** Copy the smoke example into a project and run it; the run is written under the projects folder (`AIMMS_PROJECTS`, default `~/AIMMS_projects`), with its provenance:

```bash
aimms new-project ddv_smoke --from microstructure/mean_field_dislocation_density/examples/smoke.aimms
aimms run ~/AIMMS_projects/ddv_smoke/ddv_smoke.aimms
```

`examples/reference.aimms` is the `reference` preset. From Python the same document is `aimms.builder.Model`; see [Model builder](Model-Builder.md).

**From the driver.**

```python
from material_models.microstructure.mean_field_dislocation_density.model import (
    simulation_driver as driver)

executables = driver.build()
cfg = driver.configure("reference", LOADING={"cycles": 100})
output = driver.create_output(cfg, executables)
summary = driver.gather(cfg, driver.run(cfg, output), output)
output.finish(summary)
```

A driver run outside a project writes to `<projects>/scratch/material_point_dislocation_density/runs/`. The creep curve: `driver.configure("creep_reference")`. An override: `driver.configure("smoke", PARAMETER_OVERRIDES={"glide_law": "thermally_activated"})` (a named option of the workbook, as `lambda_forest` `"mobile"` or `"forest"` is). A cyclic run writes `parameters_used.json`, `trajectory.csv`, `cycles.csv`, `viscoplasticity_history.txt`, `viscoplasticity_state.txt` and `figures/`; a creep run writes `creep_curves.csv`. The tracked finished runs are `simulations/reference_output/cyclic_500_cycles/` and `creep/`. The notebook `simulations/run_simulation.ipynb` drives the same functions. See [Running a simulation](Running-a-Simulation.md).

## Read more

- `APPLICATION.md`, `README.md` and `PLAN.md` in the model folder
- The paper: `docs/Papers/dislocation_density_viscoplasticity/` (*Dislocation-density creep and cyclic viscoplasticity of EUROFER 97 as a Graph State Network*)
- `docs/development_plans/applications/MECHANICS_OF_MATERIALS_PLAN.md` §5 (application C) and §11 (decisions), the ENNDS plan kept as history
