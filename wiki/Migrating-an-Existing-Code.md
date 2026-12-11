# Migrating an existing code

Most AIMMS models were migrated twice: from a research code into ENNDS, then from ENNDS (tag `aimms-freeze`, commit
`eaae7e1e`) into `material_models/` in phase 2 (0.2.0); their solvers and meshes moved again into `solvers/` and
`geometry/` in phase 3 (0.3.0). The method is the same each time: freeze, lock, move, rename, refactor. The short
list for a new model is on [Adding a material model](Adding-a-Material-Model.md); this page gives the reasons and the
lessons recorded in the plans.

## The principles

From `CLAUDE.md` ("Migration rules") and the development plan:

> **Physics does not change.** No rate kernel, parameter or stoichiometric coefficient is altered in a move.

> **Move, then rename, then refactor**, as three separate commits, with the regression tests run between them.
> DisloCluster records that regrouping algebraically identical terms moves the tenth significant digit; keeping the
> steps apart makes any such shift attributable.

> **Every migration is held to its locked reference**: to round-off where the arithmetic is the same, to the digits
> of the record where it is not. Never delete or weaken an inherited test or loosen a tolerance to make it pass; if
> a test cannot run for an environmental reason, skip it with a precise reason.

> **The source repositories are frozen, not deleted.** Code is copied at a tagged commit, and the commit is recorded
> in the model card's `lineage`. History stays in the frozen repository, which remains the reproducible record for
> papers that already cite it.

## The steps

| Step | What is done | Check |
|---|---|---|
| 1. Freeze | record the commit of the source in `model_card.yaml` (`lineage`), `APPLICATION.md` and `docs/development_plans/applications/APPLICATIONS.md` | none; nothing is written to the source |
| 2. Lock | export the commit with `git archive` into a scratch directory, build it there, run it, and keep its outputs with a manifest | two runs give the same output; see Locked references |
| 3. Move | `git mv` or a verbatim copy into the model | the locked outputs are reproduced; pure renames are byte-identical |
| 4. Rename | file, directory, module and import names only, by the naming rules | the same outputs as after the move |
| 5. Refactor | paths, drivers, run records, `ports.yaml`, `model_card.yaml`, README and PLAN; the network declared to the engine | the locked outputs, and the declaration equal to the kernel at round-off |

Each of steps 3 to 5 is one commit.

## The migrations in AIMMS

| Release | What moved | How it was held |
|---|---|---|
| 0.2.0 (phase 2) | every ENNDS materials application from `application_fields/` to `material_models/<class>/<model>/`, tests and references to the same path under `validation/tests/` | three commits per application; every work package matched its baseline at the new path (for example discrete DD 515 passed, 52 skipped; polycrystal plasticity 145 passed); four hash-locked discrete-DD test files keep their ENNDS import line through a test-side alias |
| 0.2.1 | grain-growth stage 0 from `polycrystal_plasticity/` to `polycrystal_grain_dynamics/` | `git mv`, then imports, then documents |
| 0.3.0 (phase 3) | the solvers from `graph_state_dynamics/solver/` and from the models to `solvers/`; meshes and mesh I/O to `geometry/` | every old engine name kept as an alias shim; ten CVODE configurations of EUROFER 97 byte-identical; the null-space solver bit-identical in 8 cases; the zirconium mesh byte-identical |
| 0.4.0 | discrete DD's `microstructure_import.sample` split into `draw_loops` and `build_loops` | a refactor with the same random draws in the same order |

The table of every 0.3.0 move is in the CHANGELOG and

The ENNDS migrations themselves (Stages 0 to 7: EUROFER 97, zirconium, dislocation-density viscoplasticity, the
woven composite, crystal plasticity, and others) are recorded with their commits in the ENNDS repository.

## Frozen sources are read, never edited

| Source | Frozen at | Model |
|---|---|---|
| ENNDS | tag `aimms-freeze` (`eaae7e1e`, ENNDS v9.10.0, engine 4.0.0) | every inherited model |
| RadCluster (`github.com/Ghoniem/RadCluster`) | `main` at `cf62e56`, code in `RadCluster_2_1/` | EUROFER 97 cluster dynamics |
| DisloCluster | `main` at `735c552` | both zirconium models |
| Cyclic-Plasticity | tag `v1.2.1` (`df52292`) | material-point dislocation density |
| Fisher | `main` at `2aad261` (`fnet` 0.1.0) | woven composite |
| LLNL ExaCMech | tag `v0.4.3` (`9ca5913`), with SNLS `v0.4.2` | crystal plasticity |
| Fracture | tag `v4.1.1` (`32d6e2d`) | brittle fracture |
| MoDELib | 2.2.0 (`e8f7238`), under the written permission of G. Po | discrete DD (references) |
| the z-pinch heat flux code | `8352c90` | z-pinch heat flux model |
| Fusion-Database | its seven property modules | fusion-materials database |

A frozen source is read only with `git show`, `git ls-tree`, `git grep` or `git archive`. Nothing is fetched,
checked out, stashed, tagged or built inside it. To run its code, export a snapshot into a scratch directory and
build there. `CLAUDE.md` extends the rule to the working trees of `D:/GitHub/RadCluster`, `D:/GitHub/DisloCluster`
and `D:/GitHub/ENNDS`: they change only when the author explicitly asks, in a worktree.

Two details recorded at Stage 0:

- RadCluster's test scripts insert `d:/GitHub/RadCluster/RadCluster_2_1` into `sys.path`. Copies with that path
  pointed at the snapshot were run, with `PYTHONDONTWRITEBYTECODE=1`.
- On Windows, RadCluster `main` has over-long paths in `docs/Literature/`. `git archive` of `RadCluster_2_1/` avoids
  the problem.

## `aimms/engine/frozen_source.py`

Where a model's kernels are not migrated, or its data may not be redistributed, the model calls the frozen source
through a read-only snapshot. `FrozenSource` provides it (inherited from ENNDS with the engine):

| Argument | Meaning |
|---|---|
| `name`, `commit`, `tag` | the short name used in the cache directory, the frozen commit and its tag |
| `paths` | the repository paths to extract |
| `root` | the repository path put on `sys.path` |
| `repository_env`, `snapshot_env` | environment variables naming a clone of the repository, or an existing snapshot |
| `default_repository` | the name of the clone looked for beside the checkout |

`root()` returns the snapshot directory. It uses the directory named by `snapshot_env` if there is one; otherwise it
runs `git archive` once into `.cache/<name>_<commit>/`. `import_package` imports from the snapshot and refuses a
same-named package from elsewhere. `available()` lets a test skip where neither a snapshot nor a clone exists, as in
continuous integration. In AIMMS the EUROFER 97 model has the same mechanism in `model/radcluster_snapshot.py`
(`RADCLUSTER_SNAPSHOT`); the four z-pinch checks against an independent frozen export skip where it is absent.

## An error in the source is kept as a named option

Migration reproduces the code as it is. When the source has an error, its arithmetic is kept as a named option and
the corrected arithmetic is added beside it, so the frozen runs remain a regression test.

**The example: `sia_emission_monomer` in EUROFER 97.** At the freeze, the Frenkel-pair residual of the `im5vm2` case
was 1.24e-2, above RadCluster's own error level of 1e-3. The cause:

- In the frozen C++, SIA thermal emission moves the emitting cluster down one size but never adds the emitted
  monomer to I_1. Vacancy emission does.
- The time integral of that monomer flux equals the SIA ledger's deficit at every output time, so the omission is
  the whole residual. The vacancy arm closes to 1e-12.

| Value | Meaning | Reference |
|---|---|---|
| `"returned"` | the default; the monomer is returned to I_1, and content is conserved | `im5vm2_corrected.json` |
| `"dropped"` | the frozen RadCluster arithmetic, reproduced bit for bit | `im5vm2.json`, `im5vm2_production_runs.json` |

With `"returned"`, delta_FP of im5vm2 is 2.9e-7 at 0.01 s and C_SIA_tot rises 0.5 %. A declared network could not
have the error: a transition that loses content is rejected when it is declared. The correction was later applied
to RadCluster itself, at the author's request (commit `e9f92c3`, release `v2.1.2`).

The fusion-materials database follows the same rule for the errors it found in the old Fusion-Database pipeline:
the records carry the corrected data and forms, and the reference maps document each case.

## Lessons recorded in the plans

| Lesson | Where it was met | What is done |
|---|---|---|
| A standing baseline may be stale | Stage 0: the regression baselines of RadCluster and DisloCluster predated later physics and calibration changes, and failed at the frozen commits | lock fresh references from the frozen code |
| Recorded runs may predate the freeze | Stage 7: DisloCluster's recorded 200 nm marches predate slow-step commits | rerun the source at the frozen commit and lock that run |
| A random distribution defined by the library | ExaCMech's polycrystal tests draw grain orientations with `std::normal_distribution`, which each C++ library implements differently | the GNU library's algorithm is written out in `gnu_library_normal_distribution.h` |
| The runtime library | with Visual Studio's DLL runtime the Orowan polycrystal tests differ from the lock in the last printed digit | `CMakeLists.txt` links the static runtime |
| The solver library's build | the text of the cyclic kernel's output depends on the SUNDIALS build that loads (5e-5 over 500 cycles); the zirconium immobile-operator lock holds only with its lock-time SUNDIALS | exact comparison on the locking platform; `GSD_REFERENCE_TOLERANT=1` elsewhere; the zirconium test skips with the reason on another build |
| A lock that held only on the lock machine | 0.2.1: tessellation vertices sorted on raw coordinates moved whole rows across platforms (Qhull's order); 0.3.0: Voronoi quaternions, null-space and equilibrium solves | compare in a canonical order, or to bounds derived from the arithmetic (for example kappa eps); integer and discrete parts stay exact |
| An integrator's global error | 0.2.1: mean-field grain-growth runs on different platforms take different BDF step sequences | the lock holds each run to 200 integrator tolerances, a factor at least twice the measured global error, checked by a test on every platform |
| An iterative fit stops where it stops | 0.3.2: the offset-power fits of the grain-growth records differed between CI runners | a tolerance measured and stated per fit, never borrowed from another record (author decision, 2026-10-22) |
| A library that changes the process | 0.3.0: `gmsh.initialize` rewrote PATH and PYTHONPATH, so later executables failed to load their DLLs | `geometry/gmsh_session.py` restores both |
| The source's solver tolerance | with the Orowan law in simple shear, ExaCMech's kernel at its tolerance of 1e-10 is 1e-4 from the converged solution | the parameter set keeps 1e-10, which the locked traces need; an override tightens a run; a test records the limit |
| Unconverged states are sensitive to round-off | the woven composite's post-peak solves do not all converge | exact comparison only on the locking machine; elsewhere up to the first unconverged solve |
| Parameters made in more than one place | Fisher's notebook sweeps ignored parameter overrides | the driver is the one place parameters are made |
| A material file's digest | the zirconium material file's SHA-256 is part of the lock | `.gitattributes` keeps it byte-exact |
| An earlier Python model is not a specification | DisloCluster's Python uniform model (12 states) is an earlier form of the 40-equation C++ core | only a declaration tested against the kernel is called its specification |

## Records

- docs/development_plans/applications/stage0_freeze.md:
  the freeze of RadCluster and DisloCluster.
- docs/development_plans/applications/IMPLEMENTATION_PLAN.md:
  the outcome of the ENNDS Stages 0 to 7.
- docs/development_plans/applications/MECHANICS_OF_MATERIALS_PLAN.md:
  the records of the mechanics-of-materials migrations.
- `docs/AIMMS_Architecture/AIMMS_Development_Plan.tex`: the port map from ENNDS (phase 2) and the solver and geometry
  moves (phase 3).
- `docs/development_plans/engine_sync.md`: every change of the engine tree since the freeze.
