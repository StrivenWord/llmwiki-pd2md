---
title: twillm CLI
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - twillm
  - architecture
  - pdf2md
  - dsa-document-management
---

The twillm command-line interface. Implementation: `cli.js` in the root of the [[pdf2md Repository Map|pdf2md repository]].

## Invocation

```
twillm [vault-path] [++plugin...] [-- tiddlywiki-args...]
```

Documented at `cli.js:23-42`.

### twillm Options

- `-h`, `--help`: Print help, exit 0.
- `-v`, `--version`: Print package version, exit 0.

Scanning stops at the first `--`; subsequent flags belong to TiddlyWiki.

### Vault Detection

Priority order (`cli.js:46-60, 141-169`):

1. First explicit non-option argument.
2. `./vault`
3. `./notes`
4. `./content`
5. Current directory if `.obsidian/` exists.
6. Otherwise error and exit 1.

Caveat: explicit paths are not verified as directories — a regular file can pass the check.

### Plugin Arguments

Arguments beginning with `+` before `--` are treated as user plugins (`cli.js:141-159`):

- `+plugin-name` — named plugin from TiddlyWiki's plugin path.
- `++/absolute/or/relative/plugin/folder` — folder plugin.

This behaviour is implemented but omitted from the CLI help output.

Bundled plugins (`cli.js:187-205`) are resolved to absolute `++` paths for `tw5-graph` and `tw5-vis-network`. If either bundled plugin cannot be resolved, it is silently omitted — although the template's graph tiddlers still expect them.

### TiddlyWiki Passthrough

- No passthrough command specified: defaults to `--listen` (live wiki server on `http://localhost:8080`).
- Any passthrough command suppresses `--listen`.
- Example static-render command: `twillm vault -- --render '[type[text/x-markdown]]' ...`

The effective spawned command is:

```
node tiddlywiki.js ++graph-plugin ++vis-plugin [user plugins] twillm-wiki/ [passthrough commands]
```

(`cli.js:207-212`)

### npm Scripts

From `package.json`:

| Script | Command | Effect |
|---|---|---|
| `npm start` | `node ./cli.js vault` | Serve the vault at `http://localhost:8080` |
| `npm test` | `node ./test/smoke.js` | Run the end-to-end contract test |
| `npm run build` | `node ./cli.js vault -- --render '[type[text/x-markdown]]' ...` | Render Markdown tiddlers to static HTML |

Note: the script name is `build`, so `npm run build` (not `npm build`).

## Limitations

- **No explicit vault directory validation**: An explicit path that happens to be a regular file can pass.
- **User plugin syntax undocumented**: `+plugin` behaviour is implemented but absent from help output.
- **Missing bundled plugins fail silently**: Unresolved graph plugins are removed without warning, though template graph tiddlers still expect them.
- **No programmatic API**: `cli.js` exports nothing; it executes at module load.
- **No child process error handler or signal forwarding**: Only `exit` is handled (exit 1 on signal).

## Related Concepts

- [[twillm Architecture]] — full runtime design
- [[twillm Dynamic Store]] — filesystem watching and persistence
- [[twillm Testing and CI]] — test coverage
- [[pdf2md Repository Map]] — directory layout
- [[TiddlyWiki Frontmatter Round-Trip]] — YAML serialization
