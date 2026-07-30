---
title: PyMuPDF Layout
created: "2026-07-27T19:00:00.000Z"
modified: "2026-07-27T19:00:00.000Z"
tags:
  - pdf-conversion
  - tools
  - python
  - dsa-document-management
  - licensing
---

PyMuPDF Layout is the layout analysis module bundled with [[PyMuPDF4LLM]]. It provides advanced document page layout understanding — including semantic markup for titles, headings, headers, footers, tables, images, and text styling — without requiring a GPU.

- **PyPI**: [pymupdf-layout](https://pypi.org/project/pymupdf-layout/)
- **Documentation**: [pymupdf.readthedocs.io/en/latest/pymupdf-layout](https://pymupdf.readthedocs.io/en/latest/pymupdf-layout/)
- **License**: Dual — PolyForm Noncommercial 1.0 or Artifex Commercial
- **Python**: ≥3.10
- **Current version**: 1.28.0 (June 2026)

## How It Works

Unlike vision-based PDF parsers that render pages to images and then apply computer vision models (e.g., YOLO, Detectron2), PyMuPDF Layout trains **Graph Neural Networks (GNNs) directly on PDF internals** — text spans, vector graphics, font metadata, and positional data extracted from the PDF structure itself.

This architectural choice has several consequences:

- **CPU-only**: No GPU is needed because the GNN operates on structured data (text spans with bboxes, font sizes, vector commands) rather than pixel arrays
- **~10× faster** than vision-based models on standard hardware, since it skips the expensive page rendering step
- **Accuracy at scale**: The GNN learns from the PDF's own structural signals (reading order hints, font hierarchies, spacing patterns) rather than visual approximations
- **Preserves vectors**: Since pages are not rendered to images for analysis, vector graphics remain intact and are not rasterised

## Platform Support

Binary wheels are provided for:

| Platform | Wheel tag |
|---|---|
| Windows x86-64 | `cp310-abi3-win_amd64` |
| Linux x86-64 (glibc 2.28+) | `cp310-abi3-manylinux_2_28_x86_64` |
| Linux ARM64 (glibc 2.28+) | `cp310-abi3-manylinux_2_28_aarch64` |
| macOS ARM64 (11.0+) | `cp310-abi3-macosx_11_0_arm64` |
| macOS x86-64 (10.9+) | `cp310-abi3-macosx_10_9_x86_64` |

All wheels are ~41.6 MB and use the `abi3` stable ABI, compatible with CPython 3.10+.

## Activation

The layout module is installed automatically with `pip install pymupdf4llm` and is **enabled by default**. No additional configuration is needed:

```python
import pymupdf4llm

md = pymupdf4llm.to_markdown("document.pdf")
# Layout analysis runs automatically behind the scenes
```

### Disabling layout mode

```python
import pymupdf4llm

pymupdf4llm.use_layout(False)
# Falls back to legacy header detection
```

When layout mode is disabled, the following `to_markdown()` parameters become relevant (they are ignored in layout mode):

- `hdr_info` — custom header detection logic
- `fontsize_limit` — minimum font size threshold
- `extract_words` — word-level bbox extraction
- `ignore_code` — skip code block detection
- `ignore_alpha` — include transparent text

### Legacy header detection (layout mode off)

When `use_layout(False)`, two built-in header detection strategies are available:

```python
import pymupdf
import pymupdf4llm

doc = pymupdf.open("document.pdf")

# Font-size scanning: finds popular font sizes and maps larger sizes to heading levels
headers = pymupdf4llm.IdentifyHeaders(doc, max_levels=3)
md = pymupdf4llm.to_markdown(doc, hdr_info=headers)

# TOC-driven: uses the document's table of contents to derive heading hierarchy
toc_headers = pymupdf4llm.TocHeaders(doc)
md = pymupdf4llm.to_markdown(doc, hdr_info=toc_headers)
```

## What It Improves

Compared to the legacy (non-layout) mode, the GNN-based analysis provides:

- **Reading order reconstruction** across single and multi-column pages
- **Semantic role assignment**: titles, headings, headers, footers, tables, images, body text
- **Header/footer pattern detection** and configurable exclusion
- **Table boundary detection** with row/column counting
- **Font-size-to-heading mapping** with document-wide popularity analysis
- **Inline formatting detection**: bold, italic, monospace, code blocks

## Licensing Implications

The **PolyForm Noncommercial 1.0** license means:

- ✅ Free for research, academic, and personal use
- ✅ Free for noncommercial open-source projects
- ❌ Requires a commercial license from [Artifex](https://artifex.com/licensing) for proprietary or commercial deployment

This is distinct from the AGPL-3.0 license of PyMuPDF4LLM itself. For the [[DSA Document Management]] pipeline in a postgraduate research context, the noncommercial license is sufficient. However, if the pipeline is later deployed in a commercial or proprietary setting, a commercial license for pymupdf-layout must be obtained.

## Relationship to PyMuPDF4LLM

PyMuPDF Layout is a separate PyPI package but is treated as a dependency of PyMuPDF4LLM. When you install PyMuPDF4LLM, pymupdf-layout is automatically installed or upgraded. The layout module works behind the scenes — you interact with it through PyMuPDF4LLM's `to_markdown()`, `to_json()`, and `to_text()` functions.

## Related Concepts

- [[PyMuPDF4LLM]] — the parent package that uses this module
- [[ONNX Runtime]] — inference engine used by the OCR backend (RapidOCR), not by the layout module itself
- [[Transformer]] — competing vision-based PDF tools (Nougat, Marker) use transformer architectures on rendered images; PyMuPDF Layout's GNN-on-PDF-internals approach is architecturally different
- [[PDF Conversion Tools]] — comparative landscape of PDF parsing approaches
