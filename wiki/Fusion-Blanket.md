# Fusion blanket

`material_models/continua/fusion_blanket/`
(package `material_models.continua.fusion_blanket`)

Class: [Fusion structures](Fusion-Structures.md). Status: since 1.8.0 the plan (stages B0 to B5) and the
inboard mid-plane section as a parametric solid model in two designs; since 1.8.4 **the plan is
complete** (B0 to B5: the section, the inboard and the outboard segment, the sector's assembly, the defeatured meshes).
**Geometry only: no physics has been run.** Files: `README.md`, `PLAN.md`, `ports.yaml` (no port yet), `model/`, `parameters/`, `studies/`.

The source of truth is the model's document, the Overleaf project `6af644e6b06094553071040a`, copied into
`docs/development_plans/fusion_blanket/source/` (its `.tex` and `.bib` files only); the code cites it by `\label`. The
sources are the author's folder of the design of the Fusion Nuclear Science Facility (read only; on Overleaf as
`literature/`): the 2025 paper (Alabdullah and Ghoniem, Fusion Eng. Des. 215, 114995), Ghazari et al. (Fusion Eng. Des.
172, 112756), the 2015 Ground Rules, the layout note, the outboard radial build, Marriott's CAD update, the first wall
slide and the 2020 SolidWorks files of the inboard helium manifolding.

## What it models

The blanket is a dual-coolant lead-lithium design in the steel F82H: helium cools the first wall and the structure, and
the lead-lithium that breeds tritium flows in channels lined with silicon carbide flow channel inserts, a stagnant layer
of lead-lithium between each insert and the steel. The machine has 16 sectors; the inboard first wall stands at R = 3.5 m
(the major radius 4.8 m less the minor radius 1.2 m and the scrape-off layer 0.1 m).

## The two designs

| Design | Source | Radial depth | Cells in a row | Back wall | Breeding channel (computed) |
|---|---|---|---|---|---|
| `reference_design` | the 2025 paper, with Ghazari et al. (author decision: the reference) | 50 cm | 5 | 1.8 cm | 19.3 cm (the papers' rounded value: "about 19.6 cm") |
| `ground_rules_design` | the 2015 Ground Rules, Table 3 | 65 cm | 9 | 3.0 cm | 26.2 cm (Table 3: 26.2 cm) |

Each design is one parametric design table ([Geometry: solid modeling](Geometry-Solid-Modeling.md)) of 25 rows,
`parameters/<design>/parametric_design_table.csv`; the same builder reads both. A row is `measured` (stated in a source or
read off it, the source naming the document and its page, table or figure) or `assumed` (no source gives it; the source
begins "assumed:" and gives the reason). 12 rows of each design are standing assumptions; no assumed value is data. A
dimension that follows from the rows is computed, never a second number.

## No sharp edges

Author's rule (2026-11-12): no hole (channel), corner or connector of the solid model has a sharp edge. Two rows of the
table give the fillets, with values that are not zero: `channel_fillet_radius` (2 mm) for every internal corner of a
helium channel, and `junction_fillet_radius` (15 mm) for every junction of two walls and of a stub with the back wall;
`first_wall_corner_radius` (3.8 cm) is the outside of the corner between the first wall and a side wall. The inserts and
the lead-lithium follow the filleted steel with concentric fillets (10 and 5 mm), so that the stagnant gap and the
insert's wall are uniform. Only the edges on the planes where the model is cut (the slice's top and bottom, the stubs'
end faces) stay sharp. A test holds it.

## The inboard mid-plane section (stage B1)

One sector wide (22.5 degrees) and four first wall channels high (96.4 mm). Six parts, one per material:

| Part | Material | Solids (reference / Ground Rules) | Volume, cm^3 (reference / Ground Rules) |
|---|---|---|---|
| `steel_structure` | F82H steel | 1 / 1 | 8,707.59 / 13,152.61 |
| `silicon_carbide_inserts` | silicon carbide (flow channel inserts) | 10 / 18 | 3,869.87 / 6,237.83 |
| `stagnant_lead_lithium` | lead-lithium (stagnant gaps) | 10 / 18 | 4,021.29 / 6,510.40 |
| `breeding_lead_lithium` | lead-lithium (breeding zones) | 10 / 18 | 38,095.44 / 42,659.06 |
| `first_wall_helium` | helium (toroidal channels of the first wall) | 4 / 4 | 6,639.20 / 7,355.08 |
| `poloidal_helium` | helium (poloidal channels of the walls and plates) | 214 / 361 | 1,992.13 / 4,019.92 |

Every volume has a closed form (Green's theorem on the plan's loops of lines and arcs; the first wall channels' rounds
exactly), and the kernel's volume equals it to 5e-14 relative (held to 1e-9). The parts of a design fill the outline's
prism (63,325.52 and 79,934.91 cm^3), and of the 15 pairs of parts no two have a volume in common. Each part and the
assembly are written as STEP files (mm). Named faces: `plasma_facing_surface` and each first wall channel's rounds.

```python
from material_models.classes.fusion_structures import section_parameters, section_solid_model

table = section_parameters.load_design("reference_design")            # or "ground_rules_design"
parts = section_solid_model.build_parts(table)                        # part -> geometry.solid_modeling.Part
files = section_solid_model.write_step_files(table, "step", parts)    # each part and the assembly
```

The study `studies/section_solid_model_gallery.py` builds, measures, checks and draws both designs into
`<projects>/fusion_structures/fusion_blanket/results/` with provenance (about 56 minutes).

## The inboard segment (stage B2)

Since 1.8.1: the section carried along the inboard first wall's contour, a straight leg at R = 3.5 m,
7 m high (assumed). Per the author's decision the sector's first wall is homogenized: its channel layer is one solid
(0.83 helium, 0.17 steel ribs); the poloidal channels of the walls are homogenized too (solid steel, the helium fraction
recorded). The rows `segment_detailed_first_wall_channel_count` and `segment_poloidal_channels` switch the detailed
channels on. The breeding cells are closed at both ends (3.8 cm, assumed); near the top closure a window through the
separation wall joins the two cells of each column, where the lead-lithium turns from the front row into the back row
(assumed); the inserts are open tubes that end 5 cm from the bottom closure and from the window. The two main helium
manifolds stand behind the back wall, R from 2.798 to 3.000 m at +-8.25 degrees, as in the 2020 CAD. The cavities' end
edges and the windows' rims are rounded (no sharp edge).

Volumes in liters, solids in parentheses:

| Part | Reference design | Ground Rules design |
|---|---|---|
| `steel_structure` | 708.38 (2) | 1,176.26 (2) |
| `first_wall_channel_zone` | 584.27 (1) | 647.27 (1) |
| `silicon_carbide_inserts` | 264.71 (10) | 426.68 (18) |
| `stagnant_lead_lithium` | 275.07 (10) | 445.33 (18) |
| `breeding_lead_lithium` | 2,765.89 (5) | 3,108.86 (9) |
| `helium_manifolds` | 105.14 (2) | 105.15 (2) |
| `manifold_helium` | 463.51 (2) | 463.52 (2) |
| all parts inside the outline | 4,598.33 | 5,804.40 |
| a turnaround window (cm^3) | 601.13 | 198.20 |
| box (mm) | 2693.236 to 3500, +-676.092, +-3500 | 2546.119 to 3500, +-676.092, +-3500 |

```python
from material_models.continua.fusion_blanket.model import inboard_segment_solid_model
from material_models.classes.fusion_structures import section_parameters

built = inboard_segment_solid_model.build_segment(section_parameters.load_design("reference_design"))
built.parts["steel_structure"].measure(3)          # every part is built once, in one state of the kernel
built.common_volumes()                             # 21 pairs, intersected in that state: all 0.0
inboard_segment_solid_model.write_step_files(built, "step")
```

**The assembly movie** (`studies/inboard_assembly_movie.py`, 61.6 s, 1920 x 1080;
[the movie](../media/visualization/animations/continua/fusion_blanket/inboard_segment_assembly.mp4);
[Animations](Animations.md)): on a shortened display segment the inserts, the stagnant and the breeding lead-lithium, the
channel zone, the manifolds, the side and the top closure arrive in nine steps, each along the machine's axis and
seating where the built model has it; an exploded view closes; the view pulls back to the full 7 m and ends on the cut at
the mid-plane with the detailed section of stage B1. It is not a simulation; its sequence and shots are data of the
study, to be extended to the sector in stage B4.

The study `studies/inboard_segment_gallery.py` takes 5 minutes for both designs.

## The outboard segment (stage B3)

Since 1.8.2: the two outboard blankets along the first wall's elliptic contour (center R = 4.05 m,
semi-axes 2.05 m and 3.5 m, through 6.1 m at the mid-plane, cut at +-3.3 m; the vertical semi-axis and the height are
assumed). The layers behind the first wall are ellipses with both semi-axes longer by the depth. From the plasma
outward: the first blanket, a homogenized zone of helium manifolds (5 cm), the gap (5 cm) with the tungsten kink shell
and the two vertical stabilizing shells (3 cm thick, assumed), the second blanket and its manifold zone. The reference
design has the OB Radial Build's 28 and 72 cm (walls from Table 4, assumed; breeding channels 7.7 and 30.1 cm follow);
the Ground Rules design is Table 4 (40 and 60 cm; 13.7 and 24.1 cm), zone by zone. The sector spans 22.5 degrees at every
height: eight cells in a row (assumed), which widen toward the mid-plane, between plates and side walls of constant
thickness. Each row's cavity ends one closure plate below the cut plane; a window through the separation wall joins the
two cells of a column near the top; the inserts are open tubes; the first wall's channel layer is homogenized. Every
long edge, cavity end and window rim is rounded (no sharp edge). The maintenance port is not modeled.

Volumes in liters, solids in parentheses:

| Part | Reference design | Ground Rules design |
|---|---|---|
| `first_blanket_steel_structure` | 1,323.44 (1) | 1,596.42 (1) |
| `first_blanket_first_wall_channel_zone` | 471.63 (1) | 471.63 (1) |
| `first_blanket_silicon_carbide_inserts` | 332.63 (16) | 388.87 (16) |
| `first_blanket_stagnant_lead_lithium` | 348.56 (16) | 404.45 (16) |
| `first_blanket_breeding_lead_lithium` | 2,131.61 (8) | 3,771.91 (8) |
| `first_blanket_manifold_zone` | 840.02 (1) | 853.58 (1) |
| `second_blanket_steel_structure` | 2,399.07 (1) | 2,088.36 (1) |
| `second_blanket_first_wall_channel_zone` | 364.71 (1) | 370.93 (1) |
| `second_blanket_silicon_carbide_inserts` | 554.81 (16) | 508.72 (16) |
| `second_blanket_stagnant_lead_lithium` | 569.67 (16) | 523.83 (16) |
| `second_blanket_breeding_lead_lithium` | 8,951.76 (8) | 7,295.36 (8) |
| `second_blanket_manifold_zone` | 940.01 (1) | 940.01 (1) |
| `kink_shell` | 151.67 (1) | 154.52 (1) |
| `stabilizing_shells` | 182.25 (2) | 185.62 (2) |
| all parts inside the outline of the first blanket | 4,607.86 | 6,633.29 |
| all parts inside the outline of the second blanket | 12,840.02 | 10,787.21 |
| plasma-facing surface (m^2) | 15.9866 | 15.9866 |
| breeding channels, first and second blanket (cm) | 7.7 and 30.1 | 13.7 and 24.1 |

```python
from material_models.continua.fusion_blanket.model import outboard_segment_solid_model
from material_models.classes.fusion_structures import section_parameters

built = outboard_segment_solid_model.build_outboard_segment(section_parameters.load_design("reference_design"))
built.parts["first_blanket_steel_structure"].measure(3)     # every part is built once, in one state of the kernel
built.common_volumes()                                      # 91 pairs, intersected in that state: all 0.0
outboard_segment_solid_model.write_step_files(built, "step")
```

The study `studies/outboard_segment_gallery.py` takes 230 minutes for both designs;
`studies/outboard_assembly_sequence.py` holds the outboard parts' assembly sequence and exploded view as data, for the
outboard segment's movie (below); the sector's sequence of stage B4 joins them.

**Dimensioned drawings** (`studies/outboard_segment_drawings.py`, since 2026-11-13, no new version; the document's
`sec:outboard-drawings`): five drawings of each design, drawn headless from the parametric design table through the
model's own profile functions, as vector PDF and PNG in the projects folder: the poloidal plane (the contour's ellipse
with its center and semi-axes, the radii, the heights of the segment and of the shells), the cut at the mid-plane (the
sector's angle and widths, the cells, the plates, the side walls, the segment's radial build), the radial build as
strips (the fifteen zones of each blanket), one cell of the first blanket (the first wall's layers, the lining, every
round's radius) and the top end (the closure, the turnaround window, the inserts' ends). The script has no dimension
of the blanket in it: what is written beside a dimension line is a row of the table or follows from rows, so an edited
table changes the drawings with no edit of the code (a test does it, and doubles every length to find the same sheets
at twice the size). The model's document shows them, with the pictures of stage B3 and a table of every dimension and
its rows.

**The assembly movie of the outboard segment** (`studies/outboard_assembly_movie.py`, 60.4 s, 1920 x 1080;
[the movie](../media/visualization/animations/continua/fusion_blanket/outboard_segment_assembly.mp4);
[Animations](Animations.md)): driven by the sequence's data of stage B3. The second blanket's steel stands and what it
holds rises in place; the zone of its helium manifolds seats from behind, and the tungsten shells, the first blanket's
manifold zone and the first blanket arrive from the plasma's side, each along the radial line of the sector's middle
(the parts are curved and nested about the plasma, so they do not slide along the machine's axis as the inboard prisms
do). Then a close view of the top end, the whole segment, the exploded view, a turn about the segment and the cut at
the mid-plane. While the pieces arrive the model is cut for display through the middle of a column, and the caption
says so: the cut is the movie's, every part is whole. It is not a simulation; the seated state is the built model,
whose 91 pairs of parts were checked in stage B3.

## The sector's assembly (stage B4)

Since 1.8.3: the sector of 22.5 degrees assembled from the inboard segment, the outboard segment, the
two divertor regions and three shells, the structural ring, the vacuum vessel and the low-temperature shield (author
decision 3: simple shells), 25 parts built once in one state of the kernel (`model/sector_assembly_solid_model.py`;
the inboard segment's parts carry the prefix `inboard_`).

- **The shells** (`eq:shell-loop`): each the space between two closed loops of one family turned over the sector: the
  outboard layer ellipse behind the outboard segment (at the depth of the segment and the shell's offset), the
  horizontal line at the ellipse's top, the vertical inboard leg behind the inboard stubs' end faces (2.746 m in the
  reference design), joined by rounds of `shell_corner_radius` (50 cm, assumed) plus the offset: tangent everywhere, so
  sharp edges only on the sector's bounding planes. The structural ring 20 cm and the vacuum vessel 10 cm (the Ground
  Rules and the OB Radial Build), the low-temperature shield 23 cm inboard (the Ground Rules) and 17 cm (the OB Radial
  Build, the reference design) or 20 cm (the Ground Rules design) outboard and over the top, gaps of 2 cm.
- **The divertor regions** (`eq:divertor-loop`): one homogenized solid at each end between the two segments' ends and
  the structural ring, its plasma-facing face the line from the inboard first wall's end to the outboard one's (756 mm
  from the plasma at the nearest).
- **The radial builds** (`tab:sector-radial-build`): inboard 132.4 cm from the first wall to the shield's back in the
  reference design (the Ground Rules: 123 cm with 20 cm of undefined gaps; the stubs and the 2020 CAD's manifolds take
  25.4 cm in front of the ring); outboard the OB Radial Build's 162 cm and its two gaps of 2 cm.
- **The checks of B-B14** (`sec:sector-checks`): every pair of parts whose boxes meet intersected in the build's state;
  every part inside the sector's wedge (`eq:torus-closure`: then no part of one sector meets another sector); the eight
  bodies of revolution (the shells, the divertor region, the manifold zones and the tungsten shells) patterned sixteen
  times about the axis and fused into closed rings of sixteen times their volume; the three steel structures against
  the next sector's. In both designs no two of the 25 parts have a volume in common (300 pairs; 200 and 194 intersected, the others with boxes apart), no part has a volume outside the sector's wedge, the eight rings of sixteen copies are closed with sixteen times their part's volume (within 2.2e-13), and the steel structures meet the next sector's in no volume; the shells' and the divertor regions' volumes are their quadratures within 7e-15.
- **The gap between the sectors**: `sector_assembly_gap` is read, and a gap other than zero is refused (it would set
  the side walls of both segments in by half of it, a change of the builders of stages B1 to B3).

```python
from material_models.classes.fusion_structures import section_parameters
from material_models.continua.fusion_blanket.model import sector_assembly_solid_model
built = sector_assembly_solid_model.build_sector(section_parameters.load_design("reference_design"))
built.common_volumes()                       # 300 pairs: the boxes apart, or intersected in the build's state: all 0.0
built.outside_volume("structural_ring")      # the part outside the sector's wedge: 0.0
built.closed_ring("structural_ring")         # 16 copies fused: one solid of 16 times the volume
sector_assembly_solid_model.write_step_files(built, "step")
```

The study `studies/sector_assembly_gallery.py` (52 minutes for both designs on macOS arm64) writes the STEP files, five pictures, the document's
tables and the lock; it stops on a signal after its checkpoint and resumes bit for bit (`--resume`).
`studies/sector_assembly_sequence.py` joins the two segments' sequences with the shells and the divertor regions (data
only; no movie of the sector is made).

## The defeatured meshes (stage B5)

Since 1.8.4: the meshes thermal and structural models start from (`model/defeatured_meshes.py`,
`sec:defeatured-meshes`), each ONE conforming mesh of quadratic tetrahedra through
`geometry.solid_modeling.to_conforming_mesh` (one set of nodes on every interface):

- **the section**: the steel, the silicon carbide inserts, the stagnant and the breeding lead-lithium; the helium not
  meshed (its walls are the steel's groups `first_wall_channel_walls` and `poloidal_channel_walls`, where the coolant's
  film coefficient and pressure act); the poloidal channels kept as holes; every round kept; groups
  `plasma_facing_surface`, `breeding_cavity_walls`, `stub_end_faces` (the rollers of the paper's Fig. 16) and the two cut
  planes;
- **the inboard segment**: the steel, `first_wall_zone` (the first wall over its whole thickness, homogenized),
  `breeding_zones` (each column's cavity, homogenized) and the manifolds' ducts; groups `plasma_facing_surface`,
  `stub_end_faces`, `manifold_helium_walls` and the segment's ends.

The structural mesh is the load-carrying regions of the thermal mesh on the same nodes (a node map: a temperature
carries over without interpolation). Every choice is a row of `parameters/defeatured_meshes.yaml` (13 rows, 5 assumed
with their reasons, 8 chosen). The checks of B-B15 are made on the mesh's own arrays: each region's isoparametric volume
within 2e-3 of its solid's, the faces two regions share exactly the interface groups' triangles, the interfaces' and the
boundary's areas within 2e-3, no inverted element. In the four meshes of run `20261116_163959_86e58e55_defeatured_meshes` (25 minutes, macOS arm64) every region's volume is its solid's within 6.8e-4 (the section's steel; the segments within 3.6e-4), the faces two regions share are exactly their interface's triangles in every mesh, the interfaces' areas agree within 2.6e-4 and the boundary's within 4.9e-4, and no element is inverted; the thermal meshes have 1.68 and 2.07 million nodes (the sections of the reference and the Ground Rules design) and 1.73 and 2.30 million (the segments).

```python
from material_models.continua.fusion_blanket.model import defeatured_meshes
from material_models.classes.fusion_structures import section_parameters
built = defeatured_meshes.build_defeatured_solid(section_parameters.load_design("reference_design"), "section")
thermal = defeatured_meshes.thermal_mesh(built)               # a region per part, named faces, interfaces
structural, node_map = defeatured_meshes.structural_mesh(thermal, defeatured_meshes.STRUCTURAL_PARTS["section"])
defeatured_meshes.check_mesh(thermal, built)                   # B-B15
```

The study `studies/defeatured_meshes_study.py` writes the `.msh` files, the node map and a picture per design and solid
into the projects folder, stops on a signal and resumes with the meshes not yet made.

**The plan is complete.** Its open items (the document's `sec:status`): `sector_assembly_gap` refused unless 0; the
shield over the top with the outboard thickness; the divertor region homogenized; no movie of the sector; no mesh of the
outboard segment or of the whole sector; the ports, ducts, supports and connectors not modeled.

## The plan

| Stage | Release | Content | State |
|---|---|---|---|
| B0 | 1.8.0 | the document, the model's skeleton, the two tables | built |
| B1 | 1.8.0 | the inboard mid-plane section as solids, both designs | built |
| B2 | 1.8.1 | the inboard segment along the first wall's straight leg, with a homogenized first wall, its closures and turnaround windows, the main helium manifolds of the 2020 CAD | built |
| B3 | 1.8.2 | the outboard segment along the elliptic contour: two blankets (28 and 72 cm; Table 4's 40 and 60 cm in the Ground Rules design), the zones of their helium manifolds, the tungsten shells | built |
| B4 | 1.8.3 | the sector's assembly: the two segments, the divertor regions and the structural ring, the vacuum vessel and the low-temperature shield as shells; every pair of parts, the sector's wedge and 16 sectors closing the torus; STEP per part | built |
| B5 | 1.8.4 | defeatured meshes for thermal and structural models: the section and the inboard segment, each one conforming mesh with the loads' named faces, the structural mesh on the thermal mesh's nodes; B-B15 | built |

The first wall's poloidal contour of stage B2 is generated from the plasma's parameters with assumed values chosen as the
best visual approximation of Marriott's CAD: a straight inboard leg and an elliptic outboard arc, each value a standing
assumption.

## Tests

`validation/tests/continua/fusion_blanket/test_section_solid_model.py`: the tables and the document's copies,
the plan's closed forms, the radial builds against the sources, no sharp edge, the solids against their closed forms and
the locked reference (made on Windows x64), the STEP files read back, a small variant with every pair of parts checked.
The whole study runs with `AIMMS_FUSION_BLANKET_FULL=1`. `test_defeatured_meshes.py` holds the meshes: the controls, the document's tables, B-B15 in the four full meshes as locked, and the study on the reduced solids (stopped and resumed, the meshes read back and checked again); the full study opt-in. `test_sector_assembly.py` holds the sector: its rows and what is refused, the loops, the radial builds, the volumes; the shells built alone, a stopped study resumed, the reduced sector against the locks of stages B2 and B3 and its own, the STEP files; the full designs opt-in. `test_inboard_segment.py` holds the segment: its rows, its closed forms,
both designs built and checked (volumes, windows, rounded edges, 21 pairs of parts, the lock), the STEP files and the two
switches. `test_outboard_segment_drawings.py` holds the drawings to the table (a changed entry, every length doubled,
the document's table of the dimensions) and `test_outboard_assembly_movie.py` the outboard movie's schedule to the
sequence's data and the repository's copy to its record.
