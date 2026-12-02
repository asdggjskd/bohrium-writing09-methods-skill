# Evidence, Coverage, and Result Contract

This reference defines internal checks, not mandatory manuscript terminology. Adapt the final headings and experimental phases to the supplied research and the requested template.

## Source and evidence rules

Use stable IDs such as `S01` for a source, `F001` for a fact, and `CF01` for a confirmation item. A useful locator identifies both file and position:

- paper: page, section, table, figure, equation, or quoted heading;
- configuration/data documentation: key path, row, column, or record ID;
- code: function or line range;
- log: run ID, timestamp, event, or line range;
- notebook: cell number and output label;
- draft: heading and paragraph or a unique text anchor.

Do not cite a whole directory or an unread file as support. Record extraction failures separately from facts that are absent. If two sources conflict, retain both values and source locations under one confirmation item. Do not average, select, or normalize them silently.

Use `reported` for explicit material, `derived` only for deterministic calculation from cited inputs, `conflicting` for unresolved disagreement, and `missing` after checking the relevant supplied sources. A missing item remains missing even if a common default exists.

## Domain-adaptive six-key coverage

Consider every row, but instantiate only categories supported by the task and materials. The columns are examples of mapping, not fields to copy into every chapter.

| Coverage key | Computational or machine-learning study | Physical, chemical, or engineering experiment | Observational or clinical study |
|---|---|---|---|
| `steps` | preprocessing, model or solver construction, fitting or simulation, inference, analysis | preparation, calibration, acquisition, processing, quality control | eligibility, recruitment or sampling, exposure and outcome ascertainment, follow-up, analysis |
| `settings` | hardware, runtime, library versions, phase-specific solver or training settings | instrument and environment, acquisition phase, calibration and analysis conditions | study period and sites, measurement setting, follow-up and statistical environment |
| `parameters` | hyperparameters, numerical tolerances, seeds, repetitions | quantities, units, ranges, rates, durations, thresholds, repetitions | variable definitions, coding, thresholds, adjustment sets, missing-data parameters |
| `data` | dataset version, scale, preprocessing, splits and subset roles | specimens, materials, sample size, raw and processed data | cohort size, inclusion flow, variables, follow-up, exclusions and missingness |
| `controls` | baselines and versions, ablations, matched compute or tuning, metrics and statistics | blanks, positive or negative controls, calibration references, comparable conditions | comparison groups, confounding control, sensitivity analyses, estimands and uncertainty |
| `reproducibility_limits` | code and data access, environment, commands, determinism, expected outputs, compute limits | protocol version, materials and equipment, operation sequence, safety or instrument boundaries | protocol and code access, definitions, analysis commands, consent or access restrictions, selection and generalizability limits |

For another research type, derive the mapping from its actual workflow. If a row is not applicable, state the evidence-based reason in the working ledger; do not insert a placeholder section into the chapter. If information is applicable but absent, create a confirmation item and mark the result `partial` when it affects a required deliverable or reproducibility.

## Working ledger shape

A JSON or Markdown ledger is acceptable. Keep it under the work directory, not as a required final artifact unless requested. Each fact should contain equivalents of:

```json
{
  "fact_id": "F001",
  "coverage": "parameters",
  "value": "0.001",
  "unit": null,
  "object": "optimizer learning rate",
  "phase": "training",
  "source_id": "S02",
  "locator": "config.yaml:train.lr",
  "status": "reported",
  "confirmation_id": null
}
```

The example is illustrative. Replace every value with actual material during execution.

## Reproduction checklist

Use a compact table or structured list with these fields:

| Field | Meaning |
|---|---|
| `item` | One actionable requirement, not a broad category |
| `evidence` | Exact value, command, version, access route, or operating condition |
| `source` | Source ID and narrow locator |
| `status` | `ready`, `confirm`, `conflict`, or `not_applicable` |
| `confirmation_id` | Linked `CF-xx` when action is needed |

Include the execution order and expected output where supported. A checklist row must not assert that a command was executed unless an actual run record supports that claim. Keep author-confirmation rows beside the evidence already checked so the author can resolve them efficiently.

## Status and uncertainty

`success` requires a complete requested main artifact, source mapping for critical facts, and no unresolved contract-required gap or conflict. `partial` means a usable main artifact exists but named limitations remain. `failed` means no usable main artifact could be produced. Do not equate file creation with success.

Each uncertainty entry should answer four questions: what is unknown, where was it checked, what output or reproduction step is affected, and what should the author confirm? Use one of `material_missing`, `unreadable_source`, `conflicting_sources`, `unable_to_judge`, or `runtime_error` unless the original contract defines another vocabulary.

## Fallback `result.json` only when no schema is supplied

```json
{
  "case_id": "copy-the-exact-input-id",
  "result": {
    "primary_artifact": "methods_and_experiments.md",
    "summary": "One-sentence factual description of the delivered action"
  },
  "artifacts": [
    {"path": "methods_and_experiments.md", "media_type": "text/markdown"},
    {"path": "reproduction_checklist.md", "media_type": "text/markdown"}
  ],
  "status": "partial",
  "sources": [
    {
      "source_id": "S01",
      "path": "/input/actual-file",
      "locator": "actual-page-key-line-or-anchor",
      "supports": ["F001"]
    }
  ],
  "uncertainty": [
    {
      "confirmation_id": "CF01",
      "kind": "material_missing",
      "description": "Specific missing or conflicting fact",
      "checked_sources": ["S01"],
      "affects": "Specific chapter statement or reproduction step",
      "author_action": "Exact value, file, or decision required"
    }
  ],
  "change_records": [
    {
      "change_id": "CH01",
      "artifact": "methods_and_experiments.md",
      "location": "actual heading or structured field",
      "change_type": "created",
      "before": null,
      "after": "Concise description or actual replacement text",
      "reason": "Task requirement or source alignment",
      "evidence": ["F001"]
    }
  ]
}
```

The original contract always supersedes this fallback. Preserve required field names, nesting, enums, and types. If the contract permits only a subset of these fields, put the remaining evidence in the requested artifact rather than adding prohibited properties. Empty uncertainty is `[]`, not a claim that no limitations exist; the chapter may still contain supported limitations.

## Final consistency checks

Check that source IDs and fact IDs agree across the ledger, chapter notes, checklist, and result; that confirmation IDs are unique and actionable; that artifact paths are relative to the output directory unless the contract says otherwise; and that all referenced outputs exist. Parse JSON with an actual parser. Confirm that no unsupported default, previous case, formal-test answer, or claimed execution has entered the deliverables.
