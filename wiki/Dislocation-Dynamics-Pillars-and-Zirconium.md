# Dislocation dynamics: pillars and zirconium

Part of [Dislocation Dynamics](Dislocation-Dynamics.md). This page covers the pillar and zirconium work that came to
AIMMS-DD (`material_models/microstructure/discrete_DD/`) with release 0.4.3, and the march
options that came with it:

| Topic | What it is | Where |
|---|---|---|
| [The pillar standard](#the-pillar-standard) | one setup for every pillar simulation, on every machine and crystal (author, October 17, 2026) | `model/pillar_standard.py`, `simulations/PILLAR_STANDARD.md` |
| [Zirconium pillars in tension](#zirconium-pillars-in-tension-li-et-al-2023) | the B2 tension of Li, Po, Cui and Ghoniem (2023) at 298 and 923 K, under the standard | `studies/zirconium_pillar_tension.py` |
| [Zirconium cells and pillars](#zirconium-prismatic-slip-in-cells-and-pillars) | the critical resolved shear stress of prismatic slip against Akhtar and Teghtsoonian | `studies/zirconium_forest_hardening.py`, `studies/zirconium_pillar_ladder.py` |
| [The tungsten cross-slip law](#the-tungsten-cross-slip-law-and-the-real-clock) | a thermally activated law in the material file, drawn on the real clock | `parameters/tungsten_li2026.json`, `REACTIONS.cross_slip_clock` |
| [Relativistic drag and the population step](#relativistic-drag-and-the-population-step) | a smooth speed limit at the shear-wave speed, and a step set by a quantile of the vertex speeds | `MARCH.velocity_limit`, `MARCH.f_pop` |
| [Subcycling](#subcycling-of-the-near-group) | the two-group integrator of Sills, Aghaei and Cai (2016) | `MARCH.integrator = "subcycling"` |
| [Eigenstrain coupling](#eigenstrain-coupling-to-the-finite-elements) | the slipped area deposited on the engine's finite elements | `model/eigenstrain_coupling.py` |

No pillar or zirconium number on this page is a validated material property, and no pillar run under the standard
has been compared with either paper it follows. Each result is one seed unless stated.

**Sources.** `simulations/PILLAR_STANDARD.md` and `simulations/README.md` of the model; the reports
[`zirconium_cells_and_pillars.pdf`](../media/docs/Papers/crystal_plasticity_dislocation_dynamics/zirconium_cells_and_pillars.pdf)
and
[`zirconium_screw_cell_flow_stress.pdf`](../media/docs/Papers/crystal_plasticity_dislocation_dynamics/zirconium_screw_cell_flow_stress.pdf)
with their tables (`zirconium_cell_pillar_tables.tex`, `zirconium_screw_cell_tables.tex`), and
[`basic_plan_completion.pdf`](../media/docs/Papers/crystal_plasticity_dislocation_dynamics/basic_plan_completion.pdf)
(subcycling and eigenstrain coupling); `APPLICATION.md`; the study scripts in `studies/`; the tests in
`validation/tests/microstructure/discrete_DD/`.

## Where runs go

Every study and driver run writes outside the repository, in the user's projects folder (`AIMMS_PROJECTS`, default
`~/AIMMS_projects`; `backend/user_projects.py`): `<projects>/scratch/discrete_DD/runs/<timestamp>_<label>/` for a
run outside a project, `<projects>/<project>/runs/` for a project run. The folder layout is
`simulations/OUTPUT_SCHEME.md`. Build the C++ module once before any run:

```bash
.venv/Scripts/python -c "from material_models.microstructure.discrete_DD.model import simulation_driver; simulation_driver.build()"
```

## The pillar standard

Author's decision of October 17, 2026: every pillar simulation uses one setup. It started from the two zirconium
runs of that day (B2 tension at 298 and 923 K, Li et al. 2023) and was then applied to all pillars, tungsten
included. The numbers live in one place, `model/pillar_standard.py` (`STANDARD`, and `STUDY_DEFAULTS` for each
study); `simulations/PILLAR_STANDARD.md` explains them. Change both together, with the author's decision and date.

| Part | The standard |
|---|---|
| Body | a cylinder along the load (`DOMAIN.kind = "cylinder"`), height three diameters; diameter the case's (zirconium 1.5 µm, tungsten 1.0 µm) |
| Start | `MICROSTRUCTURE` entry `pillar_junction_network` (`model/pillar_microstructure.py`, any crystal): 1e13 m⁻² inside the body, half the line in built junctions (`junction_fraction` 0.5), junction lengths 200–800 b, arms 20–70° to the junction line, no junction end within 0.1 of the radius of the surface, the rest straight lines of random direction on every slip system, segments 0.8 × the longest (80 b) |
| Relaxation | unloaded, no cross slip, no nucleation, at 298 K; stop when over the last 500 steps the line length and the junction length inside the body each changed by less than 5 % of the line length; cap 5,000 steps, checked every 40 (`MARCH.relaxation_stop = "plateau"`) |
| March | Heun, fixed displacement of 6 b for the fastest vertex; segments 25–100 b; speed limit 0.1 of the shear-wave speed; core width 1 b; multipole far field beyond 400 b (dual tree, total-order transfer, order 4, opening 0.4); `force_max_intervals` 400 |
| Reactions | Frank's rule, `junction_mobility = "classified"`, `junction_unzipping = "bound_arms_hold"`, `junction_overlap = "by_crystal"`, capture radius and junction length 2 × the displacement (12 b), `endpoint` collision detection |
| Cross slip | thermally activated from the material file where it has a law (`zirconium_li2023`, `tungsten_li2026`); otherwise the stochastic rule of Kubin et al., whose three inputs the studies refuse to start without; the driving force excludes the chain's own segments (`cross_slip_force = "driving"`) |
| Surfaces | image stress by the engine's boundary elements, 24 elements around, renewed every 5 steps; surface nucleation where the material has a fitted law (tungsten: Li et al. 2026), none for zirconium |
| Loading | strain-rate control, an infinitely stiff machine, an elastic start at a stated stress below the first event |
| Output | pictures in the frozen display scheme, `latest.png` every 120 s, a movie of about 900 frames (`pillar_rotating.mp4`), restart files every 1,000 steps |

The two pillar studies, `studies/zirconium_pillar_tension.py` and `studies/micropillar_avalanches.py` (and through
it `studies/pillar_temperature_campaign.py`), take `--setup standard` by default: every option of the standard not
given on the command line takes the standard's value, an option given is kept, and `--no-image-stress` turns the
image stress off. `--setup earlier` gives each study's defaults from before October 17, to reproduce earlier runs.
A run records `setup_applied` and `setup_not_supported` in its `result.json`.

**The knot of collinear annihilations (fixed October 17).** The first two zirconium runs of the standard stalled
near 0.13 to 0.18 % strain: an $`a_1`$ line folded across the basal (001) and prismatic (010) planes was annihilated
again and again on the same stretch, until half the pillar's vertices sat in one place. Under
`junction_overlap = "refused"` (`by_crystal` in BCC and HCP crystals) a reaction that would annihilate is now
refused where an annihilated stretch of those loops already covers the line; from the 923 K restart at step 1,520
the runs then passed step 1,680 at 65 to 78 s per 40 steps. FCC runs (overlap `formed`) are unchanged.

**What the standard does not do.** The tungsten study draws no pictures of the relaxation; zirconium has no surface
nucleation; tungsten's cross-slip law is provisional; and no pillar run under the standard has been compared with
either paper. Until one is, a run under the standard is an exercise, not a validation.

Tests: `test_pillar_standard.py` (both studies take the standard; `--setup earlier` and a given option are kept;
the tungsten settings carry it; the driver's plateau relaxation stops while the `"steps"` relaxation stays the
earlier one) and `test_pillar_junction_network.py` (the built junctions obey Frank's rule and lie on their planes).

### Running the pillar cases

```bash
# zirconium, B2 tension (Li et al. 2023), under the standard
.venv/Scripts/python -m material_models.microstructure.discrete_DD.studies.zirconium_pillar_tension \
    --label li2023_B2_298K --temperature 298

# tungsten, [001] compression (Li et al. 2026): the temperature campaign, or one case
.venv/Scripts/python material_models/microstructure/discrete_DD/studies/pillar_temperature_campaign.py \
    --output ~/AIMMS_projects/scratch/discrete_DD/runs --label tungsten_pillar_standard \
    --temperatures 300 500 700 900 --at-a-time 2 --threads 8 --time-limit 50400
.venv/Scripts/python material_models/microstructure/discrete_DD/studies/micropillar_avalanches.py \
    --temperature 900 --strain-rate 2.67e-4 --start-stress 150 \
    --live-directory ~/AIMMS_projects/scratch/discrete_DD/runs/tungsten_900K
```

`--gather <campaign folder>` redraws a campaign's figure and table. The zirconium study defaults to
`--output-root <projects>/scratch/discrete_DD/runs`. The cases differ as follows (`PILLAR_STANDARD.md`, section 3):

| | Zirconium (`zirconium_pillar_tension.py`) | Tungsten (`pillar_temperature_campaign.py` → `micropillar_avalanches.py`) |
|---|---|---|
| Paper | Li, Po, Cui and Ghoniem, *Acta Mater.* 242 (2023) 118451 | Li, Lalani, Maron, Hixson, Wang, Ghoniem and Po (2026) |
| Material file | `zirconium_li2023` | `tungsten_li2026` |
| Pillar | 1.5 × 4.5 µm | 1.0 × 3.0 µm |
| Axis, sense | B2 (largest basal Schmid factor at a basal-to-prismatic ratio of 2), tension | [001], compression |
| Temperatures | 298, 923 K | 300–900 K |
| Rate | 500 s⁻¹ × 100 (the activated-clock factor, `--rate-scale`) | 2.67e-4 s⁻¹, with the quiescent jump between events |
| Elastic start | 60 MPa | 0.6 of the lower measured flow stress |
| Mobility | kink-pair, prismatic and basal (Table A1) | kink-pair (Po et al. 2016), screws captured within 10° |
| Stop | 0.6 % total strain (`--target-strain 0.006`) | the case's time limit |

From the notebook or the driver, the two tungsten presets `micropillar_900K` and `micropillar_900K_no_image` run the
900 K pillar of Li et al. (2026) for 300 steps with and without the image stress (a trial, not a result; they use
the driver's `micropillar_settings`, not the standard). In `simulations/run_simulation.ipynb` set `PRESET` in §4;
headless: `GSD_SIMULATION_PRESET=micropillar_900K` with `nbconvert --execute` as in `simulations/README.md`.

## Zirconium pillars in tension (Li et al. 2023)

`studies/zirconium_pillar_tension.py` repeats the set-up of Li, Po, Cui and Ghoniem (2023), section 2.2: a cylinder
1.5 µm across and 4.5 µm tall, the six $\langle a\rangle$ systems (prismatic and basal), lines at about 1e13 m⁻²,
relaxed at room temperature, then tension at 500 s⁻¹ along B2. It runs in chunks of the driver and records the
stress against the total strain, the yield stress at 0.2 % plastic strain, the basal slip fraction
$`f_B = \sum_{\rm basal}|\gamma| / \sum|\gamma|`$, the line by family, pictures and a movie. Under the standard it
starts from the junction network at 60 MPa, with thermally activated cross slip (the segment's prismatic-to-basal
barrier, 2.2 eV) and `--cross-slip-attempt clock`.

The paper's values, read from its figures by eye to about 2 MPa (`data/li2023_zirconium_pillar_results.json`):
yield stress at 0.2 % of 153, 139, 126 and 86 MPa at 298, 473, 623 and 923 K, and basal slip fractions of 0.14,
0.35, 0.70 and 0.90.

**What has been run.** On October 17, 2026 the 1.5 µm pillar met the relaxation stop at step 920 (8.5 minutes on 12
threads; the line shrank 8 % and the junction share rose from 3 to 10 %). The runs of the standard's march at 298
and 923 K, continued to October 18, are recorded in `simulations/README.md` beside the population-step repeats of
October 20 to 21 (below). The stresses of the standard's march at equal total strain:

| Total strain | 298 K stress (MPa) | 923 K stress (MPa) |
|---|---|---|
| 0.10 % | 78.8 | 77.2 |
| 0.15 % | 114.6 | 108.2 |
| 0.20 % | 146.9 | 136.3 |
| 0.27 % (298 K), 0.21 % (923 K) | 188.7 | 144.8 |

These runs stopped well before the paper's 0.6 %; no yield stress or basal fraction from them is compared with the
paper, and none is a validation.

## Zirconium prismatic slip in cells and pillars

Akhtar and Teghtsoonian measured the critical resolved shear stress of prismatic slip in zirconium single crystals
from 78 to 623 K. The two reports ask whether dislocation dynamics with a kink-pair law for the screws gives that
stress and its temperature dependence. The measured values were read from Figure 1(b) of Li et al. (2023), not from
the original paper (`data/zirconium_single_crystal_crss.json`):

| Temperature (K) | 78 | 196 | 294 | 424 | 523 | 623 |
|---|---|---|---|---|---|---|
| Measured (MPa) | 26.4 | 15.7 | 10.9 | 8.8 | 7.8 | 4.9 |
| Law of Li et al. (MPa) | 26.15 | 18.28 | 13.55 | 8.63 | 5.68 | 3.32 |
| Refitted law (MPa) | 26.35 | 15.5 | 10.49 | 6.2 | 4.1 | 2.54 |

The law's stresses are for one screw at the velocity of the tests ($1.19\times10^{-4}$ m/s). The kink-pair law is
$`v_s = \frac{\tau b}{B_k}\frac{w}{2h}\exp\!\left[-\frac{\Delta H_0}{k_BT}\left(1-(\tau/\tau_0)^p\right)^q\right]`$. Li et
al.'s parameters are $`\Delta H_0 = 2.3`$ eV, $`\tau_0 = 38.22`$ MPa, $p = 0.86$, $q = 1.69$ (`parameters/zirconium_li2023.json`).
The refitted law (`parameters/zirconium_akhtar_fit.json`: $`\Delta H_0 = 4.0`$ eV at the bound of its search,
$`\tau_0 = 52.9`$ MPa, $p = 0.5$, $q = 2.0$) was fitted to 78–424 K with 0.4 MPa added for the network. It is a
parameter set for these runs, not a measured one.

**Conditions.** $10^{12}$ m⁻² of line, 80 % straight screws of the three $\langle a\rangle$ vectors and 20 %
rectangular glide loops of 1–2 µm as a limited supply of edges; prismatic $\langle a\rangle$ slip (basal for cross
slip only); thermally activated cross slip (2.2 eV onto basal, 0.6 eV off it, 15.7 $b^3$); a 10° screw capture angle
(chosen); activated rates multiplied by 8,973 (the screw velocity at the reference rate of 150 s⁻¹ over that of the
tests); Heun at a fixed step of 20 b; ladders of held stresses, a level ending at rest or after 2,400 steps. The
cell is periodic, orthorhombic, about 4.9 µm; the pillar is 3.8 µm across and 11.4 µm tall with the image stress
(24 elements around).

**Results: flow stress at the reference rate (MPa).**

| Temperature | Body | Law | Law, one screw | Simulated | Measured | Plastic strain |
|---|---|---|---|---|---|---|
| 294 K | cell | Li et al. | 13.55 | 14.0 (interpolated) | 10.9 | 1.1e-04 |
| 78 K | cell | refitted | 26.35 | 27.0 (interpolated) | 26.4 | 8.9e-05 |
| 294 K | cell | refitted | 10.49 | 10.8 (interpolated) | 10.9 | 5.7e-05 |
| 623 K | cell | refitted | 2.54 | 4.3 (extrapolated) | 4.9 | 3.5e-05 |
| 78 K | pillar | refitted | 26.35 | < 16 (flows at every level) | 26.4 | 4.0e-05 |
| 294 K | pillar | refitted | 10.49 | < 6 (flows at every level) | 10.9 | 2.4e-05 |
| 623 K | pillar | refitted | 2.54 | < 1 (flows at every level) | 4.9 | 5.3e-06 |

What the runs show:

- **The cells reproduce their law plus a small network term**, 0.35 to 0.65 MPa. They rest below the law's stress
  after a microstrain of a few $10^{-6}$, and between 0.75 and 1 of the law's stress the waiting screws carry 75 to
  100 % of the strain rate at 78 and 294 K. With Li et al.'s law the cell is 3.1 MPa above the measurement at 294 K,
  all of it the law's own offset (2.6 MPa). With the refitted law the agreement at 78 and 294 K is built into the
  fit: a check of consistency, not a prediction.
- **At 623 K** the cell extrapolates to 4.3 MPa against 4.9 measured, but the screws carry a third of the strain or
  less, so the value is not a kink-pair flow stress.
- **Scaled and unscaled clocks agree.** The 294 K cell (Li et al.'s law), restarted at 14 MPa with the two-clock
  march at $1.67\times10^{-2}$ s⁻¹ and no rate scaled, flowed at 1.0 to 1.5 times the imposed rate while its stress
  drifted from 13.95 to 13.75 MPa: the first check of the activated-clock scaling on a network.
- **The pillars never come to rest.** They flow at every level (16 MPa at 78 K, 6 MPa at 294 K, 1 MPa at 623 K) on
  drag-limited mixed line next to screws whose ends lie on the free surface, while the waiting screws carry 3 to
  14 % of the strain. The report reads this as screw ends sliding along the surface, which has not been checked by
  following the surface vertices. The 623 K pillar broke down after 5,960 steps in a tangle of junction pieces
  (1,876 junction segments, 12 GB of memory, no step for three hours).
- **Cross slip** occurred zero times in every run: with Li et al.'s barriers its rate per 20 b of screw is about
  $10^{-21}$ s⁻¹ at 294 K, and the runs cover microseconds.

The report's list of improvements, in order: test the surface mechanism of the pillars and decide a surface law;
guard the march against a junction tangle; reach a measurable strain (the cells reach $10^{-4}$, a critical
resolved shear stress is measured near $2\times10^{-3}$); keep the screws below the saturation of the scaled clock;
a physically bounded law; the capture angle at 5 and 15°; more seeds and larger cells; the cross-slip barrier; a
temperature-dependent shear modulus and anisotropy. All of these are planned, none is done.

**How to run.** The cells are `studies/zirconium_forest_hardening.py --structure glide_loops` with a ladder
(`--stress-levels-MPa`, `--steps-per-level`, `--rest-ratio`), the kink-pair law (`--mobility kink_pair --material
zirconium_akhtar_fit` or `zirconium_li2023`, `--temperature`), the screw share (`--screw-line-fraction`), the capture
angle (`--screw-capture-angle`), the rate scaling (`--strain-rate`, `--experiment-strain-rate`,
`--experiment-density`, `--experiment-schmid`) and `--cross-slip thermally_activated`; `--march two_clock` gives the
two-clock march. The pillars are `studies/zirconium_pillar_ladder.py` (its finite-body twin; `--diameter`,
`--stress-levels-MPa`, `--material`, `--screw-line-fraction`, `--screw-capture-angle`, `--cross-slip`). The exact
command lines of the October runs are not tracked; the docstrings give the form, for example:

```bash
.venv/Scripts/python -m material_models.microstructure.discrete_DD.studies.zirconium_pillar_ladder \
    --label 294K_glide_loops_pillar_ladder --stress-levels-MPa 11 12 13 14 15 16 18
```

Both write under `<projects>/scratch/discrete_DD/runs/`. The report figures are regenerated from run folders by
`docs/Papers/crystal_plasticity_dislocation_dynamics/make_zirconium_cell_pillar_figures.py` and
`make_zirconium_screw_cell_figures.py`. Every run records who carried the strain rate (`model/carrier_share.py`:
`slow_share`, `saturated_share`, `rate_ratio`); a stress is a flow stress of the kink-pair mechanism only when that
share is near one at a rate ratio near one.

Tests: `test_carrier_share.py`, `test_two_clock_march.py`, `test_zirconium_prismatic_basal.py` (the parameters are
the paper's table, the law follows its curves, cross slip leaves the basal plane easily and enters it only over its
barrier), `test_zirconium_mobility.py`, `test_hexagonal_crystal.py`, `test_hexagonal_microstructure.py`,
`test_hexagonal_frame_and_glide_loops.py`.

## The tungsten cross-slip law and the real clock

From October 17, 2026 tungsten has a cross-slip law of its own, a `cross_slip` block in
`parameters/tungsten_li2026.json`, taken from the author's document *Tungsten_Cross_Slip_Kubin_Model.pdf* (sections
1, 2 and 5). A screw chain of length $L$ crosses to the {110} plane of its Burgers vector with the largest glide
force with probability $`P = 1-\exp(-\Gamma\,dt)`$ per draw, where

```math
\Gamma = \Gamma_0\,(L/L_0)\exp\!\left[-\max\!\left(0,\,V(\tau_{\rm ref}-\tau)\right)/(k_BT)\right].
```

| Parameter | Value | Note |
|---|---|---|
| $`\Gamma_0`$ | 1e11 s⁻¹ | assumed |
| $V$ | 20 $b^3$ = 0.4114 nm³ | with the document's $b$ = 0.274 nm; kept as a volume, so 20.40 $b^3$ of the file's $b$ |
| $`\Delta G_0 = V\tau_{\rm ref}`$ | 1.75 eV | so $`\tau_{\rm ref}`$ = 681.5 MPa |
| $`L_0`$ | 25 b | the kink width of the file's kink-pair law; the author's choice |
| experimental strain rate | 2.67e-4 s⁻¹ | the campaign's; at this rate the clock factor is one |

These are **provisional estimates, not a validated cross-slip law**: 1.75 eV and 20 $b^3$ come from thermally
activated screw mobility, not from measured cross slip. State them with every result.

**The real clock** (`REACTIONS.cross_slip_clock`). At 2.67e-4 s⁻¹ nearly all of a tungsten run's time passes in
quiescent jumps. `"steps"` (the default, every earlier run) draws over each step's length only; `"real"` adds one
draw per jump over its interval, with the forces of the jump's start plus half the jump's uniform load change. The
tungsten study uses `"real"` under the standard (`--cross-slip-clock`); `--cross-slip-attempt-rate` replaces the
file's $`\Gamma_0`$.

Tests: `test_cross_slip_clock.py` (a draw crosses with the probability of the law; a load shift is the stress it
adds; a jump draws once over its interval on the real clock; the clock is a named option; the tungsten law of the
material file) and `test_cross_slip.py`.

Note: the document *Tungsten_Cross_Slip_Kubin_Model.pdf* that the material file cites is not in the AIMMS
repository.

## Relativistic drag and the population step

Two march options of October 20, 2026 (`APPLICATION.md`, "Relativistic mobility and population displacement steps"):

- **`MARCH.velocity_limit = "relativistic"`** replaces the hard velocity cutoff by
  $`v = v_{\rm free}/\sqrt{1+|v_{\rm free}|^2/c_s^2}`$ after the glide constraints, the explicit solution of
  $`v = f\,v_{\rm free}`$ with $`f=\sqrt{1-|v|^2/c_s^2}`$. For a named material, $`c_s=\sqrt{\mu/\rho}`$. Specification and
  implementation: `model/mobility_laws/relativistic_drag.py` and `.h`.
- **`MARCH.f_pop`** selects the population displacement step. Among moving vertices the reference speed is the
  nearest-rank quantile $`\lceil f_{\rm pop}N\rceil-1`$; with $d$ = `MARCH.max_displacement`, $`dt = d/v_{\rm ref}`$
  and $`\Delta x_i = d\,v_i/\max(|v_i|, v_{\rm ref})`$: the selected vertex and every faster one move exactly $d$.
  It is a first-order step without Heun averaging. Specification: `model/population_step.py` and `.h`. It cannot
  be combined with the implicit integrator, `min_displacement`, adaptive strain stepping or the energy-work
  diagnostic.

The defaults (`velocity_limit = "hard"`, `f_pop = None`) keep the earlier march. In a driver run:

```python
from material_models.microstructure.discrete_DD.model import simulation_driver as driver
given = driver.micropillar_settings(material="zirconium_li2023", temperature=298., image_stress=False,
                                    displacement=10., velocity_limit="relativistic", f_pop=0.9)
cfg = driver.configure("reference", **given)
```

The pillar studies take them with `--velocity-limit relativistic --f-pop 0.9 --displacement 5
--speed-limit-fraction 1`; `studies/population_step_speed_study.py` ran the measurements.

**Measurements** (`simulations/README.md`, "Stepping method"; one seed, the relaxed 923 K zirconium pillar,
thermally activated cross slip, no image stress, multipole far field). Plastic strain at equal simulated time over
the reference (smooth speed law, Heun at 10 b):

| Method | at 5 / 8 / 10 ns | Steps to 10 ns |
|---|---|---|
| smooth + Heun, 10 b (reference) | 1 | 6,851 |
| hard cap 0.1 $`c_s`$ + Heun, 10 b | 0.91 / 0.93 / 0.93 | 699 |
| population 0.95, 10 b | 0.86 / – / 0.92 | 653 |
| population 0.90, 5 b | 0.92 / 0.94 / 0.94 | 522 |
| population 0.90, 10 b | 0.79 / 0.87 / 0.89 | 530 |
| population 0.90, 20 b | 0.77 / 0.82 / 0.86 | 480 (ran away after 28 ns) |
| population 0.75, 10 b | 0.67 / – / 0.77 | 347 |

In the overnight comparison in flow (October 20 to 21), the population step at 0.9 and 5 b gave the standard's
stress–strain curve within 1 to 3 % but was three to four times slower per unit of strain once the pillar flowed.
**The pillar standard is unchanged** (author, October 21, 2026); the method stays an option.

Test: `test_population_step.py` (population ranks and exact displacements, the force-balance factor, the compiled
mobility against the specification, the relativistic factor on both zirconium slip laws, the named material's
shear-wave speed, cycle closure and slip residual, a swept contact still stops the step).

## Subcycling of the near group

`MARCH.integrator = "subcycling"` (stage B9; C++ march, viscous drag) is the two-group scheme of Sills, Aghaei and
Cai (2016). At the start of a global step the forces split into a near group (the line tension and every pair within
`MARCH.short_range_radius`, with the applied stress) and a far group, which is held over the step; the near group is
integrated by Heun substeps, each accepted when its error is below `subcycle_tolerance` (the step tolerance by
default), at most `subcycle_max_substeps` (64). It runs in open space or a periodic cell.

**Measurement** (`basic_plan_completion.pdf`; the `periodic_forest` configuration, one seed, 105 segments, no
junctions formed, under shared load), to one simulated time:

| March | Steps | Substeps | Wall seconds | Plastic strain | Load ($\mu$) |
|---|---|---|---|---|---|
| fixed step, 10 b | 300 | 0 | 152 | 2.941e-05 | −6.558e-05 |
| subcycling, cap 10 b | 243 | 326 | 66 | 2.944e-05 | −6.568e-05 |
| subcycling, cap 20 b | 119 | 265 | 41 | 2.929e-05 | −6.527e-05 |
| subcycling, cap 40 b | 57 | 261 | 29 | 2.895e-05 | −6.437e-05 |

That is 2.3 to 5.2 times less wall time with the plastic strain within +0.1 to −1.6 %. This is one short trial on a
small cell, not evidence that subcycling is accurate or faster in a hardening run. **The author delayed its use on
October 9, 2026**; it is an option, not a default. In `physics.yaml` the `integrator` choices list `heun` and
`implicit_short_range` only; `"subcycling"` is accepted by the driver.

Test: `test_subcycling.py` (with the near group at the cutoff it is the Heun march to the bit; it sweeps area at the
Heun rate; it runs in a periodic cell; the options are validated).

## Eigenstrain coupling to the finite elements

Item M6 (stage B10): the slipped area of the loops is deposited on the engine's finite element space as an
eigenstrain, after the discrete–continuous model of Lemarchand, Devincre and Kubin (2001).
`LinearElasticity.set_eigenstrain` (`solvers/deterministic/pde/finite_elements/finite_element_method.py`) takes six
Voigt components per element. `model/eigenstrain_coupling.py` deposits loops, networks and swept areas
(`EigenstrainCoupling`: `deposit_loops`, `deposit_network`, `deposit_swept`) and solves a finite body twice on one
mesh, traction-free and with the segments' infinite-medium tractions, the difference being the image stress
(`EigenstrainImage`; `couple` hands it to the C++ march).

**Validation** (`basic_plan_completion.pdf`). An octagonal loop of radius 16 b in a 320 b box, the finite element
stress at 40 points against the segment stress kernel:

| Mesh | Element (b) | Unknowns | Largest error / largest stress | Correlation | Norm ratio |
|---|---|---|---|---|---|
| 8³ | 40 | 4,913 | 0.73 | 0.551 | 0.849 |
| 12³ | 27 | 15,625 | 0.54 | 0.849 | 0.951 |
| 16³ | 20 | 35,937 | 0.30 | 0.944 | 1.007 |
| 20³ | 16 | 68,921 | 0.26 | 0.973 | 1.014 |

In a pillar (radius 120 b, height 400 b, three loops of radius 40 b) the eigenstrain image agrees with the boundary
element image within 0.5 of the largest value with a correlation above 0.8, and the coupled stress reaches the
march. Not built: the short-range correction within one element of the lines, the deposition of open lines of a
periodic cell, and the use of the coupled stress in a run. **No run uses it.** See [Boundary Elements](Boundary-Elements.md)
for the image stress the pillars use.

Tests: `test_eigenstrain_coupling.py` (the swept area and the loop are one eigenstrain; a loop in a large box
recovers its stress as the mesh is refined; the pillar image agrees with the boundary elements and reaches the
march) and `validation/tests/solvers/deterministic/pde/test_finite_element_eigenstrain.py`.

See also: [Dislocation Dynamics: Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md),
[Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md),
[Dislocation Dynamics: Domain Decomposition](Dislocation-Dynamics-Domain-Decomposition.md),
[Polycrystal Plasticity](Mechanical-Properties.md), [Validation and Reports](Validation-and-Reports.md).
