---
title: Agent-Tuned PDF Conversion
created: "2026-07-27T21:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - pdf-conversion
  - methodology
  - pdf2md
  - dsa-document-management
  - agentic
---

A methodology for PDF-to-Markdown conversion in which a human operator or AI agent **iteratively inspects output, adjusts conversion parameters, and re-runs the conversion** without recompiling the tool. This is the defining concept of [[Agentpdf]], generalized here as a reusable approach.

## The Problem

Deterministic, one-pass PDF-to-Markdown converters produce a single output given fixed parameters. If the output is wrong — misordered paragraphs, misattributed headings, missing table structure — the user has limited recourse:
- Adjust heuristics in source code and recompile.
- Post-process the Markdown manually.
- Switch to a different converter.

None of these are rapid feedback loops suitable for systematic review.

## The Solution Pattern

An agent-operated converter exposes **every layout assumption as a mutable, reloadable parameter** and provides an interactive interface for the inspect-adjust-rerun cycle:

```
convert → inspect → adjust heuristics → re-run → verify
```

This is analogous to:
- A Python REPL: run code, see output, modify, rerun.
- A compiler/debugger loop: compile, inspect warnings, adjust code, rebuild.
- A photo editing workflow: apply filter, inspect result, adjust slider, reapply.

### What Makes It "Agentic"

The loop can be operated by:
- A **human researcher**: reading output, adjusting parameters, rerunning.
- An **automated agent** (LLM or heuristic script): parsing the Markdown output, computing word-order or structural metrics, adjusting parameters programmatically, and iterating until thresholds are met.

The program itself is deterministic given fixed heuristics — the "intelligence" is in the agent driving the loop, not in the converter.

## Parameters That Can Be Adjusted at Runtime

The specific mutable parameters depend on the implementation. In the [[Agentpdf]] reference implementation:

- **Column spacing and detection thresholds**: `column_gap_mm`, `multi_column_threshold`, `column_detection_method`.
- **Paragraph continuity**: How aggressively adjacent text boxes are merged or kept separate.
- **Header/footer geometry**: Per-page bounding-box exclusions for running headers and footers.
- **OCR behaviour**: Whether OCR is triggered for sparse-text pages, which language packs are used, and scanner-optimization families.
- **Metadata extraction rules**: Which fields to extract, DOI resolution behaviour, keyword detection patterns.
- **Page-specific geometry overrides**: Per-document override files that adjust the heuristic profile for individual pages known to have non-standard layout.

## Relationship to Recipe-Driven Conversion

Agent-tuned conversion is a **superset** of [[Recipe-Driven PDF Conversion]]. A recipe specifies:

- The converter and pinned version.
- The initial heuristic configuration.
- The techniques to apply (heading detection, table extraction, OCR fallback).

An agent-tuned workflow **extends** the recipe by:

- Allowing page-specific overrides that the recipe alone cannot specify.
- Treating the recipe as a *starting point* rather than a *final answer*.
- Recording the final converged heuristic state as a richer, document-specific provenance record.

## Implementation Considerations

### For the converter
- Heuristics must be stored in a human-readable, version-controllable format (JSON, YAML).
- The converter must support reloading heuristics without restarting or recompiling.
- An interactive console or API must allow inspection of current settings.
- Per-page or per-document override files must be supported.

### For the agent
- The agent needs a way to evaluate output quality: word-order metrics, structural fidelity scores, or downstream-task parity tests.
- The agent needs a strategy for parameter adjustment: gradient ascent on scores, grid search over thresholds, or LLM-driven reasoning about page geometry.
- The converged state must be recordable for reproducibility.

### For reproducibility
- Lock the converter binary version.
- Save the final heuristic file alongside the output Markdown.
- Record the number of iterations and final scores in YAML frontmatter.
- Document which pages required geometry overrides and why.

## Strengths

- **Adapts to document-specific layout** that a one-pass converter cannot handle.
- **No recompilation**: heuristics are JSON, not C++ constants.
- **Auditable**: the final heuristic state is a provenance record.
- **Works with both human and automated agents**: the interface is the same.
- **Scales from a single paper to a corpus**: per-document overrides accumulate into a heuristic library.

## Limitations

- **Requires inspection effort**: each document must be evaluated to determine if adjustments are needed.
- **Not automated out of the box**: the agent (human or LLM) must be configured and guided.
- **Heuristic surface may be large**: knowing which parameter to adjust requires understanding of the converter's layout model.
- **Convergence not guaranteed**: some document layouts may resist parameter-based correction.

## Related Concepts

- [[Conversion Workflows]] — the portal comparing this with the other researched workflows
- [[Agentpdf]] — the reference implementation
- [[Recipe-Driven PDF Conversion]] — the broader reproducibility framework
- [[Gold-Standard PDF Conversion Corpus]] — where agent evaluation is calibrated
- [[PDF Conversion Evaluation]] — the metrics the agent optimizes
- [[PDF Extraction Failure Modes]] — what the agent is trying to fix
- [[Best-Source-First Document Conversion]] — the routing strategy that precedes agent tuning
- [[Owned Markdown versus Managed Knowledge]] — why local, inspectable output matters

---

**Workflows:** [[Conversion Workflows]] · [[PDF-to-Markdown Pipeline]] · [[Recipe-Driven PDF Conversion]] · [[Best-Source-First Document Conversion]] · [[Agent-Tuned PDF Conversion]] · [[Figmark Workflow]] · [[Figmark Service Mode]]
