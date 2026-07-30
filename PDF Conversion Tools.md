---
title: PDF Conversion Tools
created: "2026-07-27T18:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - pdf-conversion
  - tools
  - comparison
  - dsa-document-management
  - pdf2md
---

A survey of tools and libraries for converting PDF documents to markdown, organized by programming language and approach. This is a foundational reference for building the [[PDF-to-Markdown Pipeline]]. For how these tools compose into end-to-end, reproducible runs, see the [[Conversion Workflows]] portal.

## Python

### pdfplumber
- **Strengths**: Excellent table extraction, precise text positioning, good for structured documents
- **Weaknesses**: Requires manual layout reconstruction, no built-in markdown output
- **Best for**: Academic papers with complex tables and multi-column layouts

### PyMuPDF (fitz)
- **Strengths**: Fast, supports OCR via Tesseract integration, extracts text/images/blocks
- **Weaknesses**: Layout reconstruction is manual, markdown output requires custom code
- **Best for**: Low-level PDF manipulation; use [[PyMuPDF4LLM]] for high-level conversion

### PyMuPDF4LLM
- **Strengths**: One-line `to_markdown()`, layout-aware via GNN (CPU-only), hybrid OCR (selective, ~50% time saved), multi-column/table/header detection, LlamaIndex/LangChain integration, page chunking for RAG, 10-250× cheaper than vision-LLM extraction
- **Weaknesses**: pymupdf-layout has PolyForm Noncommercial license (commercial deployment requires Artifex license); equation extraction less specialized than Nougat/Marker
- **Dependencies**: PyMuPDF (auto-installed), [[PyMuPDF Layout]] (auto-installed, GNN-based), optional [[RapidOCR]] → [[ONNX Runtime]] for enhanced OCR
- **Best for**: General-purpose academic paper conversion, RAG pipeline ingestion, batch processing on CPU-only hardware
- **See**: [[PyMuPDF4LLM]], [[PyMuPDF Layout]], [[RapidOCR]], [[ONNX Runtime]]

### marker
- **Strengths**: End-to-end PDF-to-markdown, handles equations and tables, uses deep learning
- **Weaknesses**: GPU recommended for speed, heavier dependency stack
- **Best for**: Academic papers with equations, tables, and complex formatting

### docling (IBM)
- **Strengths**: IBM's open-source document conversion, strong table and figure handling
- **Weaknesses**: Relatively new, evolving API
- **Best for**: Enterprise-grade document processing pipelines

### Nougat (Meta)
- **Strengths**: Transformer-based, excellent for scientific papers with equations
- **Weaknesses**: GPU required, slow on CPU, model size is large
- **Best for**: Papers with heavy mathematical content

### Grobid
- **Strengths**: Specialized for scholarly documents, extracts structured metadata, references, sections
- **Weaknesses**: Java dependency, server-based architecture
- **Best for**: Bibliometric analysis, citation extraction, structured metadata

## R

### pdftools
- **Strengths**: Simple API, good for text extraction, integrates with R workflows
- **Weaknesses**: Limited layout handling, no markdown output
- **Best for**: Quick text extraction in R-based analysis pipelines

### tabulizer
- **Strengths**: Table extraction via Java-based tabula
- **Weaknesses**: Java dependency, limited to tables
- **Best for**: Extracting tabular data from PDFs for statistical analysis

## C++ / Compilation-Based

### Agentpdf
- **Strengths**: Iterative agent-operated heuristic loop — inspect output, adjust runtime JSON heuristics or page overrides, re-run without recompilation; Python-REPL-inspired interactive console; C++20 native code; fully local processing (no network calls, no cloud); consistent paragraph/word-ordering for stochastic text analysis; uses mainstream C/C++ libraries ([[Poppler]], [[Tesseract OCR]], [[Leptonica]])
- **Weaknesses**: Currently TDD-in-progress (v0.1.0); table/list extraction is scaffolding without producers; layout detection is fixture-specific; several dead settings (`ocr_workers`, `skew_tolerance_deg`); Leptonica analysis computed but discarded; no project LICENSE file; no pinned dependency manifest or container image; build-from-source only
- **Best for**: Research on iterative, geometry-aware document conversion; local-only processing; agent-operated or REPL-driven workflows
- **See**: [[Agentpdf]], [[Agentpdf Architecture]], [[Agent-Tuned PDF Conversion]], [[Agentpdf Limitations]], [[Poppler]], [[Tesseract OCR]], [[Leptonica]]

## Command-Line / Multi-Language

### pdftotext ([[Poppler]])
- **Strengths**: Fast, ubiquitous, simple; ships with Poppler
- **Weaknesses**: No layout preservation, no tables
- **Best for**: Simple text extraction as a preprocessing step
- **See**: [[Poppler]]

### pandoc
- **Strengths**: Universal document converter, supports many input/output formats
- **Weaknesses**: PDF input is limited (uses pdftotext internally)
- **Best for**: Converting already-extracted content between formats

### PDF Oxide
- **Strengths**: Rust-core deterministic extraction (text, tables, styled spans, character positions), MIT/Apache-2.0 license, local MCP server for in-session extraction by coding agents
- **Weaknesses**: Never-1.0 versioning (API stability risk); table fidelity on complex academic layouts is unbenchmarked; "100% pass rate" claim measures doesn't-crash, not accuracy
- **Best for**: Deterministic base layer under enrichment passes; deployments requiring permissive licensing
- **See**: [[PDF Oxide]], [[Figmark]]

### Figmark
- **Strengths**: Figure-aware extraction — replaces figures/charts with AI-generated descriptions in reading order; `figures.json` provenance manifest for audit; air-gappable with local vision model; catches vector diagrams that standard `get_images()` misses; description disk-cache makes reruns API-call-free
- **Weaknesses**: Bus-factor-one (single maintainer); borderless tables still fall through; colour attribution accuracy on multi-series charts degrades on small local models
- **Best for**: Enrichment layer paired with deterministic extraction (Figmark + [[PDF Oxide]] or [[PyMuPDF4LLM]]); standalone conversion of born-digital, chart-heavy documents; air-gapped OCR backend for local RAG stacks
- **See**: [[Figmark]], [[Figmark Workflow]], [[Figmark Service Mode]], [[Figure-Aware PDF Extraction]]

### Mathpix
- **Strengths**: Best-in-class equation recognition, handles full pages
- **Weaknesses**: Paid API, rate limits
- **Best for**: Papers with heavy mathematical content where accuracy is critical

## Selection Criteria for DSA Pipeline

When choosing tools for the [[PDF-to-Markdown Pipeline]], consider:

1. **Document type** -- Scanned vs. born-digital, equation density, table complexity
2. **Throughput needs** -- Batch processing vs. interactive use
3. **Accuracy requirements** -- Statistical analysis demands high fidelity
4. **Language support** -- Non-English papers may need different OCR
5. **Integration** -- How the tool fits into existing R/Python analysis workflows
6. **Licensing** -- [[PyMuPDF4LLM]] is AGPL-3.0 (free for open source); its layout module is PolyForm Noncommercial (requires commercial license for proprietary use)

## Academic Context

The benchmark by Santos et al. (2026) ["From PDF to RAG-Ready"](https://arxiv.org/abs/2604.04948) evaluated Docling, MinerU, Marker, and DeepSeek-OCR across 21 pipeline configurations for downstream QA accuracy on 36 Portuguese administrative documents (1706 pages). Key finding: metadata enrichment and hierarchy-aware chunking contributed more to accuracy than the conversion framework itself. PyMuPDF4LLM was not included in this study, representing a gap in the comparative literature for tools that use GNN-based layout analysis rather than vision models.

## Related Concepts

- [[Conversion Workflows]] -- how these tools compose into end-to-end workflows
- [[PDF-to-Markdown Pipeline]] -- the overall workflow these tools serve
- [[DSA Document Management]] -- the organizational context
- [[PDF Converter Licensing]] -- licensing comparison across tools
- [[pdf2md Onboarding and Synthesis Brief]] -- the programme brief placing these tools in context
- [[Figure-Aware PDF Extraction]] -- the enrichment approach complementing extraction
- [[Transformer]] -- architecture used by some modern PDF parsing models (Nougat, Marker)
- [[Tokenization]] -- relevant when converted text feeds into language models
