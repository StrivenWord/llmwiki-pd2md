---
title: PDF-to-Markdown Pipeline
created: "2026-07-27T18:00:00.000Z"
modified: "2026-07-28T21:24:20.861Z"
tags:
  - dsa-document-management
  - pdf-conversion
  - pipeline
  - methodology
review-status: "1"
---

The PDF-to-Markdown pipeline is the core technical workflow enabling research in [[DSA Document Management]] for postgraduate Data Science and Analytics work. Academic journal articles arrive as PDFs and must be converted to structured markdown for statistical analysis, content mining, and knowledge graph construction within this vault.

> **This note describes the abstract pipeline. For the concrete, researched workflows that instantiate it — compared side by side — see the [[Conversion Workflows]] portal.**

## Why PDF-to-Markdown?

PDF is a presentation format, not a data format. Extracting meaningful structure -- headings, paragraphs, tables, equations, figures, references -- requires specialized tools. Markdown provides a lightweight, human-readable, and machine-parseable intermediate format suitable for:

- **Text mining** and natural language processing on article content
- **Reference extraction** for citation network analysis
- **Table parsing** for quantitative data extraction
- **Knowledge graph construction** linking concepts across papers
- **Version control** and collaborative annotation

## Pipeline Stages

1. **Ingestion** -- PDF files are collected and catalogued with metadata
2. **Extraction** -- Text, structure, tables, and figures are extracted using PDF mining tools
3. **Conversion** -- Extracted content is formatted as structured markdown
4. **Validation** -- Output is checked for completeness and accuracy
5. **Integration** -- Markdown files are placed in the vault with appropriate tags and wikilinks

## Key Challenges

- **Mathematical equations** -- LaTeX extraction and rendering
- **Tables** -- Preserving structure and cell relationships
- **Multi-column layouts** -- Correct reading order reconstruction
- **Figures and captions** -- Separate extraction for visual content analysis
- **References** -- Structured citation extraction for bibliometric analysis
- **Scanned PDFs** -- OCR required for image-based documents

## Tools and Approaches

### Primary Tool: PyMuPDF4LLM

[[PyMuPDF4LLM]] is the recommended tool for this pipeline. It provides:
- One-line conversion: `pymupdf4llm.to_markdown("paper.pdf")`
- CPU-only layout analysis via [[PyMuPDF Layout]] (GNN trained on PDF internals)
- Hybrid OCR via [[RapidOCR]] → [[ONNX Runtime]] or [[Tesseract OCR]]
- Page chunking with metadata for RAG vector stores
- LlamaIndex and LangChain integration

### Alternative: Agentpdf (C++ native)

[[Agentpdf]] is an experimental C++20 converter providing an [[Agent-Tuned PDF Conversion|agent-tuned conversion]] model:
- Iterative inspect-adjust-rerun loop via Python-REPL-inspired interactive console
- Runtime-adjustable JSON heuristics and per-page geometry overrides
- Built on [[Poppler]], [[Tesseract OCR]], and [[Leptonica]]
- Fully local, no network calls, no cloud dependency
- Currently in test-driven development (v0.1.0)

See [[PDF Conversion Tools]] for a comprehensive comparison of available software across programming languages, [[PyMuPDF4LLM]] for the Python API reference, and [[Agentpdf Architecture]] for the C++ pipeline design.

### Enrichment: Figmark

[[Figmark]] adds figure-awareness to any base extraction: AI-generated descriptions replace each chart and vector diagram in reading order, with a `figures.json` provenance manifest for audit. Run it standalone for born-digital, chart-heavy documents, or paired with [[PDF Oxide]]/[[PyMuPDF4LLM]] in a two-tool split. See [[Figmark Workflow]] for the CLI recipe and [[Figmark Service Mode]] for the air-gapped HTTP deployment.

## Related Concepts

- [[Conversion Workflows]] -- the portal comparing all researched workflows
- [[DSA Document Management]] -- the broader organizational strategy
- [[pdf2md Project]] -- the research programme this pipeline serves
- [[Recipe-Driven PDF Conversion]] -- the reproducibility framework
- [[PDF Conversion Evaluation]] -- how pipeline output is measured
- [[PDF Extraction Failure Modes]] -- what the pipeline must handle
- [[Best-Source-First Document Conversion]] -- routing strategy
- [[Figure-Aware PDF Extraction]] -- enrichment for figure content
- [[Owned Markdown versus Managed Knowledge]] -- the core trade
- [[Agent-Tuned PDF Conversion]] -- iterative conversion methodology
- [[PDF Converter Licensing]] -- tool licensing implications
- [[Poppler]] -- the PDF rendering library used by agentpdf
- [[Tesseract OCR]] -- the OCR engine used by multiple pipeline tools
- [[Leptonica]] -- the image processing library
- [[Transformer]] -- attention-based models used in some modern PDF parsing approaches
- [[Tokenization]] -- relevant when feeding converted text into language models for analysis
- [[Log]] -- each conversion batch is logged here

---

**Workflows:** [[Conversion Workflows]] · [[PDF-to-Markdown Pipeline]] · [[Recipe-Driven PDF Conversion]] · [[Best-Source-First Document Conversion]] · [[Agent-Tuned PDF Conversion]] · [[Figmark Workflow]] · [[Figmark Service Mode]]
