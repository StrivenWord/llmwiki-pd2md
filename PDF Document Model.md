---
title: PDF Document Model
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf-conversion
  - methodology
  - pdf2md
  - dsa-document-management
---

A technical note on what PDF is as a data format — its architecture, its strengths, and the structural features it offers (or does not offer) for extraction.

## What PDF Was Built For

PDF (Adobe, 1993; ISO 32000 since 2008) was optimized for **fixed visual rendering that looks identical on any system** — print fidelity, layout preservation, tamper-resistance. It encodes *visual layout*, not *semantic structure*. The standard format has no native tags for "this is a heading," "this is a table," "read this column first," or "this claim is the novel contribution vs. background."

## The "No Semantics" Claim — Qualified

The common claim that "PDF has no semantic structure" is accurate for the vast majority of PDFs in circulation but needs qualification. The PDF specification includes features that *can* encode structure:

- **Tagged PDF** (ISO 32000, §14.8): A structure tree with marked content, sectioning, tables, lists, figures, and reading order hints. Required by PDF/UA (Universal Accessibility).
- **Document outlines** (bookmarks): A hierarchical table of contents embedded in the PDF.
- **Metadata**: XMP metadata streams (Dublin Core, PRISM) for title, author, subject, keywords, dates.
- **Links and annotations**: Hyperlinks, cross-references, and annotation types.
- **Optional content**: Layers and visibility control.

However, these features are:

1. **Rarely used**: Most PDF producers (Word processors, LaTeX compilers, web-to-PDF renderers) do not generate tagged PDFs consistently.
2. **Often incorrect**: When tags are present they may be structurally wrong, incomplete, or inconsistent.
3. **Not required by consumers**: PDF viewers and readers ignore tags for display purposes.
4. **Lost on conversion**: Many workflows strip or ignore structure when processing PDFs.

## What PDFs Actually Contain

A typical PDF is an object graph:

- **Pages**: Content streams with graphics operators (text placement, line drawing, image embedding).
- **Fonts**: Embedded or referenced, with encoding mappings.
- **Images**: Raster images (JPEG, PNG, TIFF) and vector graphics.
- **Text**: Positioned on the page via text operators; no inherent reading order or structural semantics.
- **Annotations**: Notes, highlights, links, form fields.
- **Metadata**: Title, author, producer, creation date.
- **Bookmarks/Outlines**: Optional navigational hierarchy.

## Why This Matters for Extraction

The gap between "PDF encodes visual layout" and "we need semantic structure" is the root of every extraction problem:

- **Reading order**: Text operators place glyphs at coordinates; logical order must be reconstructed.
- **Tables**: Grid lines are just drawn rectangles; table structure must be inferred from visual alignment.
- **Figures and captions**: No explicit figure/caption relationship; proximity must be used.
- **Footnotes**: No footnote/body-text link; visual placement is the only clue.
- **Equations**: May be text, images, or vector graphics; no standard equation encoding in generic PDFs.

## The Tagged PDF Exception

When a PDF is properly tagged:

- The structure tree provides heading levels, section boundaries, table structure, figure-caption pairs, and reading order.
- This information is extractable — but most PDF processing tools (including many PDF-to-Markdown converters) do not use the structure tree, relying instead on visual heuristics or ML models.
- The gap between what the *standard* supports and what *tools actually extract* is significant.

## Related Concepts

- [[PDF Extraction Failure Modes]] — taxonomy of problems rooted in the PDF object model
- [[Best-Source-First Document Conversion]] — avoiding PDF entirely when LaTeX source is available
- [[PDF-to-Markdown Pipeline]] — the conversion workflow
- [[PyMuPDF4LLM]] — uses PyMuPDF/MuPDF which can access structure trees
- [[Recipe-Driven PDF Conversion]] — where document class (tagged vs. untagged) matters for tool selection
