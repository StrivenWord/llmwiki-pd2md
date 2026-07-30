---
title: pdf2md Sources
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf2md
  - bibliography
  - dsa-document-management
---

Curated bibliography for the [[pdf2md Project]]. Source: root `pdf-llm-sources.bib` (Zotero-ready BibTeX). Each entry links to its atomic literature note in this vault.

## Conversion Efficiency

- [[Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation]] — Duan (2026). Copy Lookup Decoding; up to 1.70× speedup. DOI: https://doi.org/10.1007/978-3-031-97141-9_3
- [[Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown]] — Duan (2026). EditTrans; up to 44.5% latency reduction. DOI: https://doi.org/10.1007/978-3-032-04614-7_13

## Source-First Conversion

- [[AI-Friendly LaTeX]] — Verhoeff (2026). LaTeX→Markdown/JSONL preprocessing for RAG. DOI: https://doi.org/10.48550/arXiv.2605.22923

## Evaluation Benchmarks

- [[From PDF to RAG-Ready]] — dos Santos et al. (2026). Converter comparison by downstream QA accuracy. DOI: https://doi.org/10.3390/app16105069
- [[Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion]] — Rigal et al. (2026). Unit-test evaluation with presentation-invariant scoring. DOI: https://doi.org/10.48550/arXiv.2602.11960

## Information Loss

- [[Meet Your New Client]] — Simmering et al. (2025). Chart/diagram loss during RAG ingestion. DOI: https://doi.org/10.48550/arXiv.2508.15817

## Reproducible Authoring

- [[Rxiv-Maker]] — Saraiva et al. (2026). MD→PDF reproducible manuscript engine. DOI: https://doi.org/10.48550/arXiv.2508.00836

## Retrieval and Synthesis

- [[PaperQA2]] — FutureHouse. Agentic RAG for scientific documents. https://github.com/Future-House/paper-qa

## Additional Sources (Not Yet in Vault Notes)

Additional concepts cited in the [[pdf2md Onboarding and Synthesis Brief]] that lack dedicated vault notes:

- **OmniDocBench** (CVPR 2025) — 1,600+ annotated pages, edit-distance for text, TEDS for tables.
- **Peters & Chin-Yee** — LLM summaries ~5× more likely to overgeneralize conclusions than human summaries.
- **Nielsen (1996, 2020)** — Usability critique of PDF for on-screen reading.
- **Lau et al. (2025)** — Elicit screening sensitivity drops from 96.9% to 37.9% under realistic search strategies.

## Source File Location

The BibTeX source file is at the repository root: `pdf-llm-sources.bib`. It is Zotero-ready (File → Import). Each entry includes DOI and/or URL. Machine-specific Zotero file paths (under `/Users/steve/...`) are not portable and have been omitted from vault notes.

## Related Concepts

- [[pdf2md Project]] — the research programme
- [[PDF Conversion Evaluation]] — evaluation framework
- [[Recipe-Driven PDF Conversion]] — where these sources ground the methodology
