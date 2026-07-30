---
title: From PDF to RAG-Ready
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - literature
  - pdf-conversion
  - evaluation
  - rag
  - pdf2md
  - dsa-document-management
---

**From PDF to RAG-Ready: Evaluating Document Conversion Frameworks for Domain-Specific Question Answering**
dos Santos, José Guilherme Marques, et al. (2026)
*Applied Sciences*, 16(10), 5069.
DOI: https://doi.org/10.3390/app16105069
arXiv: https://arxiv.org/abs/2604.04948

The most rigorous comparative evaluation of PDF-to-Markdown conversion frameworks to date, measuring the impact of document processing on downstream QA accuracy rather than structural extraction metrics alone.

## Design

- **Corpus**: 36 Portuguese administrative documents (1,706 pages, ~492K words).
- **Question set**: 50 factual questions requiring retrieval from specific sections.
- **Frameworks tested**: Docling, MinerU, Marker, DeepSeek OCR.
- **Configurations**: 21 pipeline variants varying conversion tool, cleaning transformations, splitting strategy, and metadata enrichment.
- **Evaluation**: LLM-as-judge scoring over 50 independent runs per configuration.
- **Statistics**: Wilcoxon signed-rank tests with Cohen's d effect sizes.
- **Baselines**: Naïve PDFLoader (86.2%) and hand-curated Markdown (91.3%).

## Key Findings

### Surpassing the Intuitive Ceiling
Docling with hierarchical splitting and image descriptions achieved **94.1% (±1.6%)** QA accuracy — **beating hand-curated Markdown** (91.3%). This overturns the assumption that manual curation represents a quality ceiling.

### Data-Prep Dominance
Chunking strategy and metadata enrichment contributed more to accuracy than the converter choice itself. The converter is necessary, but it is not where most of the accuracy lives.

### Table-Dependent Questions Drive the Largest Gap
A 33-percentage-point gap between basic and hierarchical splitting on table-dependent questions, confirming that structural preservation of complex objects (tables) is the dominant failure mode.

### GraphRAG Underperformance
An exploratory GraphRAG implementation achieved only 82%, compared to 94.1% for basic RAG with good chunking.

## Relevance to pdf2md

This study directly validates the [[Recipe-Driven PDF Conversion|recipe-driven approach]]: the recipe's `chunking` and metadata-enrichment decisions matter more than the converter selection. It also demonstrates that downstream-task parity is the most decision-useful evaluation metric and that doc-class-stratified analysis is essential (33pp gap on table questions).

**Caveat**: The study evaluated Docling, MinerU, Marker, and DeepSeek OCR. It did **not** evaluate [[PyMuPDF4LLM]], so claims about PyMuPDF4LLM's relative performance are not directly supported by this evidence. A comparative evaluation including PyMuPDF4LLM would be needed.

## Related Concepts

- [[PDF Conversion Evaluation]] — evaluation framework this study exemplifies
- [[Gold-Standard PDF Conversion Corpus]] — gold-standard design
- [[PDF Extraction Failure Modes]] — table-dependent failures documented here
- [[Recipe-Driven PDF Conversion]] — the pipeline approach this study validates
- [[pdf2md Sources]] — bibliography hub
