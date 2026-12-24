# Model builder

The model builder turns a run that used to live in a notebook into a **model document**: a YAML file (`.aimms`)
that says which material model runs, with which settings, in which study, and that AIMMS checks, runs and records.
It follows the model-builder plan (`docs/development_plans/model_builder/AIMMS_Model_Builder_Plan.pdf`): MB-1, released
in Version 0.3.1, made single-model documents; MB-2, in Version 0.4.7, adds couplings
between models, geometry, selections and conditions, the results pipeline, undo and diff, and a notebook panel; MB-3a,
in Version 0.5.10, serves the model builder's operations over MCP (the AI interface's tools), with
jobs, JSON Patch edits with version locking, and host exports of a material point; MB-3b, in
coupled sweeps; MB-4a, in Version 0.5.18, is the first GUI, in the browser, and MB-4b, in
selection picking, `aimms[gui]`). Its operations are the [AI interface](AI-Interface.md)'s tools (phase 6, 1.0.0).
MB-5, in Version 1.0.5, closes the plan: apps (a finished document behind a small form), the
assistant (the AI interface's edits proposed as a diff to accept or reject) and reports; its optional desktop
packaging, a window of its own over the GUI, came in Version 1.0.6.

The design and implementation are written up in the model builder report,
[`docs/Papers/model_builder/model_builder_report.pdf`](../media/docs/Papers/model_builder/model_builder_report.pdf).

## The model tree

Since Version 2.1.36 the **Model Builder** works as COMSOL's does.

- **Toggle arrows.** Every branch has a small arrow at its left. Click it, or double-click the branch's name, to
  close or open the branch. **Expand All** and **Collapse All** stand above the tree. What you close stays closed the
  next time the window opens.
- **Pull-down menus.** The tree holds nodes only. To add a node, right-click the branch it belongs to, or press the
  small arrow at the right end of its row, and choose the command: **Add Parameter** on *Parameters*,
  **Add Physics…**, **Add Selection**, **Add Condition** and **Couple To…** on a component, **Add Study** on
  *Simulations*, **Add Dataset**, **Add Plot** and **Add Export** on *Results*. The same commands are in the menu bar
  and on the ribbon. The geometry node opens the Geometry menu and the mesh node the Mesh menu.
- **Conditions under their physics.** A physics' menu lists the conditions it declares. Choose one, select its faces
  and apply it: the condition is a node directly under that physics.
- **Icons and indentation.** Each node has a small colored icon of its kind, the same icon its command carries in
  the menus and on the ribbon: violet for definitions, blue for geometry and components, orange for materials, red
  for physics and conditions, teal for the mesh, green for simulations, magenta for results. A command that cannot be
  done is gray. Each level is set in by one equal step.
- **View Mesh (2.1.40).** The mesh node's Settings start with **View Mesh**: the mesh in the Graphics window with
  its elements' edges, colored by quality, and the Quality pane open. It is built first only if needed.
- **Moving the drawing (2.1.40).** Press **Pan** on the view's toolbar to move the drawing with a left drag; the arrow
  keys move it too. Each mouse preset also has its own pan (in COMSOL's, the default, drag with the right button).
- **Filter.** Type a few letters in **Type filter text** to see only the nodes whose names contain them.
- **Settings in sections.** In the Settings pane each group of settings stands under a tinted strip with its name
  and a small arrow. Click the strip to close or open the section. A closed section keeps what you typed in it and
  stays closed on the next node that has it. The dialogs (a geometry feature, a mesh operation, the geometry
  panel, **Couple To…**, **Link Scales…**, **From a Hand Sketch**, a model's card) have the same strips.

## Settings: units, expressions, parameters and functions

Since Version 2.1.37 a field of Settings tells you what it takes while you fill it.

- **Unit and range.** A field that holds a quantity shows its unit at the right of its box, and under it the range
  its model declares. A bare number is in that unit; a quantity is written with it (`600 K`). Units are compared,
  never converted.
- **Expressions.** Write an expression of the document's parameters in any numeric field: `2*L`, `T0 + dT`,
  `sqrt(a)*b`. Its value appears under the box as you type. A unit other than the field's, an unknown name or a
  value outside the range is marked in red with its reason, before you press **Check**.
- **A parameter or a function from the list.** Press the small `ƒ` beside the box. Choosing a parameter writes its
  name where the cursor is. Where the setting accepts a function of time (the conditions of heat transport in solids
  and of the solid continuum), the list also holds the document's functions: choosing one writes `name(t)`, so a
  heat flux follows that function during the simulation. Define the function first under
  **Definitions › Functions**.
- **Changed fields.** A field that differs from its default carries a dot and a button `↺` that puts the default
  back. A section's strip says how many of its fields are changed.
- **Keys.** Enter saves the form. Esc puts back what the field held when the form opened. Tab takes the first name
  offered while you type one. In the tree, the arrow keys move between rows, Right opens a branch and Left closes it.
- **The menu of a node (2.1.38).** A right click on any node opens its full menu: the conditions or Add commands it
  takes, then Move Up (Ctrl+Up), Move Down (Ctrl+Down), Duplicate (Ctrl+D), Delete (Del), Disable or Enable (F3),
  Rename (F2), Settings and Help (F1). A command that cannot be done is gray with its reason. Rename writes the
  node's label in its row and never changes its identifier; on a parameter, a material or a selection, which have
  no label, F2 puts the cursor in the first field of Settings. A number written in a sum takes the other term's
  unit (`T0 + 50`). The strip **Node** is open for a condition.
- **One node, one pane.** Select a physics to see its boundary conditions, its options and, under **Node**, its
  identifier, model and material. Select a condition to see its settings. The tree no longer has rows named
  `options` and `settings`.
- **Faces.** With a condition's **Boundary Selection** open and the component drawn, click a named face in the
  Graphics window: it joins the selection. Hold Shift to add more.

## Speak to the window

Press **🎤 Command** (or Ctrl+Shift+Space; hold it to talk and release to act) and say:

| Say | It does |
|---|---|
| a command's name: "add block", "build mesh", "couple to", "model diagram" | the command, as a click on its button; if it cannot be done now, you hear why |
| "select heat flux", "go to results" | selects that node of the tree |
| "expand geometry", "collapse all" | opens or closes branches |
| "set flux to two thousand watts per square meter" | writes `2000 W/m^2` into that field of the open Settings, highlighted and not saved |
| "set flux to function pulse" | writes `pulse(t)` |
| "save" | saves the open Settings |
| "the second one" | chooses among the candidates just listed by number |
| "move up", "duplicate", "disable", "rename to inlet", "delete", "help on" (2.1.40) | the selected node's menu; name a node after the words to act on it ("disable hot"); delete asks first |
| "add pressure" (2.1.40) | an item of the selected node's menu, such as a physics' condition |
| "yes", "approve", "OK" / "no", "reject", "cancel" (2.1.40) | answers whatever the window asks: a proposal, the pilot's plan or step, a hand sketch, a snapshot, a dialog's OK or Cancel, a delete |
| "stop", "undo all" | stops or undoes the assistant |
| anything else, with a document open | goes to the assistant as **Do it**, at the level of autonomy you chose |

Numbers and units are read on your machine: "five hundred kelvin" is `500 K`, "ten to the minus three per second"
is `1e-3 1/s`. The words heard and what they were read as stand beside the voice button. Say "what can I say" for the
list.

## Share a view and approve a click

Open **Ask AIMM4LIFE**. To work inside the model builder, describe a task, select
**Ask before each step** or **Approve the plan**, press **Enter** and choose **Do it for me**. For example, ask
“Open the temperature condition on my plate and show me its settings.” The pilot can
read the active project and current selection, use the application's commands, edit the
document and check the resulting state. It can also request a click on a visible button
in Model Builder, Settings or Graphics. Review the button name and panel before you
approve it. If a control disappears or changes, ask the pilot to read the window again.

### Share one image

1. Hide passwords, API keys and private documents. Choose **Share view…** in the assistant pane.
2. On macOS or Windows, choose **AIMM4LIFE window** or **Main display**. A supported browser
   offers **Choose a window or screen…** through its own picker. In the browser the video
   track stops as soon as the frame is captured. Audio is off.
3. Review the image and the provider name, then choose **Attach to next request** or **Discard**.
   Use **Remove** to detach it. Write your question, press **Enter** and choose **Guide me** or **Do it for me**.
   The preview replaces the usual Graphics picture for this request. The provider must support images.

The assistant receives one snapshot with the request. It can still read the application's
updated controls as the pilot works. A follow-up needs a new snapshot to see new pixels.
The local session records the image size and hash. Descriptions the model writes about the
image can remain in the transcript. Desktop previews expire after five minutes.

### Click in another application on macOS

Keep the target visible beside AIMM4LIFE on the main display. Share **Main display** and
enable **Allow Do it to propose one click in another app** in the preview. Choose a pilot
level and **Do it**. Check the marked point and the proposed action. **Click once** posts
one left click. **Refuse** rejects it and **Stop** ends the request. This decision is
required even in **Autonomous** mode. The target is checked again locally before the click.
The check can fail if the window moves, another window covers it or its contents change.
The first click may only activate the other application. Verify the result before continuing.

macOS may ask for **Screen & System Audio Recording** for capture and **Accessibility** for
mouse control under **System Settings → Privacy & Security**. Grant only the access you want
and reopen the app if prompted. External clicks are limited to the macOS desktop launcher.
**Undo All** applies to journaled model changes. It cannot reverse actions in other applications.

## Assistant and boundary conditions

### Ask AIMM4LIFE

Choose **Ask AIMM4LIFE** on the ribbon. The **Assistant** menu and **Ask about This Node**
open the same pane. You can hide it and reopen it without losing your place. **New dialogue**
clears the conversation and its source selections. Switching projects also starts a new dialogue.

- **Two ways in (2.1.39).** Type a request and press **Enter** (**Shift+Enter** is a new line), or press **Speak**,
  say it and pause for three seconds. Either way a choice opens: **Guide me** or **Do it for me**; nothing is sent
  until you choose (click, **G** or **D**, or **Enter** again for Guide me; **Esc** goes back). After speaking you
  can say the choice too. There is no Send button. Under **Guide me** a plain question is answered in words and a
  thing to do is shown step by step.
  You can also attach files. An open project supplies its name, path, revision,
  component list and current selection. A general answer can use the model's own knowledge.
- Open **Sources** to let the assistant read the manual, the AIMMS checkout, GitHub or a
  configured Overleaf project. See [source access and credentials](AI-Interface.md#the-dialogue-in-the-gui).
- Choose **Guide me** to highlight a command. Click the highlighted command for the next step.
- To review a change before applying it, choose **Propose changes**, then **Do it for me**.
  Review the changes in Settings and choose **Accept** or **Reject**. The other choices
  let you approve each step, approve a plan or allow autonomous actions. **Stop** interrupts
  the pilot and **Undo All** restores its document edits.

### Apply a boundary condition to faces

1. Expand the component in **Model Builder**. Select its physics, for example **Heat transport
   in solids**. Open **Boundary conditions** in Settings, or right-click the physics (or press the arrow at the right of its row) and choose
   a condition. **Boundary Conditions…** at the foot of that menu opens the same list.
2. Choose one or more faces or a boundary selection. For a drawn solid the part appears in the Graphics window as
   soon as the boundary conditions open (2.1.40): the faces of the physics' conditions are colored, each named with its
   color under **Conditions on the Part**. Click a face to add it; click it again to take it out. Faces can also be
   chosen from the list. One name can represent several faces. Click the × on a name to remove it.
3. Enter the values in the displayed units or use a compatible function where supported.
   Choose **Apply to faces**. The new condition appears under its physics. Select its
   settings to edit it later. **Undo** removes the condition and any group the edit created.

To change the faces of a condition already made, select its node: its faces are blue among the other conditions'
colors. Click faces to add or remove them and press **Save faces**.

On a shared part you can prescribe **Temperature** of `400 K` on an end face under heat
transport, then choose **Solid mechanics → Pressure** and apply `1000 Pa` to both ends.
Each physics keeps its own conditions, even on the same faces. A volumetric heat source
belongs to a domain and remains available through the component's condition editor.

![The pressure editor on two end faces, with Ask AIMM4LIFE open](../media/docs/wiki/images/gui_assistant_boundaries.png)

| Physics | Face conditions |
|---|---|
| Heat transport in solids | Temperature, heat flux, convection, radiation, surface energy balance |
| Solid mechanics | Displacement, traction, pressure |
| Layered shell and boundary elastostatics | Displacement, traction |
| Species transport | Concentration, recombination, flux |
| Laminar flow | Velocity component, periodic pair, free boundary |

## Physics examples in the GUI

Open a new or existing project and choose **Physics → Add Physics Example…** from the menu
or ribbon. Search by problem, input or output, or filter by component. Select an example to
inspect its physics, inputs and outputs. **Add to project** adds a component, its simulation and
a dataset in one edit. It also adds any materials, conditions, functions and plot the example uses.
The simulation runs only when you choose **Compute simulation**.

- For a point calculation, search for **Mixed electrode potential**. Choose **Add to project**,
  set **Potential** to `0.4` V and choose **Save inputs**, then **Compute simulation**.
  The electrode potential under **Latest results** should read 0.4 V.
- For a time history, add **Heat in a receding wall**. In **Find an input**, enter
  `recession`. Set **Recession rate** to `0.00002 m/s`, save and compute. The surface
  position reaches 0.0000001 m at 0.005 s. The plot uses the positions from the saved run.

Edit list entries and records in their fields, or choose **Edit JSON** to add or remove entries.
**Discard changes** restores the saved inputs. **Undo** and **Redo** work on saved edits.
A repeated example gets its own names and leaves the earlier simulation intact. To add just
one interface to a component you already have, choose **Add Physics Interface…**.

The 40 examples cover 32 physics interfaces. A missing provider is identified before you add
the example. Computing requires the corresponding solver. Thirty-five examples include plots.
All examples report numerical results with a **Run summary**. For long arrays, the display
gives the shape and the first and last values.

## Grain networks, dislocations and cracks in a document

A version 3 component selects the representation in the table. The version 2
encoding is `network` for the graph, grid and plane cases and `depth_profile`
for the growth law. A study runs the same compiled implementation as the
corresponding application. Install that application when using its bindings.
The run records it in `implementation_provider`.

| Version 3 component | Interface | Controls and results |
| --- | --- | --- |
| `graph` | `microstructure_evolution/boundary_network` | Set `grains`, `seed`, `spacing`, `end_time` and `samples`. The planar network retains its final vertices, segments and adjacent grains. The length history counts each shared boundary once. |
| `grid` | `microstructure_evolution/lattice_grain_growth` | Set `dimension`, `size`, `grains`, `seed`, `march_seed`, `method`, `end_time` and `samples`. Inspect the initial and final labels, grain count, events and energy. |
| `graph` | `microstructure_evolution/discrete_dislocations` | The Frank–Read source takes `steps`, `temperature` and `resolved_shear`. The arrays hold the final network and the histories of speed and plastic distortion in reduced units. |
| `plane` | `damage_mechanics/crack_network` | The stationary reference disk study takes `steps`, `load_margin` and `network_sheet`. Read the workbook used for the run, total length in metres, tip and segment counts. |
| `line` | `damage_mechanics/crack_growth_law` | Set `initial_length`, `temperature`, constant `intensity`, `law`, its `parameters`, `maximum_step` and the observation `times` in seconds. |
| `grid` | `microstructure_evolution/phase_field` | Use `PERIODIC` and `TIME` for periodic grain growth in benchmark units. The same interface on a solid uses the tetrahedral settings. |

All but the disk use a time-dependent step. Use `INPUT` for the controls in
the first five rows. This version 2 example saves six periodic grain maps.

```yaml
aimms_document: 2
name: periodic_grains
components:
  - id: grains
    kind: network
    physics:
      - id: field
        model: interface:microstructure_evolution/phase_field
        options:
          PERIODIC: {dimension: 2, cells: 64, grains: 30, seed: 1, method: threshold_dynamics}
          TIME: {end_time: 40, time_step: 4, outputs: 5}
studies:
  - id: growth
    steps: [{physics: [field], type: time_dependent}]
```

Read `labels` in `fields.npz` for the full maps. The solver also records the grain
count and free energy at the sample times. The runnable checks are in
`validation/tests/physics/test_document_remaining.py`.

## Line studies in a document

Use a `line` component in version 3 or a `depth_profile` in version 2. Use a
time-dependent step for the four marches and a stationary step for a depth tally.
The following version 2 physics node starts with a uniform temperature. Give
`wall` a density, thermal conductivity and specific heat.

```yaml
id: column
model: interface:heat_transport/layered_columns
material: wall
options:
  INPUT:
    temperature: 350 K
    wall_temperature: 350 K
    thickness: 0.001 m
    cells: 16
    time_step: 0.001 s
    steps: 5
    output_stride: 2
    recession_rate: 0.00001 m/s
```

The last saved profile is at 0.005 s. The surface has receded 50 nm.
For a cylindrical wall add `geometry: cylindrical` and a positive `inner_radius` in metres.

| Interface | Inputs under `INPUT` |
| --- | --- |
| `microstructure_evolution/sharp_interface` | Give `phases` from oxide to substrate with names, oxygen ratios, diffusivities and the interface limits. Set `surface_total`, `depth`, `cells`, `seed_thickness`, `maximum_step` and `times`. |
| `mass_transport/multicomponent_diffusion` | Give the independent fractions in `bulk`, `molar_volume`, `cells`, `first_step`, `times` and `exposures`. Each exposure has a duration, parent diffusion matrix and surface composition. The last component is dependent. |
| `kinetics/scale_growth` | Give `temperature`, `times`, `maximum_step` and `law` with cubic and two linear Arrhenius records, transition gains and oxide conversion factors. A heat flux requires oxide conductivity. |
| `radiation_transport/charged_particle_transport` | Assign the density in kg/m³. Give incident `energy` in MeV, `angle` in degrees, `thickness` in metres, `histories`, `seed`, `bins` and `medium`. The kernel uses excitation and threshold energies in MeV, scattering length in g/cm² and removal rate in inverse cm. |

The runnable cases in `validation/tests/physics/test_document_lines.py` give the full
nested records. Observation times are in seconds, in increasing order.

## Network studies in a document

Use a stationary study with a `graph` component in version 3 or a `network` in version 2.
A block takes these five design table lengths in millimetres. The channel runs use a
Kelvin block with cell walls. The default flow direction is from the low to the high
x face. This example gives the physics node in version 2.

```yaml
id: pores
model: interface:fluid_flow/channel_network
material: water
options:
  INPUT:
    design: {cell_size: 1, strut_diameter: 0.1, length_x: 1, length_y: 1, length_z: 1}
    axis: x
    inlet_pressure: 1 Pa
    outlet_pressure: 0 Pa
```

Give `water` a density of `1000 kg/m^3` and a viscosity of `0.001 Pa s`.
The flow is about 1.04808e-5 kg/s. Arrays `tail`, `head` and `mass_flow` give the
orientation and signed rate of every channel. The summary identifies the reservoirs.

| Interface | Additional inputs |
| --- | --- |
| `heat_transport/heat_transport_in_fluids` | Give the material a specific heat. Set `inlet_temperature`, `wall_temperature` and `conductance` in W/K per cell. |
| `mass_transport/wall_mass_transfer` | Give `inlet_fraction` and `wall_fraction` by mass, and `conductance` in kg/s per cell. Both transfer studies can take `mass_flow` in channel order in place of the pressure settings. |
| `heat_transport/conduction_network` | Set `hot` and `cold` in K, with thermal conductivity, density and specific heat on the material. Use a finite block. |
| `solid_mechanics/beam_network` | Set `strain` and `increments`. Give the material an elastic modulus, Poisson ratio and yield strength. The elastic law and a fiber section are available. |
| `damage_mechanics/member_failure` | Supply the beam properties and tensile strength, plus `weibull_modulus`, `reference_volume` in cubic metres and `seed`. Read the number broken and the avalanche count at each step. |

For `solid_mechanics/particle_contact` use `particles` in version 3. Omit the design
table and give `radii` in metres, `pairs` as zero-based particle indices and `overlaps`
in metres in pair order. The default is Hertz contact with one elastic material.

## Point studies in a document

Use a `rate_system` component in version 3 or a `material_point` in version 2.
Set the physics options under `INPUT`. Temperatures are in K and absolute pressures in Pa.
All steps are stationary except the time-dependent reaction system. For example, this
version 2 document solves for the potential at which the two partial currents cancel.

```yaml
aimms_document: 2
name: free_surface
components:
  - id: surface
    kind: material_point
    physics:
      - id: electrode
        model: interface:kinetics/electrode_kinetics
        options:
          INPUT:
            temperature: 298.15 K
            area_fractions: [0.5, 0.25]
            reactions:
              - {kind: linear, reference_potential: 0.1, polarization_conductance: 2}
              - {kind: linear, reference_potential: 0.5, polarization_conductance: 6}
studies:
  - id: equilibrium
    steps: [{physics: [electrode], type: stationary}]
```

The potential is 0.34 V. Give `potential` to evaluate the current at an imposed voltage.

| Interface | Inputs and outputs |
| --- | --- |
| `thermodynamics/phase_equilibrium` | Give the evaluator register in `description`, `moles` by element, `temperature` and `pressure`. Read phase amounts, site fractions and chemical potentials. |
| `thermodynamics/equilibrium_maps` | Use the same register and amounts with `low`, `high` and `step` in K for a property diagram at 100000 Pa. The summary distinguishes the two sides of a transition. |
| `thermodynamics/gas_equilibrium` | Give NASA CEA `reactants` and mass `weights` in the same order, `pressure` and either `temperature` or `enthalpy` in J/kg. |
| `thermodynamics/aqueous_speciation` | Give `totals` by element in mol/kg of water, `temperature` and `pe`. Omit `ph` for charge balance. Uses LLNL through IPhreeqc. |
| `kinetics/reaction_system` | Give `initial` densities by species, `volume` in cubic metres, `seed`, `trajectories`, `times` in seconds from zero and `channels` such as `[{reactants: [A], products: [B], rate: 1}]`. Read counts and densities by time, trajectory and species. |
| `kinetics/surface_reactions` | Give a balanced global `mechanism` and gas `mass_fractions` by species. For `law: volatilization` supply a material with `vapor_pressure`, `molar_mass` in kg/mol and `vapor_partial_pressure` in Pa. |

## Surface mechanics in a document

Use a stationary study on a meshed solid. In version 3 the component can also use
`boundary_surface` or `shell` with the solid geometry and its mesh sequence.
The module is `solid_mechanics`. Read Young's modulus and Poisson ratio from a document
material at `PROPERTIES.temperature` in K.

- `elastostatics_boundary` uses all outward triangles. Apply `fixed_displacement` and
  `traction` conditions on named faces. Specify `held` as the axes to hold, for example
  `xy`. Unspecified tractions are zero. Set `SOLVER.solver` to `direct` or `iterative`
  and `INTERIOR.points` to a list of interior coordinates in metres. The VTU shows the
  averages on the triangles. The arrays retain each collocation value.
- `layered_shell` uses the faces in `SECTION.selection` or the full exterior. A support
  on an adjacent face holds the common edge. Use `held: xyz` and `rotations: xyz` for
  a clamp. Traction in Pa acts on shell faces. The shell can use a single material
  and thickness, or a stack of document materials from inside to outside.

For example, the following options heat a two-layer patch by 50 K. Each material must
supply its thermal expansion coefficient in 1/K.

```yaml
SECTION:
  section: layered
  selection: slab.top
  layers:
    - {material: backing, thickness: "0.0006 m"}
    - {material: coating, thickness: "0.0004 m"}
THERMAL_STRAIN: {source: uniform, temperature_change: "50 K"}
```

## Transport in a document

For a dry wall, add `surface: dry`, `supply_flux` in kg/m^2 s, `liquid_heat_capacity` in J/kg K
and `seepage_temperature` in K to a `surface_energy_balance` condition. The wall uses
`film_emissivity`. Supply zero suppresses evaporation. For either surface, set
`vapor_pressure_material` to the name of a document material with a vapor pressure fit.
The boiling point still supplies a diagnostic. The summary gives the number of evaluations
outside the record on each boundary.

For a periodic channel, use a single condition on two translated selections with identical
triangulations. Leave both ends free of additional conditions and drive the flow with a body force.

```yaml
- id: ends
  type: periodic_pair
  selection: slab.side_3
  settings: {partner: slab.side_1}
```

A species document can set `TRAPPING.law` to `saturable` or `dilute`. Specify the density in
mol/m^3, capture in m^3/mol s and release in 1/s. The `recombination` condition takes a
`coefficient` in m^4/mol s. The reported amount includes mobile and trapped species.
A coupled reactions node can generate its rate from event stoichiometry. This example
produces two molecules per source event and removes two per binary event.

```yaml
RATE_LAW:
  kernel: generated
  channels:
    - {reactants: 0, products: 2, coefficient: "0.1 mol/m^3 s"}
    - {reactants: 2, products: 0, coefficient: "0.3 m^3/mol s"}
```

Trapping, surface recombination and binary loss use lumped mass and exclude advection.
On tetrahedra, `INTERFACE.form: grand_potential` uses the double well and requires
`SOLUTE.molar_volume`, `initial_composition` and a reference composition, curvature, energy and
diffusivity for each phase. One-sided antitrapping requires zero solid diffusivity.
Choose explicit or semi-implicit solute transport. The phase step is explicit in either case.
The saved fields include composition and chemical potential. The summary reports the largest
change in the closed system's solute inventory and how many nucleation sites fired.

## Use ParaView on a Mac

Install [ParaView](https://www.paraview.org/download/) in Applications. If you use Homebrew, run
`brew install --cask paraview`. In the AIMM4LIFE desktop application, open **Results → ParaView**.
Settings shows the application path. Select a completed run or an export, then a file. For example, choose
`solid.vtu` for a solid result or `temperature.pvd` for a heat history. **Refresh results** updates this list.

- **View in Graphics** reads the surface with ParaView and displays it inside AIMM4LIFE. The initial view uses
  the last saved time. Select a field, a saved time and, for a vector, its magnitude or a signed component.
  Click **View in Graphics** again to apply your choices. The menu distinguishes point values from cell values.
  Use **View settings** to adjust the colour range, camera and edges or save a PNG.
- **Open in ParaView** opens the selected file in a separate Mac window. Click **Apply** in ParaView if
  prompted. Use the pipeline for slices, volume filters, animation, tables and export. The full application
  also handles files that are too large for the in-app view or have no surface.

Both actions use saved results. You can inspect an existing run without repeating the solve. If the installed
application has no `pvpython`, use **Open in ParaView**. The Mac controls require the desktop app.

## Plot solid fields on the undeformed or deformed geometry

Select **Solid mechanics** in Model Builder. Under **Surface plot**, choose the simulation
if several use this physics. Open **Field** to choose a quantity. The same controls appear
under the physics options, at **Add Plot** in the menu of **Results** and when selecting a solid surface plot.

| Field group | Quantities | Units |
|---|---|---|
| Stress | von Mises stress and xx, yy, zz, xy, yz, xz | Pa |
| Total strain | Equivalent strain and xx, yy, zz, xy, yz, xz | Dimensionless |
| Displacement | Magnitude and signed x, y, z components | m |
| Material history | Equivalent plastic strain, equivalent creep strain, damage | Dimensionless |

Select **Undeformed** for the reference geometry or **Deformed** to move the displayed
nodes by the displacement at the selected state. A scale factor of 1 shows the computed
motion. Choose a preset or type a nonnegative factor, for example 50 to magnify small
motions. This leaves the scalar values and the solved mesh unchanged. **Saved state**
defaults to the last state. Use **By index** to select another state, starting at zero.

**Plot field** draws a preview from the saved simulation. **Add to Results** creates a plot
and a dataset if needed. Use **Save plot** on an existing plot to update its settings.
**View settings** opens the colour, camera and image controls in the VTK viewer.
The plot title gives the displayed geometry and scale. Existing solid continuum runs with
the mesh, stresses and displacements in `fields.npz` work without repeating the solve.

The three off-diagonal strain choices are tensor shear components, half the engineering
shear strains. Equivalent strain is the square root of two thirds of the squared norm of
the deviatoric total small strain. It includes the total displacement response and differs
from the accumulated equivalent plastic strain. Element stresses, strains and invariants
are averaged to vertices using undeformed element volumes. A nodal colour legend can
therefore show a lower peak than the maximum element stress in the run summary.

## Solid mechanics in a document

For a ramp followed by a hold, define a ramp function `pull` with argument `t` in seconds and output in Pa.
Set the traction component on the loaded face to `pull(t)`. Choose a time-dependent study, put the end
time in `TIME.end_time` and set `LOAD.steps` to the number of equal increments. For example, a ramp to
10 MPa over 2 s with a 5 s end time and five increments gives 5, 10, 10, 10 and 10 MPa. This is a
quasi-static load history. The solver omits inertia.

- For orthotropy, enter the three Young moduli along axes 1, 2 and 3 and the shear moduli and Poisson
  ratios in the order 12, 13, 23. The three rows of `ELASTICITY.axes` give the material directions.
  Uniform heating uses three directional expansion coefficients.
- For power-law creep, enter one exponent and one log base 10 coefficient per term in Pa and seconds.
  The yield strength corresponds to the specified offset strain. The results separate plastic and creep strain.
- For the dislocation-density law, give the point parameters in `DISLOCATION.parameters`. Damage is
  frozen by default. Enabling it requires the five damage constants and a choice of driving stress.
- Generalized plane strain ties the two end faces normal to z. Choose strain or resultant separately
  for axial extension and the two curvatures. Use the thermo-viscoplastic solver for this condition.
- To use a pressure record, put the `aerothermal_surface_load/1` record in `LOAD.surface_load`.
  Set the pressure condition's `station` to the zero-based index. Give only one pressure source per face.

The fields file records solved times in seconds. For the thermo-viscoplastic solid, `accepted_times_s`
also records increments introduced when the solver subdivides a step.

## A document

```yaml
aimms_document: 2
name: eurofer97_773K
parameters:
  T: {value: 773.15, unit: K}
components:
  - id: point
    kind: material_point
    physics:
      - id: cd
        model: microstructure/mean_field_cluster_dynamics/eurofer97
        options: {PHYSICS: {cascade: fusion}, SOLVER: {timeout_s: 3600 s}}
studies:
  - id: smoke
    preset: smoke
    steps: [{physics: [cd], type: time_dependent}]
    sweep: {parameter: T, values: [673.15, 773.15], unit: K}
```

- **Options** are grouped by the dictionaries of the model's driver (`PHYSICS`, `SOLVER`, ...), the same names as
  in its notebook. An option not written takes the driver's default through the preset (`smoke`, `reference`, ...).
- **Quantities** carry the engine's units (`"3600 s"`, `{value: 773.15, unit: K}`), and must be in the unit the model
  declares: units are compared, never converted.
- **Parameters** may be expressions of other parameters (`"T + dT"`), in a small language of arithmetic and
  elementary functions; nothing else is evaluated.
- **Studies** have one or more steps (MB-3b), run in order, with an optional sweep of one parameter or an ensemble of
  seeds. A step that lists several physics is a coupled step (below); a step may end at a quantity its model declares
  (`until`, for example `dose / dose_rate` for cluster dynamics). Documents of format 1 are migrated on load.

## Version 3 of the document

Since Version 2.0.46 (AIMMS 2, stage R22) a document may be written in version 3
(`aimms_document: 3`, `model_builder/document/interface_nodes.py`, schema `model_builder/schemas/interface_document.json`):

- a **physics** node is a physics interface: a physics module and one of its declared interfaces
  (`module: heat_transport, interface: heat_transport_in_solids`), or an application
  (`module: application, application: <class>/<model>, interface: <model>`);
- a **component** states its representation (`rate_system`, `line`, `plane`, `solid`, `shell`, `graph`, `particles`,
  `grid`, `boundary_surface`, ...) and holds typed **discretizations** (`mesh`, `graph`, `grid`, `boundary_elements`);
- a **simulation** (version 2's study) holds its **solver configuration**: the solver, the strategy, the time
  integration and the run mode of each coupling (`"<from> -> <to>"`); a **coupling** names its kind and adapter;
- **definitions** (parameters, functions, shared selections), **materials**, **scales** and **scale links** (the links
  of `aimms/multiscale/scale_links.yaml`).

Every version 2 document migrates to version 3 without loss (`io.to_interface_document`) and is lowered back
(`io.to_compile_form`); version 2 stays the compile form through 2.0.x, so the two forms of every tracked document
compile to the same jobs byte for byte. Since 2.1.29 all 32 built interfaces have document runners.
The examples above give the supported representations and settings. Each physics interface's
contract is generated from its module's `declaration.yaml`, each application's from its `physics.yaml`.

## Couplings

A component may hold several physics and the couplings between them (`multiphysics`), run through the
[internal interfaces](Internal-Interfaces.md) of 0.4.0. Each coupling names an output and an input port, the adapter
when the payloads differ, and its run mode: `synchronous` (`scheme: staggered` or `iterated` with a `tolerance`) or
`asynchronous` (`max_lag`, in coupling steps). A physics may publish a recorded result instead of running
(`recorded`), or run and publish one port from a record (`recorded_outputs`); each physics of a chain may take its
own `preset`. `model_builder/examples/eurofer97_dd_material_point_chain.aimms` is the chain cluster dynamics ->
discrete DD -> material point; run from the document it equals the same chain run through the ports, bit for bit.

```yaml
  multiphysics:
  - {from: cluster_dynamics.loop_distribution, to: dislocation_dynamics.initial_loops,
     adapter: size_distribution_to_discrete_loops, mode: synchronous, scheme: staggered}
studies:
- id: chain
  steps: [{physics: [cluster_dynamics, dislocation_dynamics, material_point], type: time_dependent}]
```

The check binds every coupling (ports, payloads, adapters, the rules of feedback loops), reads adapter settings in
the units the adapter declares, and names any physics left out of every coupling.

## Geometry, selections and conditions

A component of kind `mesh` takes a mesh of the library (`{type: library_mesh, name: zircaloy/cube_200nm}`); one of
kind `network` a generated network (`{type: generator, name: voronoi, settings: {grains: 60}}`). Selections name
sets of entities: `all`, `labels` of the mesh (checked against its region tags and physical groups), the `exterior`,
or a set the model defines (`named`). Conditions are the loads, histories and boundary conditions a model declares:
`strain_controlled_cycles` of the material point, `irradiation` and `anneal` of zircaloy, `anneal` of the grain
networks. Each model's `physics.yaml` says which features and conditions it takes, which
selections each acts on, and which driver option each setting sets; so a document's geometry and conditions become
the same options a user could set by hand, and the physics does not change. An option set both ways is refused.

## Results

```yaml
results:
  datasets: [{id: runs, study: seeds}]
  plots:
  - {id: strain, dataset: runs, x: index, y: taylor.applied_strain, per: seed}
  exports:
  - {id: table, type: csv, dataset: runs, observables: [taylor.applied_strain]}
```

A dataset is the latest completed run of each point of a study; runs of another computation (an edited physics,
condition or parameter) are stale and left out, while adding a plot leaves them current. Observables are addressed
`<physics>.<observable>`, as `physics.yaml` declares them. `m.results.make()` renders the plots headless with
matplotlib (a PNG and the JSON of each plotted series) and writes the exports (CSV, HDF5, and VTU or VTKHDF for
fields on nodes) into `<projects>/<project>/results/<UTC>_<commit>[-dirty]_<document>/`, with provenance. Results are
recomputed from run records and never change them.

**Scene exports (1.7.1).** A model that declares `scene_exports:` in its `physics.yaml` (the scene adapter, a module
under the model's folder, and the animation whose kept states it reads) can have a run's kept states exported as a
USD scene stage for the rendered animations: `make_scene_export(run_directory, project, model)` of
`aimms/results/scene_exports.py` (since 2.0.7; `model_builder/results/` before, an alias through 2.0.x), beside `make_animation`, writes
`<projects>/<project>/results/<UTC>_<commit>[-dirty]_<document>_scene/` with the stage in `scene/`, the adapter's
measurements of every state and the provenance (the hash of every file of the run it read, the run's commit, the
stage's hash). Brittle fracture is the first model (Version 1.7.1, [Geometry-IO](Geometry-IO.md)). It is
a function for now; the session's operation and the GUI form come with the plan's stage V8.
Since 1.7.2, `make_scene_export(..., volumes=True)` also writes the adapter's volumes (its optional
`scene_volumes`, `display_volumes` and `volume_diagnostics`) with the compiled sparse-volume writer, and records the
libraries' versions; `project` is the project folder itself (the visualization plan's are
`<projects>/visualization/<model>/`).

Since 1.7.5 a grain map of a state (`VoxelLabels`) is written with volumes as an Int32 grid of its labels too
(`label_volumes`), beside the surface of its boundaries.

**Rendered animations (1.7.3).** `make_rendered_animation(scene_directory, project, tier="preview" | "final")` of
`aimms/results/rendered_animations.py` (since 2.0.7) renders a scene export into a movie: the preview with OpenUSD Storm
(`usdrecord`, found by `OPENUSD_ENV`), the final movie with Blender Cycles (`AIMMS_BLENDER`), both through one render
view of the stage's cameras and as their own processes. The frames follow the animation standard (30 s at 30 fps;
frame k shows state floor(k n / F); a turning view 0.4 degrees a frame), the caption (the state's time and index, the
exaggeration factors, the renderer and its settings) is burned in, and the results directory
`<project>/results/<UTC>_<commit>_<document>_<tier>_render/` holds the movie, its still, the EXR frames (final tier) and
the provenance (renderer, version, device, samples, seed, the scene's hash). The movie is read back and every frame
decoded to the state it shows; a movie off the plan is refused. A model's look is its adapter's `render_look` and
`render_caption` (Version 1.7.3). A function for now; the GUI form and the AI tool are stage V8.

**Value clips and discrete DD (1.7.4).** `make_scene_export(..., clip_states=n)` (or the adapter's `CLIP_STATES`)
writes a long series in value clips, and an adapter's `stage_metadata(run_directory)` adds its own entries to the root
layer. Discrete DD is the second model with a scene export (`dislocation_network`, clips of 50 states) and a rendered
movie (Version 1.7.4).

## Host exports

An export may carry a material point to a finite-element host instead of reading a dataset (MB-3a). It names the
physics, and needs no run: the law's parameters are the driver's, under the document's options and conditions.

```yaml
results:
  exports:
  - {id: abi, type: c_abi_model, physics: law}
  - {id: comsol, type: comsol_external_material, physics: law, settings: {temperature: 823.15}}
  - {id: table, type: tabulated_law, physics: law, settings: {temperatures: [773.0, 873.0], rates: [1.0e-05, 0.01]}}
```

`c_abi_model` writes the C ABI's model file with the built library; `comsol_external_material` the External
Material's parameter array and state size with its library; `tabulated_law` the flow stress on the grid as ABAQUS,
ANSYS and COMSOL tables ([external interfaces](External-Interfaces.md)). The example
`model_builder/examples/eurofer97_material_point_host_exports.aimms` exports the locked parameter set: its exports
reproduce the locked references of release 0.5.0.

## Undo, redo and diff

Every edit through the API is journaled and undoable: `m.undo()`, `m.redo()`. `m.diff(other)` lists the changes to
another document by path, and `m.stale_studies(other)` names the studies whose runs the changes invalidate.

## In a notebook

With the extra `widgets` (`pip install aimms[widgets]`), `ModelPanel(m)` (`model_builder.widgets`) shows the model
tree, a settings form for the selected physics or condition, generated from `physics.yaml` alone, and buttons for
check, undo, redo, run and results. A change in a form goes through the API, so it is journaled and undoable.

## `physics.yaml`

Beside every model with a driver, `physics.yaml` states what a user may set: every option of the driver with its
default, its type, its choices, its unit (`x-unit`) and whether it is advanced (`x-advanced`); the kinds of
component and study the model runs on; its presets; and its observables, with the file and key of each in a run
directory. Since MB-2 it also declares the geometry features, selections and conditions the model takes
(above); since MB-3a every model with a driver declares them, or says in `no_conditions` what sets them instead, and
every unit is made of symbols the model builder defines (`UNIT_SYMBOLS`). The notebook panel's forms and the MCP
server's `describe_model` are generated from it, and so are the GUI's (MB-4). A test keeps it equal to the driver: every
option declared, with the driver's default, and every preset admitted.

### A solid model as a geometry feature (release 1.4.5)

A component's geometry feature has one of three kinds: `library_mesh`, `generator` and, since 1.4.5, `solid_model`,
a part made by a feature sequence of [`geometry/solid_modeling`](Geometry-Solid-Modeling.md). Its `name` is the part's
(free text) and its settings hold the sequence: `sequence` (the sequence document inline) or `file` (its YAML or
JSON file, absolute or relative to the projects folder), exactly one of them, with the optional `result` (the
feature whose body is the part; the last by default) and `linear_deflection` (the viewer's). A component takes one
solid model, on a mesh or a network component, and not beside a library mesh. The document's version stays 2.

- **Check and compilation** read the sequence and check it against `model_builder/schemas/geometry_sequence.json`
  without loading a kernel; every problem names its node
  (`components.<id>.geometry[<k>].settings.sequence.features[2].distance: ...`).
- **What a model receives** is what its `physics.yaml` maps under `geometry.solid_model`: `sets` (options the
  feature fixes) and `settings`, any of `file`, `sequence`, `hash`, `name`, `result` and `length_unit`, each to an
  option of the model (at least one of `file` and `sequence`). No driver is changed. No model declares it in 1.4.5;
  a model without the declaration refuses the feature ("takes no solid model").
- **Provenance**: every run of a physics whose component holds a solid model has `solid_models` in its
  `provenance.json` (the feature's name, the sequence's name, hash and length unit, the body's feature, the file's
  path), whether or not the model maps the hash.
- **The viewer** (`view_geometry`) draws the part: the kernel's triangles as polydata, one choice per named face
  group (`selection: {entity: "boundary", labels: [<name>]}`). This is the only place where the model builder builds
  a part. Until the named faces of a part are mesh labels (stage C5 of the solid modeling plan) the document's check
  refuses such a selection, with the reason; the node's settings have no generated form in the GUI yet.
- In Python: `model.geometry("solid_model", "bracket", sequence=sequence)` or `file="my_project/inputs/bracket.yaml"`.

See Version 1.4.5.

## From a document to runs

1. **Resolve**: evaluate parameters; read each quantity in the declared unit; expand sweeps and ensembles.
2. **Check**: identifiers, models, component kinds, study types, presets, options against `physics.yaml`;
   couplings, geometry, selections, conditions and results nodes. Every problem is reported with its node and
   setting, before anything runs.
3. **Compile**: one job per study point; one coupled job per coupled study.
4. **Run**: each job calls the model's driver in a worker process, as the notebook does, with its output under
   `<projects>/<project>/runs/<UTC>_<commit>[-dirty]_<tag>/`, which also holds `resolved.aimms` (the
   frozen, fully resolved document), `status.json` and the document's hash in `provenance.json`.

## The GUI

Since Version 0.5.18 (MB-4a) the model builder has a GUI in the browser, `gui/`: build it once with
`cd gui && npm ci && npm run build` (Node.js 24) and open the address `aimms serve` prints. The tree shows the
document's nodes; each opens a form generated from the document's schema, a physics' options from its model's
`physics.yaml` (with units, and the advanced options on request), a condition's settings from the options its model
maps them to. Check, Run (with the job's progress and Cancel), Undo, Redo and Make results are the server's
operations; the plots are drawn from the series the results pipeline writes. A document built in the GUI is the
document the Python API builds.

Since Version 2.0.46 the tree follows version 3: Definitions (Parameters), Materials, each
component with its representation and its Discretization, Simulations with their solver configuration, and Results;
**Add Physics…** in a component's menu lists the physics interfaces valid for its representation (the server's
`list_physics_interfaces`) and adds the chosen application or module interface.
If an interface is disabled, the list names the component type to use or the missing solver.
For example, the planar boundary network runs on a `graph` component. The periodic phase field
requires the grain growth application on a `grid`. Its finite element solver on a `solid` works independently.

The sketch toolbar's **Grid** checkbox shows or hides a grid anchored to the sketch origin. Its divisions adjust as
you zoom, and the toolbar shows their spacing in the sketch's length unit. The choice is remembered on this machine;
showing or hiding the grid changes no sketch entities or constraints.

Since Version 2.0.53, **Snap to grid** controls placement independently of grid visibility; **Spacing**
sets an explicit interval (blank means automatic). **Object snaps** finds existing points, centers, midpoints and
the origin. **Tangents** previews exact contacts on circles, arcs, ellipses and splines. Circular contacts create
persistent tangent relations; ellipse/spline contacts are labeled placement only. Hold **Alt** to bypass snapping.
The **trim**, **extend** and **split** tools operate by clicking a segment, with finite line/arc/circle boundaries;
trim can also turn a circle into an arc. The **rectangle** tool makes a closed horizontal/vertical loop. Select
geometry and use **Operations** for the existing dimensions, fillets, chamfers, offsets, mirrors and patterns.
**Relations and dimensions** permits explicit removal of records that block a protected edit. Undo/redo includes
these edits. Grid placement creates no fixed constraint or driving dimension.

Since Version 2.0.47 (AIMMS 2, stage R17g) a component has a **geometry node** and a **mesh node**
(version 3's `Geometry` and a `mesh` discretization with its `sequence`; in version 2 one `solid_model` geometry feature
with the settings `sketches`, `selections`, `suppressed` and `table`, and a mesh entry with `sequence` or
`sequence_file`). *geometry node* (or *+ geometry node*) under a component opens the geometry panel: the feature list
with each feature's type, status (built, failed with its error, not built after a failure, suppressed) and its
actions (move up and down, suppress and restore, edit as JSON, remove), *Rebuild*, a form for a new feature generated
from its type's schema (a row is a name, or JSON such as `{"row": "t", "factor": 3}`), the sketches (added from a sketch
file, which the sketch canvas writes), the named selections, the mesh node's operations (a form per type), *Build the
mesh* and *Export* (STEP with the names, Gmsh 4.1, VTK; a file of the projects folder only). The mesh is drawn on the
solid, colored by region or by quality (each element's smallest scaled Jacobian), and every view has its opacity and a
cut plane. Since 2.0.51 the mesh's element edges are visible over its colored faces, including a mesh with a single
region. CAD views show geometric edges without exposing their tessellation. The document compiles to the same meshed component as the same sequences in Python
(`model_builder/compile/meshed_components.py`).

*View component* (since Version 0.5.21) draws the selected component in 3D (vtk.js): a library
mesh's boundary, or the network its model draws (the printed lattice). A click proposes the selections at that spot,
and *Add selection* writes the one chosen into the document. *Resume* continues a cancelled march where it
stopped: since 1.0.56 the zircaloy B1 march (before, the zirconium march, retired then). A contract's `resume` names the
option that takes the interrupted run, and with `checkpoint` the glob of its checkpoint files, of which the pipeline
passes the latest (`CHECKPOINT.resume_from`, `checkpoints/checkpoint_*.arrows`); a checkpoint is written atomically
(`interfaces/internal/arrow_ipc.py`), so a cancelled job never leaves a truncated one. The resumed march equals the
uninterrupted one bit for bit (`validation/tests/model_builder/test_resume.py`). *Export as Python* shows the code that rebuilds the document (0.5.20).

### Mouse and keyboard

Since Version 2.0.37 (AIMMS 2, stage R17h) the 3D view and the sketch canvas work with the mouse as
standard CAD software does. The mapping is a preset chosen under *Mouse* below the view (kept in the browser's
storage, never in a model document); each was checked against its program's published documentation:

| Preset | Rotate | Pan | Zoom | Select | Menu |
| --- | --- | --- | --- | --- | --- |
| SolidWorks (default) | middle drag | Ctrl + middle drag | wheel, Shift + middle drag | left click | right click |
| COMSOL | left drag | right drag | wheel, Ctrl + wheel, middle drag | left click | right click |
| Onshape | right drag | middle drag, Ctrl + right drag | wheel | left click | right click |
| Fusion 360 | Shift + middle drag | middle drag | wheel | left click | right click |

The view rotates about the point under the cursor (else the drawing's centre), zooms about the cursor and never past
the near plane. In every preset: **F** fits (also *Fit*, and SolidWorks's middle double-click), **Ctrl+1 to Ctrl+7**
give the front, back, left, right, top, bottom and isometric views (in a browser some of them may be the browser's own
tab shortcuts; the buttons below the view do the same), **Esc** clears the selection, *Perspective* or *Orthographic*
switches the projection, and the triad shows the axes.

A part (a component with a `solid_model` feature) is picked at four levels, chosen under *Select*: any, body, face,
edge, vertex; the entity under the cursor is highlighted, a click selects it, Ctrl or Shift adds, Esc clears. The names
shown are the kernel's (`"<feature>.<local name>"`). In the SolidWorks preset a click shows a **context toolbar** of
what can be done with the selection; a right click shows the full **menu**: *Measure* (areas, lengths, positions,
volume, radii, distances and angles, the kernel's), *Add as selection* (a named face or edge becomes a selection of the
component) and *Sketch on* a planar named face.

The **sketch canvas** (*New sketch* or *Open sketch* in the Geometry group, or *Sketch on* a face) looks normal to the
sketch's plane: rotation is locked, pan and zoom follow the preset. Its tools are point, line, arc, circle, ellipse,
spline and construction; a line drawn near a point, a midpoint, the horizontal or the vertical, or perpendicular or
tangent to the curve it starts from gets that constraint from the server (no point is moved to snap it). The menu of a
selection offers trim or extend, split, fillet, chamfer, offset, mirror, linear and circular patterns, construction on
or off, delete, the constraints that apply and *Dimension*: the kind of a dimension follows where it is placed (above or
below two points or a line: horizontal; beside: vertical; elsewhere: aligned; inside a circle: radius; outside:
diameter). A driving dimension names a row of the parametric design table (*Table*: an existing row of its unit, or a
new row written to the file); a reference dimension, shown in parentheses, is measured. A click on a driving
dimension edits its row and solves again. Entities are black when fully constrained and blue when not; the redundant
or conflicting constraints the solver names are listed. *Undo* and *Redo* (Ctrl+Z, Ctrl+Y) take back a change of the
sketch or of a row's value; *Save* writes the sketch document (`aimms_sketch: 1`) into the projects folder.

Since Version 1.0.3 the window follows COMSOL's scheme: the regions are boxes with title bars
(*Model Builder*, *Settings*, *Graphics*, the messages), the ribbon's groups are tinted boxes with their names under
them (Project, Model, Run, Results), and the main command of each group is the stronger button. Its colors are darker
since Version 1.0.4.

![The GUI at 1280 by 800](../media/docs/wiki/images/gui_window.png)

Since Version 2.0.82 (the GUI plan's stages G1 and G2) the window is **AIMM4LIFE**'s: a title bar with
the product's name and the three M's (multiscale, multiphysics, microstructure, each lit when the open model has such
nodes), a menu bar from which every command is reached, the ribbon's tabs (Home, Definitions, Geometry, Materials,
Physics, Multiphysics, Multiscale, Mesh, Simulation, Results, Assistant), a command search (Ctrl+K) and a status bar.
*Run* is *Compute*, the *Studies* button is *Material Models*, *Data* is *Materials* and *Ask AIMMS* is *Ask
AIMM4LIFE*; the paragraphs below keep the names of the versions they describe. The menu *Material Models* lists the
models by class, category and model, and makes a study from a model's example by a choice alone. The commands, menus
and tabs are data of the model server (`describe_gui_shell`).

![The AIMM4LIFE window at 1280 by 800](../media/docs/wiki/images/gui_window_aimm4life.png)

Since Version 2.0.88 (stages G3, G4's first part and G4b): **Material Models** opens a browser in the
Settings box (Browse by class, category and model; My Studies; Propose a New Model by emulating one). The **Graphics
window** is docked, floating or full screen (`F11`), or in a window of its own for a second monitor (since 2.0.90: the same canvas moves there and back, with its camera and selection). Since 2.0.95 the Geometry menu has **Work Plane…** (a sketch on a coordinate plane offset by a design-table row, a named planar face or three picked vertices), the **Measure** sub-menu (Measure `M`, Distance, Angle, Mass… on the picked entities) and **Build Selected** (`F7`, up to the feature selected in the geometry panel's list); a hole's positions are chosen point by point from the rows. Since 2.0.98 the **Mesh menu** makes the mesh node, sets the global size from nine presets, opens a dialog for every mesh operation (every name chosen from the geometry's lists), shows the operations as nodes of the model tree, builds the mesh and opens a **Quality** pane (statistics and a histogram of the scaled Jacobian). The **Geometry menu** holds every feature of the geometry module:
each opens its dialog, every dimension chosen from the parametric design table's rows, with *Preview* and *Build All*
(`F8`); the design table opens as a sheet; COMSOL's mouse map is the default. **From a Hand Sketch** reads a picture (a
file, the clipboard, the camera or the dialog's drawing pad) through the AI interface into a proposed part: a
parametric design table with a symbol and a default value in every row, and its features. You correct the rows, see
the part, and accept it as the component's geometry node; a value the sketch does not show is asked, never guessed.

Since version 1.0.40 the window takes **voice commands**: *🎤 Command* in the ribbon's AI group, or Ctrl+Shift+Space
(⌘+Shift+Space on macOS), listens; the words are transcribed on this machine (as *Speak*'s) and done: "check", "run",
"cancel", "resume", "undo", "redo", "make results", "animate", "export as Python", "open the app", "open document
*name*", "new project *name* [from example *x*]", "open/close the dialogue", "ask AIMMS *request*", "reset the
layout", "show messages / march progress / run settings", "close the figures / the viewer", "studies", "run study
*name*", "cancel study" and "what can I say". Words that are no command go into Ask AIMM4LIFE's box unsent; only "ask
AIMMS ..." or Send calls the language model. *Spoken replies* (off by default) say the outcome and the end of a job or
a study with a voice of this machine only. The **Studies** group selects a material model first (a drop-down grouped by class, `/studies/<class>/<model>`;
since 1.13.6) and lists its studies: those its contract declares and its **reference simulation** of the catalog
(the case, the scale, the back end and every control with the reference case's value; *Run study* runs the entry's
own program with only the changed values and writes a report, `report.html`, into the project's
`results/<UTC>_<commit>_<model>_report/`, linked when the job ends). The model's declared studies are listed with a form
generated from each study's options (units shown), *Run study* and *Cancel study*; a study's state is in the jobs
line, and when it completes its figures are in the Graphics box and its run directory in Messages. The **Data** group
(1.0.63) opens the materials database: the data sets (fusion, fission, biodegradable metals) and their materials in the
Settings box, a material's fitted properties and its data records (microstructure, creep tests, compilations); a record
opens in the Graphics box as a table, 200 rows a page, with a plot of two of its numeric columns (logarithmic axes and
grouping by a column of text optional). The AI group shows
where the API key was found (masked), or "no API key: aimms-keys set", and whether voice works.

The *Messages* box includes *March progress* for the live audit of each run and *Run settings*
for its provenance. **Ask AIMM4LIFE** accepts speech through *Speak*, displays figures from tool
calls and opens the files they produce.

Since Version 1.0.9 every region is a box with a title bar: the splitters between docked boxes move by
a drag, and the button on a title bar floats the box as a window (moved by its title bar, sized by its corner) or
docks it again, after COMSOL's desktop; the layout is kept for the next visit. *Ask AIMM4LIFE* opens the dialogue with the
[AI interface](AI-Interface.md).

**A model's predictions in Ask AIMM4LIFE** (since 1.19.14): a property asked of a material is answered from its report; a
request that names a model ("what does the mean-field model predict for the creep of EUROFER 97 at 550 C and 200
MPa?") runs that model's study (for the mean-field model `mechanical_properties`: tension, creep, fatigue,
creep-fatigue and their interaction, any or all) with the conditions asked, and the answer shows its figures and its
numbers as the model's predictions, with its parameter set and stated limits.

## Apps, the assistant and reports

Since Version 1.0.5 (MB-5):

- **An app** is a document with an `app` node: the parameters a user may set, the study it runs and the outputs it
  shows. An input's bounds come only with the place they are stated. *Open the app* (the ribbon's App group) shows its
  form; *Run the app* runs a copy of the document with only those inputs set (`<project>/app_runs/`), and its plots,
  tables and report follow when the job ends. A value the app does not allow is refused with the reason.

  ```yaml
  app:
    title: The cyclic law of EUROFER 97 after irradiation
    study: chain
    inputs:
    - {parameter: T, label: temperature, minimum: 773.0, maximum: 873.0,
       bounds_source: "the law's model card, validity.temperature_K"}
    - {parameter: dose, label: dose}
    outputs: [peak_stress, peak_stress_table, law_report]
  ```

- **Ask AIMM4LIFE** takes a request in plain words. With **Propose changes**, a language model edits a copy
  of the document (it can read, edit and check only that copy), and the change opens in the settings pane as a diff
  with *Accept* and *Reject*. The document changes only on *Accept*, as one journaled edit at the revision the proposal was made
  against.
- **A report** (`results.reports`) gathers the document, the runs of its datasets, its plots and its exports into one
  page, written as Markdown and as self-contained HTML beside the results.

## The desktop application

Since Version 1.0.6 the model builder also runs in a desktop window (`gui/desktop/`, Tauri 2): the
window starts the model server of a registered Python and repository, opens the GUI on it, and stops it when closed.
The GUI and the server are those of the browser, unchanged.

```bash
python model_builder/tools/register_desktop.py      # once: this interpreter, this repository and this PATH
cd gui/desktop && cargo tauri build --bundles app    # AIMMS.app; msi on Windows, deb on Linux
```

## The model server: MCP, HTTP and WebSocket

`aimms serve --mcp` serves the model builder's operations to an MCP client, such as Claude Code, over stdio (MB-3a):

| Tool | What it does |
|---|---|
| `list_models`, `describe_model`, `list_examples` | the material models, each one's contract (options, conditions, geometry, observables), and the example documents |
| `new_project`, `read_document` | a project in the projects folder from an example; a document's data, text and revision |
| `edit_document`, `undo_edit`, `redo_edit`, `diff_documents` | an edit as a JSON Patch at the revision read (an older revision is refused), undo, redo, the difference of two documents |
| `check_document` | every check of the compiler, with the node and setting at fault |
| `start_run`, `list_jobs`, `job_status`, `cancel_job` | the studies run as a job in the background, followed and cancelled |
| `read_results`, `make_results` | the observables of the completed runs, from the runs' own files; plots and exports, host exports included |
| `list_animations`, `make_animation` | (1.0.12) the animations a document's models declare and the states each run kept; a movie of a run, drawn by its model to AIMMS's standard (Version 1.0.12) |
| `preview_lattice`, `preview_woven` | (1.0.12) a printed lattice, or a woven layup, drawn without loading: a still, a turn and a flythrough |
| `mesh_lattice` | (1.0.12) a printed lattice meshed in tetrahedra by Gmsh, with named boundaries, for a finite-element code |
| `describe_app`, `run_app`, `app_results` | an app's form, its run from a copy with the user's inputs, and its outputs (MB-5) |
| `propose_edit`, `accept_proposal`, `reject_proposal` | the assistant's edit of a document as a diff, applied only when the user accepts it (MB-5) |

Jobs run in processes of their own, with their records in `<project>/jobs/`; each run names its job in `status.json`,
and a cancelled run is read by no dataset. Two clients of one document (a notebook and the server) cannot overwrite
each other: an edit or a save at an older revision is refused. In Python, `model_builder.server.operations.Session`
offers the same calls, and `aimms serve [--host] [--port]` serves them over HTTP (`POST /api/operations/<name>`, with
the token it prints) and a job's progress over a WebSocket (`/api/jobs/progress`), for the browser GUI (MB-3b). For
Claude Code, one entry in the MCP servers list:

```json
{"mcpServers": {"aimms-model-builder": {"command": "<repo>/.venv/bin/python",
                "args": ["-m", "model_builder.server.mcp_server"]}}}
```

## Projects

Projects live on the user's side, outside the repository, as in COMSOL. The projects folder `<projects>` is
`AIMMS_PROJECTS`, or `~/AIMMS_projects` by default (`backend/user_projects.py`). A project is
`<projects>/<project>/` with its document `<project>.aimms`, `inputs/`, `runs/` (each run with its provenance) and
`docs/` (the project's own documents). A driver or notebook run outside a project writes to
`<projects>/scratch/<model>/runs/`, and a study script to `<projects>/scratch/<model>/studies/`. Nothing a run
writes goes into the repository.

The run stage computes no physics: the smoke run of every model from its example document is the driver's own run,
file by file (the MB-1 acceptance test).

## From Python and the shell

```python
from aimms.builder import Model
m = Model("eurofer97_773K")
m.parameters["T"] = "773.15 K"
point = m.components.material_point("point")
cd = point.physics.add("microstructure/mean_field_cluster_dynamics/eurofer97", id="cd")
cd.options["PHYSICS.cascade"] = "fusion"
study = m.studies.add("smoke", physics=cd, type="time_dependent", preset="smoke")
m.check()
runs = study.run()
m.save()                 # <projects>/eurofer97_773K/eurofer97_773K.aimms
print(m.to_python())     # the code that rebuilds this document
```

```bash
aimms new-project my_run --from microstructure/mean_field_cluster_dynamics/eurofer97/examples/smoke.aimms
aimms check ~/AIMMS_projects/my_run/my_run.aimms
aimms run ~/AIMMS_projects/my_run/my_run.aimms
```

`aimms new-project <name> [--from <model>/examples/<example>.aimms] [--root DIR]` creates the project in the
projects folder (or in `DIR`). A project is not part of the AIMMS repository; one you want to keep under version
control becomes a git repository of its own.

### Maximize a floating sketch window

Float **Graphics**, then click **Maximize** in its title bar (or double click the title). The pane fills
the application window and the sketch drawing area grows with it, keeping circles round and pointer
coordinates unchanged. Maximize also follows changes to the application window size. **Restore**
returns to the previous floating size and position; **Dock** returns it to the main layout.
The maximized state is remembered for the next visit.

### Results rendering and attachments

See Version 2.1.30 for the scientific field viewer, plot controls, embedded ParaView placement,
assistant file attachments and the repaired hand-sketch reader.
