---
title: twillm Architecture
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - twillm
  - architecture
  - pdf2md
  - dsa-document-management
---

twillm is a Node.js CLI tool that exposes a Markdown/TiddlyWiki vault through a live TiddlyWiki server. It is the viewer and collaboration surface for the [[pdf2md Project]]'s knowledge vault — it does **not** perform PDF conversion itself.

- **npm package**: `twillm` (v0.0.1)
- **Homepage**: https://github.com/Jermolene/twillm
- **License**: BSD-3-Clause
- **Node.js**: ≥22
- **Dependencies**: TiddlyWiki (unreleased `bidirectional-filesystem` branch), tw5-graph, tw5-vis-network

The architecture diagram shipped with twillm (see `template-wiki/tiddlers/architecture.svg`) depicts:

```
LLM coding agent ↔ Markdown vault ↔ TiddlyWiki server ↔ Browser UI
```

## Runtime Data Flow

The concrete data flow when `twillm` is invoked:

1. **Parse arguments**: twillm flags (`-h`, `-v`), optional vault path, `+plugin` arguments, `--` passthrough separator, then TiddlyWiki commands.
2. **Detect the vault**: Explicit path, then `./vault`, `./notes`, `./content`, or current directory if `.obsidian/` exists. Error and exit 1 if nothing found.
3. **Materialize the wiki**: Recursively copy missing template files from `template-wiki/` into `twillm-wiki/`. Existing files are never overwritten.
4. **Generate the dynamic-store loader**: Write `twillm-wiki/tiddlers/vault-loader/tiddlywiki.files` with a relative path to the vault and configuration for recursive `.md`/`.tid` watching.
5. **Resolve plugins**: Locate the TiddlyWiki executable, graph plugin, and vis-network plugin paths.
6. **Spawn TiddlyWiki**: Execute `node tiddlywiki.js ++<graph> ++<vis> [user plugins] twillm-wiki/ [--listen | passthrough commands]`.

Implementation: `cli.js:119-213`.

## Materialization Model

The `copyDirIfMissing()` function (`cli.js:64-87`) uses a deliberate design:

- Creates destination directories recursively.
- Recurses through the template, skipping `.DS_Store`.
- Copies only files absent from the destination.
- Never overwrites an already-materialized file.

Consequences:
- User customizations in `twillm-wiki/` persist across runs.
- New template files propagate on the next run.
- Fixes to existing template files do **not** propagate automatically.
- Deleting one materialized file restores the current template copy on the next run.
- `vault-loader/tiddlywiki.files` is the exception: always regenerated.

This makes `twillm-wiki/` commit-friendly: users can add custom wikitext tiddlers, themes, and configuration and share them via Git.

## Plugin Architecture

### Bundled plugins (in `tiddlywiki.info`)
- `tiddlywiki/markdown` — Renders `.md` bodies, extracts/writes YAML frontmatter
- `tiddlywiki/tiddlyweb` — HTTP server for the browser
- `tiddlywiki/filesystem` — Filesystem syncadaptor with dynamic-store watcher
- `tiddlywiki/tour` — Onboarding tour
- `tiddlywiki/confetti` — Visual flair
- `tiddlywiki/dynannotate` — Dynamic annotation support

### Graph plugins (resolved to absolute `++` paths)
- `tw5-graph/plugins/graph` — Graph definitions and widgets
- `tw5-vis-network/plugins/vis-network` — Graph rendering backend

### User plugins
- Arguments beginning with `+` before `--` are treated as user plugins.
- `+plugin-name` for named plugins; `++/absolute/path` for folder plugins.
- Implemented at `cli.js:141-159` but not documented in help output.

## TiddlyWiki Branch Dependency

twillm depends on the unreleased [`bidirectional-filesystem` branch](https://github.com/TiddlyWiki/TiddlyWiki5/pull/9806) of TiddlyWiki, which provides:

- `dynamicStore` support in `tiddlywiki.files` — Chokidar-based filesystem watching.
- YAML frontmatter deserializer + serializer in the Markdown plugin.
- Boot-ordering fix so plugin-provided deserializers are available when wiki tiddler files load.
- `tiddlerserializer` module type for round-tripping non-wikitext tiddlers as single files (no `.meta` sidecar).

The standard `tiddlywiki` npm release does not provide these features.

## Limitations

- **No programmatic API**: `cli.js` exports nothing; it executes argument parsing and process control at module load.
- **No explicit vault directory validation**: An explicit path that happens to be a regular file can pass.
- **User plugin syntax undocumented**: `+plugin` behaviour is implemented but absent from help output.
- **Missing bundled plugins fail silently**: `filter(Boolean)` removes unresolved graph plugins without warning, though template graph tiddlers still expect them.
- **No child process error handler or signal forwarding**: Only `exit` is handled; child errors produce exit 1.
- **Filesystem namespace flattened**: Duplicate titles in different directories can collide.
- **Template fixes do not propagate**: Fixes to shipped template files never reach materialized wikis.

## Related Concepts

- [[pdf2md Repository Map]] — directory layout and component relationships
- [[twillm CLI]] — command-line interface details
- [[twillm Dynamic Store]] — filesystem watching and persistence
- [[TiddlyWiki Frontmatter Round-Trip]] — YAML serialization behaviour
- [[twillm Testing and CI]] — test coverage and CI pipeline
- [[pdf2md Project]] — the research programme overview
- [[Coexistance of .md and .tid files]] — dual-format behaviour
- [[Directories are ignored]] — subdirectory indexing
