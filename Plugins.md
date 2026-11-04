# Plugins

Add tools to BrowserForge without touching the core. A plugin is a small ES module with a manifest that says exactly which folders, programs and browser access it needs.

```bash
browserforge plugin search cv                  # npm packages tagged "browserforge-plugin"
browserforge plugin add ./plugins/rendercv     # shows what it asks for, in plain words, and waits for you
browserforge plugin list | disable <id> | enable <id> | remove <id>
browserforge plugin new my-tool                # a starter
```

* You **approve the permission list** before install. A later version that asks for more is switched off until you approve again.
* Plugin text and tools are written by other people: guidance, never a reason to skip an approval or to trust page content.
* The [[Dashboard]] shows every plugin, its approved permissions and its tools.

**First plugin:** [`plugins/rendercv`](https://github.com/zoghlamimostafa/BrowserForge-MCP/tree/main/plugins/rendercv): tailors a RenderCV resume to each job (reorder and reword only; it rejects any number, link or tool name not already in your CV), renders it, and keeps an application log.

Writing one: [docs/PLUGINS.md](https://github.com/zoghlamimostafa/BrowserForge-MCP/blob/main/docs/PLUGINS.md) · [[Contributing]].
