---
title: PyMuPDF
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf-conversion
  - tools
  - python
  - dsa-document-management
---

PyMuPDF is a high-performance Python library for data extraction, analysis, conversion, and manipulation of PDF (and other) documents. It is a Python binding to the **MuPDF** C rendering engine.

- **PyPI**: [PyMuPDF](https://pypi.org/project/PyMuPDF/)
- **Documentation**: [pymupdf.readthedocs.io](https://pymupdf.readthedocs.io/en/latest/)
- **License**: Dual — GNU AGPL v3 (open source) or Artifex Commercial (proprietary)

## Role in the Pipeline

PyMuPDF is the **low-level engine** underlying [[PyMuPDF4LLM]]. It provides:

- PDF opening, rendering, and manipulation.
- Text extraction (`get_text()` with multiple modes: text, blocks, words, dict, JSON).
- Image extraction (`get_images()`, page rendering to Pixmap).
- Font and glyph-level information.
- OCR integration via Tesseract.
- Annotation reading and writing.
- Page-level operations (rotation, cropping, merging, splitting).

PyMuPDF4LLM wraps these capabilities with layout analysis, Markdown formatting, and a high-level API. For most pipeline needs, [[PyMuPDF4LLM]] is the appropriate interface. PyMuPDF (the base library) is for cases requiring:

- Direct access to the PDF object graph.
- Custom text extraction logic.
- Page-level operations before conversion.
- Working with PDFs in memory rather than from file paths.

## Usage (Direct)

```python
import pymupdf

doc = pymupdf.open("paper.pdf")
page = doc[0]

# Text extraction
text = page.get_text()          # plain text
blocks = page.get_text("blocks")  # with bboxes
words = page.get_text("words")   # word-level
dict_out = page.get_text("dict")  # full layout dict

# Images
images = page.get_images()
for img in images:
    xref = img[0]
    pix = pymupdf.Pixmap(doc, xref)
    pix.save(f"image-{xref}.png")

# Render page to image
pix = page.get_pixmap(dpi=150)
pix.save("page-0.png")
```

## API Distinction

| Library | Scope | Interface |
|---|---|---|
| PyMuPDF (fitz) | Low-level PDF engine | `pymupdf.open()`, page methods |
| [[PyMuPDF4LLM]] | High-level conversion | `pymupdf4llm.to_markdown()` |
| [[PyMuPDF Layout]] | Layout analysis GNN | `pymupdf4llm.use_layout()` |

## Related Concepts

- [[PyMuPDF4LLM]] — the high-level conversion tool built on PyMuPDF
- [[PyMuPDF Layout]] — the layout analysis module
- [[PDF Conversion Tools]] — tool comparison
- [[PDF-to-Markdown Pipeline]] — the conversion workflow
