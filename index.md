---
title: Index
created: "2026-07-27T18:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - index
  - dsa-document-management
---

# DSA PDF-to-Markdown Pipeline Vault

A research vault for postgraduate Data Science and Analytics work, based on the [[pdf2md Project]] programme. Focused on document management methodologies and the technical pipeline for converting academic PDF documents into structured markdown for statistical analysis — served through the [[twillm Architecture|twillm]] TiddlyWiki knowledge wiki.

> **Front door:** the [[Conversion Workflows]] portal compares every researched PDF-to-Markdown workflow side by side and is the best place to start reading. This Index is the complete catalogue.

## Conversion Workflows — Start Here

The researched workflows, compared in the [[Conversion Workflows]] portal:

- [[Conversion Workflows]] — **The portal**: what each workflow is for, when to use it, and where to drill down
- [[Recipe-Driven PDF Conversion]] — The reproducibility contract: pinned toolchain + YAML recipe + gold-standard validation
- [[Best-Source-First Document Conversion]] — Triage: LaTeX → born-digital → scanned routing before any conversion
- [[PyMuPDF4LLM]] — The primary Python batch workflow: one-line conversion, GNN layout analysis, hybrid OCR, RAG chunking
- [[Agent-Tuned PDF Conversion]] — The iterative workflow: convert → inspect → adjust heuristics → re-run (implemented by [[Agentpdf]])
- [[Figmark Workflow]] — The figure-aware workflow: every chart and diagram described in reading order, cached and auditable
- [[Figmark Service Mode]] — The deployment workflow: hardened air-gappable HTTP service, Mistral-OCR-compatible

## Featured: Figmark

*The unit of loss in figure-heavy PDFs is the chart, not the character.*

[[Figmark]] turns documents into LLM-ready Markdown where every figure is **described, not dropped** — answering the empirical finding of [[Meet Your New Client]] that text survives conversion while charts silently vanish. Vector diagrams that `get_images()` never sees are recovered; every description is indexed with page + bounding box in a `figures.json` provenance manifest built for auditable systematic review; and the description disk-cache makes reruns API-call-free. Pair it with [[PDF Oxide]] as the enrichment half of the two-tool split, run it standalone on chart-heavy reports, or deploy it air-gapped as a Mistral-OCR-compatible service.

**Read next:** [[Figmark Workflow]] · [[Figmark Service Mode]] · [[Figure-Aware PDF Extraction]] · [[Conversion Workflows]]

## The pdf2md Project

- [[pdf2md Project]] — Programme overview, design decisions, open questions, and relation to tdac-ac
- [[pdf2md Repository Map]] — Directory layout, component relationships, and key technical details
- [[pdf2md Onboarding and Synthesis Brief]] — Canonical programme brief (2026-07-17): PDF origins, conversion challenges, pipeline design, toolkit paper outline
- [[pdf2md Sources]] — Curated bibliography hub

## Core Pipeline

- [[PDF-to-Markdown Pipeline]] — The central workflow: ingestion, extraction, conversion, validation, and integration of academic papers
- [[PDF Conversion Tools]] — Comprehensive comparison of tools across Python, R, and command-line
- [[DSA Document Management]] — Organizational strategy, tagging conventions, naming patterns, and TiddlyWiki integration

## PDF Conversion — PyMuPDF Stack

Detailed technical notes on the primary conversion toolchain.

- [[PyMuPDF4LLM]] — Main conversion tool: full API spec, usage patterns, OCR system, framework integrations, licensing
- [[PyMuPDF Layout]] — GNN-based layout analysis module (CPU-only, PolyForm license)
- [[ONNX Runtime]] — Microsoft's inference engine: Execution Provider framework and hardware compatibility matrix
- [[RapidOCR]] — PaddleOCR→ONNX OCR engine: preferred plugin for PyMuPDF4LLM
- [[PyMuPDF]] — Low-level PDF engine (MuPDF binding); resolves the existing link

## PDF Conversion — Agentpdf C++ Stack

The C++ alternative conversion toolchain based on mainstream open-source libraries.

- [[Agentpdf]] — C++20 academic-PDF-to-Markdown converter: iterative agent-operated heuristic loop, Python-REPL-inspired console, local-only processing
- [[Agent-Tuned PDF Conversion]] — Methodology: human or AI agent iteratively inspects, adjusts runtime heuristics, and re-runs without recompilation
- [[Agentpdf Architecture]] — Implemented pipeline: DOM types, CLI/REPL, Poppler extraction, layout candidates, OCR gate, Markdown assembly
- [[Agentpdf Limitations]] — Known gaps: dead settings, discarded Leptonica results, scaffolded-but-unimplemented tables/lists, fixture-specific layout, missing license, reproducibility caveats
- [[Poppler]] — PDF rendering library (GPL-family): text extraction, metadata, page rasterization — the primary engine for Agentpdf
- [[Tesseract OCR]] — OCR engine (Apache-2.0): LSTM recognition, 100+ languages, used by Agentpdf, PyMuPDF4LLM, and Figmark
- [[Leptonica]] — Image processing library (BSD 2-Clause): skew detection, morphology, connected components — TBW in Agentpdf

## PDF Conversion — Complementary Tools

- [[PDF Oxide]] — Rust-core deterministic extraction; MIT/Apache-2.0; local MCP server
- [[Figmark]] — Figure-aware enrichment: AI-generated descriptions, provenance manifest, vector-diagram recovery
- [[Figmark Workflow]] — Operational CLI workflow: install, `config.yaml`, output anatomy, caching, recipe integration, limitations
- [[Figmark Service Mode]] — Container deployment: `/v1/convert` JSON contract, Mistral-OCR-compatible `/v1/ocr`, air-gapped posture
- [[Figure-Aware PDF Extraction]] — General methodology note for recovering figure content

## PDF Conversion — Evaluation & Methodology

- [[PDF Document Model]] — What PDF is: objects, layout vs. semantics, tagged PDF, ISO 32000
- [[PDF Extraction Failure Modes]] — Taxonomy: text, structure, content, OCR, and the interpretive ceiling
- [[PDF Conversion Evaluation]] — Framework: structural fidelity, content fidelity, downstream task parity
- [[Recipe-Driven PDF Conversion]] — Reproducibility contract: recipes, determinism, output frontmatter, directory architecture
- [[Gold-Standard PDF Conversion Corpus]] — Hand-curated validation set: sampling, reference Markdown, leakage control
- [[Best-Source-First Document Conversion]] — LaTeX→born-digital→scanned routing strategy
- [[Agent-Tuned PDF Conversion]] — Iterative inspect-adjust-rerun methodology (connected to recipes)
- [[Owned Markdown versus Managed Knowledge]] — Convert-and-own vs. query-and-rent: the central design trade
- [[PDF Converter Licensing]] — AGPL, PolyForm, MIT, Apache-2.0 comparison

## Literature Notes

Atomic notes for each source in the [[pdf2md Sources|bibliography]].

- [[From PDF to RAG-Ready]] — Santos et al. (2026). Converter comparison by QA accuracy; data-prep dominance.
- [[Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion]] — Rigal et al. (2026). Presentation-invariant unit-test scoring.
- [[Meet Your New Client]] — Simmering et al. (2025). Chart/diagram information loss during RAG ingestion.
- [[AI-Friendly LaTeX]] — Verhoeff (2026). LaTeX→Markdown preprocessing; source-first philosophy.
- [[Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation]] — Duan (2026). Copy Lookup Decoding; 1.70× speedup.
- [[Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown]] — Duan (2026). EditTrans; 44.5% latency reduction.
- [[Rxiv-Maker]] — Saraiva et al. (2026). MD→PDF reproducible manuscript engine.
- [[PaperQA2]] — FutureHouse. Agentic RAG for scientific documents with citations.

## Browse by Theme

**Workflows** — [[Conversion Workflows]] · [[PDF-to-Markdown Pipeline]] · [[Recipe-Driven PDF Conversion]] · [[Best-Source-First Document Conversion]] · [[Agent-Tuned PDF Conversion]] · [[Figmark Workflow]] · [[Figmark Service Mode]]

**Tools** — [[PyMuPDF4LLM]] · [[PyMuPDF Layout]] · [[PyMuPDF]] · [[Agentpdf]] · [[PDF Oxide]] · [[Figmark]] · [[RapidOCR]] · [[ONNX Runtime]] · [[PaperQA2]] · [[Rxiv-Maker]]

**Libraries** — [[Poppler]] · [[Tesseract OCR]] · [[Leptonica]] · [[ONNX Runtime]]

**Methodology & Evaluation** — [[PDF Document Model]] · [[PDF Extraction Failure Modes]] · [[PDF Conversion Evaluation]] · [[Gold-Standard PDF Conversion Corpus]] · [[Owned Markdown versus Managed Knowledge]] · [[PDF Converter Licensing]] · [[Figure-Aware PDF Extraction]] · [[DSA Document Management]]

**Literature** — [[From PDF to RAG-Ready]] · [[Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion]] · [[Meet Your New Client]] · [[AI-Friendly LaTeX]] · [[Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation]] · [[Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown]] · [[Rxiv-Maker]] · [[PaperQA2]]

**Programme** — [[pdf2md Project]] · [[pdf2md Repository Map]] · [[pdf2md Onboarding and Synthesis Brief]] · [[pdf2md Sources]]

**Platform** — [[twillm Architecture]] · [[twillm CLI]] · [[twillm Dynamic Store]] · [[twillm Testing and CI]] · [[TiddlyWiki Frontmatter Round-Trip]] · [[TiddlyWiki Title and Filename Identity]]

## Machine Learning Concepts (Demo Content)

Tiddlers forming a coherent knowledge graph about Transformer architecture, preserved from the demo vault and cross-referenced to the DSA pipeline.

### Architecture
- [[Transformer]] — The foundational neural network architecture (Vaswani et al., 2017)
- [[Architecture]] — Topic hub for structural components of Transformers and LLMs
- [[Layer Normalization]] — Normalization technique for stable training of deep stacks
- [[Positional Encoding]] — Methods for injecting sequence order into parallel processing
- [[RoPE]] — Rotary Position Embedding, used in Llama and most modern LLMs

### Attention
- [[Attention]] — Topic hub for the attention family of operations
- [[Attention Mechanism]] — The general framework: weighted sums over input positions
- [[Bahdanau Attention]] — The original attention mechanism (2014) for neural machine translation
- [[Self-Attention]] — Queries, keys, and values from the same sequence; core of the Transformer
- [[Multi-Head Attention]] — Parallel attention operations with different learned projections

### Position
- [[Position]] — Topic hub for sequence order representation

### Inference
- [[Inference]] — Topic hub for text generation (vs. training)
- [[KV Cache]] — Inference-time optimization avoiding recomputation of attention keys/values

### Tokenization
- [[Tokenization]] — Converting text to integer IDs; relevant to PDF conversion output

## Human-Written Notes

Notes authored during experimentation with the twillm system.

- [[Coexistance of .md and .tid files]] — How twillm handles dual file formats
- [[Directories are ignored]] — How TiddlyWiki indexes files across subdirectories
- [[links: What side anchors?]] — Wikilink syntax differences between TiddlyWiki and Obsidian
- [[A New Note]] — Testing note

## twillm Architecture

Notes documenting the software platform that serves this vault.

- [[twillm Architecture]] — Runtime design and data flow: CLI, template, materialized wiki, dynamic store
- [[twillm CLI]] — Command-line interface: vault detection, plugins, passthrough, npm scripts
- [[twillm Dynamic Store]] — Filesystem watching, save filter, relative paths, persistence model
- [[TiddlyWiki Frontmatter Round-Trip]] — YAML deserialization/serialization behaviour for `.md` files
- [[TiddlyWiki Title and Filename Identity]] — Title precedence, filename sanitization, namespace flattening, collision risks
- [[twillm Testing and CI]] — Smoke test coverage, nightly upstream drift check, known gaps

### Key Platform Properties

- **Vault server**: `twillm vault` → http://localhost:8080 (live filesystem watching, bidirectional editing)
- **Node.js ≥22** required
- **TiddlyWiki**: unreleased `bidirectional-filesystem` branch (PR [#9806](https://github.com/TiddlyWiki/TiddlyWiki5/pull/9806))
- **Materialization**: `template-wiki/` → `twillm-wiki/` (copy missing files, never overwrite)
- **Persistence**: non-system, non-shell tiddler saves written back to `vault/`
- **Static rendering**: `npm run build` → `twillm-wiki/output/*.html`
- **License**: BSD-3-Clause (twillm); AGPL/PolyForm (PDF tools); MIT/Apache (ONNX, RapidOCR, PDF Oxide, Figmark)

## System

- [[Log]] — Master log of all vault development activities
- [[Log - 2026-07-28 - figmark workflow expansion]] — Figmark workflow notes, Conversion Workflows portal, hypertextual restructure
- [[Log - 2026-07-27 - Vault Preparation for DSA PDF-to-Markdown Pipeline]] — Initial vault preparation
- [[Log - 2026-07-27 - PyMuPDF4LLM and ONNX Runtime notes]] — PyMuPDF stack documentation
- [[Log - 2026-07-27 - pdf2md repository integration]] — Repository integration and programme documentation
- [[Log - 2026-07-27 - agentpdf and core libraries]] — Agentpdf C++ stack and core libraries

## Tag Index

### By Purpose
- **dsa-document-management** — all pipeline, evaluation, methodology, licensing, project, twillm, and management notes
- **pdf2md** — [[pdf2md Project]], [[pdf2md Repository Map]], [[pdf2md Onboarding and Synthesis Brief]], [[pdf2md Sources]], methodology notes, evaluation notes, Figmark notes, PDF Oxide, [[Figure-Aware PDF Extraction]], tool comparison, [[Recipe-Driven PDF Conversion]], [[Gold-Standard PDF Conversion Corpus]], [[Best-Source-First Document Conversion]], [[Owned Markdown versus Managed Knowledge]], [[PDF Converter Licensing]], all literature notes, [[twillm Architecture]], platform notes
- **pdf-conversion** — pipeline, tools, workflows, evaluation, failure modes, methodology, document model, recipe, figure extraction, licensing, literature notes
- **workflow** — [[Conversion Workflows]], [[Figmark Workflow]], [[Figmark Service Mode]], [[Figmark]]
- **figure-extraction** — [[Figmark]], [[Figmark Workflow]], [[Figmark Service Mode]], [[Figure-Aware PDF Extraction]]
- **air-gapped-llm** — [[Figmark]], [[Figmark Service Mode]]
- **twillm** — [[twillm Architecture]], [[twillm CLI]], [[twillm Dynamic Store]], [[twillm Testing and CI]], [[TiddlyWiki Frontmatter Round-Trip]], [[TiddlyWiki Title and Filename Identity]], [[pdf2md Repository Map]]
- **machine-learning** — All demo content in `folder-test/`
- **human-written** — [[Coexistance of .md and .tid files]], [[Directories are ignored]], [[links: What side anchors?]], [[A New Note]]
- **about-twillm** — Human-written platform notes
- **ocr** — [[PyMuPDF4LLM]], [[ONNX Runtime]], [[RapidOCR]]
- **onnx-runtime** — [[ONNX Runtime]]
- **hardware** — [[ONNX Runtime]]
- **api** — [[PyMuPDF4LLM]]
- **licensing** — [[PyMuPDF Layout]], [[PDF Converter Licensing]]
- **tools** — [[PDF Conversion Tools]], [[PyMuPDF4LLM]], [[PyMuPDF Layout]], [[ONNX Runtime]], [[RapidOCR]], [[PyMuPDF]], [[Figmark]], [[Figmark Workflow]], [[Figmark Service Mode]], [[PDF Oxide]], [[PaperQA2]]
- **python** — [[PyMuPDF4LLM]], [[PyMuPDF Layout]], [[RapidOCR]], [[PyMuPDF]]
- **cpp** — [[Agentpdf]], [[Agentpdf Architecture]], [[Agentpdf Limitations]], [[Poppler]], [[Tesseract OCR]], [[Leptonica]]
- **image-processing** — [[Leptonica]]
- **local-processing** — [[Agentpdf]], [[Agent-Tuned PDF Conversion]]
- **agentic** — [[Agent-Tuned PDF Conversion]]

### By Type
- **Portal** — [[Conversion Workflows]], [[Index]]
- **Concept** — [[Attention Mechanism]], [[Bahdanau Attention]], [[Self-Attention]], [[Multi-Head Attention]], [[KV Cache]], [[Layer Normalization]], [[Positional Encoding]], [[RoPE]], [[Tokenization]], [[Transformer]]
- **Topic** — [[Attention]], [[Architecture]], [[Inference]], [[Position]]
- **Paper / literature** — [[Bahdanau Attention]], [[From PDF to RAG-Ready]], [[Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion]], [[Meet Your New Client]], [[AI-Friendly LaTeX]], [[Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation]], [[Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown]], [[Rxiv-Maker]], [[PaperQA2]]
- **Log** — [[Log]], [[Log - 2026-07-28 - figmark workflow expansion]], [[Log - 2026-07-27 - Vault Preparation for DSA PDF-to-Markdown Pipeline]], [[Log - 2026-07-27 - PyMuPDF4LLM and ONNX Runtime notes]], [[Log - 2026-07-27 - pdf2md repository integration]], [[Log - 2026-07-27 - agentpdf and core libraries]]

## Directory Structure

```
vault/
  index.md                                                   — This file
  Log.tid                                                    — Master log tiddler
  Log - 2026-07-28 - figmark workflow expansion.tid          — Latest activity log
  Log - 2026-07-27 - ...tid (4 files)                        — Earlier activity logs

  Conversion Workflows.md                                    — Workflow portal (front door)
  Figmark Workflow.md, Figmark Service Mode.md               — Figmark operational notes

  pdf2md Project.md, pdf2md Repository Map.md                — Project and repository
  pdf2md Onboarding and Synthesis Brief.md                   — Programme brief
  pdf2md Sources.md                                          — Bibliography hub

  PDF-to-Markdown Pipeline.md                                — Core pipeline
  DSA Document Management.md                                 — Organisational strategy
  PDF Conversion Tools.md                                    — Tools comparison
  PDF Document Model.md                                      — What PDF is
  PDF Extraction Failure Modes.md                            — Failure taxonomy
  PDF Conversion Evaluation.md                               — Evaluation framework
  Recipe-Driven PDF Conversion.md                            — Reproducibility framework
  Gold-Standard PDF Conversion Corpus.md                     — Validation corpus
  Best-Source-First Document Conversion.md                   — Routing strategy
  Owned Markdown versus Managed Knowledge.md                 — Core design trade
  PDF Converter Licensing.md                                 — Licensing comparison
  Figure-Aware PDF Extraction.md                             — Figure enrichment methodology

  PyMuPDF4LLM.md                                             — Main conversion tool
  PyMuPDF Layout.md                                          — Layout analysis module
  ONNX Runtime.md                                            — Inference engine
  RapidOCR.md                                                — OCR engine
  PyMuPDF.md                                                 — Base PDF library
  Figmark.md                                                 — Figure-aware tool
  PDF Oxide.md                                               — Deterministic extraction tool

  [8 literature notes]                                       — From PDF to RAG-Ready, AI-Friendly LaTeX, etc.

  Agentpdf.md, Agentpdf Architecture.md                       — C++ converter and pipeline
  Agent-Tuned PDF Conversion.md, Agentpdf Limitations.md      — Methodology and caveats
  Poppler.md, Tesseract OCR.md, Leptonica.md                  — Core C/C++ libraries

  twillm Architecture.md, twillm CLI.md, twillm Dynamic Store.md  — Platform documentation
  TiddlyWiki Frontmatter Round-Trip.md
  TiddlyWiki Title and Filename Identity.md
  twillm Testing and CI.md

  Coexistance of .md and .tid files.tid                       — Human-written platform notes
  Directories are ignored.tid, links_ What side anchors_.md
  New Note.md

  folder-test/                                               — Demo ML content (14 tiddlers)
  .obsidian/app.json
```
