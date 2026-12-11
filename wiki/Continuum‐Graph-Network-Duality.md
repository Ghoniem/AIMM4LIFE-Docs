Nasr M. Ghoniem

Digital Materials Solutions, Inc. (DMS)

November 2026

# Abstract

A single balance structure links continuum physics, finite-volume and finite-element discretization, transport on graphs, generalized cluster dynamics, and conservative neural message passing. Starting from stationary action and the Noether current, the continuum conservation laws of mass, momentum, and energy are assembled, by exact integration over control volumes, into evolution equations on graphs, where the incidence matrix plays the role of the negative divergence and its transpose the role of the gradient. The correspondence is developed in one reduced notation, one symbol per concept, and is made concrete by worked examples solved explicitly on both sides, including a step-by-step twin solution of transient heat conduction by separation of variables and by spectral decomposition of the graph Laplacian, with the finite element method shown to assemble exactly the same graph equations. Reactions extend the duality through the stoichiometric operator and its exact factorization $`\mathbf S=\mathbf Z\mathbf B_c`$ through the graph of complexes, which maps generalized cluster dynamics onto the same algebra and yields weighted invariants, stochastic extensions, and conservative neural updates. Variational symmetry, structural inventory conservation, thermodynamic consistency, and neural equivariance are related but distinct; a comparison dictionary identifies both the exact correspondences and the limits of the analogy.

**Central statement.** In a compatible state space,

```math
\boxed{\begin{gathered}
\frac{\mathrm{d}\mathbf q}{\mathrm{d}t}=\mathbf A\,\boldsymbol{\varphi}(\mathbf q,t)+\mathbf s, \\
\mathbf W\mathbf A=0\ \Longrightarrow\ \frac{\mathrm{d}}{\mathrm{d}t}(\mathbf W\mathbf q)=\mathbf W\mathbf s.
\end{gathered}}\qquad (1)
```

Here $`\mathbf q`$ contains stored amounts, $`\mathbf A`$ assembles transfers ($`\mathbf A=\mathbf B`$, the incidence matrix) or reactions ($`\mathbf A=\mathbf S`$, the stoichiometric matrix), and $`\boldsymbol{\varphi}`$ contains their rates. The physical interpretation of $`\mathbf q`$, the columns of $`\mathbf A`$, and the flux law must be declared; the same algebra alone does not make every graph a physical model.

# 1. Introduction

A conservation law can be written in two equivalent pictures. In the continuum picture, a density $`u(\boldsymbol x,t)`$ is stored in space and a flux density $`\boldsymbol{f}`$ transports it across surfaces; the tools are those of calculus. In the graph picture, amounts $`\mathbf q(t)`$ are stored at vertices and flows $`\boldsymbol{\varphi}(t)`$ transport them along edges; the tools are those of linear algebra. The entire correspondence is contained in the pair

```math
\boxed{\;\partial_t u+\nabla\cdot\boldsymbol{f}= s
\qquad\Longleftrightarrow\qquad
\dot{\mathbf{q}}= \mathbf B\,\boldsymbol{\varphi}+\mathbf s\;}\qquad (2)
```

where $`\mathbf B`$ is the signed incidence matrix of the network (Figure 1). The thesis of this manuscript is that one may look at the physical world in either way, and that the translation between the two is exact rather than metaphorical.

![Figure 01](../media/docs/wiki/images/continuum-network-duality/fig-01.png)

**Figure 1.** Two pictures of one physical world. Left: a density stored in space, transported by a flux across the boundary of every control volume. Right: amounts stored at vertices, transported by flows along oriented edges; the incidence matrix does the bookkeeping that the divergence theorem does on the left.

This manuscript has five objectives.

1.  To derive the correspondence exactly rather than by analogy: starting from stationary action, the Noether current, and the continuum balance laws of mass, momentum, and energy, integration over control volumes produces the graph evolution equation identically, before any approximation, with the incidence matrix acting as the negative divergence and its transpose as the gradient.

2.  To establish one reduced notation, one symbol per concept, in which both representations and the translation between them can be written without ambiguity.

3.  To demonstrate that solutions, not only equations, are dual, by solving the same problems twice with the standard methods of each side: separation of variables against spectral decomposition of the graph Laplacian, with the finite element method shown to assemble exactly the same graph equations.

4.  To extend the graph side beyond the reach of the continuum: stoichiometric reaction networks and generalized cluster dynamics, stochastic evolution, and neural message passing constrained to be conservative by construction.

5.  To argue for hybrid graph-continuum representations, in which each coordinate of a problem carries the description its physics demands, and to show that spatially resolved cluster dynamics is already such a hybrid, with direct extensions to coupled multiphysics problems.

The idea that physical field laws possess an exact discrete counterpart has a long history. Tonti classified physical theories by the association of their global variables with the elements of a cell complex and its dual, so that balance statements become topological identities \[1\]. Strang organized the equilibrium equations of networks, mechanics, and diffusion in the common incidence-weighted form $`\mathbf A^{\mathsf T}\mathbf C\,\mathbf A`$ \[2\]. Network thermodynamics modeled biophysical transport and reaction through circuit and bond-graph elements \[3\], a line continued by port-Hamiltonian system theory on graphs \[4\] and by the graph formulation of chemical reaction networks \[5\]. In numerical analysis the same structure appears as mimetic discretization, which constructs difference operators satisfying the discrete divergence theorem and integration by parts exactly \[6, 7\], as finite element exterior calculus \[8\], and as discrete calculus on general graphs \[9\]. The present manuscript connects this line to the master-equation structure of generalized cluster dynamics \[10\] and to conservative formulations of neural message passing \[11\].

Is the graph picture, then, only another language? Where the two descriptions overlap they are the same physics, but the overlap is not symmetric: every continuum balance law becomes a graph upon integration over control volumes, exactly, while most graphs never become continua. The graph is therefore the more general container, and its additional reach is concrete. The state space need not be physical space: cluster sizes, chemical species, and Markov states are vertices with no manifold behind them, and near a nucleation barrier, where clusters contain a few defects, the discreteness is the physics and the continuum limit fails. Reactions with multiplicities are hyperedges: no divergence of a spatial flux expresses $`2I_1\to I_2`$, yet the stoichiometric matrix handles it with the same left-nullspace algebra. Topology is a first-class variable: crack networks, grain-boundary networks, dislocation networks, and evolving contacts change connectivity by adding or removing edges, where a continuum requires moving boundaries and remeshing. Edges need not respect locality, as in view-factor radiation, long-range elastic interaction, and sink networks. Finally, the invariants are algebraic rather than analytic: $`\mathbf W\mathbf A=\boldsymbol 0`$ holds for any flow law, however nonlinear, irreversible, or stochastic, with no smoothness assumptions, so conservation is exact at any resolution and can be built into numerical schemes and learned models by construction.

The continuum, in turn, says more where it applies. Smoothness buys the analytic machinery: continuous symmetry groups and the Noether theorem, closed-form solutions, dispersion relations, and scaling laws, none of which follow from incidence alone. Constitutive theory, frame indifference, tensorial stress, and anisotropy are organized automatically by the geometry the continuum carries; on a graph the same information must be supplied by hand through the capacities and edge kernels, and a graph model can quietly proliferate parameters precisely because the structure demands so little. The balanced statement defended throughout is this: the two pictures are the same physics where both apply, the graph applies more broadly, and the continuum says more where it applies. This is also the argument for hybrid representations, developed in Section 5, which assign to each coordinate of a problem the description its physics deserves.

The reader will learn, in Section 2, how conservation splits into three distinct notions (variational, structural, and thermodynamic), how Noether currents arise from stationary action, how the continuum balance laws follow, and how their exact integration produces incidence assembly, the operator dictionary, and general transport networks. Section 3 teaches the duality of solutions on one complete problem: transient heat conduction is solved step by step by separation of variables and by spectral decomposition of the graph Laplacian, the finite element route is shown to assemble the same equations, and two further problems translate steady sources and unequal capacities. Section 4 extends the algebra beyond pairwise transport: stoichiometric incidence and the graph of complexes, weighted invariants and reservoirs, stochastic evolution, cluster dynamics in size space, conservative neural message passing, and a dictionary of exact correspondences and limits. Section 5 develops the hybrid graph-continuum representation, shows that spatially resolved cluster dynamics realizes it, and surveys coupled-physics applications. Section 7 concludes.

# 2. From continuum conservation laws to evolution on graphs

This section assembles the foundations: what conservation does and does not mean, where the continuum conservation laws come from, and why their exact integration over control volumes is already a graph.

## 2.1. Scope, notation, and three meanings of conservation

A conservation law describes a quantity that is unchanged in an isolated system. A balance law allows exchange with the exterior or conversion between resolved sectors. An evolution equation is more general: its state variables need not represent conserved quantities at all. In particular, a neural hidden feature is not automatically mass, momentum, or energy.

We distinguish three structures throughout:

1.  **Noether conservation:** a continuous symmetry of an action gives a current conserved along solutions of the associated variational equations.

2.  **Inventory conservation:** the transfer or reaction updates have a left nullspace. This is an algebraic statement that can hold even for irreversible, nonvariational kinetics.

3.  **Thermodynamic admissibility:** constitutive laws obey energy accounting and entropy production. Neither a nullspace nor a generic neural architecture establishes this by itself.

Latin spatial indices run from $`1`$ to $`d`$ and spacetime indices $`\mu`$ from $`0`$ to $`d`$, with $`x^0=t`$. Summation is understood over repeated indices. On a graph, $`N`$ denotes the number of vertices, $`E`$ the number of ordinary edges, and $`p`$ the number of transported channels per vertex.

The generalized cluster-dynamics manuscript \[10\] uses species vertices, reaction update columns $`\boldsymbol\nu_e`$, concentrations $`\mathbf c`$, and rates $`\mathbf J`$. We retain its $`\mathbf S`$ for stoichiometry. An ordinary incidence matrix and $`\mathbf S`$ coincide only for unit one-to-one transfers.

The following conventions are used throughout.

- Scalars are italic, column vectors are lowercase bold, and matrices are uppercase bold.

- Node space $`\mathbb R^N`$: amounts $`\mathbf q`$, intensities $`\mathbf x`$, sources $`\mathbf s`$, invariant weights $`\mathbf w`$. Edge space $`\mathbb R^E`$: flows $`\boldsymbol{\varphi}`$. Reaction space $`\mathbb R^R`$: event rates $`\mathbf J`$.

- The incidence matrix $`\mathbf B\in\mathbb R^{N\times E}`$ has entry $`-1`$ at the tail and $`+1`$ at the head of each edge. A positive flow $`\varphi_e`$ therefore carries content from tail to head. This single sign convention fixes every other sign in the article.

- Amounts and intensities are always distinguished through the capacity matrix: $`\mathbf q=\mathbf M\mathbf x`$ with $`\mathbf M=\mathrm{diag}(m_i)`$, $`m_i\gt 0`$ (cell volumes, heat capacities). Intensities equilibrate; amounts are conserved.

- For $`p`$ transported channels per node, $`\mathbf B`$ acts as $`\mathbf B\otimes\mathbf I_p`$; the examples below use $`p=1`$ so that the structure is not hidden by Kronecker products.

| Graph symbol                                               | Meaning                                                                                          | Continuum counterpart                                                             |
|:-----------------------------------------------------------|:-------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------|
| $`\mathbf q=\mathbf M\mathbf x`$                           | node amounts                                                                                     | $`\int_{V_i}u\,\mathrm{d}V`$                                                      |
| $`\mathbf x`$                                              | node intensities                                                                                 | density, temperature, concentration $`u`$                                         |
| $`\boldsymbol{\varphi}`$                                   | edge flows (amount per time)                                                                     | face-integrated flux $`\int_{A_e}\boldsymbol{f}\cdot\boldsymbol{n}\,\mathrm{d}A`$ |
| $`\mathbf s`$                                              | node sources                                                                                     | $`\int_{V_i}s\,\mathrm{d}V`$                                                      |
| $`\mathbf B`$                                              | incidence (tail $`-1`$, head $`+1`$)                                                             | $`-\nabla\cdot`$ (after assembly)                                                 |
| $`\mathbf B^{\mathsf T}`$                                  | edge differences                                                                                 | $`\nabla`$                                                                        |
| $`\mathbf K=\mathrm{diag}(k_e)`$                     | edge conductances, $`k_e\ge0`$                                                                   | $`D`$, $`\kappa`$ (with face geometry)                                            |
| $`\mathbf L=\mathbf B\mathbf K\mathbf B^{\mathsf T}`$      | graph Laplacian                                                                                  | $`-\nabla\cdot(D\nabla)`$ (with $`\mathbf M`$)                                    |
| $`\mathbf c,\ \mathbf J`$                                  | concentrations, reaction event rates                                                             | species fields, reaction rates                                                    |
| $`\mathbf S=[\boldsymbol{\nu}_1\cdots\boldsymbol{\nu}_R]`$ | stoichiometric matrix                                                                            | reaction source terms                                                             |
| $`\mathbf Z,\ \mathbf B_c`$                                | complex composition and incidence, $`\mathbf S=\mathbf Z\mathbf B_c`$                            | —                                                                                 |
| $`\mathbf w`$                                              | invariant weights, $`\mathbf w^{\mathsf T}\mathbf S=0`$ (transport: $`\mathbf w=\boldsymbol 1`$) | conserved functionals                                                             |

Table 1. The working symbol set and its continuum counterparts.

Throughout, $`\boldsymbol{\varphi}`$ denotes transport flows (on a cell complex, the face-integrated flux), $`\mathbf J`$ denotes reaction event rates, and the generic assembly operator $`\mathbf A`$ appears only in statements that hold verbatim for $`\mathbf B`$ (transport), $`\mathbf S`$ (reactions), or their combination $`[\,\mathbf B_x\otimes\mathbf I\ \ \mathbf I\otimes\mathbf S\,]`$; everywhere else the specific operator is written, so that each symbol has one meaning.

## 2.2. Stationary action and the Noether current

**Action and Euler–Lagrange equations.** Let $`\phi^a(x)`$ be fields and let the first-gradient Lagrangian density be $`\mathcal L(\phi^a,\partial_\mu\phi^a,x)`$. The action is

```math
\mathcal A[\phi]=\int_{t_0}^{t_1}\int_\Omega\mathcal L\,\mathrm{d}^d x\,\mathrm{d}t.\qquad (3)
```

The usual “least action” principle is more precisely *stationary action*: $`\delta\mathcal A=0`$ for admissible variations. The stationary point need not be a minimum. Define

```math
\pi_a^\mu=\frac{\partial\mathcal L}{\partial(\partial_\mu\phi^a)},
\qquad \mathscr E_a=\frac{\partial\mathcal L}{\partial\phi^a}-\partial_\mu\pi_a^\mu.\qquad (4)
```

Integration by parts gives

```math
\delta\mathcal A=\int\left[\mathscr E_a\delta\phi^a+
\partial_\mu(\pi_a^\mu\delta\phi^a)\right]\mathrm{d}^{d+1}x.\qquad (5)
```

With vanishing boundary variations, the bulk equations are

```math
\boxed{\mathscr E_a=0.}\qquad (6)
```

Boundary tractions and other natural conditions follow from the boundary term when variations there are not prescribed.

**Continuous symmetry and the off-shell identity.** Consider an infinitesimal transformation

```math
x'^\mu=x^\mu+\epsilon\xi^\mu,
\qquad \phi'^a(x')=\phi^a(x)+\epsilon\eta^a.\qquad (7)
```

Its fixed-coordinate field variation per unit parameter is

```math
Q^a=\eta^a-\xi^\nu\partial_\nu\phi^a.\qquad (8)
```

Suppose the action density changes only by a divergence,

```math
\delta_0\mathcal L+\partial_\mu(\mathcal L\xi^\mu)=\partial_\mu K^\mu,
\qquad \delta_0\phi^a=Q^a.\qquad (9)
```

Using $`\delta_0\mathcal L=\mathscr E_aQ^a+\partial_\mu(\pi_a^\mu Q^a)`$ yields the identity

```math
\mathscr E_aQ^a+\partial_\mu j^\mu=0,
\qquad j^\mu=\pi_a^\mu Q^a+\mathcal L\xi^\mu-K^\mu.\qquad (10)
```

On solutions of Eq. (6), Noether’s first theorem gives

```math
\begin{gathered}
\boxed{\partial_\mu j^\mu=0
\quad\Longleftrightarrow\quad \partial_t u+\nabla\cdot\boldsymbol{f}=0,} \\
u=j^0,\quad f_i=j^i.
\end{gathered}\qquad (11)
```

This derivation is for differentiable fields and a regular global continuous symmetry, up to a boundary divergence \[12\]. A charge is globally constant only if the integrated boundary flux vanishes.

**Translations, forcing, and the limits of the theorem.** For a translation, choosing the parameter sign so that $`Q^a=\partial_\nu\phi^a`$ gives the canonical current

```math
\begin{gathered}
T^\mu{}_{\nu}=\pi_a^\mu\partial_\nu\phi^a-\delta^\mu{}_{\nu}\mathcal L, \\
\partial_\mu T^\mu{}_{\nu}=-\mathscr E_a\partial_\nu\phi^a
-\left.\frac{\partial\mathcal L}{\partial x^\nu}\right|_{\mathrm{explicit}}.
\end{gathered}\qquad (12)
```

Time-translation symmetry gives energy; spatial translation gives momentum. Index/sign conventions and improvement terms must be handled before identifying a canonical tensor with physical Cauchy stress or momentum. Rotation symmetry gives angular momentum under the appropriate field transformation.

If applied nonconservative generalized force density $`f_a`$ gives $`\mathscr E_a=-f_a`$, the same identity gives $`\partial_\mu j^\mu=f_aQ^a`$ whenever the action part has that symmetry. Explicit time/space dependence supplies additional terms. Friction, viscosity, heat conduction, damage, and irradiation are therefore not obtained simply by assuming an invariant conservative action. One introduces dissipation, reservoirs, constitutive laws, or an enlarged system. Noether identifies charges in the variational sector; the broader physical model uses balance laws.

**Concrete field example: energy flux from an action.** For a scalar elastic field,

```math
\mathcal L=\tfrac12\rho_0\dot\phi^2-\tfrac12 a|\nabla\phi|^2-V(\phi),
\quad \rho_0,a\gt 0,\qquad (13)
```

the field equation is $`\rho_0\ddot\phi-a\Delta\phi+V'(\phi)=0`$. Multiply it by $`\dot\phi`$ and use the product rule:

```math
\partial_t\underbrace{\left(\tfrac12\rho_0\dot\phi^2+\tfrac12a|\nabla\phi|^2+V\right)}_{u_E}
+\nabla\cdot\underbrace{\left(-a\dot\phi\nabla\phi\right)}_{\boldsymbol{f}_E}=0.\qquad (14)
```

This is the time-translation Noether current. A force $`f`$ on the right of the field equation gives source $`f\dot\phi`$. Damping $`\gamma\dot\phi`$ on the left gives loss $`-\gamma\dot\phi^2`$ from this mechanical energy; the lost energy must enter heat if the enlarged system is isolated.

## 2.3. Continuum balance laws for mass, momentum, and energy

**General control-volume and material-volume forms.** For a fixed control volume $`V`$, stored density $`u`$, outward flux $`\boldsymbol{f}`$, and source density $`s`$,

```math
\frac{\mathrm{d}}{\mathrm{d}t}\int_Vu\,\mathrm{d}V
=-\int_{\partial V}\boldsymbol{f}\cdot\boldsymbol{n}\,\mathrm{d}A+\int_Vs\,\mathrm{d}V.\qquad (15)
```

The divergence theorem and localization give

```math
\boxed{\partial_tu+\nabla\cdot\boldsymbol{f}=s.}\qquad (16)
```

For a moving material volume with velocity $`\boldsymbol{v}`$, decompose $`\boldsymbol{f}=u\boldsymbol{v}+\boldsymbol{j}`$; the flux relative to that material boundary is $`\boldsymbol{j}`$. Thus

```math
\frac{\mathrm{d}}{\mathrm{d}t}\int_{V(t)}u\,\mathrm{d}V
=-\int_{\partial V(t)}\boldsymbol{j}\cdot\boldsymbol{n}\,\mathrm{d}A+\int_{V(t)}s\,\mathrm{d}V.\qquad (17)
```

Equivalently, $`D_tu+u\nabla\cdot\boldsymbol{v}+\nabla\cdot\boldsymbol{j}=s`$. The term $`u\nabla\cdot\boldsymbol{v}`$ cannot be dropped for a density per current volume.

**Mass: kinematics and species inventories.** For a closed, nonrelativistic, single-velocity material,

```math
\boxed{\partial_t\rho+\nabla\cdot(\rho\boldsymbol{v})=0.}\qquad (18)
```

A direct derivation uses the motion $`\boldsymbol{x}=\boldsymbol\chi(\boldsymbol{X},t)`$ with deformation determinant $`J_\chi`$. Conservation of the mass assigned to each material element means

```math
\rho(\boldsymbol\chi(\boldsymbol{X},t),t)J_\chi=\rho_0(\boldsymbol{X}),
\qquad \dot J_\chi=J_\chi\nabla\cdot\boldsymbol{v}.\qquad (19)
```

Differentiation gives $`D_t\rho+\rho\nabla\cdot\boldsymbol{v}=0`$. **Mass conservation is not a generic consequence of time-translation symmetry.** Here it is a material-identity/kinematic constraint. In suitable matter-field theories a global phase symmetry yields particle-number conservation, but invoking it requires that additional field structure.

Species densities obey $`\partial_t\rho_a+\nabla\cdot(\rho_a\boldsymbol{v}+\boldsymbol{j}_a)=\omega_a`$. In a mass-conserving mixture, $`\sum_a\boldsymbol{j}_a=0`$ in the barycentric frame and $`\sum_a\omega_a=0`$. Species can be created and destroyed by reaction while total mass is preserved. Open-system mass injection adds $`s_\rho`$ and requires consistent momentum/energy injection as well.

**Linear momentum: transport plus stress transmission.** Let $`\boldsymbol\sigma`$ be Cauchy stress, with traction $`\boldsymbol\sigma\boldsymbol{n}`$, and $`\boldsymbol{b}`$ body force per current volume. For a simple continuum,

```math
\frac{\mathrm{d}}{\mathrm{d}t}\int_{V(t)}\rho\boldsymbol{v}\,\mathrm{d}V
=\int_{\partial V(t)}\boldsymbol\sigma\boldsymbol{n}\,\mathrm{d}A+\int_{V(t)}\boldsymbol{b}\,\mathrm{d}V.\qquad (20)
```

Using Eq. (18),

```math
\boxed{
\partial_t(\rho\boldsymbol{v})+\nabla\cdot(\rho\boldsymbol{v}\otimes\boldsymbol{v}-\boldsymbol\sigma)=\boldsymbol{b}.}\qquad (21)
```

The divergence acts on the spatial/column index: $`[\nabla\cdot\boldsymbol F]_a=\partial_jF_{aj}`$. Without couple stresses, angular-momentum balance gives $`\boldsymbol\sigma=\boldsymbol\sigma^{\mathsf T}`$. External forces change the momentum of the resolved subsystem; total momentum conservation requires accounting for the interacting environment.

**Total energy and the role of dissipation.** Let $`e`$ be specific internal energy and $`E=e+\vert \boldsymbol{v}\vert ^2/2`$ specific total material energy. The first law is

```math
\frac{\mathrm{d}}{\mathrm{d}t}\int_{V(t)}\rho E\,\mathrm{d}V
=\int_{\partial V(t)}(\boldsymbol\sigma\boldsymbol{n})\cdot\boldsymbol{v}\,\mathrm{d}A
-\int_{\partial V(t)}\boldsymbol{q}_h\cdot\boldsymbol{n}\,\mathrm{d}A
+\int_{V(t)}(\boldsymbol{b}\cdot\boldsymbol{v}+r)\,\mathrm{d}V,\qquad (22)
```

where $`\boldsymbol{q}_h`$ is conductive heat flux and $`r`$ is a volumetric heating rate. Hence

```math
\boxed{
\partial_t(\rho E)+\nabla\cdot\left(\rho E\boldsymbol{v}-\boldsymbol\sigma^{\mathsf T}\boldsymbol{v}+\boldsymbol{q}_h\right)
=\boldsymbol{b}\cdot\boldsymbol{v}+r.}\qquad (23)
```

Subtracting kinetic-energy balance yields

```math
\rho D_te=\boldsymbol\sigma:\nabla\boldsymbol{v}-\nabla\cdot\boldsymbol{q}_h+r.\qquad (24)
```

Viscous or damage dissipation can convert mechanical energy into internal energy; it is not automatically a loss of *total* energy. Constitutive choices additionally satisfy an entropy inequality, for example

```math
\partial_t(\rho\eta)+\nabla\cdot(\rho\eta\boldsymbol{v}+\boldsymbol{q}_h/T)-r/T\ge0,\qquad (25)
```

under the usual local-equilibrium heat-supply assumptions. The first law and second law are distinct. Additional electromagnetic fields, chemical sectors, and external potential energy require matching stored energies and fluxes; they are not hidden inside Eq. (23) without definition.

**One vector equation.** Stack the $`m=d+2`$ conserved densities:

```math
\begin{gathered}
\mathbf U=\begin{bmatrix}\rho\\\rho\boldsymbol{v}\\\rho E\end{bmatrix},
\qquad
\mathbf F_j=\begin{bmatrix}
\rho v_j\\\rho\boldsymbol{v}\,v_j-\boldsymbol\sigma_{:j}\\
\rho E v_j-(\boldsymbol\sigma^{\mathsf T}\boldsymbol{v})_j+(q_h)_j
\end{bmatrix}, \\
\mathbf s_c=\begin{bmatrix}0\\\boldsymbol{b}\\\boldsymbol{b}\cdot\boldsymbol{v}+r\end{bmatrix}.
\end{gathered}\qquad (26)
```

Then

```math
\boxed{\partial_t\mathbf U+\sum_{j=1}^d\partial_j\mathbf F_j=\mathbf s_c,
\qquad \mathbf F=[\mathbf F_1\ \cdots\ \mathbf F_d]\in\mathbb R^{m\times d}.}\qquad (27)
```

In three dimensions this is five scalar balance equations. Their units differ by row; stacking is bookkeeping, not addition of mass to energy. With a mass source, replace the source vector by a physically specified injection vector: momentum and energy carried by injected mass must be included. Equations alone are not closed until stress, heat flux, energy, and other constitutive relations are supplied.

## 2.4. The exact bridge: finite volumes as incidence assembly

Partition space into fixed cells $`V_i`$. Define the extensive state and source

```math
\mathbf q_i=\int_{V_i}\mathbf U\,\mathrm{d}V,\qquad \mathbf s_i=\int_{V_i}\mathbf s_c\,\mathrm{d}V.\qquad (28)
```

Each internal face is an edge oriented from a tail cell to a head cell, with face normal $`\boldsymbol{n}_e`$ pointing in that direction. Define one shared integrated flux

```math
\boldsymbol{\varphi}_e=\int_{A_e}\mathbf F\boldsymbol{n}_e\,\mathrm{d}A\in\mathbb R^m.\qquad (29)
```

The face removes $`\boldsymbol{\varphi}_e`$ from the tail and adds it to the head. For

```math
B_{ie}=\begin{cases}-1&i=\mathrm{tail}(e),\\+1&i=\mathrm{head}(e),\\0&\text{otherwise},\end{cases}\qquad (30)
```

stacking by vertices gives

```math
\boxed{\dot{\mathbf q}=(\mathbf B\otimes\mathbf I_m)\boldsymbol{\varphi}+
(\mathbf B_\partial\otimes\mathbf I_m)\boldsymbol{\varphi}_\partial+\mathbf s.}\qquad (31)
```

An outward boundary flux has a negative entry in its resolved-cell row of $`\mathbf B_\partial`$. Internal columns sum to zero; boundary columns need not. Equation (31) is an exact integrated identity for exact face fluxes. The numerical approximation enters when one reconstructs fields or approximates $`\boldsymbol{\varphi}_e`$ \[13\].

For cell averages $`\mathbf x_i=\mathbf q_i/\vert V_i\vert `$ and $`\mathbf M=\mathrm{diag}(\vert V_i\vert )`$,

```math
(\mathbf M\otimes\mathbf I_m)\dot{\mathbf{x}}=(\mathbf B\otimes\mathbf I_m)\boldsymbol{\varphi}+\text{boundary and source terms}.\qquad (32)
```

Thus a compatible discrete divergence is

```math
\boxed{\mathrm{div}_h\boldsymbol{\varphi}=-(\mathbf M^{-1}\mathbf B\otimes\mathbf I_m)\boldsymbol{\varphi}.}\qquad (33)
```

The minus sign follows from the declared negative-tail, positive-head convention. Geometry enters face measures, normals, volumes, and constitutive fluxes; incidence alone contains no distances or areas.

![Figure 02](../media/docs/wiki/images/continuum-network-duality/fig-02.png)

**Figure 2.** The face-flux cancellation of continuum control volumes becomes the signed incidence assembly of a graph. One edge value is used at both endpoints.

**Moving meshes and orientation checks.** For a control volume whose boundary velocity is $`\boldsymbol{w}`$, Reynolds transport gives

```math
\frac{\mathrm{d}}{\mathrm{d}t}\int_{V_i(t)}\mathbf U\,\mathrm{d}V
=-\int_{\partial V_i(t)}(\mathbf F-\mathbf U\otimes\boldsymbol{w})\boldsymbol{n}\,\mathrm{d}A+
\int_{V_i(t)}\mathbf s_c\,\mathrm{d}V.\qquad (34)
```

Thus use the relative flux $`\mathbf F\boldsymbol{n}-\mathbf U(\boldsymbol{w}\cdot\boldsymbol{n})`$, update volumes consistently, and satisfy the geometric conservation law. Replacing a fixed-cell capacity by a moving one without these terms can create spurious content.

If an internal edge orientation is reversed, its incidence column and signed flux both reverse; their product is unchanged. Splitting a reversible reaction into forward/reverse channels similarly preserves the dynamics when stoichiometry and rates are assigned consistently. An orientation is a bookkeeping convention, not a constitutive assertion of reversibility.

## 2.5. The operator dictionary

The discrete gradient is carried by the transpose of the incidence matrix,

```math
(\mathbf B^{\mathsf T}\mathbf x)_e=x_{\mathrm{head}(e)}-x_{\mathrm{tail}(e)},\qquad (35)
```

and the discrete divergence is the boxed operator above. With these, the structural facts of vector calculus acquire exact graph twins. The divergence theorem becomes the column-sum identity: summing the divergence over all cells leaves $`-\boldsymbol 1^{\mathsf T}\mathbf B\boldsymbol{\varphi}=0`$ for interior edges, with boundary ports supplying the surface term. Integration by parts,

```math
\int_V u\,(\nabla\cdot\boldsymbol{f})\,\mathrm{d}V=-\int_V\nabla u\cdot\boldsymbol{f}\,\mathrm{d}V+\int_{\partial V}u\,\boldsymbol{f}\cdot\boldsymbol{n}\,\mathrm{d}A,\qquad (36)
```

becomes the transpose identity

```math
\sum_i m_i\,x_i\,(\mathrm{div}_h\boldsymbol{\varphi})_i=-\mathbf x^{\mathsf T}\mathbf B\boldsymbol{\varphi}=-(\mathbf B^{\mathsf T}\mathbf x)^{\mathsf T}\boldsymbol{\varphi},\qquad (37)
```

with no boundary term, since interior edges have both endpoints resolved. The constitutive closure translates as $`\boldsymbol{f}=-D\nabla u\ \leftrightarrow\ \boldsymbol{\varphi}=-\mathbf K\mathbf B^{\mathsf T}\mathbf x`$, and the two diffusion operators then correspond as $`-\nabla\cdot(D\nabla)\ \leftrightarrow\ \mathbf M^{-1}\mathbf B\mathbf K\mathbf B^{\mathsf T}`$, a correspondence developed in the next section. Geometry does not disappear: it lives in $`\mathbf M`$ (volumes) and $`\mathbf K`$ (face areas over distances times conductivity); the incidence matrix carries only topology and orientation.

## 2.6. General transport networks and constitutive closures

![Figure 03](../media/docs/wiki/images/continuum-network-duality/fig-03.png)

**Figure 3.** A general transport network. Vertices store amounts (tanks, thermal masses, compartments, populations); oriented edges carry flows evaluated once and applied with opposite signs at their endpoints. A source $`s_1`$ and a boundary port $`\varphi_\partial`$ are the only ways content enters or leaves, which is the entire content of Eq. (39).

**Balance on arbitrary vertices.** Vertices need not be spatial cells: they may be tanks, thermal masses, compartments, or abstract populations. Let $`\mathbf q_i\in\mathbb R^p`$ contain *amounts of the same $`p`$ channels* at each vertex. Pairwise transfers satisfy

```math
\begin{gathered}
\dot{\mathbf q}_i=\sum_eB_{ie}\boldsymbol{\varphi}_e(\mathbf q,t)+\mathbf s_i, \\
\boxed{\dot{\mathbf{q}}=(\mathbf B\otimes\mathbf I_p)\boldsymbol{\varphi}(\mathbf q,t)+\mathbf s.}
\end{gathered}\qquad (38)
```

Multiplying by $`\boldsymbol 1_N^{\mathsf T}\otimes\mathbf I_p`$ gives

```math
\frac{\mathrm{d}}{\mathrm{d}t}\sum_i\mathbf q_i=\sum_i\mathbf s_i,
\qquad \boldsymbol 1_N^{\mathsf T}\mathbf B=0.\qquad (39)
```

No assumption of linearity, detailed balance, locality of the kernel, or reversibility is needed for this cancellation. For each connected component there is a separate component-sum invariant absent external exchange. A one-way edge can conserve inventory while remaining irreversible.

**Amounts, densities, and capacities.** For a general storage law $`\mathbf q=\mathcal Q(\mathbf x)`$, the correct equation is

```math
\frac{\mathrm{d}}{\mathrm{d}t}\mathcal Q(\mathbf x)=\mathbf A\boldsymbol{\varphi}+\mathbf s,
\quad \mathcal Q_{,\mathbf x}\dot{\mathbf{x}}=\mathbf A\boldsymbol{\varphi}+\mathbf s\qquad (40)
```

when the storage map has no explicit time dependence. For fixed linear storage $`\mathbf q=(\mathbf M\otimes\mathbf I_p)\mathbf x`$, the conserved sum is $`\sum_i M_i\mathbf x_i`$, not generally $`\sum_i\mathbf x_i`$. Thermal storage uses the amount $`U_i(T_i)`$ with $`\mathrm{d}U_i/\mathrm{d}T_i=C_i(T_i)`$; temperature is not itself conserved. Time-dependent volumes or capacities require $`\mathrm{d}(\mathbf M\mathbf x)/\mathrm{d}t`$, including $`\dot{\mathbf{M}}\mathbf x`$.

**Gradient, graph Laplacian, and diffusion.** With the discrete gradient $`\mathbf B^{\mathsf T}\mathbf x`$ of the operator dictionary, a passive diffusive transfer is

```math
\begin{gathered}
\boldsymbol{\varphi}=-\mathbf K\mathbf B^{\mathsf T}\mathbf x,\quad \mathbf K=\mathrm{diag}(k_e), \\
k_e\ge0,
\qquad \mathbf M\dot{\mathbf{x}}=-\mathbf B\mathbf K\mathbf B^{\mathsf T}\mathbf x.
\end{gathered}\qquad (41)
```

The Laplacian $`\mathbf L=\mathbf B\mathbf K\mathbf B^{\mathsf T}`$ is positive semidefinite, $`\mathbf L\boldsymbol 1=0`$, and

```math
\frac{\mathrm{d}}{\mathrm{d}t}\left(\tfrac12\mathbf x^{\mathsf T}\mathbf M\mathbf x\right)
=-(\mathbf B^{\mathsf T}\mathbf x)^{\mathsf T}\mathbf K(\mathbf B^{\mathsf T}\mathbf x)\le0.\qquad (42)
```

The decaying quadratic is an equilibration functional, not automatically total physical energy. For heat exchange at fixed positive temperatures,

```math
\dot U_i=\sum_eB_{ie}\varphi_e,\quad \varphi_e=k_e(T_i-T_j)\quad(e:i\to j),\qquad (43)
```

the *total internal energy* $`\sum_iU_i`$ is constant, while entropy increases:

```math
\dot S_{\rm th}=\sum_{e:i\to j}k_e\frac{(T_i-T_j)^2}{T_iT_j}\ge0.\qquad (44)
```

This example separates conservation from dissipation explicitly.

**A general potential-driven closure.** If $`H(\mathbf q)`$ is a free-energy or storage potential, define node efforts $`\boldsymbol\mu=\nabla_{\mathbf q}H`$. Taking $`\boldsymbol{\varphi}=-\mathbf K\mathbf B^{\mathsf T}\boldsymbol\mu`$ gives

```math
\dot H=-(\mathbf B^{\mathsf T}\boldsymbol\mu)^{\mathsf T}\mathbf K(\mathbf B^{\mathsf T}\boldsymbol\mu)+\boldsymbol\mu^{\mathsf T}\mathbf s.\qquad (45)
```

This is a simple dissipative network structure related to port-Hamiltonian formulations \[4\]. A learned $`k_e\ge0`$ preserves this sign, whereas a freely learned signed transfer need not. Physical energy can also reside on edges; it must then be included in the state and energy accounting.

# 3. One problem, two worldviews: dual solutions of the same physics

This section solves the same physics twice, by the standard method of each picture, so that every stage of the two solutions can be compared term by term. The last two subsections then read that same assembly a third way, as message passing on a graph, first for the finite element method and then for the boundary element method.

## 3.1. Transient heat conduction, step by step

The claim of this article is best made on one complete calculation, carried out twice. The same physical object is described first as a continuum, where the state is a field and the tools are calculus, and then as a graph network, where the state is a vector on vertices and the tools are linear algebra. Each description is solved by its own standard method: separation of variables on the continuum side, spectral decomposition of the graph Laplacian on the network side. The two solutions pass through identical stages and arrive at the same answer. A closing passage then shows that the finite element method, the discretization most readers know best, assembles exactly these graph equations, so the network picture is not an exotic alternative; it is what every discretization has been computing all along.

**The physical problem.** A thin bar of length $`L`$ and cross section $`A`$, with thermal conductivity $`\kappa`$, volumetric heat capacity $`\rho c_p`$, and diffusivity $`a=\kappa/(\rho c_p)`$, is insulated everywhere, including both ends. Initially one end is warmer:

```math
T(x,0)=\bar T+\Delta T\cos\!\Big(\frac{\pi x}{L}\Big).\qquad (46)
```

The single cosine keeps every step explicit; general initial data only add a sum over modes at Step 5.

**Step 1: choose the state.**

<span class="smallcaps">Continuum.</span> The temperature field $`T(x,t)`$ on $`0\le x\le L`$. The stored quantity is heat, of density $`\rho c_pT`$ per unit volume; temperature is the intensity.

<span class="smallcaps">Graph.</span> Partition the bar into $`N`$ cells of width $`h=L/N`$ centered at $`x_i=(i-\tfrac12)h`$, one vertex per cell. The state is the vector $`\mathbf T(t)`$, and the stored heat at vertex $`i`$ is $`q_i=C\,T_i`$ with capacity $`C=\rho c_pAh`$. The initial vector samples Eq. (46): $`T_i(0)=\bar T+\Delta T\cos(\pi x_i/L)`$.

**Step 2: postulate how heat moves.**

<span class="smallcaps">Continuum.</span> The Fourier law for the flux density,

```math
f=-\kappa\,\partial_xT .
```

<span class="smallcaps">Graph.</span> The edge-flow law on each edge $`e:i\to i+1`$,

```math
\varphi_e=g\,(T_i-T_{i+1})=-g\,(\mathbf B^{\mathsf T}\mathbf T)_e,\qquad g=\frac{\kappa A}{h},
```

in compact form $`\boldsymbol{\varphi}=-g\,\mathbf B^{\mathsf T}\mathbf T`$.

**Step 3: impose conservation of energy.**

<span class="smallcaps">Continuum.</span> The local balance $`\rho c_p\,\partial_tT=-\partial_xf`$ gives

```math
\partial_tT=a\,\partial_{xx}T,\qquad \partial_xT=0\ \text{at}\ x=0,L,
```

with the insulated ends entering as Neumann boundary conditions.

<span class="smallcaps">Graph.</span> The vertex balance $`C\,\dot{\mathbf{T}}=\mathbf B\boldsymbol{\varphi}`$ gives

```math
\dot{\mathbf{T}}=-\frac{a}{h^2}\,\mathbf L_N\,\mathbf T,\qquad \mathbf L_N=\mathbf B\mathbf B^{\mathsf T},
```

and the insulation needs no statement: no edges exist beyond the end cells. The boundary condition has become topology.

For $`N=3`$ the operators are explicit,

```math
\begin{gathered}
\mathbf B=\begin{bmatrix}-1&0\\ 1&-1\\ 0&1\end{bmatrix}, \\
\mathbf L_3=\mathbf B\mathbf B^{\mathsf T}=\begin{bmatrix}1&-1&0\\-1&2&-1\\0&-1&1\end{bmatrix},
\end{gathered}\qquad (47)
```

and for general $`N`$, $`\mathbf B`$ is bidiagonal and $`\mathbf L_N`$ is the second-difference matrix with free ends.

![Figure 04](../media/docs/wiki/images/continuum-network-duality/fig-04.png)

**Figure 4.** One physical object, two representations. The shared face flux of neighboring control volumes becomes a single oriented edge flow; the cosine eigenfunctions of the bar become the Laplacian eigenvectors of the chain, sampled at the cell centers.

**Step 4: find the natural modes.**

<span class="smallcaps">Continuum.</span> Separation of variables, $`T=\bar T+X(x)\Gamma(t)`$, splits the equation,

```math
\frac{\dot\Gamma}{\Gamma}=a\,\frac{X''}{X}=-\omega,
```

leaving the Sturm-Liouville problem $`X''+(\omega/a)X=0`$ with $`X'(0)=X'(L)=0`$, whose solutions are

```math
X_n=\cos\frac{n\pi x}{L},\qquad
\omega_n=a\Big(\frac{n\pi}{L}\Big)^{\!2},
```

for $`n=0,1,2,\dots`$

<span class="smallcaps">Graph.</span> The exponential ansatz $`\mathbf T=\bar T\boldsymbol 1+\boldsymbol v\,e^{-\omega t}`$ leaves the symmetric eigenproblem

```math
\frac{a}{h^2}\,\mathbf L_N\,\boldsymbol v=\omega\,\boldsymbol v,
```

whose $`N`$ solutions are known in closed form,

```math
v_n(i)=\cos\frac{n\pi x_i}{L},\qquad
\omega^g_n=\frac{2a}{h^2}\Big(1-\cos\frac{n\pi}{N}\Big),
```

for $`n=0,\dots,N-1`$: the continuum modes, sampled at the cell centers. For $`N=3`$ the rates are $`(a/h^2)\{0,1,3\}`$ with modes $`(1,1,1)^{\mathsf T}`$, $`(1,0,-1)^{\mathsf T}`$, $`(1,-2,1)^{\mathsf T}`$.

![Figure 05](../media/docs/wiki/images/continuum-network-duality/fig-05.png)

**Figure 5.** Mode-level duality. The continuum eigenfunction $`\cos(\pi x/L)`$ sampled at the three cell centers (left) is exactly the first eigenvector of the chain Laplacian (right); the decay rates are the two sides of the discrete dispersion relation, Eq. (49).

**Step 5: project the initial state.**

<span class="smallcaps">Continuum.</span> Orthogonality of the eigenfunctions,

```math
\int_0^LX_mX_n\,\mathrm{d}x=\tfrac{L}{2}\,\delta_{mn}\quad(m,n\ge1),
```

gives the Fourier coefficients

```math
a_n=\tfrac2L\int_0^L[T(x,0)-\bar T]\,X_n\,\mathrm{d}x .
```

For Eq. (46), $`a_1=\Delta T`$ and all others vanish.

<span class="smallcaps">Graph.</span> Orthogonality of the eigenvectors, exact for the sampled cosines,

```math
\sum_{i=1}^Nv_m(i)\,v_n(i)=\tfrac{N}{2}\,\delta_{mn}\quad(m,n\ge1),
```

gives the coefficients

```math
c_n=\tfrac2N\sum\nolimits_i[T_i(0)-\bar T]\,v_n(i) .
```

Again $`c_1=\Delta T`$ and all others vanish. The integral has become a sum; nothing else changed.

**Step 6: superpose.** Both methods end by assembling their modes:

```math
\begin{gathered}
\boxed{\;T(x,t)=\bar T+\Delta T\cos\frac{\pi x}{L}\,e^{-\omega_1t}\;} \\
\boxed{\;T_i(t)=\bar T+\Delta T\cos\frac{\pi x_i}{L}\,e^{-\omega^g_1t}\;}
\end{gathered}\qquad (48)
```

with $`\omega_1=a\pi^2/L^2`$ and $`\omega^g_1=(2a/h^2)\big(1-\cos(\pi h/L)\big)`$.

**Step 7: compare.** The two answers agree in every structural respect. The spatial shape is identical: at every instant the graph solution is the continuum solution evaluated at the cell centers. The conserved quantity is identical and exact on both sides at every $`N`$: the mean temperature $`\bar T`$ (total heat $`\rho c_pAL\bar T`$) is constant, in the continuum because of the insulated boundary conditions and on the graph because $`\boldsymbol 1^{\mathsf T}\mathbf B=\boldsymbol0^{\mathsf T}`$; analysis on one side, algebra on the other. The only difference is the relaxation rate, and it is quantified by expanding $`\omega_1^g`$:

```math
\omega^g_1=\omega_1\left[1-\frac{1}{12}\Big(\frac{\pi h}{L}\Big)^{\!2}+O(h^4)\right].\qquad (49)
```

|                                    |  $`N=3`$  |  $`N=10`$  |  $`N=100`$   |     $`N\to\infty`$     |
|:-----------------------------------|:---------:|:----------:|:------------:|:----------------------:|
| $`\omega^g_1=2N^2(1-\cos(\pi/N))`$ | $`9.000`$ | $`9.789`$  |  $`9.8688`$  | $`\pi^2\approx9.8696`$ |
| relative error                     | $`8.8\%`$ | $`0.82\%`$ | $`0.0082\%`$ |         $`0`$          |

Table 2. Convergence of the graph relaxation rate to the continuum rate, in units of $`a/L^2`$.

Each tenfold refinement cuts the error a hundredfold, the signature of Eq. (49). The continuum answer is the limit of the graph answers, and the graph answer is the exact conservation bookkeeping of the continuum at finite resolution: nothing is conserved approximately.

## 3.2. The finite element route to the same graph

Readers who meet discretization through the finite element method have been assembling graphs without the name. Divide the bar into $`N_e`$ linear elements of length $`h=L/N_e`$ with nodes at $`x_j=(j-1)h`$. The Galerkin method with hat functions produces, for each element, the familiar matrices

```math
\begin{gathered}
\mathbf K^{(e)}=g\begin{bmatrix}1&-1\\-1&1\end{bmatrix}
=g\,\boldsymbol b_e\boldsymbol b_e^{\mathsf T}, \\
\boldsymbol b_e=\begin{bmatrix}-1\\ 1\end{bmatrix},
\qquad g=\frac{\kappa A}{h},
\end{gathered}\qquad (50)
```

and the key observation is the second equality: every element stiffness matrix is the outer product of that element’s incidence column. The element assembly loop therefore computes

```math
\mathbf K_{\rm stiff}=\sum_e g\,\boldsymbol b_e\boldsymbol b_e^{\mathsf T}=g\,\mathbf B\mathbf B^{\mathsf T},\qquad (51)
```

which is the weighted graph Laplacian of the mesh: nodes are vertices, elements are edges, and finite element assembly is incidence assembly. With the lumped (row-sum) mass matrix $`\mathbf M=\rho c_pA\,\mathrm{diag}(\tfrac h2,h,\dots,h,\tfrac h2)`$, the semi-discrete finite element equations

```math
\mathbf M\,\dot{\mathbf{T}}=-\mathbf K_{\rm stiff}\,\mathbf T\qquad (52)
```

are exactly the network equations $`\mathbf M\dot{\mathbf{T}}=\mathbf B\boldsymbol{\varphi}`$ with $`\boldsymbol{\varphi}=-g\mathbf B^{\mathsf T}\mathbf T`$, the half capacities at the two end nodes being the only bookkeeping difference from the cell-centered partition of Step 1 (the vertices now sit at mesh nodes rather than cell centers). The natural, do-nothing treatment of the insulated ends corresponds to the absence of boundary edges. Steps 4 to 6 then run verbatim as a generalized eigenproblem $`\mathbf K_{\rm stiff}\boldsymbol v=\omega\,\mathbf M\boldsymbol v`$: the eigenvectors are again the sampled cosines, $`v_n(j)=\cos(n\pi(j-1)/N_e)`$, and the relaxation rates are again $`\omega^g_n=(2a/h^2)(1-\cos(n\pi/N_e))`$, identical to the dispersion of the cell-centered graph. Replacing the lumped mass by the consistent one changes only the capacity matrix and flips the sign of the leading error: the lumped rate is $`\omega_1[1-(\pi h/L)^2/12+\dots]`$ and the consistent rate is $`\omega_1[1+(\pi h/L)^2/12+\dots]`$, bracketing the continuum value. Table 3 collects the translation.

| Finite element concept                                                                       | Graph meaning                                                                                                      |
|:---------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------|
| node                                                                                         | vertex                                                                                                             |
| element                                                                                      | edge                                                                                                               |
| element stiffness $`g\begin{bmatrix}1&-1\\-1&1\end{bmatrix}`$                                | edge outer product $`g\,\boldsymbol b_e\boldsymbol b_e^{\mathsf T}`$                                               |
| assembly loop                                                                                | incidence assembly $`\sum_eg_e\boldsymbol b_e\boldsymbol b_e^{\mathsf T}=\mathbf B\mathbf K\mathbf B^{\mathsf T}`$ |
| global stiffness matrix                                                                      | weighted graph Laplacian $`\mathbf L`$                                                                             |
| lumped mass matrix                                                                           | vertex capacity matrix $`\mathbf M`$                                                                               |
| natural (do-nothing) boundary condition                                                      | absence of boundary edges                                                                                          |
| generalized eigenproblem $`\mathbf K_{\rm stiff}\boldsymbol v=\omega\mathbf M\boldsymbol v`$ | graph mode problem                                                                                                 |
| zero row sums of the stiffness matrix                                                        | $`\boldsymbol 1^{\mathsf T}\mathbf B=\boldsymbol0^{\mathsf T}`$, conservation                                      |

Table 3. Finite element concepts and their graph meaning.

| Stage          | Continuum method                  | Graph method                                                         |
|:---------------|:----------------------------------|:---------------------------------------------------------------------|
| State          | field $`T(x,t)`$                  | vector $`\mathbf T(t)`$                                              |
| Flow law       | $`f=-\kappa\,\partial_xT`$        | $`\boldsymbol{\varphi}=-g\,\mathbf B^{\mathsf T}\mathbf T`$          |
| Balance        | $`\partial_tT=a\,\partial_{xx}T`$ | $`\dot{\mathbf{T}}=-(a/h^2)\,\mathbf L_N\mathbf T`$                  |
| Insulation     | Neumann conditions                | no boundary edges                                                    |
| Method         | separation of variables           | exponential ansatz                                                   |
| Eigenproblem   | Sturm-Liouville                   | symmetric matrix                                                     |
| Modes          | $`\cos(n\pi x/L)`$                | the same, sampled                                                    |
| Rates          | $`a(n\pi/L)^2`$                   | $`(2a/h^2)(1-\cos(n\pi/N))`$                                         |
| Projection     | orthogonality integral            | orthogonality sum                                                    |
| Solution       | Fourier series                    | eigenvector expansion                                                |
| Conserved mean | from boundary conditions          | from $`\boldsymbol 1^{\mathsf T}\mathbf B=\boldsymbol0^{\mathsf T}`$ |

Table 4. The two solution methods, stage by stage.

The stages of Table 4 are in one-to-one correspondence; the finite volume and finite element constructions are precisely the translation between the columns.

## 3.3. Steady transport with sources: the compatibility condition

**Graph side.** Inject $`\sigma`$ at node 1 and withdraw $`\sigma`$ at node 3 of the three-node chain of Eq. (47): $`\mathbf s=\sigma\,(1,0,-1)^{\mathsf T}`$. A steady state requires $`\mathbf B\boldsymbol{\varphi}+\mathbf s=\boldsymbol0`$, which is solvable because $`\boldsymbol 1^{\mathsf T}\mathbf s=0`$; this is the graph Fredholm condition, dual to the continuum requirement that net injection balance net outflow. Solving,

```math
\begin{gathered}
\boldsymbol{\varphi}=\begin{bmatrix}\sigma\\\sigma\end{bmatrix}, \\
\mathbf B^{\mathsf T}\mathbf x=-\mathbf K^{-1}\boldsymbol{\varphi}
\;\Longrightarrow\;
\mathbf x=x_3\boldsymbol 1+\frac{\sigma}{k}\begin{bmatrix}2\\1\\0\end{bmatrix}.
\end{gathered}\qquad (53)
```

The flow is uniform along the chain and the intensity profile is linear in node index, determined only up to an additive constant because $`\mathbf B^{\mathsf T}(\mathbf x+c\,\boldsymbol 1)=\mathbf B^{\mathsf T}\mathbf x`$; on a connected graph the null space of $`\mathbf B^{\mathsf T}`$ is exactly $`\mathrm{span}(\boldsymbol 1)`$.

**Continuum side.** The twin problem is the steady rod with end fluxes, $`-Du''=0`$ with flux $`\sigma`$ entering at $`x=0`$ and leaving at $`x=L`$:

```math
\begin{gathered}
f(x)=-Du'(x)=\sigma\quad\text{(constant)}, \\
u(x)=u(L)+\frac{\sigma}{D}\,(L-x),
\end{gathered}\qquad (54)
```

a constant flux and a linear potential, determined up to an additive constant, and solvable only because inflow equals outflow. Every feature matches term by term: constant $`\boldsymbol{\varphi}`$ against constant $`f`$, linear $`\mathbf x`$ against linear $`u`$, $`\mathrm{null}(\mathbf B^{\mathsf T})=\mathrm{span}(\boldsymbol 1)`$ against the undetermined constant of the Neumann problem, and $`\boldsymbol 1^{\mathsf T}\mathbf s=0`$ against $`\int_0^Ls\,\mathrm{d}x+f(0)-f(L)=0`$.

One feature appears only on the graph side: when the network contains cycles, the source-free stationary condition $`\mathbf B\boldsymbol{\varphi}=\boldsymbol0`$ does not force every edge flow to vanish, since a divergence-free circulating flow can persist under suitable constitutive laws; on a chain, as here, the steady flow is unique.

![Figure 06](../media/docs/wiki/images/continuum-network-duality/fig-06.png)

**Figure 6.** The dual steady states. Injection and withdrawal that balance ($`\boldsymbol 1^{\mathsf T}\mathbf s=0`$) drive a uniform flow through the chain and a linear intensity profile determined up to a constant, exactly as a balanced Neumann problem drives a constant flux and a linear potential.

## 3.4. Heat exchange with unequal capacities: what is actually conserved

**Continuum side.** For rigid heat conduction,

```math
\rho c_p\,\partial_t T=\nabla\cdot(\kappa\nabla T),\qquad (55)
```

the conserved functional under insulated boundaries is the internal energy $`\int_V\rho c_p T\,\mathrm{d}V`$, not $`\int_V T\,\mathrm{d}V`$: temperature is the intensity, energy is the amount.

**Graph side.** Two thermal masses with capacities $`C_1,C_2`$ exchange heat along one edge $`1\to2`$ with conductance $`k`$:

```math
\begin{gathered}
\mathbf M=\mathrm{diag}(C_1,C_2),\qquad
\mathbf B=\begin{bmatrix}-1\\ 1\end{bmatrix}, \\
\varphi=k\,(T_1-T_2),\qquad
\mathbf M\dot{\mathbf{T}}=\mathbf B\varphi .
\end{gathered}\qquad (56)
```

The amount vector is $`\mathbf q=\mathbf M\mathbf T`$ (internal energies) and the invariant is the capacity-weighted sum, with $`\mathbf w=(C_1,C_2)^{\mathsf T}`$ applied to $`\mathbf T`$, dual to $`\int\rho c_pT\,\mathrm{d}V`$. The temperature difference obeys a single relaxation equation, so the problem solves in closed form:

```math
\begin{gathered}
T_{1,2}(t)=T_\infty\pm\frac{C_{2,1}}{C_1+C_2}\,\Delta_0\,
e^{-k\left(\frac{1}{C_1}+\frac{1}{C_2}\right)t}, \\
T_\infty=\frac{C_1T_1(0)+C_2T_2(0)}{C_1+C_2},
\qquad \Delta_0=T_1(0)-T_2(0).
\end{gathered}\qquad (57)
```

As a numerical check, take $`C_1=2`$, $`C_2=1`$, $`T_1(0)=4`$, $`T_2(0)=1`$, $`k=1`$: $`T_\infty=3`$, the relaxation rate is $`3/2`$, and

```math
T_1(t)=3+e^{-3t/2},\qquad T_2(t)=3-2\,e^{-3t/2}.\qquad (58)
```

At $`t=0`$ this gives $`\dot T_1=-1.5`$ and $`\dot T_2=3`$; the unweighted sum $`T_1+T_2`$ grows at the initial rate $`1.5`$ while $`2T_1+T_2=9`$ is constant for all time. Energy is conserved and entropy is produced,

```math
\dot S=k\,\frac{(T_1-T_2)^2}{T_1T_2}\ge0 ,\qquad (59)
```

which separates the two statements cleanly: conservation is algebra (the incidence structure), dissipation is thermodynamics (the flow law).

![Figure 07](../media/docs/wiki/images/continuum-network-duality/fig-07.png)

**Figure 7.** Heat exchange between unequal capacities. The amount is energy $`C_iT_i`$, the intensity is temperature; the capacity-weighted sum is the exact invariant, dual to $`\int\rho c_pT\,\mathrm{d}V`$ under insulated boundaries.

## 3.5. The finite element method as a neural network on a graph

Equation (51) established that element assembly is incidence assembly. That identity admits a second reading, which is the subject of this subsection: an assembled finite element operator *is* a message-passing network whose connectivity is the mesh, whose edge weights are fixed by element geometry and by the constitutive law, and whose vertex update is the balance law itself. Nothing is approximated in this reading, and nothing is learned in it. Learning enters only when a kernel that could have been computed is replaced by a parameterized kernel of the same algebraic type, and the structure of Eq. (97) then decides which guarantees survive that replacement.

**The three declarations.** A graph statement becomes a physical statement only when three objects are declared: what a vertex stores, what an edge transfers, and what kernel generates the transfer.

- **Vertex.** A vertex is a carrier of state. For the finite element method the vertices are the mesh nodes. Vertex $`i`$ carries the nodal degrees of freedom together with static attributes that do not evolve,

```math
\boldsymbol{h}_i=\big(\,\underbrace{T_i\ \text{or}\ \boldsymbol{u}_i}_{\text{evolving state}}\ ;\ \underbrace{\boldsymbol{X}_i,\ m_i,\ M_i}_{\text{coordinates, material tag, capacity}}\,\big).\qquad (60)
```

- **Edge.** An edge is an oriented channel between two vertices, with incidence column $`\boldsymbol b_e=\boldsymbol{e}_j-\boldsymbol{e}_i`$ for $`e=(i\!\to\! j)`$. In a simplicial mesh the edges are the element edges, so two nodes are adjacent when they share at least one element. Edge $`e`$ carries static attributes $`\boldsymbol{a}_e`$ built from relative geometry and material data: length $`\ell_e`$, direction $`\boldsymbol{n}_e`$, the angles subtended in the adjoining elements, and the conductivity or moduli of those elements.

- **Kernel.** A kernel is the map that turns endpoint states and edge attributes into the quantity carried by the edge,

```math
\varphi_e=\mathcal M_\theta(\boldsymbol{h}_i,\boldsymbol{h}_j,\boldsymbol{a}_e),
\qquad
\frac{\mathrm{d}}{\mathrm{d}t}\boldsymbol{h}_i=\mathcal U\big(\boldsymbol{h}_i,\,[\mathbf B\boldsymbol{\varphi}]_i,\,s_i\big).\qquad (61)
```

  The pair $`(\mathcal M,\mathcal U)`$ is the network. The finite element method is the instance in which $`\mathcal M`$ is linear and antisymmetric in the endpoint states and $`\mathcal U`$ is multiplication by the inverse capacity, $`\mathcal U=\mathbf M^{-1}(\,\cdot\,)`$.

**Example 1: heat conduction, a scalar one-layer network.** Take a simplicial mesh in $`d`$ dimensions with linear shape functions $`N_a`$, whose gradients $`\boldsymbol g_a=\nabla N_a`$ are constant on each element of volume $`V_e`$. The element conductance matrix is

```math
K^{(e)}_{ab}=\kappa V_e\,\boldsymbol g_a\!\cdot\!\boldsymbol g_b ,
\qquad \sum_{a}\boldsymbol g_a=\boldsymbol 0 ,\qquad (62)
```

and the constraint on the right, which expresses that the shape functions reproduce a uniform field, forces every row of $`\mathbf K^{(e)}`$ to sum to zero. A symmetric matrix with vanishing row sums is a graph Laplacian on its own vertices, so it decomposes exactly over the element edges,

```math
\boxed{\begin{gathered}
\mathbf K^{(e)}=\sum_{a\lt b}g^{(e)}_{ab}\,\boldsymbol b_{ab}\boldsymbol b_{ab}^{\mathsf T}, \\
g^{(e)}_{ab}=-\kappa V_e\,\boldsymbol g_a\!\cdot\!\boldsymbol g_b ,
\qquad
\boldsymbol b_{ab}=\boldsymbol{e}_b-\boldsymbol{e}_a .
\end{gathered}}\qquad (63)
```

Equation (63) is the $`d`$-dimensional generalization of Eq. (50): the two-node bar was the case in which the element has a single edge. The edge conductances are purely geometric. For a triangle of unit thickness,

```math
g_{ab}=\tfrac12\,\kappa\cot\theta_{ab},\qquad (64)
```

with $`\theta_{ab}`$ the angle opposite edge $`ab`$, and for a tetrahedron

```math
g_{ab}=\tfrac16\,\kappa\,\ell_{cd}\cot\theta_{cd},\qquad (65)
```

with $`\ell_{cd}`$ the length of the opposite edge and $`\theta_{cd}`$ the dihedral angle along it. Assembly sums the contributions of all elements sharing an edge, $`g_{ij}=\sum_{e\ni ij}g^{(e)}_{ij}`$, and reproduces Eq. (51) in the general form $`\mathbf K_{\rm stiff}=\mathbf B\,\mathbf K\,\mathbf B^{\mathsf T}=\mathbf L`$ with $`\mathbf K=\mathrm{diag}(g_{ij})`$. The weights are nonnegative when the mesh is well centered; an obtuse angle produces a negative conductance, which is the graph image of a discretization that has lost the maximum principle.

Read as a network, the method is one message-passing layer:

```math
\underbrace{\varphi_e=g_e\,(T_i-T_j)=-g_e\,\boldsymbol b_e^{\mathsf T}\mathbf T}_{\text{message, one per edge}},
\qquad
\underbrace{\mathbf M\dot{\mathbf{T}}=\mathbf B\boldsymbol{\varphi}+\mathbf s}_{\text{aggregate and update}} .\qquad (66)
```

The message is antisymmetric by construction, since the single edge quantity $`\varphi_e`$ is added at one endpoint and subtracted at the other; this is the right panel of Figure 15, now recognized as the finite element assembly loop. A forward Euler step is one application of the layer, and a sequence of $`N`$ steps is a recurrent network of depth $`N`$ with shared weights. An implicit step is a fixed point of the same layer, and since each Krylov or Jacobi iteration used to reach that fixed point is one more sparse product with $`\mathbf L`$, the depth of the network is the iteration count of the solver. Figure 8 shows the element, its edge weights, and the aggregation at a vertex.

Learning enters at one place only. Replace the computed conductance by a parameterized nonnegative one,

```math
g_\theta(\boldsymbol{a}_e)=\mathrm{softplus}\!\big[\mathrm{MLP}_\theta(\boldsymbol{a}_e)\big]\ \ge 0 ,\qquad (67)
```

and the two structural properties of the finite element operator survive for every value of $`\theta`$. Conservation survives because it is a property of the assembly and not of the weights, $`\boldsymbol 1^{\mathsf T}\mathbf B=\boldsymbol 0^{\mathsf T}`$, so the stored energy changes only through $`\mathbf s`$. Dissipation survives because nonnegative weights make $`\mathbf L_\theta=\mathbf B\mathrm{diag}(g_\theta)\mathbf B^{\mathsf T}`$ positive semidefinite, whence

```math
\frac{\mathrm{d}}{\mathrm{d}t}\Big(\tfrac12\mathbf T^{\mathsf T}\mathbf M\mathbf T\Big)=-\,\mathbf T^{\mathsf T}\mathbf L_\theta\mathbf T\le 0\qquad (68)
```

for insulated boundaries. A trained network of this class cannot create or destroy energy and cannot drive heat up a temperature gradient, whatever the training data. A network that instead learns two independent directed messages per edge, the left panel of Figure 15, has neither guarantee.

![Figure 08](../media/docs/wiki/images/continuum-network-duality/fig-08.png)

**Figure 8.** The finite element method as a message-passing layer. Left: a linear triangle, whose conductance matrix is the sum of three edge outer products with purely geometric weights. Right: the assembly loop seen as aggregation, in which one message per incident edge is summed at the vertex and divided by the vertex capacity. The architecture is the mesh; the weights are the element geometry.

**Example 2: elasticity, and the limit of pairwise kernels.** In elasticity the vertex state is a vector, $`\boldsymbol{h}_i=\boldsymbol{u}_i\in\mathbb R^d`$, so the messages carry $`d`$ components and assembly acts through $`\mathbf B\otimes\mathbf I_d`$, exactly the structure of Eq. (97). Writing $`\boldsymbol\beta_a`$ for the strain-displacement block of node $`a`$, reserved from the symbol $`\mathbf B`$ which here denotes incidence, the element stiffness has $`d\times d`$ blocks

```math
\mathbf K^{(e)}_{ab}=V_e\,\boldsymbol\beta_a^{\mathsf T}\boldsymbol C\,\boldsymbol\beta_b
=V_e\big[\lambda\,\boldsymbol g_a\boldsymbol g_b^{\mathsf T}+\mu\,\boldsymbol g_b\boldsymbol g_a^{\mathsf T}+\mu\,(\boldsymbol g_a\!\cdot\!\boldsymbol g_b)\,\mathbf I\big]\qquad (69)
```

for an isotropic linear simplex. The condition $`\sum_a\boldsymbol g_a=\boldsymbol 0`$ again makes the block row sums vanish, which is the statement that rigid translations are in the null space of the element.

The decomposition that was exact for heat conduction is now exact only in part. For a symmetric element matrix with vanishing block row sums, the pairwise construction reproduces the symmetric part of each off-diagonal block, so that

```math
\boxed{\begin{gathered}
\mathbf K^{(e)}=\underbrace{\sum_{a\lt b}\boldsymbol b_{ab}\boldsymbol b_{ab}^{\mathsf T}\otimes\boldsymbol G_{ab}}_{\text{pairwise: one kernel per edge}}
\;+\;\underbrace{\boldsymbol R^{(e)}}_{\text{non-pairwise remainder}}, \\
\boldsymbol G_{ab}=-\tfrac12\big(\mathbf K^{(e)}_{ab}+{\mathbf K^{(e)}_{ab}}^{\mathsf T}\big),
\end{gathered}}\qquad (70)
```

where $`\boldsymbol R^{(e)}`$ is the symmetric matrix whose off-diagonal blocks are the antisymmetric parts $`\tfrac12(\mathbf K^{(e)}_{ab}-{\mathbf K^{(e)}_{ab}}^{\mathsf T})`$ and whose diagonal blocks vanish. From Eq. (69),

```math
\mathbf K^{(e)}_{ab}-{\mathbf K^{(e)}_{ab}}^{\mathsf T}=V_e(\lambda-\mu)\big(\boldsymbol g_a\boldsymbol g_b^{\mathsf T}-\boldsymbol g_b\boldsymbol g_a^{\mathsf T}\big),\qquad (71)
```

so the remainder vanishes if and only if $`\lambda=\mu`$, or in the degenerate case of collinear shape function gradients. The conclusion is worth stating as an architectural constraint rather than as an algebraic curiosity. A network whose messages depend only on the two endpoints of an edge, however elaborate the kernel, represents a central force lattice, and such a lattice satisfies the Cauchy relation $`\lambda=\mu`$, that is $`\nu=1/4`$ in three dimensions. Elastic anisotropy, and even isotropy at any other Poisson ratio, requires a kernel that sees more than a pair of nodes at once. The Kelvin lattice of Section 6 sits on the admissible side of this constraint by construction; a general elastic solid does not.

**The exact route: elements as a second class of vertices.** The remedy is to stop forcing the element into pairwise form and to give it a vertex of its own. Let the graph be bipartite, with node vertices carrying $`\boldsymbol{u}_i`$ and element vertices carrying the element state $`(\boldsymbol\varepsilon_e,\boldsymbol\sigma_e)`$ together with any internal variables. Finite element assembly is then exactly two rounds of message passing,

```math
\begin{aligned}
\text{gather (node to element):}\quad & \boldsymbol\varepsilon_e=\sum_{a\in e}\boldsymbol\beta_a\,\boldsymbol{u}_a , \qquad (72)\\
\text{element update:}\quad & \boldsymbol\sigma_e=\boldsymbol C\,\boldsymbol\varepsilon_e
\quad\text{or}\quad \boldsymbol\sigma_e=\mathcal C_\theta(\boldsymbol\varepsilon_e,\text{internal state}) , \qquad (73)\\
\text{scatter (element to node):}\quad & \boldsymbol{f}^{(e)}_a=-V_e\,\boldsymbol\beta_a^{\mathsf T}\boldsymbol\sigma_e , \qquad (74)\\
\text{vertex update:}\quad & M_i\ddot{\boldsymbol{u}}_i=\sum_{e\ni i}\boldsymbol{f}^{(e)}_i+\boldsymbol{s}_i . \qquad (75)
\end{aligned}
```

The gather and scatter kernels are adjoint, $`\boldsymbol\beta_a`$ and $`\boldsymbol\beta_a^{\mathsf T}`$, and that single fact carries the conservation. Because $`\sum_{a\in e}\boldsymbol\beta_a^{\mathsf T}\!=\!\boldsymbol 0`$, the resultant of the element forces vanishes,

```math
\sum_{a\in e}\boldsymbol{f}^{(e)}_a=-V_e\Big(\sum_{a\in e}\boldsymbol\beta_a^{\mathsf T}\Big)\boldsymbol\sigma_e=\boldsymbol 0 ,\qquad (76)
```

for *any* element state whatever, learned or computed, correct or wrong. Linear momentum is therefore conserved by the architecture, in the same way and for the same reason that Eq. (97) conserves amounts. The remaining structures must be imposed separately, and it is useful to be explicit about which is which: angular momentum requires $`\boldsymbol\sigma_e`$ to be symmetric, a constraint on the output representation of $`\mathcal C_\theta`$; elastic energy conservation requires $`\mathcal C_\theta`$ to be the gradient of a stored energy, $`\boldsymbol\sigma=\partial W_\theta/\partial\boldsymbol\varepsilon`$, rather than an arbitrary map; and dissipative response requires $`\boldsymbol\sigma_e\!:\!\dot{\boldsymbol\varepsilon}_e-\dot W_\theta\ge 0`$. Permutation equivariance of the gather over the nodes of an element, and rotational equivariance of $`\mathcal C_\theta`$, are again separate properties and imply none of the three. This is the same separation of variational symmetry, structural conservation, and thermodynamic admissibility that Section 3 has kept distinct throughout, now expressed in the architecture of a network. Figure 9 shows the bipartite construction.

Learned mesh-based simulators are built on exactly this bipartite structure, with the encoder and decoder playing the part of gather and scatter and the learned block sitting where the constitutive law sits \[14\]. Seen from the finite element side there is no mystery in why they generalize across meshes: the architecture is mesh-independent because incidence assembly is mesh-independent, and the only object that has to be learned is a local material response.

![Figure 09](../media/docs/wiki/images/continuum-network-duality/fig-09.png)

**Figure 9.** The element as a vertex of its own. Node states are gathered into an element strain by the shape function operator, the element applies the constitutive map, and the adjoint operator scatters nodal forces back. Because gather and scatter are adjoint, the resultant force of an element vanishes identically, so linear momentum is conserved whatever the constitutive block returns. Kernels that see only a pair of nodes cannot do this and are restricted to central force elasticity.

| Finite element object                                       | Network object               | Status     |
|:------------------------------------------------------------|:-----------------------------|:-----------|
| mesh node                                                   | vertex                       | exact      |
| element edge                                                | edge                         | exact      |
| element                                                     | factor vertex, or hyperedge  | exact      |
| nodal degree of freedom                                     | vertex feature               | exact      |
| edge conductance $`\tfrac12\kappa\cot\theta`$               | edge weight                  | exact      |
| shape function operator $`\boldsymbol\beta_a`$              | gather kernel                | exact      |
| its transpose $`\boldsymbol\beta_a^{\mathsf T}`$            | scatter kernel               | exact      |
| constitutive law $`\boldsymbol C`$ or $`\mathcal C_\theta`$ | element nonlinearity         | learnable  |
| assembly loop                                               | aggregation by $`\mathbf B`$ | exact      |
| inverse lumped mass                                         | vertex update                | exact      |
| one time step                                               | one layer                    | exact      |
| one solver iteration                                        | one layer, shared weights    | exact      |
| zero row sums                                               | conservation for all weights | structural |
| positive semidefiniteness                                   | dissipativity                | structural |

Table 5. Finite element objects and their network meaning.

## 3.6. The boundary element method as a neural network on a graph

The finite element graph is sparse and local because the differential operator is local: a node exchanges messages only with the nodes that share an element with it. The boundary element method replaces the differential operator by an integral operator built on the fundamental solution, and the graph changes accordingly. It loses the interior, keeps only the boundary, and becomes complete: every boundary vertex exchanges a message with every other. The method is still message passing, and the kernel is still computed rather than learned, but the topology and the nature of the kernel are both different, and the difference is instructive.

**The three declarations.**

- **Vertex.** A vertex is a boundary element, or equivalently a boundary node of the surface discretization. It carries a *pair* of states, of which the boundary conditions supply one and the solution supplies the other: $`(T_i,q_i)`$ for conduction, where $`q=-\kappa\,\partial T/\partial n`$ is the normal flux density, and $`(\boldsymbol{u}_i,\boldsymbol{t}_i)`$ for elasticity. The static attributes of the vertex are its centroid $`\boldsymbol{X}_i`$, its outward normal $`\boldsymbol{n}_i`$, and its area $`A_i`$.

- **Edge.** An edge is an ordered pair of boundary vertices, and the graph is complete and directed. The attribute of edge $`(i,j)`$ is relative geometry alone,

```math
\boldsymbol{a}_{ij}=\big(\boldsymbol{r}_{ij}=\boldsymbol{X}_j-\boldsymbol{X}_i,\ \boldsymbol{n}_i,\ \boldsymbol{n}_j,\ A_j\big),\qquad (77)
```

  which is the structural reason the method is translation invariant and rotation equivariant: no kernel refers to the origin or to the orientation of the frame.

- **Kernel.** The kernel is the fundamental solution integrated over the receiving element. For the potential problem

```math
\begin{gathered}
\mathcal G_{ij}=\int_{\Gamma_j}G(\boldsymbol{X}_i,\boldsymbol{y})\,\mathrm{d}\Gamma_y , \\
\mathcal H_{ij}=c_i\delta_{ij}+\int_{\Gamma_j}\frac{\partial G(\boldsymbol{X}_i,\boldsymbol{y})}{\partial n_y}\,\mathrm{d}\Gamma_y ,
\end{gathered}\qquad (78)
```

  with $`G=1/(4\pi r)`$ in three dimensions, $`G=-\ln r/(2\pi)`$ in two, and $`c_i=\tfrac12`$ on a smooth boundary. These are the weights of a dense graph, fixed by physics rather than fitted.

**Example 1: heat conduction on the boundary graph.** The discretized boundary integral equation is one dense message-passing layer followed by the imposition of boundary conditions,

```math
\boxed{
\sum_j \mathcal H_{ij}\,T_j=\sum_j \mathcal G_{ij}\,q_j ,}\qquad (79)
```

in which the message received by vertex $`i`$ from vertex $`j`$ is $`\mathcal H_{ij}T_j-\mathcal G_{ij}q_j`$, and the layer is applied not once but as a solve: the unknown half of each vertex pair is the fixed point of Eq. (79). Depth is again iteration count, since every matrix product in the iterative solution of Eq. (79) is one dense message-passing round.

Conservation appears here in a different place than in Section 3.5, and the difference is the most useful thing the graph reading reveals. There is no incidence matrix, because a message is an *influence* and not a flow: $`\mathcal H_{ij}\ne\mathcal H_{ji}`$, and no single quantity is added at one vertex and subtracted at another. What takes the place of $`\boldsymbol 1^{\mathsf T}\mathbf B=\boldsymbol 0^{\mathsf T}`$ is a null space property of the kernel. A uniform temperature with no flux is an exact solution, so

```math
\mathcal H\,\boldsymbol 1=\boldsymbol 0 ,\qquad (80)
```

which is the identity used in practice to evaluate the diagonal of $`\mathcal H`$ for bodies without an exterior boundary, and which here reads as the statement that the dense kernel annihilates the constant mode exactly as a graph Laplacian does. Global balance then follows as a solvability condition rather than as an identity: a source free body admits a solution only if

```math
\sum_j A_j q_j=0 ,\qquad (81)
```

which is the compatibility condition of Section 3.3 transplanted to the boundary graph. Transient conduction extends the graph in time rather than in space, since time domain kernels make vertex $`i`$ at step $`n`$ receive messages from all vertices at all earlier steps, a dense graph in history as well as in position; the dual reciprocity route instead reintroduces interior vertices and so returns to a hybrid graph of the kind discussed in Section 5.

**Example 2: elasticity, tensor messages and reciprocity.** For elasticity the states are vectors and the kernels are $`d\times d`$ matrices, so the messages are tensor valued. The discretized Somigliana identity is

```math
\boxed{
\sum_j \boldsymbol T_{ij}\,\boldsymbol{u}_j=\sum_j \boldsymbol U_{ij}\,\boldsymbol{t}_j ,}\qquad (82)
```

with the Kelvin displacement kernel and the traction kernel derived from it,

```math
\begin{gathered}
U_{ik}=\frac{1}{16\pi\mu(1-\nu)\,r}\Big[(3-4\nu)\,\delta_{ik}+\frac{r_ir_k}{r^2}\Big], \\
r=|\boldsymbol{r}| .
\end{gathered}\qquad (83)
```

Three properties of this kernel are worth naming in network terms, because each is a property that learned architectures normally have to be designed to possess \[15\].

- **Equivariance is exact.** Since Eq. (83) is built from $`\delta_{ik}`$ and $`r_ir_k`$ only, $`\boldsymbol U(\boldsymbol Q\boldsymbol{r})=\boldsymbol Q\,\boldsymbol U(\boldsymbol{r})\,\boldsymbol Q^{\mathsf T}`$ for every rotation $`\boldsymbol Q`$. Rotating the body rotates every message consistently, with no training and no data augmentation.

- **The graph is reciprocal.** The Betti reciprocal theorem is the statement that the single layer kernel is self adjoint, $`\boldsymbol U_{ij}=\boldsymbol U_{ji}^{\mathsf T}`$, so the dense graph carries a symmetry even though $`\boldsymbol T`$ is not symmetric. Reciprocity, not antisymmetry of flows, is the structural invariance of the boundary element graph.

- **Rigid modes are annihilated.** A uniform displacement produces no traction, hence $`\sum_j\boldsymbol T_{ij}=\boldsymbol 0`$, the vector analogue of Eq. (80) and again the practical route to the diagonal blocks. Zero resultant force and zero resultant moment on the boundary follow as solvability conditions.

Crack problems make the graph reading almost literal. In the displacement discontinuity formulation the vertices are crack segments, each carrying the displacement jump $`\Delta\boldsymbol{u}_i`$ across it, and the kernels are derivatives of Eq. (83) \[16\]. A crack network is then a graph whose vertices are segments and whose edges are the all pairs elastic influences between them, so that shielding and amplification between neighboring cracks are message passing on a dense geometric graph, and the stress intensity factor at each segment is a readout of that vertex.

![Figure 10](../media/docs/wiki/images/continuum-network-duality/fig-10.png)

**Figure 10.** The boundary element method as dense message passing. Every boundary vertex influences every other through the fundamental solution evaluated on their relative position, so the graph is complete and directed and the interior carries no vertices at all. The structural invariance is reciprocity of the single layer kernel and annihilation of the rigid modes, which replace the incidence assembly of the finite element graph.

**Cost, hierarchy, and the multilevel network.** A complete graph on $`N`$ boundary vertices carries $`N^2`$ messages, which is the same scaling obstacle met by dense attention over a long sequence, and it is resolved in the same way. The fast multipole and hierarchical matrix accelerations \[17, 18\] build a cluster tree over the boundary vertices and replace distant all pairs messages by a three stage path: a multipole expansion pools the vertex states of a cluster into a compact cluster state, a translation operator passes one message between well separated clusters, and a local expansion unpools the result back onto the vertices of the receiving cluster, with the near field retained exactly. In network language this is pooling, coarse level message passing, and unpooling on a multilevel graph, with the retained expansion order playing the part of the channel width and controlling the compression error. Figure 11 shows the construction.

![Figure 11](../media/docs/wiki/images/continuum-network-duality/fig-11.png)

**Figure 11.** Hierarchical acceleration as a multilevel graph network. Vertex states are pooled into cluster states by the multipole expansion, one message is exchanged between well separated clusters, and the result is unpooled onto the receiving vertices by the local expansion, the near field being kept exact. The expansion order sets the width of the coarse representation and therefore the compression error.

**Where learning may enter, and what it must preserve.** Three places in the boundary element graph are open to parameterized kernels, and the structural requirement is the same in all three. The near field integrations, which carry the singular behavior, may be corrected by a learned term; the far field kernel may be replaced by a surrogate $`\boldsymbol U_\theta(\boldsymbol{r})`$; and the preconditioner of the dense solve may be learned outright. In each case the conserved content survives provided the parameterization keeps annihilating the rigid modes, which is a linear constraint and can be imposed by construction rather than by penalty, through the projection

```math
\widehat{\boldsymbol T}^{\,\theta}_{ij}=\boldsymbol T^{\theta}_{ij}-\delta_{ij}\sum_k\boldsymbol T^{\theta}_{ik}
\qquad\Longrightarrow\qquad
\sum_j\widehat{\boldsymbol T}^{\,\theta}_{ij}=\boldsymbol 0 ,\qquad (84)
```

together with the symmetrization $`\boldsymbol U_\theta\!\to\!\tfrac12(\boldsymbol U_\theta+\boldsymbol U_\theta^{\mathsf T})`$ on the transposed pair, which restores reciprocity. Equation (84) is the boundary element counterpart of learning the edge flow instead of the vertex update in Eq. (97): in both cases the conserved structure is placed in the architecture, where no amount of training can remove it, and only the constitutive content is left to the parameters.

|                   | Finite element graph                                                                               | Boundary element graph                                            |
|:------------------|:---------------------------------------------------------------------------------------------------|:------------------------------------------------------------------|
| vertex            | mesh node                                                                                          | boundary element                                                  |
| vertex state      | one field value                                                                                    | a conjugate pair                                                  |
| edge set          | element edges, sparse                                                                              | all pairs, complete                                               |
| edge attribute    | local geometry, moduli                                                                             | relative position $`\boldsymbol{r}_{ij}`$                         |
| kernel            | $`\tfrac12\kappa\cot\theta`$, or $`\boldsymbol\beta_a^{\mathsf T}\boldsymbol C\boldsymbol\beta_b`$ | $`\mathcal G_{ij},\ \mathcal H_{ij}`$ from $`G`$                  |
| operator symmetry | symmetric, $`\mathbf B\mathbf K\mathbf B^{\mathsf T}`$                                             | reciprocal, $`\boldsymbol U_{ij}=\boldsymbol U_{ji}^{\mathsf T}`$ |
| conservation from | $`\boldsymbol 1^{\mathsf T}\mathbf B=\boldsymbol 0^{\mathsf T}`$                                   | $`\mathcal H\boldsymbol 1=\boldsymbol 0`$                         |
| balance statement | identity at every vertex                                                                           | solvability of the system                                         |
| depth             | time steps or iterations                                                                           | iterations of the dense solve                                     |
| cost per layer    | $`O(N)`$ messages                                                                                  | $`O(N^2)`$, or $`O(N\log N)`$ hierarchical                        |
| learnable block   | constitutive map $`\mathcal C_\theta`$                                                             | near field and surrogate kernel                                   |

Table 6. The two discretizations as networks on a graph.

Taken together, Sections 3.5 and 3.6 say that the choice of discretization is the choice of graph, and the choice of physics is the choice of kernel. The finite element method selects a sparse mesh graph with local kernels and conserves by incidence assembly; the boundary element method selects a complete boundary graph with kernels given by the fundamental solution and conserves by annihilation of the rigid modes. Both are message-passing networks before any network is trained, which is why a learned surrogate built on either graph inherits the conservation structure of the method it imitates, and why one built on a generic graph with generic messages does not.

# 4. Beyond pairwise transport: reactions, stochastic evolution, and learned fluxes

Beyond pairwise transfers the incidence matrix is no longer enough. This section develops the stoichiometric extension and its consequences, from generalized cluster dynamics to stochastic evolution and learned fluxes.

## 4.1. Stoichiometric incidence and the graph of complexes

**Species vertices need stoichiometric incidence.** For reaction $`e`$, let $`\boldsymbol\alpha_e,\boldsymbol\beta_e\in\mathbb Z_{\ge0}^{N_s}`$ be reactant and product multiplicities. Define

```math
\begin{gathered}
\boldsymbol\nu_e=\boldsymbol\beta_e-\boldsymbol\alpha_e,\qquad
\mathbf S=[\boldsymbol\nu_1\ \cdots\ \boldsymbol\nu_R], \\
\boxed{\dot{\mathbf{c}}=\mathbf S\mathbf J(\mathbf c,t)+\mathbf s_c.}
\end{gathered}\qquad (85)
```

Each $`J_e`$ is one event rate per volume and time. One evaluates it once and applies its entire update column. This is the graph-walker assembly in the generalized cluster-dynamics manuscript, Eqs. (5)–(16) \[10\]. General state-dependent kernels are permitted.

For $`X_i\to X_j`$, $`\boldsymbol\nu_e=-\boldsymbol e_i+\boldsymbol e_j`$ is an ordinary incidence column. For $`X_i+X_j\to X_k`$, it is $`-\boldsymbol e_i-\boldsymbol e_j+\boldsymbol e_k`$; for $`2X_i\to X_k`$, it is $`-2\boldsymbol e_i+\boldsymbol e_k`$. These columns do not sum to zero: number of clusters is not conserved by coalescence. Calling $`\mathbf S`$ a *stoichiometric incidence operator* is useful, but replacing it by an ordinary $`\{-1,0,1\}`$ pairwise incidence matrix loses multiplicities and conservation information.

**Factorization through the graph of complexes.** A *complex* is a reactant or product combination. List all distinct complexes as columns of $`\mathbf Z\in\mathbb Z_{\ge0}^{N_s\times N_c}`$. Let $`\mathbf B_c\in\mathbb Z^{N_c\times R}`$ be the ordinary incidence matrix of reactions between complexes. Then column by column,

```math
\boxed{\mathbf S=\mathbf Z\mathbf B_c,\qquad \dot{\mathbf{c}}=\mathbf Z\mathbf B_c\mathbf J+\mathbf s_c.}\qquad (86)
```

This identity is algebraic; it does not require detailed balance or mass action. It underlies graph formulations of reaction networks \[5\]. The complexes are not independent physical population variables: $`\mathbf B_c\mathbf J`$ is an assembly intermediate, and $`\mathbf Z`$ maps complex changes to species changes.

![Figure 12](../media/docs/wiki/images/continuum-network-duality/fig-12.png)

**Figure 12.** A binary species hyperedge becomes an ordinary edge between complexes, followed by a composition map. Here the species rows are $`X_i,X_j,X_k`$ with $`i\ne j`$.

## 4.2. Cluster coalescence conserves content, not cluster number

Consider $`2I_1\to I_2`$ and $`I_1+I_2\to I_3`$ with $`\mathbf c=(c_1,c_2,c_3)^{\mathsf T}`$:

```math
\mathbf S=\begin{bmatrix}-2&-1\\1&-1\\0&1\end{bmatrix},\quad
\mathbf J=\begin{bmatrix}J_1\\J_2\end{bmatrix},\quad
\dot{\mathbf{c}}=\begin{bmatrix}-2J_1-J_2\\J_1-J_2\\J_2\end{bmatrix}.\qquad (87)
```

The defect-content row $`\boldsymbol{w}^{\mathsf T}=(1,2,3)`$ satisfies $`\boldsymbol{w}^{\mathsf T}\mathbf S=0`$, but $`\boldsymbol 1^{\mathsf T}\mathbf S=(-1,-1)`$. Consequently,

```math
\begin{gathered}
\frac{\mathrm{d}}{\mathrm{d}t}(c_1+2c_2+3c_3)=0, \\
\frac{\mathrm{d}}{\mathrm{d}t}(c_1+c_2+c_3)=-J_1-J_2.
\end{gathered}\qquad (88)
```

A deterministic event-rate convention may take $`J_1=k_1c_1^2/2`$ and $`J_2=k_2c_1c_2`$; the factor $`1/2`$ is part of the declared identical-pair counting convention. An alternative coefficient can absorb it. Stoichiometry is unchanged. A graph that merely moves one cluster from $`I_1`$ to $`I_2`$ misses the second consumed monomer.

## 4.3. Invariants, reservoirs, and the limits of topology

![Figure 13](../media/docs/wiki/images/continuum-network-duality/fig-13.png)

**Figure 13.** Open and closed inventories. Boundary ports and sources are the only columns of the assembly that do not sum to zero; explicitly resolving the receiving reservoir restores the corresponding closed-system invariant.

**Weighted invariants and reservoirs.** For an inventory matrix $`\mathbf W`$ whose rows are physical weights,

```math
\boxed{\mathbf W\mathbf S_{\rm int}=0
\quad\Longrightarrow\quad
\frac{\mathrm{d}}{\mathrm{d}t}(\mathbf W\mathbf c)=\mathbf W\mathbf s_{\rm ext}.}\qquad (89)
```

For a fixed physical volume, concentration-weighted inventories and total amounts differ by that common volume. A changing physical volume requires amount variables or the associated dilution term.

For the cluster identifier of the generalized CD framework $`\tau=(\sigma,n,p,\boldsymbol{c}_g)`$,

```math
W_{{\rm host},\tau}=\sigma n,
\qquad W_{\mu,\tau}=(\boldsymbol{c}_g)_\mu.\qquad (90)
```

The signed host-defect inventory is interstitial content minus vacancy content. It is *not* total specimen mass and not the total number of defects. Balanced Frenkel-pair creation and recombination both preserve this signed quantity, while changing the absolute defect count. Gas trapping conserves gas only when matrix reservoirs and released gas are included. Unresolved sinks produce open-system balances; explicitly adding receiving reservoirs can restore the corresponding closed-system inventory.

The generalized CD equations are displayed there as

```math
\dot{\mathbf{c}}=\boldsymbol{G}+\mathbf S\mathbf J(\mathbf c)-\mathbf D\mathbf c.\qquad (91)
```

If production and sink processes are written separately, their columns are excluded from the contracted internal $`\mathbf S\mathbf J`$ term to prevent double counting. This is the same bookkeeping choice as separating boundary ports from internal face fluxes.

**What topology does and does not determine.** For a declared reaction set, $`\ker(\mathbf S^{\mathsf T})`$ gives linear invariants that hold for arbitrary rate choices. A specific rate law can add accidental invariants. The existence, location, stability, and observability of a steady state generally also depend on kernels, external forcing, and initial inventories. Even with one edge $`A\rightleftharpoons B`$, changing the forward/reverse rate ratio changes the equilibrium concentrations without changing the topology. A claim that topology alone fixes steady states requires additional hypotheses and cannot be made for a general reaction network.

Energy conservation is likewise not guaranteed by signed defect and gas inventories. Fixed species energies can be weights only when each reaction preserves that energy sum. Binding-energy release, evolving elastic energy, and heat exchange require explicit energetic sectors or source terms. Momentum is meaningful only if the reduced state carries momentum and an appropriate transfer law; a concentration-only CD model does not acquire a momentum equation by relabeling a row.

**Signed defects, gas, and energy are different inventories.** For $`I_2+V_{1,\mathrm{He}}\to I_1+\mathrm{He}_{\rm mat}`$, the signed host content is $`2-1=1`$ on the left and $`1`$ on the right, while helium content is one on both sides. Number of clusters and absolute defect content need not be preserved. If the reaction releases binding energy $`\Delta E`$, the thermal reservoir must receive $`\Delta E`$ per event (with consistent species-energy bookkeeping); signed host and helium checks alone do not account for this energy.

## 4.4. Stochastic evolution on the same graph

For integer counts $`\boldsymbol{N}(t)`$ and propensities $`a_e(\boldsymbol{N})`$, each event performs $`\boldsymbol{N}\mapsto\boldsymbol{N}+\boldsymbol\nu_e`$. With $`P(\boldsymbol{n},t)`$ the probability distribution,

```math
\partial_tP(\boldsymbol{n},t)=\sum_e\left[a_e(\boldsymbol{n}-\boldsymbol\nu_e)P(\boldsymbol{n}-\boldsymbol\nu_e,t)-a_e(\boldsymbol{n})P(\boldsymbol{n},t)\right].\qquad (92)
```

Terms outside the admissible nonnegative state space vanish. This is the chemical master equation \[19\], distinct from the deterministic reaction-rate equation. It implies

```math
\frac{\mathrm{d}}{\mathrm{d}t}\mathbb E[\boldsymbol{N}]=\mathbf S\mathbb E[\boldsymbol{a}(\boldsymbol{N})].\qquad (93)
```

The substitution $`\mathbb E[\boldsymbol{a}(\boldsymbol{N})]\approx\boldsymbol{a}(\mathbb E[\boldsymbol{N}])`$ is a mean-field closure, not an identity for nonlinear propensities. If $`\mathbf W\boldsymbol\nu_e=0`$ for every internal event, the inventory is conserved *pathwise*, not only on average.

## 4.5. Cluster dynamics: a graph in size space and its continuum limit

The duality is not restricted to physical space. In cluster dynamics the vertices are cluster sizes, and the same incidence algebra acts along the size axis. Let $`c_n`$ be the concentration of clusters of $`n`$ point defects, growing by single-defect absorption, with rate coefficient $`\beta_n`$, and shrinking by emission, with coefficient $`\alpha_n`$. With the monomer concentration $`c_1`$ treated as a given reservoir, define the net size-space flow between sizes $`n`$ and $`n+1`$,

```math
\begin{gathered}
\varphi_n=\beta_n c_1 c_n-\alpha_{n+1}c_{n+1}, \\
\dot c_n=\varphi_{n-1}-\varphi_n\quad(n\ge2),
\end{gathered}\qquad (94)
```

which is precisely $`\dot{\mathbf{q}}=\mathbf B\boldsymbol{\varphi}`$ on the half-infinite path graph in size space: the ladder of sizes is a one-dimensional transport network, with $`\mathbf B`$ the same bidiagonal incidence matrix as in Eq. (47). The continuum twin follows by letting $`n`$ become a continuous variable and expanding the flow to second order,

```math
\begin{gathered}
\partial_t c(n,t)=-\partial_n \varphi,
\qquad
\varphi=F(n)\,c-D_n(n)\,\partial_n c, \\
F=\beta c_1-\alpha,
\qquad
D_n=\tfrac12\,(\beta c_1+\alpha),
\end{gathered}\qquad (95)
```

the drift-diffusion (Fokker-Planck) description of size space \[20, 21\], dual to the discrete master ladder exactly as the rod of Section 3.1 is dual to the chain. The conserved weight is the defect content $`w_n=n`$: restoring the monomer bookkeeping, every absorption column $`\boldsymbol{\nu}=-\boldsymbol{e}_1-\boldsymbol{e}_n+\boldsymbol{e}_{n+1}`$ and emission column $`\boldsymbol{\nu}=+\boldsymbol{e}_1+\boldsymbol{e}_n-\boldsymbol{e}_{n+1}`$ satisfies $`\mathbf w^{\mathsf T}\boldsymbol{\nu}=0`$, so $`\sum_n n\,c_n`$ is constant in a closed system, while the cluster count $`\sum_n c_n`$ is not, since $`\boldsymbol 1^{\mathsf T}\boldsymbol{\nu}=-1`$ for absorption. With $`c_1`$ held fixed the system is open and the content balance acquires the reservoir exchange term, in the form of Eq. (89).

Coalescence reactions, which join two tracked clusters, are hyperedges rather than ordinary edges; they are handled exactly by the stoichiometric factorization $`\mathbf S=\mathbf Z\mathbf B_c`$ of Eq. (86), as in the worked coalescence example above.

![Figure 14](../media/docs/wiki/images/continuum-network-duality/fig-14.png)

**Figure 14.** The size-space ladder of cluster dynamics (top) and its continuum limit (bottom). Absorption and emission are oriented edge flows on the half-infinite path graph of sizes; for large clusters the ladder coarse-grains to drift and diffusion of $`c(n,t)`$ along the size axis, while near the nucleation barrier the discreteness of the ladder is the physics.

## 4.6. Neural message passing as conservative evolution

**Generic message passing is not a conservation law.** A message-passing neural network may use \[11\]

```math
\begin{gathered}
\boldsymbol{m}_i^{(\ell)}=\sum_{j\in\mathcal N(i)}\mathcal M_\theta(\boldsymbol{h}_i^{(\ell)},\boldsymbol{h}_j^{(\ell)},\boldsymbol{a}_{ij}), \\
\boldsymbol{h}_i^{(\ell+1)}=\mathcal U_\theta(\boldsymbol{h}_i^{(\ell)},\boldsymbol{m}_i^{(\ell)}).
\end{gathered}\qquad (96)
```

There need be no paired removal at $`j`$, no physical units, and no invariant sum. For two isolated features, $`h_i^{(\ell+1)}=2h_i^{(\ell)}`$ is a valid update but doubles their total. Permutation equivariance means that relabeling vertices relabels outputs consistently; it does not imply conservation. Likewise rotational equivariance \[15\] does not by itself establish angular-momentum or energy conservation.

Layer index $`\ell`$ is computational depth, not necessarily time. A physical evolution interpretation requires a declared time step, state, units, and consistent dynamics.

![Figure 15](../media/docs/wiki/images/continuum-network-duality/fig-15.png)

**Figure 15.** Why generic message passing is not a conservation law. Left: two independently learned directed messages change the feature sum. Right: one shared edge flow, applied with opposite signs at its endpoints, conserves the sum for arbitrary learned values.

**Conservation by construction: learn fluxes, retain assembly.** For a physical amount state, learn one vector per oriented edge and assemble it conservatively:

```math
\boxed{
\dot{\mathbf{q}}=(\mathbf B\otimes\mathbf I_p)\boldsymbol{\varphi}_\theta(\mathbf q,\boldsymbol{a},t)+\mathbf s.}\qquad (97)
```

Whatever the learned values, internal channel sums cancel algebraically. For endpoint-based evaluation, an orientation-consistent construction is

```math
\boldsymbol{\varphi}_{i\to j}=\tfrac12\left[\Psi_\theta(\boldsymbol{h}_i,\boldsymbol{h}_j,\boldsymbol{a}_{ij})-
\Psi_\theta(\boldsymbol{h}_j,\boldsymbol{h}_i,\boldsymbol{a}_{ji})\right].\qquad (98)
```

Thus $`\boldsymbol{\varphi}_{j\to i}=-\boldsymbol{\varphi}_{i\to j}`$, with geometric attributes reversed consistently. Use one orientation per physical interface or account explicitly for double counting. Antisymmetry of the numerical flux and cancellation at its endpoints are distinct from invariance/equivariance of how its attributes are encoded.

The explicit Euler layer is

```math
\mathbf q^{n+1}=\mathbf q^n+\Delta t\big[(\mathbf B\otimes\mathbf I_p)\boldsymbol{\varphi}_\theta(\mathbf q^n)+\mathbf s^n\big].\qquad (99)
```

It preserves the linear sums in exact arithmetic but need not preserve nonnegativity, stability, energy, or accuracy. Avoid arbitrary nodewise activation functions after this update on conserved channels; they generally destroy its cancellation. Latent features may be updated separately.

For reactions, retain the declared columns and learn nonnegative rates:

```math
\boxed{\dot{\mathbf{c}}=\mathbf S\mathbf J_\theta(\mathbf c,t)+\mathbf s_c.}\qquad (100)
```

To preserve the nonnegative orthant, a consuming channel must switch off when a required reactant is absent. One sufficient deterministic choice is

```math
J_{e,\theta}=k_{e,\theta}(\mathbf c,t)\prod_i c_i^{\alpha_{ie}},\qquad k_{e,\theta}\ge0,\qquad (101)
```

with well-defined locally Lipschitz behavior at the boundary. Appropriate nondimensionalization supplies the units for $`k`$. A positive neural output alone is insufficient if it consumes an absent species. Explicit steps still need positivity control; clipping concentrations afterward generally breaks inventories.

**A stronger construction for energy and momentum.** For a closed particle/vertex mechanics model let

```math
\begin{gathered}
L_G=\sum_i\tfrac12m_i|\dot{\boldsymbol{r}}_i|^2-U_\theta(\{\boldsymbol{r}_j-\boldsymbol{r}_i\}), \\
\boldsymbol{F}_i=-\nabla_{\boldsymbol{r}_i}U_\theta.
\end{gathered}\qquad (102)
```

If $`U_\theta`$ is invariant to common translation and has no explicit time dependence, then the continuous equations conserve $`\sum_i m_i\dot{\boldsymbol{r}}_i`$ and $`H=\sum_i\tfrac12m_i\vert \dot{\boldsymbol{r}}_i\vert ^2+U_\theta`$. Rotational invariance gives angular momentum. For a differentiable central pair potential $`U=\sum_eV_e(\vert \boldsymbol{r}_j-\boldsymbol{r}_i\vert )`$,

```math
\begin{gathered}
\boldsymbol{F}_i^{(e)}=V'_e(\ell_e)\widehat{\boldsymbol{r}_j-\boldsymbol{r}_i}, \\
\boldsymbol{F}_j^{(e)}=-\boldsymbol{F}_i^{(e)},
\quad (\boldsymbol{r}_i-\boldsymbol{r}_j)\times\boldsymbol{F}_i^{(e)}=0.
\end{gathered}\qquad (103)
```

Equal and opposite forces guarantee pairwise linear-momentum balance; centrality additionally gives pairwise zero torque. Arbitrary antisymmetric learned forces need not do zero net torque or derive from a potential. Energy-conserving mechanics needs this additional structure or an equivalent energy-consistent formulation.

Dissipative forces require a heat/internal-energy update if total energy is to remain conserved. Even for conservative forces, a time integrator may have energy drift. Variational integrators give discrete momentum maps under discrete symmetries, but fixed-step symplectic/variational schemes are not generally exactly energy-conserving \[22\]. A purely dissipative transport equation should not be misidentified with Hamiltonian dynamics.

**A neural message that looks physical but fails conservation.** Two vertices receive directed messages $`m_{1\leftarrow2}=\theta_{12}h_2`$ and $`m_{2\leftarrow1}=\theta_{21}h_1`$, with $`\dot h_1=m_{1\leftarrow2}`$ and $`\dot h_2=m_{2\leftarrow1}`$. Then $`\mathrm{d}(h_1+h_2)/\mathrm{d}t=\theta_{12}h_2+\theta_{21}h_1`$, generally nonzero. Replacing this by one shared transfer $`\varphi=k(h_1-h_2)`$ and $`\dot{\boldsymbol{h}}=(-\varphi,+\varphi)^{\mathsf T}`$ restores the sum; interpreting it as heat or mass still requires capacities, units, and an appropriate constitutive law.

## 4.7. The continuum-graph dictionary

| Concept           | Continuum description                                                | Graph counterpart and limitation                                                                                              |
|:------------------|:---------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------|
| State             | Density $`\mathbf U(\boldsymbol{x},t)`$ or material fields.          | Amount $`\mathbf q_i`$, concentration $`c_i`$, or latent feature $`h_i`$; only declared physical channels are conserved.      |
| Storage           | $`\int_{V_i}\mathbf U\,\mathrm{d}V`$.                                | $`\mathbf q_i=\mathcal Q_i(\mathbf x_i)`$; capacities/volumes distinguish amount from intensity.                              |
| Transfer          | Surface integral of flux density.                                    | Edge flux is an amount per time; a reaction rate is events per time or per volume-time.                                       |
| Divergence        | $`\nabla\cdot\mathbf F`$.                                            | $`-\mathbf M^{-1}\mathbf B\boldsymbol{\varphi}`$ for the chosen sign; geometry remains in metrics and flux laws.              |
| Topology          | Neighboring control volumes share boundaries.                        | $`\mathbf B`$ records endpoint signs; $`\mathbf S`$ also contains reaction multiplicities.                                    |
| Gradient          | Spatial derivatives and metric.                                      | $`\mathbf B^{\mathsf T}\mathbf x`$ gives differences; lengths and anisotropy require additional structure.                    |
| Boundary exchange | Prescribed flux, traction, heat or work.                             | Boundary columns/ports or explicit sources; internal cancellation excludes boundary leakage.                                  |
| Source            | Volumetric input or transfer from unresolved sectors.                | $`\mathbf s`$ or source/sink reaction columns; include each process once.                                                     |
| Mass              | Material identity; species-weighted total.                           | $`\boldsymbol{w}^{\mathsf T}\mathbf S=0`$ for mass/content weights; cluster number need not be invariant.                     |
| Momentum          | Translation symmetry and force balance.                              | Paired vector transfers or invariant-potential mechanics; an arbitrary embedding is not momentum.                             |
| Energy            | Time symmetry for conservative sectors; first-law balance generally. | Include kinetic, edge potential, internal and reservoir energies; feature sums alone are insufficient.                        |
| Angular momentum  | Rotation symmetry and stress/couple structure.                       | Central pair forces or rotationally invariant variational mechanics; antisymmetry alone is insufficient.                      |
| Dissipation       | Entropy production with total-energy accounting.                     | Positive transport/thermodynamic closures; a Laplacian may dissipate a free-energy functional.                                |
| Noether theorem   | Continuous symmetry of a specified action.                           | Applies to a graph Lagrangian with continuous state symmetry, not to arbitrary graph topology.                                |
| Invariants        | Charges plus boundary conditions.                                    | Left nullspace of the declared update operator, independent of arbitrary rate values.                                         |
| Steady state      | Flux divergence balances sources.                                    | $`\mathbf A\boldsymbol{\varphi}+\mathbf s=0`$; topology restricts but does not generally determine its location or stability. |
| Constitutive law  | Stress, heat flux, equation of state.                                | Edge/reaction kernels; these may be mechanistic, learned, or hybrid.                                                          |
| Neural symmetry   | Coordinate/objective consistency where physically appropriate.       | Permutation or Euclidean equivariance is distinct from physical conservation.                                                 |
| Time              | A physical independent variable.                                     | Neural depth is not time without an explicit evolution interpretation.                                                        |
| Continuum limit   | Defined physical space, metric and constitutive law.                 | A generic state graph has no automatic spatial continuum limit.                                                               |

Table 7. Comparison of continuum balance, graph evolution, and neural message passing.

# 5. The hybrid graph-continuum representation

The two pictures need not compete: the strongest modeling position assigns each coordinate of a problem the representation its physics demands, and one assembly operator carries the conservation structure across the hybrid.

## 5.1. One assembly for spatial and state-space graphs

A spatially resolved reaction model has two distinct graphs: a graph of spatial cells and a reaction hypergraph inside each cell. For $`N_x`$ cells and $`N_s`$ species, stack the amount of every species in every cell into $`\mathbf q`$. Let $`\boldsymbol{\varphi}_x`$ be species transfers across spatial interfaces and $`\boldsymbol{R}`$ the local reaction event rates in *events per time per cell*, not per volume. For a common local reaction operator,

```math
\dot{\mathbf{q}}=(\mathbf B_x\otimes\mathbf I_{N_s})\boldsymbol{\varphi}_x+(\mathbf I_{N_x}\otimes\mathbf S)\boldsymbol{R}+\mathbf s.\qquad (104)
```

For variable cell volumes, local concentration rates $`J_e`$ are multiplied by each cell’s volume to form $`R_{i,e}`$. Different local reaction sets give a block-diagonal stoichiometric operator instead of $`\mathbf I\otimes\mathbf S`$.

Define

```math
\mathbf A=\left[\mathbf B_x\otimes\mathbf I_{N_s}\quad\mathbf I_{N_x}\otimes\mathbf S\right],
\qquad \boldsymbol{\varphi}=\begin{bmatrix}\boldsymbol{\varphi}_x\\\boldsymbol{R}\end{bmatrix}.\qquad (105)
```

For any species weight $`\boldsymbol{w}^{\mathsf T}\mathbf S=0`$,

```math
\left(\boldsymbol 1_{N_x}^{\mathsf T}\otimes\boldsymbol{w}^{\mathsf T}\right)\mathbf A=0.\qquad (106)
```

This gives the same master equation (1) for transport and reaction together. It is a natural extension of the generalized CD framework to spatially resolved CD. A graph edge in physical space and a reaction in state space should remain distinct typed objects, even when their contributions are assembled by one operator.

## 5.2. Why hybrid representations earn their place

The choice between continuum and graph need not be made globally: it can be made coordinate by coordinate. A hybrid representation keeps the continuum where the physics is smooth and local, that is, for spatial fields with well-defined gradients, and keeps the graph where the physics is discrete, reactive, or topological, that is, for cluster sizes, reaction channels, trap populations, cracks, and flow channels. Three properties make the hybrid more than a convenience. First, each coordinate receives the mathematics its physics demands: nucleation at small cluster sizes is irreducibly discrete while long-range spatial transport is smooth, and forcing either into the other representation costs accuracy or parameters. Second, conservation survives the splice. Both halves assemble under the same algebra, Eq. (1), so the composite operator inherits its left null space, and an exchange between a continuum cell and a network vertex is one shared edge flow applied with opposite signs at its two endpoints: nothing can be created or lost at the seam. Third, the hybrid can be rebalanced without changing the invariants: the boundary between representations is itself a modeling choice, moved by refining or coarsening, because the matching condition at the boundary is a shared flux.

The clearest elementary example lives entirely in size space. Cluster dynamics is commonly solved with the discrete ladder kept below a splice size $`n^\ast`$, where nucleation physics requires it, and the drift-diffusion continuum description of Section 4 above $`n^\ast`$, where the ladder would need millions of rungs \[21\]. The two half-models exchange content through one flux at $`n^\ast`$, evaluated once and applied with opposite signs, so the defect-content invariant survives the hybridization exactly.

## 5.3. Spatially resolved cluster dynamics is such a hybrid

Spatially resolved cluster dynamics (SRCD) is a working hybrid of exactly this kind, with the two representations assigned to different coordinates of one state. The state is $`c_\tau(\boldsymbol x,t)`$, the concentration of cluster class $`\tau`$ at material point $`\boldsymbol x`$: continuum in $`\boldsymbol x`$, graph in $`\tau`$. Its evolution couples continuum transport in physical space to the reaction network of Section 4 in state space,

```math
\partial_t c_\tau=\nabla\cdot\big(D_\tau\nabla c_\tau\big)
+\big(\mathbf S\,\mathbf J(\mathbf c(\boldsymbol x,t))\big)_\tau+g_\tau(\boldsymbol x,t),\qquad (107)
```

with $`D_\tau`$ the transport coefficients of the mobile classes, $`\mathbf S`$ the stoichiometric operator of the reaction admissibility graph, and $`g_\tau`$ the cascade production rate (Figure 16). Discretizing the spatial coordinate by finite volumes turns Eq. (107) exactly into the composite assembly of Eq. (104): the hybrid is a statement about the representation, made before any discretization, and one graph afterwards. An SRCD model of irradiated zirconium realizes this structure concretely: a few mobile vacancy and interstitial species are transported through the specimen with anisotropic diffusivities (the continuum side, which resolves gradients near surfaces, grain boundaries, and sinks), while at every material point they react into roughly a dozen immobile families of prismatic and basal loops and three-dimensional vacancy clusters (the graph side, which carries nucleation, coalescence, and dissolution channels) \[10, 23\]. The defect-content weights of Section 4 annihilate the reaction columns while the spatial columns cancel internally, so the content balance of the whole specimen closes through boundary fluxes and cascade production alone, at any mesh resolution.

![Figure 16](../media/docs/wiki/images/continuum-network-duality/fig-16.png)

**Figure 16.** Spatially resolved cluster dynamics as a hybrid representation. Mobile species move as continuum fields on the spatial mesh; at every material point they feed a reaction graph among cluster families in state space. One composite operator assembles both, and the shared weights are conserved at any resolution.

## 5.4. Coupled physics problems and the hybrid outlook

The hybrid is a natural integration layer for coupled physics, because each physics keeps its native representation and every coupling is a port: one shared flow between a continuum cell and a network vertex, conserved by construction (Figure 17). Four examples indicate the range. In the heat removal of fusion components, the solid is continuum conduction while the coolant is a graph of channels; the wall-to-coolant heat transfer is the port flux, and total enthalpy is conserved across the seam whatever correlation supplies the transfer coefficient. In the fracture of brittle media, elasticity remains a continuum while the crack system is a growing network whose segments are edges; crack advance is edge addition, and the release of elastic energy into surface energy and heat is tracked by weighted inventories rather than by remeshing. In dislocation-mediated plasticity, the dislocation system is a network of nodes and segments exchanging with continuum elastic and point-defect fields; climb is precisely a port between the dislocation network and the cluster-dynamics state space, so creep models couple the two graphs through the same algebra. In gas behavior, helium and hydrogen move as continuum fields while trapping, bubble nucleation, and release are reaction graphs at every point, with desorption experiments represented as open boundary ports. In each case, learned closures can replace mechanistic kernels on either side of the hybrid, with the conservation guarantees of Section 4 intact, since the learned quantities are edge flows and reaction rates, never direct state updates.

![Figure 17](../media/docs/wiki/images/continuum-network-duality/fig-17.png)

**Figure 17.** A coupled-physics hybrid. The solid is a continuum conduction problem; the coolant is a graph flow network; each coupling is one shared port flow, so the coupled model conserves energy by construction, independently of the heat-transfer correlation used on the ports.

## 5.5. A general implementation prescription

1.  Declare each state variable’s meaning, units, and storage map. Separate physical inventories from latent features.

2.  Assemble ordinary transfers using $`\mathbf B`$; assemble reactions using $`\mathbf S`$ or its factorization $`\mathbf Z\mathbf B_c`$. Use one edge rate per physical event.

3.  Declare invariant weights $`\mathbf W`$ and test every internal column: $`\mathbf W\boldsymbol\nu_e=0`$. For spatial transport, use the corresponding shared channel weights.

4.  Separate boundary ports, external sources, irradiation and sinks. Resolve receiving reservoirs when a closed balance is desired.

5.  Attach mechanistic or learned kernels. Impose positivity, symmetry, units, dissipation, and energy accounting separately as required; conservation alone is not a complete physical model.

6.  Use invariant-compatible reduction and integration. If $`\mathbf c\approx\mathbf P\boldsymbol{z}`$, ensure the reduced operator preserves the desired weights and closure transfers. Check drift, positivity, boundary accounting, and time-step convergence.

For amounts, the broad common form is Eq. (1). For general stored states, it is

```math
\boxed{\begin{gathered}
\frac{\mathrm{d}}{\mathrm{d}t}\mathcal Q(\mathbf x)
=\underbrace{\mathbf A}_{\text{transfer / stoichiometric structure}}
\underbrace{\boldsymbol{\varphi}_\theta(\mathbf x,t)}_{\text{physical or learned rates}}
+\underbrace{\mathbf s}_{\text{external exchange}}, \\
\mathbf W\mathbf A=0.
\end{gathered}}\qquad (108)
```

The continuum counterpart is $`\partial_t\mathbf U+\nabla\cdot\mathbf F=\mathbf s_c`$. Their strongest connection is not metaphorical: finite-volume integration produces the graph form exactly at the assembly level. The extension to abstract reaction states is equally precise algebraically, but requires stoichiometry and physically meaningful weights. A generic neural message network becomes a conservative physical evolution model only when these structures and constitutive requirements are supplied.

# 6. Solution of PDEs on a Graph

The worked examples of Section 3 established the duality on a geometry chosen for transparency, a one-dimensional bar whose graph was a chain. This section turns the duality into a computational method for a class of materials where the graph is not a discretization chosen by the analyst but the geometry itself: additively manufactured lattices, open-cell foams, and other reticulated structures whose load-bearing and heat-carrying skeleton is a network of slender ligaments. For such materials the continuum route requires meshing every ligament and junction into a volumetric finite element model, while the graph route reads the vertex and ligament lists directly from the build file and solves the transient Laplace equation by linear algebra on a matrix whose size is the number of junctions. We develop the theory for scalar transport, heat conduction in the first instance, though the identical system governs electric potential, species concentration, and pore pressure. We then specialize to the Kelvin lattice rendered by the printed-materials module of AIMMS \[10\], state an algorithm that solves the transient problem without any meshing or finite element machinery, and show how the graph solution is validated against the finite element solvers that already live in the same code base.

## 6.1. The transient Laplace equation and its graph image

On the continuum side the state is a scalar intensity field $`u(\boldsymbol{x},t)`$, temperature for heat transfer, with a storage density $`a(\boldsymbol{x})`$ and a conductivity $`D(\boldsymbol{x})`$,

```math
a\,\frac{\partial u}{\partial t}=\mathrm{div}\!\left(D\,\mathrm{grad}u\right)+s
\quad\text{in }\Omega,\qquad (109)
```

with $`u`$ prescribed on a Dirichlet part of the boundary and fluxes prescribed on the rest. For heat conduction $`a=\rho c_p`$ and $`D=k`$; for species diffusion $`u`$ is a concentration and $`D`$ a diffusivity; for a potential problem the storage term is absent and (109) degenerates to the Laplace equation proper.

On the graph side the structure supplies vertices $`i=1,\dots,N`$ at the ligament junctions and oriented edges $`e=1,\dots,E`$ along the ligaments, encoded in the incidence matrix $`\mathbf B\in\mathbb R^{N\times E}`$ of Section 2. The constitutive closure of the general balance (38) is the linear transport law of Fourier, Fick, or Ohm written per ligament,

```math
\boldsymbol{\varphi}=-\mathbf K\,\mathbf B^{\mathsf T}\mathbf x,
\qquad
K_e=k_e\left[\int_0^{\ell_e}\frac{\mathrm{d}s}{A_e(s)}\right]^{-1},\qquad (110)
```

where $`\mathbf x`$ collects the vertex intensities (temperatures), and the conductance $`K_e`$ of a tapered ligament is the harmonic composition of its cross sections $`A_e(s)`$ along the arc length, reducing to $`k_eA_e/\ell_e`$ for a prismatic ligament. The harmonic integral is evaluated from the same sampled section areas that the mechanical ligament kernels use, so the thermal and mechanical networks share one geometric description. Storage lumps half of each ligament, plus any resolved junction volume $`V_i`$, onto its end vertices,

```math
M_{ii}=\rho c_p\left(V_i+\sum_{e\ni i}\tfrac12\int_0^{\ell_e}A_e\,\mathrm{d}s\right),\qquad (111)
```

and the balance (38) becomes the graph image of (109),

```math
\boxed{\begin{gathered}
\;\mathbf M\,\dot{\mathbf{x}}=-\mathbf L\,\mathbf x+\mathbf s, \\
\mathbf L=\mathbf B\,\mathbf K\,\mathbf B^{\mathsf T}=\sum_e K_e\,\boldsymbol b_e\boldsymbol b_e^{\mathsf T}.\;
\end{gathered}}\qquad (112)
```

Equation (112) is formally the lumped finite element system (52), but it was assembled without elements: every entry came from a ligament in the build file. Convective exchange with a surrounding medium at $`u_\infty`$ adds a diagonal matrix $`\mathbf H`$ with $`H_{ii}=\sum_{e\ni i}\tfrac12 h\,P_e\ell_e`$ on the left of $`\mathbf x`$ and $`\mathbf Hu_\infty\boldsymbol 1`$ to the source, where $`P_e`$ is the ligament perimeter; surface radiation enters the same way after linearization about the current state.

Three properties follow from the factored form of $`\mathbf L`$ and carry the physics. First, $`\mathbf L\boldsymbol 1=\boldsymbol 0`$, so for an insulated structure $`\frac{\mathrm{d}}{\mathrm{d}t}(\boldsymbol 1^{\mathsf T}\mathbf M\mathbf x)=\boldsymbol 1^{\mathsf T}\mathbf s`$: the lattice conserves thermal energy exactly, at any resolution, by the telescoping argument of Section 2, not as a limit of mesh refinement. Second, the off-diagonal entries of $`\mathbf L`$ are $`-K_e\lt 0`$, so $`\mathbf L`$ is an M-matrix and the solution obeys a discrete maximum principle: no spurious overshoot or undershoot of temperature can occur, a guarantee that volumetric finite elements on tetrahedra provide only for meshes with acute dihedral angles. Third, $`\mathbf L`$ is symmetric positive semidefinite with its kernel spanned by the indicator vectors of connected components, so the partitioned Dirichlet problem below is symmetric positive definite and uniquely solvable whenever every component touches a prescribed vertex.

**Boundary conditions and the partitioned system.** The lattice generator names its boundary vertex sets, the platens of a compression specimen or the face sheets of a sandwich panel, so the vertex set splits into free vertices $`\mathcal F`$ and prescribed vertices $`\mathcal D`$. Writing $`\mathbf x=(\mathbf x_{\mathcal F},\mathbf x_{\mathcal D})`$ and partitioning (112) conformally,

```math
\mathbf M_{\mathcal F}\,\dot{\mathbf{x}}_{\mathcal F}
=-\mathbf L_{\mathcal F\mathcal F}\,\mathbf x_{\mathcal F}
-\mathbf L_{\mathcal F\mathcal D}\,\mathbf x_{\mathcal D}
+\mathbf s_{\mathcal F},\qquad (113)
```

with the steady state $`\mathbf x^{\rm st}_{\mathcal F}=\mathbf L_{\mathcal F\mathcal F}^{-1}(\mathbf s_{\mathcal F}-\mathbf L_{\mathcal F\mathcal D}\mathbf x_{\mathcal D})`$. The reaction flux into each prescribed vertex is recovered afterward as $`\boldsymbol{\varphi}_{\mathcal D}=\mathbf L_{\mathcal D\mathcal F}\mathbf x_{\mathcal F}+\mathbf L_{\mathcal D\mathcal D}\mathbf x_{\mathcal D}`$, and its sum over a platen is the total heat entering the specimen, the quantity from which an effective conductivity is measured.

**The spectral solution.** Exactly as separation of variables solved the continuum bar in Section 3.1, the generalized symmetric eigenproblem

```math
\mathbf L_{\mathcal F\mathcal F}\,\boldsymbol v_m=\lambda_m\,\mathbf M_{\mathcal F}\,\boldsymbol v_m,
\qquad
\boldsymbol v_m^{\mathsf T}\mathbf M_{\mathcal F}\boldsymbol v_n=\delta_{mn},\qquad (114)
```

solves the lattice. With constant boundary data the transient is the modal sum

```math
\mathbf x_{\mathcal F}(t)=\mathbf x^{\rm st}_{\mathcal F}
+\sum_{m}\bigl[\boldsymbol v_m^{\mathsf T}\mathbf M_{\mathcal F}\bigl(\mathbf x_{\mathcal F}(0)-\mathbf x^{\rm st}_{\mathcal F}\bigr)\bigr]\,
e^{-\lambda_m t}\,\boldsymbol v_m,\qquad (115)
```

the exact analogue of the Fourier series (48), with the decay rates $`\lambda_m`$ playing the role of $`\alpha(m\pi/L)^2`$. The smallest rate $`\lambda_1`$ is the reciprocal thermal relaxation time of the printed part, a quantity of direct engineering interest in laser powder bed processing, and it is available from a few inverse Lanczos iterations without ever forming the full spectrum.

## 6.2. Example: the Kelvin lattice of the printed-materials module

The printed-lattice model of AIMMS () generates a specimen from any of twelve cell types or from an STL file, among them the Kelvin cell, the space-filling tetrakaidecahedron of fourteen faces that Thomson proposed as the minimal partition of space \[24\] and that remains the canonical idealization of open-cell foams \[25, 26\]. In the space-filling packing each cell contributes, after sharing with its neighbors, six vertices and twelve ligaments, and every junction joins exactly four ligaments, the coordination of Plateau borders. An $`n\times n\times n`$ specimen therefore carries

```math
N\simeq 6\,n^3\quad\text{vertices},
\qquad
E\simeq 12\,n^3\quad\text{ligaments},\qquad (116)
```

so the $`5\times5\times5`$ lattice that the module pulls through plasticity to fracture in its reference run has on the order of $`10^3`$ unknown temperatures, and $`\mathbf L`$ has about $`N+2E\simeq 4\times10^3`$ nonzero entries. The graph is the as-built geometry: graded wall thickness, sandwich cores, and the fine-core distributions of the generator change $`K_e`$ and $`M_{ii}`$ ligament by ligament but leave the assembly (112) untouched, and a lattice extracted from a tomographed or STL geometry enters the same way through its extracted skeleton.

The contrast with the volumetric route measures what meshing costs. A finite element model that resolves the same specimen as a solid must mesh each ligament of slenderness $`d/\ell\approx0.1`$ to $`0.3`$ with enough tetrahedra across the diameter to capture the junction fields, of order $`10^3`$ elements per ligament, which for the $`5\times5\times5`$ Kelvin specimen is $`10^6`$ to $`10^7`$ unknowns: three to four orders of magnitude more than the graph carries, before any transient stepping begins. The graph system, by contrast, fits in cache, factors in milliseconds, and its assembly cost is linear in the number of ligaments.

In the code, this thermal network is not a proposal but an existing solver: conduction along ligaments with sampled sections, convection and radiation to the surroundings, lumped vertex capacities, and purely resistive contact links between touching bodies are assembled and marched by the compiled module in `solvers/linear_algebra/thermal_network` (namespace `aimms::thermal`), promoted from the printed lattice for the porous foams and the packed particle beds. What follows states the algorithm in a form independent of that implementation, with the modal and exponential branches as its fast extensions.

## 6.3. A fast solution algorithm without meshing

**Algorithm GL (graph Laplace march).**

1.  *Build the graph.* Read vertices, oriented ligaments, and sampled sections $`A_e(s),P_e(s)`$ from the lattice generator or the STL skeleton; read the named boundary sets into $`\mathcal D`$. No volume mesh, no surface mesh.

2.  *Assemble by incidence.* Form the triplets of $`\mathbf L=\sum_eK_e\boldsymbol b_e\boldsymbol b_e^{\mathsf T}`$ with $`K_e`$ from (110), the diagonal $`\mathbf M`$ from (111), and the exchange matrix $`\mathbf H`$ where convection or linearized radiation acts. Cost $`O(E)`$, four entries of $`\mathbf L`$ per ligament.

3.  *Partition.* Eliminate $`\mathcal D`$ as in (113); verify that every connected component meets $`\mathcal D`$ or carries $`\mathbf H`$, otherwise record its component sum as a conserved quantity.

4.  *Solve by one of three branches.*

    1.  *Steady.* One sparse Cholesky factorization of $`\mathbf L_{\mathcal F\mathcal F}+\mathbf H_{\mathcal F}`$, one pair of triangular solves.

    2.  *Implicit march.* Backward Euler with fixed step $`\Delta t`$: factor $`\mathbf M_{\mathcal F}+\Delta t(\mathbf L_{\mathcal F\mathcal F}+\mathbf H_{\mathcal F})`$ once, then each step is one back substitution, $`[\mathbf M_{\mathcal F}+\Delta t(\mathbf L_{\mathcal F\mathcal F}+\mathbf H_{\mathcal F})]\,\mathbf x^{j+1}_{\mathcal F}=\mathbf M_{\mathcal F}\mathbf x^{j}_{\mathcal F}+\Delta t\,\tilde{\mathbf{s}}^{j+1}`$, unconditionally stable and monotone by the M-matrix property. This is the branch to couple with a nonlinear mechanical march, where temperature-dependent conductivities make $`\mathbf L`$ state dependent and the factorization is refreshed only when $`\mathbf L`$ changes.

    3.  *Spectral and exponential.* For linear problems and long horizons, either the truncated modal sum (115) from the lowest $`m\ll N`$ modes of (114) by shift-invert Lanczos, or the direct action of the matrix exponential on the symmetrized generator, $`\mathbf x_{\mathcal F}(t)=\mathbf x^{\rm st}_{\mathcal F}+\mathbf M_{\mathcal F}^{-1/2}\exp(-t\,\tilde{\mathbf{L}})\,\mathbf M_{\mathcal F}^{1/2}(\mathbf x_{\mathcal F}(0)-\mathbf x^{\rm st}_{\mathcal F})`$ with $`\tilde{\mathbf{L}}=\mathbf M_{\mathcal F}^{-1/2}(\mathbf L_{\mathcal F\mathcal F}+\mathbf H_{\mathcal F})\mathbf M_{\mathcal F}^{-1/2}`$, computed by Krylov methods in a few tens of matrix-vector products \[27, 28\]. Both branches reach any time $`t`$ at a cost independent of $`t`$, with no step size and no factorization.

5.  *Recover fluxes.* $`\boldsymbol{\varphi}=-\mathbf K\mathbf B^{\mathsf T}\mathbf x`$ per ligament; platen sums give total heat flow and the effective conductivity.

6.  *Audit the balance.* Check $`\boldsymbol 1^{\mathsf T}(\mathbf M\dot{\mathbf{x}}+\mathbf L\mathbf x-\mathbf s)`$ against the boundary and exchange fluxes at every output time, the conservation gate of the method, exact to solver tolerance by $`\mathbf L\boldsymbol 1=\boldsymbol0`$.

The implicit branch (4b) is precisely what the AIMMS thermal network executes with a sparse Cholesky factorization behind backward Euler, and branch (4c) is its natural extension for fast standalone transport. For very large graded lattices, where even the graph system grows to $`10^6`$ vertices, the factorization in (4a) and (4b) is replaced by conjugate gradients with an algebraic multigrid preconditioner, keeping memory linear in $`E`$; nothing else in the algorithm changes. The same assembled $`\mathbf L`$ serves every scalar transport channel of the lattice: replacing $`k_e`$ by an electrical conductivity yields the resistance network whose current carries damage sensing, and replacing it by a diffusivity yields the mass transport network, the point made abstractly by the operator dictionary of Section 2 and made concrete here by a shared incidence structure.

## 6.4. Validation against the finite element solvers

The duality thesis of this article suggests the validation protocol: solve the same physical problem down both branches of Figure 1 and require agreement where both descriptions are valid. The code base already contains everything the protocol needs, on three tiers.

**Tier 1, internal code-to-code comparison.** The lattice generator meshes the very geometry it builds: the printed-lattice model exports the specimen as a solid through Gmsh, with linear or quadratic tetrahedra and the platen faces carried over as named boundaries, and the solver registry provides the volumetric reference `pde.finite_elements.scalar_diffusion` on MFEM. The comparison is then one specimen, two solvers. Three quantities are compared. First, steady junction temperatures: the graph values $`x_i`$ against the finite element solution averaged over each junction volume, in the relative $`\ell_2`$ and maximum norms over all free vertices. Second, the effective conductivity $`k_{\rm eff}`$ from the platen reaction flux of each solver under the same prescribed temperature difference. Third, the slowest decay rate $`\lambda_1`$, extracted from the finite element transient by log-linear regression at probe points and from the graph by the Lanczos eigensolve, together with probe-point temperature histories under a step change of platen temperature.

**Tier 2, external commercial solvers.** The same Gmsh mesh exports to the formats the module already writes, `.inp` for ABAQUS, `.mphtxt` for COMSOL, `.msh`, MFEM, and VTU, so the identical boundary value problem runs in the commercial codes through their standard heat transfer interfaces, with no custom coupling. This tier establishes the graph solution against the solvers that the finite element community trusts by default, and it is the tier a model card cites when the lattice material model is delivered to a host code.

**Tier 3, analytic anchors.** Two closed forms pin the ends of the comparison. A lattice degenerated to a single row of cells reproduces the bar of Section 3.1, where the exact continuum series (48) is available and the graph solution must converge to it as the chain refines. At the other end, the dilute-lattice estimate for open-cell structures, $`k_{\rm eff}\simeq\tfrac13\bar\rho\,k_s`$ for relative density $`\bar\rho`$ \[25\], anchors the Kelvin specimen at low $`\bar\rho`$, where ligament conduction dominates and the graph model is asymptotically exact.

**What agreement to expect.** The two descriptions are not discretizations of each other, so the comparison has a physical, not merely numerical, tolerance. The graph model is the slender-ligament limit of the continuum: it lumps junction volumes onto vertices and carries one intensity across each junction. The finite element solution resolves the three-dimensional constriction of flux through the junctions, so the two differ by junction corrections that scale with the slenderness $`d/\ell`$ and with the fraction of material resident in the junctions, of order $`\bar\rho`$ itself. Table 8 states acceptance criteria in the form the validation gates of AIMMS consume; at $`d/\ell\lesssim0.15`$ the junction corrections sit below the few-percent level and tighten quadratically as the lattice is refined, while the conservation audit is an identity of the assembly and must hold to solver precision at any slenderness. When higher accuracy is required at stubby slenderness, the graph is corrected rather than abandoned: an effective ligament length absorbing the junction stiffening, or one additional vertex unknown per junction volume, restores the agreement while preserving the $`O(N)`$ structure, and the correction is calibrated once per cell type against the Tier 1 reference.

| Criterion                                                                                                                 | Target                                                              |
|:--------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------|
| Conservation audit $`\boldsymbol 1^{\mathsf T}(\mathbf M\dot{\mathbf{x}}+\mathbf L\mathbf x-\mathbf s)`$ vs boundary flux | solver tolerance ($`10^{-10}`$ relative), every output time         |
| Steady junction temperatures vs MFEM, relative $`\ell_2`$ over free vertices                                              | within $`5\%`$ at $`d/\ell=0.15`$, converging as $`(d/\ell)^2`$     |
| Effective conductivity $`k_{\rm eff}`$ vs MFEM and COMSOL platen flux                                                     | within $`5\%`$ at $`\bar\rho\le0.1`$                                |
| Slowest decay rate $`\lambda_1`$ vs finite element transient                                                              | within $`5\%`$; graph value from Lanczos, reference from regression |
| Dilute anchor $`k_{\rm eff}/(\bar\rho k_s)\to 1/3`$                                                                       | recovered to $`2\%`$ for $`\bar\rho\le0.05`$                        |
| Bar limit vs the exact series (48)                                                                                        | pointwise convergence under chain refinement                        |

Table 8. Acceptance criteria for the graph solution of transient conduction on a Kelvin lattice, validated against finite element references on the Gmsh-meshed solid.

The division of labor that emerges is the practical content of the duality. The finite element solvers certify the graph model once per cell type and slenderness range; thereafter the graph solves every design variation, every grading, every transient, and every coupled thermomechanical march at the cost of a sparse factorization on $`10^3`$ to $`10^4`$ unknowns, inside optimization loops and ensemble studies where a $`10^7`$ unknown volumetric model cannot enter. The lattice is the rare case where the physical object hands us its own graph; the method of this section simply declines to replace that graph with a mesh before solving on it.

# 7. Conclusions and summary

The continuum and graph representations of conservation laws are two expressions of one balance structure, and the correspondence is exact rather than metaphorical: integrating the local balance laws over control volumes produces the graph evolution equation identically, before any approximation, and linear finite elements assemble the same weighted graph Laplacian element by element. The dictionary is compact. The incidence matrix is the negative divergence, its transpose is the gradient, the column-sum identity is the divergence theorem, the transpose identity is integration by parts, $`\mathbf B\mathbf K\mathbf B^{\mathsf T}`$ is the diffusion operator, Laplacian eigenvectors are sampled eigenfunctions, the null space of $`\mathbf B^{\mathsf T}`$ is the undetermined constant of the Neumann problem, and $`\boldsymbol 1^{\mathsf T}\mathbf s=0`$ is the solvability condition. The worked examples show that solutions, not only equations, are dual: the same initial state relaxes along dual modes with rates related by the discrete dispersion relation, the same injection problem produces dual constant flows and linear profiles, and the same thermal contact conserves the dual weighted inventories. Reactions extend the duality beyond pairwise exchange: the stoichiometric operator and its factorization $`\mathbf S=\mathbf Z\mathbf B_c`$ carry generalized cluster dynamics onto the same algebra, in physical space and in size space, where the master ladder and the size-space Fokker-Planck equation stand exactly in the relation of chain to rod. A neural message network joins the framework only when the same structures, a declared state, a conservative assembly, and an admissible constitutive closure, are supplied. One may therefore look at the physical world in two ways, as a continuum or as a graph; the two languages are inter-translatable line by line, and the conserved quantities are the statements on which they agree exactly, at every resolution.

Finally, the hybrid graph-continuum representation turns the comparison into a design principle: each coordinate of a problem carries the description its physics demands, spatially resolved cluster dynamics already realizes this structure, and shared port flows extend it to coupled multiphysics problems with conservation guaranteed across every seam.

# References

\[1\] Enzo Tonti. *The Mathematical Structure of Classical and Relativistic Physics: A General Classification Diagram*. Birkhäuser, New York, 2013. <https://doi.org/10.1007/978-1-4614-7422-7>.

\[2\] Gilbert Strang. A framework for equilibrium equations. *SIAM Review*, 30 (2): 283–297, 1988. <https://doi.org/10.1137/1030048>.

\[3\] George F. Oster, Alan S. Perelson, and Aharon Katchalsky. Network thermodynamics: dynamic modelling of biophysical systems. *Quarterly Reviews of Biophysics*, 6 (1): 1–134, 1973. <https://doi.org/10.1017/S0033583500000081>.

\[4\] Arjan J. van der Schaft and Bernhard M. Maschke. Port-Hamiltonian systems on graphs. *SIAM Journal on Control and Optimization*, 51 (2): 906–937, 2013. <https://doi.org/10.1137/110840091>.

\[5\] Arjan J. van der Schaft, Shodhan Rao, and Bayu Jayawardhana. On the mathematical structure of balanced chemical reaction networks governed by mass action kinetics. *SIAM Journal on Applied Mathematics*, 73 (2): 953–973, 2013. <https://doi.org/10.1137/11085431X>.

\[6\] Pavel B. Bochev and James M. Hyman. Principles of mimetic discretizations of differential operators. In *Compatible Spatial Discretizations*, volume 142 of *The IMA Volumes in Mathematics and its Applications*, pages 89–119. Springer, New York, 2006. <https://doi.org/10.1007/0-387-38034-5_5>.

\[7\] Konstantin Lipnikov, Gianmarco Manzini, and Mikhail Shashkov. Mimetic finite difference method. *Journal of Computational Physics*, 257: 1163–1227, 2014. <https://doi.org/10.1016/j.jcp.2013.07.031>.

\[8\] Douglas N. Arnold, Richard S. Falk, and Ragnar Winther. Finite element exterior calculus, homological techniques, and applications. *Acta Numerica*, 15: 1–155, 2006. <https://doi.org/10.1017/S0962492906210018>.

\[9\] Leo J. Grady and Jonathan R. Polimeni. *Discrete Calculus: Applied Analysis on Graphs for Computational Science*. Springer, London, 2010. <https://doi.org/10.1007/978-1-84996-290-2>.

\[10\] Nasr M. Ghoniem. A graph-based cluster dynamics framework for irradiated materials. Manuscript, Journal of Nuclear Materials, under review, 2026.

\[11\] Justin Gilmer, Samuel S. Schoenholz, Patrick F. Riley, Oriol Vinyals, and George E. Dahl. Neural message passing for quantum chemistry. In *Proceedings of the 34th International Conference on Machine Learning*, volume 70 of *Proceedings of Machine Learning Research*, pages 1263–1272, 2017.

\[12\] Emmy Noether. Invariante Variationsprobleme. *Nachrichten von der Gesellschaft der Wissenschaften zu Göttingen, Mathematisch-Physikalische Klasse*, pages 235–257, 1918. English translation by M. A. Tavel: Transport Theory and Statistical Physics 1 (1971) 186–207, doi:10.1080/00411457108231446.

\[13\] Randall J. LeVeque. *Finite Volume Methods for Hyperbolic Problems*. Cambridge University Press, Cambridge, 2002. <https://doi.org/10.1017/CBO9780511791253>.

\[14\] Tobias Pfaff, Meire Fortunato, Alvaro Sanchez-Gonzalez, and Peter W. Battaglia. Learning mesh-based simulation with graph networks. In *International Conference on Learning Representations (ICLR)*, 2021.

\[15\] Víctor Garcia Satorras, Emiel Hoogeboom, and Max Welling. E(n) equivariant graph neural networks. In *Proceedings of the 38th International Conference on Machine Learning*, volume 139 of *Proceedings of Machine Learning Research*, pages 9323–9332, 2021.

\[16\] Steven L. Crouch and Anthony M. Starfield. *Boundary Element Methods in Solid Mechanics*. George Allen and Unwin, London, 1983.

\[17\] Leslie Greengard and Vladimir Rokhlin. A fast algorithm for particle simulations. *Journal of Computational Physics*, 73 (2): 325–348, 1987.

\[18\] Marc Bonnet. *Boundary Integral Equation Methods for Solids and Fluids*. Wiley, Chichester, 1999.

\[19\] Daniel T. Gillespie. Exact stochastic simulation of coupled chemical reactions. *The Journal of Physical Chemistry*, 81 (25): 2340–2361, 1977. <https://doi.org/10.1021/j100540a008>.

\[20\] Richard Becker and Werner Döring. Kinetische Behandlung der Keimbildung in übersättigten Dämpfen. *Annalen der Physik*, 416 (8): 719–752, 1935. <https://doi.org/10.1002/andp.19354160806>.

\[21\] Nasr M. Ghoniem and Shahram Sharafat. A numerical solution to the Fokker-Planck equation describing the evolution of the interstitial loop microstructure during irradiation. *Journal of Nuclear Materials*, 92 (1): 121–135, 1980.

\[22\] Jerrold E. Marsden and Matthew West. Discrete mechanics and variational integrators. *Acta Numerica*, 10: 357–514, 2001. <https://doi.org/10.1017/S096249290100006X>.

\[23\] Nasr M. Ghoniem, Giacomo Po, et al. A self-consistent spatially-resolved cluster dynamics model for irradiated zirconium. Manuscript in preparation, 2026.

\[24\] William Thomson. On the division of space with minimum partitional area. *Philosophical Magazine*, 24 (151): 503–514, 1887.

\[25\] Lorna J. Gibson and Michael F. Ashby. *Cellular Solids: Structure and Properties*. Cambridge University Press, Cambridge, 2 edition, 1997.

\[26\] Rani Harb, Ertugrul Taciroglu, and Nasr M. Ghoniem. Partitioning of elastic energy in open-cell foams under finite deformations. *Acta Materialia*, 61 (5): 1454–1468, 2013.

\[27\] Marlis Hochbruck and Alexander Ostermann. Exponential integrators. *Acta Numerica*, 19: 209–286, 2010.

\[28\] Awad H. Al-Mohy and Nicholas J. Higham. Computing the action of the matrix exponential, with an application to exponential integrators. *SIAM Journal on Scientific Computing*, 33 (2): 488–511, 2011.
