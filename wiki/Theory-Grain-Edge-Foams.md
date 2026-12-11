# Grain-edge foams: theory

This page is the theory of an open-cell foam made by a thermal process from the edges of a polycrystal: the triple lines of a grain structure (a tessellation, a boundary network relaxed by surface tension, or a grown grain map) are the struts, its quadruple points the nodes, and the foam is loaded as a periodic network of elastoplastic ligaments with ductile failure. For running the model, see [Porous materials](Porous-Materials.md). The code is `material_models/networks/grain_edge_foam_ligament_network/`; its mechanics are the ligament kernels and lattice march of `solvers/deterministic/nonlinear/ligament_network/`, shared with the [printed lattices](Printed-Lattices.md) since release 0.4.37. The model has no paper of its own: the laws below are those of the printed-lattice report (`docs/Papers/printed_lattice_ligament_network/report_theory.tex`), restricted to the options the foam driver exposes (`physics.yaml`).

## State and variables

The model is PT-DET (`model_card.yaml`): every ligament is resolved, and the dynamics is equilibrium at each load increment followed by failure events at frozen load.

| Object | What it is | Where it is set |
|---|---|---|
| edge network | a `grain_edge_network/1` record: quadruple points `vertex_position`, edges `edge_vertices` with periodic image shifts `edge_shift`, a polyline per edge `edge_points`, the grains along each edge, `grain_volume` | `geometry/generators/grain_edge_network.py` |
| lattice graph $\mathcal{G}=(\mathcal{V},\mathcal{E})$ | the nodes at positions $`\mathbf{X}_v`$ and the struts, each with a centerline $`\mathbf{c}_e(s)`$ and a radius profile $`r_e(s)`$, $s$ the arc length; in a periodic box of edge lengths $\mathbf{L}$ an edge carries an integer shift $`\mathbf{t}_e`$ | `geometry/generators/foam/edge_network_foam.py`, `LatticeGeometry` |
| vertex unknowns | a position $\mathbf{x}$ and a rotation $\mathbf{R}$ at every vertex of the centerline network; increments are a translation and a spin $\boldsymbol\theta$, $`\mathbf{R}\leftarrow\exp([\boldsymbol\theta]_\times)\mathbf{R}`$ | the march |
| macroscopic master | the components $`H_{ij}`$ of the periodic cell's macroscopic displacement gradient, $\mathbf{F}=\mathbf{I}+\mathbf{H}$ | `LOADING.boundary` |
| fiber internal variables | plastic strain $`\mathbf{e}_p`$, accumulated plastic strain $p$, backstress $\boldsymbol\beta$, ductile damage $D$ at every fiber of every Gauss section | `fiber_plasticity.hpp`, `ligament_damage.hpp` |
| discrete states | an edge goes `intact` $\to$ `yielded` $\to$ `softening` $\to$ `broken`; a vertex goes `intact` $\to$ `cracked` $\to$ `separated` | declared to the engine as a state-transition network |

Lengths are in millimeters in the foam builder and in meters in the solver; the driver converts at the boundary.

## Governing equations

### From the edge network to the foam

The network is scaled by one factor so that the mean equivalent-sphere diameter of its grains equals the cell size `FOAM.cell_size`. Every edge becomes a strut, resampled to `points_per_edge` stations at equal arc length (a curved, relaxed triple line keeps its shape). Edges shorter than a fraction (`collapse_short_edges`, default 0.15) of the mean edge length are collapsed: their two quadruple points merge at the midpoint and the polylines of the other edges at them are bent to the new node. After the radii are set, a strut no longer than the node zones at its two ends (1.05 `node_zone_factor` times the node radii) is collapsed too, and the foam is rebuilt until none is left.

The mid-span radius of an edge is a value or a per-edge distribution (`constant`, `lognormal`, `gamma`, `normal`, with coefficient of variation `radius_cv`). With `radius_rule = "length_law"` the mid-span area follows Jang's length law,

```math
A_0(\eta)=A_0\,\bigl(d_1+d_2\,\eta^{-b}\bigr),\qquad \eta=\frac{\ell}{\bar\ell}
```

with $\ell$ the edge's length and $\bar\ell$ the mean edge length: shorter edges are thicker. The area along the edge follows a profile $`a(\xi)=A(\xi)/A_0`$, $`\xi\in[0,1]`$ the arc-length fraction: prismatic, a measured table divided by its mid-span value, or Jang's profile

```math
\frac{A(\xi)}{A_0}=c_1\,\bar\xi^{4}+c_2\,\bar\xi^{2}+1,\qquad \bar\xi=\Bigl(\xi-\tfrac12\Bigr)\frac{\ell}{\bar\ell}
```

thick at the nodes (the Plateau-border shape of a foam strut). Both Jang laws read $\eta$ clipped to `length_ratio_limits` (default 0.5 to 2), because a tessellation has far shorter edges than the real foams the laws were fitted to, where $`d_2\eta^{-b}`$ diverges. With the profile, the area $A$ scales as $a$, the moments $I$ and $J$ as $a^2$, and the fiber coordinates as $\sqrt a$.

A target relative density $`\rho^*`$ (`relative_density`, default 0.06) is met by solving for one factor on every radius (Brent's method). Where no strut's two node balls overlap, the solid volume is the closed form

```math
V_s=\sum_{v}V_{\mathrm{node},v}+\sum_{e}\Bigl(\sum_{k}\tfrac{\pi}{3}\Delta s_k\,(r_k^2+r_kr_{k+1}+r_{k+1}^2)-V^{\mathrm{cap}}_{e,a}-V^{\mathrm{cap}}_{e,b}\Bigr)
```

frusta of length $`\Delta s_k`$ and end radii $`r_k,r_{k+1}`$ along each centerline, with the caps $V^{\mathrm{cap}}$ inside the node balls removed. Otherwise (tessellation foams often have struts shorter than their node balls) the volume is integrated on a voxel grid of a third of the mean mid-span radius. The method is recorded as `density_method`. Each node ball takes the largest mid-span radius of its struts.

A geometric identity is checked on the networks: with flat faces, the mean corner angle of a foam in a periodic box is exactly $`120^\circ-60^\circ\,C/V`$ ($C$ cells, $V$ corners), 110° for Kelvin's 16 cells and 96 corners; relaxation by surface tension moves it toward Plateau's 109.47°.

### The ligament segment

Each strut is a chain of `stations_per_ligament` corotational segments (default 4). With rigid node zones a segment's ends sit at $\mathbf{x}+\mathbf{R}\mathbf{o}$, $\mathbf{o}$ an offset of length $`r_n=\lambda\,r_{\max}`$ from the vertex ($\lambda$ the node-zone factor). The six basic deformations are

```math
\mathbf{v}=(u,\ \phi_{b1}-\phi_{a1},\ \phi_{a2},\ \phi_{b2},\ \phi_{a3},\ \phi_{b3}),\qquad u=l-L_0
```

with $l$ the current chord length, $`L_0`$ the reference length, and $`\phi_a,\phi_b`$ the deformational rotations at the two ends (the foam has no thermal strain). With the basic forces $\mathbf{q}=\partial\Psi/\partial\mathbf{v}$ and their tangent $\mathbf{k}$, the element force and tangent are

```math
\mathbf{f}=\sum_k q_k\nabla v_k,\qquad \mathbf{K}=\sum_{k,l}k_{kl}\,\nabla v_k\,\nabla v_l^{\mathsf T}+\sum_k q_k\,\nabla^2 v_k
```

The gradients and Hessians are exact, computed with forward-mode hyper-dual numbers.

### Fiber sections

In the default law `fiber_section`, the section (circle, ellipse, Reuleaux triangle or three-cusp hypocycloid, at the area of the mean strut radius) is meshed into `n_fibers` fibers at $`(y_i,z_i)`$ with areas $`A_i`$, at `gauss_points` Gauss sections per segment. The section strains are $`\varepsilon_0=u/L_0`$, the twist $`\kappa_1=(\phi_{b1}-\phi_{a1})/L_0`$ and the curvatures $`\kappa_2=-\bigl((6\xi-4)\phi_{a2}+(6\xi-2)\phi_{b2}\bigr)/L_0`$ ($`\kappa_3`$ likewise). At fiber $i$

```math
\varepsilon_i=\varepsilon_0-z_i\kappa_2+y_i\kappa_3,\qquad \gamma_{xy,i}=-c\,z_i\kappa_1,\qquad \gamma_{xz,i}=c\,y_i\kappa_1
```

with $`c=\sqrt{J/I_p}`$ so that the section has the Saint-Venant torsional stiffness $GJ$. The resultants are $`N=\sum\sigma_iA_i`$, $`T=c\sum(y_i\tau_{xz,i}-z_i\tau_{xy,i})A_i`$, $`M_2=-\sum z_i\sigma_iA_i`$, $`M_3=\sum y_i\sigma_iA_i`$.

### Equilibrium of the periodic cell

The unknowns $\mathbf{z}$ are the free vertex degrees of freedom (spins scaled by a rotation length) and the free components of $\mathbf{H}$; the image end of a segment with shift $\mathbf{t}$ sits at $`\mathbf{x}_b+\mathbf{F}\mathbf{t}`$. Equilibrium at load factor $\lambda$ is

```math
\mathbf{r}(\mathbf{z},\lambda)=\mathbf{f}_{\mathrm{int}}(\mathbf{z})-\lambda\mathbf{P}=\mathbf{0}
```

with $\mathbf{P}$ the load pattern. Under displacement control $\lambda$ is the strain; under load control it is the stress. The boundary is `periodic` (every strain component given) or `mixed` (uniaxial stress, the lateral components free; the default). The macroscopic stress is $`\bar{\mathbf{P}}=V^{-1}\sum_i\mathbf{f}_i\otimes\mathbf{X}_i`$ over the controlled vertices.

## Rate laws, constitutive laws and parameters

**The fiber law.** Each fiber carries J2 plasticity in the subspace $`\boldsymbol\sigma=(\sigma,\tau_{xy},\tau_{xz})`$, $`\boldsymbol\sigma=\mathbf{D}(\mathbf{e}-\mathbf{e}_p)`$, $\mathbf{D}=\mathrm{diag}(E,G,G)$. With $`\mathbf{P}_\sigma=\mathrm{diag}(1,3,3)`$ and $\mathbf{a}=\boldsymbol\sigma-\boldsymbol\beta$,

```math
f=\sqrt{\mathbf{a}^{\mathsf T}\mathbf{P}_\sigma\mathbf{a}}-\bigl(\sigma_y+R(p)\bigr)\le0,\qquad \dot{\mathbf{e}}_p=\dot\lambda_p\,\mathbf{n},\qquad \mathbf{n}=\frac{\mathbf{P}_\sigma\mathbf{a}}{\sqrt{\mathbf{a}^{\mathsf T}\mathbf{P}_\sigma\mathbf{a}}}
```

with $`\dot\lambda_p`$ the plastic multiplier and $R(p)$ the isotropic hardening. The foam driver allows `linear` ($R=Hp$, $H$ the table's slope) or `none` (`MATERIAL.isotropic_hardening`). The solver also carries Voce hardening and an Armstrong-Frederick backstress; the foam driver does not expose them. A ligament is marked yielded when 5 % of the fibers of a section have yielded (Harb et al.).

The other laws (`NETWORK.law`) are `resultant_plasticity`, a convex yield surface in $`(N,T,M_2,M_3)`$ fitted once per section from its fully plastic states (about ten times cheaper), and `elastic`, the flexibility-based element, exact for an elastic nonprismatic beam without span loads.

**Ductile damage** (`FAILURE.damage = "johnson_cook"`, fiber sections only). Each fiber accumulates $`D=\int dp/\varepsilon_f(\eta)`$, $`\eta=\sigma_m/\sigma_{eq}`$ the triaxiality of its three-component state, with Johnson-Cook's fracture strain

```math
\varepsilon_f=d_1+d_2\,e^{d_3\eta}
```

(the solver's temperature factor $`(1+d_5T^*)`$ is inactive: the foam runs at 293.15 K with no thermal network). At $D=1$ the fiber softens, its stress scaled by $1-\omega$, $`\omega=(p-p_d)/\Delta p_f\in[0,1]`$, with Hillerborg's regularization

```math
\Delta p_f=\frac{2}{\sigma_d}\Bigl(\frac{G_f}{l_e}-\frac{\sigma_d^2}{2E}\Bigr)
```

$`\sigma_d`$ the stress at the onset, $`G_f`$ the fracture energy per unit area, $`l_e`$ the element length, so that a localized section dissipates $`G_fA`$ whatever the number of segments. Defaults: $`d_1=0.3`$, $`d_2=d_3=0`$, $`G_f=10^4`$ J m⁻² (`physics.yaml`; their source is not documented).

**Material table.** The only table is `parameters/stainless_steel_316l_slm.json`, a copy of the printed lattice's (selective-laser-melted 316L, kept equal by a test). Every row is marked `basis: assumed`:

| Symbol | Value | Source stated in the table |
|---|---|---|
| $E$ | 193 GPa | typical wrought-alloy handbook value |
| $\nu$ | 0.3 | typical wrought-alloy handbook value |
| $`\sigma_y`$ | 500 MPa | as-built laser powder-bed fusion 316L range 450 to 590 MPa, "as recalled, not checked" |
| $`\sigma_u`$ | 650 MPa | commonly reported as-built range |
| $`\varepsilon_f`$ | 0.4 | as-built SLM 316L is ductile |
| $H$ | 377 MPa | computed: $`(\sigma_u-\sigma_y)/(\varepsilon_f-\sigma_y/E)`$ |
| $\rho$ | 7990 kg m⁻³ | handbook value |

The thermal rows (conductivity, specific heat, expansion, emissivity) are in the table but unused, since the foam has no thermal network.

**Jang constants** (`geometry/representations/ligament_sections.py`, from Harb, Taciroglu and Ghoniem 2013): aluminum $`c_1=36`$, $`c_2=1`$, $`d_1=0.6633`$, $`d_2=0.2648`$, $b=2.5963$; polyurethane $`c_1=96`$, $`c_2=1`$, $`d_1=0.5656`$, $`d_2=0.3869`$, $b=1.4297$.

## Numerical formulation

- **Network.** A `grain_edge_network/1` record from `polycrystal_grain_dynamics` (the vertex model's tessellation or relaxed 3D boundary network, or the continuum model's grown grain map fitted by a Laguerre tessellation), or the straight edges of a periodic tessellation built in the driver: Kelvin's packing (two seeds per cubic cell, perturbed by up to `perturbation` of the cell), or random Voronoi (`uniform`) or Laguerre (`lognormal`, `size_spread`) seeds.
- **Kernels.** `ligament_kernels.hpp`, `fiber_plasticity.hpp`, `resultant_plasticity.hpp`, `ligament_damage.hpp`, `ligament_network.hpp`, on the corotational beam and hyper-dual numbers of `solvers/deterministic/nonlinear/network_equilibrium/`. The fiber law is integrated by closest-point projection (backward Euler for the flow) with an exact algorithmic tangent.
- **March.** `lattice_march.hpp` (`LatticeMarch`): at each increment, Newton on the manifold of rotations with Levenberg shifts and an Armijo line search whose merit is the trapezoid-rule path integral of the residual (the stored energy of a plastic network is not its incremental potential). Internal variables are committed only at convergence. After an increment converges, every segment and vertex is checked; the elements whose utilization reaches 1 change state together and the network is solved again at the same $\lambda$, until none reaches 1 (one avalanche). An increment is halved when a solve fails or an avalanche exceeds a set size.
- **Loading.** The `reference` preset compresses a perturbed Kelvin polycrystal of 16 grains (Jang struts, 316L, $`\rho^*=0.06`$) in uniaxial stress along $z$ to 10 % in 20 increments; `smoke` goes to 2 % in 4 increments.
- **Outputs.** The nominal stress-strain curve, the failure events and avalanches, `lattice_snapshot/1` snapshots, and the `homogenized_response/1` port record (secant modulus of the first increment, peak stress, absorbed energy per unit volume, relative density).

## Verification

| Test | What it checks |
|---|---|
| `validation/tests/networks/grain_edge_foam_ligament_network/test_simulation_driver.py` | the coupled smoke case reproduces, bit for bit on the lock's machine class, the lock the printed lattice's driver made before the move (`reference/foam_driver_smoke.json`: 96 nodes, 192 ligaments, 4 increments, none unconverged); elsewhere the record and every discrete outcome exactly; the tessellation source gives the vertex model's `grain_edge_network/1` columns exactly; a run writes its records with provenance; unknown options are refused; the materials table equals the printed lattice's |
| `validation/tests/geometry/test_edge_network_foam.py` | the cell size, the radius along every edge for each profile, the length law and the radius distributions (reproduced by their seed), the target relative density, the collapse of short edges keeping the network joined |
| `validation/tests/geometry/test_grain_edge_network.py` | Voronoi networks have quadruple points and triple lines; the JSON record reads back exactly; the Laguerre fit of a grain map meets its volume tolerance; flat faces give the Euler mean corner angle $120^\circ-60^\circ C/V$ |
| `validation/tests/interfaces/test_grain_foam_coupling.py` | the ports bind directly from both grain models; the coupled foam (participant `PorousFoam`) equals the foam model run alone on the same record, bit for bit |

The ligament kernels and the march are verified by the printed lattice's tests (`validation/tests/networks/printed_lattice_ligament_network/`); see [Printed lattices: theory](Theory-Printed-Lattices.md).

## Assumptions and limits

- A periodic cell under periodic or mixed boundary conditions only: no platens, no contact and no densification (`model_card.yaml`).
- No thermal network: the printed lattice's thermomechanical coupling stays in that model.
- Small strains in the element frame (corotational kinematics); geometrically exact beams, needed for polymer foams, are not built. Buckling is not a law: it comes from the kinematics with at least four segments per strut and the imperfections of the geometry.
- Jang's profile and length law were fitted to real aluminum and polyurethane foams; the foam builder clips $\eta$ to keep them finite on tessellation edges.
- A `grown_continuum` network is a Laguerre tessellation fitted to the grains' centroids and volumes, not their exact shapes.
- Every 316L parameter is assumed, not measured on printed or foamed material.
- Brittle ligament and node failure (Weibull capacities, node cracking and splitting) exist in the solver but are not options of the foam driver.
- Not yet built: the class's acceptance cases (Hashin-Shtrikman bounds and a dilute-limit analytic case as locked references), a notebook, and a tracked reference run (`material_models/classes/porous_materials/PLAN.md`).

## References

The model has no bibliography of its own; these are the entries of the printed-lattice report (`docs/Papers/printed_lattice_ligament_network/report_references.tex`) behind the laws above.

- R. Harb, E. Taciroglu, N. M. Ghoniem, Partitioning of elastic energy in open-cell foams under finite deformations, Acta Mater. 61 (2013) 1454-1468. doi:[10.1016/j.actamat.2012.11.022](https://doi.org/10.1016/j.actamat.2012.11.022)
- W.-Y. Jang, A. M. Kraynik, S. Kyriakides, On the microstructure of open-cell foams and its effect on elastic properties, Int. J. Solids Struct. 45 (2008) 1845-1875. doi:[10.1016/j.ijsolstr.2007.10.008](https://doi.org/10.1016/j.ijsolstr.2007.10.008)
- M. A. Crisfield, Non-linear Finite Element Analysis of Solids and Structures, Vol. 2: Advanced Topics, Wiley, 1997, ISBN 0-471-95649-X.
- J.-M. Battini, C. Pacoste, Co-rotational beam elements with warping effects in instability problems, Comput. Methods Appl. Mech. Eng. 191 (2002) 1755-1789. doi:[10.1016/S0045-7825(01)00352-8](https://doi.org/10.1016/S0045-7825(01)00352-8)
- E. Spacone, F. C. Filippou, F. F. Taucer, Fibre beam-column model for non-linear analysis of R/C frames: Part I. Formulation, Earthquake Eng. Struct. Dyn. 25 (1996) 711-725. doi:[10.1002/(SICI)1096-9845(199607)25:7<711::AID-EQE576>3.0.CO;2-9](https://doi.org/10.1002/(SICI)1096-9845(199607)25:7<711::AID-EQE576>3.0.CO;2-9)
- S. El-Tawil, G. G. Deierlein, Stress-resultant plasticity for frame structures, J. Eng. Mech. 124 (1998) 1360-1370. doi:[10.1061/(ASCE)0733-9399(1998)124:12(1360)](https://doi.org/10.1061/(ASCE)0733-9399(1998)124:12(1360))
- J. C. Simo, T. J. R. Hughes, Computational Inelasticity, Springer, 1998. doi:[10.1007/b98904](https://doi.org/10.1007/b98904)
- S. B. Dong, C. Alpdogan, E. Taciroglu, Much ado about shear correction factors in Timoshenko beam theory, Int. J. Solids Struct. 47 (2010) 1651-1665. doi:[10.1016/j.ijsolstr.2010.02.018](https://doi.org/10.1016/j.ijsolstr.2010.02.018)
- G. R. Johnson, W. H. Cook, Fracture characteristics of three metals subjected to various strains, strain rates, temperatures and pressures, Eng. Fract. Mech. 21 (1985) 31-48. doi:[10.1016/0013-7944(85)90052-9](https://doi.org/10.1016/0013-7944(85)90052-9)
- A. Hillerborg, M. Modéer, P.-E. Petersson, Analysis of crack formation and crack growth in concrete by means of fracture mechanics and finite elements, Cem. Concr. Res. 6 (1976) 773-781. doi:[10.1016/0008-8846(76)90007-7](https://doi.org/10.1016/0008-8846(76)90007-7)
