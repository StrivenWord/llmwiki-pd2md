---
title: Leptonica
created: "2026-07-27T21:00:00.000Z"
modified: "2026-07-27T21:00:00.000Z"
tags:
  - pdf-conversion
  - tools
  - image-processing
  - cpp
  - pdf2md
  - dsa-document-management
---

Leptonica is an open-source C library for image processing and image analysis. It is both a **direct dependency** of [[Agentpdf]] and a **transitive dependency** of [[Tesseract OCR]], which uses Leptonica internally for image I/O and preprocessing.

- **Website**: http://www.leptonica.org/
- **Source**: https://github.com/DanBloomberg/leptonica
- **License**: BSD 2-Clause (very permissive; see http://www.leptonica.org/about-the-license.html)
- **Latest release**: December 2025

## What Leptonica Provides

Leptonica is a broad image-processing library. Key operations relevant to document processing:

- **Raster format conversion**: Read/write JPEG, PNG, TIFF, BMP, GIF, PNM, and other formats.
- **Binarization and thresholding**: Convert grayscale images to binary for OCR preprocessing. Adaptive thresholding for non-uniform lighting.
- **Skew detection and correction**: Measure the rotation angle of text documents (see http://www.leptonica.org/skew-measurement.html) and deskew images.
- **Morphological operations**: Dilation, erosion, opening, closing on binary images — useful for connecting broken text, removing noise, and isolating layout elements.
- **Connected-component analysis**: Find and label connected regions; used for text-line and column detection.
- **Foreground/background analysis**: Detect content regions and blank margins.
- **Page segmentation**: Separate text from images, identify column boundaries.
- **Affine transformations**: Scaling, rotation, translation for image alignment.

## Leptonica in Agentpdf — Intended vs. Actual Role

### What the AGENTS.md charter specifies

The [[Agentpdf]] charter (`AGENTS.md:33-34`) states Leptonica should be used for "analyzing images to determine coordinates of columns and semantically meaningful content." The procedural operation order (`AGENTS.md:47-49`) specifies Leptonica should preprocess pages before Tesseract OCR.

### What the current code actually does

The implementation in `agentpdf/src/layout/leptonica_analyze.cpp:8-64`:

1. Creates a Leptonica `Pix` from raw pixel data.
2. Converts to grayscale.
3. Computes skew angle via `pixFindSkew()`.
4. Deskews the image.
5. Thresholds and extracts a foreground bounding box.
6. **Destroys the deskewed image** (frees memory).
7. **Does not return a preprocessed image to Tesseract.**

The caller in `agentpdf/src/pdf/document.cpp:288-303` receives `skew` and `regions` values — and **discards both**.

**Current net effect**: Leptonica performs computations (skew detection, foreground analysis) but the results are not used. Tesseract receives the raw Poppler raster buffer, not a Leptonica-preprocessed image. The charter's vision of Leptonica-guided column detection, content-region isolation, and OCR preprocessing is specified but not yet wired into the conversion output.

This is documented as a known gap in [[Agentpdf Limitations]].

## Leptonica as a Tesseract Dependency

Tesseract depends on Leptonica separately from agentpdf's own Leptonica calls. Tesseract uses Leptonica for:

- Loading input images in various formats.
- Internal image preprocessing (binarization, noise removal).
- Memory management of pixel buffers.

This dependency is satisfied automatically when Tesseract is installed — Leptonica is a required build-time and runtime dependency.

## Key Functions for Document Processing

| Function | Purpose |
|---|---|
| `pixRead()` / `pixWrite()` | Image I/O |
| `pixConvertTo8()` / `pixConvertTo32()` | Color-space conversion |
| `pixFindSkew()` | Measure text skew angle |
| `pixDeskew()` | Correct rotation |
| `pixThresholdToBinary()` | Binarize for OCR |
| `pixConnComp()` | Connected-component analysis for layout |
| `pixMorphSequence()` | Morphological operations |
| `pixClipRectangle()` | Region extraction |
| `pixBinarizeAdaptive()` | Adaptive thresholding for non-uniform documents |
| `pixRemoveBorderConnComps()` | Remove margin noise |

## Platform and Build

- **C library**, callable from C, C++, and via bindings from many languages.
- **Cross-platform**: Linux, macOS, Windows, BSD.
- **Build**: standard autotools or CMake.
- **Dependencies**: very few (libjpeg, libpng, libtiff, zlib for I/O formats).
- **Installation**: `apt install libleptonica-dev` (Linux), `brew install leptonica` (macOS).

## Licensing

**BSD 2-Clause** — one of the most permissive open-source licenses. It imposes only:
- Redistribution must retain the copyright notice and license text.
- No endorsement clause.

No copyleft, no patent clauses, no source-disclosure requirement. Compatible with all deployment scenarios including proprietary commercial use.

This contrasts with [[Poppler]]'s GPL-family licensing (strong copyleft) and [[PyMuPDF4LLM]]'s AGPL/PolyForm dual licensing (copyleft + commercial option). See [[PDF Converter Licensing]].

## Related Concepts

- [[Agentpdf Architecture]] — how Leptonica is integrated (and where it is not yet effective)
- [[Agentpdf Limitations]] — known gaps in Leptonica utilization
- [[Tesseract OCR]] — depends on Leptonica for image preprocessing
- [[Poppler]] — provides the raw raster data that Leptonica and Tesseract process
- [[RapidOCR]] — alternative OCR engine that does not depend on Leptonica
- [[PDF Extraction Failure Modes]] — preprocessing failures that Leptonica is meant to address
- [[PDF Converter Licensing]] — licensing comparison
