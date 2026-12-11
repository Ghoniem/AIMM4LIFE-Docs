# Geometry: Appearances

**Since:** Version 1.4.14 · **Package:** `geometry/appearance/` · **Document:** the solid modeling
document's section "The Appearance Library" (`sec:appearance-library`)

A rendering names a part's look instead of a color, as a CAD program names its appearances:

```python
from aimms.results.appearance import part_appearances
from aimms.results.appearance.pyvista_rendering import add_mesh_with_appearance, apply_environment

looks = part_appearances({"shell": "tungsten", "pipe": "eurofer_97", "pool": "lithium"})
# {"shell": "tungsten/satin", "pipe": "steel/satin", "pool": "lithium/liquid"}
add_mesh_with_appearance(plotter, mesh, "nickel/brushed", smooth_shading=True)
apply_environment(plotter)          # Poly Haven's CC0 studio image, fetched into ~/.aimms/appearance, hash checked
```

## What an appearance holds

The metallic-roughness parameters every renderer shares: base color (encoded sRGB and linear), metallic, roughness,
optional anisotropy and its rotation (brushed), clear coat, opacity, transmission and index of refraction (glass), a
raster opacity for renderers without transmission, and whether a part may tint it. 73 appearances:

| Group | Names |
|---|---|
| metals, finishes `polished`, `satin`, `brushed`, `cast` | `tungsten`, `nickel`, `brass`, `copper`, `aluminum`, `titanium`, `steel`, `stainless_steel`, `zinc` (all four); `gold`, `silver` (three); `chromium` (two) |
| liquid metal | `lithium/liquid` |
| anodized aluminum | `anodized_aluminum/silver`, `black`, `red`, `blue`, `gold`, `green`, `purple` |
| other materials | `plastic/glossy`, `plastic/matte`, `rubber/black`, `painted/glossy`, `painted/matte`, `ceramic/glazed`, `ceramic/unglazed`, `silicon_carbide/coated`, `carbon_carbon/woven`, `glass/clear`, `glass/frosted` |
| diagrams | `contrast/1` to `contrast/10` (matplotlib's `tab10`) |

## Where the numbers come from

- **Metals' colors** are computed, never typed: the normal-incidence reflectance F0 = ((n-1)^2 + k^2)/((n+1)^2 + k^2) of
  each metal's published optical constants (refractiveindex.info, CC0; Johnson and Christy, Weaver et al., McPeak et
  al., Querry, Mathewson and Myers, Karlsson and Ribbing), integrated against the CIE 1931 2 degree observer and
  illuminant D65 (the CIE's files, CC BY-SA 4.0) and converted to sRGB as CSS Color Level 4 defines it.
  `python -m aimms.results.appearance.metal_colors write` writes `data/metal_colors.yaml`.
- **Finishes and non-metal colors** (roughness, anisotropy, paints, plastics, ceramics, composites) are appearance
  choices, status `chosen`.
- **Lighting**: one CC0 studio image (Poly Haven's high-contrast Studio Small 03, 1k), fetched on demand and checked
  by SHA-256, never committed; VTK's generic filmic tone mapping (`apply_tone_mapping`, FXAA).

## One definition, every renderer

| Renderer | Function | Notes |
|---|---|---|
| PyVista, physically based | `pyvista_mesh_arguments(look)`, `pyvista_property_settings(look)` | VTK decodes colors by a power 2.2, so the encoded color is passed; anisotropy needs tangents (`with_tangents`) |
| PyVista, Phong | `pyvista_mesh_arguments(look, "phong")` | the stated fallback mapping `eq:appearance-phong` (chosen) |
| USD | `usd_preview_surface_inputs(look)`; `Appearance(..., appearance_name=...)` | opt-in: a stage without names is written as before |
| Blender | `blender_principled_inputs(look)`; a look item's `"appearance"` | socket names of Blender 5.1; a look without names is unchanged |

Defaults by material: `data/material_defaults.yaml` (tungsten `tungsten/satin`, printed tungsten `tungsten/cast`,
lithium `lithium/liquid`, EUROFER 97 `steel/satin`, carbon-carbon `carbon_carbon/woven`, ...); style `"realistic"`
(galleries and movies) or `"contrast"` (on request).

**The visibility rule** (`"realistic_with_visible_internals"`, the author's decision 2026-11-18): in an assembly whose
pieces are all one material, `part_appearances(parts, "realistic_with_visible_internals", outer=(skin,))` shows the
skin as its material and gives each internal piece, in the order given (neighbours one after the other), the first
physically based appearance of the library at least deltaEOK 0.10 from the skin and from the piece before (OKLab
lightness at least 0.45 and chroma at least 0.05, so a colored appearance, never a grey metal: the author's pass of
2026-11-18; an appearance not yet taken preferred; overlay colors kept away from with `avoid=`;
`geometry/appearance/visibility_rule.py`; thresholds in `data/material_defaults.yaml`).
These are display choices, not the pieces' materials: `part_appearance_record` says so in each run's record. The first converted script is the cathode's version 2 gallery
(`--style realistic_with_visible_internals|realistic|contrast|explicit`, the first the default; `explicit` draws
its old colors, the same `add_mesh` arguments).

**Brushing marks**: a brushed finish on a mesh with tangents (`with_tangents`) is drawn with a seeded normal map of parallel grooves (`brushing_marks` in `data/appearances.yaml`; `eq:appearance-brushing-marks`); `brushing_marks=False` turns them off.

## The gallery sheet

`python -m aimms.results.appearance.appearance_gallery` draws every appearance on a sphere (and each brushed finish on a
cylinder) under the studio image with tone mapping, in both shading modes, into
`<projects>/visualization/appearance_library/results/`.

![The appearance library, physically based](../media/docs/wiki/images/appearance_library_physically_based.png)

Tests: `validation/tests/geometry/appearance/`.
