# Bioresorbable zinc stents

A model of a bioresorbable zinc-alloy coronary stent that is deployed, carries the artery's load, corrodes, creeps and
resorbs, built entirely in AIMMS: a network of curved elasto-viscoplastic beam segments with fiber sections, corroded
fiber by fiber, calibrated by a resolved phase-field model of a crown and closed by Zn2+ transport in the arterial wall.

- **Plan:** on Overleaf (project `6aefa1b75d4ccedd238f6586`), the source of truth (decision Z5); its `.tex` and `.py`
  files are copied into `docs/development_plans/zinc_stent/source/`; the state of each step is in
  `docs/development_plans/zinc_stent/PLAN.md`.
- **Decisions Z1-Z8:** the class `material_models/bio_implants/` (revised 2026-11-08; first model `networks/zinc_stent_network/`); pure Zn, then Zn-2Cu-0.5Mn; the network model
  first with the phase-field crown as its calibration; a zinc parameter sheet of the dislocation-density material point;
  the plan as source of truth; no host finite-element code; curved beam segments with fiber sections in the printed
  lattice's architecture; a stent geometry generator with a vessel and lesion generator.
- **Releases:** steps 0 to 2 were 1.1.0 to 1.1.2 and steps 3 to 5 were 1.3.0 to 1.3.2; from step 6 on, step k is release 1.5.(k-6) (renumbered by the author, 2026-11-09).

## Zinc-rich alloy selection and deployment-rate limits

ZA7 of the alloy plan has begun with sourced property preparation: five named records, four checked temperatures and
an original elasticity/diffusion figure. Two published aggregate-table comparisons remain outside their declared band;
room/body-temperature lattice diffusion and the constitutive calibration remain gaps. The results are shared by the
active Overleaf manuscript, the alloy plan and the zinc mean-field paper. The next increment adds an opt-in fixed-grain C++ closure: 24 synthetic cases check the spacing cap and conservative boundary capture; 40 tests also check exact steel off-mode identity, all four glide laws, input refusal and the implicit tangent. The legacy C ABI parameter table and state layout remain unchanged. A further C++ study now certifies 969 orientation/resistance cases using explicitly constructed second-order pyramidal slip, with independent linear-programming and dual-work checks. It reports instantaneous work bounds; selecting a physical tube factor and calibrating grain-size effects remain open. These three increments are stage ZA7's part 1, released as 1.18.8 on 2026-12-04 (ZA-D17). Part 2, the base set of pure zinc, is release 1.18.9: its method and criteria are in the plan's draft 40, written before its runs; today it rests on one pure-zinc tensile curve (Zeng et al. 2025). Built for review (draft 41): the base set Z1 meets the strengths and the uniform strain of that curve but misses its first point (14 %) and depends on the assumed pipe-diffusion energy and boundary capture, so by the rule it is named and not adopted; the papers that would make it a calibration are listed in the plan.

The five-element zinc-rich assessment extends the Zn–Cu–Li corner to Mn and Ti. It provides phase maps, isopleths, freezing ranges and precipitation driving forces. Phase amounts require crystallographic molar volumes before they can be used as volume fractions. [Thermodynamic formulation and data limits](Theory-Phase-Equilibria-and-Solidification.md)

For the scaffold, the rate-dependent fiber law permits Armstrong–Frederick back stress during crimp reversal. The optional failure table resolves failure strain by plastic strain rate and temperature. A failed fiber carries no subsequent load. Demonstrating the update numerically is separate from establishing balloon-expansion survival; the revision-3 requirement depends on tube-test data. PR #313, PR #316, PR #409

## Revision 3: the pediatric pulmonary-artery scaffold (2026-11-14; steps 0 and 1 built in 1.10.0 and 1.10.1)

The plan's revision 3 (`sec:revision-3` of the Overleaf plan) retargets it to a balloon-expandable zinc scaffold for
pediatric branch pulmonary-artery stenosis, coarctation the second indication, to the requirements of ZanoMed Inc.: a
crimped outer diameter of at most 1.73 mm (5 Fr), 6, 8 and 10 mm each over-expandable by 1 mm (a diameter ratio of up to
6.9), survival of balloon expansion at the deployment rate, support for about 6 months and fracture of the most strained
hinge of each ring between 6 and 9 months, in a growing vessel, over the alloy space Zn-Li-Cu-Mn-Ti with TiC. Decisions
Z9 to Z17; ten steps on the minor 1.10, the deployment go/no-go first (step 1: rate- and temperature-dependent flow and
failure with crimp reversal); benchmarks B-Z21 to B-Z31. ZanoMed's test data and explants stay outside the repository.
Revision 2 below is built and stays the base.

| Step | Release | Content | Gate (fixed before the runs) | State |
|---|---|---|---|---|
| 0 | 1.10.0 | Requirements as numbered gates (`tab:pediatric-requirements`); the register of ZanoMed's inputs; the pediatric PA data set from the literature (`sec:pediatric-vessel`); the proposal and pitch | every requirement traced | done (Version 1.10.0): the gates `tab:pediatric-gates`, all "cannot certify" at step 0; R2 traced to B-Z23; the register P01-P27; the PA data set, 49 values and 11 gaps |
| 1 | 1.10.1 | Rate- and temperature-dependent flow, failure strain and crimp reversal, 1e-4 to 1 s^-1 at 23 and 37 C (`sec:rate-failure-law`, `eq:failure-strain-plan`), calibrated to ZanoMed's tube tests | B-Z21, B-Z22; R4 go/no-go | done (1.10.1): `sec:revision-3-step-1`; the power law's back stress (`eq:power-law-backstress`), the failure strain as a table of the tests (`eq:failure-strain-table`, `eq:fiber-failure`), the crimp path (`eq:crimp-path`), R4's operators (`sec:r4-operators`); B-Z22 met on synthetic sets; B-Z21 waits for P07, P08; R4 "cannot certify" (Version 1.10.1) |
| 2 | 1.10.2 | Pediatric designs (6, 8, 10 mm, +1 mm) and deployment: expansion ratio up to 6.9 from a crimp of at most 1.6 mm, the balloon from its compliance chart with the inflation rate (`sec:balloon-law`) | B-Z23, B-Z24 (held-out rings) | planned |
| 3 | 1.10.3 | The alloy phase chain: Ti-Zn and the zinc-rich corner of Zn-Li-Cu-Mn-Ti, phase fractions, TiC, microstructure to parameters (`sec:alloy-space`) | B-Z25 | planned |
| 4 | 1.10.4 | The pediatric PA: distensibility, pulsatile diameter change, respiration, growth; recoil creep before coverage (`sec:pediatric-vessel`) | B-Z26 | planned |
| 5 | 1.10.5 | Corrosion on two faces with coverage time, microgalvanic coupling per phase (TiC a possible cathode), products and pH, strain-assisted dissolution, ASTM F3268 kinetics; Zn, Li, Cu, Mn release (`sec:pediatric-corrosion`) | B-Z27 | planned |
| 6 | 1.10.6 | Corrosion fatigue with a cycle jump over 25 to 55 million cycles with the growth displacement (`sec:corrosion-fatigue`) | B-Z28 (R5, R6) | planned |
| 7 | 1.10.7 | Monte Carlo spread of the hinge fracture times per ring, probability of the 6 to 9 month window (`sec:fracture-spread`) | B-Z29 | planned |
| 8 | 1.10.8 | Storage aging and EtO, ion dose per kg from 1.5 kg and overlapping stents, re-dilation (`sec:pediatric-predictions`) | B-Z30 | planned |
| 9 | 1.10.9 | Blind prediction of the explants, the model card, the pediatric request (`sec:pediatric-validation`) | B-Z31 | planned |

### Step 0 (release 1.10.0)

ZanoMed's seven requirements are gates fixed before any run (`tab:pediatric-gates`; data in
`material_models/networks/zinc_stent_network/requirements/`, code in
`material_models/networks/zinc_stent_network/model/pediatric_scaffold_requirements.py`): a gate with no record, a gap among its inputs or an
unresolved criterion is "cannot certify" (`eq:pediatric-certify-rule`), so all seven are "cannot certify" until the later
steps run. Every requirement is traced to a step and a benchmark by a test that reads the plan's tables. The register of
ZanoMed's inputs (P01 to P27: 7 supplied, 13 awaited, 2 held out, 5 open) names what each gate rests on; the partner's data
stay outside the repository. The pediatric PA data set is the vessel `pediatric_pulmonary_artery` of the data set
`biodegradable_metals`: 49 values (the branch PA diameters of 69 children by body surface area, the RPA's pulsatile area
change, adults' distension labeled, stenosis diameters and gradients before and after dilation in children, strut coverage
in rabbit PAs, heart and respiratory rates by age) and 11 gaps, from seven CC BY papers. See Version 1.10.0.

### Step 1 (release 1.10.1)

Rate-dependent flow, failure and crimp reversal (`sec:revision-3-step-1`). ZanoMed's tube tests are awaited, so the step
builds and verifies the machinery on synthetic parameter sets (labeled; none is a zinc value): the power law gains an
Armstrong-Frederick back stress (the Bauschinger effect of the crimp's reversal), any fiber law a failure strain read from a
table of the tests over strain rate and temperature (a fiber failing when its damage reaches 1 and passing its load on), a
hinge fiber is driven through the crimp and the expansion, and R4 is judged on records. B-Z22 is met in every part; B-Z21
waits for the tube tests; R4 and every other gate are "cannot certify". The author accepted the gates' three readings and
added the two non-commercial papers of step 0 to the literature folder. See Version 1.10.1.

## The zinc alloy development plan (2026-11-25; stages ZA0 to ZA7 part 1 built in 1.18.0 to 1.18.8)

A second plan in the same Overleaf project, `zinc_alloy_development_plan.tex` (labels `za-`, draft 5, `4be8778`): choosing
the alloy by computation, to ZanoMed's Objective 3. The alloy space is Zn-Li-Cu-Mn-Ti, in three states (no Ti, alloyed
Ti, TiC nanoparticles of 50 to 150 nm); the screen returns two base compositions for eighteen heats.

- **Part I, the microstructure:** the thermodynamics of the five-component zinc-rich corner (phase diagrams, phase
  fractions, thermodynamic properties), solidification without and with TiC particles, and the grain structure through
  homogenization, extrusion and drawing, each on the model that owns its physics (`phase_equilibria`,
  `polycrystal_grain_dynamics`), as opt-in options.
- **Part II, the mechanical behavior:** the mean-field dislocation-density model modified for zinc alloys (grain size,
  grain-boundary sliding, particles, solutes, the orientation factor of hexagonal zinc), for tension from 1e-4 to 1 /s
  at 23 and 37 C with crimp reversal, creep at 37 C and fatigue; calibrated on the open literature, then compared with
  ZanoMed's heats. Its physics is published in a paper of its own (`zinc_mean_field_paper/` of the project).
- **Stages:** ZA0 to ZA11, releases 1.18.0 to 1.18.11. No new material class and no new model.
- **Stage ZA4b (1.18.5):** Cu-Zn repaired from Liang et al. (2015): 425 degC and 2.7 at.% Cu in (Zn), as measured;
  dilute copper's growth restriction 2.1 K/wt% (0.56 before); ZA2 to ZA4 run again; the earlier corner a named
  alternative.
- **Stage ZA4 (1.18.4):** solidification with TiC: grains on a measured particle size distribution (free growth,
  recalescence), the potency a gap; capture not predicted; the grain size rests on the largest particles and is
  indicative.
- **Stage ZA3 (1.18.3):** the lever and Scheil-Gulliver paths of the five-element corner through the description
  port; the primary solid over the space (MnZn13 at 1 wt% Mn: coarse primary particles at the top of the Mn range;
  TiZn16, epsilon and beta LiZn4 where Ti, Cu or Li are high); the growth restriction Q equal to its dilute sum within
  1e-4 (lithium dominates); Cu-Li's printed liquid moves the liquidus by at most 0.11 K. Zn-1Mn lies at the eutectic of
  zinc and MnZn13. Back diffusion waits for the solutes' diffusivities in solid zinc.
- **Stage ZA2 (1.18.2):** the corner's phase-fraction maps over any two additions, six isopleths, liquidus,
  solidus, freezing range, primary solid, latent heats and the driving forces for precipitation from a
  supersaturated (Zn); volume fractions from published crystal cells (refused where a phase has none, as MnZn13);
  TiC inert in the melt (a bound with carbon insoluble: at most 0.084 mass ppm Ti). Mass balance, Gibbs-Duhem and
  the binaries' invariants met, but for a 0.05 K shift of the Cu-Zn eutectic through the corner's one zinc; the
  ternary compound tau of the measured Zn-Cu-Ti corner is not in the description.
- **Stage ZA1 (1.18.1):** titanium as an element and a temperature factor on an interaction (opt-in); the registers
  of Ti-Zn (Liang et al. 2019; eight invariants within 0.046 K), Mn-Zn (from the authors' data file of Li et al.
  2022, the printed table being unusable; fourteen reactions within 0.43 K), Cu-Ti and Mn-Ti (met), Cu-Mn (near)
  and Cu-Li (as printed; a gap of the corner); and the five-element zinc-rich corner, on which the alloy space now
  computes manganese and titanium. Without them every result is release 1.2.17's, bit for bit (B-ZA03).
- **Stage ZA0 (1.18.0):** the register of sources and gaps (`docs/development_plans/zinc_alloy/`), the first literature
  data files (`mean_field_dislocation_density/data/zinc_alloys/literature/`), Ti-Zn as printed
  (`computed_phase_diagrams/parameters/transcriptions/`), the report's skeleton. Nothing is computed yet.
- **ZA5 (1.18.6), ZA6 (1.18.7), ZA7 part 1 (1.18.8):** released 2026-12-04; ZA7 part 2 is 1.18.9.
- **ZA8 part 1 (1.18.10, built for review):** grain-boundary sliding is an opt-in addition of the shared update; the
  extruded Zn-Li alloys of Zhu et al. are fitted with it. One set gives the three alloys one strength and lets sliding
  carry all their creep, so the set Z2 is named and not adopted; ZA7 closed by the author's decision ZA-D18. Part 2 adds a
  Hall-Petch term (ZA-D19): the set Z3 fits the alloys' tension and predicts the held-out alloy's strengths within 2 %, but
  leaves all creep to the sliding; Z3 is named and not adopted. Part 3 (ZA-D20) gives zinc the climb-controlled glide: the
  set Z4 keeps Z3's strength and makes the climb fast, so the sliding still carries all creep; Z4 is named and not adopted. Part 4 (ZA-D21) makes the boundary's
  resistance thermally activated: the set Z5 has a rate-dependent strength and the coarse alloy creeps partly by glide;
  Z5 is named and not adopted. ZA8 is closed at part 4 (ZA-D22): no set adopted, Z5 the start of a later fit, the
  tensile strength also read to the measured uniform strain (met by Z5; its yields are not).

### ZA5 (release 1.18.6, released 2026-12-04) and ZA6 (1.18.7)

The processing study now records eight equilibrium diagrams, directional copper homogenization times and
far-extrapolated lattice diffusion distances in storage. Three published as-rolled grain sizes meet the predeclared
one-sided Zener bound; none was fitted. The held-out 2024 alloy's post-rolling particle diameter is a transfer assumption.

There are 32 checked `alloy_microstructure_state/1` payloads, with metal phase fractions and a separate inert input TiC
population. Twelve states omit beta-LiZn4 volume fractions because its cell is unknown; the missing-volume checks
remain strict expected failures. The forming route and grain-size distribution remain gaps. The pinning study is complete: all eight cases are still growing at the fixed time limit,
so no limiting-size fit is supported. Movie C ends at 99.865% solid, with its endpoint and copper-inventory misses retained. Movie B's exact replay is complete and verified; its verified 30-second movie is available. The additional 3D Movie B has a quarter cutaway and rotates slowly through 120 degrees, using the same verified states. Its captions give the recorded inputs and explicitly identify unspecified alloy chemistry and uncalibrated physical temperature. Draft 36 of the Overleaf zinc alloy plan records the results and limitations.

### Separate zinc nanoparticle manuscript and simulation plan

The author's request of 30 November 2026 is developed in **The Influence of Nano-particles on the Grain Structure of Cast Zinc Alloys**, a separate manuscript in the same Overleaf project. Select `zinc_nanoparticle_grain_structure/manuscript.tex` as the main document; `simulation_plan.tex` is the companion plan. The source copy and reproduction instructions are in `docs/development_plans/zinc_stent/source/zinc_nanoparticle_grain_structure/`.

The six requested sections contain the literature review, proposed energy-based model and numerical method, experimental comparison/identifiability register, analytical reference results, planned processing/composition studies, conclusions and references. Zeng2025's reference is after hot rolling. The first C++ single-contact stage completed 162 dimensionless cases: 9 pinned, 117 co-migrating, 27 detached and 9 marginal. Its maximum relative energy-balance defect is 3.882e-8. Exact restart, analytical force/motion limits and the numerical regression are tested. The new regime plot and source/result hashes are in the manuscript folder. Resolved 3D particle coupling and physical calibration remain pending; the earlier two-point analytical benchmark has a 14.3% retrospective error at the published higher-fraction point. The 1-2% cases, mobile-particle mechanism tests, adequate-domain checks and compute gates are fixed in the companion plan. This separate study retains the recorded ZA5 results and misses.

The animation production plan is `zinc_nanoparticle_grain_structure/animation_plan.tex` in the same Overleaf project. It defines eight groups and ten 60-second clips, beginning with the completed local contact mechanisms and mobility/drive map films. Later films cover resolved 3D contact, 1-2% grain stability, particle size/dispersion, separate process stages, composition and experimental agreement. Spatial films retain the quarter cutaway, slow 120-degree turn, black TiC and on-frame inputs/units. The first two local films have now been produced from verified observation histories, with full decode checks and tracked native data/frame maps. Each is 60 seconds at 1080p/30 fps. They show dimensionless contact verification; physical Zn/TiC kinetics and full 3D coupling remain pending. See [Animations](Animations.md) for the movies.

**Update, 1 December 2026:** a resolved axisymmetric surface/sphere stage now completes 21 mesh/time/cutoff
trajectories. The finest force error is 0.02217%, maximum uncorrected energy defect 2.459e-6 and two-grain
partition residual 1.448e-16. Its third movie, `resolved_annular_contact.mp4`, is complete and fully decoded
(60 s, 1080p/30 fps), with native histories, frame maps, quarter cutaway and a 120-degree turn. The Overleaf
manuscript contains the new methods, endpoint/convergence tables and original scientific figure. The stage
is restricted to axisymmetry; the general grain network, bulk tests and physical calibration remain open.
Three of ten clips are complete; the seven M4--M8 clips remain unproduced. The existing ZA5 misses are retained.

## Steps (revision 2, built)

| Step | Release | Content | State |
|---|---|---|---|
| 0 | 1.1.0 | The data set `biodegradable_metals` of the materials database, and the plan corrected from its sources | done |
| 1 | 1.1.1 | Stent geometry generator; vessel and lesion generator (B-Z01, B-Z02) | done |
| 2 | 1.1.2 | Curved beam kernel (B-Z03, B-Z04), the `networks/zinc_stent_network` model under inflation pressure and its report | done |
| 3 | 1.3.0 | Viscoplastic fiber laws on straight and curved segments and the zinc parameter sheet (B-Z05; B-Z14, B-Z15 skipped: papers not in the project) | done |
| 4 | 1.3.1 | Crimping, expansion and recoil with contact cylinders and the artery law; graded crown meshes (check ii met); B-Z08 met, B-Z09 short | done |
| 5 | 1.3.2 | The fiber corrosion state and Grogan's law, its ports; B-Z07 short (order 1.000, the central disk), B-Z06 (A1), (B1) met, (A2) short, (B2) partly short; B-Z10 moved to step 6 | done |
| 6 | 1.5.0 | The corrosion march, the radial probe, preferential erosion, numerical guards; B-Z11 met, B-Z12 met through breakage, B-Z10 short, B-Z06 (B2') short at 37 %; open: mechanism stops of the pitting and M_f marches, the unconverged probes | done |
| 7 | 1.5.1 | The resolved crown model (Track B, `continua/zinc_crown_phase_field`): KKS dissolution with ion transport, Gutman's mechanochemistry from the staggered solid, a product layer; the bridge to the corrosion law; B-Z16 met, B-Z17 (reduced) short; open: the crack field, grain and particle seeding | done |
| 8 | 1.5.2 | The calibration on zinc (`model_optimizer`): pure zinc's k_U(wall_matrix) 1.096e-4 /h from Bowen et al.'s wires (W met), the Zn-2Cu-0.5Mn k_U 1.315e-4 /h from the porcine residual volume (S met), the support short (S4: no strut breaks before 3.135 y under uniform corrosion); the fits in the data set and its corrosion law sheet; B-Z13 short on (S4) | done |
| 9 | 1.5.3 | Zn2+ in the arterial wall: the model `arterial_zinc_transport` (transport with binding, products, the Robin lumen with the neointima, the ledger, threshold volumes) and its ports to the network; B-Z18 met, B-Z19 met for the part built | done |
| 10 | 1.5.4 | The coupled life study and the design sweep: the corroding network in the loop with the transport (`CorrodingStentNetwork`, `eq:coverage-rule`), the held probe, B-Z20, nine designs one at a time ranked by `eq:design-rank` | B-Z19 with the network met; B-Z20 short (the alloy's mechanics are gaps; surrogate 79.5 kPa, RC 2.05 %); Pareto set pure zinc, baseline, six crowns, the two thicknesses |
| 11 | 1.5.5, 1.5.6 | The model card, the request's gates (`sec:request-gates`), two candidates, the `stent_design` tools and the request through the orchestrator | phase-6 gates: no record gate failed; no design certified (scaffolding cannot be certified for any design; resorption certified not met for four at 1.5.5; since 1.5.6, by the author's decision, the law beyond its data is a gap and every verdict is "cannot certify"); the alloy at 0.085 mm meets both as run; the exchange scripted | done |

## The data set (step 0)

`material_models/database/biodegradable_metals/`: pure Zn, Zn-2Cu-0.5Mn, Zn-0.1Li and released Zn2+, and 17 laws of the
plan at their labels (Grogan et al.'s damage law with its Table 3, the recession speed, Gutman's factor in Lin and
Ruan's form and in the form attributed to Kovacevic et al., the film law, Nguyen et al.'s molar density, the pit-to-crack
ratio, the power-law viscoplastic law). Each row carries a value, a unit, a range, a source (page and table, figure or
equation) and a basis (measured, reviewed, calibrated, computed, tabulated, derived, quoted, assumed, missing). 88 rows
of the materials (55 values, 33 gaps) and 54 law parameters (38 values, 16 gaps). The gaps (flow curves at several
rates, creep rates, the alloys' elastic constants, aging, zinc's `c_sat`, the film parameters, the corrosion rate per
environment) are entered as gaps and listed by the tool `list_gaps`; nothing is invented. Five tools and an MCP server
(`python -m aimms.materials.data.biodegradable_metals.mcp_server`) serve it.

## The stent geometry generator (step 1)

`geometry/generators/stent/` is the author's generator, ported and held equal to the author's code at the synced
Overleaf commit, with what the plan adds:

```python
from aimms.geometry.generators import stent as st
s = st.ring_and_link(radius=1.5, n_rings=8, n_crowns=9, waveform="u_bend", connection="peak_to_valley", link_every=3)
print(st.classify(s)["design_map_path"])          # sequential rings / open cell / periodic peak-to-valley
segmented = st.segment_stent(s, section="rectangle")
network = st.to_embedded_network(segmented)        # frames, curvatures, sections, node zones as labels
lattice = st.to_lattice_geometry(segmented)        # the printed lattice's march runs on it
```

- **Sections:** `"rectangle"` (default), `"rounded_rectangle"`, `"circle"`, `"ellipse"`, `"trapezoid"`
  (`tab:section-profiles`).
- **Vessel:** `Artery(lumen_radius, intima, media, adventitia, Lesion(profile, severity, length, ...))` with the
  profiles `"cosine"`, `"gaussian"` and `"asymmetric"`.
- **Braids:** `wire_diameter` is 2r; the author's default 0.065 is Zaccaria's radius, so a Wallstent needs 0.13.

## The curved beam kernel (step 2)

`solvers/deterministic/nonlinear/network_equilibrium/curved_beam.hpp` and `.../ligament_network/curved_ligament.hpp`
(module `ligament_kernels`): a three-node, geometrically exact element on the exact reference arc, the rotation
interpolated objectively from the reference triad (Crisfield and Jelenic), fiber sections with the Winkler correction
and the logarithmic strain (elastic or J2), tangents by hyper-dual numbers; the polyline route on the same input; a
follower pressure q = p b (`"plane_normal"`, `"cylinder_normal"`). Opt-in: a network without curved segments assembles
as before. B-Z03: fourth order to the closed forms of curved bars derived in the plan; B-Z04: the curved element and
the polyline agree to 1e-7. Not supported on curved segments yet: contact, arc length with a follower load, damage,
failure, the thermal state.

## The stent network under inflation pressure (step 2b)

`material_models/networks/zinc_stent_network/` (plan `sec:inflation`):

```python
from material_models.networks.zinc_stent_network.model import simulation_driver as d
cfg = d.configure("reference", STENT={"design": "u_bend_closed_cell"}, SECTION={"profile": "rectangle"})
out = d.create_output(cfg); result = d.run(cfg, out); out.finish(d.gather(cfg, result, out))
```

- **Designs:** `"sinusoidal_ring_and_link"`, `"u_bend_closed_cell"`, `"helical"`, `"diamond_lattice"`, `"closed_ring"`.
- **Sections:** the menu of step 1, `"rectangle"` by default; the load acts on the luminal width (w, d, 2a or w_i).
- **Material:** pure zinc from the step 0 data set, `"j2_voce"` (Voce constants derived from the yield range, the lower end
  of the tensile strength and an assumed uniform elongation; Poisson's ratio assumed) or `"elastic"`.
- **Load and supports:** a follower pressure on the struts' luminal faces; three supports a third of a turn apart, each
  tied radially and held axially (statically determinate); load control with halving; at a limit the ramp stops (the
  default; the opt-in `"jump"` can reach unphysical states without contact).
- **Results (four elements per segment):** the sinusoidal design stops at its limit, 0.157 MPa on the struts; the U-bend
  closed cell reaches D = 4.51 mm at 0.225 MPa; the helical band its limit at 0.078 MPa; the diamond lattice D = 4.50 mm
  at 1.83 MPa. The crowns' peak plastic strain is not converged under refinement (25 % between the finest meshes against
  the 5 % criterion): the plastic strains are lower bounds. Hoop strains and limit pressures converge.
- **Report:** [`docs/Papers/zinc_stent_network/zinc_stent_network_report.pdf`](../media/docs/Papers/zinc_stent_network/zinc_stent_network_report.pdf).

## The fiber laws (step 3)

`solvers/deterministic/nonlinear/ligament_network/fiber_viscoplasticity.hpp`: one interface (`eq:fiber-law-interface`)
for the fibers of straight and curved segments, the law chosen by name: `"j2_voce"` (rate independent, unchanged),
`"power_law_viscoplastic"` (p' = epsdot_0 (sigma_eq / s)^(1/m), s' = h (1 - s / s_sat) p' - (s - s_0) / t_r),
`"dislocation_density"` (the material point of `solvers/deterministic/nonlinear/material_point_update/` per fiber), and
KJMA aging raising the strength. Backward Euler with consistent tangents; opt-in per segment, with the network's time
step (`set_time_step`, or the march's `time_rate`, which follows every halved increment). The zinc parameter sheet
(`material_models/database/biodegradable_metals/data/fiber_law_sheets.yaml`, `tab:zinc-fiber-laws`): E from its row;
sigma_y, Q and b derived (`eq:zinc-voce`); Poisson's ratio, the uniform elongation (an upper bound, so the hardening a
lower bound) and the absence of kinematic hardening assumed; every rate, creep, dislocation-density and aging parameter a
gap with no default. B-Z05 met; B-Z14 and B-Z15 skip until Zhu et al. 2019 and Mostaed et al. 2020 are supplied.

## Deployment against the artery (step 4)

- **Contact** (`solvers/deterministic/nonlinear/ligament_network/cylinder_contact.hpp`): centerline points (vertices or
  Gauss sections, also of curved elements) meet cylinders about the axis by a frictionless penalty with its consistent
  tangent; a rigid cylinder moves by displacement control (`set_master_path`), a deformable one is the lumen of a wall.
- **The artery** (`model/artery_law.py`, `tab:artery-ogden`): slices of an incompressible Ogden tube in plane strain,
  Wiesent et al.'s intima, media, adventitia and plaque; each slice's lumen a free master. Local: no prolapse between
  struts, no axial strain.
- **The protocol** (`model/deployment.py`): crimp 4.0 to 1.2 mm over the 0.8 mm catheter, retract, expand in the artery,
  recoil; the outer diameter, acute recoil, foreshortening, dogboning and the largest plastic strain at every increment.

```python
from material_models.networks.zinc_stent_network.studies import deployment_cases as dc
from material_models.networks.zinc_stent_network.model import artery_law as al, deployment as dp
stent, sn, supports = dc.zinc_network()
artery = al.artery_slices(al.artery_table(), -1.0, stent.length + 1.0, 29, "none")
result = dp.deploy(sn, artery_slices=artery, supports=supports, target_radius=1.4)
print(result.properties["acute_recoil"])            # 0.097
```

- **Graded crown meshes** (`grading="geometric"`, `eq:graded-mesh`): check ii of step 2 met, 2.3 % against 5 %.
- **B-Z08:** a crown of the network against the MFEM continuum (bindings now in `solvers/deterministic/pde/elastoplastic/`):
  elastic within 1.7 % of the converged continuum; the forces part at a crown strain of 0.6 % and beyond 43 %.
- **B-Z09:** Wiesent et al.'s chevron design (`geometry/generators/stent/chevron.py`) in their 316L (stated, and read
  from their Fig. 3): expanded 2.799 mm (2.77, met), recoiled 1.370 mm (2.39), recoil 51 % (13.8 %): **short**, released
  as short. The slice law's plaque, with no axial strain, needs about 37 MPa where their 3D plaque carries 7.1 MPa; a
  plaque law with free axial stretch and B-Z09 without the plaque are a later item.
- **The zinc case:** the sinusoidal design recoils 9.7 % in the healthy artery; its largest crown strain, 1.05, is outside
  the model's verified range.

## Corrosion of the fibers (step 5)

- **The state** (`solvers/deterministic/nonlinear/ligament_network/fiber_corrosion.hpp`, opt-in): per fiber of every Gauss
  section the damage D, the pitting factor (uniform, or Weibull from a seeded generator, inherited by the neighbors of a
  lost fiber), the exposure and the face (luminal, abluminal, side) with its environment; the rate
  delta_U / l_f lambda k_U(env) M_f g_film; the interval lets no D grow by more than 0.05; a section with no fiber left
  breaks its element; the fiber's response is multiplied by (1 - D).
- **Ports** (`model/stent_corrosion.py`): `corrosion_law_parameters/1` in, `face_zinc_release/1` out (mol per face),
  `face_environment/1` relabeling.
- **Structured cells**: a corroding stent is built with `fiber_mesh="grid"` (or `"polar"`) and the length `"face_depth"`,
  on which a flat front recedes at v_U; the triangles of the default mesh recede at 0.75 to 1.36 of v_U.
- **Tie-free fiber mesh and the stop for consumed metal** (2026-11-16, pull request #326, `sec:platform-robust-locks`):
  the default triangle mesh of a fiber section is free of co-circular ties (`eq:fiber-mesh-offsets`,
  `eq:fiber-mesh-margin`), and the corrosion march stops when the metal left is at most 1e-12 of the volume
  (`eq:metal-consumed`), so the ring march stops at 913.125 days on every platform. The stent's locks that depend on the
  mesh were made again on macOS arm64 (B-Z08's network stiffness 20.153 to 20.092 N/mm, still met; B-Z20 still short);
  see Locked references.
- **B-Z07: short** (order 1.000 over the run against 1.95 to 2.05, the central disk; r >= r0/2 orders 1.92-1.98 observed).
- **B-Z06** against Grogan et al.: (A1) 0.4273 %/h against 0.45 (met); (B1) within 6.8 MPa (met); (A2) short: Table 3's
  pitting k_U runs 9.4 times faster than their Fig. 5 under their equations as written (k_U/9.4 a labeled fit); (B2)
  partly short: the net-section strength is an upper bound.

## The corrosion march (step 6)

- **The march** (`model/corrosion_march.py`): a deployed stent held at the artery's load, Lie splitting between the
  equilibrium (the fast step, with a damage continuation) and one corrosion interval (the slow step); broken elements leave
  the assembly, their contact points lose their length, isolated pieces and pieces without the three supports are held, and
  the rest re-equilibrates. Measures at every output: mass loss, lumen and inner diameters, recoil (Grogan et al.'s Eq. 7),
  broken elements, the ledger and `face_zinc_release/1`.
- **The radial probe:** a crush of the stent alone on a saved copy of the state; strength and stiffness; the loss of
  scaffolding by strength (below half) and by recoil (above 10 %).
- **Preferential erosion:** face environments, M_f, thin sections from the irregularity field, pitting per fiber, per segment
  or correlated along the strut.
- **Guards** (numerical, opt-in): a breakage threshold eps_b = 1e-4 (its study kept 1e-4), the rigid-body test per piece.
- **Results:** B-Z11 met, B-Z12 met, B-Z10 short (the slice plaque: acute recoil 41.1 % against 15.9 %), B-Z06 (B2') short at
  37 %; the zinc device's first broken segment at about 2.5 years, its strength halved between 152 and 213 days (assumed rate).
- **Open:** the pitting and M_f marches stop at mechanism stops; the B-Z10 seeds 1 and 2 limits are provisional; the probes at
  183 to 456.6 days fail in the free equilibrium (crimp from the held state proposed).

## The designs as solid parts (solid modeling stage C6, release 1.4.7)

Not a step of the stent plan, and no physics: Version 1.4.7 makes the stent the first user of
[`geometry/solid_modeling`](Geometry-Solid-Modeling.md).

- **Curves**: `segment_curves_on_cylinder` (`geometry/generators/stent/stent_curves.py`) gives each segment as a
  layer 1 curve on its cylinder, from the generator's own spline. `reference_curves` is unchanged bit for bit and
  carries that curve as `SegmentCurve.curve`; `to_embedded_network(..., source="curves")` is the opt-in network.
- **Solids**: `model/stent_solid_model.py` (`design_solid_part`, `write_design_step`) and
  `examples/write_stent_step.py` write the six designs as STEP files (mm) into a run directory of the projects
  folder: each strut swept along its curve with its section in the Darboux frame, the struts cut from the tube and
  joined at the nodes. Fused volume over the beam network's at the tests' sizes: 0.9933 (sinusoidal), 0.9857
  (U-bend), 0.9902 (helical), 0.9787 (diamond), 0.9930 (chevron); the difference is the overlap of the members at
  the nodes, which the beam network counts once per member.
- **Unchanged**: the model's beam network, its march and every lock. The lengths of layer 1 differ from the
  generator's by 2.87e-8 (its Simpson rule), above the inflation lock's 1e-8, so the model was not switched.
- **Short**: the chevron at its defaults (16 struts) is refused as a fused solid (separate sweeps are written); the
  helical design is fused into as many solids as its pattern has components (8 at the defaults: the band and
  loose stubs at its ends); `test_inflation.py::test_the_small_device_equals_its_lock` fails on `main` and in this
  release by the same 1.09e-6 against 1e-8. The plan's `sec:generator-export` still says the solid is deferred
  (Overleaf, not edited in this release).

## A gallery of designs as swept solids (release 1.4.8)

study `studies/stent_solid_gallery.py` builds 20 designs of the generator as solids (`stent_part`), writes each to
STEP (mm) and draws it off screen. Geometry only; the crimped state is the same rings on a smaller cylinder with
equal ring centerline length, not a computed deformation.

![The 20 designs](../media/docs/wiki/images/stent_gallery_contact_sheet.png)

- **Run**: `PYTHONPATH=. python -m material_models.networks.zinc_stent_network.studies.stent_solid_gallery`
  (about 36 minutes; `--designs <names>` builds some). It writes
  `<projects>/stent_solid_model_gallery/results/<UTC time>_<commit>[-dirty]_stent_gallery/` (pictures, STEP files,
  `gallery.md`, provenance), never into the repository.
- **Result**: 20 of 20 built; 16 fused into one solid per connected component with no face inside a solid; the
  braids and the frame in a braid are compounds of separate wires; metal-to-artery ratios 0.114 to 0.485.
- **Short**: patterns with a corner inside a segment are refused by the sweep (the trapezoidal waveform, the omega,
  V and W connectors); the helical bands and the wave coil are trimmed of the loose pieces the generator's clipping
  leaves (the generator is unchanged); the twisted diamond's elbows are splined smooth.

## The designs' parametric design tables (release 1.4.9)

Since Version 1.4.9 every dimension of a stent solid is a row of a parametric design table, one CSV
file per design in `material_models/networks/zinc_stent_network/parametric_design_tables/` (no step of the stent
plan, and no physics): `designs/<family>.csv` for the six designs of the model (`stent_designs` reads its defaults
from them, with the values it held before), `reduced/<family>.csv` for the smaller patterns of the STEP example
(variants holding only the rows that differ) and `gallery/<design>.csv` for the 20 designs of the gallery.

- **To change a design**: edit the `value` column of its file (the strut's width, the number of crowns, the ring
  height) and run again. No code is edited; a row the design's generator does not know is refused with a message
  naming the file and the row.
- **In code**: `stent_parametric_design.read_stent_table(name, table_set)`, `stent_part_from_table(table)` (the
  solid), `segmented_from_table(table)` (the segments and curves the beam network and the solid share),
  `table.with_entries({...})` for a study that varies a dimension.
- **The record**: the gallery's results and the STEP example's run directory keep each table as it was read, with
  its hash.
- **Short**: the twisted diamond and the multilayer stent of the gallery keep their dimensions in the generator's
  `gallery.py`; an argument a table does not give keeps the generator's default.

## Zn2+ in the arterial wall (step 9)

`material_models/kinetics_and_thermodynamics/arterial_zinc_transport/`: the zinc released by the stent's faces diffuses through the
intima, media and adventitia on a radial chain (`solvers/linear_algebra/graph_diffusion_reaction`), binds reversibly
(McNabb-Foster families), forms products, leaves through the lumen (a Robin boundary in series with the neointima) and is
cleared in the adventitia; the ledger closes to round-off. The wall volume above each cell threshold (50 and 80 uM) is
reported, and the neointima (the plan's own biphasic law) relabels the luminal faces `neointima_covered`. The ports:
`face_zinc_release/1` in, `face_environment/1` and `arterial_zinc_field/1` out, through the participant
`ArterialZincTransport`. Every coefficient is a required input (no default). B-Z18 met; B-Z19 met for the part built; the
loop with the corroding network is step 10.

## Rendered movies (visualization plan, stage V7, release 1.7.7)

Since Version 1.7.7 the network's runs are exported as scene stages and rendered by the final tier
(Cycles): the driver's inflation (its opt-in `OUTPUT.animation_states`), a life run's deployment and corrosion march
(the record of the project `zinc_stent_life`, read as it is, or written by `studies/life_states.py`), a coupled life run
with the arterial transport's free Zn2+ in the wall (the coupled study's opt-in `--keep-states`), and the design gallery
as instances. The struts are swept along the deformed network and recede to each element's remaining fraction; broken
elements are gaps. The five rendered movies of that release were removed from the repository (author decision 2026-11-13:
Blender renders judged overkill with poor results for these movies); the scene exports and their tests stay.

## The movies (the original way)

The movies in `visualization/animations/networks/zinc_stent_network/` are the ones of the zinc stent life report, made
again from the run records of the project `zinc_stent_life` by the report's own scripts (`zinc_stent_life_movies.py` there):
`zinc_stent_uniform_life.mp4`, `zinc_stent_pitting_life.mp4` and `zinc_stent_pitting_breakup.mp4` (PyVista off screen, 60 s
at 30 frames a second, on the author's camera path: one 360 degree turn about the stent's axis at 0.4 degrees a frame, a
zoom out, a flythrough of the lumen, and a closing turn of 180 degrees, every move eased; the life report's paragraph
"The camera path of the two 60-second movies"), `zinc_stent_deployment.mp4` (matplotlib, 20 s, turning 0.4 degrees a
frame) and `stent_design_gallery.mp4` (a copy of the report's movie). See [Animations](Animations.md).

## The plan at its close

**The zinc stent plan at its close (steps 0 to 11).**

- **Met:** B-Z01 and B-Z02 (the generator), B-Z03 and B-Z04 (the curved beam), B-Z05 (the fiber laws), B-Z08 (a crown against
  the continuum, within 10 % to a crown strain of 0.43), B-Z06 (A1) and (B1), B-Z11 (load redistribution, bit for bit), B-Z12
  (zinc conserved through breakage), B-Z16 (Track B's flat fronts), B-Z13's fits W and S (pure zinc's and Zn-2Cu-0.5Mn's k_U),
  B-Z18 (the layered wall), B-Z19 (the coupled loop replays and equals its models alone), and step 11's phase-6 gates (every
  record gate passed or not established, none failed).
- **Short, each with its cause:** B-Z06 (A2) (Grogan et al.'s pitting k_U against their figure) and (B2') (a pit's stress
  concentration), B-Z07 (the central disk's order), B-Z09 and B-Z10 (the slice law's plaque), B-Z13 (S4) (uniform recession
  cannot break struts at 18 months), B-Z17 (reduced, without the crack field), B-Z20 (the alloy's mechanics are not in the
  project). Skipped: B-Z14 and B-Z15 (their papers are not in the project).
- **The request** "a zinc stent that scaffolds for at least 6 months and resorbs within 2 years": no design is certified.
  Scaffolding cannot be certified for any design; resorption is certified not met for four designs of the sweep, on the
  condition of fit S's law beyond the porcine data and its assumed section; the thinner Zn-2Cu-0.5Mn strut (0.085 mm) meets
  both gates as run.
- **Open:** the alloy's mechanics; in vivo pit statistics of zinc and the alloy; pure zinc's k_U in blood and under a
  neointima; the porcine scaffold beyond 18 months (and its strut section); the transport's coefficients; a crown model
  verified to the deployment strains; a plaque with free axial stretch; the mechanism stops (arc length or a dynamic march);
  Track B's crack field; probes finer than a month; the author's decision on whether a law's form beyond its data is a gap; a
  live recording of the request.

**Since 1.5.6** (the author's decision of 2026-11-12): The author's decision of 2026-11-12: a corrosion law read beyond the data it was fitted to, or on a section the fit assumed, is a gap of the data under `eq:certify-rule`. Fit S's uniform, linear-in-time law read at 22 to 27 months, beyond the porcine series' 18 months, on its assumed 0.125 mm square section (and pure zinc's fit W beyond Bowen et al.'s 6 months) is therefore a gap of the resorption gate. The four resorption verdicts 1.5.5 certified "not met" (the baseline, six crowns, the S connector and the 0.150 mm thickness) are "cannot certify", their outcomes as run beside them; every verdict of the request is now "cannot certify". The designs were judged again from the same records; nothing was rerun and no other lock changed.
