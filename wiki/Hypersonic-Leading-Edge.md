# Hypersonic leading edge

`material_models/continua/hypersonic_leading_edge/` · class [Aerospace structures](Aerospace-Structures.md) ·
plan: the Overleaf project `6afb38b746562e5a870e5f54` (copy in `docs/development_plans/hypersonic_leading_edge/source/`)

Thermal and structural simulations of the nose leading edge of a vehicle based on the X-43A, at Mach 5, 8 and 10 at the
constant dynamic pressure of 1000 lb/ft^2, each a step load held 130 s:

- **Option A**, the reference: the X-43A's carbon-carbon nose (P-30X fibers, an unbalanced 3:1 weave; a SiC conversion,
  a CVD SiC and a CVD HfC coating; nose radius 0.050 in), passively cooled.
- **Option B**: the author's printed tungsten leading edge (the geometry library's `hypersonic_leading_edge` with the
  graded Kelvin lattice of release 1.4.13) built to the X-43A envelope; the heat-pipe zone's tubes supply lithium from a
  small pump at the back, the lithium wets the lattice, evaporates at the hot surface and returns through two return
  channels near the chines.

## Stage H0 (1.12.0)

- Six parameter files of 131 rows, each `{value, unit, status, source, label}` with the status measured (9), database
  (34), estimated (20), assumed (39), chosen (19) or gap (10); lithium and tungsten read through the fusion materials
  database, never retyped.
- Three parametric design tables: the coarse vehicle, option A's cartridge, option B's as a variant of the library
  solid's; the X-43A wedge's 2.8913 degrees and the tube's reach (1.47 mm behind the tip) computed from them.
- B-H01: the flight points recomputed from the file, equal to the plan's table to its printed digits.
- Option A's conductivities: NASA TM-4787's Tables 28 and 29 (K321 materials 27 and 28) transcribed and checked line by
  line; material 27 the default stand-in for P-30X.
- Option B's tungsten: a Ramberg-Osgood sheet through the yield and tensile points of the database's records (100 to
  1100 C) and the database's normalized creep law; the database's creep-rate record's unit corrected (it said 1/s;
  its values are log10 of the rate over the effective diffusivity).
- By the author's decision the Fusion-Database's `MatLab/` is not imported: tungsten's stress-strain curves, the
  two-term creep law and the effective diffusivity's constants are gaps for the author (`sec:hle-h0-gaps`).
- The document's tables are written from the files and held equal to its copy by a test.

## Stage H1 (1.12.1)

- Stage H0's gaps closed by the author's answers H-D30 to H-D34: tungsten's effective diffusivity of creep a new
  database record from the author's Tungsten Properties Handbook (Eq. 51); the two-term creep law and the rupture time
  measured rows from the handbook; Shen et al.'s curves read off the handbook's Fig. 24 as the Ramberg-Osgood sheet's
  check (B-H22(a) not met: the sheet is twice as strong as that plate, a strict expected failure); molar masses and the
  coating's strain limit as best guesses. The ballast's density is the one gap left.
- The database's creep record is normalized by D_eff in cm^2/s (not m^2/s as 1.12.0 read it); read so, it agrees with
  the two-term law within 0.87 to 1.24.
- The coarse vehicle (seven parts, shape rows assumed from the X-43A's three views) and option A's cartridge, built
  through `geometry.solid_modeling` from their tables; each part equals its closed form to 5e-15, no collisions;
  renderings, dimensioned drawings and cuts in `<projects>/hypersonic/hypersonic_leading_edge_model/results/`.

## Stage H2 (1.12.2)

- The author's answers of 2026-11-17 (H-D35 to H-D40): the ballast at tungsten's density, built to x_b = 859.2 mm;
  the two-term creep law the default; the handbook's Eqs. 52 and 53 read as printed (arc melted, powder
  metallurgy), with the conflict with the handbook's data recorded; printed tungsten at 0.75 of solid's strength
  (B-H22(a) still the solid sheet); the project name accepted.
- Option B's printed tungsten cartridge on the geometry library's code and graded lattice, through a view of its
  table: 14 segments (435.2 mm, 22 mm short of the X-43A's span), 153 supply tubes reaching 1.47 mm behind the tip
  with four outlets each, filled skin channels, end closures, the return slots near the chines, the manifold,
  collector, reservoir and pump; the lattice clipped to the tubes; the variant on the library's own proportions.
  Every part equals its closed form, no common volume (B-H23 to B-H28 met).

## Stage H3 (1.12.3)

- The author's change of option B's loop (H-D44): the tubes alternate, 77 supply and 76 return, between a supply plenum
  behind the rear face and a return plenum behind it (the return tubes cross the supply plenum as sleeves), the pump's
  delivery pipe and a port to the reservoir; the return slots, manifold and collector superseded; the built span
  432.2 mm; B-H24 to B-H28 restated and met.
- Level 3: the central and edge sections of both options as conforming quadratic meshes with named regions and face
  groups, option B's beam network in each section, the pore network of the whole span, the loop's liquid network for
  stage H6 and the maps between networks and meshes (B-H29, B-H31 to B-H33, B-H35, B-H36 met).
- Strict expected failures: B-H30 for the tubes of option B's edge section (meshed at one size, 0.6 mm, because the
  size field took the machine's 127 GB) and B-H34's plenum balance on the whole span (round-off).

## H-D45 (1.12.4): the perforated skin over the lattice

- The author's change of option B's nose (2026-11-17): the skin covers the Kelvin lattice (`nose_skin`, a solid smooth
  leading edge), the lattice an interior wick under it; the geometry library's solid unchanged.
- The holes: the cathode's hexagonal pattern on the developed outer surface (pitch 1.4 mm), the diameter falling from
  0.35 mm within 3.2 mm of the stagnation line to 0.15 mm (`eq:hle-hd45-diameter`), 17 rows, 5227 holes; each hole an
  outlet of the liquid network; the sections' skin homogenized (open fraction, the promoted cell's conductivity factor).
- Reused from the cathode by the promotion rule: `capillary_outlets.py` (to `solvers/linear_algebra/graph_channel_flow/`)
  and the perforated cell's in-plane conductivity (to `solvers/deterministic/pde/finite_elements/`).
- B-H37 to B-H44 met for option B; the variant's skin over the nose (6.13e-7) a strict expected failure. Open:
  `sec:hle-hd45-open` (the hole sizes, the law's shape, the outside pressure along the nose, the stage renumbering).

## Stage H4 (1.12.5): the aerothermal loads

- Equilibrium air (S1 on NASA Glenn's data, the minimizer holding it), the normal shock and the stagnation state; Sutton
  and Graves's line, 2.14, 5.92 and 9.64 MW/m^2 at Mach 5, 8 and 10 on the 1.27 mm nose, Fay and Riddell 0.948 to 1.108
  of it; Lees on the nose, the reference enthalpy on the wedge, the Newtonian pressure, the hot wall.
- The loads on stage H3's meshes (within 7.6e-3 of the stations' integrals) and the payload `aerothermal_surface_load/1`
  on the model's first port; the outside pressure at option B's holes for stage H6 (H45-5).
- B-H02 (b) and B-H45's frozen threshold strict expected failures; open: `sec:hle-h4-open`.
- The author's answers H-D46 to H-D51 (same release, `sec:hle-h4-answers`): the wedge's pressure by the oblique shock
  (3.88, 1.84, 1.34 kPa); the entropy layer by a mass balance on Billig's bow shock (assumed constants), 5 to 8 % off
  the wedge's flux near the nose, not swallowed on the cartridge; the jump at the tangency stays (B-H56) and the
  restated frozen threshold is missed by nitric oxide (B-H57), both strict expected failures; option B's stagnation line
  undrilled, a partition with 152 metering orifices making a nose zone (614 holes, 48.2 kPa) and a wedge zone (2460
  holes, 5.9 kPa), the return tubes behind it, every hole held (least margin 1.87 kPa); open: `sec:hle-h4-answers-open`.

## Stages (the minor 1.12)

H0 = 1.12.0 the skeleton and inputs (built); H1 = 1.12.1 the coarse vehicle and option A's cartridge (built); H2 = 1.12.2 the answers H-D35 to H-D40, the ballast and option B's cartridge (built);
H3 = 1.12.3 the alternating loop (H-D44), the sections, meshes and networks (built); H-D45 = 1.12.4 the perforated skin over the lattice (built); H4 = 1.12.5 the aerothermal loads (built); H5 = 1.12.6 option A's thermal march (built: 1031, 1724 and 2185 K at Mach 5, 8 and 10, Version 1.12.6); H6 = 1.12.7 option B's lithium loop and its coupled march (built: the loop sized and filled, the stagnation band
dry 1133, 2039 and 2642 K at 40 s and cooled 679, 1035 and 1334 K at 2 s, Version 1.12.7); H-D53 = 1.12.8 the coupled Newton march of the solid and the lithium (built: the cooled marches to 130 s, the band 1048, 1328 and 1432 K at Mach 5, 8 and 10, Version 1.12.8); H7 = 1.12.9 the structural response (built: H7 = 1.12.9 the structural response (Version 1.12.9: option B's largest von Mises 148, 305 and 332 MPa at Mach 5, 8 and 10, yield ratio up to 0.89, its struts yielding in bending in the linear model; option A's index up to 0.33, its coating beyond its strain limit in compression), Version 1.12.9); H8 = 1.12.10 the failure assessment, the comparison, the card and each option's
full-story movie by the cathode's script and act sequence (H-D29); the movies built (Version 1.12.10: option B in five acts and option A in three at Mach 5 and 10, in `visualization/animations/continua/hypersonic_leading_edge/`), the rest open.
