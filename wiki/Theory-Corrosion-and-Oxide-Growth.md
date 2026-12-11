# Corrosion and oxide growth

The [corrosion models](Corrosion.md) couple transport to transfer at an interface. An elemental inventory must include material in the substrate, in the fluid and in any deposit or oxide. The rate-limiting mechanism depends on the environment.

| Model | Governing coupling | Verification quantity |
|---|---|---|
| Gas-phase corrosion | Gas equilibrium and heterogeneous surface kinetics supply the wall composition and surface flux to a boundary-layer balance. | Species and elemental conservation across the film and the receding surface. |
| Liquid-metal corrosion | A wall can dissolve or deposit solute as the local liquid concentration departs from saturation. The flow network couples hot and cold regions, and the solid diffusion problem tracks partition at a moving interface. | Element inventories in the wall, flowing sodium and cold trap. |
| Environmental cracking | Partial anodic and cathodic currents determine mixed potential. Solution resistance changes potential along a crack. Slip dissolution uses Faraday’s law; hydride-driven advance uses a threshold law. | Charge balance and the correspondence between reacted material and crack advance. |
| Oxide-scale growth | A one-dimensional moving interface gives a reference for the three-dimensional grand-potential calculation. Grain-boundary transport uses a projected mobility. | Oxygen uptake, the advancing interface and the stepwise inventory. |

Each implementation has its own reference calculation. Agreement of a compiled kernel with its Python specification tests the implementation; comparison with environmental measurements tests the constitutive model. PR #297, PR #299, PR #301, PR #302, PR #304, PR #330, PR #335
