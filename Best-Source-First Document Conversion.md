---
title: Best-Source-First Document Conversion
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - pdf-conversion
  - pipeline
  - methodology
  - pdf2md
  - dsa-document-management
---

A routing strategy for the [[PDF-to-Markdown Pipeline]]: convert from the most information-rich source available, falling back to lower-fidelity sources only when the preferred source is unavailable.

## Priority Order

1. **LaTeX source** (`.tex` + compiled auxiliary files) — preserves structure, labels, sectioning, macros, and authorial intent. Converts to Markdown/JSONL with a documented, tooling-backed workflow. See [[AI-Friendly LaTeX]].
2. **Born-digital PDF with extractable text** — use structural PDF extraction tools ([[PyMuPDF4LLM]], [[PDF Oxide]], Docling, Marker) that read the text layer and reconstruct layout. For figure-heavy born-digital documents, add figure-aware enrichment ([[Figmark Workflow]], standalone or paired with [[PDF Oxide]]) — see [[Figure-Aware PDF Extraction]].
3. **Born-digital PDF with corrupt text layer** — apply hybrid OCR to only the broken regions while preserving intact digital content. See [[PyMuPDF4LLM]]'s hybrid OCR strategy.
4. **Scanned/image-based PDF** — full-page OCR with the best available engine ([[RapidOCR]] + Tesseract, or commercial OCR service).

## Rationale

Every conversion step is lossy — structural and semantic information is stripped at each stage:

- Author's LaTeX → compiled PDF → PDF extraction → Markdown

Each arrow represents information loss: macros become layout instructions, cross-references become page numbers, semantic intent becomes visual styling. By starting at the closest available source to the author's intent, we minimize cumulative loss.

For a scientific corpus heavy in arXiv papers, the LaTeX shortcut avoids the PDF conversion problem entirely for a large share of documents. The workflow tooling already exists: Verhoeff (2026) provides a complete pipeline for LaTeX → Markdown/JSONL with cross-reference resolution, custom macro interpretation, exercise/example identification, and semantic metadata annotation.

## Efficiency Boost

For PDFs that must be converted, the newest academic converters exploit the high n-gram overlap between a PDF and its Markdown:

- **Copy Lookup Decoding** (Duan, 2026): Accelerates end-to-end PDF→MD conversion by extracting candidate n-gram sequences directly from PDF files, leveraging the high overlap between source and target text. Reports up to 1.70× speedup at original quality. See [[Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation]].
- **EditTrans** (Duan, 2026): A layout-aware editing model that predicts which text to edit rather than regenerating dense source text from scratch. Reports up to 44.5% latency reduction at equal quality. See [[Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown]].

## Related Concepts

- [[Conversion Workflows]] — the portal comparing this routing step with the downstream workflows
- [[AI-Friendly LaTeX]] — the LaTeX→Markdown pipeline
- [[PDF Document Model]] — why each source provides different structural fidelity
- [[PDF Extraction Failure Modes]] — what is lost at each conversion step
- [[Recipe-Driven PDF Conversion]] — where routing logic lives in the recipe
- [[PDF-to-Markdown Pipeline]] — the overall workflow

---

**Workflows:** [[Conversion Workflows]] · [[PDF-to-Markdown Pipeline]] · [[Recipe-Driven PDF Conversion]] · [[Best-Source-First Document Conversion]] · [[Agent-Tuned PDF Conversion]] · [[Figmark Workflow]] · [[Figmark Service Mode]]
