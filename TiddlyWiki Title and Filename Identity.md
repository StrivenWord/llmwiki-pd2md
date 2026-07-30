---
title: TiddlyWiki Title and Filename Identity
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - twillm
  - architecture
  - pdf2md
  - dsa-document-management
---

How tiddler titles and filenames relate in the [[twillm Architecture|twillm]] vault system, and the collision risks this creates.

## Title Precedence

In TiddlyWiki, the `title` field in YAML frontmatter **wins over the filename** when they differ. A file named `my-note.md` with frontmatter `title: "My Note"` will appear in the wiki as "My Note", not "my-note". The `title` is the canonical identity.

This has a practical consequence: wikilinks use the `title`, not the filename. `[[My Note]]` links correctly; `[[my-note]]` may not resolve.

## Existing Mismatches in the Vault

Several vault files already demonstrate title/filename divergence:

| Filename | Title |
|---|---|
| `Subword Tokenization.md` | `Tokenization` |
| `New Note.md` | `A New Note` |
| `index.md` | `Index` |
| `links_ What side anchors_.md` | `links: What side anchors?` |
| `Draft of 'New Tiddler'.md` | `Draft of 'New Tiddler'` |

The filename `links_ What side anchors_.md` uses underscores to replace characters illegal in filenames (`:`, `?`). This is a sanitization strategy — but it means the filename cannot be mechanically derived from the title.

## Namespace Flattening

[[Directories are ignored|Subdirectories are recursively loaded]], but all tiddlers exist in a single **flat title namespace**. Two files in different directories with the same title will collide:

```
vault/A/review.md   (title: "Review")
vault/B/review.md   (title: "Review")  ← collision
```

There is no directory-qualified namespace in TiddlyWiki. The loader does not prevent duplicate titles.

## Conventions

The vault follows these conventions per `AGENTS.md`:

- Keep `title` and filename in sync where possible.
- For titles containing characters illegal in filenames (`:`, `?`, `/`, `\`), sanitize the filename with underscores or dashes.
- Use consistent naming patterns: `AuthorLastName-Year-ShortTitle.md` for academic papers.
- When using subdirectories for organization, represent that hierarchy in the title or tags, not the directory path (which is invisible in TiddlyWiki).

## Collision Prevention

To avoid namespace collisions:

1. **Unique titles**: Ensure every note has a unique title, even across subdirectories.
2. **Tag-based organization**: Use tags rather than directory structure for categorization.
3. **Descriptive titles**: Prefer specific titles ("Santos 2026 — From PDF to RAG-Ready") over generic ones ("Review", "Notes").
4. **Standard naming**: Follow the vault naming convention.

## Related Concepts

- [[Coexistance of .md and .tid files]] — dual-format behaviour
- [[Directories are ignored]] — subdirectory indexing
- [[TiddlyWiki Frontmatter Round-Trip]] — how titles are serialized
- [[twillm Dynamic Store]] — the loader configuration
- [[DSA Document Management]] — naming conventions for the vault
