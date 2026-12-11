# Z-pinch heat flux model

`material_models/transport/z_pinch_heat_flux_model/`
(package `material_models.transport.z_pinch_heat_flux_model`)

Class: [Plasma–material interaction](Plasma-Material-Interaction.md). Status: ported in 0.2.0 from ENNDS
`application_fields/plasma_material_interaction/z_pinch_heat_flux_model` (tag `aimms-freeze`) without a change of
physics, into the grouping directory `heat_flux/` (author decision). ENNDS had migrated ZapRepo `HeatFluxModel/`,
frozen at `8352c90` (Study 7: WEPL calibration against cathode contact). Files: `README.md`, `APPLICATION.md` (the
full description inherited from ENNDS), `PLAN.md`, `physics.yaml`, `ports.yaml`, `model_card.yaml`.

Since 1.6.0 the source of truth of the Century and FuZE cases is the author's paper, *A Heat Flux Model for the Shear
Flow Stabilized Z-Pinch* (the Overleaf project `6a206e2d297d9bb863406000`, read at commit `f32f944e`; read only, not
copied into the repository; its printed values, with their labels, are in `parameters/paper_cases.yaml`). See
[Reconciled with its paper](#reconciled-with-its-paper-160).

## The system

A driven Z-pinch plasma, its circuit, and the heat flux and erosion it delivers to the cathode. The question is how
circuit drive, axial transport, gas feed and cathode contact geometry affect the plasma dynamics and the surface
loading. The model covers circuit-driven breakdown and compression (zero-dimensional) or a quasi-1-D axial pinch,
the Bohm sheath heat flux to the cathode surface, and a material-dependent (Kimblin-calibrated) erosion closure.

## The source model

The zero-dimensional model integrates current, electron and neutral line densities, electron and ion temperatures,
radius, radial velocity, and six cumulative energy channels. An optional snubber adds the capacitor voltage: 13
unknowns without it and 14 with it. Early breakdown and fill provide the compression handoff.

The axial model resolves eight quantities per axial cell and shares the circuit and accumulated quantities:
`8 * number_of_cells + 8` unknowns, or one more with a snubber. The frozen workbooks and JSON inputs in `parameters/`
supply the case parameters, byte-identical to the source.

## The state network

The zero-dimensional particle graph declares electron and neutral line densities (`model/network_declaration.py`).
Ionization and recombination transfer inventory between those states; their sum is the particle-inventory
conservation law. Circuit variables, temperatures, radius, velocity and the integrated energy channels are auxiliary
variables driven by the source equations. Charged density represents a quasineutral plasma; it is not an
independently evolved ion species. The declaration uses conversions only: a collision-dependent coefficient does not
need a fictitious second consumed particle, and no particle source or sink is added merely to fill the vocabulary
table.

The energy contains products of density and temperature and depends on geometry, current and the optional capacitor
voltage. It is measured by the model's nonlinear energy diagnostic (`E_conservation_residual`), not stated as a
linear engine law. Surface erosion is post-processing; it is not fed back to the plasma as a mass source.

The axial declaration uses fuel-ion, fuel-neutral and impurity-ion line-density families, indexed by axial cell. Net
positive and negative finite-volume derivatives become inflow and outflow channels. Current, momentum, electron and
ion energy, radius, radial velocity and the energy integrals remain auxiliary variables. Cell-width weights define
the fuel and impurity inventory balances; their accumulators verify graph assembly and integration consistency, not
an independent decomposition of every gross reaction or face flux. Both declarations reconstruct the native state and
keep its right-hand side and guards, and use the existing MF–DET interfaces of the engine without change.

## Formulation and solvers

| Part | Formulation | Solver |
|---|---|---|
| compression (cases `fuze`, `century`) | MF–DET with auxiliary variables (0-D) | Python specification, scipy stiff integration (`model/compression_solver.py`) |
| axial (case `century_axial`) | conservative axial finite volumes owned by the model | Python (`model/axial_solver.py`) or C++ SUNDIALS (`model/axial_*.cpp`, backend `"compiled"`) |
| surface response | diagnostic closures: Bohm sheath heat flux, erosion | post-processing (`model/response_processing.py`, `model/cathode_erosion.py`) |

`model/CMakeLists.txt` builds two executables, `zpinch_solver` and `zpinch1d_solver`. The frozen zero-dimensional C++
solver lacks later Python closures, so the driver refuses the compiled backend for the lumped cases; only the axial
compiled backend is supported. The CVODE driver of this model is not yet split onto the solver ABI (CHANGELOG 0.3.0).

## Options and presets

The driver's `DEFAULTS` (`model/simulation_driver.py`), mirrored in `physics.yaml`:

| Dictionary | Keys and defaults |
|---|---|
| `RUN` | `case` `"fuze"` (FuZE workbook), `"century"` (pinch workbook; both lumped compression) or `"century_axial"` (quasi-1-D axial pinch); `backend` `"python"` or `"compiled"` (only with `century_axial`); `axial_cells` 50 |
| `PARAMETER_OVERRIDES` | empty; fields of the pinch parameter set (`PinchParams`), for example `t_end` [s], `t_eval_points`, `rtol`, `atol`; unknown fields are refused |
| `OUTPUT` | `tag` None (the case name), `figures` True (`figures/response.png`: current and cathode heat flux against time) |

| Preset | Changes |
|---|---|
| `reference` | none: the FuZE zero-dimensional case (the paper's FuZE) |
| `century` | `case` `"century"` (lumped; the paper's Century) |
| `century_axial` | `case` `"century_axial"`, `backend` `"compiled"` |
| `smoke` | `t_end` 2e-6 s, `t_eval_points` 80; tag `smoke` |

The workbook is `parameters/fuze_parameters.xlsx` for `fuze` and `parameters/pinch_parameters.xlsx` otherwise. The
model-builder component kinds are `material_point` and `depth_profile`; the study type is `time_dependent`.

## Ports and observables

`ports.yaml`:

| Direction | Name | Unit | Key |
|---|---|---|---|
| in | `parameter_workbook` | file | `parameters/fuze_parameters.xlsx` (or `pinch_parameters.xlsx`) |
| in | `case`, `backend`, `axial_cells`, `parameter_overrides` | | the driver's options |
| in | `cathode_material` | | erosion-closure material symbol (`ErosionParams.material`, default `Cu`) |
| out | `cathode_heat_flux` | payload | the typed port, `surface_heat_flux_history/1` |
| out | `cathode_heat_flux_density` | W/m² | `response.q_Wm2` |
| out | `cathode_fluence` | J/cm² | `response.E_Jcm2` |
| out | `cathode_surface_erosion` | mg/cm² | `response.m_surface_mg_cm2` |
| out | `cathode_erosion_rate` | mg/(cm² µs) | `response.mdot_mg_cm2_us` |
| out | `current` | A | `dynamics.I` |
| out | `electron_temperature` | eV | `dynamics.Te` (per cell for `century_axial`) |
| out | `energy_conservation_residual` | J | `dynamics.E_conservation_residual` |

Since 1.6.0 `cathode_heat_flux` is a typed port with the payload `surface_heat_flux_history/1` (time, heat flux,
fluence and the erosion closure's rate and mass on the response's samples, with the closure's scalars and the hashes
of the run as attributes); `interfaces/internal/surface_heat_flux_records.py` makes the checked record from a run
directory. Observables (`physics.yaml`): `peak_current`, `peak_heat_flux`, `fluence`, `surface_erosion`,
`energy_residual`, `end_time` (from `summary.json`) and the histories `current`, `heat_flux`,
`surface_erosion_history` (from `trajectory.npz`).

## Run it

From the model document (`examples/smoke.aimms`; `examples/reference.aimms`):

```bash
aimms new-project zpinch_smoke --from transport/z_pinch_heat_flux_model/examples/smoke.aimms
aimms run ~/AIMMS_projects/zpinch_smoke/zpinch_smoke.aimms
```

With the driver alone (what `simulations/run_simulation.ipynb` calls):

```python
from material_models.transport.z_pinch_heat_flux_model.model import (
    simulation_driver as driver)

executables = driver.build()            # zpinch_solver and zpinch1d_solver; needed for century_axial only
cfg = driver.configure("smoke")
output = driver.create_output(cfg, executables)
summary = driver.gather(cfg, driver.run(cfg, output), output)
output.finish(summary)
```

By hand: `cmake -S model -B build` and `cmake --build build --config Release` from the model folder; `build/` is not
tracked. A driver run writes `<projects>/scratch/z_pinch_heat_flux_model/runs/<UTC time>_<commit>[-dirty]_<tag>/` (a
project run, `<projects>/<project>/runs/`) with `trajectory.npz` (`dynamics__*` and `response__*` arrays),
`parameters_used.json`, `summary.json`, `figures/response.png` and the provenance. The summary states its
interpretation: a frozen-source reproduction, not an experimental validation. The tracked finished run is
`simulations/reference_output/fuze/`.

## Studies

`studies/` holds the seven source studies and their support code: axial discretization (`discretization.py`), shear
(`shear_stabilization.py`), bismuth ablation (`bismuth_ablation.py`), nose-cone geometry (`nose_cone_geometry.py`),
experimental voltage and current calibration (`experimental_calibration.py`), programmable burn-through gas feed
(`programmable_feed.py`), and calibration against the cathode contact geometry (`contact_calibration.py`). The
scripts keep the source's physical options and search logic. A study's reported fit is not an independent
experimental validation, and the complete sweeps of the seven studies have not been replayed.

## Validation results

Tests: `validation/tests/transport/z_pinch_heat_flux_model/` (`test_migration.py`,
`test_network_declaration.py`; locked references `reference/fuze.npz`, `century_axial.npz`, `contact_study.npz`, with
JSON companions that record solver success, command, run time and workbook SHA-256, and `source_manifest.json`).
After the move in 0.2.0 the suite passes at its baseline counts: 33 passed, 4 skipped because the independent ZapRepo
export `frozen_source/HeatFluxModel` is not present.

Both exported source cases finished, and the driver reproduces every numeric dynamics and surface-response output of
both locks bit for bit; right-hand sides agree to rtol 2e-14. These values establish reproducibility, not experimental
validation. The Century run uses the frozen workbook defaults on 50 axial cells; its very large surface loading is
kept as it is, not relabeled as a calibrated prediction.

| Quantity | FuZE, zero-dimensional | Century, axial |
|---|---|---|
| End time | 32.75 µs | 310 µs |
| Peak current | 466493.6908757643 A | 104829.59696 A |
| Peak heat flux | 13.639831115214249 GW/m² | 28197.7754589155 GW/m² |
| Fluence | 10.46845127963528 J/cm² | 189568.62517349035 J/cm² |
| Surface erosion | 4.070480091015184 mg/cm² | 73710.55125899146 mg/cm² |
| Raw final energy residual | -12.11102936352836 J | -248.22405336841075 J |

**Contact-study replay.** The contact-calibration baseline (Study 7 support: 3 cm attachment, 24 cells, 200 output
points, 220 µs) reproduces every numeric array and metric exactly: peak current 56.227754739999995 kA, peak cathode
heat flux 119.98294803072021 GW/m², normalized full-window current error 0.3066059727247316. Its current, temperature
and heat-flux goals are all false; the replay keeps that finding.

## Reconciled with its paper (1.6.0)

Stage H0 of the cathode plan ran the paper's two cases and compared every printed value
(`model/paper_reconciliation.py`, `studies/paper_reconciliation.py`; tests `test_paper_reconciliation.py` and
`test_paper_labels.py`). The paper's FuZE is the lumped case `fuze` (preset `reference`), its Century the lumped case
`century` (preset `century`); `century_axial` is not the paper's Century loading.

- **Parameters.** All 17 printed parameters of each case equal the values the runs use. No preset was added; the
  paper and the tracked FuZE reference run do not differ through any parameter.
- **Results.** FuZE meets 27 of 30 printed rows, Century 23 of 27, the ratios 5 of 6 (a value with printed decimals
  after rounding to them; a value marked approximate within 5 %). Not met: for FuZE the external Joule share (63.38
  against 63.3 %), the residual (0.256 against 0.28 %) and the time of stagnation (18.2 against "around 16" µs); for
  Century the peak flux of the comparison table (2.336 against 2.4 GW/m²), the residual (0.023 against 0.03 %), the
  ion temperature (589.2 against 590 eV) and the stagnation radius (1.888 against about 2 mm); the ratio of the peak
  fluxes (5.84 against 5.7). Nothing was tuned.
- **Cause.** The paper was made with a later source version than the freeze `8352c90`: its energy figures carry a
  channel `E_bd` that the frozen solver does not write, and its FuZE input energy is 71.24 kJ against 71.16 kJ, with
  every channel energy equal to the printed digits. The printed residuals lie between the model's two forms (native
  0.418 % and 0.081 %; initial store subtracted 0.256 % and 0.023 %). Whether the later solver is brought into AIMMS
  is a question for the author. The FuZE value 0.256 % is the end of a nearly linear rise (0.025 % per µs from about
  20 µs), so it depends on the window.
- **Erosion, read from the paper's figures.** The paper prints no erosion number; its figures `fig:fz-abl` and
  `fig:cy-abl` were read by their pixels (`figure_readings` of `paper_cases.yaml`). Panel (a) of each lies 7.2 % above
  the frozen closure in all four readings (largest rate and end mass: 0.5686 and 4.362 for FuZE against the run's
  0.5304 mg/(cm² µs) and 4.0705 mg/cm²; 0.09738 and 10.65 for Century against 0.09082 and 9.9381), which corresponds
  to one coefficient, 0.4168 ± 0.0012 mg/J, against the closure's 0.38883 mg/J; the copper curve of panel (b) of the
  same figures agrees with the closure (0.530 and 0.0912). The cause was not shown and nothing was tuned: the
  closure's scalars in `surface_heat_flux_history/1` are the frozen code's. By the author's decision of 2026-11-12
  (R11 of the cathode document) panel (b) is the reference, panel (a) is not used, and nothing is changed for it.
- **Limits of the check.** The lock of the lumped Century case is held bit for bit on macOS arm64, the only platform
  the release was run on; its tolerance elsewhere (1e-6 of each array's largest magnitude) is provisional, not
  measured. The tests that read the paper need its clone (`AIMMS_HEAT_FLUX_PAPER_CLONE`) and are skipped in CI. The
  paper's quasi-one-dimensional tables (the axial model) are outside this reconciliation.
- **A lumped Century reference.** `reference/century_lumped.npz`: peak current 103.50 kA, peak heat flux
  2.3357 GW/m², fluence 25.559 J/cm², surface erosion 9.9381 mg/cm², response to 400 µs. It is a lock of AIMMS's run
  of the paper's case (macOS arm64, bit for bit there; 1e-6 of each array's largest magnitude elsewhere, not measured
  off macOS), not a reproduction of a frozen-source export.
- **For the cathode model.** Both cases as run records in `<projects>/cathode_model/runs/` and their
  `surface_heat_flux_history/1` records in `<projects>/cathode_model/results/`: 2,199 samples, FuZE to 35 µs (flux at
  3.41 % of its peak at the end), Century to 400 µs (0.446 %). The flux is gross; nothing is subtracted for
  evaporation.

## Known limits

1. The zero-dimensional energy diagnostic is `E_input - (E_stored + E_lost)`. It does not subtract the initial stored
   energy, so nonzero initial stores contribute to the residual even at the initial time. The arithmetic is kept to
   compare with the freeze. `paper_reconciliation.energy_residuals` reports this form and the one with the initial
   store subtracted (1.6.0).
2. Geometry, resistivity bounds, transport and stagnation closures are reduced-model assumptions; they do not resolve
   a full plasma or material boundary-value problem.
3. Sheath transmission and edge-to-core factors are closure parameters. A calibrated cathode heat flux does not
   validate every internal plasma variable.
4. Erosion extrapolates material-dependent vacuum-arc data with a high-current correction. It is a response estimate,
   with no coupled material-temperature evolution and no feedback to the plasma.
5. Solver failures or partial axial trajectories keep their status; a truncated trajectory is not a completed pulse.
6. The frozen zero-dimensional C++ solver called `ARKodeGetNumRhsEvals`, unavailable in SUNDIALS 7.1.1; the migration
   uses `ARKStepGetNumRhsEvals` for these statistics, without changing the right-hand side.
7. The technical documentation in `docs/Papers/z_pinch_heat_flux_model/` is a draft written in AIMMS (it is not the
   author's paper); numerical findings must come from the model's own runs.
8. The lithium entry of the paper's `tab:material_props` is not used by the model: its Antoine coefficients are
   unusable as printed, and its boiling point and latent heat (1615 K, 19.3 MJ/kg) differ from the erosion closure's
   (`model/cathode_erosion.py`: 1560 K, about 21.19 MJ/kg). Reported to the author, not corrected.

**Planned** (`PLAN.md`): the participant that replays the typed port's record and the adapter to the cathode's load
(the cathode plan's stage C3); the validity range of the model card
against experimental data (phase 6); the surface response coupled to the class vocabulary, with implanted species,
erosion and redeposition (phase 7).

## Read more

- `README.md`,
  `APPLICATION.md`,
  `model_card.yaml`
- The technical documentation (draft): `docs/Papers/z_pinch_heat_flux_model/z_pinch_heat_flux_model.pdf`
- The source is read only: export with `git archive 8352c90`, then build and run the export.
