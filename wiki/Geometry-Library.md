# Geometry: Library

`geometry/library/` (release 1.4.10, Version 1.4.10; the turbine blade replaced in
repository because more than one model or study can start from it. The document is the solid modeling plan's section
"The Geometry Library" (`sec:geometry-library`).

| Folder | Content |
|---|---|
| `geometry/library/meshes/` | the stored meshes ([Geometry: Mesh Library](Geometry-Mesh-Library.md)); in `geometry/mesh/library/` until 1.4.10 |
| `geometry/library/solids/` | parametric solids rebuilt from cited sources, each driven by its parametric design table ([Geometry: Solid Modeling](Geometry-Solid-Modeling.md)) |

## The solids

| Solid | Source | What it is |
|---|---|---|
| `converging_diverging_nozzle` | NPARC Alliance archive, NASA Glenn, "Converging-Diverging Verification (CDV) Nozzle" (https://www.grc.nasa.gov/www/wind/valid/cdv/cdv.html) | an axisymmetric duct given by its areas and a cosine law, revolved as a fluid region and a wall; the case's one-dimensional analytic solution as cited data |
| `cylindrical_leading_edge` | Wieting, NASA TM-100484, 1987 (https://ntrs.nasa.gov/citations/19870017721) | the 3 in tube of a shock-interference heating experiment; its measured surface pressure and heat transfer, transcribed from the report's tables |
| `allison_c3x_vane` | Hylton et al., NASA CR-168015, 1983 (https://ntrs.nasa.gov/citations/19830020105) | the C3X vane's profile (78 tabulated points) with its ten radial cooling holes, each hole three rows |
| `film_cooled_turbine_blade` | `Blades model.SLDPRT`, a SOLIDWORKS part the author supplied, kept in the solid modeling document's Overleaf project (`literature/`), from GrabCAD's model "Gas turbine blade with internal cooling" (https://grabcad.com/library/gas-turbine-blade-with-internal-cooling-1) by Furkan Oskilink, shared with no license stated (no right to copy is granted), so the blade is rebuilt from dimensions measured on the file and nothing of the file is in the repository | a cooled rotor blade: a fir-tree root, a platform with seal fins and side pockets, a twisted airfoil of four circular arcs, a tip pocket, a radial cooling hole fed from the root, ten film holes; 72 rows, all measured; within 0.347 mm (rms 0.019 mm) of the file's display points. Since 1.4.11, in place of the Energy Efficient Engine's blade of 1.4.10 (author decision 2026-11-15/16) |
| `hypersonic_leading_edge` | `Leading_Edge_V5`, SOLIDWORKS parts and assemblies of the author's and Arian Ghazari's design, kept in the solid modeling document's Overleaf project (`literature/`); rebuilt from their feature dimensions, display tessellations and the assemblies' placements, nothing of the files copied | a sharp leading edge of a hypersonic wing cooled by heat pipes: porous nose, skins with ridges holding channels and wicks, ribs with their tubes, wing shell; six segments; 31 rows; within 6e-6 mm of the files' display points. Since 1.4.12; since 1.4.13 its nose a Kelvin lattice graded with the thickness (14 271 cells, 159 318 struts). Its thermal and structural simulation is planned: [Hypersonic leading edge](Hypersonic-Leading-Edge.md) |
| `cruise_missile` | `Perebie Cruise Missile.STEP`, Klass Faak's model from GrabCAD, kept in the Overleaf project's `literature/`; terms not established, so rebuilt from measurements of its exact geometry and nothing copied | a fluted body of revolution with nozzle and nose, two sets of three elliptical fins, three wings; 28 rows and three data files; body within 0.00014 mm (99 %), fins 0.081 mm, wings 0.27 mm of the file. Since 1.4.12 |

Each solid's folder holds its `parametric_design_table.csv` (every dimension, count and option a row: `measured`
with the source's page and table or figure, `assumed` with its reason, or `chosen`), its generator (no dimension
literal), the data files the table names, `source.json` and a `README.md` with a section "How to edit this solid".
Where the source is a solid model's file (the blade), a measured row names the file and how the value was measured on
it: a feature dimension, or a fit to the display tessellation.

## Building and editing

```
PYTHONPATH=. python -m aimms.discretization.library.write_solid <name> [--table PATH] [--set ROW=VALUE ...] [--mesh]
```

builds the solid from its table and writes STEP files, a drawing, the table used with its hash, the volume record
and the provenance into `<projects>/geometry_library/<name>/results/<UTC time>_<commit>[-dirty]_<name>/`. Nothing
generated is written into the repository. From Python:

```python
from aimms.geometry.library.solids import solid_module
nozzle = solid_module("converging_diverging_nozzle")
table = nozzle.load_table().with_entries({"wall_thickness": 5.0})
parts = nozzle.build(table)                    # {"fluid": Part, "wall": Part}
expected = nozzle.closed_form_volumes(table)   # mm^3
```

## Not imported

The turbine blade of the GitHub project HPT-Internal-Cooling is not imported (author decision 2026-11-15): its CAD is
"all rights reserved" under its asset notice. The library's cooled turbine blade is `film_cooled_turbine_blade`
(since 1.4.11; until then the Energy Efficient Engine's blade, rebuilt from NASA reports).

## Tests

`validation/tests/geometry/library/`: each table against its schema, the parts built to their closed forms or
estimates, edited entries followed, unusable entries refused with the file and the row named, the nozzle's stations,
and the document's tables held equal to the files. The turbine blade's comparison with its source is opt-in
(`AIMMS_TURBINE_BLADE_SOURCE_FILE`): the file is not in the repository; the reader that measured it,
`source_file_measurement.py` in the solid's folder, is. So are the leading edge's (`AIMMS_LEADING_EDGE_SOURCE_FOLDER`,
and `AIMMS_LEADING_EDGE_FULL=1` for the six segments) and the missile's (`AIMMS_CRUISE_MISSILE_SOURCE_FILE`). The
SOLIDWORKS reader the blade and the leading edge share is `solids/solidworks_files.py` (since 1.4.12).
