# Fusion structures

`material_models/fusion_structures/` (package `material_models.fusion_structures`)

A material class since 1.8.0 (author decision 2026-11-12): the structural components of fusion devices,
first walls, blankets, their coolant manifolds and the shells around them (structural ring, vacuum vessel, shield), as
parametric solid models first and as the thermal and structural models meshed from them later. Its releases are the minor
1.8 of AIMMS for the blanket's solid model and the minor 1.9 for the creep-fatigue study (since 1.9.0).

| Model | Path | What | Status |
|---|---|---|---|
| [Fusion blanket](Fusion-Blanket.md) | `fusion_blanket/` | the dual-coolant lead-lithium blanket and first wall of the Fusion Nuclear Science Facility as a parametric solid model in two designs (the 2025 paper's section, the reference, and the 2015 Ground Rules'), each from one parametric design table | since 1.8.0 the plan (stages B0 to B5) and the inboard mid-plane section; since 1.8.1 the inboard segment of a sector with its closures and the main helium manifolds; since 1.8.2 the outboard segment (two blankets along the elliptic contour, zones of helium manifolds, tungsten shells); since 1.8.3 the sector's assembly (the divertor regions and three shells, sixteen sectors closing the torus); since 1.8.4 the defeatured meshes of the section and the inboard segment for thermal and structural models (the plan complete); geometry only |
| [First wall creep-fatigue](First-Wall-Creep-Fatigue.md) | `first_wall_creep_fatigue/` | the creep-fatigue lifetime study of the first wall and blanket structure under pulsed operation (EUROFER 97 with a tungsten layer): the plan, the inputs with their sources, the damage law on the material point | stage F1 of the creep-fatigue plan (1.9.1): one material point with damage, no wall yet |

## What the class has

- `README.md`, `PLAN.md` and the package; tests in `validation/tests/fusion_structures/`.
- No `vocabulary/` yet: a solid model declares no state and no transition. The vocabulary comes with the first model of
  the class that has physics.
- The solids are built through [`geometry/solid_modeling/`](Geometry-Solid-Modeling.md); nothing of the geometry tier lives
  in the class.
- Runs and results go to the group `fusion_structures` of the projects folder (the project `fusion_blanket`).

## The plan

`docs/development_plans/fusion_blanket/PLAN.md`; the source of truth is the Overleaf project `6af644e6b06094553071040a`,
copied into `docs/development_plans/fusion_blanket/source/`. Stages B0 and B1 (1.8.0), B2, the inboard
segment with the helium manifolds (1.8.1), and B3, the outboard segment with its manifold zones and tungsten shells
(1.8.2), and B4, the sector's assembly with the divertor regions, the structural ring, the vacuum vessel and the
low-temperature shield (1.8.3), and B5, the defeatured meshes of the section and the inboard segment (1.8.4), are built:
the plan is complete.

The creep-fatigue study (`first_wall_creep_fatigue/`, since 1.9.0) has its plan in the same document
(`sec:creep-fatigue-plan`, `sec:cf-inputs`, `sec:cf-material-point`): stages F0 to F9 on the minor 1.9; stage F0 (the
plan, the inputs and the database's gaps) and stage F1 (the damage law on the material point, since
since 1.9.3) and stage F4 (the structural model, since 1.9.4) are built; the author stopped the study there (F-D36), and the next study, the irradiated first wall (F-D37), takes over F9. Its runs and results
will go to the project `first_wall_creep_fatigue` of the group `fusion_structures`.
