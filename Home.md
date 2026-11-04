<a href="https://chromewebstore.google.com/detail/browserforge/ihbkpcclcolaeppmfgmndmemjljmiaec"><img alt="Add BrowserForge to Chrome" src="https://img.shields.io/chrome-web-store/v/ihbkpcclcolaeppmfgmndmemjljmiaec?logo=googlechrome&logoColor=white&label=Add%20to%20Chrome&style=for-the-badge&color=4285F4" height="48"></a>&nbsp;<a href="https://addons.mozilla.org/en-US/firefox/addon/browserforge/"><img alt="Add BrowserForge to Firefox" src="https://img.shields.io/amo/v/browserforge?logo=firefoxbrowser&logoColor=white&label=Add%20to%20Firefox&style=for-the-badge&color=FF7139" height="48"></a>

# BrowserForge MCP

**Give your AI agent a real browser, and turn the traffic it sees into API docs and clients.**

BrowserForge is a Chrome and Firefox extension plus a small local program. Your AI agent (Claude Code, OpenAI Codex, any MCP client) works **in your own browser, with your own logins**, and **you approve** anything consequential (submit, send, pay, passwords, uploads) with a click the agent cannot answer. Everything runs on `127.0.0.1`: there is no BrowserForge server, account or telemetry.

## Start here

| I want to... | Go to |
|---|---|
| Install it | [[Install]] · Windows: [[Windows-Setup]] |
| Connect Claude Code or Codex | [[Connect-an-Agent]] |
| See what is installed and what it is doing | [[Dashboard]] |
| Know what the agent can do | [[Tools-Reference]] |
| Record a task and replay or export it | [[Flows]] |
| Add my own tools or share a way of working | [[Plugins]] · [[Skills]] |
| Use a local model for routine steps | [[Local-Models]] |
| Understand the safety model | [[Security-and-Approvals]] |
| Fix a problem | [[Troubleshooting]] · [[FAQ]] |
| See where the project is going | [[Vision-and-Roadmap]] |
| Help | [[Contributing]] |

## The idea in four lines

1. **Real browser, real session.** A WebExtension, not a headless copy.
2. **Local first.** The extension talks only to a program on your computer.
3. **Human in the loop, inside the browser.** The agent cannot answer the approval popup, and a red STOP halts everything.
4. **What it learns is reusable.** Every task becomes a flow; flows become scripts and skills; captured traffic becomes an OpenAPI spec and API clients.

The canonical documentation lives in the repository's [docs folder](https://github.com/zoghlamimostafa/BrowserForge-MCP/tree/main/docs); these wiki pages are the friendly entry points and link to it.
