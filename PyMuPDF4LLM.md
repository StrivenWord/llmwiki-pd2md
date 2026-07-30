---
title: PyMuPDF4LLM
created: "2026-07-27T19:00:00.000Z"
modified: "2026-07-27T19:00:00.000Z"
tags:
  - pdf-conversion
  - tools
  - python
  - ocr
  - api
  - dsa-document-management
---

PyMuPDF4LLM is a lightweight Python extension for [[PyMuPDF]] that converts PDF documents into structured Markdown, JSON, and plain text — optimised for RAG pipelines, vector embeddings, and LLM ingestion. Current version: **1.28.0** (June 2026).

- **PyPI**: [pymupdf4llm](https://pypi.org/project/pymupdf4llm/)
- **Source**: [github.com/pymupdf/pymupdf4llm](https://github.com/pymupdf/pymupdf4llm)
- **Documentation**: [pymupdf.readthedocs.io/en/latest/pymupdf4llm](https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/)
- **API Reference**: [The PyMuPDF4LLM API](https://pymupdf.readthedocs.io/en/latest/pymupdf4llm/api.html)
- **License**: Dual — GNU AGPL v3 (open source) or Artifex Commercial (proprietary)

## Position in the Pipeline

PyMuPDF4LLM sits at the centre of the [[PDF-to-Markdown Pipeline]] as a CPU-only, no-cloud, no-token-cost conversion tool. It is built on the **MuPDF C engine** — a best-in-class PDF renderer — and claims **10× faster** throughput and **10–250× lower** infrastructure cost compared to vision-based LLM extraction approaches.

For comparative context, see [[PDF Conversion Tools]] and the academic benchmark by Santos et al. (2026) ["From PDF to RAG-Ready"](https://arxiv.org/abs/2604.04948) which evaluated Docling, MinerU, Marker, and DeepSeek-OCR across 21 pipeline configurations for downstream QA accuracy.

## Dependency Stack

```
pymupdf4llm (AGPL-3.0 / Commercial)
├── PyMuPDF (AGPL-3.0 / Commercial)
│   └── MuPDF C engine (AGPL-3.0 / Commercial)
├── pymupdf-layout (PolyForm Noncommercial / Commercial)
│   └── GNN layout analysis model (CPU-only)
└── optional OCR backends:
    ├── Tesseract OCR (Apache-2.0) — built into PyMuPDF
    ├── RapidOCR (Apache-2.0) → ONNX Runtime (MIT)
    └── PaddleOCR (Apache-2.0)
```

Key point: `pip install pymupdf4llm` automatically installs or upgrades **PyMuPDF** and **pymupdf-layout** as dependencies. OCR backends are optional and selected at runtime based on availability.

## Installation

```bash
pip install pymupdf4llm
```

Requires **Python ≥3.10**. Wheels available for Windows x86-64, Linux x86-64/aarch64, macOS x86-64/ARM64.

Optional: extend to Office documents (DOCX, XLSX, PPTX, HWP) with PyMuPDF Pro:

```bash
pip install pymupdfpro
```

## Core API

### `to_markdown(doc, **kwargs) → str | list[dict]`

The primary function. Accepts a file path string or a PyMuPDF `Document` object. Returns a Markdown string for all pages, or a list of per-page chunk dicts when `page_chunks=True`.

#### Key parameters

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| `doc` | `str` / `Document` | required | File path or PyMuPDF Document |
| `pages` | `list` / `range` / `None` | `None` | Process only specified pages (0-indexed) |
| `page_chunks` | `bool` | `False` | Return list of per-page dicts with metadata |
| `write_images` | `bool` | `False` | Save extracted images to disk |
| `image_path` | `str` | `""` | Directory for saved images |
| `image_format` | `str` | `"png"` | Output image format (png, jpg, etc.) |
| `dpi` | `int` | `150` | Image resolution for rendering |
| `image_size_limit` | `float` | `0.05` | Min image size as fraction of page dimension |
| `ignore_images` | `bool` | `False` | Disregard images (speeds up crowded pages) |
| `ignore_graphics` | `bool` | `False` | Disregard vector graphics |
| `graphics_limit` | `int` | `None` | Skip vector analysis if count exceeds threshold |
| `margins` | `float` / `list` | `0` | Page borders; `(left, top, right, bottom)` |
| `header` | `bool` | `True` | Include page header content |
| `footer` | `bool` | `True` | Include page footer content |
| `use_ocr` | `bool` | `True` | Enable automatic OCR detection |
| `force_ocr` | `bool` | `False` | Force OCR on all processed pages |
| `ocr_function` | `callable` | `None` | Custom OCR plugin function |
| `ocr_language` | `str` | `"eng"` | Tesseract language code(s), e.g. `"eng+deu"` |
| `ocr_dpi` | `int` | `300` | OCR image resolution |
| `table_strategy` | `str` | `"lines_strict"` | Table detection algorithm |
| `fontsize_limit` | `float` | `3` | Minimum font size for text extraction |
| `hdr_info` | `callable` / `object` | `None` | Custom header detection logic |
| `show_progress` | `bool` | `False` | Display progress bar |
| `extract_words` | `bool` | `False` | Include word-level bbox data in output |
| `ignore_code` | `bool` | `False` | Skip monospace/code block detection |
| `ignore_alpha` | `bool` | `False` | Include transparent text |
| `force_text` | `bool` | `True` | Generate text even when overlapping images |
| `use_glyphs` | `bool` | `False` | Use glyph-level text extraction |

#### Page chunk structure (`page_chunks=True`)

Each page is returned as a dict:

```python
{
    "metadata": {
        "format": "PDF 1.7",
        "title": "...",
        "author": "...",
        "page": 3,
        "page_count": 42,
        "file_path": "document.pdf",
        # ... additional document metadata
    },
    "toc_items": [[2, "Section Title", 3], ...],
    "tables": [{"bbox": (x0, y0, x1, y1), "row_count": n, "col_count": m}, ...],
    "images": [...],  # from Page.get_image_info()
    "graphics": [...],  # clustered vector graphics bboxes
    "text": "## Section Title\n\nBody text...",
    "words": [...],  # only if extract_words=True
}
```

### `to_text(doc, **kwargs) → str`

Plain text output, stripped of all Markdown syntax. Accepts the same parameters as `to_markdown()`. Useful for search indexing and simple NLP tasks.

### `to_json(doc, **kwargs) → list[dict]`

Structured JSON with bounding box coordinates, layout element types, font metadata, and text content for every detected element on each page. Note: header/footer exclusion is not applicable to JSON output — it always represents all data for included pages.

### `LlamaMarkdownReader`

Drop-in LlamaIndex integration:

```python
import pymupdf4llm

reader = pymupdf4llm.LlamaMarkdownReader()
docs = reader.load_data("document.pdf")

for doc in docs:
    print(doc.text)
```

The `load_data()` method internally calls `to_markdown()` and wraps the result as LlamaIndex `Document` objects. Note: `aload_data()` and `lazy_load_data()` should be ignored.

### `use_layout(yes: bool = True)`

Switch the layout analysis module on or off. When `False`, falls back to legacy header detection via `IdentifyHeaders` or `TocHeaders`.

```python
import pymupdf4llm

pymupdf4llm.use_layout(False)  # disable GNN layout analysis

# Legacy mode: font-size-based header detection
import pymupdf
doc = pymupdf.open("document.pdf")
headers = pymupdf4llm.IdentifyHeaders(doc, max_levels=3)
md = pymupdf4llm.to_markdown(doc, hdr_info=headers)

# TOC-driven headers
toc_headers = pymupdf4llm.TocHeaders(doc)
md = pymupdf4llm.to_markdown(doc, hdr_info=toc_headers)

# Custom callable
def my_headers(span, page=None):
    if span["size"] > 16:
        return "# "
    elif span["size"] > 12:
        return "## "
    return ""

md = pymupdf4llm.to_markdown(doc, hdr_info=my_headers)
```

## OCR System

### Hybrid OCR Strategy

PyMuPDF4LLM does **not** blindly OCR every page. It analyses each page first and applies OCR **only to regions lacking extractable, legible text**. This selective approach typically reduces OCR processing time by ~50% while preserving the precision of native digital text extraction.

#### Auto-OCR triggers

OCR is invoked automatically when:

1. **No text at all** — page is image-covered with no selectable content. Heuristics also check image quality to distinguish scanned text pages from photographs.
2. **Garbled text** — page has a text layer but >10% of characters are unreadable (replacement Unicode characters). Only the broken spans are targeted, not the full page.

#### Forcing and disabling OCR

```python
# Force OCR on every page (e.g., known-corrupt text layer)
md = pymupdf4llm.to_markdown("document.pdf", force_ocr=True)

# Force OCR on specific pages only
md = pymupdf4llm.to_markdown("document.pdf", pages=[2, 3, 4], force_ocr=True)

# Disable OCR entirely (pages with no text return empty strings)
md = pymupdf4llm.to_markdown("document.pdf", use_ocr=False)

# Set OCR resolution (default 300 dpi; higher values cost quadratically more)
md = pymupdf4llm.to_markdown("document.pdf", ocr_dpi=150)

# Specify OCR language
md = pymupdf4llm.to_markdown("document.pdf", ocr_language="eng+fra")
```

⚠️ `force_ocr=True` on clean, text-based PDFs will slow processing significantly (several seconds per page) and may reduce output quality.

#### OCR plugin selection order

PyMuPDF4LLM automatically selects the best available OCR engine at runtime:

| Priority | Plugin | Engines | Requirement |
|---|---|---|---|
| 1 | `rapidtess_api` | RapidOCR + Tesseract | Both installed |
| 2 | `paddletess_api` | PaddleOCR + Tesseract | Both installed |
| 3 | `rapidocr_api` | RapidOCR | RapidOCR + [[ONNX Runtime]] |
| 4 | `paddleocr_api` | PaddleOCR | PaddleOCR installed |
| 5 | `tesseract_api` | Tesseract | Tesseract installed (built into PyMuPDF) |

If none are available and `force_ocr=False`, OCR is skipped with a warning. If `force_ocr=True` and no engine is available, an exception is raised.

#### Custom OCR function

```python
import pymupdf4llm
from pymupdf4llm.ocr import rapidocr_api
from pymupdf4llm.helpers.utils import analyze_page

def my_ocr_function(page, pixmap=None, dpi=300, language="eng"):
    analysis = analyze_page(page)
    if not analysis["needs_ocr"]:
        return None
    if analysis["reason"] == "ocr_spans":
        return None
    rapidocr_api.exec_ocr(page, pixmap=pixmap, dpi=dpi, language=language)
    return None

md = pymupdf4llm.to_markdown("input.pdf", ocr_function=my_ocr_function)
```

The function must accept at least a PyMuPDF `Page` object and insert recognized text into it using PyMuPDF's text insertion methods. No return value expected.

#### `analyze_page()` decision dictionary

```python
from pymupdf4llm.helpers.utils import analyze_page

analysis = analyze_page(page)
```

Returns a dict with keys: `covered` (Rect), `img_joins`, `img_area`, `txt_joins`, `txt_area`, `vec_joins`, `vec_area` (all floats, fractions of covered area), `chars_total`, `chars_bad`, `ocr_spans` (ints), `img_var`, `img_edges` (floats), `vec_suspicious` (int), `reason` (str or None), `needs_ocr` (bool).

Reason values: `"chars_bad"`, `"ocr_spans"`, `"vec_text"`, `"img_text"`.

## Usage Patterns

### Basic conversion

```python
import pymupdf4llm

md = pymupdf4llm.to_markdown("research-paper.pdf")
print(md)
```

### Save to file

```python
from pathlib import Path

md = pymupdf4llm.to_markdown("document.pdf")
Path("output.md").write_bytes(md.encode())
```

### Page subset

```python
md = pymupdf4llm.to_markdown("document.pdf", pages=[0, 1, 5])
```

### Extract images alongside text

```python
md = pymupdf4llm.to_markdown(
    "document.pdf",
    write_images=True,
    image_path="./images",
    image_format="png",
    dpi=150,
)
```

### RAG chunking with ChromaDB

```python
import pymupdf4llm
import chromadb
from chromadb.utils.embedding_functions import SentenceTransformerEmbeddingFunction

chunks = pymupdf4llm.to_markdown("document.pdf", page_chunks=True)

client = chromadb.Client()
collection = client.create_collection(
    "docs",
    embedding_function=SentenceTransformerEmbeddingFunction(),
)

collection.add(
    documents=[c["text"] for c in chunks],
    metadatas=[c["metadata"] for c in chunks],
    ids=[f"page-{c['metadata']['page']}" for c in chunks],
)
```

### LangChain integration

```python
from langchain.text_splitter import MarkdownTextSplitter
import pymupdf4llm

md = pymupdf4llm.to_markdown("document.pdf")
splitter = MarkdownTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = splitter.create_documents([md])
```

### Batch conversion loop

```python
from pathlib import Path
import pymupdf4llm

docs_dir = Path("./documents")
all_chunks = []

for pdf in docs_dir.glob("*.pdf"):
    chunks = pymupdf4llm.to_markdown(str(pdf), page_chunks=True)
    all_chunks.extend(chunks)

print(f"Total chunks: {len(all_chunks)}")
```

### Pass PyMuPDF Document object

```python
import pymupdf
import pymupdf4llm

doc = pymupdf.open("document.pdf")
# Pre-process pages as needed, then extract
md = pymupdf4llm.to_markdown(doc)
```

## Output Format Reference

### Markdown (`to_markdown`)

GitHub-compatible Markdown with:
- `#`–`######` headings derived from font size hierarchy
- `**bold**`, `*italic*`, `` `monospace` `` inline formatting
- Fenced code blocks for detected code spans
- GFM pipe tables for detected table regions
- `![alt](path)` image references for extracted images
- Ordered and unordered lists

### JSON (`to_json`)

Structured output with bounding box coordinates, layout element types, font metadata, and text content for every detected element on each page.

### Plain text (`to_text`)

Stripped of all Markdown syntax. Useful for search indexing.

## Supported Document Formats

| Format | Notes |
|---|---|
| PDF | Full support including scanned pages (via OCR) |
| XPS / OXPS | Text and image extraction |
| EPUB / MOBI / FB2 | Chapter-aware extraction |
| Images (PNG, JPG, TIFF) | Single-page with optional OCR |
| Office (DOCX, XLSX, PPTX, HWP) | Requires PyMuPDF Pro |

## Performance

Built on the MuPDF C engine, requiring no GPU:
- **10× faster** on standard cloud instances vs vision-based LLM extraction
- **Up to 250× lower** infrastructure cost
- **Matches or exceeds** vision-LLM accuracy on table detection
- Hybrid OCR reduces processing time by ~50% vs full-document OCR

## Licensing

| Component | License | Notes |
|---|---|---|
| PyMuPDF4LLM | AGPL-3.0 / Artifex Commercial | Free for open-source projects |
| PyMuPDF / MuPDF | AGPL-3.0 / Artifex Commercial | Same dual licensing |
| pymupdf-layout | PolyForm Noncommercial / Artifex Commercial | Noncommercial use only without commercial license |

The [[PyMuPDF Layout]] module's PolyForm license means it is free for research and noncommercial use but requires a commercial license from Artifex for proprietary deployment. This is relevant for the [[DSA Document Management]] pipeline if commercial applications are planned.

## Related Concepts

- [[PDF-to-Markdown Pipeline]] — the overall workflow this tool serves
- [[PDF Conversion Tools]] — comparative landscape
- [[PDF Converter Licensing]] — AGPL and PolyForm implications
- [[PyMuPDF Layout]] — the GNN layout analysis module
- [[ONNX Runtime]] — inference engine for the RapidOCR backend
- [[RapidOCR]] — the preferred OCR plugin
- [[PyMuPDF]] — the base library
- [[Tesseract OCR]] — the OCR engine available as a plugin option
- [[Agentpdf]] — an alternative C++ converter with [[Agent-Tuned PDF Conversion|agent-tuned]] methodology
- [[Figmark]] — figure-aware enrichment complement
- [[Figure-Aware PDF Extraction]] — general enrichment methodology
- [[Recipe-Driven PDF Conversion]] — where PyMuPDF4LLM appears as a converter in recipes
- [[Best-Source-First Document Conversion]] — routing strategy
- [[pdf2md Project]] — the research programme
- [[Transformer]] — architecture used by some competing vision-based PDF tools (Nougat, Marker)
- [[Tokenization]] — relevant when converted text feeds language models
