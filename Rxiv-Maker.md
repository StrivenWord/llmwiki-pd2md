---
title: Rxiv-Maker
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - literature
  - markdown
  - reproducibility
  - authoring
  - pdf2md
  - dsa-document-management
---

**Rxiv-Maker: an automated template engine for streamlined scientific publications**
Saraiva, Bruno M., et al. (2026)
arXiv:2508.00836
DOI: https://doi.org/10.48550/arXiv.2508.00836

A framework that converts simple Markdown files into professionally typeset, publication-ready PDFs, with the distinguishing feature of executing embedded code to produce self-updating manuscripts where figures and statistical values are generated directly from source data.

## Key Features

- **Executable code**: Figures and statistical values are generated from source data during compilation — the final document is always current and fully reproducible.
- **Self-updating manuscript**: Data changes automatically propagate to figures and tables.
- **Standard tools**: Git for version control, VS Code for authoring.
- **Additional features**: Word/DOCX export, track-changes via latexdiff, VS Code extension, content-based caching, Mermaid diagram generation, containerized builds.

## Relevance to pdf2md

Rxiv-Maker is relevant to the pdf2md project as a model for reproducible authoring — the same principles (version-pinned toolchain, provenance recording, executable reproducibility) that govern the [[Recipe-Driven PDF Conversion|conversion pipeline]] from PDF→MD also govern the authoring pipeline from MD→PDF. The recipe-driven approach to conversion mirrors Rxiv-Maker's approach to manuscript generation.

The paper's authoring workflow (Markdown + code → reproducible publication) is the inverse of the pdf2md workflow (PDF → Markdown → analysis), forming a complete round-trip vision for reproducible academic publishing.

## Related Concepts

- [[Recipe-Driven PDF Conversion]] — the conversion counterpart
- [[PDF-to-Markdown Pipeline]] — the conversion workflow
- [[DSA Document Management]] — organizational strategy
- [[pdf2md Sources]] — bibliography hub
