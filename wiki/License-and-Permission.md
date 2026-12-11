# License and permission

AIMMS is under the "AI-assisted Material Models (AIMMS) Restricted License, Version 1.0, October 2026". This page
summarizes LICENSE and
PERMISSION_REQUEST.md and quotes their key
sentences. It is not legal advice, and it does not replace the files; the terms are those of the files as written.

## The license

> Copyright (c) 2026 Nasr M. Ghoniem. All rights reserved.

**What it covers (Section 1).** "Software" means "the AI-assisted Material Models (AIMMS) source code, compiled
kernels, notebooks, parameter and data files, documentation, manuscripts and all other material in this repository,
in this version and all later versions, in source or any other form."

**Inherited code.** "AIMMS inherits the ENNDS engine (graph_state_dynamics/) and the ENNDS materials applications
from the Evolutionary Neural Network Dynamics of States (ENNDS) repository, https://github.com/Ghoniem/ENNDS, at tag
aimms-freeze. That inherited material is part of the Software and is also covered by the ENNDS Restricted License of
the same Licensor."

**Access grants no rights (Section 2).**

> Access to this repository, or possession of a copy of the Software, grants no license. Unless you hold Written
> Permission, you may not:
>
> (a) run, execute or otherwise use the Software, in whole or in part;
>
> (b) copy or reproduce the Software, except for the transient copies needed to read it as allowed in Section 3;
>
> (c) modify, translate, port or adapt the Software, or create any work derived from it;
>
> (d) distribute, publish, sublicense, sell, lend, host or otherwise make the Software or any derived work available
> to any third party;
>
> (e) use the Software to produce results for any publication, report, proposal, product or service.

**Reading (Section 3).**

> You may read the Software for the sole purpose of deciding whether to request permission to use it. This is the
> only right granted without Written Permission.

**Written Permission (Section 1)** "means either (a) a separate license agreement signed by the Licensor; or (b) a
Permission Request and Grant in the form given in PERMISSION_REQUEST.md, completed by the requester and signed by
the Licensor." The Licensor is Nasr M. Ghoniem.

## How to obtain permission

Section 4 of the license:

> Complete Part A of PERMISSION_REQUEST.md and send it to the Licensor at ghoniem@ucla.edu. Permission exists only
> when the Licensor has signed Part B of that form, or a separate license agreement, and it extends only to the
> persons, version, purpose, rights and term stated there.

> The Licensor may grant, limit, condition or refuse any request at his sole discretion. An acknowledgment of
> receipt, an informal or verbal statement, or the absence of a reply is not permission.

A permission granted through the AIMMS form "covers that inherited code as part of AIMMS, under the same terms".

## The permission form

`PERMISSION_REQUEST.md` has two parts.

**Part A: Request** (completed by the requester)

| Section | Content |
|---|---|
| A1. Requester | name, title or position, organization, department or group, address, email, supervisor or principal investigator |
| A2. Software requested | the AIMMS version or git commit; the whole repository, the engine only (`aimms/engine/`), or named applications |
| A3. Intended use | academic research (non-commercial), teaching, government or national laboratory research, commercial or industry-funded work, or other; a description of the project; its funding source |
| A4. Rights requested | run the software unmodified; modify it for internal use; publish results obtained with it; share it with the persons named in A5; incorporate it, or parts of it, into another code; redistribute it or a derived work; other |
| A5. Persons who will have access | name, position, email |
| A6. Term requested | from and to dates |
| A7. Undertakings | the six undertakings below, with signature, name and date |

The undertakings of A7:

> 1. use the software only as granted in Part B and under the terms of the AIMMS Restricted License;
> 2. keep the license and copyright notice in every copy and permitted modification;
> 3. cite AIMMS as given in `CITATION.cff` in every publication or report that uses it;
> 4. not pass the software, or any modification of it, to anyone not named in Part B;
> 5. inform Nasr M. Ghoniem of publications that use the software;
> 6. stop all use and delete all copies when the permission ends.

**Part B: Grant** (completed by the copyright holder): a reference number (`AIMMS-______`); the decision (granted as
requested, granted with changes and conditions, or declined); the rights granted and the persons covered, if
different from Part A; the version or commit covered; the term; the fee and other conditions, if any; and the
signature of Nasr M. Ghoniem. The form states:

> This permission is non-exclusive, non-transferable and may not be sublicensed. It is subject to the AIMMS
> Restricted License and ends as stated in Section 5(e) of that license.

## Conditions that apply to every permission

Section 5 of the license, "Unless the Written Permission states otherwise":

> (a) the permission is non-exclusive, non-transferable and may not be sublicensed;
>
> (b) every copy of the Software, and of any permitted modification, must keep this License and the copyright
> notice above;
>
> (c) publications and reports that use the Software must cite it as given in CITATION.cff;
>
> (d) the Software and any modification of it may not be passed to anyone not named in the Written Permission;
>
> (e) the permission ends on the date stated in it, or at once if any of its terms or the terms of this License are
> breached. When it ends, all use must stop and all copies must be deleted.

The citation is on [Publications](Publications.md).

## Warranty, liability and reserved rights

Sections 7 and 8 state that the software is provided "AS IS", without warranty of any kind, and that the Licensor is
not liable for any claim, damages or other liability, "WITH OR WITHOUT WRITTEN PERMISSION". Section 9:

> All rights not expressly granted in a Written Permission are reserved by the Licensor.

## Third-party code

Section 6 of the license:

> Any component or document in this repository that is identified as the work of another author remains under that
> author's own terms. This License neither grants nor restricts rights in such material.

**ExaCMech and SNLS.** The kernels of the crystal-plasticity model are migrated from LLNL's ExaCMech (`v0.4.3`,
commit `9ca5913`) and its solver library SNLS (`v0.4.2`), both under the BSD 3-Clause License. Their license and
notice files stay beside the code:

| Code | Location | Files | Copyright line |
|---|---|---|---|
| ExaCMech | `material_models/continua/polycrystal_plasticity/model/` | `LICENSE`, `NOTICE` | "Copyright (c) 2019, Lawrence Livermore National Security, LLC" |
| SNLS | the same folder's `nonlinear_solver_library/` | `LICENSE`, `NOTICE` | "Copyright (c) 2018, Lawrence Livermore National Security, LLC" |

The `NOTICE` files state that the work "was produced under the auspices of the U.S. Department of Energy by Lawrence
Livermore National Laboratory under Contract DE-AC52-07NA27344", with the government's disclaimer. The C++
identifiers of that code (the namespace `ecmech`, the class names) are ExaCMech's and are unchanged. One kinetics
header in the same folder, `slip_kinetics/dislocation_density_viscoplasticity.h`, is the author's own, not
ExaCMech's. See [Crystal plasticity](Crystal-Plasticity.md).

**MoDELib.** MoDELib's headers state the GNU GPL v2. On October 1, 2026, G. Po (University of Miami) granted the
author permission to use what his group has developed and is in MoDELib, with full acknowledgment; the terms are
recorded in `docs/development_plans/applications/modelib_permission.md` and the provenance in
`modelib_provenance.md`. Every file that ports or follows MoDELib code names the MoDELib file, commit and authors and
states the permission; MoDELib 2.2.0 (`e8f7238`) is the reference of the discrete-DD locks, run only from a scratch
snapshot. See [Dislocation dynamics](Dislocation-Dynamics.md).

**No other copyleft code.** The author's decision of 2026-10-01 for ENNDS stands: no GPL or other copyleft code
enters the repository except as granted above.

**Sources that are the author's own.** Fisher, Cyclic-Plasticity and Fracture were MIT-licensed and the author's own,
and entered ENNDS (and so AIMMS) under the restricted license.

**Third-party libraries.** Every library a build fetches or links is registered in `backend/libraries/manifest.yaml`
with its version, SHA-256 and SPDX license; the license texts are in `backend/libraries/licenses/` and the combined
notice in `backend/libraries/licenses/NOTICE` (generated by `backend/libraries/generate_notice.py`). A new library is
registered there with its license before it is used. See [Third-party libraries](Third-Party-Libraries.md).

## History

ENNDS versions 1.0.0 to 2.3.0 carried the MIT license in their tagged trees; ENNDS took its restricted license on
2026-10-01. The AIMMS license and permission form were adapted from those of ENNDS at `aimms-freeze` in phase 0
(commit `b8edac45`), before release 0.1.0.

## Contact

Nasr M. Ghoniem, Digital Materials Solutions, Inc. (DMS).
ghoniem@ucla.edu
