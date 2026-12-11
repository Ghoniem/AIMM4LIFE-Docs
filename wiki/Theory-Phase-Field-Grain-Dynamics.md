# Continuum grain growth (threshold dynamics and Allen–Cahn): theory

The model moves isotropic grain boundaries by mean curvature on a periodic square (2D) or cubic (3D) grid, by two continuum methods: threshold dynamics of a grain-label map, and the multi-order-parameter Allen–Cahn model with one order parameter per grain. It is the independent continuum reference of stage 6 of the grain-growth and recrystallization plan (task 6.3), against which the three-dimensional boundary network is checked, and it grows the 3D microstructures that the porous-materials class reads as foam skeletons. Its usage page is [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md). The code is in `material_models/continua/polycrystal_phase_field_dynamics/`, with the marches in `solvers/deterministic/pde/phase_field/`.

## State and variables

| Method | State | Where |
|---|---|---|
| threshold dynamics | a grain label per grid cell; equivalently one indicator $`\chi_q\in\{0,1\}`$ per grain $q$ | `threshold_dynamics.h`, `local_threshold_dynamics.h` |
| Allen–Cahn | one real order parameter $`\phi_i(\mathbf x)`$ per grain $i$ at every cell (spectral) or node (finite elements) | `spectral_allen_cahn.h`, `finite_element_allen_cahn.h` |

The grid is periodic with spacing $h$ and $N$ cells along each axis ($N\ge 8$). The starting map is a periodic Voronoi tessellation of a given number of grains, or one spherical (circular in 2D) grain in a matrix (`model/grain_maps.py`; option `MICROSTRUCTURE.kind`).

The outputs at each sample time are the label map (for Allen–Cahn, the grain of the largest order parameter in each cell), the grain count, the mean grain area or volume in cell units, and, for Allen–Cahn, the free energy (`physics.yaml`, observables). The typed output port `grain_edge_network/1` carries the triple lines of a grown 3D microstructure (see Numerical formulation).

## Governing equations

### The boundary law

The grain-dynamics class moves a boundary along its normal at

```math
v_n=M\left(\gamma K+\Delta e_s-P_Z\right)
```

with $M$ the boundary mobility (m$^4$ J$^{-1}$ s$^{-1}$), $\gamma$ the boundary energy (J m$^{-2}$), $K$ the curvature (the sum of the principal curvatures in 3D, the curvature of the line in 2D), $`\Delta e_s`$ the stored-energy difference across the boundary and $`P_Z`$ a pinning pressure. This model carries neither stored energy nor pinning, so it solves the curvature flow

```math
v_n=M\gamma K
```

with isotropic, constant $M$ and $\gamma$.

### Closed-form consequences used as checks

A sphere ($d=3$) or circle ($d=2$) of radius $R$ obeys $dR/dt=-M\gamma(d-1)/R$, so

```math
R^2=R_0^2-2(d-1)\,M\gamma\,t
```

which is $`R^2=R_0^2-4M\gamma t`$ in 3D. The volume vanishes at $`t=R_0^2/(4M\gamma)`$.

With triple junctions at $120^\circ$, a 2D grain of $n$ sides changes its area at the von Neumann–Mullins rate

```math
\frac{dA}{dt}=\frac{\pi}{3}\,M\gamma\,(n-6)
```

A 3D grain changes its volume at the MacPherson–Srolovitz rate

```math
\frac{dV}{dt}=-2\pi M\gamma\left(\mathcal L-\frac{\mathcal E}{6}\right),\qquad \mathcal L=\frac{1}{2\pi}\sum_i e_i\alpha_i
```

with $\mathcal L$ the grain's mean width, $\mathcal E$ the total length of its triple lines, and the sum over the edges of a piecewise-flat surface of length $`e_i`$ and exterior dihedral angle $`\alpha_i`$. The 3D form is not measured by this model (see Verification).

### Threshold dynamics

Each grain $q$ is held as its indicator $`\chi_q`$. One step of length $\Delta t$ convolves every indicator with the heat kernel $`G_\tau`$ of diffusion time $\tau=M\gamma\Delta t$ and gives each cell to the grain with the largest value:

```math
\chi_q^{n+1}(\mathbf x)=\mathbf 1\left[q=\arg\max_p\,(G_\tau*\chi_p^n)(\mathbf x)\right],\qquad \hat G_\tau(\mathbf k)=e^{-|\mathbf k|^2\tau}
```

with $\mathbf k$ the wave vector. With equal boundary energies, boundaries move by $`v_n=M\gamma K`$ to first order in $\tau$ (Merriman, Bence and Osher; Esedoḡlu and Otto).

### Multi-order-parameter Allen–Cahn

The free energy is that of Fan and Chen in the form of Moelans, Blanpain and Wollants:

```math
F=\int\left\{m\left[\sum_i\left(\frac{\phi_i^4}{4}-\frac{\phi_i^2}{2}\right)+\frac32\sum_{i\lt j}\phi_i^2\phi_j^2+\frac14\right]+\frac{\kappa}{2}\sum_i|\nabla\phi_i|^2\right\}dV
```

with $m$ the bulk energy coefficient (J m$^{-3}$), $\kappa$ the gradient coefficient (J m$^{-1}$), and the interaction parameter $3/2$, which makes the profile across a boundary symmetric. Each order parameter relaxes non-conservatively,

```math
\frac{\partial\phi_i}{\partial t}=-L\,\frac{\delta F}{\delta\phi_i}=-L\left[f'_i(\boldsymbol\phi)-\kappa\nabla^2\phi_i\right]
```

with $L$ the relaxation coefficient (m$^3$ J$^{-1}$ s$^{-1}$) and $`f'_i=\partial f/\partial\phi_i`$ the derivative of the bulk density $f$ in square brackets above (times $m$). The march is a gradient flow of $F$, so $F$ does not rise.

## Rate laws, constitutive laws and parameters

### Allen–Cahn coefficients from the boundary properties

For interaction parameter $3/2$, a boundary of energy $\sigma$, mobility $\mu$ and width $\ell$ (defined as $1/\max\lvert\nabla\phi\rvert$) has (Moelans et al. 2008)

```math
m=\frac{6\sigma}{\ell},\qquad\kappa=\frac34\,\sigma\ell,\qquad L=\frac{4\mu}{3\ell}
```

so that $\sigma=\tfrac{\sqrt2}{3}\sqrt{\kappa m}$, $\ell=\sqrt{8\kappa/m}$, and a boundary moves at $v=L\kappa K=\mu\sigma K$ in the sharp-interface limit. In this model $\sigma=\gamma$ and $\mu=M$. The width $\ell$ is a numerical parameter (option `METHOD.width`, default 4 cells). This relation is the model's physics kernel, `moelans_coefficients` and `MoelansGrainEnergy` in `model/grain_free_energy.h`.

### Parameters

The only parameter file, `parameters/benchmark_units.json`, sets benchmark units: no material is represented.

| Symbol | Name | Value | Unit | Source |
|---|---|---|---|---|
| $\gamma$ | boundary energy (isotropic) | 1 | J m$^{-2}$ | benchmark unit |
| $M$ | boundary mobility (isotropic) | 1 | m$^4$ J$^{-1}$ s$^{-1}$ | benchmark unit |
| $h$ | grid spacing | 1 | m | benchmark unit |

Lengths are therefore in cells and time in units of $h^2/(M\gamma)$.

### Numerical parameters (`physics.yaml`, group `METHOD`)

| Option | Meaning | Default |
|---|---|---|
| `name` | `threshold_dynamics` or `allen_cahn` | `threshold_dynamics` |
| `diffusion_cells` | $M\gamma\Delta t/h^2$, the default step of threshold dynamics | 4 |
| `width` | Allen–Cahn width $\ell$ in cells | 4 |
| `stability_fraction` | $`\Delta t\,L\,m`$, the default step of Allen–Cahn | 0.01 |
| `convolution` | `spectral` (whole grid) or `local` (each grain in its own box) | `spectral` |
| `time_step_rule` | `fixed`, or `grain_size`: $M\gamma\Delta t=\alpha h\bar R$ | `fixed` |
| `step_factor` | $\alpha$ of the grain-size rule | 0.5 |

The value $\alpha=0.5$ comes from probes of release 0.4.15: $\alpha=0.25$ stalls the boundaries and $\alpha=1$ makes the von Neumann–Mullins slope 10 to 17 % high.

## Numerical formulation

Both methods are C++ marches on a periodic grid with real-to-complex transforms by pocketfft on one thread (`periodic_spectral_grid.h`). The model compiles them with its physics kernel into the pybind11 module `phase_field_kernels` (`model/phase_field_bindings.cpp`, driven from `model/compiled_phase_field.py` and `model/simulation_driver.py`).

**Threshold dynamics, spectral** (`threshold_dynamics.h`). Every indicator is convolved over the whole grid by multiplying its transform by $e^{-|\mathbf k|^2\tau}$: one transform pair per grain per step, which suits tens to hundreds of grains. The method needs $h\ll\sqrt\tau\ll R$. A boundary moves about $\tau K$ per step; it stalls when that is less than a cell, and the error grows with $\tau/R^2$.

**Threshold dynamics, local** (`local_threshold_dynamics.h`, release 0.4.15; Elsey, Esedoḡlu and Smereka). Each grain is convolved only in its periodic bounding box, padded by the reach $`r=\lceil 3.5\sigma_G/h\rceil`$ of a sampled Gaussian of variance $`\sigma_G^2=2\tau`$, separably along each axis. A step costs the sum of the box volumes. With the grain-size rule the step follows the grains,

```math
M\gamma\Delta t=\alpha\,h\,\bar R
```

with $\bar R$ the mean equivalent radius, so that a boundary keeps moving about $\alpha$ cells per step as the grains grow (derived in the paper). On $256^3$ cells with 80,000 grains a step takes 7 s at the start, and a run to 2,000 grains takes about 52 steps and 5.5 minutes.

**Allen–Cahn, spectral** (`spectral_allen_cahn.h`; Chen and Shen). Semi-implicit, with the gradient term implicit and the bulk term explicit, first order in $\Delta t$:

```math
\hat\phi_i^{\,n+1}=\frac{\left[\phi_i^n-\Delta t\,L\,f'_i(\boldsymbol\phi^n)\right]^\wedge}{1+\Delta t\,L\kappa|\mathbf k|^2}
```

where $^\wedge$ is the discrete Fourier transform. The bulk derivative $`f'_i`$ is supplied by the model through the `BulkFreeEnergy` interface (`MoelansGrainEnergy`).

**Allen–Cahn, finite elements** (`finite_element_allen_cahn.h`, release 0.4.18; MFEM, module `phase_field_finite_element_kernels`, built where MFEM is found). On linear simplices, the Galerkin form of the spectral step (derived in the paper):

```math
\left(\mathbf M+\Delta t\,L\kappa\,\mathbf K\right)\boldsymbol\phi_i^{\,n+1}=\mathbf M\boldsymbol\phi_i^{\,n}-\Delta t\,L\,\mathbf M_\ell\,f'_i(\boldsymbol\phi^n)
```

with $\mathbf M$ the consistent mass matrix, $`\mathbf M_\ell`$ its row sums (the lumped mass) and $\mathbf K$ the stiffness matrix. One symmetric positive-definite matrix serves every field; each field is one conjugate-gradient solve with a Jacobi preconditioner. The boundaries are natural (no flux).

**The grain-edge network** (`model/grain_edge_network.py`). A periodic Voronoi map grows by local threshold dynamics with the grain-size step until at most a given number of grains remain. Its grains are then replaced by a Laguerre tessellation with their centroids and volumes, whose edges are published as `grain_edge_network/1`. The fit keeps each grain's position and size, not its curved shape, and the largest relative volume error of the fit is recorded with the network.

## Verification

Tests are in `validation/tests/continua/polycrystal_phase_field_dynamics/`. Tests that need a compiled module are skipped with a stated reason when it is not built.

| Test | What it checks | Result |
|---|---|---|
| `test_continuum_benchmarks.py::test_v6_1_a_sphere_shrinks_as_r_squared` | V6.1: $`R^2=R_0^2-4M\gamma t`$ in 3D within 1 % | threshold dynamics 0.48 % ($128^3$, $`R_0=40h`$); Allen–Cahn 0.62 % ($64^3$, $`R_0=16h`$, $\ell=4h$); met |
| `test_v6_5_allen_cahn_converges_in_the_width` | V6.5: rate at $\Delta t\to0$ against $`R_0/\ell`$ | 2.85, 0.67, 0.16 % at $`R_0/\ell=2.5,5,10`$: second order, $`(\ell/R_0)^2`$; met |
| `test_v6_5_threshold_dynamics_converges_as_the_grid_and_step_shrink` | V6.5 for threshold dynamics with $`M\gamma\Delta t=\alpha hR_0`$ | 2D 1.97, 0.13, 0.52 % at $`R_0/h=64,128,256`$ (not monotone: a boundary moves a whole number of cells per step); 3D 1.75, 0.81, 0.48 % at 20, 30, 40; met |
| `test_allen_cahn_free_energy_falls` | gradient flow: $F$ does not rise (2D, 12 grains) | met |
| `test_threshold_dynamics_keeps_flat_boundaries`, `test_a_single_grain_is_at_rest` | flat boundaries and a single grain stay at rest | exact; round-off |
| `test_the_spectral_gradient_energy_of_a_fourier_mode` | $F$ of a Fourier mode on even and odd grids | to $10^{-12}$ |
| `test_local_threshold_dynamics.py` | V6.1 by the local march; local against spectral; the grain-size rule | 0.46 %; 17 of 16,384 cells differ after 20 steps of a 2D Voronoi map |
| `test_finite_element_allen_cahn.py` | single grain at rest; exact gradient energy of a linear field; finite elements against spectral on a small 2D case; V6.1 and V6.5 from the recorded study | see below |
| `test_locked_runs.py` | six locked runs (`td2d_voronoi`, `td3d_voronoi`, `ac2d_voronoi`, `ac3d_sphere`, `lt2d_voronoi`, `lt3d_grain_size`) against `reference/phase_field_locks.npz` | threshold dynamics: labels and step counts exactly; Allen–Cahn: fields to $10^{-10}$ absolute, free energy to $10^{-10}$ relative |
| `test_normal_growth_record.py` | V6.6 and the 2D form of V6.4 from `reference/normal_growth.json` | verdicts recomputed from the saved cases to $10^{-9}$; offset-power exponents to $4\times10^{-5}$ of each fit's standard error |
| `test_grain_statistics.py` | neighbor counting, equivalent radii, growth fits and the Weibull shape on constructed data | met |
| `test_grain_edge_network.py`, `test_volume_views.py` | the fitted edge network of a grown map; 3D pictures and VTK files | met |

The lock script is `scripts/lock_phase_field_references.py`; locks are built with `-O2 -ffp-contract=off` (MSVC `/O2 /fp:precise`) and pocketfft on one thread.

**Recorded results.**

- **Finite elements** (`studies/finite_element_reference.py`, `reference/finite_element_reference.json`): V6.1 in 3D gives 1.51 % at $\Delta t\to0$ ($96^3$, $`R_0=30h`$, $\ell=4h$), short of 1 %; V6.5 in 2D gives 2.98, 0.95, 0.47 % at $`R_0/\ell=2.5,5,10`$, reductions 3.1 and 2.0, short of the rule's 3 at the finest width. Both shortfalls are spatial errors of linear elements across a four-cell interface.
- **V6.6, 3D normal growth** (`studies/normal_growth.py`, three seeds of $256^3$ from 80,000 to 2,000 grains): growth exponent $n$ 0.463 to 0.476 by the log-log fit (the 3D lattice gives 0.46 to 0.47) and 0.461 to 0.556 by the offset power law (Elsey et al. 0.501 to 0.518; the fit is ill-conditioned over 25 samples); faces per grain 13.72 to 13.78 against 13.766 (Mason et al.); Weibull shape 2.82 to 2.99 against 2.762; Kolmogorov–Smirnov distance 0.017 to 0.025 between the window's ends.
- **V6.4 in 2D**: $dA/dt$ against $(\pi/3)M\gamma(n-6)$ gives 0.98 to 0.99 of the slope at $\bar R=15h$ and 1.04 at $29h$.
- **V6.4 in 3D** (MacPherson–Srolovitz) is open: a grain's mean width and triple-line length are not measurable on a voxel map to 2 %, and the check is left to the 3D boundary network.

## Assumptions and limits

- Isotropic boundary energy and mobility; no stored energy, pinning or misorientation dependence.
- No material is represented: the parameters are benchmark units, and there is no comparison with experiment (`model_card.yaml`, `validity`).
- Spectral threshold dynamics costs one transform pair per grain per step; the local form is for many grains. The grain-size step works only in a window of $\alpha$ (see above).
- Threshold dynamics is first order in $\tau$ and needs $h\ll\sqrt\tau\ll R$; in 2D its convergence is not monotone.
- Allen–Cahn keeps one field per grain and needs about four cells across each boundary, so it runs on fewer grains than threshold dynamics. Its march is first order in $\Delta t$.
- Allen–Cahn on linear simplices is short of V6.1 in 3D and of V6.5 at the finest width; the paper names a finer mesh or quadratic elements as the next run.
- The `grain_edge_network/1` export replaces curved grains by a Laguerre fit of their centroids and volumes.
- How grain coalescence (two grains sharing one order parameter) is handled in Allen–Cahn is not documented in the sources.

## References

From `docs/Papers/polycrystal_grain_dynamics/references.tex`:

- J. E. Burke, D. Turnbull, Recrystallization and grain growth, *Prog. Met. Phys.* 3 (1952) 220–292, doi:10.1016/0502-8205(52)90009-9.
- W. W. Mullins, Two-dimensional motion of idealized grain boundaries, *J. Appl. Phys.* 27 (1956) 900–904, doi:10.1063/1.1722511.
- R. D. MacPherson, D. J. Srolovitz, The von Neumann relation generalized to coarsening of three-dimensional microstructures, *Nature* 446 (2007) 1053–1055, doi:10.1038/nature05745.
- B. Merriman, J. K. Bence, S. J. Osher, Motion of multiple junctions: a level set approach, *J. Comput. Phys.* 112 (1994) 334–363, doi:10.1006/jcph.1994.1105.
- S. Esedoḡlu, F. Otto, Threshold dynamics for networks with arbitrary surface tensions, *Commun. Pure Appl. Math.* 68 (2015) 808–864, doi:10.1002/cpa.21527.
- M. Elsey, S. Esedoḡlu, P. Smereka, Diffusion generated motion for grain growth in two and three dimensions, *J. Comput. Phys.* 228 (2009) 8015–8033, doi:10.1016/j.jcp.2009.07.020.
- M. Elsey, S. Esedoḡlu, P. Smereka, Large-scale simulation of normal grain growth via diffusion-generated motion, *Proc. R. Soc. A* 467 (2011) 381–401, doi:10.1098/rspa.2010.0194.
- D. Fan, L.-Q. Chen, Computer simulation of grain growth using a continuum field model, *Acta Mater.* 45 (1997) 611–622, doi:10.1016/S1359-6454(96)00200-5.
- C. E. Krill III, L.-Q. Chen, Computer simulation of 3-D grain growth using a phase-field model, *Acta Mater.* 50 (2002) 3059–3075, doi:10.1016/S1359-6454(02)00084-8.
- N. Moelans, B. Blanpain, P. Wollants, Quantitative analysis of grain boundary properties in a generalized phase field model for grain growth in anisotropic systems, *Phys. Rev. B* 78 (2008) 024113, doi:10.1103/PhysRevB.78.024113.
- L. Q. Chen, J. Shen, Applications of semi-implicit Fourier-spectral method to phase field equations, *Comput. Phys. Commun.* 108 (1998) 147–158, doi:10.1016/S0010-4655(97)00115-X.
- R. Anderson et al., MFEM: a modular finite element methods library, *Comput. Math. Appl.* 81 (2021) 42–74, doi:10.1016/j.camwa.2020.06.009.
- J. K. Mason, E. A. Lazar, R. D. MacPherson, D. J. Srolovitz, Geometric and topological properties of the canonical grain-growth microstructure, *Phys. Rev. E* 92 (2015) 063308, doi:10.1103/PhysRevE.92.063308.
- E. A. Lazar, J. K. Mason, R. D. MacPherson, D. J. Srolovitz, A more accurate three-dimensional grain growth algorithm, *Acta Mater.* 59 (2011) 6837–6847, doi:10.1016/j.actamat.2011.07.052.
- M. Reinecke, pocketfft (C++ header-only version), https://github.com/mreineck/pocketfft (no DOI; the commit is pinned in `backend/libraries/manifest.yaml`).

Read more: the paper's theory, results and verification sections in `docs/Papers/polycrystal_grain_dynamics/`; the plan, Part I (phase-field and threshold-dynamics review) and Part II, stage 6, in `docs/development_plans/grain_growth_and_recrystallization/`.
