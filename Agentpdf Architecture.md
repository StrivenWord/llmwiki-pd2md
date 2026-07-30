---
title: Agentpdf Architecture
created: "2026-07-27T21:00:00.000Z"
modified: "2026-07-27T21:00:00.000Z"
tags:
  - pdf-conversion
  - architecture
  - cpp
  - pdf2md
  - dsa-document-management
---

The implemented architecture of [[Agentpdf]], a C++20 command-line and interactive-console PDF-to-Markdown converter. This note describes the actual codebase at `~/misc-dev/cpp-container/agentpdf/` (v0.1.0), distinguishing implemented behaviour from design intent.

## Build System

```bash
cmake -G Ninja -S agentpdf -B agentpdf/build
ninja -C agentpdf/build
ctest --test-dir agentpdf/build --output-on-failure
```

Configuration:
- **CMake ≥3.20**, C++20, extensions disabled, compile-commands exported.
- **Architecture detection**: x86-64 (or compatible) enables optional AVX2 and SSSE3/SSE4.2 pixel-conversion fast paths; these are isolated to single source files and never compiled on ARM64.
- **Dependencies discovered via `pkg-config`**: `poppler-cpp`, `lept`, `tesseract`.
- **Output**: single executable `agentpdf`, dynamically linked.
- **Post-build step**: copies `config/` directory (heuristics, metadata, per-document overrides) beside the binary.

Reference: `agentpdf/CMakeLists.txt:1-137`.

## Source Structure

```text
agentpdf/
├── CMakeLists.txt
├── config/
│   ├── heuristics.json          — default heuristic parameters
│   ├── metadata.json            — metadata extraction spec
│   └── overrides/*.heuristics.json  — per-document geometry overrides
├── include/agentpdf/
│   ├── types.hpp                — DOM, config, jobs, CLI types (BlockKind enum, JobEntry, etc.)
│   ├── pdf.hpp                  — extraction/OCR/layout API declarations
│   ├── pipeline.hpp             — CLI/job/conversion orchestration
│   ├── config.hpp, thread_pool.hpp, hardware.hpp, simd.hpp, util.hpp
├── src/
│   ├── main.cpp                 — entry point; dispatch to CLI or REPL
│   ├── cli/args.cpp             — argument parsing
│   ├── interactive/repl.cpp     — Python-REPL-inspired console
│   ├── config/load.cpp          — JSON config resolution
│   ├── index/job_index.cpp      — PDF discovery and job indexing
│   ├── pdf/document.cpp         — Poppler-based PDF operations
│   ├── layout/continuity.cpp    — reading-order reconstruction
│   ├── layout/leptonica_analyze.cpp  — skewed/foreground analysis (unused)
│   ├── ocr/tesseract_page.cpp   — Tesseract OCR integration
│   ├── text/paragraphs.cpp      — paragraph extraction
│   ├── text/footnotes.cpp       — footnote isolation
│   ├── text/structure.cpp       — heading hierarchy
│   ├── meta/extract.cpp         — YAML metadata
│   ├── markdown/assemble.cpp    — Markdown rendering
│   ├── pipeline/convert.cpp     — per-document conversion orchestration
│   ├── report/run_stats.cpp     — per-run statistics JSON
│   └── util/                    — JSON, filesystem, strings, threading, SIMD
├── cmake/                        — CTest word-order comparison scripts
└── scripts/compare_word_order.py
```

Reference: `documentation/source-code-guide.md:77-121`, `agentpdf/CMakeLists.txt:25-47`.

## Pipeline Data Flow

```
Shell (text)
   ↓
CLI arg parser       or       Interactive console REPL
   ↓                                 ↓
Load heuristics.json             Load / show / set / save heuristics
Load metadata.json ──→ Job Index (RAM): PDF paths, sizes, output names
   ↓
For each JobEntry:
   ↓
Poppler open
   ├── PDF metadata (title/author)
   ├── Page dimensions
   └── Per-page text boxes (positioned spans)
   ↓
Layout analysis (continuity.cpp)
   ├── Multi-column detection and reading-order candidates
   ├── Header/footer coordinate detection
   └── Scan/OcrTwoColumn family flags
   ↓
For sparse-text / scan-candidate pages:
   ├── Poppler rasterize page → raw pixel data
   ├── Leptonica analyze (skew, foreground) → ***currently discarded***  ←
   └── Tesseract OCR → UTF-8 text → synthetic TextLine records
   ↓
Text assembly (paragraphs.cpp, footnotes.cpp, structure.cpp)
   ├── Merge text boxes into paragraphs
   ├── Detect and isolate footnotes → convert to Pandoc-style endnotes
   └── Build heading hierarchy
   ↓
Metadata extraction (meta/extract.cpp)
   ├── PDF Info title/author
   ├── DOI resolution from text
   ├── Abstract and keyword heuristics
   └── YAML frontmatter generation
   ↓
Markdown assembly (assemble.cpp)
   └── Render blocks (paragraphs, headings, code, tables, lists, images, footnotes)
   ↓
Output:
   ├── <stem>.md                    (Markdown with YAML frontmatter)
   └── run-reports/<stem>.stats.json (conversion statistics)
```

Orchestration: `src/pipeline/convert.cpp:9-28`. DOM types: `include/agentpdf/types.hpp:11-201`.

## Key Data Structures

### Heuristics (JSON)

Adjustable parameters loaded from `config/heuristics.json`, overridable in the interactive console:

- Layout: `column_gap_mm`, `multi_column_threshold`, `column_detection_method`, `min_text_layer_chars_per_page`.
- OCR: `ocr_dpi`, `ocr_language`, `ocr_when_scan_present` (note: `ocr_workers` is loaded but currently ignored — the thread pool uses `recommended_ocr_workers()` independently).
- Metadata: `prefer_pdf_author_over_doi` and similar extraction flags.

### Metadata Spec (JSON)

Stored in `config/metadata.json`, defines the fields to extract. **Currently ignored** in `extract_and_validate_metadata` — the function does not use the `MetadataSpec` parameter: `src/meta/extract.cpp:23-24`.

### Page Overrides (JSON)

Per-document files in `config/overrides/*.heuristics.json` providing page-specific geometry adjustments. For example: `config/overrides/acm_crane2001.heuristics.json`.

### Job Index

`JobEntry` records (`include/agentpdf/types.hpp`) hold: input path, relative root, filename, file size, output path, and layout family assignment. Directory iteration is not sorted: `src/index/job_index.cpp:66-70`.

## Threading Model

- **OCR worker pool**: `ThreadPool` with size determined by `recommended_ocr_workers()` (based on hardware concurrency). The heuristics setting `ocr_workers` is loaded but not consulted: `src/pdf/document.cpp:508-515`.
- **Interactive console**: one thread for REPL input; conversion jobs spawned as `std::async` tasks running in background. Completed futures are never pruned from the collection.
- **SIMD paths**: optional x86-only AVX2 and SSSE3/SSE4.2 pixel-conversion routines selected via runtime CPU dispatch.

## CTest Evaluation

Four fixtures are registered:

| Test | Documents | What It Checks |
|---|---|---|
| `word_order_crane` | `acm_crane2001.pdf` | Strict word-order comparison (score 93.8%) |
| `word_order_bernstein` | `acm_bernstein2002.pdf` | Strict word-order comparison (score 97.1%) |
| `word_order_candidate` | `candidate_paper.pdf` | Strict word-order comparison (score 100%) |
| `continuity_addis_smoke` | `ccp_addis2000.pdf` | Scanned-document length/phrase smoke test |

The "strict" comparisons normalize punctuation and hyphenation; the Python script additionally rewrites known golden transcription errors and removes duplicated material. Scores are therefore useful regression thresholds, not literal byte-equality metrics.

Tests depend on sibling `../unit-testing`, so standalone clones cannot run them without the workspace.

## Markdown Output Format

- **Title and subtitle**: in YAML frontmatter only (not repeated as top-level heading).
- **Abstract**: `# Abstract` (level-1 heading).
- **Keywords**: `## Keywords` (level-2 heading).
- **Sections**: numerical headings (1, 2, 1.1, 2.3) rendered in nested hierarchy.
- **Footnotes**: converted to Pandoc-style endnotes, placed after References.
- **Tables**: padded-width GitHub-flavored pipe tables when extracted (current code renders them but does not yet produce them — see [[Agentpdf Limitations]]).
- **Pagination and running headers/footers**: removed.
- **Figures**: rendered as tables when extractable; otherwise redacted with description preserved.

## Limitations

See [[Agentpdf Limitations]] for the full catalogue of known gaps, dead settings, and implementation caveats.

## Related Concepts

- [[Agentpdf]] — project overview and library stack
- [[Agent-Tuned PDF Conversion]] — the methodology this architecture enables
- [[Agentpdf Limitations]] — known issues and maturity gaps
- [[Poppler]] — the PDF rendering engine
- [[Tesseract OCR]] — the OCR engine
- [[Leptonica]] — the image analysis library (intended vs. actual role)
- [[PDF-to-Markdown Pipeline]] — the broader workflow
- [[Recipe-Driven PDF Conversion]] — the methodology
- [[Gold-Standard PDF Conversion Corpus]] — where the test fixtures fit
