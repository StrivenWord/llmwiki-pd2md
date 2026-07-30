---
title: Recipe-Driven PDF Conversion
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - pdf-conversion
  - pipeline
  - methodology
  - pdf2md
  - recipe
  - evaluation
  - dsa-document-management
---

The recipe-driven conversion pattern central to the [[pdf2md Project]]: a reproducibility contract that combines a pinned, version-locked conversion toolchain with structured evaluation and provenance recording.

## The Recipe as a Reproducibility Contract

A recipe is a YAML file that specifies:

- **Which converter** to use and **at what pinned version**. For [[Agentpdf]], the recipe is embedded in the `config/heuristics.json` and per-document override files — the converter's runtime-adjustable parameters are the recipe.
- **Which initial heuristic configuration** to start from (relevant for [[Agent-Tuned PDF Conversion|agent-tuned workflows]] where the recipe is a starting point, not a final answer).
- **What techniques to apply** (heading detection, table extraction, reading-order reconstruction, OCR fallback, figure extraction).
- **What to measure** (structural fidelity, table TEDS, downstream task parity).
- **Against what gold standard** (a hand-curated set of reference Markdown files).

When the toolchain and versions are locked and the pipeline is deterministic, the same recipe on the same PDF yields identical Markdown. Validate the recipe **once** against a gold-standard corpus, then trust it at scale.

## Determinism — Qualified

Pinning a converter and version does not guarantee byte-identical output in all cases. The claim of determinism depends on what the pipeline includes:

| Deterministic | Potentially Nondeterministic |
|---|---|
| Pinned structural extractor (PyMuPDF, PDF Oxide) | VLM parsing with non-zero temperature |
| Pinned OCR engine (Tesseract, RapidOCR) | OCR with floating-point variance across hardware |
| Locked chunking algorithm | LLM-based judging for downstream QA parity |
| Fixed reading-order heuristics | Image descriptions from vision models |

The recipe should document **which stages are deterministic** and **which stages may produce acceptable variance**, along with the expected magnitude of that variance.

For vision-model figure descriptions (the last row), the [[Figmark Workflow]] provides the concrete mitigation stack: a pinned `api.model`, temperature 0, and an on-disk description cache that makes reruns API-call-free. The cache directory becomes a version-controlled build artifact, so a nondeterministic stage is paid for once and then replayed deterministically.

## Recipe Schema

```yaml
recipe_id: scientific-v1
process:
  converter: mineru              # or pymupdf4llm, docling, marker, pdf-oxide, figmark
  converter_version: 2.5.0       # pinned pinning → reproducibility
  ocr_fallback: true
  chunking: section-aware
techniques:                       # dimensions to characterize per doc
  extract: [headings, tables, reading_order, figures, footnotes, references]
evaluation_metric:
  gold_set: gold/                # 20–30 PDFs + hand-curated reference .md
  structural: {tables_TEDS: true, reading_order: true, headings_F1: true}
  downstream_parity: {task: qa, judge: llm, baseline: curated_md}
  provenance: {record_extractor: true, flag_losses: true}
env:
  python: 3.11.8                 # lock the runtime too
  dependencies:
    pymupdf4llm: 1.28.0
    onnxruntime: 1.28.0
```

## Output Frontmatter

Every converted `.md` carries provenance and fidelity:

```yaml
source_pdf: smith2021.pdf
recipe_id: scientific-v1
converter: mineru@2.5.0
converted_at: 2026-07-17
eval:
  structural_fidelity: 0.94       # vs. gold class "born-digital"
  tables_TEDS: 0.88
  downstream_qa_parity: 0.93
  doc_class: born-digital-2col
losses: ["figure 3 not data-extracted", "1 nested table flattened"]
env:
  python: 3.11.8
  platform: linux-x86_64
```

The frontmatter handles fidelity and provenance. Bibliographic metadata is handled separately by Zotero/`.bib` export.

## Directory Architecture

```
pdf2md/
├── recipes/
│   └── scientific-v1.yaml        ← process · techniques · eval-metric
├── gold/
│   └── <name>.pdf + <name>.ref.md  ← hand-curated reference
├── in/                           ← corpus to convert
└── out/                          ← one .md per PDF, YAML-tagged
```

## Key Principles

1. **Version the recipe**: Commit the toolchain, thresholds, and prompts so any run is reproducible.
2. **Ship structured metadata with every document**: Each converted `.md` carries fidelity and provenance frontmatter.
3. **Validate once, then trust at scale**: The recipe is benchmarked against a gold standard; once validated, it runs at corpus scale.
4. **Document the error profile**: Report fidelity per document class, not a single aggregate number.
5. **Acknowledge the interpretive ceiling**: The recipe measures mechanical extraction quality; it does not claim to recover semantic interpretation that was never encoded in the PDF.

## Related Concepts

- [[Conversion Workflows]] — the workflow portal
- [[pdf2md Project]] — the research programme
- [[Gold-Standard PDF Conversion Corpus]] — the evaluation corpus
- [[PDF Conversion Evaluation]] — the evaluation framework those recipes are measured against
- [[PDF Conversion Tools]] — the tools specified in recipes
- [[Best-Source-First Document Conversion]] — routing logic that pre-selects before recipe application
- [[PDF Converter Licensing]] — licensing constraints that affect recipe portability
- [[Figmark Workflow]] — enrichment-stage recipe instance (model pin, prompts, description cache)

---

**Workflows:** [[Conversion Workflows]] · [[PDF-to-Markdown Pipeline]] · [[Recipe-Driven PDF Conversion]] · [[Best-Source-First Document Conversion]] · [[Agent-Tuned PDF Conversion]] · [[Figmark Workflow]] · [[Figmark Service Mode]]
