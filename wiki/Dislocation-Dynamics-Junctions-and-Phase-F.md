# Dislocation dynamics: junctions and Phase F

Part of [Dislocation Dynamics](Dislocation-Dynamics.md). This page covers two pieces of work that came to AIMMS-DD
(`material_models/microstructure/discrete_DD/`) with release 0.4.3:

- the **junction plan** J1 to J8, which names every junction from its integers, adds the ternary multijunction of
  body-centered cubic crystals, measures yield surfaces, and sets up the interaction-coefficient study;
- **Phase F** (items F1 to F8 of the completion and scale plan), which declares the network to the engine, adds
  loop absorption at a stated radius, sets the 10 b rule for junction strength, and closes with the F8 acceptance
  record of stages B3 (the glide march) and B4 (collisions, junctions, multinodes).

All the numbers below are computations of AIMMS-DD (made in ENNDS before the migration) and are quoted as their
records give them. None of them is a validation against a second code. Where the author declared a criterion met,
the page says so and gives the measured value next to it.

**Sources.** The plan
`PHASE_F_AND_J_PLAN.md`
(status of October 22, 2026); the reports in
`docs/Papers/crystal_plasticity_dislocation_dynamics/`:
[`junction_plan_completion.pdf`](../media/docs/Papers/crystal_plasticity_dislocation_dynamics/junction_plan_completion.pdf)
(with its parts `junction_completion_*.tex` and `junction_completion_data.json`),
[`f8_acceptance_record.pdf`](../media/docs/Papers/crystal_plasticity_dislocation_dynamics/f8_acceptance_record.pdf)
(tables in `f8_acceptance_tables.tex`) and
[`basic_plan_completion.pdf`](../media/docs/Papers/crystal_plasticity_dislocation_dynamics/basic_plan_completion.pdf);
the acceptance record
`acceptance/DISLOCATION_DYNAMICS_ACCEPTANCE.md`;
the model's `APPLICATION.md` (sections "Completion of the junction plan", "Absorbed loops and the minimum segment
for junction strength", "The network declared to the engine"); the code and the tests in
`validation/tests/microstructure/discrete_DD/`.

## Status at a glance

| Item | What it is | Status (plan of October 22, 2026) |
|---|---|---|
| J1, J2, J3 | FCC maps and Lomer strength; the line-tension criterion; the four outcomes | done |
| J4 | BCC: {112} planes, names by geometry, maps | {112} planes and names done; maps of the mixed BCC geometries and {110}–{112} pairs beyond F6's 18 reactions open; a separate drag for {112} open |
| J5 | the ternary multijunction's strength | partial: binary pairs measured, no ternary case reached its strength |
| J6 | HCP products by family; the seven zirconium cases of Wu et al. | names done; Wu et al.'s ranking not reproduced; their maps not made |
| J7 | yield surfaces of twelve reactions | all 12 × 4 rays measured; eight rays per surface open |
| J8 | interaction coefficients from periodic cells | seed 0 unleveled: **not a result**; waits on author decisions and on GPU measurements |
| F1 | the options' tests | done (the `fr/` and `ce/` references replay bit for bit) |
| F2 | march profile | baseline recorded (`march_profile.json`); runs made under load, not within 10 % |
| F3 | network declared to the engine | done |
| F4 | Frank–Read source acceptance | met, declared by the author |
| F5 | dipole acceptance | closed by the author (October 9) |
| F6 | junction acceptance | met under the author's restated criteria |
| F7 | the disk-length lock of ENNDS application D (brittle fracture in AIMMS) | decided, option (a): the lock and its 1e-9 tolerance kept, bound to Windows x86-64, skipped elsewhere with the diagnosis as reason |
| F8 | the acceptance record | done; stages B3 and B4 declared complete by the author on October 21, 2026 |

## The junction plan

### Junction names (J4, J6)

Every junction is named from the integers of its two slip systems
(`model/junction_classification.py`: `junction_geometry`, `product_family`, `product_glide_plane`,
`reaction_names`). The names are data for records and reports; the march's class names are unchanged.

- **Body-centered cubic $a\langle100\rangle$ junctions** of two $`\tfrac12\langle111\rangle\{110\}`$ systems are named
  by geometry after Queyreau, Monnet and Devincre (2009): *edge* (the line is $\langle100\rangle$, at right angles to
  the product), *symmetrical mixed* (the line is the third $\langle111\rangle$, at 70.5° to both parents' Burgers
  vectors) and *asymmetrical mixed* (the line is one parent's Burgers vector; the key `bcc_parent_screw` is kept).
  Other geometries, the {112} ones included, are "mixed" with their character, or "collinear" for a zero product.
- **Hexagonal products** are named by family: $\langle a\rangle$ ($w=0$), $\langle c\rangle$ ($u=v=0$) or
  $\langle c{+}a\rangle$. A product gets the glide plane of the first enabled slip system that holds it and its
  line, and is sessile when there is none (the rule of the march's `classified` mobility).
- **Face-centered cubic** systems against a primary fall into Hirth's types: self, coplanar, collinear, Hirth,
  Lomer and glissile.

The record (`junction_completion_tables.tex`) names 18 reactions:

| Reaction | Product | Line | Character (°) | Geometry | Plane or mobility |
|---|---|---|---|---|---|
| Lomer | $\tfrac12\langle110\rangle$ | $`[1\bar10]`$ | 90 | mixed | sessile |
| glissile | $\tfrac12\langle110\rangle$ | $`[10\bar1]`$ | 60 | mixed | $(1\bar11)$ |
| Hirth | $\langle100\rangle$ | $`[1\bar10]`$ | 45 | mixed | sessile |
| collinear (FCC) | none | $`[1\bar10]`$ | – | collinear | annihilation |
| BCC edge | $\langle100\rangle$ | $`[001]`$ | 90 | edge | sessile |
| BCC asymmetrical mixed | $\langle100\rangle$ | $`[111]`$ | 54.7 | asymmetrical mixed | sessile |
| BCC symmetrical mixed | $\langle100\rangle$ | $`[1\bar11]`$ | 54.7 | symmetrical mixed | sessile |
| BCC collinear | none | $`[111]`$ | – | collinear | annihilation |
| BCC {110}–{112} | $\langle100\rangle$ | $`[11\bar3]`$ | 72.5 | mixed | sessile |
| BCC {112}–{112} | $\langle100\rangle$ | $`[021]`$ | 90 | edge | sessile |
| $\langle a\rangle+\langle a\rangle$ prismatic | $\langle a\rangle$ | $`[001]`$ | 90 | mixed | $(1\bar10)$ |
| $\langle a\rangle+\langle a\rangle$ basal–prismatic | $\langle a\rangle$ | $`[010]`$ | 60 | mixed | $(001)$ |
| $\langle a\rangle+\langle a\rangle$ prismatic–pyramidal | $\langle a\rangle$ | $`[10\bar1]`$ | 74.6 | mixed | $(1\bar11)$ |
| $\langle a\rangle+\langle c{+}a\rangle\to\langle c\rangle$ | $\langle c\rangle$ | $`[010]`$ | 90 | mixed | sessile |
| $\langle a\rangle+\langle c{+}a\rangle\to\langle c{+}a\rangle$ | $\langle c{+}a\rangle$ | $`[01\bar1]`$ | 54.8 | mixed | sessile |
| $\langle c{+}a\rangle+\langle c{+}a\rangle\to\langle a\rangle$ | $\langle a\rangle$ | $`[01\bar1]`$ | 74.6 | mixed | $(1\bar1\bar1)$ |
| HCP collinear | none | $`[100]`$ | – | collinear | annihilation |
| $\langle a\rangle+\langle c\rangle$ (neutral) | $\langle c{+}a\rangle$ | $`[001]`$ | 32.1 | mixed | sessile |

The energy reductions of the hexagonal reactions by Frank's rule, with $c/a = 1.593$, are 50 % for
$\langle a\rangle+\langle a\rangle$, 44 % for $\langle a\rangle+\langle c{+}a\rangle\to\langle c\rangle$, 22 % for
$\langle a\rangle+\langle c{+}a\rangle\to\langle c{+}a\rangle$, 86 % for
$\langle c{+}a\rangle+\langle c{+}a\rangle\to\langle a\rangle$ and zero for the neutral
$\langle a\rangle+\langle c\rangle$ (`test_crystal_junctions.py`).

Tests: `test_junction_names.py` (the report counts 34 cases): the geometry, family and character of every
reaction; the three BCC names from their definition, independent of the order of the systems; the families and
product planes of the hexagonal reactions; that a product plane needs an enabled family; that Hirth's types count
Thompson's tetrahedron (1, 2, 1, 2, 2, 4); and that the plane the data give is the plane the C++ march forms the
product on.

### The multijunction (J5, partial)

Three $\tfrac12\langle111\rangle$ Burgers vectors of a body-centered cubic crystal add to the fourth,

```math
\tfrac12[\bar111]+\tfrac12[1\bar11]+\tfrac12[11\bar1]=\tfrac12[111],
```

the multijunction of Bulatov et al. (2006). The planes $(01\bar1)$, $(10\bar1)$ and $(1\bar10)$ share the zone axis
$`[111]`$, so three lines on them cross at one point and the product is a screw along $`[111]`$
(`model/multijunction_configuration.py`).

**The option.** `REACTIONS.multijunction_criterion`: `"total_energy"` (the default; the ternary reaction forms only
under the whole-potential criterion, as in every earlier run) or `"frank"` (a line that meets an existing junction
reacts with it when $`|\mathbf b_j+\mathbf b|^2\lt |\mathbf b_j|^2+|\mathbf b|^2`$ in integers; the product takes the
mobility of its class under `junction_mobility = "classified"`).

**What was measured** (`studies/multijunction_strength.py`, cut off on October 15, 2026; nine cases recorded):

- With `multijunction_criterion = "frank"`, the three lines at 30°, $`l = 100\,b`$, relax into a $`\tfrac12[111]`$
  product of nine segments spanning 157 b along $`[111]`$ between four-arm nodes; the integer cycle residual is zero
  and the slip residual $2\times10^{-12}$. The configuration was not stationary at the relaxation limit of 6,000
  steps.
- The binary pair (1, 2), loaded alone at $T = 20$ with the product sessile, failed at $`s_c l/(\mu b) = 1.34`$ along
  $`[001]`$ (arm bow-out), 1.61 along $`[100]`$ and 1.73 along $`[010]`$ (unzipping). The pairs (1, 3) and (2, 3) were
  not run.
- **No ternary case reached its strength.** Along each axis the ternary configuration ran 3.9 hours (about 2,800
  steps) and reached an axial stress of only $`0.10\,\mu b/l`$, with its product intact; the stiff four-arm nodes
  held the step near 7 relaxation units where a binary pair took about 45. Whether the multijunction is stronger
  than its binaries is open.

Test: `test_multijunction.py`: the three planes share the zone axis and the product is the fourth vector; the
load axis resolves on the named systems only; under Frank's rule the C++ march forms the $`\tfrac12[111]`$ product
between four-arm nodes with zero cycle residual; with the option off only binary junctions form; the option is
validated and off by default.

### Yield surfaces (J7)

`studies/junction_yield_surfaces.py` loads twelve reactions, each relaxed at $`\phi_1=\phi_2=30°`$, $`l = 100\,b`$,
along the four rays $\theta = 0, 45, 90, 135°$ of the plane $`(\tau_1,\tau_2)`$; the other four rays of each surface
are taken as their images through the crossing point (not run). The strength is the resolved stress at which the
summed line length first exceeds 1.2 times its value at rest, quoted as $`\tau_c l/(\mu b)`$ at the loading time
$T$ (160 by default; 40 for the reactions with a $\langle c{+}a\rangle$ line).

All 48 rays have a strength and a mode after a rerun with a longer limit (`--case-limit 7200 --wall-limit 6600`)
and, for one ray, the march's existing option `step_after_contact = "resume"` (`--resume-after-contact`). The
march's strength is compared with the orientation-dependent line-tension model (Dupuy and Fivel 2002, as written by
Wu et al. 2016) through a least-squares factor $f$:

| Reaction | min $`\tau_c l/\mu b`$ | max | Anisotropy (march / model) | Factor $f$ | Ratio range | $T$ |
|---|---|---|---|---|---|---|
| BCC {110}–{112} | 0.514 | 0.616 | 1.2 / 2 | 0.453 | 0.345–0.711 | 160 |
| BCC {112}–{112} | 0.182 | 0.655 | 3.6 / – | – | no model junction | 160 |
| BCC edge | 0.468 | 0.578 | 1.23 / 2 | 0.518 | 0.368–0.875 | 160 |
| BCC symmetrical mixed | 0.606 | 0.691 | 1.14 / 1.93 | 0.454 | 0.35–0.68 | 160 |
| BCC asymmetrical mixed | 0.442 | 0.572 | 1.29 / 1.91 | 0.593 | 0.477–0.761 | 160 |
| glissile | 0.305 | 0.732 | 2.4 / 1.94 | 0.354 | 0.168–0.619 | 160 |
| $\langle a\rangle+\langle c{+}a\rangle\to\langle c\rangle$ | 0.899 | 1.06 | 1.18 / 1.69 | 0.449 | 0.363–0.664 | 40 |
| $\langle a\rangle+\langle c{+}a\rangle\to\langle c{+}a\rangle$ | 0.277 | 0.761 | 2.75 / – | – | no model junction | 40 |
| $\langle a\rangle+\langle a\rangle$ basal–prismatic | 0.401 | 0.659 | 1.65 / 2.02 | 0.344 | 0.203–0.556 | 160 |
| $\langle c{+}a\rangle+\langle c{+}a\rangle\to\langle a\rangle$ | 0.171 | 0.444 | 2.59 / 2 | 0.126 | 0.0513–0.266 | 40 |
| $\langle a\rangle+\langle a\rangle$ prismatic | 0.344 | 0.842 | 2.45 / 2 | 0.244 | 0.121–0.595 | 160 |
| $\langle a\rangle+\langle a\rangle$ prismatic–pyramidal | 0.489 | 0.807 | 1.65 / 2 | 0.362 | 0.249–0.617 | 160 |

On the 40 rays where both form a junction, the march's strength is **0.05 to 0.88 of the model's** (in $\mu b/l$
over $Kb/l$), and no surface is a scaled copy of the model's. These are ratios to a model, never an agreement.

**The hexagonal ranking.** Under the present defaults the mean strengths over four rays, in $\mu a/l$, rank
$\langle a\rangle+\langle c{+}a\rangle\to\langle c\rangle$ (0.97), $\langle a\rangle+\langle a\rangle$
prismatic–pyramidal (0.69), $\langle c{+}a\rangle+\langle c{+}a\rangle\to\langle a\rangle$ (0.63),
$\langle a\rangle+\langle c{+}a\rangle\to\langle c{+}a\rangle$ (0.61), $\langle a\rangle+\langle a\rangle$ prismatic
(0.54) and $\langle a\rangle+\langle a\rangle$ basal–prismatic (0.50); for zirconium at $`l = 100\,b`$ that is 321
to 166 MPa. The ranking the plan attributes to Wu et al. (strongest $\langle a\rangle$ from two
$\langle c{+}a\rangle$, weakest $\langle c\rangle$ from $\langle c{+}a\rangle+\langle a\rangle$) is **not
reproduced**. The paper was not in hand to check its cases.

### Interaction coefficients (J8: not a result)

The Taylor relation $`\tau_c^{\,i}=\mu b\sqrt{\sum_j a_{ij}\rho_j}`$ gives one coefficient from a cell in which one
system glides through a forest of another, $`a_{ij}=\rho_f^{-1}\,(m\,s_{\rm flow}/\mu b)^2`$ (Devincre, Kubin and Hoc
2006). `studies/interaction_coefficients.py` fills a cubic periodic cell of $`3\rho_f^{-1/2}`$ with threading lines of
the forest system (`--reaction lomer`, `glissile`, `collinear`, ...) and primary lines at $`0.2\rho_f`$, and strains it
along an axis that loads the primary only. The targets (item H0) are in
`validation/tests/microstructure/discrete_DD/reference/copper_hardening_targets.json`: Lomer
$0.122\pm0.012$, glissile $0.137\pm0.014$, collinear 0.625, Hirth 0.0454, junction length $`0.25\,\rho_f^{-1/2}`$.

**No coefficient is a result.** Seed 0 of the Lomer, glissile and collinear cells at $`\rho_f = 10^{12}`$ m⁻² was
stopped after 6,604 to 7,202 steps (3.6 hours under load) without reaching the flow-stress stop:

| Cell | Steps | Shear ($`b\sqrt{\rho_f}`$) | $`\tau/(\mu b\sqrt{\rho_f})`$, recorded $`\rho_f`$ | same, minimum-image $`\rho_f`$ | $\sqrt{a}$ target |
|---|---|---|---|---|---|
| Lomer | 7,111 | 0.43 | 0.044 | 0.062 | 0.35 |
| glissile | 7,202 | 0.59 | 0.090 | 0.125 | 0.37 |
| collinear | 6,604 | 0.13 | 0.143 | 0.199 | 0.79 |

Every stress was still rising when the run stopped, and the forest was held static. The Hirth cell and the forest
test (H2) were not run. Leveled runs, seeds and a density sweep wait on two author decisions (a moving or a static
forest; the compute) and on the WP8 measurement on an A100 (see [Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md)).

Test: `test_interaction_coefficients.py`: the targets file holds every value with its source; a forest of one
system holds that system only; the load axis resolves on the primary only; the step scales with the spacing; a
short run writes the coefficient and keeps closure; the forest density counts minimum-image chords.

## Phase F

### The network declared to the engine (F3)

`model/network_declaration.py` declares the dislocation network as a Graph State Network
(`declare_network()`), in the engine's own terms:

- **states**: `vertex[kind, degree]` (kind 0 discretization, 1 physical, 2 boundary, 3 pinned, 4 surface,
  5 virtual; degree 1 to 8) and `segment`;
- **transitions**: the 13 rewrites of the C++ march (`RewriteKind` in `glide_march.h`): `edge_split`,
  `vertex_merge`, `annihilation`, `collinear_annihilation`, `closed_piece_removal`, `junction_formation`,
  `junction_dissolution`, `multijunction_formation`, `junction_zipping`, `cross_slip`, `surface_exit`,
  `surface_nucleation`, `multinode_split`. Each is one of the engine's four kinds; the remeshing rewrites have
  exact forms, the others representative ones. Every kernel is the constant zero (`event_driven`): the march
  produces the rewrites from the forces and the geometry, none is drawn from a rate.
- **what is conserved** is checked on the network after every step, in integers: the handshake identity (the
  vertex degrees sum to twice the segments, `segment_ends_residual`) and Frank's rule $D L = 0$
  (`burgers_residual`). Neither is declared as an engine conservation law, because several rewrites change three
  states at once.

Test: `test_network_declaration.py`: the declaration compiles on the engine and names every rewrite of the march;
the reference runs, a source through its emission and a ternary junction are marches of the declared graph, with
both laws exact and every remeshing step accounted. See [Event-Driven March](Event-Driven-March.md) for the
march itself.

### Loop absorption at a stated radius (F4)

The emission period of a source in open space does not become stationary: the emitted loops expand without bound
and push back on the source through their far field (the record of October 9 found the period 10 % longer from a
300 b to a 600 b force cutoff). A stationary period needs a stated sink.

`GlideControls.absorption_radius` (with `absorption_center`, default the origin; C++ march): after each step's
reactions, a free piece of line (no fixed vertex) whose every vertex lies farther than the radius from the center is
removed, as if it had left through an absorbing surface. The removal is a rewrite, so its slip content goes to the
topology transfer and the slip balance stays at round-off; the record counts `absorbed_loops`. The default (0)
leaves every earlier march unchanged; the option is refused in periodic cells and finite bodies, which have sinks of
their own. `studies/source_emission_period.py` takes `--absorption-radius` and `--max-length`.

Test: `test_loop_absorption.py`: an expanding loop is absorbed once past the radius and not before; without the
option the march is unchanged; a piece with a fixed vertex is never absorbed; the option is refused in a periodic
cell.

### The 10 b rule of junction strength (F6)

The strength of a junction is the resolved stress at which the line length has grown by a fifth, times the half
length, at a stated loading rate (`studies/junction_strength.py`). For the Lomer lock at 30° on two rays, segments
of 7 b gave 23 % less strength on one ray and failed on the other. The author's rule (October 21, 2026): **segments
are not shorter than 10 b in a junction-strength measurement**, because the end effects of a segment reduce the
accuracy as it is shortened. `studies/junction_strength.py` refuses shorter segments (`MINIMUM_SEGMENT`).

The record (`f8_acceptance_tables.tex`), strength at rate 160:

| Ray | Segment (b) | $\tau l/(\mu b)$ | Mode |
|---|---|---|---|
| 45° | 7 | 0.604 | bow out (outside the rule) |
| 45° | 10 | 0.783 | bow out |
| 45° | 14 | 0.788 | bow out |
| 45° | 20 | 0.865 | unzipped |
| 135° | 7 | – | failed (outside the rule) |
| 135° | 10 | 0.947 | unzipped |
| 135° | 14 | 0.926 | unzipped |
| 135° | 20 | 0.929 | unzipped |

Each halving of the rate from rate 160 changes the strength by 1.1 to 2.7 %, and 10 and 14 b segments agree within
0.6 and 2.3 %.

Test: `test_junction_strength_convergence.py`: converged in loading rate; 10 and 14 b segments agree; the study
refuses segments shorter than 10 b.

### The F8 acceptance record

Item F8 asks for one record that lists every row of the validation rungs V2 (Frank–Read sources, loops and
dipoles) and V3 (junctions) with the test that holds it, and declares stages B3 and B4 complete only when every row
that does not need stage B5 passes. That record is
[`f8_acceptance_record.pdf`](../media/docs/Papers/crystal_plasticity_dislocation_dynamics/f8_acceptance_record.pdf)
(runs of October 21, 2026, on one Apple M3 Max), mirrored in the acceptance record's last section.

**Author's decisions of October 21, 2026.** F6 restated: junction maps against the line-tension model with region
boundaries within one cell, recorded with no claim of agreement; strength converged in mesh and loading rate within
5 %; the multijunction formed with exact closure; the native MoDELib binary junction kept as the one external check.
F4 run in stages with no tighter bracket. The emission period defined with loops absorbed at 500 b. V2 row 1 and
V3 rows 1 and 2 declared met as recorded. V3 row 3 closed under the 10 b rule.

| Row | Test | Status |
|---|---|---|
| V2.1 Critical stress, edge and screw (Foreman, 2 %) | `test_source_critical_stress.py` | met by the author's decision |
| V2.2 Bowing shape | `test_modelib_source.py` | passes (frozen MoDELib assembly, not a native run) |
| V2.3 Emission, closure, period | `test_closed_source.py`, `test_glide_march.py`, `test_source_emission_period.py` | passes on the 500 b definition |
| V2.4 Glide-loop shrinkage | `test_loop_contraction.py`, `test_modelib_glide_loop.py` | passes |
| V2.5 Prismatic loop in a gradient | `test_stress_gradient.py` | passes (analytic reference) |
| V2.6 Edge dipole passing stress | `test_dipole_passing.py`, `test_dipole_graded_mesh.py` | closed by the author (October 9) |
| V2.7 Screw dipole cross slip | `test_cross_slip.py` | passes (bracketed to 8 %) |
| V2.8 Periodic dipole at 45° | `test_periodic_dipole.py` | passes: rest at 45.048° |
| V2.9 Energy identity | `test_elastic_energy.py`, `test_stress_gradient.py`, `test_v2_energy_identity.py` | passes |
| V3.1 Junction maps | `test_junction_map.py` | met by the author's decision |
| V3.2 Junction length | `test_junction_map.py` | met by the author's decision |
| V3.3 Strength | `test_junction_strength_convergence.py` | passes under the 10 b rule |
| V3.4 Collinear annihilation | `test_topology_accounting.py`, `test_junction_physics.py` | passes |
| V3.5 Multijunctions | `test_multijunction.py` | passes (strength not measured) |
| V3.6 Frank's rule and slip flux | `test_junction_map.py`, `test_topology_accounting.py` | passes (at the end of each run) |
| V3.7 Energy decrease at formation | `test_junction_physics.py` | passes for the total-energy criterion |

**Verdict.** Of the sixteen rows, fifteen pass or are met by the author's decision and one (V2.6) was closed by the
author earlier. The native MoDELib binary junction is not made, by the author's decision. **Stages B3 and B4 are
declared complete** (author, October 21, 2026). Four passing rows assert less than the plan's wording: V2.7 (a
±8 % bracket around the critical height), V3.6 (closure at the end of each run, not after each event), V3.7 (the
energy criterion only), and V2.2 and V2.5 (a frozen MoDELib assembly and an analytic reference).

#### The critical stress of a Frank–Read source (V2.1)

`studies/source_critical_stress.py` brackets the critical stress of a closed source (three fixed return arms) by
bisection, in an FCC crystal with $\nu = 0.3$ and core width $b$. Foreman's form is
$`\tau_c = \frac{A\mu b}{2\pi L}\left[\ln\frac{L}{r_0}+B\right]`$ with $A = 1$ (edge) and $A = 1/(1-\nu)$ (screw); the
core-independent comparison is the slope $A/2\pi$ in $\ln(L/a)$.

| Character | $L$ (b) | Intervals | $`\tau_c`$ ($\mu$) | Bracket |
|---|---|---|---|---|
| edge | 100 | 8, 16 | 0.006720 | 0.26 % |
| edge | 200 | 8, 16, 32 | 0.003885 | 0.25 % |
| screw | 100 | 8 | 0.010495 | 0.47 % |
| screw | 100 | 16 | 0.010446 | 0.47 % |
| screw | 200 | 8, 16, 32 | 0.006037 | 0.47 % |

| Character | Measured $A$ | Foreman's $A$ | Difference | Uncertainty |
|---|---|---|---|---|
| edge | 0.9526 | 1.0000 | −4.7 % | ±1.7 % |
| screw | 1.4764 | 1.4286 | +3.3 % | ±3.3 % |

The cases `edge_l100_n32` and `screw_l100_n32` did not finish within their 24-hour limit. The plan's 2 % cannot be
decided from two lengths with these brackets; the author declared the row met as recorded.
`test_source_critical_stress.py` holds the mesh convergence and keeps the slope within a 5 % guard, which is not the
plan's 2 %. Record: `validation/validation_test_results/mechanics_of_materials/crystal_plasticity_dislocation_dynamics/source_critical_stress/`.

#### The emission period with absorbed loops (V2.3)

A closed 100 b source at $`\tau = 0.032\,\mu`$, no force cutoff (`studies/source_emission_period.py`; record assembled
by `studies/emission_period_record.py` into `source_emission_absorbed/emission_period_absorbed.json`):

| Character | Segments (b) | Radius (b) | Periods | Mean from 3rd | Spread | Run ended |
|---|---|---|---|---|---|---|
| edge | 10 | 500 | 6 | 8422 | 1.6 % | stopped |
| edge | 12 | 500 | 6 | 8505 | 0.5 % | final check |
| edge | 12 | 1000 | 3 | 9215 | – | stopped |
| screw | 10 | 500 | 6 | 8160 | 0.7 % | final check |
| screw | 12 | 500 | 7 | 8258 | 0.5 % | final check |
| screw | 12 | 1000 | 4 | 8919 | 2.7 % | stopped |

At 500 b the period is stationary from the third emission within 1.5 % and the 10 and 12 b meshes agree within
1.2 %; at 1,000 b it is 8 to 9 % longer and was still rising. The period is a property of the stated radius; the
author defined it at 500 b.

#### Junction maps and lengths (V3.1, V3.2)

`studies/junction_outcome_maps.py` relaxed two crossed pinned lines of $`2\times100\,b`$ on a 15° grid of angles for 18
reactions and compared each outcome with the line-tension model. Every map has exact integer closure at every point.
Seven reactions have no disagreement beyond one cell (the three collinear reactions and four hexagonal ones); eleven
have 2 to 17 points beyond it, among them Lomer (2), Hirth (4) and glissile (9); the mean junction lengths differ
from the model's by 7 to 36 %. `test_junction_map.py` recomputes the summary from the raw points, re-runs three
points with the present code, and holds every reaction to no more disagreements and no larger length difference
than recorded. Record: `.../junction_outcome_maps/` (`summary.json`, `points/`, `points_apart/`).

#### The periodic dipole and the energy identity (V2.8, V2.9)

- `test_periodic_dipole.py`: two edge lines threaded along $`[1\,1\,\bar2]`$ ($`\mathbf b=\tfrac a2[1\,\bar1\,0]`$ on
  (111), $`h = 10\,b`$) through a periodic cube glide under their mutual field with the spectral far field. In an
  800 b cube they rest at **45.048°** (the plan asks 45° within 0.1°); in a 400 b cube the images move the rest
  angle to 44.76°.
- `test_v2_energy_identity.py`: the closed sources ($`L = 100\,b`$; edge at $\tau$ = 0.005 and 0.009, screw at 0.008)
  and the closed flexible edge dipole, at fixed steps without remeshing. The residual between the fall of the
  potential and the drag work falls by 4.0 to 4.1 per halving of the step (Heun is second order); at the finest step
  it is $8\times10^{-7}$ (edge, below), $2\times10^{-6}$ (edge, above), $4\times10^{-5}$ (screw) and
  $2\times10^{-6}$ (dipole) of the dissipated work.

## How to run the studies

Every study is a module of `material_models.microstructure.discrete_DD.studies`; build the C++ module first
(`simulation_driver.build()`; see [Dislocation Dynamics](Dislocation-Dynamics.md), "Run it"). Give the output folder in
the user's projects folder (`AIMMS_PROJECTS`, default `~/AIMMS_projects`), never in the repository:

```bash
P=~/AIMMS_projects/scratch/discrete_DD/runs
python -m material_models.microstructure.discrete_DD.studies.junction_yield_surfaces --directory $P/yield_surfaces
python -m material_models.microstructure.discrete_DD.studies.multijunction_strength --directory $P/multijunction --processes 4
python -m material_models.microstructure.discrete_DD.studies.interaction_coefficients --reaction lomer --seed 0 --output $P/coefficient_lomer_seed0
python -m material_models.microstructure.discrete_DD.studies.junction_strength --directory $P/junction_strength
python -m material_models.microstructure.discrete_DD.studies.junction_outcome_maps --directory $P/junction_maps
python -m material_models.microstructure.discrete_DD.studies.source_critical_stress --output $P/critical_stress.json
python -m material_models.microstructure.discrete_DD.studies.source_emission_period --measurement source_cycles \
    --character edge --resolved-shear 0.032 --absorption-radius 500 --max-length 10 --output $P/emission_period_edge.json
```

These studies run for hours to days (the records above give their wall times under shared load). In a driver run,
the options are `REACTIONS.multijunction_criterion = "frank"` for the ternary reaction; loop absorption is a
`GlideControls` field (`absorption_radius`, `absorption_center`) set by the studies, not a key of the driver's
`DEFAULTS`.

## What is not done

- No second code: every strength and coefficient is a computation of AIMMS-DD; ratios to the line-tension model are
  ratios to a model.
- J5: no multijunction strength; the pairs (1, 3) and (2, 3) not run.
- J7: four rays per surface, not eight; the $\langle c{+}a\rangle$ reactions loaded four times faster.
- J8: no coefficient, no forest test, a static forest.
- J4 and J6 maps of the mixed BCC geometries, the {110}–{112} pairs and Wu et al.'s seven zirconium cases against
  the model.
- F2: the profile baseline is recorded, but not a rerun within 10 %.
- The critical-stress slope rests on two lengths; the emission period is not converged in the absorption radius;
  the strength convergence is shown for the Lomer lock at one angle on two rays.
- All runs were on one machine, under shared load.

See also: [Dislocation Dynamics: Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md),
[Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md),
[Dislocation Dynamics: Domain Decomposition](Dislocation-Dynamics-Domain-Decomposition.md),
Locked References, [Validation and Reports](Validation-and-Reports.md).
