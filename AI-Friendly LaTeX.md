---
title: AI-Friendly LaTeX
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - literature
  - latex
  - pdf-conversion
  - rag
  - pdf2md
  - dsa-document-management
---

**AI-Friendly LaTeX: Using LaTeX Code as a Knowledge Source for Retrieval-Augmented Generation**
Verhoeff, Tom (2026)
arXiv:2605.22923
DOI: https://doi.org/10.48550/arXiv.2605.22923

Argues that for mathematical and technical material, the original LaTeX source is a better starting point for RAG than a PDF — it contains structural information, labels, sectioning commands, macros, and authorial intent that are often lost or distorted in PDF extraction.

## The Core Argument

LaTeX source preserves what PDF renders flat:

- **Sectioning commands** (`\section`, `\subsection`) provide explicit heading hierarchy — no font-size heuristics needed.
- **Labels and cross-references** (`\label{eq:1}`, `\ref{equation-name}`) encode relationships that PDF renders as numbers.
- **Custom macros** (`\newcommand`) encode domain-specific semantics — "this is a theorem," "this is a proof" — that appear as plain text in the PDF.
- **Mathematics in source form** — LaTeX equation code is unambiguous and complete; PDF renders it, and extraction must reconstruct it.
- **Authorial intent** — the structure the author chose is preserved; the PDF derivative loses the decision-making embedded in that structure.

## The Preprocessing Pipeline

The paper provides a complete software suite for converting LaTeX source (+ compiled auxiliary files + optional author annotations) into Markdown and JSONL chunks suitable for indexing in a vector database. The preprocessing includes:

- Cross-reference resolution (turn `\ref{sec:methods}` into "Section 3.2")
- Custom macro interpretation (expand domain-specific commands)
- Exercise/example identification
- Author-supplied semantic metadata annotation
- Chunking optimized for vector-database indexing

## Relevance to pdf2md

This is the reference implementation for the [[Best-Source-First Document Conversion]] routing strategy. For the arXiv-heavy portion of the TDAC corpus, LaTeX→Markdown preprocessing avoids the PDF conversion problem entirely. The available tooling makes this practical rather than aspirational.

The paper's philosophy — "start from the author's source, not the rendered artifact" — is the conceptual foundation for the best-source-first design decision in the [[pdf2md Project]].

## Related Concepts

- [[Best-Source-First Document Conversion]] — the routing strategy this enables
- [[PDF Document Model]] — why LaTeX preserves what PDF loses
- [[PDF-to-Markdown Pipeline]] — the conversion workflow
- [[Recipe-Driven PDF Conversion]] — where LaTeX routing fits in recipes
- [[pdf2md Sources]] — bibliography hub
