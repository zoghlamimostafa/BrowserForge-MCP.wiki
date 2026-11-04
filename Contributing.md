# Contributing

You do not need to touch the core to add something useful.

| You want to... | Do this |
|---|---|
| Share a way of working | Write a **skill** (a folder with a `SKILL.md`): [[Skills]] |
| Add tools or an integration | Write a **plugin**: [[Plugins]] |
| Add an export format for flows | An **exporter**: [docs/FLOWS.md](https://github.com/zoghlamimostafa/BrowserForge-MCP/blob/main/docs/FLOWS.md) |
| Fix a bug or improve the core | A pull request |
| Pick something to work on | The [roadmap issues](https://github.com/zoghlamimostafa/BrowserForge-MCP/issues?q=is%3Aissue+label%3Aroadmap) and [good first issues](https://github.com/zoghlamimostafa/BrowserForge-MCP/labels/good%20first%20issue) |

## Developing

```bash
npm install
npm run build && npm run typecheck && npm run lint && npm test
npm run test:e2e        # real Firefox and Chromium
```

Tests need Node 22 or newer. Read [CONTRIBUTING.md](https://github.com/zoghlamimostafa/BrowserForge-MCP/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/zoghlamimostafa/BrowserForge-MCP/blob/main/CODE_OF_CONDUCT.md) first. Architecture: [docs/ARCHITECTURE.md](https://github.com/zoghlamimostafa/BrowserForge-MCP/blob/main/docs/ARCHITECTURE.md).
