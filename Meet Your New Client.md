---
title: Meet Your New Client
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-28T21:07:37.882Z"
tags:
  - literature
  - pdf-conversion
  - rag
  - evaluation
  - pdf2md
  - dsa-document-management
review-status: "1"
---

**Meet Your New Client: Writing Reports for AI — Benchmarking Information Loss in Market Research Deliverables**
Simmering, Paul F., et al. (2025)
arXiv:2508.15817
DOI: https://doi.org/10.48550/arXiv.2508.15817

An empirical benchmark of information loss when PDF and PPTX market research reports are converted to Markdown and ingested into RAG systems. Directly measures how well an LLM can answer factual questions from converted documents.

## Design

- **Corpus**: Market research reports in PDF and PPTX formats.
- **Task**: Feed converted Markdown to an LLM and measure accuracy on factual questions with known ground-truth answers.
- **Comparison**: PDF vs. PPTX as source formats.

## Key Findings

### Text Survives; Charts and Diagrams Do Not
Text content is reliably extracted. Significant information is lost from complex objects like charts and diagrams — the most information-dense content in many reports is also the most fragile during conversion.

### Format Matters
PPTX (presentation) format preserves more structure than PDF for the same content, because it retains the author's structural intent (slide boundaries, title/body relationships) that PDF renders into flat layout.

### AI-Native Deliverables Needed
The authors argue that traditional report formats optimized for human readers are suboptimal for machine consumption. Specialized, AI-native deliverables are needed to ensure research insights are not lost during ingestion.

## Relevance to pdf2md

This study provides empirical evidence for two central claims in the [[pdf2md Onboarding and Synthesis Brief]]:

1. **The interpretive ceiling**: Even "successful" extraction loses chart/diagram information — the most information-dense content. This validates the need for [[Figmark|figure-aware extraction]].
2. **Best-source-first**: When an author's source format (PPTX, LaTeX) is available, it preserves more structure than the PDF derivative. Validates the [[Best-Source-First Document Conversion]] routing strategy.

The finding that text extracts reliably but charts fail also supports the design decision to pair structural extraction ([[PyMuPDF4LLM]], [[PDF Oxide]]) with figure-aware enrichment ([[Figmark]]).

## Related Concepts

- [[PDF Extraction Failure Modes]] — chart/diagram loss documented here
- [[Figmark]] — figure-aware extraction as a response
- [[Figure-Aware PDF Extraction]] — general method note
- [[Best-Source-First Document Conversion]] — routing to higher-fidelity sources
- [[From PDF to RAG-Ready]] — complementary benchmark on QA
- [[pdf2md Sources]] — bibliography hub
