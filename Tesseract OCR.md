---
title: Tesseract OCR
created: "2026-07-27T21:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - ocr
  - pdf-conversion
  - tools
  - cpp
  - pdf2md
  - dsa-document-management
---

Tesseract is an open-source optical character recognition (OCR) engine. It is the **OCR backend** used by [[Agentpdf]] and is also available as an option in [[PyMuPDF4LLM]]'s OCR plugin system (as the built-in Tesseract plugin and the hybrid `rapidtess_api`). Current stable version: **5.x.x**.

- **Website**: https://tesseract-ocr.github.io/tessdoc/
- **Source**: https://github.com/tesseract-ocr/tesseract
- **License**: Apache-2.0
- **Language data**: https://github.com/tesseract-ocr/tessdata
- **C++ API example**: https://tesseract-ocr.github.io/tessdoc/APIExample.html

## What Tesseract Does

Tesseract takes a raster image (pixel data) and produces recognized text:

1. **Text detection**: Locate text regions in the image.
2. **Character recognition**: Identify individual characters within regions using LSTM neural networks (since version 4.0).
3. **Layout analysis**: Internal page segmentation modes (PSM) provide basic layout detection.
4. **Output**: UTF-8 text, optionally with bounding-box or confidence metadata.

Tesseract supports [100+ languages and 35+ scripts](https://tesseract-ocr.github.io/tessdoc/Data-Files-in-different-versions.html). Language data packs are separate downloads from the `tessdata` repositories (standard, `tessdata_best`, `tessdata_fast`, `tessdata_contrib`).

## LSTM Engine

Since version 4.0 (released 2018), Tesseract uses **LSTM neural networks** for recognition, replacing the earlier pattern-matching engine. Key properties:

- **Higher accuracy** than the legacy engine, especially on clean text.
- **Training support**: custom models can be trained using `tesstrain`.
- **Version 5.x.x**: C++ modernization caused API incompatibility with 4.x, but 4.x traineddata files remain compatible.
- **No external deep-learning framework dependency**: the LSTM inference runs in native C++.
- **CPU-only by default**: Tesseract's LSTM engine runs on CPU. Experimental OpenCL support exists but is not the default.

## Tesseract in Agentpdf

In the [[Agentpdf Architecture|agentpdf pipeline]] (`agentpdf/src/ocr/tesseract_page.cpp:15-86`):

1. **OCR gate**: Tesseract is invoked when a page has fewer than `min_text_layer_chars_per_page` characters, or when the `ScanOcrTwoColumn` layout family is detected and OCR scores sufficiently better than the native text stream.
2. **Thread-local API instances**: one `TessBaseAPI` per worker thread, reused across pages for efficiency. No global shared state.
3. **Input**: RGBA pixel data from Poppler's page rasterization, converted and passed to `SetImage()`.
4. **Language**: configured via `ocr_language` heuristic (defaults to English).
5. **Output**: `GetUTF8Text()` produces a plain-text string, which is then split into synthetic-position `TextLine` records for downstream paragraph assembly.

Current behaviour: the heuristics setting `ocr_workers` is loaded but not actually used by the thread pool (the pool uses `recommended_ocr_workers()` independently). See [[Agentpdf Limitations]].

## Tesseract in PyMuPDF4LLM

[[PyMuPDF4LLM]] supports Tesseract through PyMuPDF's built-in OCR integration. It appears as:

- The `tesseract_api` plugin (priority 5 in the auto-selection order).
- The `rapidtess_api` hybrid plugin (priority 1): RapidOCR detects bounding boxes, Tesseract recognizes text — combining RapidOCR's detection strength with Tesseract's recognition accuracy. See [[RapidOCR]].

## Installation

- **Linux**: `sudo apt install tesseract-ocr tesseract-ocr-eng` (plus language packs).
- **macOS**: `brew install tesseract` (plus `brew install tesseract-lang`).
- **Windows**: Pre-built binaries from [UB Mannheim](https://github.com/UB-Mannheim/tesseract/wiki) or build from source.
- **Language packs**: Additional languages via `tesseract-ocr-<code>` (Debian) or direct download from `tessdata` repositories.

## Platform and Performance

- **CPU**: Runs on any CPU. No GPU required.
- **Memory**: LSTM models are small (individual language packs are \~4–15 MB). Runtime memory is dominated by image size.
- **Speed**: Highly dependent on image resolution, page content density, and language complexity. OCR is \~1,000× slower than native text extraction, which is why [[PyMuPDF4LLM]]'s hybrid OCR strategy only OCRs the regions that need it.
- **Thread safety**: Tesseract instances are **not thread-safe**. Each thread must use its own `TessBaseAPI` object. agentpdf implements this via thread-local instances.

## Licensing

Apache-2.0 — permissive, with patent grant and attribution requirement. Compatible with commercial deployment and distribution. Contrast with [[Poppler]]'s GPL-family licensing.

## Related Concepts

- [[Agentpdf Architecture]] — how Tesseract is integrated in the C++ pipeline
- [[PyMuPDF4LLM]] — how Tesseract is used in the Python pipeline
- [[RapidOCR]] — alternative OCR engine used by PyMuPDF4LLM (PaddleOCR→ONNX)
- [[ONNX Runtime]] — inference engine used by RapidOCR but not by Tesseract
- [[Leptonica]] — image preprocessing library on which Tesseract depends
- [[Poppler]] — the PDF engine that rasterizes pages for Tesseract input
- [[PDF Extraction Failure Modes]] — OCR-specific failure modes
- [[PDF Converter Licensing]] — licensing comparison
