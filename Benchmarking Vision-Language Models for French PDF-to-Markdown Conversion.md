---
title: Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - literature
  - pdf-conversion
  - evaluation
  - vlm
  - pdf2md
  - dsa-document-management
---

**Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion**
Rigal, Bruno, et al. (2026)
arXiv:2602.11960
DOI: https://doi.org/10.48550/arXiv.2602.11960

A benchmark evaluating VLMs for PDF-to-Markdown conversion on challenging French documents, with a focus on evaluation methodology that discounts harmless formatting variance.

## Design

- **Corpus**: Difficult pages selected via model-disagreement sampling from 60,000 French documents.
- **Document classes**: Handwritten forms, complex layouts, dense tables, graphics-rich pages.
- **Models evaluated**: 15 models, spanning proprietary and open-weights systems.
- **Evaluation methodology**: Unit-test-style checks targeting concrete failure modes (text presence, reading order, local table constraints), combined with category-specific normalization to discount presentation-only variance.

## Key Insights for Evaluation Design

### Presentation-Only Variance Should Be Discounted
Formatting differences like line breaks, list segmentation, and alternative table renderings are largely irrelevant for downstream use. Raw edit distance over-penalizes these harmless differences. Unit-test-style checks that target concrete *failure modes* produce fairer, more decision-useful scores.

### Model-Disagreement Sampling
Selecting benchmark pages where models disagree — rather than randomly — yields a more efficient, information-rich evaluation set.

### Category-Specific Normalization
Different document categories (tables, handwriting, layouts) require different evaluation strategies. One-size-fits-all metrics obscure category-specific weaknesses.

## Relevance to pdf2md

This study provides methodological guidance for the [[PDF Conversion Evaluation]] framework:
1. The unit-test evaluation pattern is superior to raw edit distance.
2. Presentation-only variance must be accounted for in the gold-standard corpus.
3. Model-disagreement sampling is a construction strategy for the [[Gold-Standard PDF Conversion Corpus]].
4. Category-specific reporting (as supported by the [[Recipe-Driven PDF Conversion|recipe error profiles]]) is essential.

## Related Concepts

- [[PDF Conversion Evaluation]] — evaluation framework
- [[Gold-Standard PDF Conversion Corpus]] — corpus construction
- [[From PDF to RAG-Ready]] — complementary benchmark with downstream QA parity
- [[Recipe-Driven PDF Conversion]] — where evaluation metrics are recorded
- [[pdf2md Sources]] — bibliography hub
