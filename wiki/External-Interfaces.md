# External interfaces

How an AIMMS model reaches a program outside AIMMS: a finite-element host (COMSOL, ABAQUS, ANSYS, MOOSE), a
system-level simulator (FMI), another process, or a materials database. **Phase 5 of the development plan, release
0.5.0.** The technical report of the release is `docs/Papers/release_0.5.0/release_0.5.0.pdf`; the derivations and the
live COMSOL run are in `docs/Papers/external_interfaces/external_interfaces.pdf`.

For exchange between AIMMS models in one process see [Internal interfaces](Internal-Interfaces.md).

## Status of `interfaces/external/`

| Folder | Status | What |
|---|---|---|
| `c_abi/` | **0.5.0** | the C ABI of a material point; the crystal-plasticity common interface (inherited) |
| `comsol/` | **0.5.0**: the External Material over the ABI, **run live in COMSOL 6.2**; the database's COMSOL material export | the External Material and its setup guide; the live run through MPh |
| `tabulated/` | **0.5.0** | the tabulated law: ABAQUS, ANSYS and COMSOL tables |
| `abaqus/` | the inherited crystal-plasticity UMAT (moved in 0.5.0); **0.5.25**: a UMAT generated from a delivered card | `umat_generator.py`, `umat_template.cpp`: the UMAT over the ABI, the `*MATERIAL` block and a CMake project |
| `host_verification/` | the inherited verification driver and host parameters (moved in 0.5.0) | |
| `ansys/`, `moose/`, `fmi/` | skeleton; 0.5.x or later | USERMAT, MOOSE `Material`, FMI 3.0 over the ABI |
| `python/`, `granta/` | exist (database plan) | a material's fit records as a Python module and a Granta MI Pro workbook |

Arrow IPC across processes is in `interfaces/internal/arrow_ipc.py` (see [Internal interfaces](Internal-Interfaces.md)).

## The C ABI

`interfaces/external/c_abi/aimms_material_point.h`, a shared library built with the compiler of every module loaded in
process (`material_point_abi.build()`; clang-cl on Windows):

| Call | What |
|---|---|
| `aimms_create(model_file, &h)` | a model file: `model <name>`, then `<parameter> <value>` lines, and the card's range of validity |
| `aimms_create_from_values(model, values, n, &h)` | the same from numbers (a host that passes no file) |
| `aimms_init_point(h, state, n)` | the state of a point that has not deformed |
| `aimms_update(h, strain, dstrain, dt, T, stress, ddsdde, state, n)` | one increment: stress, consistent tangent, new state |
| `aimms_query`, `aimms_name`, `aimms_message`, `aimms_destroy` | sizes, parameters, counters; names; the last message; release |

Voigt order (11, 22, 33, 23, 13, 12), engineering shears in the strain, stress in Pa, the tangent row-major 6 x 6. Status
0, or 1 for "cut the step". Outside the model card's range of validity an update is computed and counted
(`aimms_query "out_of_range_updates"`), not refused. From Python: `material_point_abi.MaterialPoint`.

**The first model:** `mean_field_dislocation_density` (until release 1.15.20 `material_point_dislocation_density`; the library still accepts the four former model names as aliases, for hosts compiled before the rename, and makes the same points) in three dimensions (`solvers/deterministic/nonlinear/material_point_update/material_point_update.hpp`): the
J2 flow rule and an Armstrong-Frederick backstress over the uniaxial solver's rate equations, backward Euler on five
scalars, Newton on the forward-mode AD Jacobian, and a consistent tangent that is exact (the implicit-function theorem).
Validity 773 to 873 K (the law is calibrated at 823.15 K only).

## The COMSOL External Material, live in COMSOL 6.2

`interfaces/external/comsol/aimms_external_material.cpp`, built as `aimms_comsol_material` with the ABI compiled in: a
General stress-strain relation. Its README is the setup guide; `external_material_parameters.comsol_settings` writes the
parameter array and the state size. What COMSOL 6.2 needs: the parameter array in the property group of the interface
type (tag `comcomsolgeneralStressStrain`, one expression per entry); "Number of states" = the length of the one state
array (25); a Material Link; quasi-static Solid Mechanics.

`python -m interfaces.external.comsol.live_single_element` starts COMSOL 6.2 headless through MPh (the installation in
`COMSOL62/Multiphysics_copy1`), solves one element in tension and compares with the ABI:

| Steps | COMSOL at 0.5 % | ABI | Largest gap |
|---|---|---|---|
| manual, 0.1 s | 362.594704 MPa | 362.594706 MPa | 5.5e-7 (COMSOL's Newton tolerance) |
| adaptive | 363.217 MPa | 362.595 MPa | 0.44 % (the steps' difference) |

## A UMAT generated from a card

Since Version 0.5.25 a delivered model card ([AI interface](AI-Interface.md)) becomes an ABAQUS/Standard
user material. `interfaces/external/abaqus/umat_generator.py` fills `umat_template.cpp` with the card's parameters and
writes the UMAT over the C ABI, the `*MATERIAL` block (`*DEPVAR` with the state's names) and a CMake project. ABAQUS
stores the stress in the order 11, 22, 33, 12, 13, 23 and the ABI in 11, 22, 33, 23, 13, 12; the UMAT permutes them.
A card without a C ABI export or a temperature is refused.

ABAQUS is not installed, so the verification driver (`host_verification/umat_verification.cxx`) compiles the UMAT and
calls it as ABAQUS does, on the ABI lock's non-proportional path (150 increments). The UMAT gives the ABI's own
stresses, states and tangent (gap 0), the same result from repeated calls at one converged state, and DDSDDE within
1.3e-9 of central differences. A UMAT is for three-dimensional solid elements: a plane element, too few `*DEPVAR`s
or a failed update set PNEWDT to 0.25, so that ABAQUS cuts the increment. Outside the card's temperature range an
update is computed and counted, not refused; an analysis with no temperature takes the card's. The orchestrator's `generate_umat` does
it in one step, and `check_comsol_material` checks the same card's COMSOL External Material against the ABI.

## The tabulated law

`interfaces/external/tabulated/tabulated_law.py`: the material point on a grid of temperatures and strain rates
(uniaxial tension, free sides), the flow stress against the plastic strain, written as ABAQUS `*PLASTIC` per rate with
temperature, ANSYS `TB,PLAS` MISO per temperature, and a COMSOL interpolation function of (T, log10 rate, p). The export
grid (9 temperatures over 773 to 873 K, 13 rates from 1e-5 to 1e-2 per s) interpolates the model at held-out conditions
within 2.8e-3 of the flow stress. ABAQUS and ANSYS are not installed: their tables are checked by reading them back.

## The inherited crystal-plasticity interfaces

Moved in 0.5.0 from `polycrystal_plasticity/model/finite_element_interfaces/` (move, rename, refactor; 82 of 82 tests at
each step): the common C interface (`c_abi/crystal_plasticity_material_point.{h,cxx}`, functions
`aimms_crystal_plasticity_*`), the UMAT (`abaqus/abaqus_umat.cxx`, `AIMMS_WITH_ABAQUS_HEADERS`), the External Material
(`comsol/comsol_external_material.cxx`) and the verification driver (`host_verification/`). They build above the model
(`interfaces/external/CMakeLists.txt`; `host_parameters.build()`), with the model's kernel library. Each integration
point is a Taylor polycrystal of G grains with one of three hardening laws; the properties array is
`host_parameters.properties`; the checks (`test_finite_element_interfaces.py`) are unchanged: the hosts' stress equals
the kernel's march (1e-15), the tangent agrees with differences within 0.5 %, a uniaxial-stress bar converges in 3 to 4
Newton iterations.

## Database exports

The fusion-materials database writes its fit records for other programs (`aimms-db export <material> --target ...`),
each held to a golden file in `validation/tests/database/fusion_materials/reference/golden/`:

| Target | Module | Output |
|---|---|---|
| `python` | `interfaces/external/python/property_module.py` | a Python module, one method per fit |
| `comsol` | `interfaces/external/comsol/property_material.py` | a COMSOL material library XML |
| `granta` | `interfaces/external/granta/mi_pro_export.py` | the Granta MI Pro import workbook |

## Verification

| Test file | What |
|---|---|
| `validation/tests/interfaces/test_material_point_abi.py` | the calls; elasticity; the tangent against differences (1.2e-9 at most); the uniaxial solver (first order); the card's layout and validity; a locked non-proportional path |
| `test_comsol_external_material.py` | the socket as COMSOL calls it, against the ABI to round-off; `Jac`; a free-sided bar; the validity warning |
| `test_comsol_live_run.py` | the recorded COMSOL run against the ABI (5.5e-7); the live run again with `AIMMS_COMSOL_LIVE=1` |
| `test_tabulated_law.py` | held-out conditions within 5e-3; the tables read back; the lock |
| `test_arrow_ipc.py` | snapshots across processes bit for bit |
| `test_generated_umat.py` | the UMAT from a card against the ABI (gap 0), repeated calls, the tangent (1.3e-9), the guards |

## Open

- The ABAQUS VUMAT and the ANSYS USERMAT over the ABI, generated from the model card (checked by the verification
  driver, as neither host is installed); the UMAT is done (0.5.25); the MOOSE `Material`; the FMI 3.0 export.
- A C++ reader of the Arrow stream when a compiled host needs one.
- The surrogate law with its generated subroutine (phase 6, with the AI interface).
