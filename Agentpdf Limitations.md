---
title: Agentpdf Limitations
created: "2026-07-27T21:00:00.000Z"
modified: "2026-07-27T21:00:00.000Z"
tags:
  - pdf-conversion
  - tools
  - cpp
  - pdf2md
  - dsa-document-management
---

A catalogue of known implementation gaps, dead settings, and caveats discovered through code review of [[Agentpdf]] v0.1.0 (`~/misc-dev/cpp-container/agentpdf/`). This is a snapshot of the project at commit `db45ac3` (2026-07-25). Researchers evaluating agentpdf should consult this note alongside [[Agentpdf Architecture]].

## Dead Settings

These heuristic parameters are loaded, saved, and editable in the interactive console but have **no effect on conversion output**:

| Setting | Problem |
|---|---|
| `ocr_workers` | Value is loaded and displayed, but the thread pool always uses `recommended_ocr_workers()` from `hardware.hpp`, which is based on `std::thread::hardware_concurrency()`. The setting is never consulted at pool creation. |
| `skew_tolerance_deg` | Loaded and saved in heuristics JSON; never used by any layout or OCR code path. |
| `min_text_quality` | Loaded and saved; no code path reads it for any threshold decision. |

References: `config/load.cpp:238-249,288-297`; `pdf/document.cpp:508-515`; `hardware.hpp:58-67`.

## Discarded Computation

### Leptonica Analysis

`src/layout/leptonica_analyze.cpp` computes skew angle, deskew, thresholding, and foreground bounding boxes. The caller at `src/pdf/document.cpp:288-303` receives these results — and **discards both skew and regions**. The deskewed image is freed without being returned. Tesseract receives the raw Poppler raster, not a Leptonica-preprocessed image.

**Impact**: Leptonica currently does not influence OCR quality, column detection, cropping, deskewing, or final output. See [[Leptonica]].

### Metadata Specification

`src/meta/extract.cpp` contains a function `extract_and_validate_metadata` that accepts a `MetadataSpec` parameter — and explicitly does not use it (`extract.cpp:23-24`). The metadata extraction logic uses hardcoded heuristics regardless of what the JSON metadata spec file contains.

## Scaffolding Without Implementation

### Table and List Extraction

`BlockKind::Table`, `BlockKind::ListItem`, and `BlockKind::FigureRedaction` exist in the type system and the Markdown assembler can render them. However:

- No source code constructs `BlockKind::Table` or `BlockKind::ListItem`.
- `table_count` is never incremented in statistics.
- The `run-reports/*.stats.json` for all four fixtures report `table_count: 0`.

References: `types.hpp:122-155`; `markdown/assemble.cpp:109-117`.

### Other Unpopulated Metadata Fields

- Authors only taken from PDF Info title/author field; multi-author parsing is not implemented.
- Date, publisher, pages, type, and most other metadata fields are never populated: `meta/extract.cpp:23-105`.
- Many declared `BlockKind` values have rendering code but no producer.

## Layout Overfitting

Layout-family detection in `src/layout/continuity.cpp:154-173` recognizes specific filenames and title fragments:

- `acm_crane2001`
- `acm_bernstein2002`
- `candidate_paper`
- "Storyspace 1"
- "African coups"

This means layout detection is **fixture-specific** — it was developed for the four testing PDFs and may not generalize to arbitrary academic papers. A paper with a different filename or title pattern will not be recognized by the same detection logic.

## OCR Behaviour

- The setting `ocr_when_scan_present=false` does **not** prevent OCR of sparse-text pages; it only gates scan-family candidate OCR (`document.cpp:437-440,500-503`).
- The scanned fixture (`ccp_addis2000.pdf`) has a hand-made extraction file at `unit-testing/md-rendering/handmade-extractions/cpp_addis2000_handmade.md` but it is not wired into CTest as a word-order comparison — only a length/phrase smoke test.

## Potential Pixel-Format Bug

`src/util/simd.cpp:96-102` and `src/util/pixel_convert_x86.cpp:14-36` assume Poppler's `format_argb32` raster output has byte memory order `[A, R, G, B]`. However, `poppler::image::format_argb32` is an integer pixel format commonly laid out as **BGRA** in memory on little-endian systems. The code neither checks nor sets the actual `img.format()` value.

**Impact**: Pixel values passed to Tesseract may have swapped red and blue channels. The practical effect on OCR accuracy is unclear — Tesseract binarizes and strips color, but some preprocessing paths might be affected. This should be verified with known-color image tests.

## Distribution and Reproducibility Gaps

- **No project LICENSE or COPYING file**: Users do not currently have an explicit grant to copy, modify, or redistribute agentpdf. See [[PDF Converter Licensing]].
- **No pinned dependency manifest**: Poppler, Tesseract, and Leptonica versions are not locked. Different system installations produce different behaviour.
- **No container image, installer, or package definition**: Users must build from source with manually installed dependencies.
- **No `cmake --install` rules**: Only the post-build copy of `config/` is automated.
- **Tests depend on workspace files**: CTests reference `../unit-testing/` relative paths, so standalone clones cannot run tests.
- **No run-report reproducibility data**: Stats JSON does not include converter revision, dependency versions, heuristics hash, or OCR usage flags.
- **Directory iteration is not sorted** (`job_index.cpp:66-70`): batch conversion order is filesystem-dependent.
- **Job ordering is not deterministic**: combined with unsorted iteration, output basename collisions from identically-named PDFs in different directories are possible.
- **`date-extracted` in output** (`meta/extract.cpp:103-105`): output changes by date, preventing byte-identical reproducibility even with identical inputs and heuristics.

## Threading Gaps

- **No quoted-path tokenizer**: the interactive console splits input on whitespace, so file paths containing spaces are broken (`repl.cpp:16-21`).
- **Completed futures never removed**: the REPL accumulates background task futures indefinitely.
- **Simultaneous jobs can overwrite output**: no coordination between concurrent conversion tasks targeting overlapping filenames.
- **No range validation**: DPI values, page indices, fractions, and worker counts are not range-checked.

## Documentation Drift

- Wiki claims OCR is sequential and future work, but it is now parallel: `wiki/tiddlers/Known Limitations and Future Work.tid:18-31`.
- Wiki claims ONNX Runtime is intended only for ARM64 Apple Silicon, which is stale: `wiki/tiddlers/Background.tid:7-11`.
- Documentation calls the printed usage "exact" but the actual output omits `--no-recursive`: `documentation/user-interfaces.md:13-21` vs `cli/args.cpp:7-13`.
- `user-interfaces.md` says `ocr_workers` is unused (correct), while `source-code-guide.md` says it controls the pool (incorrect).

## Related Concepts

- [[Agentpdf Architecture]] — the implemented architecture these limitations apply to
- [[Agentpdf]] — project overview
- [[Poppler]] — PDF rendering engine
- [[Tesseract OCR]] — OCR engine
- [[Leptonica]] — image analysis library (intended vs. actual role)
- [[PDF Extraction Failure Modes]] — general failure taxonomy for PDF conversion
- [[PDF Converter Licensing]] — licensing implications of the missing LICENSE file
- [[Recipe-Driven PDF Conversion]] — reproducibility framework (relevant to determinism gaps)
