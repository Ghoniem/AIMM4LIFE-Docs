# Phase equilibria

**Analytic foundation (PE3, release 1.2.3).** This stage added conditions and mapping on the minimizer of PE2 (1.2.2),
the description reader and evaluator of PE1 (1.2.1) and the skeleton of PE0 (1.2.0). `computed_phase_diagrams`
computes equilibria at fixed temperature, pressure and overall composition (with suspended phases and their driving
forces), property diagrams exact at their transitions (with H and C_P), and binary diagrams traced by pseudo-arclength
continuation with their invariants, critical points and pure-element transitions, held to analytic benchmarks. The
binaries of the reference systems against their published invariants (E9) follow: the author supplied the papers
(`docs/Literature/phase_equilibria/README.md`), and the pure elements of Dinsdale (1991) are transcribed (1.2.4). Cu-Zn is the first binary against its published invariants (release 1.2.6, E9): Kowalski and Spencer (1993), transcribed into `parameters/cu_zn_kowalski_spencer_1993.yaml` (T1), reproduces the six calculated invariants of the paper's Table 1 to one unit of their last digit (at most 0.55 K and 0.0009 in x). Its bcc is the paper's substitutional solution, because the two-sublattice relations printed in Table 2 do not reduce to it as the paper says they do; the ordering of beta' (below about 740 K) is therefore not represented. The order-disorder description (eq:partition) is in the evaluator since 1.2.7. Li-Zn and Zn-Mn wait for their papers' supplementary data: as printed, their tables do not reproduce the papers' own invariants.
`solidification_microstructure` runs since 1.2.11 (stage PE6, binaries): the lever, Scheil and back-diffusion paths on
the minimizer, the dendrite tip (Ivantsov with marginal stability), arm spacings, solute trapping and the constitutional
criterion, held to S1-S3 (errors 1e-12 to 1e-16); kinetic inputs are required and have no defaults. Since 1.2.12 (D14)
model 1 publishes the description as the port `thermodynamic_description/1`, which model 2 takes in; model 2 publishes
`solidification_path/1`.

**Li-Zn (release 1.2.10).** Liu, Liu and Du (2024) refer their compounds to Zn in the ideal hcp structure without
printing its lattice stability, so their printed table misses their own liquid-side invariants. AIMMS fits it (decision
D10, data tier T2): Delta = 2964.25(4.00) - 1.55705(0.00778) T J/mol, to six of the fifteen reactions of Table 3; all
fifteen are reproduced (six targets and six checks to the printed digit, three checks to stated tolerances). Mn-Zn is
not fitted: its paper leaves at least seven values unprinted.

**Cr-Fe (release 1.2.9).** Lafaye et al. (2021), Table 2, with Andersson and Sundman's (1987) bcc magnetic terms, is the
first binary of Zr-Fe-Cr (`parameters/cr_fe_lafaye_2021.yaml`, 48 parameters, T1). The paper prints no calculated
invariant as a number, so E9 holds the diagram to readings of its Fig. 3, each with its tolerance: the eutectoid
sigma = bcc + bcc at 773.4 K (read 771 +- 8 K), the liquidus minimum and the gamma loop.

![The Cr-Fe phase diagram computed by AIMMS from Lafaye et al. (2021)](../media/docs/wiki/images/cr_fe_phase_diagram.png)

*Cr-Fe computed from the transcribed description (lines), with the readings of the paper's Fig. 3 (circles). Drawn by
`validation/tests/kinetics_and_thermodynamics/computed_phase_diagrams/scripts/draw_cr_fe_diagram.py`.*

**The zinc-rich corner (release 1.2.17, D16 and D17).** For the zinc stent plan's alloys, the model composes Cu-Zn and
Li-Zn into Zn-Cu-Li on Dinsdale's zinc (Cu-Zn re-referenced, D17) and computes, for an alloy in mass percent, its phases
and their mass fractions, the liquidus, solidus and solvus, property diagrams, maps over Li 0-1.0 and Cu 0-2.0 wt%, and
solidification paths through the description port. The Cu-Li and ternary interactions are gaps taken as zero; Mn and Ti
are refused until Mn-Zn and Ti-Zn assessments are supplied.

![LiZn4 and epsilon CuZn4 over the alloy space at 310 K](../media/docs/wiki/images/zinc_rich_corner_310K.png)

*Mass fractions of LiZn4 (a) and epsilon CuZn4 (b) at 310 K over Li 0-1.0 and Cu 0-2.0 wt%. Drawn by
`studies/zinc_alloy_space_study.py`.*

**Phases as cast (release 1.2.18).** Model 2's Scheil-Gulliver march follows the eutectic valley of a multi-component
alloy, so the corner's Scheil paths complete. The liquid meets epsilon, (Zn) and beta LiZn4 at one ternary eutectic,
674.8819 K (liquid 1.17 Cu, 0.44 Li by mass percent). Zn-0.4Li-2Cu and Zn-1Li-2Cu end there; Zn-0.8Li-0.4Cu and
Zn-0.1Li-1Cu run down the valley of (Zn) with beta LiZn4 toward the Li-Zn eutectic and hold no epsilon as cast. The
table of the six illustrative alloys is on Version 1.2.18.

**The tip of a multi-component alloy (release 1.2.19).** Model 2's dendrite tip takes any number of solutes, each with
its own diffusivity, on the liquidus the minimizer linearizes at the alloy (benchmark S13; one solute is the binary tip
bit for bit). For the zinc corner the study records the slopes and partition coefficients: the primary solid is beta
LiZn4 for the lithium-rich alloys, epsilon for the copper-rich ones and (Zn) for Zn-0.1Li-1Cu. The zinc tips wait for
the solutes' diffusivities in liquid zinc and the Gibbs-Thomson coefficients (Version 1.2.19).

**The phase field, first part (release 1.2.20).** Model 2's level 3 starts with a grand-potential multi-phase-field
march in one and two dimensions (multi-obstacle interfaces, parabolic phases tabulated in temperature, the solute
conserved to round-off, the frozen temperature), held to the area law of a shrinking disc, the critical radius, the
common tangent of a closed box and a front in a temperature gradient. Stage PE7 has four parts; the coupling to the
minimizer, antitrapping and anisotropy, and many grains follow (Version 1.2.20).

**The phase field's thermodynamics (release 1.2.21).** The phase field's phases come from the minimizer: each phase
expanded about its composition on the alloy's tie line, its site fractions relaxed. A closed box of the tie line's
alloy relaxes to the minimizer's own equilibrium (S10), in a binary and a ternary, to the grid's pinning
(Version 1.2.21).

**Antitrapping and the moving frame (release 1.2.22).** A current derived for the multi-obstacle interface removes the
spurious solute trapping of a diffuse front when the solid does not diffuse, and a moving frame follows directional
growth with the solute it removes and adds booked. The steady planar front (S4) misses its sharp-interface composition
by 1 % with the current against 8 % without it; PE7 is now six parts (Version 1.2.22).

**Anisotropy and cooling (release 1.2.23).** The interface may be anisotropic (cubic or hexagonal, two phases) and the
temperature may fall at a uniform rate. A disc's fourfold mode follows the stiffness within 3 %; a cooled cell (S7)
follows Scheil or the lever rule within 0.016; a dendrite's tip (S6, opt-in) satisfies Ivantsov's relation within 2 %
at t = 20000, still slowing (Version 1.2.23).

**The double-well form (release 1.2.24).** A second interface potential for two phases, Karma and Rappel's double well,
with its own thin-interface analysis: the antitrapping current and the kinetic correction J = 47 / (60 sqrt2) are
derived, not fitted, and met by the runs (the trapping fourteen times smaller with the current, the thin interface's
kinetics within 3 % of the correction); two criteria are missed by the grid's error (Version 1.2.24).

**The gallery's movies (release 1.2.29).** The runs behind the results section are made again from the committed study
(the same bits), and two movies show equiaxed solidification and spinodal decomposition in two and three dimensions side
by side, in `visualization/animations/continua/solidification_microstructure/` (Version 1.2.29).

**The phase field's results (release 1.2.28).** The theory document shows what the phase field computes, in figures in
two and three dimensions drawn from kept runs: the dendrites of S6 and D3-5, equiaxed solidification with nucleation (the
rejected solute stops nucleation and sets the grain size; after impingement the solid follows the Scheil-Gulliver path),
the coarsening of a polycrystal, and spinodal decomposition, bicontinuous at the critical composition and droplets off
it. All synthetic (Version 1.2.28).

**Many grains and the phase field from the driver (release 1.2.27).** Grains carried with sparse storage (the cost per
cell does not grow with their number), each with its orientation, nucleating on sites drawn reproducibly from a seed; the
driver's level 3 runs an equiaxed solidification and publishes `solidified_microstructure/1`. Stage PE7 is complete
(Version 1.2.27).

**The direct mode and the semi-implicit step (release 1.2.26).** A phase can come from the minimizer at every cell and
step, or keep its table and refresh it about the local composition; the solute can be stepped implicitly (no liquid
diffusion limit); a spectral Cahn-Hilliard solver runs benchmark S8, two of whose criteria are missed and stated
(Version 1.2.26).

**The dendrite in three dimensions (release 1.2.25).** Two phases on three axes, with the cubic anisotropy, the
antitrapping current, the moving frame and the double well, and threads (the same bits for any count). A dendrite grows
to a steady tip with four fins along the cube axes (movie `dendrite_growth_3d.mp4`); its tip misses Ivantsov's relation
in three dimensions (1.427 against 1 within 5 %, a strict expected failure: no paraboloid at this coarse width)
(Version 1.2.25).

**Nb-Zr and D15 (release 1.2.16).** Nb-Zr from Lafaye et al. (2019), Table 3 (liquid, bcc, hcp; T1), meets Fig. 5:
the monotectoid at 870.49 K (597.3 C), the bcc miscibility gap's critical point at 1259.60 K, the liquidus minimum at
2040.23 K and twelve boundary points; the minimum's composition misses by 0.0025 against 0.0024, a strict expected failure
of the reading of a flat drawn extremum. By the author's decision D15, Fe-Zr's C15 holds one of its two printed
interactions, the one the papers' figures were drawn with: Fe-Zr's two C15 reactions are now met. D16 plans the
zinc-rich corner of Zn-Li-Cu-Mn-Ti for the zinc stent plan (Zn-Cu-Li first; Mn-Zn and Ti-Zn wait for their papers).

![Nb-Zr computed by AIMMS from Lafaye et al. (2019)](../media/docs/wiki/images/nb_zr_phase_diagram.png)

*Nb-Zr from Table 3 (lines), with readings of the paper's Fig. 5 (circles); panel (b) the bcc gap and the monotectoid,
with the measured monotectoid temperatures. Drawn by `scripts/draw_nb_zr_diagram.py`.*

**Cr-Fe-Zr and isothermal sections (release 1.2.15, stage PE4).** The solver traces isothermal sections of a ternary:
tie-line families at fixed T by pseudo-arclength continuation, ending at an edge, a tie triangle or a critical point
(`isothermal_section.hpp`). Cr-Fe-Zr composes the three binary registers with Table 7 of Lafaye et al. (2021). C14's
Fe-Zr end members are printed in none of the papers in hand, so C14 is left out (a gap of the register, until the paper's
Supplementary Materials are in hand) and the computed section is not the paper's wherever C14 is stable; the C15 field
near Cr2Zr meets Figs. 11-13 at all 18 readings.

![Cr-Fe-Zr at 973 K computed without C14, and the C15 field against the paper's sections](../media/docs/wiki/images/cr_fe_zr_section.png)

*(a) Cr-Fe-Zr at 973 K computed without C14 (not the paper's Fig. 11); (b) the C15 field near Cr2Zr at 973, 1073 and
1148 K against readings of Figs. 11-13 with their tolerances. Drawn by `scripts/draw_cr_fe_zr_section.py`.*

**Cr-Zr and Fe-Zr (release 1.2.14).** Lafaye et al.'s 2019 Cr-Zr (Table 2) and 2020 Fe-Zr (Table 5) are registers of
data tier T1 (`cr_zr_lafaye_2019.yaml`, `fe_zr_lafaye_2020.yaml`), with the Laves models of the Cr-Fe register, held to
readings of the papers' calculated diagrams taken from their vector paths. Cr-Zr's solid state is met (bcc = C15 + hcp
at 1140.35 K, read 1140.32; bcc + C15 + C36 at 1803.67 K, read 1802.96); as printed, its liquidus lies about 100 K above
Fig. 3, a strict expected failure until the journal's Table 2 is checked. Fe-Zr meets six of Fig. 8's ten invariants
(at most 0.81 K), C15's congruent maximum and the pure elements; two misses come from a second printed C15 interaction
the figure was not drawn with, and two reactions of C36 are 25.5 K low with no cause found.

![Cr-Zr computed by AIMMS from Lafaye et al. (2019)](../media/docs/wiki/images/cr_zr_phase_diagram.png)

*Cr-Zr from Table 2 as printed (lines), with readings of the paper's Fig. 3: the solid state (circles) and the
equilibria with the liquid, not reproduced (crosses). Drawn by `scripts/draw_cr_zr_diagram.py`.*

![Fe-Zr computed by AIMMS from Lafaye et al. (2020)](../media/docs/wiki/images/fe_zr_phase_diagram.png)

*Fe-Zr from Table 5 (lines), with readings of the paper's Fig. 8 (circles); panel (b) the reactions of C36. Drawn by
`scripts/draw_fe_zr_diagram.py`.*

**Draft 3 of the plan (2026-11-10, release 1.2.8).** Zr-Fe-Cr comes first, on Lafaye et al.'s consistent descriptions
(D9; their 2019 Cr-Zr and 2020 Fe-Zr papers are held and transcribed since 1.2.14); Li-Zn and Mn-Zn are fitted by AIMMS to their papers'
invariants, data tier T2 with standard errors (D10); E10 is measured by hand (D11): each machine writes its record with
`write_platform_record.py`, and `test_platform_records.py` compares them (macOS arm64 and, since 1.2.13, Windows x64: the discrete outcomes equal, the floats to about ten times their measured
round-off differences); model 2
starts in parallel (PE6, D12); published atomistic values with their references are data tier T3 (D13).

![The Cu-Zn phase diagram computed by AIMMS from Kowalski and Spencer (1993), with the paper's calculated invariants](../media/docs/wiki/images/cu_zn_phase_diagram.png)

*Cu-Zn computed from the transcribed description (lines), with the paper's calculated invariants of Table 1 (circles). The dashed line at 229 C, beta decomposing into alpha + gamma, is an artifact: the ordering of beta' is not represented. Drawn by `validation/tests/kinetics_and_thermodynamics/computed_phase_diagrams/scripts/draw_cu_zn_diagram.py`.*

The class `material_models/phase_equilibria/` computes the equilibrium phases of multi-component materials and draws
them as phase diagrams (binary diagrams, ternary sections, isopleths, phase fractions against temperature), then the
spatial distribution of phases that solidification leaves. The method is described by its physics: a Gibbs-energy
model for each phase (substitutional solutions and the compound energy formalism on sublattices), and the equilibrium
as the constrained minimum of the system's Gibbs energy. The solvers are AIMMS's own C++; no third-party thermodynamic
or solidification solver or library is used, and no third-party database file is committed.

| Path | What it is |
|---|---|
| `vocabulary/` | what a state means (components, phases on sublattices, amounts, site fractions, chemical potentials, temperature, pressure; the phase rule) and what a transition means (a phase boundary, an invariant reaction) |
| `computed_phase_diagrams/` | model 1: equilibria, phase diagrams, driving forces, thermodynamic properties; the data register; publishes `phase_equilibrium/1`, `driving_force/1`, `solidification_path/1` (from PE5) |
| `solidification_microstructure/` | model 2: solidification paths, dendrite tips and spacings (PE6), phase-field solidification (PE7); reads model 1's payloads and publishes `solidified_microstructure/1` (from PE7) |

The two models never import each other.

## Current thermodynamics and microstructure capabilities

The implemented model now includes multicomponent equilibrium, Scheil solidification, two- and three-dimensional phase-field calculations, and the five-element zinc-rich alloy corner. The PE3 status in the development history below describes the initial analytic equilibrium stage. [Thermodynamic formulation, phase-field kinetics and validation](Theory-Phase-Equilibria-and-Solidification.md)

## Author decisions (2026-11-08)

| # | Decision |
|---|---|
| D1 | A class with two models, `computed_phase_diagrams` and `solidification_microstructure`. |
| D2 | The method is named by its physics, never by the name of a method community. Published descriptions, DFT and other published data may be used; no third-party database file is redistributed; parameters are transcribed from published papers with the source cited per parameter. |
| D3 | The solvers are AIMMS's own C++; no third-party thermodynamic or solidification solver is used, linked or called, not even as a reference. |
| D4 | Reference systems Zr-Fe-Cr-Nb and Zn-Cu-Mn; Zn-Li in the calibration list. |
| D5 | Solidification applications: additive manufacturing first, then casting. |
| D6 | AIMMS reads published DFT data; it does not run DFT. |
| D7 | Irradiation-modified equilibria at a later stage, for Zr-Fe-Cr-Nb. |

Published values enter only from papers the author supplies; nothing is typed from memory. Until a paper is supplied,
tests use analytic references and synthetic descriptions written by AIMMS, labeled as synthetic.

## Data tiers

Every parameter carries a *data tier* (so called because a "tier" in AIMMS is the architecture tier), and every result
reports the lowest data tier it used.

| Data tier | Source |
|---|---|
| T1 | a published assessed Gibbs-energy description |
| T2 | a fit by AIMMS (in `model_optimizer/`) to published data |
| T3 | published DFT energies placed on the scale of the pure elements |
| T4 | a labeled estimate, only so that a calculation completes |

## The data register

One YAML record per system (`computed_phase_diagrams/parameters/`, format in its `README.md`, loader
`model/data_register.py`). Each parameter holds its phase, type (G, L, TC, BMAGN), constituents, order, piecewise
temperature ranges of named coefficients, data tier, source, a second independent transcription and the check that
validates it. The loader refuses a broken rule with a message naming the parameter and the rule: no data tier or
source; T2 without its fit record; T3 without its DFT source, the reference state of every element in its
constituents, or a named database's version and identifier; T1 and T3 without a second transcription or with two
transcriptions that differ; a source file outside the user's projects folder; a check `none_yet` on a T1-T3 parameter
of a real register; an interaction's constituents out of the phase's declared order (an odd-order interaction changes
sign with it); a duplicate parameter in any order of its constituents; a phase of vacancies only; and a value that is
not plain YAML data. A run records the register's SHA-256 and the lowest data tier it used.

## Stages

| Stage | Content |
|---|---|
| PE0 | Class skeleton, vocabulary, model cards, ports, data register format; data-tier rules in tests |
| PE1 | Description reader; evaluator with derivatives; pure elements (done, 1.2.1; the published pure-element values of Dinsdale 1991 in 1.2.4) |
| PE2 | Minimizer: global stage, local stage, active set, global check (done, 1.2.2) |
| PE3 | Conditions and mapping: property diagrams, binary diagrams (the analytic part done, 1.2.3; E9 for Cu-Zn, 1.2.6; the other binaries next) |
| PE4 | Ternary sections and isopleths; gaps filled from published DFT (T3) and fits (T2) |
| PE5 | Ports, model builder and AI interface |
| PE6 | Model 2, levels 1 and 2: paths, tips, spacings, solute trapping |
| PE7 | Model 2, level 3 in two dimensions (the phase field) |
| PE8 | Additive manufacturing |
| PE9 | Casting |
| PE10 | Couplings to zircaloy cluster dynamics, printed materials, grain dynamics and the database |
| PE11 | Irradiation-modified equilibria for Zr-Fe-Cr-Nb (D7) |

## Documents and tests

- The plan: `docs/development_plans/phase_equilibria/PLAN.md`;
  the development plan and the theory are in the Overleaf project it names.
- Tests: `validation/tests/phase_equilibria/` (`vocabulary/`, `computed_phase_diagrams/`,
  `solidification_microstructure/`), in the CI fast tests.
