# Fusion materials database

Since 2.0.4, the checkout files for these materials are under `data/materials/<material>/`. Fit files live in
`fits/` inside each material's directory. Use the shared record API or install a versioned pack as described in
[AIMMS 2](AIMMS-2.md#materials-data). The collection names below identify the historical sets and legacy tools.

`aimms/materials/data/fusion_materials/` (the fusion data set), `aimms/materials/data/fission_materials/` (the
fission data set, zirconium, since release 1.0.56) and `aimms/materials/data/property_fits/` (the engine that serves
both: registry, evaluator, pipeline, tools, MCP server and command line, moved out of `fusion_materials` in 1.0.56)

The materials properties database that the AI interface is to query. Since release 2.0.29 (AIMMS 2, stage R3b) its
code is the materials layer's `aimms/materials/data/` (the old paths `material_models.database.<name>` stay an alias
through 2.0.x). It was declared as a material class (`material_models/database/`)
because its schema is declared like a network: entities (materials, conditions, properties, sources, datasets) and
their admissible relations. Its first content, delivered ahead of phase 7, is the properties of eight fusion materials
from the Fusion-Database repository. It entered `main` with pull request #3, before release 0.2.0; release 0.2.6 added
PDF reports. Design and plan: `docs/development_plans/database/fusion_materials_database_design.md` and
`fusion_materials_database_plan.md`.

The rule it follows: **fits are made by a build step from the workbooks, never at query time.** Every number a query
returns comes from a stored fit record, with its unit, its range of validity and its provenance.

## Original collection layout

| Path | Content |
|---|---|
| `../vocabulary/` | the entity schema (`schema.yaml`, `schema.json`, `material.json`, `dataset.json`, `record.json`), units, the property vocabulary (`properties.yaml`), aliases (`aliases.yaml`), and the registry of nineteen model forms with SymPy-checked expressions (`forms.py`) |
| `data/<material>/` | `material.yaml`, `datasets.yaml` (the experimental datasets, imported from the workbooks into tidy form) and `literature/notes.md` |
| `data/eurofer97/microstructure/`, `data/eurofer97/granta/`, `data/silicon_carbide/digitized_figures/` | records gathered from Fusion-Database before it was retired (1.0.60), not fitted: the irradiated microstructure of ferritic/martensitic steels and pure iron (loops, cavities and swelling, precipitates, neutron and ion, with 35 references), the EUROFER97 record for Ansys Granta MI with its S-N curves, and 1719 points digitized from 25 figures of SiC properties; each with its workbook, CSV transcriptions and a README |
| `data/<material>/workbook_tables/`, `data/eurofer97/matdb4fusion/`, `data/tungsten/matdb4fusion/`, `data/steel_feature_table/` | records of the rest of the Fusion-Database (1.0.67), not fitted: the fracture toughness and OCAS tensile tests of EUROFER 97, SiC's microstructure domains, Klopp et al.'s W-Re tensile and creep tests, the MatDB4Fusion exports of EUROFER 97 and tungsten, and the steels' feature table of the project's neural networks (not a material); each with a README. The same release imported the workbook sheets no notebook had read as datasets (25 properties); the inventory is `docs/development_plans/database/fusion_database_inventory.md` |
| `recipes/<material>.yaml` | the fit recipes, transcribed from the Fusion-Database notebooks |
| `parameters/<material>/<property>.yaml` | the fit records: one or more fits per property, each with its form, coefficients, variables with units and valid ranges, statistics (r², RMSE, number of points, residual σ), datasets, condition, sources, and the build provenance (recipe and data hashes, commit) |
| `model/` | the evaluate-only engine: `registry.py` (materials, properties, aliases, condition matching), `evaluator.py` (unit and range checks), `design.py` (design rules), `record.py`, `result.py`, `provenance.py` |
| `pipeline/` | the build step: `import_workbook.py`, `fit_material.py`, `recipe.py`, `label_conditions.py`, and `compare_reference.py` with `reference_map.py` (the comparison with the frozen Fusion-Database modules) |
| `tools/` | the ten typed tools (`tools.py`) and their hand-written JSON schemas (`tools/schemas/`) |
| `postprocessing/` | plots, Markdown reports, model cards, PDF reports (`pdf_report.py`, ReportLab) and the validation document |
| `mcp_server.py`, `cli.py` | the MCP server over stdio and the `aimms-db` command line |
| `simulations/run_simulations.ipynb` | the model's notebook |

The materials, by their identifiers: `eurofer97`, `f82h`, `lithium`, `silicon_carbide`, `tungsten`,
`tungsten_rhenium`, `vanadium_alloys`, `t91` and `9cr_w` (the last two since 1.0.61) (the fusion data set) and `zirconium` (the fission data set,
`aimms/materials/data/fission_materials/`, since 1.0.56). The tools list each material with its data set; the
folders above `simulations/` (`model/`, `pipeline/`, `tools/`, `postprocessing/`, `mcp_server.py`, `cli.py`) are in
`property_fits/` since 1.0.56.

**Fit records.** A property may carry several fits: one per dataset (`kind: dataset`) and combined fits over several
datasets (`kind: combined`). The default fit of a query is the combined (average) fit when there is one; a request
can name a fit (`fit_id`) or condition fields (a heat treatment or product form, for example) instead. Two-variable
fits (temperature and dose, for irradiation hardening) are evaluated with both variables.

**Published correlations and single values** (release 1.0.66). A correlation printed by a source is a fit of
`kind: expression` with its own range of validity and its own `source` (the recipe's `expressions` entry
`{expression, variables, source}`). A material's single and tabulated values (melting point, critical constants,
tabulated Sieverts' constants) are rows of `data/<material>/constants.yaml` in the data-row form of the other data sets
(`vocabulary/data_row.json`), read by `property_fits.data_sets.material_constants`. Lithium is the first: 23
correlations and 59 rows from Maroni, Cairns and Cafasso, ANL-8001 (1973), checked against the review, and the
workbook's Solubility sheet (the review's Fig. 9) imported (Version 1.0.66).

**Design rules** (`model/design.py`): `mean`, `lower_bound` (the mean less the normal quantile of a confidence
times the fit's residual σ), `safety_factor` and `divisor`. A design rule other than `mean` needs a combined fit.

## The tools

`tools/tools.py`, the same functions behind the MCP server, the command line and Python:

| Tool | What it returns |
|---|---|
| `list_materials` | the materials |
| `list_properties` | the properties of a material |
| `describe` | every fit of a property, with its conditions and valid range |
| `evaluate` | values at given conditions (scalars or arrays), with units, the fit used, range status, alternatives and provenance; optional `fit_id`, `design`, `design_parameter`, `strict` |
| `tabulate` | a table over one variable (default `T` from 20 to 700 °C) |
| `plot` | a PNG of the fit, with the data and the band, and the plotted data |
| `export` | a file for a design code: `python` (a property module, old Fusion-Database names kept), `comsol` (a material XML), `granta` (a Granta MI Pro workbook); through `interfaces/external/python`, `comsol`, `granta` |
| `report` | a Markdown report and a model card (YAML), or with `format="pdf"` a PDF with the fitted curve, every coefficient, valid ranges, conditions, statistics, source datasets, provenance and an appendix of every stored fit of the property, beside its PNG, Markdown, card and full parameter JSON |
| `list_records` | a material's data records (1.0.63): the tables of measurements and compilations kept beside its fits (microstructure, creep tests, Granta records, digitized figures), each with its folder's description, columns and rows |
| `read_record` | a page of a record: its columns, which are numeric, the total rows and the rows from `offset` (at most 2000); `aimms-db records` and `aimms-db record` from the shell |

Temperatures are in °C unless `T_unit` is given. Errors are structured (`{"error": {"type", "message",
"suggestions"}}`): an unknown material or property, a value out of the fit's range, an ambiguous fit (the candidates
are listed), a missing variable. Abaqus and ANSYS exports are not implemented (the command line lists them as targets
and they raise).

## Using it

**Command line** (after `pip install -e .`, or `python -m material_models.database.property_fits.cli`):

```
aimms-db list
aimms-db properties eurofer97
aimms-db describe eurofer97 yield_strength
aimms-db eval eurofer97 yield_strength --T 500                       # average (combined) fit, degC
aimms-db eval eurofer97 yield_strength --T 773.15 --T-unit K --design lower_bound --parameter 0.95
aimms-db eval eurofer97 radiation_hardening --T 300 --dose 20
aimms-db table eurofer97 density --start 20 --stop 700 --n 15
aimms-db report eurofer97 yield_strength --T 500 --format pdf
aimms-db import eurofer97 && aimms-db fit eurofer97 && aimms-db compare eurofer97
```

`import`, `fit` and `compare` are the build step: they regenerate the repository's datasets and fit records from a
workbook and compare the fits with the locked reference. Ordinary queries use the stored records and do not need them.

**Python:**

```python
from material_models.database.property_fits.tools import tools
tools.evaluate("eurofer97", "yield_strength", {"T": 500})
tools.report("eurofer97", "yield_strength", {"T": 500}, path="<output directory>", format="pdf")
```

**MCP server.** Claude Code (desktop, web or CLI) reaches the same eight tools through the server `aimms-database`
over stdio. Add to the MCP servers configuration, with the repository's virtual environment:

```json
{"mcpServers": {"aimms-database": {"command": "<repo>/.venv/bin/python",
                                   "args": ["-m", "material_models.database.property_fits.mcp_server"]}}}
```

(On Windows the interpreter is `<repo>/.venv/Scripts/python.exe`.) The server advertises the hand-written schemas of
`tools/schemas/` and instructs the client to start with `list_materials` and `list_properties`, to give `T` in °C
unless `T_unit` is set, and to use the default combined fit, a design rule, or condition fields for a specific heat
treatment or product form.

**Notebook.** `simulations/run_simulations.ipynb` follows the standard eight sections. Its active reference
evaluates EUROFER 97 yield strength at 500 °C; section 7 has commented examples of every query, export and pipeline
operation, including `report_pdf`. No C++ build is needed.

## Where the output goes

Outside the repository, in the user's projects folder (`AIMMS_PROJECTS`, default `~/AIMMS_projects`;
`backend/user_projects.py`):

| Output | Folder |
|---|---|
| a notebook run (JSON result, CSV, generated files, provenance) | `<projects>/scratch/fusion_materials/runs/<run>/` |
| model cards of `report` called without a path | `<projects>/scratch/fusion_materials/cards/` |
| reports of `report` called without a path | `<projects>/scratch/fusion_materials/reports/` |
| exports of `export` called without a path | `<projects>/scratch/fusion_materials/exports/` |

A report for the same evaluation reuses its card and report instead of writing new ones (the card's content key
ignores only the evaluation time). Plots called directly keep their `postprocessing/figures/` destination. The cards
and reports in `simulations/cards/` and `simulations/reports/` are earlier outputs kept in the repository.

## Model cards

A card written by `report` (`postprocessing/model_card.py`) holds the material (identifier, name, class,
composition), the quantity (property, unit, fit identifier and kind, form, expression, variables), the coefficients
as parameters with their source fit, the range of validity of each variable, the uncertainty (residual σ), the design
rule, the fit statistics, the datasets and sources, the evaluation and its provenance. The class's own
`model_card.yaml` (`cards: []`) waits for the model-card schema of phase 6.

## How models use it

Not yet directly. No material model imports the database, and the database imports no other material class
(`validation/tests/database/fusion_materials/test_tier_rules_database.py`; its exporters import only the engine and
the vocabulary). Its one declared output is the port `property_evaluation` (`ports.yaml`, schema `result`). The use
the plan gives it: phase 6, the AI interface retrieves parameters from the database through these tools (their
schemas registered in `ai_interface/tools`); phase 7, the parameter tables of the inherited models (value, unit,
symbol, source) are added to it. The design codes use it today through the exports (a Python module, a COMSOL
material XML, a Granta workbook).

## Validation

`validation/tests/database/fusion_materials/`: the vocabulary and forms, import, fit, engine, tools, the MCP server
and command line (`test_interfaces.py`), the exports with golden files, post-processing, PDF reports (locked
reference `reference/pdf_report_yield_strength.json`), the validation document and the tier rules. At 0.2.0: 203
tests; the seven frozen Fusion-Database property modules are the locked references, with 520 functions compared to
1e-6 on a grid and a written reason for every exclusion and tolerance; lithium, which has no frozen module, is locked
on its first fits (`reference/lock_lithium_grid.py`). The generated validation document, listing every material, fit,
statistic and reference agreement, is `validation/validation_test_results/database_fusion_materials.md`.

**Found in the old pipeline.** The notebook loader replaced "RT" by 293 in Celsius sheets and read only the first 400
rows of a sheet; the function writer repeated `p[0]` in the exponential template and flipped the sign of the dose
term of every irradiated-elongation surface. The records carry the corrected data and forms; the reference maps
document each case (CHANGELOG 0.2.0).

## Records added for the creep-fatigue study (1.9.0)

Three records closed gaps named by the creep-fatigue plan (Version 1.9.0), each from a published source
that was read:

| Record | Source | Range |
|---|---|---|
| `tungsten/density` | Tolias 2017 (Nucl. Mater. Energy 13, 42-57; read as arXiv:1703.06302): the fit of White and Minges's expansion with 19.25 g/cm^3 at room temperature; an expression, kg/m^3 | 300 to 3695 K |
| `tungsten/molar_heat_capacity` | Tolias 2017: the White-Minges fit with its corrected coefficients; an expression, J/(mol K) (a new property and unit) | 300 to 3080 K |
| `eurofer97/poissons_ratio` | Sparks et al. 2024 (Acta Materialia 271, 119876, Table 3): 0.28 +/- 0.02, 0.296 +/- 0.004 and 0.30 +/- 0.01, entered in `Eurofer_elastic_data.xlsx`; a straight line, fit by AIMMS | 20 to 550 °C |

The older `tungsten/specific_heat` record (1261 to 2400 K, cal/(mol K)) is unchanged. Still open: tungsten's molar mass
(for a heat capacity per unit mass); the sources of the tungsten records of conductivity, thermal expansion, elastic
modulus and Poisson's ratio, which name none; the EUROFER 97 thermal expansion and elastic modulus records are F82H's
data, as the workbook says.

## Planned

From `aimms/materials/data/PLAN.md`: the parameter tables of the ENNDS models (phase 7); a derived-models layer
(stress-strain curves, Ramberg–Osgood, creep rate, fatigue curves, alloy rules of mixture); Abaqus and ANSYS exports;
registration of the tool schemas in `ai_interface/tools` (phase 6).

## Read more

- `fusion_materials/README.md`,
  `simulations/README.md`
- [External interfaces](External-Interfaces.md) (the Python, COMSOL and Granta exports), [Material models](Material-Models.md)
