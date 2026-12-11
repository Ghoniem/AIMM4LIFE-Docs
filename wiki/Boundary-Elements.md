# Boundary elements

The three-dimensional boundary element solver, `solvers.deterministic.pde.boundary_elements`, solves linear isotropic elastostatics in a bounded body from its surface alone: the surface is divided into flat triangles, the displacement boundary integral equation is collocated on them, and the displacement and stress at any interior point follow from the Somigliana identities. Beside it, `solvers/deterministic/pde/boundary_elements/plane/` is the two-dimensional solver that came from the crack-network model (below). The finite element solvers are on [Finite-Elements](Finite-Elements.md).

Both moved in AIMMS 0.3.0 from the ENNDS engine (`graph_state_dynamics/solver/continuum_solvers/boundary_elements` and `.../plane_boundary_elements`) with `git mv`, the physics unchanged; the old engine paths are aliases kept for engine synchronization.

Sources for this page: the package's `README.md`; chapter 3 of J. A. El-Awady's thesis (UCLA, 2008); Brebbia, Telles and Wrobel, *Boundary Element Techniques* (1984).

## What it is for

A body of finite size under surface loads, or a body whose surface must be free of traction while something inside it (a field computed by another solver in an infinite medium) loads that surface: the second is the superposition method of Van der Giessen and Needleman, in which the infinite-medium tractions on the surface are reversed, imposed as the boundary condition, and the solution added back as the image field. The solver is built for that use: the matrices are assembled once per surface, the system is factored once per pattern of conditions, and only the right-hand side is solved for at every change of the prescribed values.

## Who uses it

| Model | What it compiles from here |
|---|---|
| `microstructure/discrete_DD` | the image field of a finite body (micropillars): `triangle_quadrature`, `distance_derivatives`, `surface_multipole`, `boundary_element_method`, compiled into the model's `compiled_kernels` module; the model also calls the Python package (`simulation_domain.py`, `pillar_shape.py`) |
| `networks/brittle_fracture` | the plane solver: `plane/kelvin_kernel`, `plane/gauss_quadrature`, `plane/boundary_element_solver`, compiled into the model's `compiled_kernels` module; the model's Python imports `solvers.deterministic.pde.boundary_elements.plane.boundary_element_solver` |

Their `model/CMakeLists.txt` reach the sources as `${AIMMS_ROOT}/solvers/deterministic/pde/boundary_elements[/plane]`.

## The equations

```math
\begin{gathered}
c_{ij}(P)\,u_j(P) + \int_S T_{ij}(P,Q)\,u_j(Q)\,dS = \int_S U_{ij}(P,Q)\,t_j(Q)\,dS , \\
\sigma_{ij}(P) = \int_S D_{kij}\,t_k\,dS - \int_S S_{kij}\,u_k\,dS ,
\end{gathered}
```

with Kelvin's kernels

```math
\begin{gathered}
U_{ij} = \frac{(3-4\nu)\delta_{ij} + r_{,i} r_{,j}}{16\pi\mu(1-\nu)\,r}, \\
T_{ij} = -\frac{1}{8\pi(1-\nu)\,r^2}\Big[\frac{\partial r}{\partial n}\big((1-2\nu)\delta_{ij} + 3 r_{,i} r_{,j}\big) + (1-2\nu)(n_i r_{,j} - n_j r_{,i})\Big],
\end{gathered}
```

$\mathbf{r} = Q - P$, $\mathbf{n}$ the outward normal at $Q$, $c = I$ inside and $I/2$ on a smooth surface. $D$ and $S$ are the derivatives of $U$ and $T$ under Hooke's law (El-Awady's $G$ and $H$). The kernels are written once, in `point_force_kernels.h`.

## The discretization

| Choice | What is built |
|---|---|
| Elements | flat triangles; `element_order=0` (default): constant displacement and traction, collocation at the centroid; `element_order=1`: discontinuous linear elements with three nodes inside every triangle |
| Self-integrals | $U$ by the polar transformation about the collocation point; $T$ and the free term together, from the rigid-translation closure $`(cI+H)_{ii} = -\sum_{j\ne i} H_{ij}`$ |
| Other integrals | the symmetric 7-point rule (`quadrature_points`) on sub-triangles graded by distance (`near_field_factor`, default 2; at most `max_subdivision` levels) |
| Conditions | per element and component, displacement or traction; pure-traction problems carry six rigid-body constraints by Lagrange multipliers |
| Linear algebra | dense LU (Eigen), kept for repeated solves; OpenMP over rows and interior points, with the same arithmetic on one thread |
| Matrix-free form | `fast={"order", "opening", "leaf_size"}`: the far field by a multipole expansion of the Kelvin kernels on an octree (`surface_multipole.h`, after Wang, Ghoniem and LeSar 2004), solved by GMRES with `iterative={"tolerance", "restart", "max_iterations"}` |
| Surfaces | `BoundarySurface`; `box_surface`, `cylinder_surface`, `sphere_surface`, and `surface_of_mesh` (the oriented boundary of any tetrahedral mesh, so a Gmsh body of `geometry.mesh` can be used by its surface; `FiniteElementMesh.boundary_surface()` gives the same) |

```python
from aimms.physics.solid_mechanics.boundary_elements import (
    BoundaryConditions, BoundaryElementMethod, BoundaryElementSolver, BoundaryProblem, cylinder_surface, build)

build()                                                   # once per machine and interpreter
surface = cylinder_surface(radius=1.0, height=3.0, around=48, along=24, rings=6)
method = BoundaryElementMethod(surface, shear_modulus=1.0, poisson_ratio=0.3)
conditions = BoundaryConditions.traction_free(surface.n_elements)
conditions.prescribe_displacement(surface.normals[:, 2] < -0.99, (0.0, 0.0, 0.0))
conditions.prescribe_traction(surface.normals[:, 2] > 0.99, (0.0, 0.0, -0.01))
solution = method.solve(conditions)                       # tractions and displacements on the elements
stress = method.stress([[0.0, 0.0, 0.5]])                 # (p, 3, 3) at interior points

solver = BoundaryElementSolver().configure({"quadrature_points": 7})     # the same on the common contract
solver.bind(BoundaryProblem(surface, 1.0, 0.3, conditions)).advance()
```

`build()` configures and builds the pybind11 module `boundary_element_kernels` into `build/` beside the package through the compiled-solver bridge; its `CMakeLists.txt` finds Eigen 3.4, pybind11 and OpenMP through `backend/libraries/FindOrFetch.cmake` ([Third-party libraries](Third-Party-Libraries.md)). The registry names are `pde.boundary_elements` and `pde.boundary_elements.plane`; both contract solvers are static (`advance()` performs the solve) and give the legacy solutions bit for bit.

## Verified

`validation/tests/test_boundary_element_method.py` (inherited): the symmetric triangle rules (1, 3, 6, 7, 12 points) and the Gauss–Legendre rule are exact to their degree; the surfaces are closed with outward normals and the right volume; $`\int_S T\,dS = -I`$ from an interior point of a sphere to $10^{-6}$; a cube octant in uniaxial tension and a sphere under pressure converge to the exact solutions (with 8 cells per edge, interior stresses within 1.6 % and 0.6 % of the load); the stress identity is the derivative of the displacement identity to $10^{-8}$; a second solve reuses the factorization and scales with the load to round-off. The same file exercises the discontinuous linear elements and the multipole form.

In `validation/tests/solvers/deterministic/pde/`: the old engine modules are these modules (`test_pde_module_identity.py`), and the contract solvers are held to `reference/pde_contract_adapters.npz` (`test_pde_contract_adapters.py`).

## Limits

- Constant elements converge at first order in the element size; a corner or edge carries the traction of its element with no special treatment.
- The dense system holds $4(3N)^2$ doubles ($N = 2000$ elements take about 1.2 GB) and needs an $O(N^3)$ factorization; larger surfaces need the matrix-free multipole form.
- Interior points closer to the surface than about a tenth of the local element size take values of lower accuracy.
- Isotropic elasticity only.

## The plane solver

`solvers.deterministic.pde.boundary_elements.plane` is the two-dimensional solver of the crack-network model (application D of ENNDS): constant straight elements collocated at their midpoints, Kelvin's plane-strain and plane-stress kernels with their field derivatives, the self-integral in closed form, the free term by the rigid-translation closure, mixed conditions per element, and a least-squares solve with rigid-body constraints for pure-traction problems (`BoundaryElementSolver` in `plane/boundary_element_solver.py`). `plane/kelvin_kernel.py` and `plane/boundary_element_solver.py` are the Python specifications of the `.cpp` files beside them, which are compiled into the fracture model's module. The model's tests (`validation/tests/networks/brittle_fracture/`: the closed forms of plane elasticity and the parity of the compiled solver with its Python specification) hold it. The edge-dislocation kernel and the coupling of the solver to the crack network stay in the model.

## Read more

- [Finite elements](Finite-Elements.md): the MFEM solvers and the meshes.
- [Solvers](Solvers.md), [Geometry](Geometry.md), [Dislocation-Dynamics](Dislocation-Dynamics.md), [Crack-Networks](Crack-Networks.md).
- `solvers/deterministic/pde/boundary_elements/README.md` and `PLAN.md`.
- J. A. El-Awady, PhD thesis, University of California, Los Angeles (2008), chapter 3.
- C. A. Brebbia, J. C. F. Telles and L. C. Wrobel, *Boundary Element Techniques* (Springer, 1984), chapter 5.
- D. A. Dunavant, *International Journal for Numerical Methods in Engineering* 21 (1985) 1129–1148: the symmetric triangle rules.
