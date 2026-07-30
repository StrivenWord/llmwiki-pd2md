---
title: PDF Converter Licensing
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf-conversion
  - tools
  - licensing
  - methodology
  - pdf2md
  - dsa-document-management
---

A licensing comparison of PDF-to-Markdown tools relevant to the [[pdf2md Project]]. Licensing affects deployment options, distribution constraints, and commercial viability.

## License-by-License Comparison

| License | Example tools | Free for research | Free for open source | Commercial deployment | Key restriction |
|---|---|---|---|---|---|---|
| **AGPL-3.0** | [[PyMuPDF4LLM]], PyMuPDF/MuPDF | Yes | Yes (if project is AGPL-compatible) | Requires commercial license from Artifex | Network-use clause: if you run it as a service, you must release source |
| **PolyForm Noncommercial** | [[PyMuPDF Layout]] | Yes | Only for noncommercial projects | Requires commercial license from Artifex | Any commercial use requires a paid license |
| **GPL-family** | [[Poppler]] (xpdf-derived) | Yes | Yes (requires GPL compliance) | Requires GPL-compatible distribution | Strong copyleft; dynamically linked binaries must be GPL-compatible |
| **MIT** | [[PDF Oxide]] (Rust core), ONNX Runtime | Yes | Yes | Yes | Attribution required (must include copyright notice) |
| **Apache-2.0** | [[RapidOCR]], [[Tesseract OCR]], Docling | Yes | Yes | Yes | Patent grant included; attribution required |
| **BSD 2-Clause** | [[Leptonica]] | Yes | Yes | Yes | Attribution required (no endorsement clause) |
| **GPL-3.0** | Grobid | Yes | Yes | Requires GPL compliance | Copyleft applies to derivative works |
| **BSD-3-Clause** | twillm (TiddlyWiki) | Yes | Yes | Yes | Attribution required |
| **No license** | [[Agentpdf]] | Source available but no explicit grant | Ambiguous | Ambiguous | Users lack explicit copy/modify/redistribute rights |

## What This Means for the DSA Pipeline

### For postgraduate research (noncommercial)
- The [[PyMuPDF4LLM]] stack (AGPL + PolyForm) is **free to use** for academic research.
- [[RapidOCR]] and [[ONNX Runtime]] are permissively licensed (Apache-2.0, MIT).
- [[PDF Oxide]] is MIT/Apache-2.0 — no licensing friction at all.

### For deployment or distribution
- If the pipeline is deployed as a **service** (e.g., a hosted conversion API), AGPL's network-use clause triggers — source must be released unless a commercial license is obtained from Artifex.
- If the pipeline is **distributed** (e.g., as part of a software package), AGPL requires the whole distribution to be AGPL-compatible.
- [[PyMuPDF Layout]]'s PolyForm Noncommercial license requires a commercial license for **any commercial use**, even if the pipeline is not distributed or run as a service.
- [[Poppler]]'s GPL-family licensing means a distributed binary that dynamically links Poppler must make its own source available under GPL-compatible terms.
- [[Agentpdf]] currently has no LICENSE file, creating ambiguity about user rights. Before distribution, a license must be chosen that accounts for its GPL-licensed Poppler dependency.

### For tool selection
- [[PDF Oxide]]'s permissive licensing makes it the lowest-friction choice for any deployment scenario.
- The PyMuPDF stack's licensing creates friction at the commercial/deployment boundary but is free for research.
- Mixing AGPL code with proprietary code requires careful legal analysis.

## Practical Guidance

1. **For research use only**: The licensing of the full PyMuPDF stack ([[PyMuPDF4LLM]], [[PyMuPDF Layout]]) is a non-issue. Use whatever tool works best.
2. **For tools you might distribute or commercialize**: Prefer MIT/Apache-2.0 tools ([[PDF Oxide]], [[RapidOCR]], Docling, Marker) or budget for commercial licenses.
3. **For the recipe pipeline**: The [[Recipe-Driven PDF Conversion|recipe]] abstracts the converter choice, so licensing can be evaluated per tool and switched later without changing the pipeline architecture.
4. **For the vault**: All vault content (notes, this tiddler) is informational and does not inherit licenses from the tools it documents.

## Related Concepts

- [[PDF Conversion Tools]] — the tools this licensing comparison covers
- [[PyMuPDF4LLM]] — AGPL + PolyForm licensing stack
- [[PyMuPDF Layout]] — PolyForm Noncommercial details
- [[Poppler]] — GPL-family licensing
- [[Tesseract OCR]] — Apache-2.0 licensing
- [[Leptonica]] — BSD 2-Clause licensing
- [[Agentpdf]] — currently unlicensed project
- [[PDF Oxide]] — MIT/Apache-2.0 alternative
- [[Recipe-Driven PDF Conversion]] — where converter licensing affects recipe portability
- [[Owned Markdown versus Managed Knowledge]] — where licensing affects the hosting model
