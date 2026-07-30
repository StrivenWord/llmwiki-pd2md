---
title: PaperQA2
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - literature
  - rag
  - agentic
  - retrieval
  - pdf2md
  - tools
  - dsa-document-management
---

PaperQA2 is an open-source agentic RAG framework from FutureHouse for scientific document question-answering with citations. It is a retrieval and synthesis system, not a PDF-to-Markdown converter — it parses, indexes, retrieves, and answers without producing an intermediate Markdown artifact.

- **GitHub**: https://github.com/Future-House/paper-qa
- **License**: Open source (FutureHouse)
- **Status**: Active; moved to CalVer (calendar versioning) in December 2025

## Architecture

PaperQA2 is an agentic system: given a corpus of PDFs and a question, it:

1. **Parses and caches** each PDF into a full-text index.
2. **Fetches metadata**, including Semantic Scholar citation counts and a **retraction check**.
3. **Performs agentic RAG**: query expansion, search over the index, re-ranking of candidate passages, contextual summarization, and cited answer generation.
4. **Returns** an answer grounded in specific passages with citations.

The parsing/embedding step is **one-time and cached**. What recurs per question is LLM inference — in agentic mode, this is many model calls (search → re-rank → contextual summarize → answer), so it is token-heavy per question.

## Relevance to pdf2md

PaperQA2 represents the "managed knowledge" alternative to the owned-Markdown approach. The [[pdf2md Project]]'s proposed [[Owned Markdown versus Managed Knowledge|parallel-validation design]] would run PaperQA2 as a baseline against the owned-Markdown pipeline:

- The owned-Markdown pipeline produces the primary auditable artifact.
- PaperQA2 queries the same corpus and answers the same questions.
- Scoring PaperQA2's answers against the human-assembled corpus turns the literature review into a methodological contribution (AI vs. human analytical output under bounded information).

### Caveats

- **Token-heavy in agentic mode**: The many-step RAG loop is expensive per query.
- **Version pinning essential**: CalVer means breaking changes are possible; pin the PaperQA2 version in any [[Recipe-Driven PDF Conversion|recipe]] that uses it.
- **Zotero-integrated fork exists**: A fork with direct Zotero integration is available.
- **Index is yours, models are yours**: Self-hosted means you control the index and the models, but you pay your own inference costs.

## Related Concepts

- [[Owned Markdown versus Managed Knowledge]] — the core trade this tool represents
- [[PDF-to-Markdown Pipeline]] — the alternative (owned) approach
- [[Recipe-Driven PDF Conversion]] — where PaperQA2 might serve as an evaluation baseline
- [[pdf2md Onboarding and Synthesis Brief]] — where PaperQA2 is positioned in the programme
- [[pdf2md Sources]] — bibliography hub
