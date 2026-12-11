# Printed lattices: networks of elastoplastic ligaments

`material_models/networks/printed_lattice_ligament_network/` is the first model of the printed-materials
class (Track A of `material_models/classes/printed_materials/PLAN.md`). It takes a printed lattice from a cell type and its
distribution functions, or from the centerlines of an STL file, makes it a network of elastoplastic ligaments, loads
it in tension or compression with failure and load redistribution, heats it through a thermal network on the same
stations, and shows the deformed and damaged state on the actual 3D geometry. The source paper is R. Harb,
E. Taciroglu and N. M. Ghoniem, *Partitioning of elastic energy in open-cell foams under finite deformations*, Acta
Mater. 61 (2013) 1454–1468.

## The five choices

| Choice | Here |
|---|---|
| Network | a lattice from `geometry/generators/lattice/` (SC, BCC, BCC-z, FCC, octet, diamond, triangular prism, Kelvin, rhombic dodecahedron, Weaire–Phelan, random Voronoi and Laguerre; perturbation, defects, grading, envelopes), or `extract_centerlines` of an STL file (voxels, thinning, the graph, radius profiles) |
| Representation | the embedded network of `LatticeGeometry.to_embedded_network`: lattice nodes and stations, `ligament_segment` and `node_zone` edges, a frame per vertex |
| Dynamics | equilibrium at each increment at frozen internal variables, then the failure events at frozen load (an avalanche), the damage states as engine states |
| Solver | the C++ lattice march (`solvers/deterministic/nonlinear/ligament_network/lattice_march.hpp`): Newton on the manifold of rotations (`solve_on_manifold`), displacement or load control, Crisfield's arc length (`solvers/.../network_equilibrium/arc_length.hpp`) |
| Coupling | the thermal network (`thermal_network_kernels`) on the same stations, uncoupled or staggered; ports to a material point (`homogenized_response/1`) and from the database or a polycrystal model (`alloy_flow_law/1`) |

## The ligament

Each ligament is a chain of corotational beam segments (the woven model's kinematics, promoted to
`solvers/deterministic/nonlinear/network_equilibrium/corotational_beam.hpp`), with rigid node-zone offsets. A segment's
law is `"elastic"` (a flexibility element, exact for a nonprismatic elastic beam), `"fiber_section"` (J2 with
isotropic and Armstrong–Frederick hardening at every fiber of a Delaunay section; first yield at 5 % of the fibers, as
in Harb et al.) or `"resultant_plasticity"` (a convex N–T–M surface fitted from the fibers). Forces and the tangent
come from a second-order forward-mode number (`hyper_dual.hpp`). Fibers carry ductile damage (Johnson–Cook or
Bao–Wierzbicki, Hillerborg softening), a brittle rule with Weibull capacities can break a ligament, and a node can
crack and separate, which splits the vertex and rewrites the network.

## Heat

The thermal network conducts along every segment (the Kirchhoff transform for k(T), the exact resistance of a
nonprismatic strut), stores heat at the stations, and loses it by convection (a given h or Zukauskas) and radiation.
Into the mechanics go the thermal strain α(T)(T − T0) of every fiber and the material at temperature (E, σ_y, the
hardening; Johnson–Cook's T); back come the plastic heat β W_p of every segment (Taylor–Quinney) and the cut
conduction of broken ligaments (or a contact conductance). `"staggered"` alternates one thermal step and one
increment; `"uncoupled"` runs the thermal transient first. A clamped strut heated uniformly carries N = −EAαΔT to
round-off and buckles within 0.32 % of ΔT_cr = 4π²I/(αAL²) at 32 segments; a staggered run with the feedback off is
the uncoupled run bit for bit.

## Running it

```python
from material_models.networks.printed_lattice_ligament_network.model import simulation_driver as driver
driver.build()
cfg = driver.configure("smoke", THERMAL={"temperature": 450.0})
output = driver.create_output(cfg)
result = driver.run(cfg, output)
output.finish(driver.gather(cfg, result, output))
```

or `simulations/run_simulation.ipynb`, or the model builder:
`aimms new-project lattice --from networks/printed_lattice_ligament_network/examples/smoke.aimms`. The
dictionaries are `LATTICE`, `MATERIAL`, `NETWORK`, `LOADING`, `FAILURE`, `THERMAL`, `RUN`, `PARAMETER_OVERRIDES` and
`OUTPUT`; the presets `"reference"` (a heated BCC 3 × 3 × 3 lattice of 316L compressed to 6 %, about a minute) and
`"smoke"`. A run writes the stress–strain curve, the failure events, the homogenized response, the thermal history
and its conservation residual, `lattice_snapshot/1` snapshots, pictures of the deformed solid (PyVista off screen)
and VTKHDF files for ParaView.

## Foams from grain-edge networks

Built here in 0.4.25 and moved in 0.4.37 to the porous-materials class: a foam made by a thermal process is a porous
material. See [Porous materials](Porous-Materials.md). The ligament kernels, the march, the thermal network and the
pictures of the deformed solid, which both models use, are in `solvers/` (`ligament_network/`, `thermal_network/`).

## Where it stands

L0 to L8, L10 and L11 are done, each with its acceptance and a locked reference (the model's `APPLICATION.md` has the
tables). L9: V1 to V6 met with point joints; V11 met except two series; V9 (Harb et al. 2013) met in V9.3, met in a weak
reading in V9.4 and V9.5, short in V9.1 and V9.2; V8 not run (no sourced strut-level value), so absolute stresses of printed lattices are not
yet validated; V7 recorded against the continuum J2 solid (stiffness met; the offset stress short for BCC at
rho* = 0.20 and the octet). Planned: the as-built corrections and the materials from
their sources (L3; most alloy rows and every thermal row are assumed).

**L7b, contact (1.0.7): the kernel is built and verified; the acceptance is not met.** Closest-point contact
between ligaments with a penalty and unilateral contact with the platens, off by default
(`ligament_contact.hpp`). Two things it turned on, both measured: the tangent needs the variations of the
closest-point parameters, not the frozen ones (right force, Hessian wrong by 38 % of its largest entry); and the
joints of a lattice already overlap in the as-built configuration (83 of 89 pairs closed at rest on one Kelvin
cell, the deepest by 0.095 mm against a 0.075 mm strut radius), which is the geometry of a joint and not contact.
The acceptance — a densification strain within 10 % of Gibson and Ashby's estimate, 65.7 % to 76.0 % for this
lattice — is **not met**: the crush reaches 10–16 % before Newton fails, at every penalty tried, and one of those
failures has no pair closed at all. The collapse needs arc-length continuation, which is the next work. See

Related: [Woven composite damage network](Woven-Composite-Damage-Network.md) (the pipeline it borrows),
[Event-driven march](Event-Driven-March.md), [Geometry](Geometry.md), [Model builder](Model-Builder.md).

## Scene export (1.7.6)

The lattice exports its kept states (`OUTPUT.animation_states`) as scene stages for the rendered animations (the scene
export `deformed_solid`; Version 1.7.6), through the part it shares with the grain-edge foam beside the
march (`solvers/deterministic/nonlinear/ligament_network/lattice_scene_export.py`): the lattice rebuilt by
`make_lattice` (its coordinate hash checked), its implicit solid bound at the MP4's 1.25 points a strut radius and
**moved and torn by every state** (`deform_surface`), with the damage state, the edge state and a `gap` flag per face
(broken segments, hidden in the display, their numbers kept), and the embedded network's edges; millimeters; nothing
magnified. The march's `KeptMarch` now lives in `ligament_network/kept_states.py`. The rendered movie of that release
(the study `failure_sequence`'s settings and brittle rule, assumed constants, on 3 x 3 x 3 Kelvin cells) was removed from the
repository (author decision 2026-11-13: the tracked movies are the ones made the original way); the model's movie of a
Kelvin lattice in tension is
[`kelvin_lattice_tension.mp4`](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_lattice_tension.mp4).
