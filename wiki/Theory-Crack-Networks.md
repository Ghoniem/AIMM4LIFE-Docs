# Brittle fracture (crack networks): theory

The model describes a brittle, linear elastic solid in plane strain that holds one crack or a network of cracks. The body is either unbounded under a remote stress or a diametrically compressed (Brazilian) disk. A crack is represented as a distribution of edge dislocations, by the variational crack element method (VCEM). The network grows tip by tip, kinks, joins and reaches the free surface, and the question is when it spans the body (fragmentation). The model page is [Crack networks](Crack-Networks.md); the code is `material_models/networks/brittle_fracture/`. The theory below follows the paper `docs/Papers/brittle_solid_crack_network_variational/` and the model's `APPLICATION.md`. The paper does not restate the derivations of the method; those are in Ghoniem (2026a, 2026b).

## Fragmentation of a compressed disk

The FR0 study derives fragments from the faces of the planar crack graph. The face areas must recover the disk area, and the numbers of vertices, edges and faces must satisfy the Euler count. These checks test reconstruction separately from the constitutive criterion that advances a crack. Seven seeded flaw-population families support ensemble comparisons. The reference calculation recovered fragment area to a relative discrepancy of approximately 4 × 10⁻¹⁶ and gave a stick-percolation threshold of 5.6348 ± 0.0031 against 5.63726.

The four-flaw growth benchmark still differs in topology after two and three increments. Two initial crossings are inserted before the solve and a tip snaps to a neighboring crack at the second increment. The fragment reconstruction results therefore establish a narrower result than validation of the entire crack-growth trajectory. PR #364

## State and variables

The model has two levels of state: the topology of the network, and the mechanical solution on that topology.

**Topology.** A crack network is a planar graph.

| State | Meaning | Population |
|---|---|---|
| `vertex[1]` | a tip | count |
| `vertex[2]` | a kink inside a branch | count |
| `vertex[3]`, `vertex[4]` | a junction of three or four segments | count |
| `segment` | a straight piece of crack between two vertices | count |

These five states are declared to the engine in `model/network_declaration.py`. Their populations are counts, and the vector of counts is the *census*.

**Mechanics.** A branch of a crack is a polyline with arc length $s$, unit tangent $\mathbf{t}$ and unit normal $\mathbf{n}$. It carries the dislocation density

```math
\mathbf{b}(s)=b_{\mathrm{I}}(s)\,\mathbf{n}+b_{\mathrm{II}}(s)\,\mathbf{t},
```

with $`b_{\mathrm{I}}`$ the opening density and $`b_{\mathrm{II}}`$ the sliding density. The densities are piecewise constant on $N$ crack elements. The unknown vector $\mathbf{q}$ holds all element densities and, depending on the junction model, the jumps at the junctions.

**Auxiliary quantities.** These are not states of the graph: the stress intensity factors $`K_{\mathrm{I}}`$, $`K_{\mathrm{II}}`$ at every tip, the closure residuals, and the order parameters of the network. The order parameters are the crack density $\alpha$ (total crack length per disk area), the alignment $Q=\langle 2\cos^2\theta-1\rangle$ with the loading axis, and the spanning fraction $`P_\infty`$ (the fraction of the crack length in the longest spanning component).

## Governing equations

**Displacement jump and Burgers vector.** The displacement jump across a branch is the running integral of the density,

```math
\mathbf{J}(s)=\mathbf{J}_0-\int_0^s \mathbf{b}\,\mathrm{d}s',\qquad
\mathbf{B}=\int \mathbf{b}\,\mathrm{d}s=\mathbf{J}_0-\mathbf{J}_{\mathrm{end}},
```

where $`\mathbf{J}_0`$ is the jump at the start of the branch, $`\mathbf{J}_{\mathrm{end}}`$ the jump at its end, and $\mathbf{B}$ the Burgers vector of the branch. The opening is $\mathbf{n}\cdot\mathbf{J}$ and the sliding $\mathbf{t}\cdot\mathbf{J}$.

**Edge dislocation kernel.** The stress of an edge dislocation with Burgers vector $b$ along $x$, at relative position $(x,y)$ with $r^2=x^2+y^2$, in plane strain (Hills et al. 1996):

```math
\begin{gathered}
\sigma_{xx}=-Db\,\frac{y(3x^2+y^2)}{r^4}, \\
\sigma_{yy}=Db\,\frac{y(x^2-y^2)}{r^4}, \\
\sigma_{xy}=Db\,\frac{x(x^2-y^2)}{r^4}, \\
D=\frac{\mu}{2\pi(1-\nu)},
\end{gathered}
```

with $\mu$ the shear modulus and $\nu$ Poisson's ratio.

**Traction-free condition.** Zero traction is collocated at points of every crack element under the applied stress $\boldsymbol{\sigma}^\infty$. This gives the linear system $`\mathsf{K}\,\mathbf{q}=\mathbf{r}`$.

**Constrained least squares.** The cracks close through linear constraints $`\mathsf{C}\,\mathbf{q}=\mathbf{d}`$. The solution is

```math
\min_{\mathbf{q}}\;\|\mathsf{K}\mathbf{q}-\mathbf{r}\|^2+\eta\|\mathbf{q}\|^2
\quad\text{subject to}\quad \mathsf{C}\mathbf{q}=\mathbf{d},
```

with $\eta$ a regularization weight. The paper does not give its value.

**Closure.** The displacement field of the solid is single-valued. For a network this requires three linear conditions on the solution:

- **tips:** $`\mathbf{J}_{\mathrm{tip}}=\mathbf{0}`$ at every tip;
- **junctions:** $`\sum_k s_k\mathbf{J}_k=\mathbf{0}`$, where $`\mathbf{J}_k`$ is the jump of branch $k$ at the junction and $`s_k=+1`$ for a branch that starts there, $-1$ for one that ends there;
- **cracks:** $`\sum_k\mathbf{B}_k=\mathbf{0}`$ over the branches of each connected crack. This follows from the first two.

Only an arrival at the free surface may change the net Burgers vector of a crack. There the crack mouth is open, and Burgers content leaves the body.

**Stress intensity factors.** Near a tip the opening follows Williams' leading term, $`\mathbf{n}\cdot\mathbf{J}\simeq A_{\mathrm{I}}\sqrt{r/2\pi}`$, with $r$ the distance behind the tip. Then

```math
K_{\mathrm{I}}=\frac{\mu}{\kappa+1}\,A_{\mathrm{I}},\qquad
K_{\mathrm{II}}=\frac{\mu}{\kappa+1}\,A_{\mathrm{II}},\qquad
\kappa=3-4\nu .
```

The amplitudes $`A_{\mathrm{I}}`$, $`A_{\mathrm{II}}`$ are fitted to the reconstructed jump over a window behind the tip. A second estimator, added in the repair of the source's limitation 5 (`model/postprocessing/stress_intensity_from_j_integral.py`), uses Rice's J-integral on a circle about the tip:

```math
\begin{gathered}
J=\oint\left(W n_1-\sigma_{ij}n_j\frac{\partial u_i}{\partial x_1}\right)\mathrm{d}s=\frac{K_{\mathrm{I}}^2+K_{\mathrm{II}}^2}{E'}, \\
E'=\frac{E}{1-\nu^2}\ \text{(plane strain)},
\end{gathered}
```

with $W$ the strain energy density, $`x_1`$ along the crack at the tip, and $E$ Young's modulus. This gives $`K_{\mathrm{eff}}=\sqrt{E'J}`$.

**Growth.** A tip grows when $`K_{\mathrm{eff}}=\sqrt{K_{\mathrm{I}}^2+K_{\mathrm{II}}^2}`$ exceeds the toughness $`K_c`$. It grows in the direction of the maximum hoop stress (Erdogan and Sih 1963),

```math
\theta=2\arctan\frac{K_{\mathrm{I}}-\sqrt{K_{\mathrm{I}}^2+8K_{\mathrm{II}}^2}}{4K_{\mathrm{II}}}.
```

The growth increment is proportional to the tip's excess $`K_{\mathrm{eff}}-K_c`$, relative to the largest excess in the network. The dominant tip advances by a fixed fraction of the body size. By default a tip with $`K_{\mathrm{I}}\le 0`$ is arrested (`MODEL["closing_tips"] = "arrest"`).

**Finite bodies.** The stress field of the uncracked disk comes from a constant-element boundary element solve with Kelvin's kernels (Brebbia and Dominguez 1989; Blandford et al. 1981). The cracks see that field as the applied stress. Every few steps a second boundary solve removes the tractions that the cracks put on the free surface. This is the iterative coupling of Ghoniem (2026b).

**Conservation law of the graph.** Every segment has two ends, so

```math
\sum_{d} d\,N_d-2N_{\mathrm{seg}}=-N_{\partial},
```

with $`N_d`$ the number of vertices of degree $d$ inside the body, $`N_{\mathrm{seg}}`$ the number of segments, and $`N_\partial`$ the number of crack ends on the free surface. The weight vector ($d$ on `vertex[d]`, $-2$ on `segment`) is the engine law `segment_ends`. Every conversion and every interaction leaves it unchanged; only inflow (nucleation) and outflow (boundary arrival) change it. See [Conservation laws](Conservation-Laws.md).

**Events.** Events are transitions of the four kinds. Their rate kernels are zero, because events are not drawn from rates: the march produces them from the stress intensity factors and the geometry.

| Event | Kind | Change |
|---|---|---|
| nucleation | inflow | $`\emptyset\to 2\,\mathtt{vertex}[1]+\mathtt{segment}`$ |
| tip advance | conversion | $`\mathtt{vertex}[1]\to\mathtt{vertex}[1]+\mathtt{vertex}[2]+\mathtt{segment}`$ |
| tip branching | conversion | $`\mathtt{vertex}[1]\to\mathtt{vertex}[3]+2\,\mathtt{vertex}[1]+2\,\mathtt{segment}`$ |
| vertex meets segment | interaction | $`\mathtt{vertex}[d]+\mathtt{segment}\to\mathtt{vertex}[d+2]+2\,\mathtt{segment}`$ |
| vertices coalesce | interaction | $`\mathtt{vertex}[d]+\mathtt{vertex}[e]\to\mathtt{vertex}[d+e]`$ |
| segments cross | interaction | $`\mathtt{segment}+\mathtt{segment}\to\mathtt{vertex}[4]+4\,\mathtt{segment}`$ |
| kink removal | interaction | $`\mathtt{vertex}[2]+\mathtt{segment}\to\emptyset`$ |
| boundary arrival | outflow | $`\mathtt{vertex}[1]\to\emptyset`$ |

## Rate laws, constitutive laws and parameters

The solid is isotropic and linear elastic, in plane strain. The constitutive content is the elastic constants ($E$, $\nu$), the toughness $`K_c`$, and the growth law above. There are no rate laws: every rate kernel of the declaration is zero.

**Junction models.** The polar (`"half"`) crack mode has four junction models. They differ in their unknowns and their constraints:

| Model | Unknowns and constraints | Closes crack | Closes tips | Closes junctions |
|---|---|---|---|---|
| `strict` | one jump per junction, shared by its branches; $`\sum_k\mathbf{B}_k=\mathbf{0}`$ at a junction | yes (only for a crack that has a junction) | no | no |
| `core` | one jump per branch end at a junction; $\mathbf{J}=\mathbf{0}$ at every tip | no | yes | no |
| `soft` | as `core`, with a penalty on the differences of the jumps at a junction | no | yes | no |
| `closed` (added in ENNDS; the default) | as `core`, and $`\sum_k s_k\mathbf{J}_k=\mathbf{0}`$ at every junction | yes | yes | yes |

The dipolar (`"full"`) mode makes each crack one polyline. The source closed it by two scalar constraints, $`\int b_{\mathrm{I}}\,\mathrm{d}s=\int b_{\mathrm{II}}\,\mathrm{d}s=0`$. The default is now the vector closure (`MODEL["dipolar_closure"] = "vector"`).

**Parameters.** Case values come from the workbooks `parameters/disk_compression.xlsx`, `inclined_crack.xlsx` and `kinking_growth.xlsx`, which are git blobs identical to the source. The paper states these values:

| Case | Parameter | Value |
|---|---|---|
| disk | radius, thickness | 12.7 mm, 6.35 mm |
| disk | load, loaded arc half-angle | 10 kN, 15° ($2P/\pi d h=39.5$ MPa) |
| disk | toughness $`K_c`$ | 3 MPa√m |
| disk | Young's modulus (workbook `E_Pa`) | 231.52 GPa; the source's crack solve used 200 GPa (limitation 15) |
| disk | advance of the dominant tip per step | 5 % of the radius |
| disk | snap tolerance | 0.4 mm |
| disk | stress-field correction | every second step |
| kinking crack | half-length $a$, angle to the load, remote tension | 5 mm, 45°, 100 MPa |

Poisson's ratio of the cases is not stated in the paper or in `APPLICATION.md`. The tests of the kernels use $E=200$ GPa and $\nu=0.30$. Where the workbook values come from (a measured material or an illustration) is not documented.

## Numerical formulation

- **Crack elements.** Each branch is discretized into crack elements with piecewise constant densities (`model/crack_solver/panel_discretization.{py,cpp,h}`). By default every crack and every branch has at least the nominal number of elements (`MODEL["branch_resolution"] = "nominal"`).
- **Constrained solve.** The constrained least-squares problem is solved by the null-space method in `solvers/linear_algebra/null_space/constrained_least_squares.{py,cpp,h}`, registered as `linear_algebra.null_space`. $\mathsf{C}$ is compressed to full row rank, and $`\mathbf{q}=\mathbf{q}_p+\mathsf{Z}\mathbf{y}`$, with $`\mathbf{q}_p`$ a particular solution and $\mathsf{Z}$ an orthonormal basis of the null space of $\mathsf{C}$. The reduced problem in $\mathbf{y}$ is solved by LSMR (Fong and Saunders 2011) in Python. In C++ it is solved by an SVD compression of the constraints, a Householder basis, and a complete orthogonal decomposition. `ENGINE["constraint_solver"]` is a named string:
  - `"null_space_lapack"`: the default in `physics.yaml`, with threaded LAPACK;
  - `"null_space"`: the C++ method;
  - `"bordered_lu"`: the source's LU of the bordered system on the normal equations $\mathsf{K}^{\mathsf{T}}\mathsf{K}$. It squares the condition number, and it is used by the preset `frozen_source`.
- **Boundary elements.** The disk's field comes from the plane constant-element boundary element solver, `solvers/deterministic/pde/boundary_elements/plane/` (registered as `pde.boundary_elements.plane`). By default it is evaluated directly at every crack point (`MODEL["disk_field"] = "direct"`) instead of read from a grid. See [Boundary elements](Boundary-Elements.md).
- **Event-driven march.** `model/crack_network_march.py` runs on `solvers.deterministic.event_driven.EventDrivenMarch` (see [Event-driven march](Event-Driven-March.md)). One step:
  1. solve the crack elements and evaluate $`K_{\mathrm{I}}`$, $`K_{\mathrm{II}}`$ at every tip;
  2. advance the tips that exceed the toughness, and place a tip that has crossed the free surface on it;
  3. update the topology: a vertex within the snap tolerance of another segment joins it, and crossing segments are split;
  4. record the census, the events, their accounting, the closure residuals and the order parameters;
  5. every few steps, correct the body's stress field for the cracks.

  The march stops when no tip has a driving force, after a set number of steps, or (as an option) when a crack spans the body.
- **Two engines.** `engine="python"` is the executable specification. `engine="cpp"` is the production module (pybind11, Eigen, OpenMP), built from `model/CMakeLists.txt`, which also compiles the solver sources it needs.

## Verification

Tests are in `validation/tests/networks/brittle_fracture/`, and locked references in its `reference/`. The tolerances are those of `model_card.yaml`: the source's locked arrays within 1e-9 (Python engine) and 1e-6 (compiled engine) of each array's largest magnitude.

| Test | What it checks | Reference |
|---|---|---|
| `test_fracture_migration.py` | every moved file is the source's git blob; the source's twelve parity tests; the analytic set (straight, inclined, arc and branched cracks, Brazilian disk stress); the tutorials; the disk growth of the source | `analytic_validation.npz`, `tutorial_runs.npz`, `brazilian_disk_growth.npz`, `reference_manifest.json` |
| `test_elasticity_kernels.py` | edge-dislocation and Kelvin kernels against closed forms of plane elasticity; stress intensity estimators; Python and compiled null-space solves | analytic forms |
| `test_crack_network_march.py` | the declared states, events and `segment_ends`; the census changes by the events of each step; closure by junction model; the locked kinking and disk growth; closure and declared events only in the disk growth | `tutorial_runs.npz`, `brazilian_disk_growth.npz` |
| `test_source_repairs.py` | each repair against an independent result: the displacement kernel; the Kelvin kernels in plane stress; the direct disk field; short increments; the branch tip against Lo (1978); vector dipolar closure; path independence of the J-integral; the arc as a polyline against Cotterell and Rice (1980) | analytic forms |
| `test_acceleration.py` | each accelerated form equals the form it replaces, to the last bit; the default solve against its lock; the LAPACK null-space solve against the compiled one | `default_disk_growth.npz`, `null_space_disk_growth.npz` and their manifests |
| `test_reference_threading.py` | the source disk lock replays at 1e-9 under its recovered BLAS setting | `source_arithmetic.json` |
| `test_simulation_driver.py` | named-string options, overrides, the smoke and tutorial presets | `tutorial_runs.npz` |

The paper reports these results at the source's settings:
- **Straight crack:** $`K_{\mathrm{I}}`$ from the opening fit is 6.9 % above $\sigma\sqrt{\pi a}$ with 20 elements and 1.3 % above with 220. The ratio is constant to $10^{-12}$ over three decades of crack length.
- **Inclined crack:** $`K_{\mathrm{I}}`$ is within 2.1 % at 120 elements.
- **Kinking crack:** the first kink is −53.13°, the maximum-hoop-stress angle for $`K_{\mathrm{I}}=K_{\mathrm{II}}`$.
- **Closure:** with the `closed` junction model and the null-space solve, all three residuals stay below $5\times10^{-12}$ through the disk growth.

The three disk-lock tests run only on the lock machine class (Windows x86-64, MSVC) and skip elsewhere, with a stated reason (author decision of 2026-10-22).

## Assumptions and limits

- The model is two-dimensional and in plane strain. Every case of the source is plane strain.
- The solid is linear elastic and isotropic. Toughness is a single value $`K_c`$ with no rate dependence.
- Topology events come from geometric rules (the snap tolerance, splits) and not from a resolved physical process.
- The true-arc representation (`edge_kinds=["arc"]`) is 10 to 45 % high with the J estimate, and the error grows with the arc angle. This item is open. The polyline representation is accurate (within 3 % of Cotterell and Rice at 10°, 30° and 45°).
- The flaw population case (21 flaws) does not fragment the disk in 50 steps, and its statistics are left to the fragmentation campaign.
- The fifteen limitations of the source are listed in `APPLICATION.md`. Each is repaired, and where the repair is a setting the default is the repaired form; the preset `frozen_source` restores the source's behavior.
- The model card's range of validity is "to be declared (phase 6)".

## References

- N. Ghoniem, A constrained variational method for crack networks with criterion-based evolution, *J. Mater. Sci.: Mater. Theory* **10**, 6 (2026). doi:[10.1186/s41313-026-00076-6](https://doi.org/10.1186/s41313-026-00076-6)
- N. Ghoniem, Crack network evolution in finite domains, *J. Mater. Sci.: Mater. Theory* **10**, 9 (2026). doi:[10.1186/s41313-026-00077-5](https://doi.org/10.1186/s41313-026-00077-5)
- N. M. Ghoniem, Fragmentation of brittle solids as a phase transition of crack networks, manuscript in preparation (2026).
- N. M. Ghoniem, Fracture: the variational crack element method (VCEM), version 4.1.1, https://github.com/Ghoniem/Fracture, tag `v4.1.1` (2026).
- A. Hirano, A. Takahashi, M. Alabdullah, N. M. Ghoniem, A Discrete Crack Element (DCE) method for the uniform motion of general-shape crack distributions in finite domains, *J. Mech. Phys. Solids* **203**, 106235 (2025). doi:[10.1016/j.jmps.2025.106235](https://doi.org/10.1016/j.jmps.2025.106235)
- A. Sheng, N. M. Ghoniem, T. Crosby, G. Po, A mesh-independent method for planar three-dimensional crack growth in finite domains, *Int. J. Numer. Methods Eng.* **117**, 38–62 (2018). doi:[10.1002/nme.5946](https://doi.org/10.1002/nme.5946)
- M. Alabdullah, A. Sheng, N. Ghoniem, Discrete crack mechanics of disk compression for measurement of low fracture toughness, *Int. J. Fract.* **241**, 171–187 (2023). doi:[10.1007/s10704-023-00693-z](https://doi.org/10.1007/s10704-023-00693-z)
- B. A. Bilby, J. D. Eshelby, Dislocations and the theory of fracture, in H. Liebowitz (ed.), *Fracture: An Advanced Treatise*, Vol. I, Academic Press, 99–182 (1968).
- D. A. Hills, P. A. Kelly, D. N. Dai, A. M. Korsunsky, *Solution of Crack Problems: The Distributed Dislocation Technique*, Springer (1996). doi:[10.1007/978-94-015-8648-1](https://doi.org/10.1007/978-94-015-8648-1)
- F. Erdogan, G. C. Sih, On the crack extension in plates under plane loading and transverse shear, *J. Basic Eng.* **85**, 519–525 (1963). doi:[10.1115/1.3656897](https://doi.org/10.1115/1.3656897)
- G. C. Sih, P. C. Paris, F. Erdogan, Crack-tip, stress-intensity factors for plane extension and plate bending problems, *J. Appl. Mech.* **29**, 306–312 (1962). doi:[10.1115/1.3640546](https://doi.org/10.1115/1.3640546)
- B. Cotterell, J. R. Rice, Slightly curved or kinked cracks, *Int. J. Fract.* **16**, 155–169 (1980). doi:[10.1007/bf00012619](https://doi.org/10.1007/bf00012619)
- K. K. Lo, Analysis of branched cracks, *J. Appl. Mech.* **45**, 797–802 (1978). doi:[10.1115/1.3424421](https://doi.org/10.1115/1.3424421)
- V. Vitek, Plane strain stress intensity factors for branched cracks, *Int. J. Fract.* **13**, 481–501 (1977). doi:[10.1007/bf00034249](https://doi.org/10.1007/bf00034249)
- C. A. Brebbia, J. Dominguez, *Boundary Elements: An Introductory Course*, Computational Mechanics Publications and McGraw-Hill (1989).
- G. E. Blandford, A. R. Ingraffea, J. A. Liggett, Two-dimensional stress intensity factor computations using the boundary element method, *Int. J. Numer. Methods Eng.* **17**, 387–404 (1981). doi:[10.1002/nme.1620170308](https://doi.org/10.1002/nme.1620170308)
- S. L. Crouch, Solution of plane elasticity problems by the displacement discontinuity method. I. Infinite body solution, *Int. J. Numer. Methods Eng.* **10**, 301–343 (1976). doi:[10.1002/nme.1620100206](https://doi.org/10.1002/nme.1620100206)
- M. K. Fahad, Stresses and failure in the diametral compression test, *J. Mater. Sci.* **31**, 3723–3729 (1996). doi:[10.1007/bf00352786](https://doi.org/10.1007/bf00352786)
- D. C.-L. Fong, M. Saunders, LSMR: An iterative algorithm for sparse least-squares problems, *SIAM J. Sci. Comput.* **33**, 2950–2971 (2011). doi:[10.1137/10079687X](https://doi.org/10.1137/10079687X)
- G. A. Francfort, J.-J. Marigo, Revisiting brittle fracture as an energy minimization problem, *J. Mech. Phys. Solids* **46**, 1319–1342 (1998). doi:[10.1016/s0022-5096(98)00034-9](https://doi.org/10.1016/s0022-5096(98)00034-9)
- D. Stauffer, A. Aharony, *Introduction to Percolation Theory*, 2nd ed., Taylor & Francis (1994).
