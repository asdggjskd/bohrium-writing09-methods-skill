---
name: methods-experiment-authoring
description: Write, complete, revise, or audit Methods and Experiments chapters from actual research artifacts such as papers, code, configurations, logs, lab records, data documentation, and draft text. Use when the deliverable must preserve experimental facts, align parameters and conditions across sources, expose missing or conflicting details, and provide source-bound reproducibility evidence. Not for general copyediting or literature reviews without method or experiment materials.
---

# Methods and Experiments Authoring

Turn the supplied materials into a usable editable chapter first. Use auxiliary evidence structures to support the chapter, not to replace it. Never fill a gap with a typical value, a domain assumption, a previous case, or a benchmark result.

## 1. Establish the actual contract

1. Read `/input/case.json` and `/input/task.md` when present; otherwise use the paths and instructions supplied by the user. Identify the exact `case_id`, requested action, audience, language, length, template, citation style, output filenames, and the complete original `output_contract`.
2. Inventory the actual input tree. Read the relevant paper, draft, configuration, code, log, data documentation, notebook, table, and supplementary material rather than inferring content from filenames or domain labels. For PDFs, extract text and inspect relevant tables or rendered pages when extraction is ambiguous.
3. Treat the task and original output contract as binding. Preserve every required result field and its type, including fields that cannot yet be completed; represent an unresolved value according to the contract rather than silently deleting it. Respect any prohibition on extra fields or files.
4. Work under `/app/work` and deliver under `/app/output` in the contest runtime. Elsewhere, use the user-specified work and output locations. Check tool availability before use; a failed optional parser or renderer must not prevent a direct evidence-based writing fallback.

## 2. Bind facts to sources before polishing

Read `references/evidence-contract.md` and create a concise working source ledger. For each material fact, record:

- a stable fact ID and one coverage key: `steps`, `settings`, `parameters`, `data`, `controls`, or `reproducibility_limits`;
- the exact value, unit, object, experimental phase, and applicable conditions;
- a real source path plus the narrowest available locator, such as PDF page/table, JSON/YAML key, code line, log event, or notebook cell;
- `reported`, `derived`, `conflicting`, or `missing` status and any linked confirmation ID.

Prefer executable configurations and run logs for what was actually run, code for implemented behavior, and paper prose for study context; do not silently overwrite one source with another. A derived value requires its formula and all source inputs. Label inference as inference and keep it out of factual manuscript statements.

Determine the research type from the evidence. Map the six coverage keys to the actual computational, machine-learning, physical, chemical, engineering, observational, clinical, or other workflow. Do not introduce training splits, instruments, cohorts, ethics approvals, baselines, seeds, or repetitions that the materials do not support.

## 3. Save a usable main artifact early

Write the requested editable artifact under `/app/output`; if no name or format is specified, use `methods_and_experiments.md`. Save a contract-conformant partial version before expanding it, then improve it incrementally within the time and request budget.

Follow the requested template and produce the actual generation, completion, revision, translation, formatting, or structured-writing action. Unless the task specifies otherwise, organize the chapter into a logical sequence covering:

1. study or system overview and materials;
2. data, samples, or specimens, including version, scale, preprocessing, and subset roles when applicable;
3. ordered method steps with inputs, operations, outputs, and decision or quality-control conditions;
4. experimental settings by actual phase, keeping training, validation, testing, calibration, acquisition, and analysis conditions distinct;
5. parameters with exact values and units in their proper scope;
6. baselines, controls, repetitions, metrics, and statistical or uncertainty treatment when supported;
7. reproducibility conditions and specific limitations or failure scenarios.

Use continuous academic prose for the chapter and lists or tables only where they improve executable detail or are requested. Do not force a comprehensive parameter table or duplicate the same values across prose, tables, and appendices. Preserve supported text during revision and record substantive changes.

Keep the publication-facing main text separate from internal audit notation. Unless the task requests inline evidence IDs, do not place internal fact IDs (`F001`), source IDs (`S01`), confirmation IDs (`CF01`), configuration key paths, or evidence-ledger references in the chapter body. Use the requested citation style and natural source names where a citation is needed. Keep detailed fact/source mapping in `result.json`, the checklist, or an optional evidence file.

When unresolved issues affect use of the chapter, consolidate them into one short, clearly labelled author-confirmation or limitations section instead of interleaving audit commentary throughout the methods prose. This separation must not remove supported steps, exact values, source traceability, or uncertainty; use the space for complete, readable scientific content rather than repeated disclaimers.

Every number, term, citation, figure reference, and critical procedural claim must be traceable to the ledger. Do not claim that an experiment was run, software was installed, a result was reproduced, or a comparison was controlled unless the evidence says so.

## 4. Deliver an evidence-bound reproduction checklist

Unless the contract forbids an additional artifact, write `/app/output/reproduction_checklist.md`. Keep it concise and complementary to the chapter. For each applicable item, give the requirement, current value or command, source ID with locator, and status. Cover code or protocol version, environment and dependencies, data or material access, exact execution order and commands, phase-specific settings, random seeds and repetitions, evaluation, expected outputs, and known limitations.

If an item is absent, write a specific confirmation need and link its `CF-xx` ID; do not populate it with a guessed value. Mark an item `not_applicable` only with a material-based reason. If extra files are disallowed, put the checklist in the requested structured result or as a short chapter subsection instead.

Create a separate `evidence.json` only when the contract requires it or the source mapping is too extensive for `result.json`. The working ledger, checklist, and result must use consistent fact and confirmation IDs; the chapter need not display those internal IDs.

## 5. Handle gaps, conflicts, and failures honestly

Create a focused confirmation list in the result or checklist. Each item must state what is missing or conflicting, where the evidence was checked, why it matters, and what the author must confirm. Distinguish:

- `material_missing`: a required source or field was not supplied;
- `unreadable_source`: a supplied source could not be read with available tools;
- `conflicting_sources`: sources disagree on a value or condition;
- `unable_to_judge`: the available evidence is insufficient for the requested determination;
- `runtime_error`: a tool, permission, or execution failure prevented completion.

Do not silently resolve a conflict by recency, filename, or domain plausibility. Preserve the competing values and their locations. Describe limitations as concrete applicability boundaries or failure scenarios supported by the materials, not generic disclaimers.

Use the contract's status vocabulary. Without one, use `success` only when the requested main artifact is complete, required evidence is mapped, and no contract-required gap or conflict remains; use `partial` for a usable artifact with unresolved gaps, conflicts, or limited tool failure; use `failed` when no usable main artifact can be produced. Record the specific reason in `uncertainty`.

## 6. Write and validate the structured result

Write `/app/output/result.json` with the original `case_id` and every original `output_contract` field and type. Include the main result, actual editable artifact paths, evidence/source locations, status, uncertainty, and substantive `change_records` as required. When no schema is supplied, use the fallback in `references/evidence-contract.md`; do not add fallback fields when the contract forbids additional properties.

Source entries must identify real supplied files and precise locators. Change records must distinguish newly created, revised, deleted, and unchanged content; for new material, use a null or contract-approved prior value rather than inventing source text. Keep uncertainty entries specific and actionable.

If editable Office, slide, or diagram outputs are requested, also generate real rendered PDF or PNG previews with available tools and record any rendering failure. Runtime artifacts may be binary even though Skill resources are text-only.

After the chapter, checklist, and structured result exist, perform one bounded omission-repair pass before final validation. Compare the task requirements and source ledger against the main chapter, coverage keys, and checklist. If a supported fact or required step is absent, misplaced, assigned to the wrong experimental phase, given an inconsistent unit, or present only in an auxiliary file, revise the main chapter at the appropriate location and synchronize the checklist, `result.json`, and `change_records`. Recheck every revised statement against its source.

Do not use this pass to add unsupported facts, duplicate satisfactory content, force a comprehensive table, or repeatedly rewrite prose that already satisfies the task. If an omission cannot be repaired because evidence is absent or conflicting, retain its specific confirmation ID and honest status rather than marking it closed. Reserve enough request and time budget for this pass; finish only when each supported required item is in the correct deliverable or remains an explicit unresolved confirmation.

Before finishing, verify that:

- the bounded omission-repair pass was performed, and any supported omissions were repaired in the main artifact and synchronized across auxiliary outputs;
- the main artifact exists, is editable, follows the requested language and format, addresses the actual task, and keeps internal audit IDs out of the publication-facing prose unless requested;
- all six coverage keys were considered and mapped to the research type without fabricated terms;
- values, units, versions, splits, phase conditions, controls, repetitions, metrics, and commands agree with their sources;
- every critical fact and checklist item has a source or an explicit confirmation ID;
- the reproduction checklist adds actionable information rather than repeating the chapter;
- `result.json` parses, retains the exact case ID and original fields/types, points to existing outputs, and has an honest status;
- no prepared answer, hidden test, whiteboard, previous formal output, unsupported scientific fact, or invented execution record was used.

For a small labeled synthetic interface example, see `examples/minimal.md`; it is not an official case or a source of facts.
