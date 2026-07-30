---
title: Figmark Service Mode
created: "2026-07-28T18:30:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - pdf-conversion
  - figure-extraction
  - air-gapped-llm
  - pdf2md
  - tools
  - dsa-document-management
source_type: project-documentation
source_url: https://github.com/Ztein/figmark
source_date: "2026-07-28"
source_status: unreviewed
---

**Figmark Service Mode** is the containerized deployment shape of the [[Figmark Workflow]]: a hardened, self-hosted HTTP service that converts documents to figure-described Markdown behind an API, suitable for air-gapped deployment. Where the CLI writes files, the service returns everything inline as JSON — and it additionally speaks the **Mistral-OCR wire format**, so any client built for that API (LibreChat in particular) can use Figmark unchanged as its OCR backend.

## Why a Service

The [[Figmark Workflow|CLI workflow]] fits per-corpus batch runs. The service shape fits:

- **Shared conversion infrastructure** — one deployment serves many clients and corpora.
- **Air-gapped stacks** — a single container needing only a reachable OpenAI-compatible vision endpoint; data never leaves the network. This satisfies the same local-only constraint as [[PDF Oxide]]'s MCP server, by a different path (HTTP service vs. in-session tool).
- **Drop-in OCR backends** — tools that already speak Mistral OCR get figure-aware conversion for free.

## Container Deployment

Prebuilt images are published to GHCR (`:edge` for every green build of `main`, `:<version>` + `:latest` for releases):

```bash
docker pull ghcr.io/ztein/figmark:edge

cp config.example.yaml config.yaml   # edit api.base_url + api.model
mkdir -p secrets
printf '%s' 'a-strong-token'   > secrets/auth_token
printf '%s' "$FIGMARK_API_KEY" > secrets/figmark_api_key
docker compose up -d
```

Deployment posture, per the upstream runbook (`docs/deployment.md`) and `SECURITY.md`:

- **Non-root**, read-only-rootfs compatible, self-contained image (Tesseract + language data baked in).
- **Hard Trivy scan gate** in CI.
- **Secrets from files**, never baked into the image or passed as plaintext environment variables.
- An **`-office` image variant** (`ghcr.io/ztein/figmark:<version>-office`) adds minimal headless LibreOffice for docx/xlsx/pptx input; the default image stays slim and does not carry LibreOffice's CVE surface. The input gate sniffs actual content (magic bytes + container inspection), so a mislabelled file fails loud instead of being mis-parsed.

## The `/v1/convert` API

```bash
curl -s -X POST http://127.0.0.1:8000/v1/convert \
  -H "Authorization: Bearer a-strong-token" \
  -F "file=@document.pdf;type=application/pdf"
```

Unlike the CLI's file outputs, the HTTP surface returns one JSON object:

| Field | Meaning |
|---|---|
| `markdown` | The converted document, with `<!-- page N -->` provenance markers. |
| `page_count` / `figure_count` / `skipped_count` | Pages processed, figures described, images skipped by the significance gate. |
| `language` | Detected document language. |
| `usage` | `prompt_tokens`, `completion_tokens`, `total_tokens`, `api_calls`, `calls_missing_usage`. |
| `estimated_cost` / `currency` | Monetary estimate — **`null` unless both token prices are set** in `config.yaml`, never a misleading `0`. |

Health/metadata endpoints are auth-free: `GET /readyz` and `GET /version`. The `usage` and cost fields map directly onto the provenance fields of [[Recipe-Driven PDF Conversion]] output frontmatter — a service run is self-reporting.

## The Mistral-OCR-Compatible Endpoint

The server implements the Mistral OCR wire format, so clients that expect that API — notably [LibreChat](https://www.librechat.ai/docs/features/ocr) — can point at Figmark unchanged: set the client's `OCR_BASEURL` to `http(s)://<figmark-host>/v1` and `OCR_API_KEY` to the Figmark bearer token. The four-call flow LibreChat's default strategy makes:

```
POST /v1/files  →  GET /v1/files/{id}/url  →  POST /v1/ocr  →  DELETE /v1/files/{id}
```

with responses shaped as `{ "pages": [ { "index", "markdown", "images" } ] }`. Contract details:

- **Supported `/v1/ocr` parameters**: `model` (echoed, not selected — Figmark always runs its own pipeline), `document` (`document_url` — a Figmark signed file URL or inline `data:` URL — `image_url` with the same constraints, or `type: "file"` with a `file_id`), `pages` (0-based indices and/or `"a-b"` ranges; unrequested pages cost no pipeline work), `include_image_base64`, `image_limit`, `image_min_size`.
- **Figure references are contract-shaped**: Markdown figure refs are ids matching `pages[].images[].id`; `images[]` carries bbox coordinates (PDF points, matching `dpi: 72` in `pages[].dimensions`) and a base64 data URI when `include_image_base64: true` — figures can be re-inlined from the response alone.
- **Contract honesty**: every other documented Mistral OCR parameter (annotation formats, `table_format`, …) is **rejected with a `422` naming the parameter** rather than silently ignored — a client never receives an answer with different semantics than it asked for. Scanned pages that cannot be OCR'd likewise fail loud with a `422` naming the page, the reason, and the remedy.

**Significance for pdf2md**: the Mistral-OCR contract turns Figmark into an interoperability surface. Any tool in a local RAG stack that expects Mistral OCR can receive figure-aware, provenance-marked Markdown — the air-gapped counterpart of the managed-knowledge services discussed in [[Owned Markdown versus Managed Knowledge]].

## Limitations

- **Raster OCR is Tesseract-grade, not VLM-grade.** The service is strongest on born-digital, figure-heavy PDFs and weaker than a dedicated VLM-OCR on messy scans and handwriting. It accepts only formats in the `input.formats` allowlist (PDF by default; PyMuPDF-native formats such as EPUB are free to enable); anything else — including raster images via `image_url` — returns `415`. Route scan-heavy corpora per [[Best-Source-First Document Conversion]].
- All workflow-level limitations from the [[Figmark Workflow]] (borderless tables, broken text layers, xlsx pagination, footnotes) apply identically in service mode.

## Related Concepts

- [[Figmark Workflow]] — the CLI workflow this service wraps
- [[Figmark]] — the research capture
- [[Conversion Workflows]] — the portal comparing all researched workflows
- [[PDF Oxide]] — the other local-only service shape (MCP) in the air-gapped stack
- [[Owned Markdown versus Managed Knowledge]] — the design trade this service navigates
- [[Recipe-Driven PDF Conversion]] — where `usage`/cost self-reporting lands as provenance
- [[PDF Converter Licensing]] — Figmark is MIT-licensed, avoiding AGPL/PolyForm constraints on deployed services

---

**Workflows:** [[Conversion Workflows]] · [[PDF-to-Markdown Pipeline]] · [[Recipe-Driven PDF Conversion]] · [[Best-Source-First Document Conversion]] · [[Agent-Tuned PDF Conversion]] · [[Figmark Workflow]] · [[Figmark Service Mode]]
