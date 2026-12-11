# Aerospace structures

`material_models/aerospace_structures/` (package `material_models.aerospace_structures`)

A material class since 1.12.0 (the hypersonic leading-edge plan's decision H-D10, 2026-11-16): the hot
structures of hypersonic and space vehicles (leading edges, nose caps, their cooling and their attachment) as
parametric solid models and the thermal and structural models meshed from them. Its releases are the minor 1.12 of
AIMMS (H0 = 1.12.0 to H6 = 1.12.7; H-D45 took 1.12.4 and H-D53 1.12.8, so H7 = 1.12.9 and H8 = 1.12.10).

| Model | Path | What | Status |
|---|---|---|---|
| [Hypersonic leading edge](Hypersonic-Leading-Edge.md) | `hypersonic_leading_edge/` | the nose leading edge of a vehicle based on the X-43A in two options: (A) the X-43A's coated carbon-carbon, the reference; (B) the author's printed tungsten with a graded Kelvin lattice nose cooled by lithium that evaporates at its surface | stage H8's movies (1.12.10): the full-story movies of both options; stage H7 (1.12.9) the structural response over the 130 s exposure, on stages H0 to H6 (the solids, sections and networks, the aerothermal loads, both thermal marches); see Version 1.12.10 |

The class has no `vocabulary/` yet; it comes with the first stage that has physics (H4). Tests:
`validation/tests/aerospace_structures/`. Runs and results: the group `hypersonic` of the projects folder.
