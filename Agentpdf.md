---
title: Agentpdf
created: "2026-07-27T21:00:00.000Z"
modified: "2026-07-27T21:00:00.000Z"
tags:
  - pdf-conversion
  - tools
  - cpp
  - pdf2md
  - dsa-document-management
  - local-processing
---

Agentpdf is a C++20 academic-PDF-to-Markdown converter whose defining concept is an **iterative, agent-operated heuristic loop**: convert a PDF, inspect the output, adjust runtime JSON heuristics or page-specific geometry overrides, and re-run without recompilation.

Its location on this system is `~/misc-dev/cpp-container/agentpdf/`. The parent directory `cpp-container/` is a laboratory workspace — `agentpdf/` is the actual Git repository.

- **Remote**: https://github.com/StrivenWord/agentpdf
- **Language**: C++20 (CMake build)
- **Current version**: 0.1.0 (test-driven development in progress)
- **License**: No project LICENSE file present (see [[Agentpdf Limitations]])

## Relationship to the pdf2md Project

Agentpdf is a concrete implementation experiment addressing the same problem as the [[pdf2md Project]]'s [[PDF-to-Markdown Pipeline]] research programme. It connects to the vault in several ways:

- It directly implements the PDF→Markdown conversion workflow at the centre of the [[PDF-to-Markdown Pipeline]].
- Its **runtime-adjustable heuristics** and per-document **page-override JSON** embody the [[Recipe-Driven PDF Conversion|recipe-driven conversion]] concept: a document-specific, versionable reproducibility contract.
- Its four hand-made fixture PDFs and golden word-order comparisons are a small-scale [[Gold-Standard PDF Conversion Corpus|gold-standard corpus]] in practice.
- It prioritizes consistent paragraph and word ordering specifically so stochastic analysis is not distorted by PDF line, page, and column boundaries — the same concern driving the [[DSA Document Management|DSA pipeline]]'s fidelity requirements.
- It processes entirely locally with no network calls, implementing the **owned-Markdown** model described in [[Owned Markdown versus Managed Knowledge]].

## Core Concept: Agent-Tuned Conversion

The program's differentiator is not merely that it extracts text, but that it exposes **every layout assumption as a mutable parameter**. A human operator or AI agent can:

1. Convert a PDF.
2. Inspect word order, paragraph breaks, heading assignments, table rendering, and footnote attribution.
3. Adjust heuristics (column spacing, paragraph-continuity thresholds, header/footer coordinates) or apply page-specific geometry overrides.
4. Re-run the conversion immediately — no recompilation.

This is implemented through a JSON heuristics file, a Python-REPL-inspired **interactive console**, and page-specific override files. See [[Agent-Tuned PDF Conversion]] for the general methodology and [[Agentpdf Architecture]] for the implementation details.

## Library Stack

Agentpdf uses three mainstream open-source C/C++ libraries:

| Library | Version (local build) | License | Role |
|---|---|---|---|
| [[Poppler]] | 25.03.0 | GPL-family | PDF opening, metadata, text extraction, page rasterization |
| [[Leptonica]] | 1.84.1 | BSD 2-Clause | Image analysis (skew, foreground, thresholding) — currently unused for output |
| [[Tesseract OCR]] | 5.5.0 | Apache-2.0 | OCR for scanned or sparse-text pages |

All three are directly linked (`pkg-config` → dynamic libraries). Leptonica is also a transitive dependency of Tesseract.

## Interfaces

### Shell (batch) mode
```bash
agentpdf convert <pdf|dir>... [-o DIR] [--heuristics PATH] [--metadata PATH]
```
Processes one or more PDFs, outputs `.md` files and `run-reports/*.stats.json`.

### Interactive console mode
```bash
agentpdf -i
```
Commands: `convert`, `show heuristics`, `set heuristic`, `load heuristics`, `save heuristics`, `jobs`, `help`, `quit`/`exit`. Background conversion tasks via `std::async`. Modeled on the Python REPL.

## Current Status

- **Three fixtures** pass strict word-order comparison tests with scores ≥93.8% (acm_crane2001: 93.8%, acm_bernstein2002: 97.1%, candidate_paper: 100%).
- **One scanned fixture** passes a length/phrase smoke test (ccp_addis2000).
- Table and list extraction exist as rendering code but have no extraction producers (see [[Agentpdf Limitations]]).
- The project is explicitly `tdd-in-progress`; master development loop not yet complete.
- No installer, container, package definition, or pinned dependency manifest.

## Portability Goals

The project charter targets:
- Older Intel Macs
- Apple Silicon (M-series)
- Linux and BSD
- Windows 11 via MSYS2/MinGW

The current build is Linux x86-64 with dynamic linking. Windows MSVC is explicitly untested/unsupported.

## Related Concepts

- [[Agent-Tuned PDF Conversion]] — the general methodology
- [[Agentpdf Architecture]] — full implementation detail
- [[Agentpdf Limitations]] — known gaps and caveats
- [[Poppler]] — the PDF rendering engine
- [[Tesseract OCR]] — the OCR engine
- [[Leptonica]] — the image analysis library
- [[PDF-to-Markdown Pipeline]] — the workflow this tool implements
- [[Recipe-Driven PDF Conversion]] — the methodology this tool embodies
- [[Gold-Standard PDF Conversion Corpus]] — the evaluation framework
- [[Owned Markdown versus Managed Knowledge]] — the local-processing model
- [[PDF Converter Licensing]] — licensing of the dependency stack
- [[pdf2md Project]] — the research programme
