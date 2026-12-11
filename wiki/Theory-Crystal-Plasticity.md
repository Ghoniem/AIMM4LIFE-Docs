# Crystal plasticity: theory

The Taylor formulation assigns the imposed velocity gradient to each grain and computes a volume-weighted mean stress. The periodic full-field formulation solves for the spatial variation of deformation under equilibrium. Each grain integrates an elasto-viscoplastic law with cubic elasticity, crystallographic slip and dislocation-density hardening. The kernels are LLNL's ExaCMech `v0.4.3` and its solver library SNLS `v0.4.2`. For the layout, presets and how to run it, see [Crystal plasticity](Crystal-Plasticity.md). The code is in `material_models/continua/polycrystal_plasticity/`; the paper is `docs/Papers/polycrystal_elastoviscoplastic_crystal_plasticity/`.

## Full-field equilibrium and the temperature-dependent tensile benchmark

Each voxel integrates the crystal law in its own orientation. The periodic spectral solver enforces equilibrium of the heterogeneous stress field. The Newton–Krylov iteration uses a positive reference medium, an Armijo line search and a rotated derivative. Taylor averaging imposes the same deformation on all grains, whereas the periodic calculation permits strain redistribution. In the S3 comparison, this reduced the macroscopic stress by 12.7–15.7% relative to Taylor. The missing spin derivative in the local tangent limited the measured Newton order. PR #358, PR #363, PR #365

Stage S9 transfers the mean-field J4 set to the crystal. The lath bound acts at grain level and its climb relaxation uses the slip-system rate. T1 then tested unirradiated EUROFER 97 in tension over 20–550 °C on a periodic cell of 32³ voxels and 64 grains. Measured true curves and curves reconstructed from strength and uniform elongation are separate comparison series. Ten of eleven temperatures met the strength criterion. At 450 °C the prediction missed the Materna-Morris band by −6.9%. The slip parameter remained unidentified, and the computed curves at several temperatures did not reach the Considère condition. The parameter file records a fit with open validation criteria. PR #404, PR #405, PR #408

## State and variables

The state of one grain is:

| Variable | Meaning |
|---|---|
| $\boldsymbol{e}$ | deviatoric elastic strain of the lattice, five components |
| $q$ | orientation of the lattice, a unit quaternion |
| $h$ | the hardness state: the dislocation densities of the hardening law |
| $`\dot\gamma_\alpha`$ | slip rates of the $n$ slip systems at the end of the last step |

A slip system $\alpha$ has a plane normal $`\boldsymbol{m}_\alpha`$ and a slip direction $`\boldsymbol{s}_\alpha`$. The symmetric and skew parts of $`\boldsymbol{s}_\alpha\otimes\boldsymbol{m}_\alpha`$ are $`\mathbf{P}_\alpha`$ and $`\mathbf{Q}_\alpha`$. Deviatoric symmetric tensors are stored as five-vectors in an orthonormal basis, so a double contraction is a dot product.

The hardness state depends on the law:

| Law (driver name) | Lattice | Populations of a grain | Auxiliary variables |
|---|---|---|---|
| Kocks–Mecking (`kocks_mecking`) | FCC, 12 systems | one density $\rho$ | accumulated shear |
| Orowan (`orowan`) | FCC, 12 systems | mobile $`\rho_M^\alpha`$ and immobile $`\rho_I^\alpha`$ on each system | accumulated shear |
| dislocation-density viscoplasticity (`dislocation_density`) | BCC, 12 $`\{110\}\langle111\rangle`$ systems | mobile $`\rho_m`$, static $`\rho_s`$, boundary $`\rho_b`$ | subgrain radius $`R_{sb}`$, deviatoric backstress $\mathbf{X}$ (five components), accumulated strain |

The polycrystal is a set of such grains, each with its own orientation and densities. A grain has an orientation but no position, shape or neighbors.

## Governing equations

### Stress update at frozen densities

With the densities fixed, the Kirchhoff stress $\boldsymbol\tau$ in the lattice frame is linear in the elastic strain. Cubic elasticity is diagonal in the five-vector basis, with entries $`c_{11}-c_{12}`$ twice and $`2c_{44}`$ three times. The resolved shear stress on a system is $`\tau_\alpha=\boldsymbol\tau\cdot\mathbf{P}_\alpha`$. Over a step $\Delta t$ the unknowns are the elastic strain increment $\Delta\boldsymbol{e}$ and the lattice rotation increment $\Delta\boldsymbol\omega$:

```math
\frac{1}{a}\,\frac{\Delta\boldsymbol{e}}{\Delta t}+\sum_\alpha\dot\gamma_\alpha(\tau_\alpha;h)\,\mathbf{P}_\alpha-\mathbf{R}_5^{\mathrm T}\mathbf{D}'=0
```

```math
\Delta\boldsymbol\omega-\Delta t\left[\mathbf{R}^{\mathrm T}\boldsymbol{w}-\sum_\alpha\dot\gamma_\alpha\mathbf{Q}_\alpha+\frac{1}{2a^2}\,\boldsymbol\Lambda(\boldsymbol{e})\,\frac{\Delta\boldsymbol{e}}{\Delta t}\right]=0
```

Here $\mathbf{D}'$ is the applied deviatoric deformation rate and $\boldsymbol{w}$ the applied spin, both in the sample frame; $\mathbf{R}$ is the rotation of the updated lattice and $`\mathbf{R}_5`$ its action on five-vectors; $a$ is the cube root of the volume ratio; and $\boldsymbol\Lambda(\boldsymbol{e})$ gives the axial vector of the commutator of the elastic strain with its rate. The first equation says that the elastic and plastic strain rates add up to the applied one; the second that the lattice spin is the applied spin less the plastic spin. The pressure comes from an equation of state and does not enter the solve. These are eight equations in eight unknowns.

### The polycrystal

Under the Taylor assumption every grain takes the applied $\mathbf{D}'$ and $\boldsymbol{w}$. There is no equilibrium solve between grains, and the polycrystal stress is the weighted mean of the grains' stresses. The texture evolves because each lattice rotates by its own $\Delta\boldsymbol\omega$.

### Kocks–Mecking hardening

One density $\rho$ per grain, driven by the total slip rate $`\dot\gamma=\sum_\alpha\lvert\dot\gamma_\alpha\rvert`$:

```math
\frac{d\rho}{dt}=k_1\sqrt{\rho}\,\dot\gamma-k_2(\dot\gamma)\,\rho\,\dot\gamma,\qquad k_2=k_{20}\left(\frac{\dot\gamma_0}{\dot\gamma}\right)^{1/n}
```

The first term is storage, the second dynamic recovery; $`k_1`$, $`k_{20}`$, $`\dot\gamma_0`$ and $n$ are parameters. The strength of every system is $`g=g_0+s\sqrt{\rho}`$.

### Orowan hardening

On each system, Orowan's relation $`\dot\gamma_\alpha=\rho_M^\alpha b\,v_\alpha`$ defines a velocity $`v_\alpha`$, with $b$ the Burgers vector. The forest seen by system $\alpha$ is

```math
F_\alpha=\sum_\beta A_{\alpha\beta}\,\rho^\beta,\qquad A_{\alpha\beta}=\tfrac12\Big(\lvert\boldsymbol{m}_\alpha\cdot\boldsymbol{s}_\beta\rvert+\lvert\boldsymbol{m}_\alpha\cdot(\boldsymbol{m}_\beta\times\boldsymbol{s}_\beta)\rvert\Big)
```

with $`\rho^\beta=\rho_M^\beta+\rho_I^\beta`$ the total density. The kernel evolves the mobile and the total density:

```math
\frac{d\rho_M^\alpha}{dt}=c_{\mathrm{mult}}\sqrt{F_\alpha}\,\rho_M^\alpha v_\alpha-c_{\mathrm{trap}}\sqrt{F_\alpha}\,\rho_M^\alpha v_\alpha-c_{\mathrm{ann}}d_{\mathrm{ann}}\big(\rho_M^\alpha\big)^2v_\alpha
```

```math
\frac{d\rho^\alpha}{dt}=c_{\mathrm{mult}}\sqrt{F_\alpha}\,\rho_M^\alpha v_\alpha-c_{\mathrm{ann}}d_{\mathrm{ann}}\big(\rho_M^\alpha\big)^2v_\alpha
```

$`c_{\mathrm{mult}}`$, $`c_{\mathrm{trap}}`$, $`c_{\mathrm{ann}}`$ and $`d_{\mathrm{ann}}`$ are the multiplication, trapping and annihilation coefficients and the annihilation distance.

### Dislocation-density viscoplasticity in a crystal

This is the law of the [dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md) material point, with the driving stress resolved on slip systems. Its obstacle spacing, internal stresses $`\sigma_i`$ and $`\sigma_{sb}`$, glide law $`v_g(\sigma^*)`$, climb and subgrain-boundary quantities, the nine transitions among the three populations and the rate of the subgrain radius are shared through the class vocabulary (`material_models/classes/mechanical_properties/vocabulary/dislocation_density_kinetics.py`); their equations are on the [theory page of that model](Theory-Dislocation-Density-Viscoplasticity.md). What is new in the crystal is the driving stress:

```math
\begin{gathered}
\sigma^*_\alpha=M\,\big\lvert\tau_\alpha-\mathbf{X}:\mathbf{P}_\alpha\big\rvert-\sigma_i-\sigma_{sb}-\sigma_o, \\
\dot\gamma_\alpha=\mathrm{sign}\big(\tau_\alpha-\mathbf{X}:\mathbf{P}_\alpha\big)\,\varphi\,\rho_m b\,v_g(\sigma^*_\alpha)
\end{gathered}
```

$M$ is a Taylor factor (a uniaxial stress $\sigma$ resolves to $\tau=\sigma/M$), $`\sigma_o`$ the lattice friction stress of the uniaxial model, and $\varphi$ the fraction of the grain's mobile density that glides on one system. The populations are per grain. The equivalent plastic strain rate and the mean glide velocity that drive the density transitions are

```math
\dot p=\sqrt{\tfrac23\,\mathbf{D}^{\mathrm p}:\mathbf{D}^{\mathrm p}},\qquad \mathbf{D}^{\mathrm p}=\sum_\alpha\dot\gamma_\alpha\mathbf{P}_\alpha,\qquad v_g=\frac{\dot p}{\rho_m b}
```

and the backstress follows the plastic deformation rate,

```math
\dot{\mathbf{X}}=\tfrac23C_X\mathbf{D}^{\mathrm p}-\frac{C_X}{X_{\mathrm{sat}}}\,\mathbf{X}\,\dot p-r_X\mathbf{X}
```

with $`C_X`$, $`X_{\mathrm{sat}}`$ and $`r_X`$ the hardening modulus, saturation and recovery rate of the backstress. In a uniaxial test $`\mathbf{D}^{\mathrm p}=\dot\varepsilon_{vp}\mathbf{N}`$ and $\mathbf{X}=\tfrac23X\mathbf{N}$ with $\mathbf{N}=\mathrm{diag}(-\tfrac12,-\tfrac12,1)$, and the equations reduce to the uniaxial model's.

## Rate laws, constitutive laws and parameters

### The slip-rate law (Kocks–Mecking and Orowan)

Glide is thermally activated over obstacles, balanced by the reverse jump, and in series with drag:

```math
\dot\gamma=\mathrm{sign}(\tau)\left[\frac{1}{\dot\gamma_w}+\frac{1}{\dot\gamma_r}\right]^{-1},\qquad \dot\gamma_r=\dot\gamma_{r0}\left[1-\exp\!\left(-\frac{\lvert\tau\rvert-g_a}{w}\right)\right]
```

```math
\begin{gathered}
\dot\gamma_w=\dot\gamma_{w0}\Big\{\exp\!\big[-c\,(1-t^{p})^{q}\big]-\exp\!\big[-c\,(1-t_-^{p})^{q}\big]\Big\}+10\,\dot\gamma_{w0}\,t^{1/m}, \\
t=\frac{\lvert\tau\rvert-g_a}{g}
\end{gathered}
```

with $`c=c_1\mu/T`$, $`t_-`$ the same ratio for the reversed stress, $`g_a`$ an athermal threshold, $g$ the strength set by the dislocation density, $p$ and $q$ the obstacle-profile exponents, and $w$ the width of the drag term. The power-law term, with $`1/m=2c_1\mu pq/T_{\mathrm{ref}}`$, takes over at high stress where the activation term is pegged; drag limits the rate at still higher stress.

### The hardening laws as networks

The dislocation densities are the populations of a declared network ([Rate laws](Rate-Laws.md), "Modifiers as catalytic states" and "Held inputs").

| Law | Transition | Kind | Flux |
|---|---|---|---|
| Kocks–Mecking | `storage` | inflow, reads $\rho$ as a modifier | $`k_1\sqrt{\rho}\,\dot\gamma`$ |
| Kocks–Mecking | `dynamic_recovery` | outflow | $`k_2(\dot\gamma)\,\rho\,\dot\gamma`$ |
| Orowan, each system | `multiplication` | inflow, $\varnothing\to$ mobile | $`c_{\mathrm{mult}}\sqrt{F}\,\rho_M v`$ |
| Orowan, each system | `trapping` | conversion, mobile $\to$ immobile | $`c_{\mathrm{trap}}\sqrt{F}\,\rho_M v`$ |
| Orowan, each system | `annihilation` | interaction, mobile + mobile $\to\varnothing$ | $`\tfrac12c_{\mathrm{ann}}d_{\mathrm{ann}}\rho_M^2v`$ |
| dislocation density | the nine transitions of the uniaxial model | two inflows, two conversions, two interactions, three outflows | see [its theory page](Theory-Dislocation-Density-Viscoplasticity.md) |

The kernel's total density is not disjoint from the mobile one, so the Orowan network carries the immobile density $`\rho_I^\alpha=\rho^\alpha-\rho_M^\alpha`$; trapping is then a transfer with matched loss and gain. The factor $\tfrac12$ of annihilation is written in the declaration, since a reactant listed twice is consumed twice.

### Parameter sets

| File | Material | Units | Origin |
|---|---|---|---|
| `parameters/exacmech_test_material.json` | FCC crystal of the source's tests: $`c_{11}=3`$, $`c_{12}=1`$, $`c_{44}=1`$; Kocks–Mecking and Orowan coefficients; `solver_tolerance` $10^{-10}$ | Mbar, micrometers, microseconds, kelvin; the Kocks–Mecking density is normalized | ExaCMech `kernel_tests/setup_*.h`. Two Orowan values are rescaled as the source's setup does (`gam_ro` by $`1/\rho_{M,0}`$, `fD` by $`\sqrt{\rho_{M,0}}`$) |
| `parameters/eurofer97_dislocation_density.json` | EUROFER 97 at 550 °C, BCC | SI | the calibrated variant `subgrain_coarsening` of the uniaxial model's reference run (`cyclic_500_cycles/parameters_used.json`); isotropic elastic constants from its $E$ and $\nu$ |

The two factors new to the crystal law are $M=3.06$, the Taylor factor of a random cubic polycrystal, and $\varphi=0.17$, chosen so that sixteen grains reach the uniaxial model's stress at the end of the first ramp. The backstress parameters are the uniaxial calibration's and have not been recalibrated for a polycrystal.

## Numerical formulation

The update of a grain over one step has two parts, in this order.

1. **Hardening at held slip rates.** The densities advance over $\Delta t$ with the slip rates of the previous step held, by one backward-Euler step in the logarithm of each density:

```math
\ln h^{n+1}=\ln h^{n}+\Delta t\,\frac{\dot h(h^{n+1};\dot\gamma^{\,n})}{h^{n+1}}
```

For the Orowan law the held quantities are the velocities $`v_\alpha=\lvert\dot\gamma_\alpha\rvert/(\rho_M^\alpha b)`$ at the start of the step. For the dislocation-density law the held input is the mean glide velocity, $\dot p$ and $\mathbf{D}^{\mathrm p}$ of the last stress update; the densities and the radius are stepped in their logarithm, the backstress and the strain directly.

2. **Stress update.** The eight equations above are solved at the new densities. Their slip rates are held for the next step.

| Part | C++ kernel | Python executable specification |
|---|---|---|
| slip kinetics | `model/slip_kinetics/*.h` (`kocks_mecking_balanced_drag.h`, `orowan_dislocation_density.h`, `dislocation_density_viscoplasticity.h`) | `model/slip_kinetics.py` |
| hardening network and its step | the same headers | `model/network_declaration.py` (`HeldInput`, `logarithmic_implicit_step`), compiled by the engine's mean-field formulation |
| update of one crystal | `model/elastoviscoplastic_update/`: dogleg trust-region with an analytic Jacobian (SNLS, `model/nonlinear_solver_library/`) | `model/material_point_update.py` with `model/nonlinear_solve.py`: dogleg trust-region with a finite-difference Jacobian |
| Taylor polycrystal | `model/polycrystal_march.cxx`, all grains in one call | `model/polycrystal_aggregate.py`, a loop |

The stress update, `HeldInput` and the Taylor loop are model code, not engine code, by the promotion rule. The Python specification follows the JAX port that ships with ExaCMech, written in NumPy with the data conventions of the C++.

**Convergence of the stress solve.** With rate-insensitive slip the solution is very sensitive to the residual. Stopped at a residual of $10^{-12}$, the specification was $1.9\times10^{-7}$ from the kernel after 1000 steps of the Orowan polycrystal; the Python solver therefore continues past its tolerance while each step still halves the residual, and is then $1.3\times10^{-13}$ from the kernel. The kernel's tolerance is a material parameter, kept at the source's $10^{-10}$ because the locked references need it. In simple shear with the Orowan law the kernel at $10^{-10}$ is $1.0\times10^{-4}$ in stress from the converged solution, $5.4\times10^{-8}$ at $10^{-12}$; `PARAMETER_OVERRIDES={"solver_tolerance": 1e-12}` tightens a run.

**Uniaxial stress for the dislocation-density law.** The grains deform without volume change while a uniaxial test has free sides, so each step applies the deviatoric increment $\Delta\varepsilon-\Delta\sigma/(9K)$, with $K$ the bulk modulus, which reproduces uniaxial stress for an isotropic aggregate. The host interfaces check this independently by a Newton iteration on the returned tangent.

**Grain orientations.** The source's tests draw orientations with `std::normal_distribution` on `std::minstd_rand0`, whose algorithm each C++ library chooses; the expected values were made with the GNU library. The model draws them with the GNU algorithm written out (Marsaglia polar method; `model/gnu_library_normal_distribution.h`, `polycrystal_aggregate.gnu_library_normal_orientations`) in C++ and Python.

**Host interfaces.** The kernel is also a material of a finite-element code: one C interface over the kernel, in which an integration point is a Taylor polycrystal of any number of grains with any of the three laws, with an ABAQUS/Standard `UMAT` and a COMSOL External Material over it. Since release 0.5.0 they are in `interfaces/external/` (`c_abi/crystal_plasticity_material_point.h`, `abaqus/`, `comsol/`). See [External interfaces](External-Interfaces.md).

## Verification

Tests are in `validation/tests/continua/polycrystal_plasticity/`; the locked outputs of the frozen source are in `reference/` (`reference_manifest.json`, `stress_traces.npz`, `test_output/`), made by `scripts/lock_exacmech_reference.py`; ExaCMech's test sources are in `kernel_tests/`.

| Test file | What it checks | Largest difference |
|---|---|---|
| `test_exacmech_migration.py` | the 18 kernel test programs against the lock, every output line; no external library; license notices beside the code | identical on the locking platform |
| `test_kinetics_declaration.py` | every term declared once; the FCC forest matrix; slip rates and derivatives against the kernel; declared density rates of both networks against the kernel; one implicit step of each network | slip rates 0 (allowed $10^{-13}$); rates $10^{-13}$ of the terms; step $4\times10^{-11}$ |
| same file, `test_kocks_mecking_network_follows_its_exact_solution` | the Kocks–Mecking network through the engine's stiff integrator at three shear rates | $1.8\times10^{-10}$ |
| `test_material_point_update.py` | tensor conventions; GNU-library orientations; one step against the source's expected values; single crystal, 100 steps; Kocks–Mecking polycrystal (16 grains, 100 steps); Orowan polycrystal (16 grains, 1000 steps) | single crystal $2.6\times10^{-12}$ stress, $4.1\times10^{-10}$ density; polycrystals $3.9\times10^{-12}$ and $1.3\times10^{-13}$ |
| `test_dislocation_density_law.py` | the nine uniaxial transitions; density, radius, backstress and slip rates reduce to the uniaxial model; BCC slip systems; the first ramp and two cycles against the uniaxial model; C++ kernel against the specification, including through a reversal | reduction $10^{-12}$; kernel $2\times10^{-11}$ or better, $2\times10^{-12}$ through a reversal |
| `test_finite_element_interfaces.py` | host stress against the kernel's march; tangents against finite differences; the uniaxial-stress Newton test | $10^{-15}$; 0.5 % of the largest entry; 3 to 4 iterations per step |
| `test_simulation_driver.py` | the driver's parameter vectors; traceless deformation patterns; the kernel march against the locked polycrystal traces; kernel and specification beyond the source's tests; the Orowan simple-shear tolerance dependence | march $6.2\times10^{-15}$ (Kocks–Mecking) and $8.3\times10^{-15}$ (Orowan) |

The exact solution of the Kocks–Mecking network at constant shear rate follows from $u=\sqrt\rho$, $`\dot u=(k_1-k_2u)\dot\gamma/2`$:

```math
\sqrt{\rho(\gamma)}=\frac{k_1}{k_2}+\left(\sqrt{\rho_0}-\frac{k_1}{k_2}\right)\exp\!\left(-\frac{k_2\gamma}{2}\right)
```

The density saturates at $`(k_1/k_2)^2`$, which rises with the shear rate through $`k_2`$.

No quantity is conserved: dislocation line is created and destroyed. The declared stoichiometry is checked instead (trapping moves one unit from mobile to immobile; annihilation removes two mobile). Outside the locking platform, or with `GSD_REFERENCE_TOLERANT=1`, the ExaCMech comparison checks the verdicts and compares the printed histories to a tolerance. With Visual Studio the build links the static runtime; with the DLL runtime three tests differ from the lock in the last printed digit, about $10^{-13}$.

## Assumptions and limits

- **Taylor aggregate at a material point.** No spatially resolved polycrystal: no grain positions, shapes, neighbors, grain boundaries or intragranular fields.
- **Declared laws.** Kocks–Mecking and Orowan for FCC, and the dislocation-density law for BCC. The kernel's BCC and HCP cases and its multi-mechanism law are built and pass their C++ tests but have no Python specification.
- **Test-material units.** The Kocks–Mecking and Orowan parameters are the source's test material; only the dislocation-density law has a parameter set for a real material (EUROFER 97), with isotropic elastic constants.
- **The dislocation-density law is not recalibrated for a polycrystal.** Its loops are rounder than the uniaxial model's (43 MPa at zero strain) because the aggregate has a Bauschinger effect of its own; the uniaxial calibration assigned all of it to the backstress.
- **No stress-controlled loading**, so creep with the dislocation-density law is not available.
- **Solver tolerance.** At the source's $10^{-10}$ the Orowan law in simple shear is good to about four digits; at $10^{-13}$ the kernel's solve failed in one case tried, which was not investigated.
- **Host interfaces** have not been run inside ABAQUS or COMSOL. The COMSOL socket passes no rotation (geometrically linear analyses only), and the tangent returned to ABAQUS is not its Jaumann-rate tangent.
- **Not locked:** the source's 1,000-grain miniapp case.
- **Validity range:** not declared in the model card (phase 6).

## References

From `polycrystal_elastoviscoplastic_crystal_plasticity.bib`:

- N. R. Barton, R. A. Carson, S. R. Wopschall and others, *ExaCMech*, computer software, Lawrence Livermore National Laboratory (2018), https://github.com/LLNL/ExaCMech, doi:10.11578/dc.20190809.2.
- R. A. Carson, S. R. Wopschall, J. A. Bramwell, *ExaConstit*, computer software, Lawrence Livermore National Laboratory (2019), https://github.com/LLNL/ExaConstit, doi:10.11578/dc.20191024.2.
- N. R. Barton, J. V. Bernier, R. Becker, A. Arsenlis, R. Cavallo, J. Marian, M. Rhee, H.-S. Park, B. A. Remington, R. T. Olson, "A multiscale strength model for extreme loading conditions", *Journal of Applied Physics* 109 (2011) 073501, doi:10.1063/1.3553718.
- H. Mecking, U. F. Kocks, "Kinetics of flow and strain-hardening", *Acta Metallurgica* 29 (1981) 1865–1875, doi:10.1016/0001-6160(81)90112-7.
- U. F. Kocks, H. Mecking, "Physics and phenomenology of strain hardening: the FCC case", *Progress in Materials Science* 48 (2003) 171–273, doi:10.1016/s0079-6425(02)00003-8.
- D. Peirce, R. J. Asaro, A. Needleman, "Material rate dependence and localized deformation in crystalline solids", *Acta Metallurgica* 31 (1983) 1951–1976, doi:10.1016/0001-6160(83)90014-7.
- R. J. Asaro, "Micromechanics of crystals and polycrystals", in *Advances in Applied Mechanics*, Volume 23, Elsevier (1983) 1–115, doi:10.1016/s0065-2156(08)70242-4.
- F. Roters, P. Eisenlohr, L. Hantcherli, D. D. Tjahjanto, T. R. Bieler, D. Raabe, "Overview of constitutive laws, kinematics, homogenization and multiscale methods in crystal plasticity finite-element modeling: Theory, experiments, applications", *Acta Materialia* 58 (2010) 1152–1211, doi:10.1016/j.actamat.2009.10.058.
- G. I. Taylor, "Plastic strain in metals", *Journal of the Institute of Metals* 62 (1938) 307–324.
- N. M. Ghoniem, J. R. Matthews, R. J. Amodeo, "A dislocation model for creep in engineering materials", *Res Mechanica* 29 (1990) 197–219.
