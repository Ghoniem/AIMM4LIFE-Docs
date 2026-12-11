# AI interface

The AI interface turns a request in plain words into a material model a finite-element host can use. A language
model reads the request, finds a model, makes and runs a [model document](Model-Builder.md), applies the validation
gates and delivers a **model card**; the card then becomes an ABAQUS UMAT and a COMSOL External Material
([External interfaces](External-Interfaces.md)). **Phase 6 of the development plan**, built in three steps and completed
in release 1.0.0:

| Step | Release | What |
|---|---|---|
| P6-1 | 0.5.22 | the model-card schema, the store of delivered cards, the validation gates |
| P6-2 | 0.5.23 | the tool manifest, the providers, the orchestrator `aimms-ask` and its prompt |
| P6-3 | 0.5.25 | an ABAQUS UMAT generated from a card over the C ABI, checked by the verification driver |
| P6-4 | 1.0.0 | the end-to-end demonstration; `check_comsol_material`; cards in the projects folder |

The language model reaches AIMMS only through its tools, and every call is logged. It supplies only what a run cannot:
the material, the conditions of the request, the kind of quantity and the statement of uncertainty. Every number in
a card comes from a run record or from the [fusion-materials database](Fusion-Materials-Database.md).

## `ai_interface/`

| Folder | What |
|---|---|
| `schemas/` | `model_card.json`, the JSON schema (2020-12) of a model's own card (`material_models/<class>/<model>/model_card.yaml`) and of a delivered card (`card: delivered`); `model_cards.py`; `card_store.py`, the store of delivered cards |
| `validation_gates/` | `gates.py`: the gates a run must pass before a card is delivered |
| `tools/` | `manifest.py`, the tools a language model is offered, and `card_tools.py`, the AI interface's own tools |
| `providers/` | one interface over the language-model back ends, and the replay of recorded exchanges |
| `prompts/` | `orchestrator.md`, the system prompt, and `prompts.py`, which loads and renders it |
| `orchestrator/` | `orchestrator.py` (`aimms-ask`) and `demonstration.py`, the 1.0.0 demonstration |

## Model cards

One schema holds two kinds of card. A **model's card** says what the model is, its range of validity, its conserved
quantities and the gates that read them (`gate: {observable, tolerance, source}`, the source being the test that
already holds the tolerance). A **delivered card** is what AIMMS hands back for a request:

- the material, the conditions and the quantity;
- the chain of models;
- every parameter with its unit and source (the model's `parameter_table` hook in its `physics.yaml`, else the run's
  options that carry a unit);
- the gates its runs passed, and those of every host export the document declares;
- the state variables and the tangent of a C ABI export;
- the range of validity of the chain, and the uncertainty;
- the provenance, with the conversation's tool calls and its prompt.

Delivered cards are kept in **`<projects>/cards/`**, in the user's projects folder (since 1.0.0; author decision
2026-10-28; `card_store.cards_folder()`). The store refuses a card that fails the schema or a gate, and never
writes a different card under an existing id.

## Validation gates

A gate reads a run record and the model's card. It never reruns the model and never changes the record. It passes,
fails, or is not established (nothing declared to test against). It checks only what a card declares:

| Gate | Passes when |
|---|---|
| `run_completed` | the run's execution completed |
| `conservation` | each residual a card declares is within its tolerance; a NaN fails |
| `validity` | each option a card's `validity.options` names is in the declared range |
| `locked_references` | the tests the card lists pass (pytest) |
| `host_export` | a host export is consistent with its document; for a C ABI model whose library is built, the point loads and answers finite stresses |

Declared so far:

- conservation residuals: discrete DD, the vertex network, the packed-particle network, the printed lattice and
  EUROFER 97's helium;
- a validity range: the material point's temperature (773 to 873 K).

A run outside the range of validity gives no card (950 K is refused in the tests).

## The tools

The manifest (version 7, since 1.19.9) offers 44 tools, each with a JSON schema. `Toolbox.call(name, arguments)` checks the
arguments against the schema, runs the tool, and returns the outcome as JSON text. A failure comes back as a
structured error, never raised.

| Group | Tools |
|---|---|
| the model builder's operations (25 of the model server's 42; those the GUI alone uses, `GUI_ONLY`, are left out) | `list_models`, `describe_model`, `list_examples`, `new_project`, `read_document`, `edit_document`, `undo_edit`, `redo_edit`, `diff_documents`, `check_document`, `start_run`, `list_jobs`, `job_status`, `cancel_job`, `resume_job`, `read_results`, `make_results`, `list_projects`, `list_adapters`, `describe_document_format`, and since 1.0.12 `list_animations`, `make_animation` (a movie of a run, drawn by its model) `preview_lattice` (a printed lattice drawn without loading), `mesh_lattice` (its Gmsh mesh for finite elements) and `preview_woven` (a woven layup drawn without loading) |
| material properties from the reports (1.19.9; a property is answered only from its material's report; since 1.19.10 its nominal curve first; since 1.19.11 zinc has a report of its own, and every metal's stress-strain relationships rest on its nominal curves) | `report_materials`, `report_property` (at a condition or along a range: the report's function in its LaTeX, its range, statistics and sources, values only inside the range), `generate_report` and `report_job` (a full or partial report as a job, in `<projects>/database/material_reports/results/`) |
| the empirical models of the mechanical properties (1.19.12; the model `microstructure/empirical_models`, reading the report alone) | `empirical_variables` (the variables each property of a material's report takes), `empirical_table` (the properties at one or several variables, or along one), `empirical_stress_strain` (the report's three models at a temperature, engineering and true, with their equations) and `empirical_creep` (the three-line curves at a temperature and a stress): the Reports pane's part "Empirical models", and the extension `empirical_models` of the manifest, offered to the language model by default in a dialogue and by `aimms-ask` (manifest 7 unchanged) |
| the materials database's records (for a model document's inputs) | `database_list_materials`, `database_list_records`, `database_read_record`; since manifest 7 the value and file tools (`database_list_properties`, `database_describe`, `database_evaluate`, `database_tabulate`, `database_plot`, `database_report`, `database_export`) are not offered |
| the card tools (`card_tools.py`) | `run_document`, `validate_runs`, `deliver_card`, `list_cards`, `read_card`, `generate_umat`, `check_comsol_material` |

`deliver_card` assembles a card from a document and its runs (by default the latest completed run of each study
point). `generate_umat` writes the card's ABAQUS UMAT over the C ABI and checks it with the verification driver.
`check_comsol_material` calls the card's COMSOL External Material as COMSOL does and compares it with the ABI.

## Providers

No code outside `ai_interface/providers/` is specific to a provider. The orchestrator keeps the conversation in a
neutral form (user, assistant, tool results), and each provider translates it.

| Provider | What |
|---|---|
| `anthropic` (the default) | the Messages API through the `anthropic` SDK: `claude-opus-5-5`, adaptive thinking, effort `high`, the server-side refusal fallback, the tools and the system prompt cached; reads `ANTHROPIC_API_KEY`, else this computer's key from the system's credential store (`aimms-keys set`: `MACOS_CLAUDE_API_KEY` in the macOS Keychain, `WINDOWS_CLAUDE_API_KEY` in the Windows Credential Manager or Linux's Secret Service; 1.0.33), else an `ant auth login` profile |
| `local` | a model behind an OpenAI-compatible endpoint (vLLM, llama.cpp, Ollama, LM Studio), for a workstation without external access |

They are chosen by `AIMMS_AI_PROVIDER`, `AIMMS_AI_MODEL` and `AIMMS_AI_BASE_URL`. `RecordingClient` keeps the
exchanges with a provider (`aimms-ask --record`). `ReplayClient` answers with them, and checks each request's
outline against the recording (model, tools, roles, blocks, tool-call ids). The tests make no live call: they replay
the exchanges in `validation/tests/ai_interface/reference/`.

## The orchestrator

```bash
aimms-ask "A cyclic constitutive law for EUROFER 97 at 550 C, for a finite-element host"
aimms-ask --provider local --base-url http://localhost:8000/v1 --model <served model> "..."
aimms-ask --record exchange.json "..."      # keep the exchange for a replay test
```

The request goes to the language model with the tools and the system prompt. The model's tool calls run, and their
results go back to it. This repeats until it answers without a tool, is cut off, declines, or runs out of turns (40
by default). The prompt (`prompts/orchestrator.md`, version 3) states what the model may and may not do, and the
manifest version it was written for. A prompt for another manifest version is refused.

Every conversation is a run with provenance, in `<projects>/scratch/ai_interface/sessions/<UTC>_<commit>_<tag>/`:

- `conversation.json`;
- `tool_calls.json`: each call with its arguments, whether it failed, the SHA-256 of its result and its time;
- `provenance.json` and `provenance.md`: the provider, the model, the prompt's name, version and hash, and the
  manifest's version.

## The 1.0.0 demonstration

The request "A cyclic constitutive law for EUROFER 97 at 550 C, for COMSOL 6.2 and ABAQUS" becomes:

1. a model document, run and validated;
2. a delivered card;
3. an ABAQUS UMAT, checked by its verification driver;
4. the card's COMSOL External Material, checked as COMSOL calls it.

```bash
python -m ai_interface.orchestrator.demonstration                 # replays the recorded conversation
python -m ai_interface.orchestrator.demonstration --live-comsol   # on the machine with COMSOL 6.2
```

Measured (see Version 1.0.0):

- nine tool calls, none failed;
- the card equal to the locked chain card;
- the UMAT equal to the C ABI (gap 0; its tangent within 1.3e-9 of central differences);
- the External Material equal to the ABI to 9.6e-16 in stress and 3.7e-14 in state.

The live COMSOL run is opt-in on the Windows machine (`AIMMS_COMSOL_LIVE=1`).

## The dialogue in the GUI

Since Version 1.0.9 the orchestrator answers in the GUI too: *Ask AIMMS* (the ribbon's AI group)
opens a box where a request and its follow-ups are answered with the same prompt, tools and gates as `aimms-ask`, the
transcript showing each tool call as it runs (`ai_interface/dialogue`; the server's `ask`, `dialogue_status`,
`cancel_dialogue`, `list_dialogues`). A follow-up is answered with the conversation before it; each request is a
session with provenance.

![The dialogue with AIMMS](../media/docs/wiki/images/gui_dialogue.png)

Since Version 1.0.10 the orchestrator has the database's `plot`, `report` and `export` too
(manifest version 4, 35 tools; since Version 1.0.64 manifest 6, 47 tools, with the models' recorded studies
and the database's data records, `list_records` and `read_record`): a question about a material's data is answered from the database alone, its files
written in the projects folder (`scratch/fusion_materials/`) and named in the transcript, where a figure is drawn and
every file opens at a click (the server's `read_output` and `open_output`, which the language model is not given).

![A plot of the database in the dialogue](../media/docs/wiki/images/gui_dialogue_plot.png)

## Tests

| Test file (`validation/tests/ai_interface/`) | What |
|---|---|
| `test_model_cards_and_gates.py` | every model card against the schema; the gates on recorded good and bad inputs; the store |
| `test_orchestrator_replay.py` | the manifest and its schemas; the prompts; the providers' requests; replays through both providers, a departure caught, the chain to a locked card |
| `test_end_to_end_demonstration.py` | the 1.0.0 demonstration from its recorded exchange |
| `validation/tests/interfaces/test_generated_umat.py` | the generated UMAT against the ABI, its tangent, its guards |

## Read more

- The development plan, phase 6 (`docs/AIMMS_Architecture/AIMMS_Development_Plan.pdf`).
- The model builder report (`docs/Papers/model_builder/model_builder_report.pdf`): the tools are the model server's
  operations.
- [Model builder](Model-Builder.md), [External interfaces](External-Interfaces.md),
  [Fusion-materials database](Fusion-Materials-Database.md).
