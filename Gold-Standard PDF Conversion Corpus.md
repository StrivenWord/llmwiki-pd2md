---
title: Gold-Standard PDF Conversion Corpus
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf-conversion
  - evaluation
  - methodology
  - pdf2md
  - recipe
  - dsa-document-management
---

A hand-curated set of 20–30 PDFs with reference Markdown files used to validate [[Recipe-Driven PDF Conversion|conversion recipes]]. The gold standard is the ground truth against which recipe fidelity is measured.

## Purpose

The gold-standard corpus serves as the **validation set** for the [[PDF Conversion Evaluation]] framework:

1. **Benchmark recipes**: Test each recipe's output against the reference Markdown.
2. **Calibrate metrics**: Establish baseline scores for structural fidelity, table TEDS, and downstream QA parity.
3. **Detect regressions**: When a tool, model, or configuration changes, re-running against the gold set catches quality drift.
4. **Stratify by document class**: Born-digital, scanned, formula-heavy, multi-column, and mixed layouts should each be represented.

## Construction Principles

### Sampling Strategy

- **Document classes**: Born-digital single-column, born-digital two-column (conference format), scanned/OCR, formula-heavy (math/stats papers), figure-rich, table-dense, mixed (digital text + embedded scanned pages).
- **Representativeness**: The corpus should reflect the actual distribution of document types in the target collection.
- **Size**: 20–30 PDFs — enough for stratified analysis, small enough for manual curation.

### Reference Markdown

For each PDF in the gold set, a hand-curated `.ref.md` is produced:

- Complete, correct reading order.
- Correct heading hierarchy.
- Tables reconstructed in GFM pipe-table format.
- Figures replaced with descriptive captions, anchored to their in-text references.
- Equations transcribed in LaTeX where possible or described.
- Footnotes correctly attributed.
- Bibliographic references matched to citation anchors.

The curation process is expensive — it is done once per gold set and becomes the permanent validation target.

### Leakage Control

Gold-set PDFs must never appear in training data for ML-based converters. For VLM-based parsers that may have seen arXiv papers in pretraining, verify that the gold-set documents were published *after* the model's knowledge cutoff or use non-arXiv sources.

### Adjudication

Where the reference Markdown is ambiguous (acceptable alternative reading orders for a multi-column layout, reasonable variations in table formatting), document the acceptable variance explicitly. The evaluation metric should not penalize presentation-only differences (see [[Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion]]).

## Structure

```
gold/
├── README.md                     ← construction protocol and adjudication notes
├── born-digital-2col-01.pdf     ← PDFs by document class
├── born-digital-2col-01.ref.md  ← hand-curated reference
├── born-digital-1col-01.pdf
├── born-digital-1col-01.ref.md
├── scanned-ocr-01.pdf
├── scanned-ocr-01.ref.md
├── formula-heavy-01.pdf
├── formula-heavy-01.ref.md
├── table-dense-01.pdf
├── table-dense-01.ref.md
├── mixed-content-01.pdf
└── mixed-content-01.ref.md
```

## Usage in Recipes

Each [[Recipe-Driven PDF Conversion|recipe]] references the gold set:

```yaml
evaluation_metric:
  gold_set: gold/
  structural: {tables_TEDS: true, reading_order: true, headings_F1: true}
  downstream_parity: {task: qa, judge: llm, baseline: curated_md}
```

## Related Concepts

- [[Recipe-Driven PDF Conversion]] — the recipes validated against this corpus
- [[PDF Conversion Evaluation]] — the evaluation framework
- [[PDF Extraction Failure Modes]] — what the gold set is designed to test
- [[Agentpdf]] — has a four-fixture subset of this concept in practice (acm_crane2001, acm_bernstein2002, candidate_paper, ccp_addis2000 with hand-made extractions)
- [[From PDF to RAG-Ready]] — example of a rigorous gold-standard benchmark
- [[DSA Document Management]] — how the gold set fits into document organization
