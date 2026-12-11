# Reaction–diffusion theory

This page covers the spatial deterministic formulation (SP–DET): populations as fields, the conservation equation with diffusion, its weak form as the code discretizes it, and the separation of time scales that lets fast mobile fields be solved at quasi-steady state while slow states are advanced point by point. The notation is that of [The state-transition network](The-State-Transition-Network.md).

## Populations as fields

In the mean-field formulation a population is a number $`c_k(t)`$. In the spatial formulation it is a field $`c_k(\mathbf{x},t)`$ on a domain $V$. The specification writes the evolution as

```math
\frac{\partial c_k}{\partial t}=\nabla\cdot\left(\mathbf{D}_k\nabla c_k\right)+r_k(\mathbf{c},\mathbf{x},t)+g_k
```

| Symbol | Meaning |
|---|---|
| $`c_k(\mathbf{x},t)`$ | the field of state family $k$ |
| $`\mathbf{D}_k`$ | the diffusion tensor of field $k$ (a scalar diffusivity is $`D_k\mathbf{I}`$); zero for a family that does not move |
| $`r_k(\mathbf{c})`$ | the reaction rate: the right-hand side of the mean-field equations, $`(\mathbf{S}\mathbf{J})_k`$, evaluated pointwise |
| $`g_k`$ | a constant volumetric source |

This is a conservation equation. With the diffusive flux $`\mathbf{j}_k=-\mathbf{D}_k\nabla c_k`$ it reads $`\partial_tc_k+\nabla\cdot\mathbf{j}_k=r_k+g_k`$: the content of a region changes by what reacts inside it and by what crosses its surface. Transport adds a third way to change a declared total, beside inflow and outflow: flux through the boundary.

Under homogeneous conditions the gradient vanishes and the equation reduces to the well-mixed model $`dc_k/dt=r_k+g_k`$. This is one of the formulation-consistency limits the specification requires.

## The weak form

Multiply the equation by a test function $`N_a`$, integrate over $V$, and integrate the diffusion term by parts:

```math
\int_V N_a\frac{\partial c_k}{\partial t}\,dV=-\int_V\nabla N_a\cdot\mathbf{D}_k\nabla c_k\,dV+\int_V N_a\left(r_k(\mathbf{c})+g_k\right)dV+\oint_{\partial V}N_a\,\left(\mathbf{D}_k\nabla c_k\right)\cdot\mathbf{n}\,dA
```

Here $\mathbf{n}$ is the outward normal. The surface term is handled by the boundary conditions.

- **Fixed nodes (Dirichlet).** The values are imposed and no equation is written there. The boundary is fixed by default.
- **No fixed nodes.** The surface term is dropped, which is the natural condition of zero flux.

The fields are expanded in the shape functions of ten-node (quadratic) tetrahedra, $`c_k(\mathbf{x})=\sum_bN_b(\mathbf{x})\,c_{bk}`$, with the same functions as test functions.

## The steady equations the engine solves

The engine's reaction–diffusion system carries no time derivative. Its residual at node $a$ and field $k$ is

```math
F_{ak}(\mathbf{c})=s_k\left[-\int_V\nabla N_a\cdot\mathbf{D}_k\nabla c_k\,dV+\int_VN_a\left(r_k(\mathbf{c})+g_k\right)dV\right]=0
```

at every node that is not fixed.

| Symbol | Meaning |
|---|---|
| $`N_a`$ | the shape function of node $a$ |
| $`\mathbf{D}_k`$ | the diffusion tensor, constant in each region of the mesh |
| $r(\mathbf{c})$ | the reaction rate, evaluated at the quadrature points from the interpolated fields |
| $g$ | the constant volumetric source |
| $`s_k`$ | an optional positive scaling of the test function, constant per region |

With one region, $`s_k`$ rescales the equations without changing their solution. With several regions the scaled form is a Petrov–Galerkin method, and it must match the code being reproduced.

In matrix form, with the diffusion matrix $\mathbf{K}$ (positive semidefinite in each field, built once),

```math
\mathbf{F}(\mathbf{c})=-\mathbf{K}\,\mathbf{c}+\mathbf{R}(\mathbf{c})+\mathbf{G},\qquad\frac{\partial\mathbf{F}}{\partial\mathbf{c}}=-\mathbf{K}+\int_VN_aN_b\,\frac{\partial r_k}{\partial c_l}\,dV
```

where $\mathbf{R}$ and $\mathbf{G}$ are the reaction and source integrals. The unknowns are node-major: with $n$ fields, field $k$ of node $a$ is unknown $`a\,n+k`$.

**The reaction term** comes from one of two sources.

- From a declared network. The rates and the Jacobian are then those of MF–DET, evaluated at many points at once. Each field is one scalar state family.
- From a callable supplied by the material model, when its kernels depend on another field that varies in space.

**A discrete balance.** The shape functions sum to one. The residual summed over every node is therefore the integral of $r+g$ over the domain. At a steady state the rows of the free nodes vanish, so the rows of the fixed nodes carry the whole net production: the discrete outflow through the fixed nodes. The direct surface integral of $-\mathbf{D}\nabla c\cdot\mathbf{n}$ over the boundary faces is an independent measure, which converges to the same value as the mesh is refined.

## Fast mobile fields and slow states

Many networks have two groups of states separated by time scale. In the spatial cluster-dynamics models of zirconium (the zircaloy model, and the zirconium model it superseded in 1.0.56) they are the mobile point defects and small clusters, which diffuse, and the immobile loop populations, which do not.

Write the mobile block as $`\mathbf{c}_M`$ and the immobile block as $\mathbf{Q}$:

```math
\frac{\partial\mathbf{c}_M}{\partial t}=\frac{1}{\varepsilon}\,\mathcal{R}_M(\mathbf{c}_M;\mathbf{Q}),\qquad\frac{\partial\mathbf{Q}}{\partial t}=\mathbf{g}(\mathbf{Q};\mathbf{c}_M),\qquad\varepsilon=\frac{\tau_M}{\tau_Q}\ll1
```

| Symbol | Meaning |
|---|---|
| $`\mathcal{R}_M`$ | the reaction–diffusion operator of the mobile block, for a given immobile state |
| $\mathbf{g}$ | the rates of the immobile block, for a given mobile field |
| $`\tau_M`$ | the time on which the mobile species reach quasi-steady state |
| $`\tau_Q`$ | the time on which the immobile state evolves |

In the zirconium manuscript, $`\tau_M\sim(k^2D)^{-1}`$ is of order microseconds at 573 K, and the immobile families evolve on the dose scale, where 1 dpa is $10^{7}$ s at $10^{-7}$ dpa/s. The two are thirteen decades apart.

**The quasi-steady limit.** In the singular limit $\varepsilon\to0$ the first equation becomes an algebraic constraint,

```math
\mathcal{R}_M(\mathbf{c}_M^{\star};\mathbf{Q})=\mathbf{0}
```

The mobile field sits, at every instant, on the steady state determined by the immobile state currently held. The spatial code implements this limit exactly: its mobile solver carries no time derivative. It solves the steady problem itself, not a transient taken to large times.

**The immobile block has no spatial derivative.** An immobile state does not diffuse. The only thing that couples one point's immobile states to another's is the mobile field. With $`\mathbf{c}_M^{\star}(\mathbf{x})`$ held fixed, the immobile equations at different nodes are independent. This is a property of the equations, not an approximation.

## Operator splitting

The two blocks are advanced by a first-order (Lie–Trotter) split. Over one substep from $`t_0`$ to $`t_1`$:

1. **Fast step.** With $\mathbf{Q}$ fixed, solve $`\mathcal{R}_M(\mathbf{c}_M^{\star};\mathbf{Q})=\mathbf{0}`$ on the mesh. The problem is spatially coupled.
2. **Slow step.** At every node, integrate $`d\mathbf{Q}/dt=\mathbf{g}(\mathbf{Q};\mathbf{c}_M^{\star})`$ from $`t_0`$ to $`t_1`$ with the mobile values frozen. The problems are pointwise and decoupled.

The fast step may be refreshed only on every $n$-th substep, counted over the whole march.

**The splitting error.** Freezing $`\mathbf{c}_M^{\star}`$ over a substep ignores the drift of $\mathbf{Q}$ within it. The error is first order in the substep. The scheme is exact when the fast field does not depend on the slow state. The accuracy is controlled by how often the fast field is refreshed.

**A benchmark with a closed form.** A fast field $u$ relaxes to $`u^{\star}=a\,v`$, and the slow state obeys $`dv/dt=-b\,u`$. The quasi-steady system decays as

```math
v(t)=v_0\,e^{-ab\,t}
```

Lie splitting that refreshes $u^{\star}$ every substep $\tau$ gives

```math
v_n=v_0\left(1-ab\,\tau\right)^n
```

which is first order in $\tau$. The engine's march reproduces this recursion to round-off, and its error halves when the substep is halved.

**Why the split pays.** The coupled problem is stiff, large and long. After the split, the tightly coupled problem is only the fast solve, and the stiff problem is only the pointwise slow step, whose cost scales with the size of one point's system and not with the number of points. The zirconium manuscript gives the comparison for one implicit factorization: $7.4\times10^{9}$ operations split against $2.0\times10^{20}$ coupled.

## The zirconium model

This section describes the zirconium spatial model, retired in 1.0.56 (author decision, 2026-11-09; code and tests at the git tag `archive/spatially-resolved-cluster-dynamics`). It is superseded by [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md), whose march has the same split: four mobile fields solved to a steady state on quadratic tetrahedra by the C++ fast step of `solvers/deterministic/pde/anisotropic_reaction_diffusion/` (with `QuasiSteadyField` and `solvers/deterministic/pde/quadratic_tetrahedra/` as its executable specification), and the immobile state integrated at every node by the surrogate's integrator (`material_models/microstructure/spatially_resolved_cluster_dynamics/model/march/`).

| Part | Content |
|---|---|
| mobile fields | $`c_v`$, $`c_i`$, $`c_{2i}`$, $`c_{3i}`$: four fields on the mesh |
| immobile state | nine loop families with three moments each, at every node |
| boundary | every boundary node fixed at the zero-stress thermal equilibrium |
| fast step | the Newton solve of the steady equations (`QuasiSteadyField`, `solvers/deterministic/nonlinear/quasi_steady/`) |
| slow step | the compiled kernel of the uniform model, at every node, with the mobile values frozen |

The pointwise slow step is the uniform (MF–DET) zirconium model of `material_models/microstructure/mean_field_cluster_dynamics/zirconium/`: the spatial march (`spatial_march.py`) imported its immobile-population step and the solver arguments of its compiled kernel. The march itself is `OperatorSplitMarch` (`solvers/deterministic/operator_split/`). See [Zirconium spatial cluster dynamics](Zirconium-Spatial-Cluster-Dynamics.md).

The mobile operators reached SP–DET as a reaction callable and not as a declared network, because their loop-sink kernel varies in space through the immobile field. This is recorded as open in the framework paper.

## In the code

| Object | File |
|---|---|
| `ReactionDiffusionSystem` (`residual`, `jacobian`, `diffusion_matrix`, `boundary_reaction`, `surface_flux`), `ReactionDiffusionEquations` | `aimms/engine/formulation/reaction_diffusion_equations.py` |
| ten-node tetrahedra and their assembly | `solvers/deterministic/pde/quadratic_tetrahedra/` |
| the mesh, node order, quadrature rules and shape functions; the Gmsh reader | `geometry/mesh/`, `geometry/io/gmsh_msh.py` |
| `QuasiSteadyField` and the two-level preconditioner; `OperatorSplitMarch` | `solvers/deterministic/nonlinear/quasi_steady/`; `solvers/deterministic/operator_split/` |
| analytic references | `validation/benchmarks/steady_reaction_diffusion.py` |
| the C++ fast step | `solvers/deterministic/pde/anisotropic_reaction_diffusion/` |
| the zircaloy march | `material_models/microstructure/spatially_resolved_cluster_dynamics/model/march/` |
| the retired zirconium fast step and march (at the tag) | `quasi_steady_state_mobile_field.py`, `spatial_march.py` |

Usage: [Spatial formulation](Spatial-Formulation.md). Numerical methods: [Finite elements](Finite-Elements.md), [Nonlinear and linear solvers](Nonlinear-and-Linear-Solvers.md), [Operator splitting](Operator-Splitting.md).

## Tested by

In `validation/tests/test_reaction_diffusion_equations.py`:

| Test | What it checks |
|---|---|
| `test_quadratic_solution_is_reproduced_exactly` | a quadratic manufactured solution, which quadratic elements reproduce exactly |
| `test_slab_converges_at_third_order_and_measures_its_outflow` | the slab with a linear sink: the $\cosh$ profile and its boundary outflow |
| `test_jacobian_matches_finite_differences` | the Jacobian of the residual |
| `test_spatial_model_reduces_to_the_well_mixed_model` | SP–DET of a declared network against its MF–DET steady state |
| `test_lie_splitting_follows_its_recursion_and_is_first_order` | the fast–slow benchmark above |
| `test_fast_step_cadence_counts_substeps_over_the_whole_march` | the cadence of the fast step |

In `validation/tests/solvers/deterministic/pde/anisotropic_reaction_diffusion/test_python_specification_agreement.py`: the C++ fast step against `QuasiSteadyField` on a `ReactionDiffusionSystem` over a `QuadraticTetrahedralSpace`. In `validation/tests/microstructure/spatially_resolved_cluster_dynamics/`: `test_march_uniform_surrogate.py` (the march on a uniform state against the surrogate) and `test_march_specification.py` (the C++ march against `OperatorSplitMarch`).

Until 1.0.56, in `validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/` (deleted with the zirconium spatial model, kept at the tag): `test_boundary_outflow_equals_net_production` and `test_zirconium_operator_reduces_to_the_well_mixed_limit` in `test_spatial_march.py`, and `test_march_against_dislocluster.py`.

See also [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md).

## Read more

- The specification, Section 3 (the SP–DET row) and the DisloCluster section: `docs/ENNDS Architecture/GSD_Strategy_Architecture_and_Integration.tex`.
- The framework paper, the SP–DET paragraph of `concepts.tex` and the zirconium section of `field_applications.tex`.
- The zirconium manuscript, "Numerical Solution by Operator Splitting": `docs/Papers/spatial_cluster_dynamics/SC_manuscript/sections/operator_split.tex`, and "The mobile block" in `formulation.tex`.
- The model card of the zircaloy model: `material_models/microstructure/spatially_resolved_cluster_dynamics/APPLICATION.md`; that of the retired zirconium spatial model is at the tag: `APPLICATION.md`.
