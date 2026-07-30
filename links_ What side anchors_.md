---
title: "links: What side anchors?"
created: "2026-07-27T16:53:15.029Z"
modified: "2026-07-27T17:18:45.196Z"
tags:
  - about-twillm
  - human-written
  - dsa-document-management
type: text/markdown
---

In conventional TiddlyWiki wikitext [[syntax|https://tiddlywiki.com/#Linking in WikiText]], the [[anchor|https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a]] is to the right of the pipe character (`|`), while to its left, within the double brackets (`[[` `]]`), is the clickable text that leads to the anchor.

Although using a similar syntax including the double brackets, Obsidian [[has the anchor to the left|https://obsidian.md/help/links/#Change+the+link+display+text]] of the pipe. This could confuse the rending of vaults used in both Obsidian and TiddlyWiki. Fortunately, the simplest case of the syntax -- directly linking to an item by surrounding its name in double brackets -- works the same in both.

This matters for the [[PDF-to-Markdown Pipeline]] because different conversion tools may produce different link formats. When converting academic PDFs with internal cross-references (e.g., "see Section 3.2"), the output markdown must use wikilinks compatible with this vault's conventions.