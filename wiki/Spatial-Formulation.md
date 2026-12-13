# Spatial formulation

SP–DET keeps each population as a field c(x, t) on a finite-element mesh. Four pieces make it up. The equations are in the engine; the mesh is in the geometry module and the space and the solvers are in the solver library, where they moved in release 0.3.0:

| Piece | Module | Role |
|---|---|---|
| `TetrahedralMesh`, `box_mesh`; `read_gmsh` | `geometry/mesh/tetrahedral_mesh.py`; `geometry/io/gmsh_msh.py` | the mesh |
| `QuadraticTetrahedralSpace` | `solvers/deterministic/pde/quadratic_tetrahedra/` | ten-node tetrahedra over the mesh |
| `ReactionDiffusionEquations`, `ReactionDiffusionSystem` | `aimms/engine/formulation/reaction_diffusion_equations.py` | the steady reaction–diffusion equations |
| `QuasiSteadyField`; `OperatorSplitMarch` | `solvers/deterministic/nonlinear/quasi_steady/`; `solvers/deterministic/operator_split/` | the Newton solve of a steady field, and the march across two time scales |

`aimms.engine.formulation.finite_element_space` and `aimms.engine.solver.operator_split_march` remain as re-exports for engine synchronization with ENNDS, and `aimms.engine` re-exports the class names; model code imports from `geometry` and `solvers`, never from those shims (the zirconium model does so).

The theory and the algorithms are on [Reaction–diffusion theory](Reaction-Diffusion-Theory.md), [Finite elements](Finite-Elements.md), [Nonlinear and linear solvers](Nonlinear-and-Linear-Solvers.md) and [Operator splitting](Operator-Splitting.md). This page is the usage.

## The mesh

A mesh is first-order tetrahedra: vertex coordinates, connectivity, and a region label per element.

| Source | Call |
|---|---|
| arrays | `TetrahedralMesh(vertices, tetrahedra, regions=None)` |
| a Gmsh 2.2 ASCII file | `read_gmsh(path)` |
| a structured box | `box_mesh(lengths=(1, 1, 1), divisions=(2, 2, 2), origin=(0, 0, 0))` |

- `read_gmsh` reads the first-order tetrahedra (element type 4) and raises `ValueError` for a file that is not Gmsh 2.x ASCII. The region label is the first tag of the element: the physical tag, or the elementary tag when there is none.
- `box_mesh` cuts each cell into six tetrahedra.
- `mesh.mapped(deformation_gradient, shift)` returns the mesh with every vertex X mapped to F (X − X0).

## The finite-element space

`QuadraticTetrahedralSpace(mesh, quadrature="four_point")` adds one node at the midpoint of every edge, so each element has ten nodes: its four vertices, then its six edges. Element geometry and quadrature are evaluated once.

| Quadrature | Exact for polynomials of degree | Use |
|---|---|---|
| `"four_point"` | 2 | integrates the stiffness of quadratic elements exactly, but not their mass |
| `"fourteen_point"` | 5 | integrates the mass of quadratic elements exactly |

Any other name raises `ValueError`.

```python
import numpy as np
from aimms.geometry.representations.tetrahedral_mesh import box_mesh
from aimms.engine import (GraphStateNetwork, Parameter, ParameterTable, RateKernel,
                                  ReactionDiffusionEquations, StateFamily, Transition)
from aimms.methods.nonlinear.quasi_steady import QuasiSteadyField
from aimms.methods.time_integration.operator_split import OperatorSplitMarch
from solvers.deterministic.pde.quadratic_tetrahedra import QuadraticTetrahedralSpace

mesh = box_mesh(lengths=(1.0, 0.25, 0.25), divisions=(16, 1, 1))
space = QuadraticTetrahedralSpace(mesh, quadrature="fourteen_point")
space.describe()
# {'vertices': 68, 'elements': 96, 'nodes': 297, 'boundary_nodes': 266, 'regions': [0],
#  'quadrature': 'fourteen_point', 'volume': 0.0625}
```

| Member | Contents |
|---|---|
| `space.nodes` | node coordinates, (n_nodes, 3): the vertices, then the edge midpoints |
| `space.element_nodes` | the ten nodes of every element |
| `space.boundary_nodes` | the nodes of faces that belong to one element only |
| `space.volumes` | element volumes |
| `space.interpolate(nodal)` | a nodal field at the quadrature points |
| `space.integrate(nodal)` | its integral over the domain |
| `space.quadrature_coordinates()` | the coordinates of every quadrature point |
| `space.mass_matrix()`, `space.stiffness_matrix(tensor=None)` | assembled scalar matrices |

## The equations

Each state family becomes a field on the nodes. The steady equations set, at every node that is not fixed, the balance of diffusion, reaction and a constant volumetric source to zero. At fixed nodes the values are imposed.

### From a network

`ReactionDiffusionEquations(space, diffusion, fixed_nodes="boundary", test_scaling=None)` takes the reaction term from the declared transitions. Rates and their Jacobian are evaluated as in MF–DET.

| Argument | Meaning |
|---|---|
| `diffusion` | by family name: a scalar (isotropic) or a 3 × 3 tensor; a family not named does not diffuse |
| `fixed_nodes` | `"boundary"` (the default), an array of node indices, or `None`; with no fixed nodes the natural condition is zero flux |
| `test_scaling` | by family name: an optional positive scaling of the equations of that field |

```python
network = GraphStateNetwork("slab", ParameterTable([Parameter("g", 1.0, "m^-3 s^-1"),
                                                    Parameter("k", 4.0, "s^-1")]))
u = network.add_family(StateFamily("u", unit="m^-3"))
network.add_transition(Transition("inflow", [], [u], RateKernel.constant("g", unit="m^-3 s^-1")))
network.add_transition(Transition("outflow", [u], [], RateKernel.constant("k", unit="s^-1")))

x = space.nodes[:, 0]
end_faces = np.flatnonzero(np.isclose(x, 0.0) | np.isclose(x, 1.0))

formulation = ReactionDiffusionEquations(space, diffusion={"u": 1.0}, fixed_nodes=end_faces)
system = formulation.compile(network)
system.size, system.field_names          # 297, ['u']
```

`compile` raises when:

| Condition | Error |
|---|---|
| a family has more than one state (each field is a scalar family) | `ValueError` |
| `diffusion` names an undeclared family | `KeyError` |
| the network declares auxiliary variables | `NotImplementedError` |

The compiled reaction needs an analytic derivative from every rate law, and it evaluates the kernels once.

### From a callable

A material model supplies the reaction itself when its kernels depend on another field that varies in space. The system is then built directly:

```text
ReactionDiffusionSystem(space, n_fields, diffusion, reaction=None, source=None,
                        fixed_nodes="boundary", test_scaling=None, field_names=None)
reaction(values) -> (rate, jacobian)
```

`values` holds the fields at the quadrature points, with shape (elements, points, fields). `rate` has the same shape, and `jacobian` has shape (elements, points, fields, fields). `diffusion` and `test_scaling` are one value for the whole mesh, or a mapping from region label to value. `source` is one constant per field.

```python
from aimms.engine.formulation.reaction_diffusion_equations import ReactionDiffusionSystem

def reaction(values):
    return -4.0 * values, np.full(values.shape + (1,), -4.0)

direct = ReactionDiffusionSystem(space, 1, np.eye(3)[None], reaction, source=[1.0], fixed_nodes=end_faces)
```

### Node-major unknowns

With n fields, field k of node a is unknown `a·n + k`.

| Method | Meaning |
|---|---|
| `system.unknowns(nodal)` | nodal values (n_nodes, n) as the unknown vector |
| `system.nodal(unknowns)` | the reverse |
| `system.free` | a mask of the unknowns that are not fixed |
| `system.residual(unknowns)`, `system.jacobian(unknowns)` | what the quasi-steady solver iterates on |
| `system.diffusion_matrix()`, `system.source_vector()` | the constant operators |
| `system.reaction_integral(unknowns)` | the net production over the domain, per field |
| `system.boundary_reaction(unknowns)` | the outflow through the fixed nodes, per field (one region only) |
| `system.surface_flux(unknowns)` | the direct surface integral of the flux over the boundary faces, per field |

## QuasiSteadyField

`QuasiSteadyField` solves the steady equations by Newton iteration, with the values at the fixed nodes held.

| Option | Default | Meaning |
|---|---|---|
| `tolerance` | 1e-5 | the iteration stops when the error is at most this |
| `max_iterations` | 50 | the iteration cap |
| `relaxation` | 1.0 | the fraction of each Newton step that is taken |
| `floor` | `None` | a lower bound on the free values |
| `floor_in_iteration` | `False` | `False` applies the floor once, after the iteration; `True` applies it after every step |
| `start` | `"diffusion_only"` | first solve the linear diffusion problem with the fixed values; `"given"` iterates from the field passed in |
| `error_measure` | `"field_norm"` | for each field, the norm of the change over the norm of the field; the error is the largest of these |
| `linear_solver` | `"direct"` | sparse factorization, for small meshes; `"two_level_gmres"` for production meshes |

`solve(system, initial)` takes nodal values (n_nodes, n_fields); the values at the fixed nodes are the imposed ones. It returns a `QuasiSteadyResult` with `values`, `converged`, `iterations`, `errors` and `floored_unknowns`. When the cap is reached, the best iterate seen is returned and `converged` is `False`.

```python
result = QuasiSteadyField(tolerance=1e-12).solve(system, np.zeros((space.n_nodes, 1)))
result.converged, result.iterations               # True, 2

exact = 0.25 * (1.0 - np.cosh(2.0 * (x - 0.5)) / np.cosh(1.0))
np.abs(result.values[:, 0] - exact).max()         # 6.6e-06 on this mesh

unknowns = system.unknowns(result.values)
system.reaction_integral(unknowns)                # array([0.0476]): what leaves through the two faces
system.boundary_reaction(unknowns)                # the same, from the fixed rows

again = QuasiSteadyField(tolerance=1e-12, linear_solver="two_level_gmres").solve(
    direct, np.zeros((space.n_nodes, 1)))
np.abs(again.values - result.values).max()        # at round-off: the two systems are the same problem
```

The exact profile is the slab benchmark of `validation/benchmarks/steady_reaction_diffusion.py`.

## OperatorSplitMarch

`OperatorSplitMarch(fast, slow, fast_every=1)` marches a fast field held at quasi-steady state together with a slow state advanced pointwise. Both steps are callables supplied by the material model:

| Callable | Signature | Example |
|---|---|---|
| `fast` | `fast(slow_state, fast_field) -> fast_field` | `QuasiSteadyField.solve` on a mesh |
| `slow` | `slow(slow_state, fast_field, t0, t1) -> slow_state` | a batch of pointwise integrations |

```text
march(slow_state, fast_field, output_times, substeps=1, record=None, counter=0, begin_interval=None)
    -> (slow_state, fast_field, counter)
```

| Argument | Meaning |
|---|---|
| `output_times` | the times at which `record` is called |
| `substeps` | equal substeps per output interval |
| `record` | `record(t, slow_state, fast_field)`, called at every output time |
| `counter` | the number of substeps already completed, so a resumed march keeps its cadence |
| `begin_interval` | `begin_interval(t, slow_state) -> slow_state`, applied at the start of each output interval |

The fast field is refreshed on every `fast_every`-th substep, counted over the whole march. The scheme is first order in the substep.

The example is the fast–slow relaxation of the same benchmark file: the fast field relaxes to `a v`, and the slow state obeys `dv/dt = −b u`.

```python
a, b = 2.0, 0.5
march = OperatorSplitMarch(fast=lambda slow, fast: a * slow,
                           slow=lambda slow, fast, t0, t1: slow - b * fast * (t1 - t0))
history = []
slow, fast, counter = march.march(1.0, 0.0, np.linspace(0.0, 1.0, 5), substeps=10,
                                  record=lambda t, slow, fast: history.append((t, slow)))
slow                                # 0.3632 = (1 - a b τ)^40 with τ = 0.025; the limit is exp(-a b) = 0.3679
march.describe()                    # {'fast_every': 1, 'fast_steps': 40, 'slow_steps': 40}
```

## Where it is used

- **Spatial cluster dynamics of zircaloy** marches with the C++ counterparts of these pieces: the fast step of `solvers/deterministic/pde/anisotropic_reaction_diffusion/` (whose executable specification is `QuasiSteadyField` on a `ReactionDiffusionSystem` over `QuadraticTetrahedralSpace`, held to it by `test_python_specification_agreement.py`), in a C++ march (`material_models/microstructure/spatially_resolved_cluster_dynamics/model/march/operator_split_march.hpp`) held to `OperatorSplitMarch` bit for bit by `test_march_specification.py`. See [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md).
- **Zirconium spatial cluster dynamics** (retired in 1.0.56; code at the git tag `archive/spatially-resolved-cluster-dynamics`) marched a fast mobile field on 47,828 nodes with these pieces themselves: `OperatorSplitMarch` in its `model/spatial_march.py`, and a `ReactionDiffusionSystem` with a callable reaction solved by `QuasiSteadyField` with `linear_solver="two_level_gmres"` in `quasi_steady_state_mobile_field.py` beside it. A fast step there took about 60 s. See [Zirconium spatial cluster dynamics](Zirconium-Spatial-Cluster-Dynamics.md).
- **The woven composite** uses `QuasiSteadyField` without a mesh: the steady heat conduction on its embedded network is the zero of the mean-field rate equations, solved by the same Newton iteration (`solve_steady_conduction` in `material_models/networks/woven_carbon_composite_damage_network/model/network_declaration.py`).

## Read more

- Code: `geometry/mesh/`, `solvers/deterministic/pde/quadratic_tetrahedra/`, `aimms/engine/formulation/reaction_diffusion_equations.py`, `solvers/deterministic/nonlinear/quasi_steady/`, `solvers/deterministic/operator_split/`
- Benchmark: `validation/benchmarks/steady_reaction_diffusion.py`
- Tests: `validation/tests/test_reaction_diffusion_equations.py`
- Wiki: [Declaring a network](Declaring-a-Network.md), [Geometry](Geometry.md), [Solvers](Solvers.md), [Reaction–diffusion theory](Reaction-Diffusion-Theory.md), [Finite elements](Finite-Elements.md), [Nonlinear and linear solvers](Nonlinear-and-Linear-Solvers.md), [Operator splitting](Operator-Splitting.md), [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md)
