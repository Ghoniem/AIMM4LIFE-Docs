# Geometry: Foam Generator

`geometry/generators/foam/` turns the edge network of a three-dimensional polycrystal into a periodic open-cell foam. Every grain edge (triple line) becomes a strut and every quadruple point a node. The input is the payload `grain_edge_network/1` of `geometry/generators/grain_edge_network.py` ([Geometry-Generators](Geometry-Generators.md)), and the output is a `LatticeGeometry` ([Geometry-Representations](Geometry-Representations.md)). That is the same object the printed-lattice generator makes, so the same ligament march can load it. The foam is periodic, as the grain network is: it is a representative volume of the polycrystal's foam. Its user is the porous-materials model `material_models/networks/grain_edge_foam_ligament_network/` (`model/simulation_driver.py` imports `FoamSpec` and `foam_from_edge_network`). The package has no README. This page is written from the module docstring of `edge_network_foam.py`, the only module.

## Module `edge_network_foam.py`

### `FoamSpec` (dataclass; named strings and numbers)

| Field | Default | Meaning |
|---|---|---|
| `cell_size` | 2.0 | mean equivalent-sphere diameter of the cells (grains), in the lattice's length unit; the network is scaled by one factor so that its grains have it |
| `strut_radius` | 0.1 | mid-span radius of every strut, as a value or as a per-edge `Distribution` (`geometry.generators.lattice.lattice_spec`) |
| `radius_rule` | `"uniform"` | `"uniform"`, or `"length_law"`: the mid-span area of an edge of length l is multiplied by d1 + d2 / eta^b, with eta = l / l_mean (Jang, Kraynik and Kyriakides 2008, as used by Harb et al. 2013), so shorter edges are thicker |
| `profile` | `"prismatic"` | the area along each edge, as `ligament_sections.AreaProfile`: `"prismatic"`; `"jang"`, with A(xi)/A0 = c1 xi^4 + c2 xi^2 + 1 (thick at the nodes); or `"measured"` |
| `jang_material`, `jang_constants` | `"aluminum"`, `()` | `"aluminum"` or `"polyurethane"` (the constants of Harb et al.), or explicit (c1, c2, d1, d2, b) |
| `measured_stations`, `measured_areas` | `()` | the table of the `"measured"` profile, divided by its value at mid-span |
| `length_ratio_limits` | (0.5, 2.0) | the range to which eta is clipped by both Jang laws, since tessellations have far shorter edges than real foams |
| `collapse_short_edges` | 0.15 | edges shorter than this fraction of the mean edge length are collapsed; 0 keeps every edge |
| `node_zone_factor` | 1.0 | the factor of the node zones (the march's rigid offsets) |
| `points_per_edge` | 9 | the stations along an edge where the radius is given; a curved edge is resampled to this many points at equal arc length |
| `relative_density` | `None` | when given, one factor on every radius is solved so that the foam has this relative density |
| `section_shape` | `"circle"` | the strut section, recorded for the march (`NETWORK.section_shape`) |
| `seed`, `length_unit`, `extra` | 1, `"mm"`, `{}` | the random seed, the length unit and free extra settings |

`validate()` checks the fields. `jang(mean_length)` gives the Jang profile, and `clipped(lengths)` gives the clipped length ratios.

**Short edges.** When an edge is collapsed, its two quadruple points merge at its midpoint, and the polylines of the other edges at those points are bent to the new node. After the radii are set, a strut no longer than the node zones at its two ends (1.05 `node_zone_factor` times the node radii) is collapsed too. The foam is rebuilt until no such strut is left, and the count is recorded as `collapsed_stubs` in the settings.

**Density.** The density is solved with the closed form (`LatticeGeometry.relative_density`, with the node-overlap correction) where its assumption holds. Otherwise it uses voxel integration on a fixed grid of one third of the mean mid-span radius. The method is recorded as `density_method`. Node blobs take the largest mid-span radius of their struts.

### Functions

| Function | Inputs, outputs |
|---|---|
| `foam_from_edge_network(record, spec) -> LatticeGeometry` | the periodic foam of a `grain_edge_network/1` record |
| `resample(points, n)` | `n` points at equal arc length along a polyline, with both ends kept exactly |
| `arc_length(points)` | the length of a polyline |
| `relative_areas(spec, lengths, stations)` | A(s) / A_mid at the arc-length fractions `stations` of every edge |
| `mid_span_radii(spec, lengths)` | the mid-span radius of every edge: the value or the draws of its distribution, times the length law |
| `collapse_edges(vertices, edges, shifts, polylines, box, short)` | merges the two ends of every edge for which `short(f, length)` holds, shortest first |
| `collapse_short_edges(vertices, edges, shifts, polylines, box, fraction)` | `collapse_edges` applied to the edges shorter than `fraction` of the mean arc length |

## Options (named strings)

- `RADIUS_RULES = ("uniform", "length_law")`
- `PROFILES = ("prismatic", "jang", "measured")`
- `FOAM_SECTION_SHAPES = ("circle", "ellipse", "reuleaux_triangle", "three_cusp_hypocycloid")`
- `jang_material`: `"aluminum"` or `"polyurethane"` (`ligament_sections.JANG_CONSTANTS`)

## Third-party libraries

NumPy and SciPy (`scipy.optimize.brentq` for the density factor). It needs no optional library.

## Tests

- `validation/tests/geometry/test_edge_network_foam.py`: foams from generated tessellations, the Jang constants and the arc lengths.
- `validation/tests/interfaces/test_grain_foam_coupling.py`: the grain-to-foam coupling.
- `validation/tests/networks/grain_edge_foam_ligament_network/test_simulation_driver.py`: the model's driver.

## Related pages

[Geometry-Generators](Geometry-Generators.md), [Geometry-Lattice-Generator](Geometry-Lattice-Generator.md), [Geometry-Representations](Geometry-Representations.md), [Porous-Materials](Porous-Materials.md), [Theory-Grain-Edge-Foams](Theory-Grain-Edge-Foams.md), [Polycrystal-Grain-Dynamics](Polycrystal-Grain-Dynamics.md), [Internal-Interfaces](Internal-Interfaces.md).
