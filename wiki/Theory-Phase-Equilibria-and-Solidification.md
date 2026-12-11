# Phase equilibria and solidification

At fixed temperature, pressure and overall composition, equilibrium minimizes the total Gibbs energy over phase amounts and internal compositions subject to elemental balance. The chemical potentials are the multipliers of the elemental constraints. A suspended phase can be evaluated against these potentials to obtain its driving force for precipitation. The same equilibrium description supplies properties and tie-line data to the spatial solidification model. [Phase equilibria and data registers](Phase-Equilibria.md)

## Solute conservation during phase evolution

The phase-field calculation can tabulate a local expansion of each phase or evaluate its thermodynamics from the minimizer at each cell and step. Refreshing a tabulated expansion preserves the cell compositions. The semi-implicit solute step uses backward Euler with mobility frozen separately at each face. A shared face flux removes solute from one cell and adds it to its neighbor. Using one reference mobility implicitly gave the solid an erroneous liquid-like diffusivity in a trial calculation. In direct mode, site fractions and chemical potentials require local Newton iterations; the reported synthetic case cost about 220 times the tabulated calculation. PR #328, PR #392

The sparse multigrain representation uses one liquid field and separate grain fields carrying phase and orientation. A new nucleus takes its solid composition at the liquid chemical potentials and returns rejected solute to a liquid ring. Thus seeding a grain conserves solute. In the reduced-unit three-dimensional benchmark, 323 nuclei formed, at most 152 grains were active at once and 43 remained at the end. The coarsening and spinodal examples also use synthetic parabolic phases. PR #393, PR #398

## Zinc-rich Cu–Li–Mn–Ti–Zn thermodynamics

The five-component corner combines assessed binaries to compute isopleths, freezing ranges, primary solids, latent heats and precipitation driving forces. Conversion from phase amounts to volume fractions requires molar volumes for every phase present. The implementation withholds volume fractions for states containing liquid or ζ-MnZn₁₃ where the required data are missing. The Cu–Mn and Cu–Li descriptions retain documented discrepancies. Under the stated insoluble-carbon assumption, TiC supplies at most 0.084 mass ppm Ti over the tested melts at 800–1000 K; that is a model bound. PR #406, PR #407, PR #409
