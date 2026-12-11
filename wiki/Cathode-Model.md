# Cathode model

`material_models/continua/cathode_model/`
(package `material_models.continua.cathode_model`)

Class: [Plasma–material interaction](Plasma-Material-Interaction.md). **Complete** (the author's decision of 2026-11-16, the
document's `sec:status-closed`): the plan closed at stage C6, release 1.6.7; stages C5b, C7 and C8 are not built, and
the open items stay recorded without being pursued. Status: since 1.6.1 the parametric solid model in two
designs, the assembly of version 2 and the development plan; since 1.6.2 the discretizations of version 2 (finite-element
meshes, the insert's beam network, the pore network, the channel stations and the maps); since 1.6.3 the hydraulic
network of the lithium; since 1.6.4 the heat-flux model's pulse through a typed port and the nose's energy balance with
lithium evaporation on a one-dimensional column. **The steady flow of the lithium and the nose's column are the only
physics run so far: no three-dimensional heat transfer, no structural response.** Files: `README.md`, `PLAN.md`,
`ports.yaml` (since 1.6.4), `model/`, `parameters/`, `studies/`; no `physics.yaml` or model
card yet (stage C3).

The source of truth is the model's document, the Overleaf project `6af48e5793b3aa4a2f23ca26`, copied into
`docs/development_plans/cathode_model/source/` (its `.tex`, `.bib` and `.py` files) and cited in the code by `\label`. Its
version line is the minor 1.6, a working assignment pending the author.

## Purpose

The thermostructural response of a liquid-lithium cathode to the heat-flux pulses of the
[Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md) (`sec:objectives`): the solid pieces as finite elements, the porous
insert as beam elements, the lithium as a hydraulic network through the windows of the Kelvin cells, driven by the inlet
pressure and seeping through the perforated nose; a heat pulse uniform over the nose, part of whose energy is taken by the
lithium evaporated. The heat-flux model is run first (release 1.6.0) and then coupled, sequentially
(level 1) and two way (level 2).

## The solid model (1.6.1)

| Design | Source | Content |
|---|---|---|
| `version_1` (the default of `build`) | the measured V-2 cartridge and the sketch of June 2024 (`sec:geometry`) | five parts, three Kelvin-cell zones as beam networks |
| `version_2`, the design to be modeled | the author's sketch of 2026-11-11 (`sec:version-2`) | five pieces: `threaded_exterior` (the shell with the perforated nose), `threaded_neck_ring`, `graded_porous_insert`, `interior_structure`, `collection_chamber`; the lithium's regions `feed_bore`, `insert_pore_space`, `return_gap`, `neck_annulus`, `chamber_cavity` |

Each design is driven by one parametric design table (`parameters/version_1/parametric_design_table.csv`,
`parameters/version_2/parametric_design_table.csv`): one row per independent dimension with its status and source, and no
dimension written in the code. Version 2's table has 45 rows: 8 written on the sketch, 4 given by the author, 33 assumed
with their reasons.

```python
from material_models.continua.cathode_model.model.cathode_model import build

model = build(design="version_2")                                # the table of version 2
model = build(design="version_2", overrides={"return_gap": 3.0}) # one entry changed
model.parts["threaded_exterior"].measure(3)                      # mm^3
model.zones["graded_porous_insert"].nodes                        # the graded Kelvin network
```

Version 2 as built (`tab:version-2-parts`, `tab:version-2-insert`, `tab:results-c0`):

| Quantity | Value |
|---|---|
| pieces, each one valid closed solid with its closed-form volume | 5; the largest relative difference 1.4e-8 (the neck ring, tolerance 5e-8) |
| threaded joints, real helical threads in perfect contact | 3 (neck ring in the chamber, shell in the neck ring's collar, the interior structure's stem in the chamber's base) |
| perforations of the nose | 73, hexagonally arranged, six-fold symmetric; open fraction 0.0456 |
| graded insert | 81,412 nodes, 152,484 struts, one connected network; four struts at each of 73,956 interior nodes; 35 pores per inch at the apex, 10 at the bottom on the axis; relative density 0.1178 |
| assembly | 7 steps as data, each joint made alone; the largest penetration along the paths 6.4e-15 mm |

The assembly's movie is [in the animations](Animations.md) (`visualization/animations/continua/cathode_model/cathode_version_2_assembly.mp4`).

## Meshes and networks (1.6.2)

Stage C1 (`sec:discretization`, `sec:results-c1`), from one build of version 2; the study is
`studies/meshes_and_networks.py`, and its records go to `<projects>/cathode_model/results/`.

| Discretization | Module | As built |
|---|---|---|
| the four solid pieces as one conforming tetrahedral mesh, threads as tied cylinders at the pitch diameter (W14) | `model/version_2_defeatured_solids.py`, `model/finite_element_mesh.py` (over `geometry.solid_modeling.to_conforming_mesh`) | three levels: 179,411 / 532,078 / 1,794,758 tetrahedra; a region per piece, 25 face groups, 6 interface groups; each piece also meshed alone |
| the graded insert as a beam network | `model/beam_network.py` | 81,412 nodes, 152,484 struts, 7,456 wall nodes on their faces (cut ends within 2.1e-13 mm) |
| the pore network, dual to the mapped and clipped Kelvin lattice | `model/pore_network.py`, `model/kelvin_cell_sites.py` | 13,632 pores, 91,019 windows (38,535 square, 52,484 hexagonal), 225 openings to the channels, 347 outlets to the 73 perforations; porosity 0.8822; volume closure 4.5e-6 |
| the channels as stations | `model/channel_stations.py` | feed bore 99, return gap 51 (4.00 to 5.66 mm wide), neck annulus 24, exit pipe 39 stations; the chamber cavity a node |
| the maps | `model/discretization_maps.py` | wall node to mesh triangle (6,820 mapped), pore to wetted triangles, perforation to its wall, rim and pores |

The parameter files `parameters/operating_conditions.yaml`, `materials.yaml`, `closure_constants.yaml` and
`numerical_controls.yaml` hold the working assumptions as named rows (value, unit, status, source, label); the mesh sizes and
the pore network's controls are rows of `numerical_controls.yaml`.

Benchmarks: B-C02 and B-C03 met; B-C01 short on 3 of 35 quantities (the shell's volume and two areas, whose faceting errors
cancel; presence and conformity met). Also short: the return gap's stations' volume, 2.78 % below its closed form; the table
reader not moved onto `geometry/solid_modeling/parametric_design_table.py`. See Version 1.6.2.

## The hydraulic network (1.6.3)

Stage C2 (`sec:hydraulic-network`, `sec:hydraulic-discrete`, `sec:results-c2`): the steady, isothermal flow of the lithium
before the pulse. The unknown is the piezometric pressure of 13,989 nodes (pores, channel stations, hole and outside
nodes) joined by 91,873 edges (windows, openings, channel segments, perforation entrances and throats); the inlet pressure
is a multiple lambda of the capillary pressure of a hole, 2 sigma / a_h = 1540 Pa at 553.75 K (W6, W7), the outside is
vacuum, gravity is on with the tip up.

| Module | Content |
|---|---|
| `model/lithium_properties.py` | viscosity and surface tension through the database's fits (out-of-range evaluations counted); density 530 kg/m3 (W10) |
| `model/hydraulic_conductances.py` | windows (`"orifice"` on the equal-area circle, or `"channel"`), openings, channel segments (pipe, annulus, gap), perforations |
| `model/capillary_outlets.py` | `"wetted_film"` or `"pinned_meniscus"`; a hole flows only above its outside level |
| `model/hydraulic_network.py` | the graph, the solve (`"creeping"` or `"inertial_losses"`), the audit, the regime report, the onsets, the record of a solve |
| `model/nose_film.py` | the film's supply and surplus |
| `model/window_calibration.py` | B-C09: the window constants from a resolved flow through one Kelvin cell |

The solver is [`solvers/linear_algebra/graph_channel_flow`](Solvers.md), promoted from the printed lattice in this release;
the linear solves are the C++ graph Laplace. Studies: `studies/hydraulic_sweep.py` (251 solves; records in
`<projects>/cathode_model/runs/` and `results/`), `studies/hydraulic_tracer_movie.py`, `studies/window_calibration.py`.

| Result (wetted film, orifice law) | Inertial losses (what later stages take) | Creeping (upper bound) |
|---|---|---|
| nominal lambda 2 (3.08 kPa) | 0.0783 kg/s in, no hole flows | 1.807 kg/s in, 0.113 kg/s seeps |
| lambda 10 (15.4 kPa) | 0.1846 kg/s in, 0.0242 kg/s (13.1 %) seeps through all 73 holes | 9.65 kg/s in, 1.25 kg/s seeps |
| first hole flows / all flow | lambda 4.48 (6.9 kPa) / 5.16 (7.9 kPa) | 1.195 / 1.232 |
| largest Reynolds number at lambda 2 | 2.1e4 (feed bore), 2.7e3 (windows) | 4.7e5, 8.3e4 |

Benchmarks B-C04 to B-C09 and B-C53 are met. The creeping laws are far outside their validity; the inertial result rests on
assumed loss coefficients (one velocity head; -60 to +75 % on the seepage over the range 0.5 to 3), which outweigh the window
law. B-C09's resolved flow gives a regular cell 22 % more permeable than the default window law; the fitted constant
(2.01 in place of 3) is recorded, not adopted. The viscous adjustment times are 172 to 7,800 times the pulses, so the
pre-pulse flow is used during the pulse. The tracer movie is [in the animations](Animations.md)
(`visualization/animations/continua/cathode_model/cathode_lithium_tracer.mp4`). See Version 1.6.3.

## The heat-flux port and the nose's energy balance (1.6.4)

`sec:coupling-level-1`, `sec:nose-energy-balance`, `sec:evaporation-compatibility`, `sec:nose-discrete` and
`sec:results-c3` of the document. Level 1 of the coupling: the [Z-pinch heat-flux model](Z-Pinch-Heat-Flux-Model.md) runs
first; its two recorded pulses (FuZE, then Century) are published by the participant `RecordedHeatFluxPulse`
(`surface_heat_flux_history/1`) and adapted by `heat_flux_history_to_surface_load` to `surface_load_history/1` on the named
face `heat_pulse_surface` (uniform, footprint `"flux_density"`; A_p = 1199.29 mm2; E_p = 125.5 J for FuZE and 306.5 J for
Century). The adapter also evaluates the heat-flux model's erosion closure for lithium and tungsten and publishes the
constants the two models share; the cathode model imports nothing of the heat-flux model. A step of the consumer receives
the mean of the linear interpolant, so the fluence is conserved for any steps.

The surface law is a C++ kernel (`model/surface_balance/surface_energy_balance.hpp`): the flux conducted into the body as a
function of the surface temperature, with its derivative, for a wetted film (Hertz-Knudsen evaporation with the vapor
pressure by Clausius-Clapeyron through the boiling point, the same constants as the heat-flux model's closure) and for a
dry skin (evaporation limited by the seepage). The option `surface_mass_loss = "fluence_proportional"` is the heat-flux
model's closure itself, with no energy; the mass ledger holds the mass of the one law selected, never a sum. Its first
user is a one-dimensional column through the film and the 2 mm skin (`nose_column.hpp`, compiled; TR-BDF2 on conserved
variables, a film mesh that stretches with the receding film, dry-out, energy and mass ledgers), held equal to its Python
specification.

| Nominal column (0.1 mm film, no seepage) | FuZE | Century |
|---|---|---|
| Peak flux, fluence | 13.64 GW/m2, 10.47 J/cm2 | 2.336 GW/m2, 25.56 J/cm2 |
| Peak surface temperature | 2047 K at 16.9 microseconds | 1673 K at 226 microseconds |
| Evaporated mass | 0.2032 mg/cm2 | 0.4627 mg/cm2 |
| Share of the pulse taken by evaporation | 41.1 % | 38.4 % |
| Film thinning; dry-out | 3.8 micrometers; none | 8.7 micrometers; none |
| The closure's lithium mass, beside (never added) | 6.25 mg/cm2 | 15.27 mg/cm2 |

Without a film the column reproduces the heat-flux model's eroded mass at every sample to 3.5e-15 (copper at the end of
FuZE: 4.0705 mg/cm2). Films of 1.8 micrometers and thinner dry out; 3.2 micrometers stays wet. **These numbers are for
free evaporation (coefficient 1) at a surface 110 to 490 K above the boiling point at one atmosphere, with lithium's heat
capacity a stand-in and most properties read outside their records' ranges; every such state is counted in the run's
report.** Benchmarks B-C10, B-C12 to B-C16 and B-C41 to B-C45 are met as tested; B-C11 is short at one point of its grid.
See Version 1.6.4.

## The coupled pulse and trains of pulses (1.6.7)

The whole chain as one coupled run through `interfaces/internal` (`sec:coupled-discrete`): the heat-flux pulse
(`RecordedHeatFluxPulse`, or at level 2 `AxialHeatFluxPulse`), `CathodeHydraulicNetwork`, `CathodeNoseAndHeatTransfer`
and `CathodeStructure` on the model's ports, every read recorded with its hashes (`coupling_record.json`, `ports/`). The
run equals its parts bit for bit (B-C34) and replays from its record without the heat-flux run (B-C35, also on the
production Century two-way run). Two way inside the cathode (viscosity and surface tension of the lithium's temperature)
changes the named points by at most 0.63 mK: nothing seeps at the nominal inlet pressure. The trains of R16 (Century,
10 Hz; 5 resolved pulses, a warm-up under the mean flux, W47, resolved pulses again, then the cooling):

| | flowing | stopped (W40) |
|---|---|---|
| delta of the last two pulses (epsilon_p 0.01) | 0.0029, 0.0020: periodic | 0.964, 0.966: no periodic state |
| Apex film before a pulse; at its peak | 597.5 K; 1154.6 K | 686.8 K; 1223.7 K |
| Skin's outer face at the peak | 703.7 K | 794.9 K |
| Skin; struts (first to last cycle) | 120.4 to 121.8 MPa; U 0.035 to 0.129 | 120.4 to 124.5 MPa; U 0.035 to 0.137 |
| Evaporated, first and last pulse | 0.71 %, 1.08 % | 0.71 %, 2.75 % |
| Cooling to 5 % of the stored heat | 18.3 s | 11.7 s |

No node dries and no pulse rewets (nothing seeps); the warm-up omits 12 % of the film's thinning (W47). Level 2 (route A,
a verification on W18 and W19) converges at f_inj = 1e-5 (the fluence lowered by 1.10 to 1.25 %); at 1e-3 to 1 the Python
axial solver does not finish the pulse. B-C34 to B-C37 and B-C46 met, B-C48 met as tested; **B-C47 short**. Movie:
`visualization/animations/continua/cathode_model/cathode_pulse_train_century_flowing.mp4`; the stopped
train's, added after the release: `cathode_pulse_train_century_stopped.mp4` (the same flat view) and
`cathode_pulse_train_story_century_stopped.mp4` (90 s in three dimensions, four acts on the train's phases). See

**The graceful stop and the resume** (after 1.6.7; `sec:coupled-graceful-stop`): the commands of stages C4, C5 and C6
keep checkpoints in `<run>/checkpoint/`. SIGINT, SIGTERM or SIGHUP stop a run at the end of the step under way, after a
checkpoint, with `interrupted.json` and exit code 75. `--resume RUN` continues it in its own directory, after a signal
or a hard kill, and its records equal an uninterrupted run's bit for bit (`backend/graceful_stop.py`,
`backend/checkpoint_files.py`, `interfaces/internal/run_checkpoints.py`).

## The thermostructural response (1.6.6)

Three components tied by linear constraints (`sec:structural-discrete`): the solids at order 2 (the finite-element solver's
opt-in additions), the 2 mm skin as a layered shell with the perforated cap's five homogenized factors (R12; the new C++
solver `solvers/deterministic/pde/layered_shell`) and the insert's 152,484 struts as linear Euler-Bernoulli beams; the
ties and the three-two-one supports eliminated by the new C++ `solvers/linear_algebra/constrained_linear_system`. A strut is
tied to a wall over a disk (`distributed`, K7 decided by B-C31 (iii)) with the node's own arm stretched thermally
(`eq:tie-thermal-arm`). One way, quasi-static, tungsten of the database (R13) from 300 K (R14), 30 states of each C4 run:

| | FuZE | Century |
|---|---|---|
| Skin, apex outer layer | 48.78 MPa, U 0.0463 | 120.45 MPa, U 0.126 |
| Struts; solids | U 0.0226; 4.4e-5 | U 0.0562; 6.3e-5 |
| R_skin; R_body | 41.3; 0.0068 | 390; 0.064 |

Plasticity is not needed; both pulses call for inertia (C5b, elastodynamics, the next patch). B-C32 (coarse level only),
B-C51 (structural) and B-C52's second part are short. Movie:
`visualization/animations/continua/cathode_model/cathode_structural_response.mp4`. See

## Transient heat transfer (1.6.5)

Three channels joined by links (`sec:thermal-discrete`): `skin` (stage C3's column kept at every node of the skin's middle
surface, a conserving exchange along it; author decision R12), `insert_network` (struts and lithium on one graph of
`graph_advection`, the pre-pulse flow frozen) and `solids` (the four pieces without the skin on the new C++ solver
`solvers/deterministic/pde/heat_conduction`). A step books each link's energy once, so the ledger closes whatever the
sweeps. Footprint `total_power` (R15), ten runs at the coarse level:

| | FuZE | Century |
|---|---|---|
| E_p | 32.888 J | 80.295 J |
| Apex film surface; skin outer face (rise) | 1383.7 K; 595.84 K (42.1 K) | 1119.3 K; 658.52 K (104.8 K) |
| tau_r flowing / stopped | 0.2104 / 0.2231 s | 0.2104 / 0.2235 s |
| Ledger |R_E| / E_p | 2.2e-12 | 1.3e-12 |

The exchange coefficients are labeled estimates (W29); B-C24's calibrated Nu_b (1.342) is recorded and not adopted, and
B-C24 (b) is short; B-C25 is short on tau_r over the steps (about 11 %) and on the mesh family beyond 2 ms. The states of
`temperature_field/1` in each run are the hand-on to stage C5. Movie:
`visualization/animations/continua/cathode_model/cathode_heat_transfer.mp4`. See

## The plan

`sec:development-plan` of the document; one stage per release.

| Stage | Release | Content | State |
|---|---|---|---|
| H0 | 1.6.0 | the Z-pinch heat-flux model reconciled with its paper; the pulse as `surface_heat_flux_history/1` | released |
| C0 | 1.6.1 | the solid model, the assembly and the plan | released |
| C1 | 1.6.2 | meshes and networks from the solid model (B-C01 to B-C03) | released; B-C01 short |
| C2 | 1.6.3 | the hydraulic network (B-C04 to B-C09, B-C53) | released (pull requests #249 and #255); all met; no seepage at the nominal inlet pressure |
| C3 | 1.6.4 | the nose's energy balance, with the heat-flux model's pulse through its typed port (B-C10 to B-C16, B-C41 to B-C45) | released (pull request #260); eleven met as tested, B-C11 short at one point |
| C4 | 1.6.5 | transient heat transfer in the skin, the struts and lithium, and the solids (B-C17 to B-C25, B-C49, B-C51) | released (pull request #273); B-C17 to B-C23, B-C49 met; B-C24 (b) short; B-C25 partly short |
| C5 | 1.6.6 | the thermostructural response: solids, the skin as a layered shell, the struts, tied (B-C26 to B-C32, B-C50 to B-C52) | released (pull request #284); B-C27 to B-C31, B-C50 met, B-C26 met where solved tightly; B-C32, B-C51 (structural), B-C52 (second part) short; C5b (inertia) called for |
| C6 | 1.6.7 | the coupled pulse and trains of pulses, two way inside the cathode, level 2 (B-C34 to B-C37, B-C46 to B-C48) | pull request #307; B-C34 to B-C37, B-C46 met, B-C48 met as tested; B-C47 short |
| C7 | 1.6.8 | design studies | not started |
| C8 | 1.6.9 | the demonstration | not started |

Decisions that the author has not yet made are worked on the document's working assumptions W1 to W47
(`sec:working-assumptions`), each a named parameter or option. The solid model rests on W8: the model as built, with its
assumed rows; the meshes also on W14, the threads as tied cylinders; the hydraulic network on W6, W7, W9, W10, W12, W21
and W22; the nose's energy balance on W3, W7, W9, W10, W11, W16, W17 and W23 to W25; the heat transfer also on W2, W4, W13, W15 and W26 to W30, with the author's R12 to R15; the structural response on W2, W6, W14, W15, W25, W27, W28 and W31 to W39; the coupled pulse and the trains on W3, W17, W18, W20 and W40 to W47, with R16.

## Short of a finished model

Geometry, discretization, the steady hydraulic network, the nose's energy balance, the transient heat transfer the quasi-static thermoelastic response (no inertia yet: C5b), and their coupling into one run with trains of pulses (level 2 a verification only). Version 2 awaits the author's review. The insert is a solid only as its envelope (its struts are a beam
network); the threads have no clearance, run-out or lead-in and the joints no seal; the assembly's paths are checked at
sampled positions. Tested on macOS arm64 only.

## Read more

- `README.md`,
  `PLAN.md`,
  `docs/development_plans/cathode_model/`
- Version 1.6.1, Version 1.6.2, Version 1.6.3, Version 1.6.4, Version 1.6.5, Version 1.6.6, Version 1.6.7, [Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md)
