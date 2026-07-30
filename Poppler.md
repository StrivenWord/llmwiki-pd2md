---
title: Poppler
created: "2026-07-27T21:00:00.000Z"
modified: "2026-07-27T21:00:00.000Z"
tags:
  - pdf-conversion
  - tools
  - cpp
  - pdf2md
  - dsa-document-management
---

Poppler is a PDF rendering library based on the [xpdf](http://www.foolabs.com/xpdf/)-3.0 code base. It is the **primary PDF engine** used by [[Agentpdf]] and a dependency of many other PDF tools in the [[PDF-to-Markdown Pipeline]].

- **Website**: https://poppler.freedesktop.org/
- **C++ API documentation**: https://poppler.freedesktop.org/api/cpp/
- **Source repository**: https://gitlab.freedesktop.org/poppler/poppler
- **License**: GPL-family (see licensing note below)
- **Current stable release**: 26.07.0 (July 2026)
- **Supported frontends (APIs)**: C++ (`poppler-cpp`), GLib, Qt5, Qt6

## What Poppler Does

Poppler provides the fundamental PDF operations that higher-level conversion tools build upon:

- **PDF opening and parsing**: Open PDF files, read the document catalog.
- **Page rendering**: Render pages to images at specified resolution (DPI).
- **Text extraction**: Extract positioned text boxes with font and coordinate metadata.
- **Metadata extraction**: Read PDF Info dictionary (title, author, subject, keywords, creation date).
- **Document structure**: Access outlines/bookmarks, links, and page dimensions.
- **Font handling**: Access embedded fonts, glyph positions, and encodings.

Poppler renders pages to raster images, extracts text, and provides page geometry — but it does **not** understand document semantics. It provides positioned text spans, not paragraphs; bounding boxes, not tables; page coordinates, not reading order.

## Frontend APIs

| API | Language | Typical use |
|---|---|---|
| `poppler-cpp` | C++ | Desktop applications, CLI tools ([[Agentpdf]] uses this) |
| `poppler-glib` | C (GObject) | GTK applications, language bindings |
| `poppler-qt5` | C++ (Qt5) | KDE applications |
| `poppler-qt6` | C++ (Qt6) | Modern Qt applications |

## Poppler in Agentpdf

In the [[Agentpdf Architecture|agentpdf pipeline]], Poppler performs these roles (`agentpdf/src/pdf/document.cpp`):

1. **Open and inspect** PDF files: `poppler::document::load_from_file()` (`document.cpp:358-399`).
2. **Extract metadata**: read PDF Info title, author, subject (`document.cpp:368-391`).
3. **Create pages**: obtain page count, dimensions, and individual page objects.
4. **Extract positioned text boxes**: `page->text_list()` produces `poppler::text_box` objects with bbox, text, and font data (`document.cpp:404-505`). These are the raw material for paragraph reconstruction.
5. **Produce candidate text streams**: flow-order and raw-order text for layout comparison (`document.cpp:433-503`).
6. **Rasterize pages**: `page->render_to_image()` produces `poppler::image` at configurable DPI for OCR (`document.cpp:546-573`).

Poppler does **not** directly invoke Tesseract. The application manually copies Poppler's raster buffer, converts pixel formats, and passes the image data to Tesseract independently.

## Platform and Build Support

Poppler is widely packaged:

- **Linux**: available via `apt`, `dnf`, `pacman`, and most package managers.
- **macOS**: available via Homebrew (`brew install poppler`).
- **Windows**: available via MSYS2/MinGW; tested in CI.
- **FreeBSD**: available via ports/pkg.

Continuous integration runs on: Debian Unstable (gcc + clang), Ubuntu 24.04, Fedora 44 (mingw), Android, FreeBSD, macOS (14/15/26), and Windows (AppVeyor).

Build dependency: `cmake` (or `meson`), plus font and encoding data (`poppler-data`).

## Licensing

Poppler is licensed under the **GPL** (GNU General Public License), inherited from its xpdf origin. The specific version depends on the branch and build configuration; the Git repository's `COPYING` file should be consulted for the exact terms:

- License file: https://gitlab.freedesktop.org/poppler/poppler/-/blob/master/COPYING

GPL is a **strong copyleft** license. If you distribute a binary that dynamically links to Poppler, the distribution as a whole must be GPL-compatible. In practice:

- **For local use** (running agentpdf on your own machine): GPL imposes no restrictions. You may download, compile, and use Poppler freely.
- **For distribution** (shipping a binary that links Poppler): the source of the entire combined work must be made available under GPL-compatible terms, or you must obtain a commercial license if available.
- **For the agentpdf project**: agentpdf currently has no LICENSE file (see [[Agentpdf Limitations]]), creating ambiguity about GPL compliance.

See [[PDF Converter Licensing]] for comparison with other converter licenses.

## Related Concepts

- [[Agentpdf Architecture]] — how Poppler is used in the conversion pipeline
- [[PyMuPDF4LLM]] — uses MuPDF (not Poppler) as its PDF engine
- [[PDF Oxide]] — alternative PDF engine with MIT/Apache-2.0 licensing
- [[PDF Document Model]] — what PDFs contain and what Poppler can extract
- [[PDF Extraction Failure Modes]] — what Poppler cannot extract
- [[PDF Converter Licensing]] — licensing comparison
