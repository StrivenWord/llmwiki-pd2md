---
title: Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - literature
  - pdf-conversion
  - efficiency
  - pdf2md
  - dsa-document-management
---

**Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation**
Duan, Changxu (2026)
NLDB 2025 proceedings, LNCS 15836, pp. 34–48.
DOI: https://doi.org/10.1007/978-3-031-97141-9_3
arXiv: https://arxiv.org/abs/2512.18122
Code: https://github.com/Fireblossom/CopyLookup

Introduces **Copy Lookup Decoding (CLD)**, a method for accelerating VLM-based PDF-to-Markdown conversion by exploiting the high n-gram overlap between PDF source text and generated Markdown.

## Method

End-to-end decoder transformers that convert PDF screenshots to Markdown generate text token-by-token from scratch — inefficient when much of the Markdown content matches text already present in the PDF. CLD modifies Prompt Lookup Decoding (PLD) to:

1. Extract candidate n-gram sequences directly from the PDF's text layer.
2. Use those candidates to accelerate the transformer's autoregressive decoding.
3. Accept candidates that match, reject those that don't — quality is maintained at the original level.

## Results

- Up to **1.70× speedup** at original quality.
- Codebase open-sourced on GitHub.

## Relevance to pdf2md

CLD is relevant for scaling: once the [[Recipe-Driven PDF Conversion|recipe]] is validated and running at corpus scale (tens of thousands of documents), conversion speed becomes a throughput bottleneck. The efficiency gain from copy-from-source decoding complements the [[Best-Source-First Document Conversion|best-source-first]] philosophy — when the source text is already extractable, decoding it is faster than regenerating it.

## Related Concepts

- [[Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown]] — complementary efficiency method
- [[Best-Source-First Document Conversion]] — the routing strategy
- [[PDF-to-Markdown Pipeline]] — the conversion workflow
- [[pdf2md Sources]] — bibliography hub
