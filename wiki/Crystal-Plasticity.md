# Crystal plasticity

`material_models/continua/polycrystal_plasticity/`

Class: [Mechanical properties](Mechanical-Properties.md). Status: ported in release 0.2.0 (phase 2) from ENNDS `application_fields/mechanics_of_materials/polycrystal_elastoviscoplastic_crystal_plasticity` (tag `aimms-freeze`), without a change of physics.

In the Taylor formulation, the polycrystal occupies one material point. Every grain has the same velocity gradient (the Taylor assumption); the stress of the point is the mean of the grains' stresses. Each grain is an elasto-viscoplastic crystal: cubic elasticity, slip on its slip systems, and a hardening law for its dislocation densities.

The kernels are LLNL's ExaCMech `v0.4.3` (`9ca5913`) and its nonlinear solver library SNLS `v0.4.2` (`f72e98d`), both BSD-3-Clause; their `LICENSE` and `NOTICE` files are beside the code (`model/`, `model/nonlinear_solver_library/`). In ENNDS they were moved, renamed, and then refactored to remove RAJA, so the model needs no external library.

**Spatial resolution.** The Taylor driver operates at a material point. The periodic FFT solver resolves equilibrium on a voxelized polycrystal and allows local strain redistribution. The finite-element interfaces expose the material-point kernel to an external solver. See [Crystal plasticity theory](Theory-Crystal-Plasticity.md) for the benchmark comparison.

| | |
|---|---|
| Import | `material_models.continua.polycrystal_plasticity.model` |
| Model-builder contract | `physics.yaml` (component kind `material_point`; study type `quasi_static_loading`) |
| Ports | `ports.yaml` |
| Model card | `model_card.yaml` (validity range in phase 6) |
| Model documents | `examples/smoke.aimms`, `examples/reference.aimms` |
| Tests, kernel tests and locked references | `validation/tests/continua/polycrystal_plasticity/` (`kernel_tests/`, `reference/`, `scripts/lock_exacmech_reference.py`) |
| Paper | `docs/Papers/polycrystal_elastoviscoplastic_crystal_plasticity/` (draft) |

## Three hardening laws

| Name in the driver | Law | Lattice | States of a grain |
|---|---|---|---|
| `kocks_mecking` | Kocks–Mecking hardening with balanced thermally activated and drag-limited slip | FCC, 12 systems | one hardness |
| `orowan` | Orowan kinetics with a dislocation density on each slip system | FCC, 12 systems | 12 densities per kind |
| `dislocation_density` | the dislocation-density viscoplasticity law of the [material-point model](Dislocation-Density-Viscoplasticity.md) | BCC, 12 systems | mobile, static and boundary densities, subgrain radius, backstress, accumulated strain |

The third law is the author's EUROFER 97 model, resolved on slip systems. Its kinetics are shared with the material-point model through the class vocabulary (`material_models/classes/mechanical_properties/vocabulary/dislocation_density_kinetics.py`), by the promotion rule. Its C++ kernel is `model/slip_kinetics/dislocation_density_viscoplasticity.h` (model `evptn_BCC_dislocation_density`) with the parameter set `parameters/eurofer97_dislocation_density.json` (SI units).

## The declared networks

**Kocks–Mecking.** One population, the dislocation density $\rho$ of the crystal: `storage` (inflow, $`k_1\sqrt{\rho}\,\dot\gamma`$) and `dynamic_recovery` (outflow, $`k_2(\dot\gamma)\,\rho\,\dot\gamma`$, with $`k_2 = k_{20}(\dot\gamma_0/\dot\gamma)^{1/n}`$).

**Orowan.** On each of the twelve slip systems a `mobile` and an `immobile` density. The kernel carries the mobile and the total density; the network carries disjoint populations, so trapping is a transfer.

| Transition | Kind | Flux | Stoichiometry |
|---|---|---|---|
| `multiplication` | inflow | $`c_{\rm mult}\sqrt{F}\,\rho_M v`$ | → mobile |
| `trapping` | conversion | $`c_{\rm trap}\sqrt{F}\,\rho_M v`$ | mobile → immobile |
| `annihilation` | interaction | $`\tfrac12 c_{\rm ann} d_{\rm ann}\,\rho_M^2 v`$ | mobile + mobile → ∅ |

$`F_\alpha = \sum_\beta A_{\alpha\beta}\rho_\beta`$ is the forest density, with $A$ from the slip geometry, and $`v = |\dot\gamma|/(\rho_M b)`$ is the velocity of Orowan's relation. In both networks the slip rates $\dot\gamma$ are held over a step (`HeldInput`), as the kernel holds them, and the accumulated shear is an auxiliary variable.

**Dislocation-density viscoplasticity.** Per grain, the `mobile`, `static` and `boundary` densities with the nine transitions of the material-point model, and three auxiliary variables: the subgrain radius, a deviatoric backstress (5 components) and the accumulated strain. Each slip system is driven by its resolved shear stress, $`\sigma^*_\alpha = M\,|\tau_\alpha - \mathbf X:\mathbf P_\alpha| - \sigma_i - \sigma_{sb} - \sigma_o`$, and $`\dot\gamma_\alpha = \pm\,\phi\,\rho_m b\,v_g(\sigma^*_\alpha)`$.

**Conservation.** None: line length is created and destroyed. The declared stoichiometry is checked instead (trapping moves one unit from mobile to immobile; annihilation removes two mobile).

**Not on the engine** (model code, by the promotion rule): the stress update (an implicit solve for five strain and three rotation components at frozen densities), `HeldInput` with the kernel's one-step integrator `logarithmic_implicit_step`, and the Taylor aggregate (a loop over independent grains, batched in C++ by the kernel).

## Specification and kernel

| | Python specification | C++ kernel |
|---|---|---|
| slip kinetics | `model/slip_kinetics.py` | `model/slip_kinetics/*.h` |
| the network of dislocation populations | `model/network_declaration.py` | the same headers |
| the update of one grain | `model/material_point_update.py` (with `model/nonlinear_solve.py`, a dogleg trust-region solver) | `model/elastoviscoplastic_update/` |
| the polycrystal | `model/polycrystal_aggregate.py` | `model/polycrystal_march.cxx` |

`driver.build()` builds the kernels, the march program and the kernel tests through the compiled-solver bridge. The run's engine is `SOLVER["engine"]`: `"compiled_kernel"` (the default; the three laws) or `"python_specification"`. With the compiled kernel the first `SOLVER["specification_check_steps"]` steps are repeated with the Python specification and the difference is written to `verification.json`.

## Parameters and presets

The driver's `DEFAULTS`:

| Dictionary | Keys and defaults |
|---|---|
| `KINETICS` | `hardening` `"kocks_mecking"` (or `"orowan"`, `"dislocation_density"`) |
| `GRAINS` | `count` 16, `orientations` `"gnu_library_normal"` (or `"numpy_uniform"`, `"aligned"`), `seed` 1 |
| `LOADING` | `deformation` `"uniaxial_extension"` (or `"uniaxial_compression"`, `"plane_strain_compression"`, `"simple_shear"`), `rate` 1e-6, `time_step` 2000.0, `steps` 100 |
| `SOLVER` | `engine` `"compiled_kernel"`, `specification_check_steps` 5 |
| `MATERIAL` | `parameter_set` `"exacmech_test_material"` (or `"eurofer97_dislocation_density"`) |
| `PARAMETER_OVERRIDES` | empty; any parameter of the set, by dotted name, applied last |
| `OUTPUT` | `tag` None, `figures` True |

| Preset | Meaning |
|---|---|
| `reference` | ExaCMech's polycrystal test with the Kocks–Mecking law: 16 grains, 100 steps of uniaxial extension at a rate of 1e-6. A few seconds |
| `orowan_reference` | its test with the Orowan law: 16 grains, 1000 steps (time step 200). A few seconds with the kernel |
| `dislocation_density` | EUROFER 97 at 550 °C with the dislocation-density law: 8 BCC grains, uniaxial extension to 0.5 % at 3e-3 1/s (30 steps). A few seconds |
| `smoke` | 4 grains, 10 steps |

Units are those of the parameter set: ExaCMech's test material uses Mbar, micrometers and microseconds (the Kocks–Mecking density is normalized); `eurofer97_dislocation_density` uses SI.

**Ports** (`ports.yaml`, initial declaration): inputs are the hardening law, the grains and their orientations, the deformation, its rate and time step, the engine, the parameter set and the overrides, and (finite-element hosts only) the strain increment. Outputs: the Taylor-mean stress (`stress_strain.csv`), the dislocation densities and lattice orientations per grain (`grains.csv`), the material tangent and state variables (hosts only) and `verification.json`. The model has no typed (`kind: port`) connection yet.

**Observables** (`physics.yaml`): `applied_strain`, `final_applied_strain`, `lattice_rotation` (per grain), `largest_lattice_rotation`, `mean_lattice_rotation`, `specification_stress_difference` and `locked_trace_difference` (standard configurations only).

## Finite-element interfaces

The host interfaces, in `interfaces/external/` since release 0.5.0 (they were `model/finite_element_interfaces/`), hold the kernel as a material of a finite-element code: a common C interface (`c_abi/crystal_plasticity_material_point.h`, `.cxx`), the ABAQUS/Standard `UMAT` (`abaqus/abaqus_umat.cxx`), the COMSOL External Material, General stress-strain relation (`comsol/comsol_external_material.cxx`), the verification driver `host_verification/interface_verification.cxx`, and `host_verification/host_parameters.py` (the properties array, the ABAQUS `*MATERIAL` block, the COMSOL parameter array). Each integration point is a Taylor polycrystal of G grains with material model 1 (Kocks–Mecking), 2 (Orowan) or 3 (dislocation-density viscoplasticity).

**They have not run inside ABAQUS or COMSOL.** The verification driver calls them as the hosts would: the stress equals the kernel's march to 1e-15, the tangent is within 0.5 % of finite differences, and a uniaxial-stress test solved by Newton's method on the returned tangent converges in 3 to 4 iterations. The interfaces move to `interfaces/external/abaqus` and `interfaces/external/comsol` in phase 5; the live COMSOL 6.2 run and a generated, compiled UMAT checked by the verification driver are the 1.0.0 demonstration. See [External interfaces](External-Interfaces.md).

## Results

Against the frozen source (`reference/`, locked at ENNDS stage E0) and the values its own tests expect:

| Comparison | Result |
|---|---|
| 18 kernel test programs | pass their expected values; every output line equal to the lock (locking platform) |
| slip rates and their derivatives, Python against the kernel | equal (the test allows 1e-13) |
| declared density rates against the kernel | 1e-13 of the terms |
| single-crystal curve, 100 steps, Python against the kernel | 3e-12 in stress, 4e-10 in density |
| Kocks–Mecking polycrystal, 16 grains, 100 steps | Python: 4e-12; `polycrystal_march`: 6e-15 |
| Orowan polycrystal, 16 grains, 1000 steps | `polycrystal_march`: 8e-15; Python: 1.3e-13 |
| dislocation-density law: declared rates against the uniaxial network, at states of its reference run | 1e-12 |
| dislocation-density law: C++ kernel against the Python specification | 2e-11 or better; 2e-12 through a load reversal |
| dislocation-density law: 500 uniaxial cycles (kernel) against the material-point model | peak stress per cycle within 2.2 %; final densities and subgrain radius within 0.1 % |
| ABAQUS UMAT and COMSOL External Material, called by the verification driver | stress equal to the kernel's march (1e-15); tangent within 0.5 % of finite differences |

The 500-cycle comparison is the coupled study `interfaces/internal/coupled_studies/uniaxial_cycles_against_the_uniaxial_model.py` (its table, numbers and figure beside the model's `studies/uniaxial_cycles.py`). The polycrystal loop is rounder (about 43 MPa at zero strain), which is the aggregate's own Bauschinger effect: the grains yield at different stresses. The backstress has not been recalibrated for it. Both soften from 378 MPa to about 252 MPa (257 MPa in the polycrystal).

At the move to AIMMS (release 0.2.0) the tests passed with the ENNDS baseline counts (82 passed, 0 skipped). Test files: `test_exacmech_migration.py`, `test_kinetics_declaration.py`, `test_material_point_update.py`, `test_dislocation_density_law.py`, `test_finite_element_interfaces.py`, `test_simulation_driver.py`. Outside the locking platform (or with `GSD_REFERENCE_TOLERANT=1`) the ExaCMech comparison checks the verdicts and compares the printed histories to a tolerance.

## The updated GMA crystal: its routes and the grain damage (release 1.14.7)

Beside the three laws above, the driver has the *updated GMA crystal* (`KINETICS.hardening = "updated_gma"`, or
`"updated_gma_24"` with the {112} systems; releases 1.14.4 to 1.14.6): the mean-field dislocation-density model's
populations per grain and a slow and a fast back stress per slip system, on the shared headers of
`solvers/deterministic/nonlinear/material_point_update/`. Its plan is
`docs/development_plans/crystal_plasticity_dislocation_density/`. Since release 1.14.7 (stage S7) it has two opt-in
options, chosen by the law's name (`polycrystal_march.updated_gma_model(integration, damage, slip_systems)` gives it):

| Law | Integration | Damage |
|---|---|---|
| `updated_gma`, `updated_gma_24` | the lagged-history route (K): the hardness advanced with the start-of-step slip rates, then the stress | none |
| `updated_gma_implicit`, `updated_gma_24_implicit` | the end-of-step route (I): the backward-Euler step of stress, slip and hardness together | none |
| `updated_gma_damage` | route K | one damage per grain (`"homogenized_grain"`), twelve systems |
| `updated_gma_implicit_damage` | route I | the same |

With the damage, the crystal's stress is the effective stress of the surviving section and the aggregate receives
a sigma, a = (1 - omega)^s; a grain whose damage reaches its rupture value carries no stress from then on. The damage
law's fourteen parameters follow the crystal's five in its parameter group (`damage_*`, `omega_c`, `omega_c_rule`).

**Things to know.** Route I returns a tangent with the hardness held (not the consistent tangent). The crystal is
started from the mean-field creep set G12r and the cyclic set H3, named in the adapter
`interfaces/internal/adapters/gma_material_point_to_crystal.py`; on the cyclic set it does not harden in tension, and
above 723 K that set is an extrapolation that cannot be cycled. These and the other criteria that are not met are
strict expected failures of `validation/tests/continua/polycrystal_plasticity/test_updated_gma_s7_benchmarks.py`,
each with its measured value.

## The crystal on the common set (release 1.14.8)

Since release 1.14.8 (stage S8) the crystal takes the mean-field model's common set
(`common_set_creep_cyclic_and_holds`): one set for creep, cycles and cycles with holds, with no rate factor. Three of
its options are the shared headers' (the bowing of the obstacles `particle_bypass`, `wall_mobility_factor`,
`dissolution_end`); the fourth, the loops' back stress of each slip system, is the crystal's own and has its own laws:

| Law | Integration | Damage |
|---|---|---|
| `updated_gma_loops` | route K | none |
| `updated_gma_implicit_loops` | route I | none |
| `updated_gma_loops_damage` | route K | one damage per grain |
| `updated_gma_implicit_loops_damage` | route I | the same |

`polycrystal_march.updated_gma_model(integration, damage, 12, loop_backstress="orowan_loops")` gives the name. The
loops' twelve back stresses stand after the fast back stresses in a grain's hardness (before the damage), and the
parameter group gains `resolved_loop_backstress_modulus`. The starting set is
`parameters/eurofer97_updated_gma_common_start.json`; the adapter's kind `"common"` gives the set at any temperature.

**Things to know.** Nothing is fitted on the common set yet. Its creep rates follow the mean-field model's within 0.3
decade, its cyclic amplitudes are 5 to 7 % low, and in tension it is far too strong (the mean-field set's own
response). With the bowing on, the lagged-history route is ill-conditioned: runs on it carry a percent of noise, a
strain-controlled step at 823 K can be refused, and the kernel's local tolerance cannot be set to 1e-12 (take the
sets' 1e-10). The criteria and their measured values are in
`validation/tests/continua/polycrystal_plasticity/test_updated_gma_s8.py`.

## The crystal on J4 (release 1.14.9)

Since release 1.14.9 (stage S9) the crystal takes the mean-field model's set J4
(`relaxing_bound_creep_cyclic_holds_and_tension`) through the adapter's kind `"relaxing"`, on the laws with the loops'
back stress (`updated_gma_loops`, ...). J4's four options are read by the crystal:

| Option | In the crystal |
|---|---|
| `bowing_energy = "obstacle"` (`k_Eo`) | the shared glide header's, nothing added |
| `backstress_bound = "lath_pile_up"` (`k_Xb`) | the grain's bound of the back stresses' saturation |
| `bound_relaxation = "head_climb"` (`k_Xbr`) | the bound per slip system, at the system's slip increment over f_m |
| `reversal_rule` 0 or 1 | both the crystal's one count, against the slow and fast back stresses |

The starting set is `parameters/eurofer97_updated_gma_relaxing_start.json` (M_c = 3.06, n_a = 3.970).

**Things to know.** Nothing is fitted on J4. The Taylor aggregate meets the Granta tensile record at 300 and 400 C within
6.4 % (with the record's modulus; within 2.9 % with the model's own), but the periodic cell is about 13 % softer and
misses it at 300 C, so the tensile curves are computed, not calibrated. A single crystal's cyclic history on route K is
sensitive to round-off; compare such runs by their response, not to 1e-10. The matched modulus scales every strength of
the law with mu. The criteria and their measured values are in
`validation/tests/continua/polycrystal_plasticity/test_updated_gma_s9.py`.

## Refocused on tension (release 1.14.10)

Since release 1.14.10 (stage T0, the plan's draft 18) the crystal plan and paper concern the tensile response of EUROFER 97,
unirradiated and irradiated. The stages ahead, each with its criteria fixed before its runs:

| Stage | Release | What |
|---|---|---|
| T1 | 1.14.11 | unirradiated tension from room temperature to 550 C on the periodic cell, to the true uniform strain |
| T1b | 1.14.12 | the refit of unirradiated tension: n_a held, an added friction that cannot change sign (draft 21) |
| T2 | 1.14.13 | irradiated tension: irradiation obstacles per slip system, destroyed by glide (opt-in) |
| T1c | 1.14.14 | unirradiated and irradiated tension recalibrated on J5 (draft 25) |
| T3 | 1.14.15 | the strain-gradient field and a linear stability analysis of the channel spacing |
| T3b | 1.14.16 | the gradient resistance implicit in the step; beta per mode; the localization index |
| T4 | 1.14.17 | full-field predictions: slip and stress fields, localization at boundaries, accelerated damage |
| T5 | 1.14.18 | the admissibility bound; slip channels in two-dimensional cells of martensite blocks |

**Things to know.** The Granta "true stress-strain" curves of the database are a reconstruction from fitted strengths,
not measurements; their strain is ln[1/(1 - 3e)], about three times the true strain, and they continue past necking
(`data/materials/eurofer97/granta/README.md`). Tests below room temperature are outside
the crystal's range (no kink-pair friction). The full-field creep and cyclic runs (old S10) are retired.

## Unirradiated tension from 20 to 550 C (release 1.14.11)

Since release 1.14.11 (stage T1, the plan's drafts 19 and 20) the crystal on J4 is compared on the periodic cell with
measured true curves (Khvan et al.'s data set at 25 and 300 C, Spaetig et al. 2007 at 293 and 473 K, Materna-Morris et al.
2013 at 300 and 450 C; `data/tension/`, read by `model/tension_curves.py`) and with curves rebuilt from the database's
strengths (Hollomon's law with n = ln(1 + A_g)) at every 50 C from 20 to 550 C, each to its true uniform strain.

| What | Value |
|---|---|
| step 1, the mapping (300 and 400 C) | M_c = 2.363; n_a = 1.377, not identified |
| step 2, three constants (all temperatures) | added friction 20.1 MPa [1 - 4.24 (T - T_r)/T_r], lath bound x 0.335 |
| B-FF55 (5 % measured, 7 % rebuilt) | met at 10 of 11 temperatures; 450 C missed by 6.9 % |
| B-FF56 (Considere strain within x1.5) | met at 20 to 300 and 400 C; not reached at 350, 450 to 550 C |
| Taylor aggregate (beside) | 5 to 22 % above the data |

The tensile set is **not calibrated** (the plan's rule): the paper reports the curves as computed. The study is
`interfaces/internal/coupled_studies/updated_gma_t1.py` (checkpoints, graceful stop, `--resume`); the record
`reference/updated_gma_t1.json`, the fitted mapping `parameters/eurofer97_updated_gma_relaxing_tension_fitted.json`.

## The refit of unirradiated tension (release 1.14.12)

Since release 1.14.12 (stage T1b, the plan's drafts 21 and 22, on the author's "Refit T1 first"): n_a is held at the
starting set's 3.970 and M_c is fitted together with an added friction Delta sigma_o exp[b (T - T_r)/T_r] (positive at
every temperature) and the lath bound's factor, on the curves at 20, 200, 300, 400, 450 and 550 C; the criteria are judged
at every calibrated temperature, unchanged.

| What | T1 (1.14.11) | T1b (1.14.12) |
|---|---|---|
| mapping | M_c = 2.363, n_a = 1.377 (f_m 1.72) | M_c = 3.186, n_a = 3.970 held (f_m 0.80) |
| added friction at 20 / 300 / 550 / 700 C | +62 / +20 / -17 / -39 MPa | 227 / 146 / 98 / 77 MPa |
| B-FF55 | 10 of 11; 450 C missed (-6.9 %) | 9 of 11; 450 C met; 500 and 550 C missed (+7.7, +10.8 %) |
| B-FF56 | met at 20 to 300 and 400 C | met at 20 to 200 C |
| B-FF57 | n_a not identified | none of the four constants identified (correlated 0.98 to 1.00) |
| B-FF58 | the 700 C run fails | met: every run finishes |
| Taylor aggregate (beside) | 5 to 22 % above the data | 9 to 26 % above the data |

The tensile set is **not calibrated**. The study is `interfaces/internal/coupled_studies/updated_gma_t1b.py`; the record
`reference/updated_gma_t1b.json`, the mapping `parameters/eurofer97_updated_gma_relaxing_tension_refit.json`. Open for the
author: G67 to G71 (the excess at 500 and 550 C is the mean-field set's own; the identifiability; the cost of a fit).

## Irradiated tension (release 1.14.13)

Since release 1.14.13 (stage T2, the plan's drafts 23 and 24): each slip system carries, opt-in, one family of irradiation
loops of the measured density N and diameter d (the model `updated_gma_loops_irradiated`; the paper's `eq:cp-irr-strength`
and `eq:cp-irr-step`). Their strength F mu b alpha_1 sqrt(N n d) joins the internal stress as the root-sum-square, and glide
clears them, n falling as exp(-gamma / gamma_c), gamma_c = b / (zeta d). T1b's unirradiated set is held (it is **not
calibrated**).

| What | Value |
|---|---|
| data | Materna-Morris et al. 2009 Fig. 1 (16.3 dpa, HFR, 250 to 450 C; digitized), Klimenkov et al. 2011 Table 1 (loops) |
| fitted (250 to 350 C) | alpha_1 = 2.17, zeta = 1.31; log standard errors 0.085 and 0.36 (B-FF63 met) |
| B-FF60 (yield, 10 % or 40 MPa) | 350 C -10.3 %, 450 C +11 %; low dose: 11 of 12 held out within (2.14 dpa -10.2 %) |
| B-FF61 (curves) | uniform strains met; ultimate at 300 C +10.1 % (one point); 400 and 450 C recovered (met) |
| B-FF62 (instability) | 92 and 69 % of the voxels by the ultimate at 250 and 300 C, but 100 % at 450 C (not selective) |
| B-FF59 (code) | closed form 1e-15, obstacles off bit for bit; the specification parts on J4's bowing (as in S8, S9) |
| HFIR 20 dpa (beside) | within 13 % after 298 to 356 C, 8 to 23 % low after 202 to 267 C |

The irradiated constants are identified but **not calibrated**. The study is
`interfaces/internal/coupled_studies/updated_gma_t2.py`; the record `reference/updated_gma_t2.json`, the constants
`parameters/eurofer97_updated_gma_irradiation_obstacles_fitted.json`, the data `data/tension/irradiated/` read by
`model/irradiated_tension.py`. Open for the author: G72 to G78 (the loop density of 2011 against 2020, a second family
without loss, B-FF62's reading, a dose law at low dose, HFIR below 270 C).

## Tension recalibrated on J5 (release 1.14.14)

Since release 1.14.14 (stage T1c, the plan's drafts 25 and 26): the crystal builds the mean-field addition 24
(`bound_relaxation` = `"head_pipe_climb"`, per slip system; the paper's `eq:cp-xbound` on the climb diffusivity) and runs
on J5 (the adapter's kind `"pipe_crossover"`). n_a is held at the starting set's 4.020 and M_c is fitted with a thermally
activated friction Delta sigma_o <1 - [k T ln(rate_0 / rate) / Delta G_0]^(2/3)> (p = 1, q = 3/2, rate_0 = 1e7 1/s), the
lath bound J5's own, on T1b's matrix; then T2's fit again on that set.

| What | T1b / T2 (1.14.12, 1.14.13) | T1c (1.14.14) |
|---|---|---|
| mapping | M_c 3.186, n_a 3.970 held | M_c 3.376, n_a 4.020 held (f_m 0.84) |
| added friction at 20 / 300 / 550 / 700 C | 227 / 146 / 98 / 77 MPa | 269 / 186 / 124 / 89 MPa (Delta G_0 2.77 eV) |
| B-FF55 | 9 of 11; 500, 550 C missed (+7.7, +10.8 %) | 8 of 11; 450 (-5.4 %), 500 (+7.6 %), 550 C (+9.3 %) missed |
| B-FF57 | none of four identified | **all three identified** (log SE 0.075, 0.21, 0.12) |
| irradiated alpha_1, zeta | 2.171, 1.305 | 2.213, 1.297 (identified) |
| B-FF60, B-FF61 | 350 C -10.3 %, 450 C +11 %; 300 C +10.1 % | 350 C -10.9 %, 450 C met; 300 C +10.6 %, 350 C -10.1 % |

Neither set is **calibrated**. The study is `interfaces/internal/coupled_studies/updated_gma_t1c.py`; the record
`reference/updated_gma_t1c.json`; the sets `parameters/eurofer97_updated_gma_pipe_crossover_tension_fitted.json` and
`..._pipe_crossover_irradiation_obstacles_fitted.json`. Open for the author: G79 to G83.

## The gradient field and the stability analysis (release 1.14.15)

Since release 1.14.15 (stage T3, the plan's drafts 27 and 28): the irradiated crystal carries, opt-in, the gradient field of
the paper's `eq:cp-added-energy` (Q_inf = 0): the accumulated slip kappa and a resistance A = H_phi (kappa - phi) held
through a step, phi - l_phi^2 Delta_h phi = kappa solved by one division per mode
(`solvers/deterministic/pde/spectral_micromechanics/scalar_gradient_field.hpp`), staggered with equilibrium
(`model/full_field_gradient.py`; the model `updated_gma_loops_irradiated_gradient`; every other model bit for bit). The
linear stability analysis of the channel spacing is `model/channel_stability.py` (the closed form, the numerical minimum,
the grid's discrete form).

| Benchmark | Verdict | Measured |
|---|---|---|
| B-FF64 the field off and its solve | not met (the specification) | field off bit for bit; single modes 5.6e-15; balance 3.1e-15; the specification parts over the history (J5's bowing) |
| B-FF65 band width converged | not met | width 93 % apart at C1's reading (11 % at the last common step); spacing 640 nm in both |
| B-FF66 closed form against the numerical maximum | **met** | 21 of 21 within (l k*)^2 |
| B-FF67 analysis against the cell | not met | C2 0 %, C1 +100 %, C3 +200 %, C4 +100 %; existence 2 of 9 |
| B-FF68 against measurements | not evaluated | spacings 0.57 and 0.92 um for grains of 3 and 10 um at l = 40 nm (labeled) |

**Things to know.** On route K the field lags the slip by one step, and the cells with the field on stop within two or
three steps of the band's onset; no localization result is in the paper. The analysis on the crystal's own inputs (300 C,
16.3 dpa: h = -7.05 GPa, S = 4.1e9 Pa s, beta 0.31) says the gradient regularizes only for H_phi > -h and channels need
grains above about 25 to 30 internal lengths. The study is `interfaces/internal/coupled_studies/updated_gma_t3.py`, the
record `reference/updated_gma_t3.json`. Open for the author: G84 to G88.

## The gradient resistance implicit in the step (release 1.14.16)

Since release 1.14.16 (stage T3b, the plan's drafts 29 and 30): the gradient field's resistance can be made implicit in
the step's own slip at a fixed field, A = H_phi (kappa_n + dt sum |gdot| - phi), inside the local solve (the model
`updated_gma_loops_irradiated_gradient_in_step`, `gradient_resistance="in_step"`; T3's held resistance stays the default;
every other model bit for bit). The slip rates' scalar equation is solved in ln S, their derivative carries the shared
resistance's rank-one term, and the field's passes are mixed by Anderson's method, with the coupling (not the solver)
cutting a step that does not converge. The discrete analysis takes beta measured at every mode, and
`model/channel_stability.py` gives the localization measures (L_50, the coefficient of variation, the bands, the
concentration factors by the distance to a boundary).

| Benchmark | Verdict | Measured |
|---|---|---|
| B-FF64 the field off and its solve | not met (the specification) | the option with H = 0 bit for bit; balance 3.5e-15; the specification parts over the history (J5's bowing) |
| B-FF65 band width converged | not met | at the end C1 and C7 agree (width 0.14 %, stress 0.08 %); at the onset the widths differ by 43 % |
| B-FF66 closed form against the numerical maximum | **met** | 21 of 21 within (l k*)^2 |
| B-FF67 analysis against the cell | not met | C1 0 %, C2 and C3 +50 %, C4 +100 %; existence 5 of 9 |
| B-FF68 against measurements | not evaluated | as T3 |

**Things to know.** Every controlled run now reaches gamma = 0.04 (T3: six of eight stopped at the onset); a single band
forms and coarsens to the cell's period, its width converging with the voxel once mature. B-FF65 is read at the onset as
well, where it is not met, so T4 has not begun (G88). The study is
`interfaces/internal/coupled_studies/updated_gma_t3b.py`, the record `reference/updated_gma_t3b.json`. Open for the
author: G89 to G93 (and G87, EUROFER 97's block size).

## Full-field fields with the gradient field (release 1.14.17)

Since release 1.14.17 (stage T4, the plan's drafts 31 to 33): the author restated B-FF65 after T3b's run (decision
`decision:full-field-g89`): it is read where the band is established, at the end of loading, where it is met (0.14 %); the
onset's reading stays beside it, not met. T4 then pulled the 32^3 / 64-grain periodic cell in tension at 300 C to 5 % with
T3b's gradient field on and off, unirradiated and after 16.3 dpa, three seeds, 450 C for one seed, and the grid study on
64^3 voxels. The voxel is l_phi / 4 = 10 nm (B-FF65's converged resolution), so the grains are about 2.5 l_phi across,
below the size at which the stability analysis predicts channels. The fields (slip, stresses, densities, rotation, the
field, an uncoupled damage index) are kept at 0.5, 1, 2 and 5 % and measured by `model/field_measures.py`.

| Benchmark | Verdict | Measured |
|---|---|---|
| B-FF65 band width converged (restated) | **met** | at the end 0.14 % in width, 0.08 % in stress; the onset's 43 % kept as a strict expected failure |
| B-FF69 the fields and the curves | not met | field-off runs equal T1c's records (6.8e-14); the field raises the irradiated stress by up to 24 %; every field-on run stopped at 2.6 to 3.6 % |
| B-FF70 localization | not met (the width) | widths on 10 and 5 nm voxels within 2.3 % up to 2 %, 5 % not reached; irradiated slip more concentrated, boundary concentration not distinguished |
| B-FF71 damage | reported | irradiated over unirradiated 99th percentile 690 to 980 at 1 %, 6 to 8 at 2 % |
| B-FF72 cost | not met | I1 stopped at 2.71 % after 1176 s (about 32 min to 5 % at its pace) |

**Things to know.** In these small grains the field suppresses localization and acts as a boundary strengthening;
without it, the irradiated cell's slip collapses into a transgranular band one or two voxels wide. Every field-on run's
passes stalled near 3 % (G94). The damage index is J5's creep damage read outside its range and uncoupled, so it reports
the stress, not embrittlement. The study is `interfaces/internal/coupled_studies/updated_gma_t4.py`, the record
`reference/updated_gma_t4.json`. Open for the author: G94 to G97 (and G87, G90 to G92).

## Slip channels in cells of martensite blocks (release 1.14.18)

Since release 1.14.18 (stage T5, the plan's drafts 34 to 38): the field's resistance is bounded from below per slip
system (the paper's `eq:cp-admissibility`), so the field-on cells no longer stop near 3 %, and two-dimensional periodic
cells one voxel thick hold EUROFER 97's martensite blocks (the crystal of the model: 1.49 um, 37 internal lengths) at the
field's converged voxel of 10 nm. Run `20261129_164415_f736358_updated_gma_t5`, at 300 C to 5 %:

- after 16.3 dpa two sets of 60 blocks (P1, P2) form cleared channels in two families at about +-45 degrees within the
  stress drop between 0.5 and 1 %, crossing blocks and cell; the same blocks unirradiated (Q1, Q2) harden steadily with
  no channel, so the channels and the softening are the irradiation obstacles';
- the channels' spacing is the cell's period (10.24 um), not the analysis' 0.41 um (B-FF77 not met);
- the cells soften 18 and 11 % after their peak against at most 3 % in measured true curves (B-FF85 not met); the
  damage index's top percentile lies in the band in one set only (B-FF83 not met); the localization index calls the
  unirradiated cross-hatch localized too (B-FF76 not met);
- P3, Q3, the field-off cells and the large-block cell L1 (stopped at 0.79 %) were not run: the field's share of the
  softening is not known.

Study `interfaces/internal/coupled_studies/updated_gma_t5.py`; lock `reference/updated_gma_t5.json`; the paper's
`sec:crystal-blocks`.

## Run it

**From a model document:**

```bash
aimms new-project cp_smoke --from continua/polycrystal_plasticity/examples/smoke.aimms
aimms run ~/AIMMS_projects/cp_smoke/cp_smoke.aimms
```

**From the driver:**

```python
from material_models.continua.polycrystal_plasticity.model import (
    simulation_driver as driver)

executables = driver.build()
cfg = driver.configure("dislocation_density")
output = driver.create_output(cfg, executables)
summary = driver.gather(cfg, driver.run(cfg, output), output)
output.finish(summary)
```

A driver run outside a project writes to `<projects>/scratch/polycrystal_plasticity/runs/`. The tracked finished runs are `simulations/reference_output/kocks_mecking/` and `orowan/`. See [Running a simulation](Running-a-Simulation.md) and [Model builder](Model-Builder.md).

## Things to know

- **Grain orientations.** The source's polycrystal tests draw orientations with `std::normal_distribution`, whose algorithm each C++ library chooses. Their expected values were made with the GNU library, so the model draws them with that algorithm written out (`model/gnu_library_normal_distribution.h`; `polycrystal_aggregate.gnu_library_normal_orientations`) on every compiler.
- **Runtime library.** With Visual Studio the build links the static runtime; with the DLL runtime the Orowan polycrystal tests differ from the lock in the last printed digit.
- **The Orowan law is sensitive to the stress solve's tolerance.** The parameter set keeps the source's 1e-10, which the locked references need; `PARAMETER_OVERRIDES={"solver_tolerance": 1e-12}` tightens a run.
- **Open.** ExaCMech's miniapp (its 1,000-grain case) is not locked as a reference. BCC and HCP cases are built and tested in C++ but not declared. Creep needs stress-controlled loading, which the march does not have. The two C++ kernels of the dislocation-density law (material point and crystal) do not share code.

## Read more

- `APPLICATION.md`, `README.md`, `PLAN.md` in the model folder; `interfaces/external/host_verification/README.md` for the host interfaces
- `docs/development_plans/applications/MECHANICS_OF_MATERIALS_PLAN.md` §9 (application E), the ENNDS plan kept as history
