---
title: Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - literature
  - pdf-conversion
  - efficiency
  - pdf2md
  - dsa-document-management
---

**Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown**
Duan, Changxu (2026)
ICDAR 2025 proceedings, LNCS 16023, pp. 221–241.
DOI: https://doi.org/10.1007/978-3-032-04614-7_13
arXiv: https://arxiv.org/abs/2512.18115

Introduces **EditTrans**, a hybrid editing-generation model for transforming academic PDFs to Markdown with substantially lower latency than end-to-end decoder transformers.

## Method

End-to-end transformer models regenerate all text — including dense body text already present in the PDF — wasting inference steps. EditTrans instead:

1. Uses a lightweight classifier fine-tuned from a Document Layout Analysis model (trained on 162,127 arXiv pages).
2. Identifies a queue of text segments from the PDF that can be directly copied.
3. Generates Markdown markup and edits only what needs to change — structural markup, tables, formulas, formatting — while copying the bulk text.

## Results

- Up to **44.5% latency reduction** compared to end-to-end decoder transformers.
- Quality maintained at the level of full-generation baselines.
- Code and reproducible dataset production scripts are open-sourced.

## Relevance to pdf2md

EditTrans demonstrates that academic PDF conversion can be significantly accelerated by treating it as an *editing* rather than a *generation* task. For the [[pdf2md Project]]'s scaling ambitions (corpora of tens of thousands), this approach is complementary to the [[Recipe-Driven PDF Conversion|recipe pipeline]] — efficiency gains without quality tradeoffs.

## Related Concepts

- [[Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation]] — complementary efficiency method via CLD
- [[Best-Source-First Document Conversion]] — routing strategy
- [[PDF-to-Markdown Pipeline]] — the conversion workflow
- [[pdf2md Sources]] — bibliography hub
