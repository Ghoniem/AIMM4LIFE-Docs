# Constitutive integration

A constitutive update takes the state of a material point and a deformation increment, and returns the stress and the new state. This page describes the update of the crystal-plasticity model (`material_models/continua/polycrystal_plasticity/`): the implicit step of one elasto-viscoplastic crystal, its tangent, the Taylor average over grains, and the uniaxial-stress loading. The model is on [Crystal-Plasticity](Crystal-Plasticity.md); the ABAQUS and COMSOL wrappers are on [External-Interfaces](External-Interfaces.md).

The update exists twice. The C++ kernel (from LLNL's ExaCMech) is the production path. `model/material_point_update.py` is its Python specification.

## One step of one crystal

A step of length $\Delta t$ with applied deformation rate $\mathbf{D}$ and spin $\mathbf{W}$ has two parts.

### 1. The dislocation densities

The densities $h$ advance with the slip rates of the previous step, held over the step. The rates come from the declared network of the hardening law ([Declaring-a-Network](Declaring-a-Network.md)). The step is backward Euler in the logarithm of the densities:

```math
\ln h_{\text{new}} = \ln h_{\text{old}} + \Delta t\,\frac{\dot h(h_{\text{new}})}{h_{\text{new}}} .
```

This keeps the densities positive. For the dislocation-density law, the densities and the subgrain radius are stepped in their logarithm and the backstress and the accumulated strain directly. In the Python specification the system is solved by the dogleg solver to $10^{-12}$; the kernel uses its own routine, `updateH`.

### 2. The stress update at frozen densities

**Unknowns** (8): the increment $\Delta\boldsymbol\varepsilon$ of the deviatoric elastic strain of the lattice (5 components, in the lattice frame) and the rotation increment $\boldsymbol\omega$ of the lattice (3 components, an exponential map). They are scaled by $5\times10^{-4}$ and $0.01$ so that the solver's unknowns are of order one.

**Quantities derived from them.**

- The elastic strain $`\boldsymbol\varepsilon = \boldsymbol\varepsilon_{\text{old}} + \Delta\boldsymbol\varepsilon`$ and the lattice orientation $`q = q_{\text{old}}\,\exp(\boldsymbol\omega)`$.
- The Kirchhoff stress, from cubic elasticity (diagonal in the deviatoric 5-vector) and the equation of state.
- The resolved shear stress of system $\alpha$: $`\tau_\alpha = \boldsymbol\tau : \mathbf{P}_\alpha`$, with $`\mathbf{P}_\alpha`$ and $`\mathbf{Q}_\alpha`$ the symmetric and skew parts of $`\mathbf{s}_\alpha\otimes\mathbf{m}_\alpha`$.
- The slip rates $`\dot\gamma_\alpha(\tau_\alpha, h)`$ from the kinetics.

**Residual.** The elastic and plastic rates must add up to the applied rate, in the lattice frame:

```math
\mathbf{R}_\varepsilon = s\left[\frac{1}{a_V}\frac{\Delta\boldsymbol\varepsilon}{\Delta t} + \sum_\alpha \dot\gamma_\alpha\,\mathbf{P}_\alpha - \mathbf{D}'_{\text{lattice}}\right] = 0 ,
```

```math
\mathbf{R}_\omega = \frac{s}{\Delta t}\left[\boldsymbol\omega - \Delta t\left(\mathbf{W}_{\text{lattice}} - \sum_\alpha \dot\gamma_\alpha\,\mathbf{Q}_\alpha + \frac{1}{2 a_V^2}\,\mathbf{M}(\boldsymbol\varepsilon)\,\frac{\Delta\boldsymbol\varepsilon}{\Delta t}\right)\right] = 0 .
```

Here $`a_V`$ is the cube root of the relative volume, $`\mathbf{D}'_{\text{lattice}}`$ and $`\mathbf{W}_{\text{lattice}}`$ are the applied deviatoric rate and spin rotated into the lattice, $\mathbf{M}(\boldsymbol\varepsilon)$ is the commutator operator that gives the spin produced by a strain rate at finite elastic strain, and $s$ is a rate scale (the inverse of the applied rate, or of a reference slip rate when almost nothing is applied).

All quantities are evaluated at the end of the step: the update is fully implicit in the stress. It is explicit in the densities, which were advanced in part 1 with the old slip rates. The slip rates of the solution are held for the next step.

**Solution.** A dogleg trust-region method ([Nonlinear-and-Linear-Solvers](Nonlinear-and-Linear-Solvers.md)), from the starting point zero. The solver stays with the model (SNLS is vendored in `model/nonlinear_solver_library/`); the solver library's `nonlinear.material_point_update` is a bit-for-bit Python transcription of SNLS's hybrid dogleg, which, with `stable_householder=True` and substituted for the model's dogleg, reproduces the kernel's 100-step single-crystal curve to $10^{-9}$.

| | C++ kernel | Python specification |
|---|---|---|
| Solver | SNLS | `nonlinear_solve.trust_region_dogleg` |
| Jacobian | analytic | central differences |
| Tolerance | `solver_tolerance = 1e-10` (the source's value, in both parameter sets) | `1e-12`, then polished to round-off |

After the solve, the stress is rotated to the sample frame, and the energy, the effective shear rate and the flow strength are updated.

**Structure.** This is an operator split at a point: the stress update is the fast step and the density step is the slow one ([Operator-Splitting](Operator-Splitting.md)). Because the slip rates are held from the previous step, the coupling is first order in $\Delta t$.

## The tangent

A finite-element code needs $\partial\boldsymbol\sigma/\partial\boldsymbol\varepsilon$ to converge its own Newton iteration. The kernel returns an analytic tangent with each update, and the interfaces return the mean of the grains' tangents (`DDSDDE` in ABAQUS, `Jac` in COMSOL).

**Measured accuracy.** The returned tangent agrees with finite differences of the stress within 0.5 % of its largest entry. That is the accuracy of the kernel's analytic tangent, which is approximate.

**Consequence.** An inexact tangent changes the convergence rate of the host's iteration, not the converged solution. A uniaxial-stress test solved by Newton's method on the returned tangent converges in 3 to 4 iterations per step, with side stresses below $10^{-10}$ of the axial stress. The tangent is not the Jaumann-rate tangent that ABAQUS defines for finite strain.

These numbers come from a driver that calls the interfaces with the arguments each host passes. The interfaces have not been run inside ABAQUS or COMSOL.

## The Taylor average

A polycrystal is a set of grains, each a crystal with its own orientation and densities. Under the Taylor assumption every grain takes the same deformation rate and spin (Taylor 1938). There is no equilibrium solve between grains. The stress of the point is the weighted mean:

```math
\bar{\boldsymbol\sigma} = \sum_g w_g\,\boldsymbol\sigma_g, \qquad \sum_g w_g = 1 .
```

The grains are independent material points, so the cost is linear in their number. The kernel marches all grains in one call (`polycrystal_march.cxx`); the Python aggregate loops over them.

**Error.** The Taylor assumption satisfies compatibility and not equilibrium between grains; it is an upper bound on the stiffness of the aggregate. This is a modeling choice, not a discretization error.

The grain orientations of the tests are drawn by an algorithm written out in the code (`gnu_library_normal_distribution.h`), never by `std::normal_distribution`, which each C++ library implements differently.

## Uniaxial-stress loading

The march is driven by a deformation rate. A uniaxial test has free sides, so only the axial strain is known. `march_uniaxial_strain` (Python) and `polycrystal_march` (C++) follow a history of axial strain as a uniaxial-stress test would.

The grains are deformed without volume change, $`\mathbf{D} = (-\tfrac12, -\tfrac12, 1)\,\dot e`$. With free sides the volume changes elastically under the mean stress $\sigma/3$, so for an isotropic aggregate in small strain the axial strain is the deviatoric axial strain plus $\sigma/(9K)$. Each step applies the deviatoric increment

```math
\Delta e = \Delta\varepsilon - \frac{\Delta\sigma}{9K} ,
```

with $\sigma = \tfrac32$ of the mean axial deviator and $K$ the bulk modulus. The stress increment $\Delta\sigma$ depends on $\Delta e$, so it is a fixed point, $\Delta\sigma = \Phi(\Delta\sigma)$. Each step is taken from the same saved state three times:

1. with the guess $`g_0`$, the previous step's stress increment: $`g_1 = \Phi(g_0)`$;
2. with $`g_1`$: $`g_2 = \Phi(g_1)`$;
3. with the secant estimate of the fixed point,

```math
m = \frac{g_2 - g_1}{g_1 - g_0}, \qquad g^{*} = g_1 + \frac{g_2 - g_1}{1 - m} ,
```

   which is exact when the response over the step is linear. The third pass is taken only when $`\lvert m\rvert \lt  0.9`$.

Both engines use the same iteration, with the first guess carried from step to step.

**Accuracy, as documented.** Started from a different first guess, the result changes by about $3\times10^{-6}$ in stress. That is the accuracy of the loading. It is far below the differences between the polycrystal and the uniaxial model (peak stresses within 2.2 % over 500 cycles).

**Independent check.** The interface driver imposes free sides by a different method, Newton's method on the returned tangent. With the dislocation-density law it gives 377.4 MPa at 0.5 % strain for six grains, against the uniaxial model's 377.6 MPa.

## The kernel tolerance and Orowan simple shear

The parameter sets keep the source's solver tolerance, $10^{-10}$. The locked traces need it: physics and locked references do not change in a migration.

With the Orowan law in simple shear, that tolerance limits the kernel's own result:

| Kernel tolerance | Distance from the converged solution |
|---|---|
| $10^{-10}$ (the source's) | $10^{-4}$ |
| $10^{-12}$ | $5\times10^{-8}$ |
| $10^{-13}$ | the solve failed in one case tried (uniaxial compression); not investigated |

The reason is the same as for the polishing of the Python solver: with rate-insensitive slip the solution is very sensitive to the residual. The Python specification, iterated to round-off, is what shows it. `PARAMETER_OVERRIDES={"solver_tolerance": 1e-12}` tightens a run.

In every other case compared, the two engines agree far below this: $10^{-12}$ to $10^{-10}$ in stress.

## Measured agreement

| Comparison | Result |
|---|---|
| single-crystal curve, 100 steps, Python against the kernel | $3\times10^{-12}$ in stress, $4\times10^{-10}$ in density |
| Kocks–Mecking polycrystal, 16 grains, 100 steps | kernel march against the lock $6\times10^{-15}$; Python $4\times10^{-12}$ |
| Orowan polycrystal, 16 grains, 1,000 steps | kernel march $8\times10^{-15}$; Python $1.3\times10^{-13}$ |
| dislocation-density law, kernel against Python | $2\times10^{-11}$ or better; $2\times10^{-12}$ through a load reversal |
| one implicit density step against the kernel's `updateH` | $10^{-9}$ |
| interfaces against the kernel's own march | $10^{-15}$ |

## Files

In `material_models/continua/polycrystal_plasticity/model/`:

| File | Contents |
|---|---|
| `material_point_update.py` | `MaterialPoint.update(state, time_step, deformation_rate, spin, volume_ratios)`; the three hardening classes; `march` |
| `elastoviscoplastic_update/` | the kernel's update of one crystal |
| `network_declaration.py` | the declared networks; `implicit_step`, `logarithmic_implicit_step`; `HeldInput` |
| `nonlinear_solve.py`, `nonlinear_solver_library/` | the dogleg solvers (Python specification; vendored SNLS 0.4.2) |
| `polycrystal_aggregate.py`, `polycrystal_march.cxx` | `TaylorAggregate.march`, `march_uniaxial_strain(time_step, strain_increments, bulk_modulus, passes=3)`; the kernel's march |
| `interfaces/external/` (since 0.5.0) | the common C interface (`c_abi/`), the `UMAT` (`abaqus/`), the COMSOL External Material (`comsol/`), `interface_verification` (`host_verification/`) |

The engine of a run is `"compiled_kernel"` or `"python_specification"`. The kernels and their tests are built by `simulation_driver.build()` (or `model/application_paths.build()`) through the compiled-solver bridge; the vendored ExaCMech and SNLS need no third-party library ([Compiled-Kernels](Compiled-Kernels.md)). The model's tests take about 5 minutes.

## Tested by

In `validation/tests/continua/polycrystal_plasticity/`:

- `test_material_point_update.py`: one step, the single-crystal curve, the two polycrystals.
- `test_kinetics_declaration.py`: the declared rates and the implicit step against the kernel.
- `test_dislocation_density_law.py`: `test_kernel_equals_the_specification`, the reversal, the uniaxial cycles.
- `test_simulation_driver.py`: `test_orowan_simple_shear_is_limited_by_the_kernel_tolerance`.
- `validation/tests/solvers/deterministic/nonlinear/test_hybrid_dogleg_material_point_update.py`: the hybrid dogleg against the C++ header's own record.
- `test_finite_element_interfaces.py`: `test_tangents_agree_with_finite_differences`, `test_uniaxial_stress_test_by_newton_iteration`, `test_uniaxial_stress_test_gives_the_uniaxial_model`.

## Read more

- [Crystal-Plasticity](Crystal-Plasticity.md), [External-Interfaces](External-Interfaces.md), [Nonlinear-and-Linear-Solvers](Nonlinear-and-Linear-Solvers.md), [Polycrystal-Plasticity](Mechanical-Properties.md).
- `APPLICATION.md` in the model folder; `docs/development_plans/applications/MECHANICS_OF_MATERIALS_PLAN.md` §9.5 to §9.10; the guide `interfaces/external/host_verification/README.md`.
- N. R. Barton, R. A. Carson, S. R. Wopschall and others, *ExaCMech*, Lawrence Livermore National Laboratory (2018).
- G. I. Taylor, "Plastic strain in metals," *Journal of the Institute of Metals* 62 (1938) 307–324.
