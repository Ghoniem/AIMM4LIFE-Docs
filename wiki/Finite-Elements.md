# Finite elements

> **Since 2.0.9 (AIMMS 2, stage R8, the plan's `sec:migration-r8-built`)** the finite-element core is `aimms/methods/finite_elements/core/` (C++ on MFEM 4.8, option `AIMMS_BUILD_FINITE_ELEMENT_CORE`, module `finite_element_core_kernels`), and the eight MFEM solvers live beside it in `aimms/methods/finite_elements/`: `elasticity_and_diffusion` (the former `solvers/deterministic/pde/finite_elements`), `elastoplastic` (with `continuum_solid/`), `thermo_viscoplastic`, `heat_conduction` (with the coupled graph and the receding-surface kernel), `stokes_flow`, `dissolution_phase_field`, `layered_shell` and `allen_cahn` (the MFEM march of `phase_field`). The build bridge is `aimms/platform/compiled_solver_bridge/` (`python -m aimms.platform.compiled_solver_bridge build-library <name>`). The old `solvers.*` paths named on this page, `python -m aimms.platform.compiled_solver_bridge ...` among them, are shims through 2.0.x (the same objects; forwarding headers at the old C++ paths); new code names the new paths. See Version 2.0.9.

AIMMS has two finite-element paths, kept side by side since 0.3.0 and placed behind one mesh object ([Geometry](Geometry.md)):

| Path | Where | Equations | Used by |
|---|---|---|---|
| ten-node tetrahedra, hand-built assembly | `solvers/deterministic/pde/quadratic_tetrahedra/` with the engine's `ReactionDiffusionSystem` | steady reaction–diffusion of $n$ fields (SP–DET) | the executable specification of the C++ fast step `solvers/deterministic/pde/anisotropic_reaction_diffusion/` (the zircaloy march's); the zirconium spatial march, retired in 1.0.56 |
| MFEM 4.8 | `solvers/deterministic/pde/finite_elements/` | linear elasticity; scalar diffusion with a sink, steady or implicit Euler | the image field of the discrete DD model |

The first section of this page describes the ten-node discretization of the spatial formulation: the element, the quadrature, the assembly, the mesh reader and the boundary conditions. The equations it discretizes are on [Reaction-Diffusion-Theory](Reaction-Diffusion-Theory.md); usage is on [Spatial-Formulation](Spatial-Formulation.md). The MFEM solvers follow.

## What it is for

The steady reaction–diffusion equations of $n$ fields,

```math
\nabla\cdot(\mathbf{D}_k \nabla c_k) + r_k(\mathbf{c}) + g_k = 0, \qquad k = 1 \ldots n ,
```

on a three-dimensional domain of any shape, with a diffusion tensor $`\mathbf{D}_k`$ that is constant in each region of the mesh. The quasi-steady solver of the operator-split march iterates on this system ([Nonlinear-and-Linear-Solvers](Nonlinear-and-Linear-Solvers.md), [Operator-Splitting](Operator-Splitting.md)).

## The element: ten-node tetrahedra

A mesh of first-order tetrahedra is read or given as arrays. The space adds one node at the midpoint of every edge. Each element then has ten nodes: its four vertices, then its six edges in the order (0,1), (1,2), (0,2), (0,3), (1,3), (2,3) (`EDGES` in `geometry/mesh/lagrange_tetrahedra.py`).

**Shape functions.** With barycentric coordinates $`\lambda_1 \ldots \lambda_4`$ ($`\sum\lambda_i = 1`$):

```math
N_i = \lambda_i\,(2\lambda_i - 1) \quad \text{(vertex } i\text{)}, \qquad
N_{ij} = 4\,\lambda_i\,\lambda_j \quad \text{(edge } ij\text{)} .
```

They are the quadratic Lagrange functions: each is 1 at its own node and 0 at the other nine, and they sum to 1 everywhere.

**Geometry.** The element is straight-sided. With $`\mathbf{B} = [\mathbf{x}_1 - \mathbf{x}_0,\ \mathbf{x}_2 - \mathbf{x}_0,\ \mathbf{x}_3 - \mathbf{x}_0]`$, the volume is $\lvert\det\mathbf{B}\rvert/6$ and the gradients of the barycentric coordinates are the rows of $\mathbf{B}^{-1}$ (with $`\nabla\lambda_0 = -\sum\nabla\lambda_i`$). They are constant in an element, so the gradient of a shape function is linear in $\lambda$. A mesh with a degenerate element (zero determinant) is refused.

## Quadrature

Integrals over an element are sums over points $`\boldsymbol\lambda_q`$ with weights $`w_q`$ on the reference tetrahedron (volume 1/6), scaled by $\lvert\det\mathbf{B}\rvert$. The rule is a named option of the space (`tetrahedral_quadrature` in `geometry/mesh/lagrange_tetrahedra.py`).

| Rule | Points | Exact to degree | Integrates exactly |
|---|---|---|---|
| `"four_point"` (default) | the 4 permutations of $(a, a, a, 1 - 3a)$, $a = (5 - \sqrt5)/20$; weights 1/24 | 2 | the stiffness of quadratic elements, not their mass |
| `"fourteen_point"` | three symmetric orbits of 4, 4 and 6 points | 5 | the stiffness and the mass |

The stiffness integrand $`\nabla N_a\cdot\mathbf{D}\nabla N_b`$ has degree 2; the mass integrand $`N_a N_b`$ has degree 4.

The zirconium spatial model (retired in 1.0.56) used `"four_point"` for every integral because the code it reproduced did; `"four_point"` is also the default rule of the C++ fast step `solvers/deterministic/pde/anisotropic_reaction_diffusion/`. The reaction terms are then under-integrated in the same way as in that code.

## Assembly

For element matrices $\mathbf{A}^{(m)}$ ($10\times10$) the global matrix is $`A_{ab} = \sum_m A^{(m)}_{ab}`$ over the elements that contain both nodes.

- **Node graph.** `QuadraticTetrahedralSpace` builds once the sparse pattern of node pairs that share an element, and the position of every element entry in that pattern. Assembly is then one `bincount` over those positions (the same pattern as `solvers/linear_algebra/sparse_assembly.py`, which reproduces SciPy's CSR bit for bit).
- **Stiffness.** $`K_{ab} = \int \nabla N_a \cdot \mathbf{T}\,\nabla N_b`$, with $\mathbf{T}$ the identity, one tensor, or one tensor per element (`stiffness_matrix`).
- **Mass.** $`M_{ab} = \int N_a N_b`$ (`mass_matrix`).
- **Fields.** `interpolate` gives nodal values at the quadrature points; `integrate` gives the integral of a nodal field over the domain.

**The discrete equations.** `ReactionDiffusionSystem` (engine, `aimms/engine/formulation/reaction_diffusion_equations.py`) assembles, at every node $a$ and field $k$,

```math
F_{ak}(\mathbf{c}) = s_k \left[ -\int \nabla N_a\cdot\mathbf{D}_k\nabla c_k + \int N_a\,\big(r_k(\mathbf{c}) + g_k\big) \right] = 0 .
```

- The diffusion blocks are constant and are built once.
- The reaction $r(\mathbf{c})$ and its Jacobian are evaluated at the quadrature points, from the interpolated fields. They come from a declared network (`ReactionDiffusionEquations.compile`, which evaluates rates and Jacobians as MF–DET does) or from a callable `reaction(values) -> (rate, jacobian)`.
- $`s_k`$ is an optional positive scaling of the test function, constant per region. With one region it rescales the equations and leaves the solution unchanged. With several regions the scaled form is a Petrov–Galerkin method.
- The Jacobian is $-\mathbf{K}$ plus the reaction Jacobian integrated against $`N_a N_b`$. It is a block matrix on the node graph, with one $n\times n$ block per node pair.

## Node-major unknowns

With $n$ fields the unknown vector is node-major: field $k$ of node $a$ is unknown $`a\,n + k`$. `system.unknowns(nodal)` flattens an array of shape (nodes, fields); `system.nodal(unknowns)` restores it. All fields of one node are adjacent, which is what the node-block smoother of the two-level preconditioner uses.

`ReactionDiffusionEquations.compile` requires scalar families: one family per field.

## Meshes

The meshes come from the geometry module ([Geometry](Geometry.md)):

- **Mesh generation with Gmsh.** `geometry.mesh.generation.generate_box_mesh(lengths, element_size, origin, periodic)` calls Gmsh through its Python wheel (started through `geometry.gmsh_session.initialize()`) and returns a `GeneratedMesh`: the `TetrahedralMesh`, the pairs of vertices across each periodic axis, and `primary`, the vertex on the lower faces that stands for every vertex and its periodic copies. Along a periodic axis the two faces carry the same mesh. `write_gmsh(path, mesh)` writes the format the reader below reads. The discrete DD model meshes its periodic cell with it.
- **The Gmsh 2.2 tetrahedra reader.** `geometry.io.read_gmsh(path)` (moved verbatim from the engine) reads a Gmsh ASCII file of format 2.x (Geuzaine and Remacle 2009). It keeps the first-order tetrahedra (element type 4) and ignores every other element. The region label of an element is its first tag: the physical tag, or the elementary tag when there is no physical tag. Node numbers are mapped to consecutive indices. Any other format version, a binary file, or a file without tetrahedra raises an error. The general reader `geometry.io.read_msh` handles Gmsh 2.2 and 4.1 with every element type and physical names.
- **Test meshes.** `geometry.mesh.box_mesh(lengths, divisions)` makes a structured mesh of a box, with each cell cut into six tetrahedra. `TetrahedralMesh.mapped` applies a deformation gradient to the vertices.
- **The mesh library.** `geometry/library/meshes/zirconium/cube_200nm/` holds the 200 nm cube of the retired zirconium march, now the mesh of the zircaloy model's inherited baseline study (6,762 vertices, 31,481 tetrahedra; 47,828 nodes in the ten-node space); `geometry.registry.mesh_path("zirconium/cube_200nm")` locates it. The 500 nm hexagonal prism used in some measurements below is in neither AIMMS nor the ENNDS export and is not registered.

The engine module `aimms/engine/formulation/finite_element_space.py` re-exports every moved name for engine synchronization: `TetrahedralMesh` and `box_mesh` from `geometry/mesh/tetrahedral_mesh.py`, the quadrature rules and shape functions from `geometry/mesh/lagrange_tetrahedra.py`, `read_gmsh` from `geometry/io/gmsh_msh.py`, and `QuadraticTetrahedralSpace` from `solvers/deterministic/pde/quadratic_tetrahedra/`.

## Boundary conditions

- **Boundary nodes** are the nodes of faces that belong to one element only: their vertices and their edge midpoints.
- **Fixed nodes** have imposed values (a Dirichlet condition). The option `fixed_nodes` is `"boundary"` (default), an index array, or `None`. A node is wholly fixed or wholly free: all its fields together.
- **Natural condition.** Where no node is fixed, the weak form gives zero flux.
- The residual has rows at the fixed nodes too. The solver ignores them, and they are what measures the outflow.

**Outflow, two ways.** At a steady state the shape functions sum to one, so the residual summed over the fixed nodes equals the net production $\int (r + g)$: this is `boundary_reaction`. `surface_flux` integrates $-\mathbf{D}\nabla c\cdot\mathbf{n}$ over the boundary faces directly, from the element gradients with a three-point rule. The first is exact for the discrete solution; the second converges as the mesh is refined.

## Error

| Property | Measured |
|---|---|
| quadrature exactness | relative error $\le 10^{-13}$ up to the stated degree; above $10^{-3}$ one degree beyond |
| a quadratic solution with anisotropic diffusion, `"fourteen_point"` | reproduced at the nodes to $10^{-12}$ |
| slab profile, 8, 16 and 32 cells | $L^2$ errors $2.0\times10^{-6}$, $2.7\times10^{-7}$, $3.6\times10^{-8}$: observed orders 2.88 and 2.91 (third order) |
| slab outflow from the net production | relative $2.5\times10^{-9}$ (the test allows $10^{-7}$) |
| slab outflow from the surface integral | relative $1.2\times10^{-4}$ (the test allows $2\times10^{-4}$; gradients converge at second order) |
| assembled Jacobian against central differences | $10^{-8}$ |
| well-mixed limit: a declared network on a mesh | equal to the MF–DET steady state to $10^{-10}$ |

Third order in $L^2$ is what quadratic elements give for a smooth solution.

## Files

| File | Contents |
|---|---|
| `solvers/deterministic/pde/quadratic_tetrahedra/quadratic_tetrahedral_space.py` | `QuadraticTetrahedralSpace` and its CSR assembly |
| `geometry/mesh/tetrahedral_mesh.py`, `geometry/mesh/lagrange_tetrahedra.py` | `TetrahedralMesh`, `box_mesh`; `EDGES`, `FACES`, `tetrahedral_quadrature`, `shape_functions`, `shape_gradients_barycentric`, `quadratic_connectivity` |
| `geometry/io/gmsh_msh.py` | `read_gmsh`, `read_msh`, `write_msh` |
| `aimms/engine/formulation/reaction_diffusion_equations.py` (engine) | `ReactionDiffusionSystem`, `ReactionDiffusionEquations`, `network_reaction` |
| `material_models/microstructure/spatially_resolved_cluster_dynamics/model/march_driver.py` | the zircaloy march's mesh: a library mesh read with `geometry.io.read_gmsh` into a `geometry.mesh.TetrahedralMesh`, in meters (the retired zirconium model's staged case, `finite_element_case.py`, is at the tag `archive/spatially-resolved-cluster-dynamics`) |

The formulation refuses networks with auxiliary variables.

## Finite elements on MFEM

`solvers.deterministic.pde.finite_elements` solves continuum equations on tetrahedral meshes with MFEM (Anderson et al. 2021, BSD-3), the finite element library chosen for ENNDS on 2026-10-09 over deal.II, MOOSE and Trilinos: a compact C++ library rather than a framework, no required dependencies, a CMake build that works with Visual C++, readers for Gmsh meshes, SUNDIALS integration and a CUDA device. It moved from the engine's `solver/continuum_solvers/finite_elements` in 0.3.0, physics unchanged; the old path is an alias.

| Part | File | What it does |
|---|---|---|
| Mesh | `finite_element_mesh.cpp` | a `TetrahedralMesh` in MFEM: boundary faces generated, measured (centroid, outward normal, area) and labeled by attribute; point location |
| Elasticity | `linear_elasticity.cpp` | isotropic linear elastostatics, Lagrange elements of any order, Lamé parameters per region, displacement components prescribed per boundary attribute, tractions per boundary face, a uniform body force, an eigenstrain per element; conjugate gradients with Gauss–Seidel; displacement and stress at points; strain energy |
| Diffusion | `scalar_diffusion.cpp` | $-\nabla\cdot(D\nabla u) + k u = f$ steady, or $\dot u = \nabla\cdot(D\nabla u) - k u + f$ by implicit Euler steps; $D$ and $k$ per region, $f$ at the degrees of freedom, $u$ prescribed per attribute, the flux $`D\,\partial u/\partial n`$ per face; value, gradient and integral |
| Python | `finite_element_method.py` | `FiniteElementMesh`, `LinearElasticity`, `ScalarDiffusion` |
| Contract | `contract_solvers.py` | `LinearElasticitySolver` (`pde.finite_elements.linear_elasticity`) and `ScalarDiffusionSolver` (`pde.finite_elements.scalar_diffusion`) over `ElasticityProblem` and `DiffusionProblem`; bit for bit the legacy classes |
| Build | `CMakeLists.txt`, `compiled_kernels.py`, `finite_element_bindings.cpp` | the pybind11 module `finite_element_kernels`, built by `build()` through the compiled-solver bridge; MFEM 4.8 (pinned in `backend/libraries/manifest.yaml`) is found or built static into `~/.aimms/libraries/mfem-4.8/` once per machine |

```python
from aimms.geometry.representations.tetrahedral_mesh import box_mesh
from aimms.methods.finite_elements.elasticity_and_diffusion import FiniteElementMesh, LinearElasticity, ScalarDiffusion, build

build()                                     # MFEM and the module, once per machine and interpreter
mesh = FiniteElementMesh(box_mesh((1.0, 1.0, 1.0), (8, 8, 8)))
mesh.label_boundary_by_normal()             # faces -x, +x, -y, +y, -z, +z are attributes 1 to 6

elastic = LinearElasticity(mesh, shear_modulus=1.0, poisson_ratio=0.3, order=2)
elastic.prescribe_displacement("-z", 0.0)
elastic.prescribe_traction("+z", (0.0, 0.0, -0.01))
solution = elastic.solve()
stress = elastic.stress([[0.5, 0.5, 0.5]])  # (p, 3, 3)

heat = ScalarDiffusion(mesh, diffusivity=2.0, sink=0.0)
heat.prescribe_value("-x", 0.0).prescribe_flux("+x", 2.0)
field = heat.solve()                        # u = x
```

`FiniteElementMesh.boundary_surface()` hands the same boundary to the boundary element solver ([Boundary-Elements](Boundary-Elements.md)). The two uses the solvers were written for are the image field of a finite body by superposition (the discrete DD model's `finite_element_image_field.py`) and the diffusion step of a reaction–diffusion split.

**Verified** (`validation/tests/test_finite_element_method.py`, inherited and unchanged): the patch test to $10^{-9}$ at orders 1 and 2, agreement with the boundary element solver within 5 % on a loaded cube, linear profiles under values or flux to $10^{-9}$, the implicit Euler recurrence of a uniform transient to $10^{-9}$, points outside the mesh reported. In `validation/tests/solvers/deterministic/pde/`: module identity of the old and new paths, the eigenstrain (`test_finite_element_eigenstrain.py`), and the contract solvers bit for bit against `reference/pde_contract_adapters.npz`.

**Limits.** Serial (no MPI); conjugate gradients with Gauss–Seidel, no algebraic multigrid; tetrahedra only, isotropic elasticity only, linear diffusion with a linear sink only; first- and second-kind conditions, no Robin conditions. The CUDA variant of MFEM is a build option (`GSD_MFEM_CUDA=1`) that has not been built on the development machine.

**Planned.** A phase-field solver family (`solvers/deterministic/pde/phase_field/`: Allen–Cahn, Cahn–Hilliard, multi-order-parameter grain growth) on the finite-element library, in phase 7.

## Tested by

- `validation/tests/test_reaction_diffusion_equations.py`: quadrature, geometry, partition of unity, the quadratic solution, slab convergence and outflow, the Jacobian, the well-mixed limit.
- `validation/tests/geometry/test_geometry_mesh.py`: the `Mesh` object against the inherited space, bit for bit (`reference/quadratic_space_cube_200nm.json`); `validation/tests/test_mesh_generation.py`.
- `validation/tests/solvers/deterministic/pde/anisotropic_reaction_diffusion/test_python_specification_agreement.py`: the C++ fast step against the ten-node space, quadrature rules and Newton solve.
- Until 1.0.56, `validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/test_spatial_march.py`: the zirconium operator on the 200 nm mesh; boundary outflow against net production ($10^{-9}$). Deleted with the zirconium spatial model; kept at the tag.
- `validation/tests/test_finite_element_method.py` and `validation/tests/solvers/deterministic/pde/`: the MFEM solvers.

## Read more

- [Reaction-Diffusion-Theory](Reaction-Diffusion-Theory.md), [Spatial-Formulation](Spatial-Formulation.md), [Geometry](Geometry.md), [Boundary-Elements](Boundary-Elements.md), [Benchmarks-and-Exact-Solutions](Benchmarks-and-Exact-Solutions.md).
- `solvers/deterministic/pde/finite_elements/README.md` and `PLAN.md`.
- R. Anderson et al., "MFEM: A modular finite element methods library," *Computers & Mathematics with Applications* 81 (2021) 42–74.
- C. Geuzaine and J.-F. Remacle, "Gmsh: A 3-D finite element mesh generator with built-in pre- and post-processing facilities," *International Journal for Numerical Methods in Engineering* 79 (2009) 1309–1331.
