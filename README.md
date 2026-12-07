# Blekke plugin

Manifests for the [Blekke](https://blekke.perandre.no/about) connector, for
Claude and for ChatGPT/Codex. The server itself is hosted at
`https://blekke.perandre.no/mcp` and is part of
[`perandre/blekke`](https://github.com/perandre/blekke).

| File | Read by |
| --- | --- |
| `.claude-plugin/plugin.json`, `.mcp.json` | Claude |
| `plugin.json` | ChatGPT / Codex (agent-plugins.org); `mcp.json` is generated when packaging |

Both point at the same MCP endpoint, which authenticates with OAuth 2.1
(PKCE `S256`, dynamic client registration, scope `blekke:charts`). You need an
authorized Blekke editor account.

## Install

**Claude** — add the remote connector `https://blekke.perandre.no/mcp` in Settings → Connectors, or install from the plugin directory.

**Claude Code**
```
/plugin marketplace add perandre/blekke-plugin
/plugin install blekke@blekke-plugin
```

## Tools

List and search chord charts, read charts with optional live transpose preview,
validate `.blekke` syntax without saving, create and edit charts, transpose
charts (preview or save permanently with smart flat/sharp and slash-bass
spelling), and create, inspect, update, or delete gig playlists (setlists) with
per-song concert key overrides and performance notes.

## Packaging and submission

`scripts/package-plugin.mjs` and `docs/plugin/submission.md` in
[`perandre/blekke`](https://github.com/perandre/blekke) build the ChatGPT upload
ZIP and document the review workflow. Point the script at a checkout of this
repository.
