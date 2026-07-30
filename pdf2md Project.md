---
title: pdf2md Project
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf2md
  - project
  - dsa-document-management
  - methodology
---

The pdf2md project is a research programme for converting academic PDF documents into structured Markdown, enabling statistical analysis, text mining, and knowledge graph construction for postgraduate Data Science and Analytics work.

## Two Meanings of "pdf2md"

The name refers to two distinct things:

### 1. The research programme (pdf2md)

A research investigation into **PDF-to-Markdown conversion pipelines** — methodologies, tools, evaluation metrics, and document-management strategies for the TDAC-AC (Transformative Data Analysis and Collaboration — Academic) project. This programme owns **Stage 4** of a broader literature-review pipeline: the conversion of raw PDFs into analysable, version-controlled, and audit-friendly Markdown documents.

The programme encounters the [[PDF-to-Markdown Pipeline]], [[DSA Document Management]], [[PDF Conversion Tools]], [[PDF Conversion Evaluation]], [[Recipe-Driven PDF Conversion]], and [[Gold-Standard PDF Conversion Corpus]].

### 2. The software (twillm)

The directory named `pdf2md` also contains an implemented software tool: **twillm**, a TiddlyWiki-based LLM knowledge wiki server. twillm is a Node.js CLI that watches a vault of Markdown and `.tid` files, serves them through a live TiddlyWiki interface at `http://localhost:8080`, and writes edits back to disk.

twillm is the *viewer and collaboration surface* for the knowledge vault — it is not itself a PDF converter. The `pdf2md` directory name reflects the research programme's purpose, not the implemented software.

See [[twillm Architecture]] for the full runtime design and [[pdf2md Repository Map]] for the directory layout.

## Relation to tdac-ac

The pdf2md programme is part of the larger TDAC-AC project. TDAC's mandate includes research at scale over substantial corpora of academic and grey literature. The pdf2md programme provides the data-preparation layer: what arrives downstream (synthesis, analysis, model-in-the-loop inference) reasons over whatever pdf2md produces, so its fidelity is a hard ceiling on the entire programme.

## Key Design Decisions

Based on the [[pdf2md Onboarding and Synthesis Brief]] (2026-07-17):

1. **Convert-and-own**, not query-and-rent. The programme produces owned, auditable Markdown artifacts rather than relying on hosted retrieval services. See [[Owned Markdown versus Managed Knowledge]].

2. **Recipe-driven determinism**. A pinned toolchain + version-locked recipe yields reproducible output. Validate once against a gold-standard corpus, then trust at scale. See [[Recipe-Driven PDF Conversion]].

3. **Best-source-first routing**. For arXiv papers, convert from LaTeX source rather than PDF when available. For born-digital PDFs, use structural extractors. Reserve OCR for scans. See [[Best-Source-First Document Conversion]].

4. **Honest error profiles**. Report fidelity per document class (born-digital, scanned, formula-heavy, multi-column) rather than a single aggregate metric. See [[PDF Conversion Evaluation]].

5. **Figure-aware extraction**. Charts and vector diagrams are the most information-dense content in academic papers and also the most frequently lost during naive extraction. See [[Figmark]], [[Figure-Aware PDF Extraction]].

## Open Questions

1. **PaperQA2 / Elicit positioning** — downstream consumers of the markdown, the retrieval engine, or baselines to benchmark against?
2. **Mandate** — select-and-validate an off-the-shelf converter, or build a custom orchestrated pipeline?
3. **Evaluation optimization** — structural fidelity, downstream-task parity, provenance audit fields, or a weighted combination?

## Related Concepts

- [[pdf2md Repository Map]] — directory layout and component relationships
- [[twillm Architecture]] — the live wiki server runtime
- [[Agentpdf]] — an experimental C++ implementation of the pipeline
- [[Agent-Tuned PDF Conversion]] — iterative conversion methodology
- [[pdf2md Onboarding and Synthesis Brief]] — the canonical programme brief
- [[PDF-to-Markdown Pipeline]] — the conversion workflow
- [[DSA Document Management]] — organisational strategy
- [[PDF Conversion Tools]] — tool comparison
- [[PDF Conversion Evaluation]] — evaluation framework
- [[Recipe-Driven PDF Conversion]] — determinism and reproducibility
- [[Gold-Standard PDF Conversion Corpus]] — evaluation corpus
- [[Best-Source-First Document Conversion]] — routing strategy
- [[Owned Markdown versus Managed Knowledge]] — core design trade
- [[pdf2md Sources]] — bibliography hub
