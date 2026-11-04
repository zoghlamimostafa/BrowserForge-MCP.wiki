<a href="https://chromewebstore.google.com/detail/browserforge/ihbkpcclcolaeppmfgmndmemjljmiaec"><img alt="Add BrowserForge to Chrome" src="https://img.shields.io/chrome-web-store/v/ihbkpcclcolaeppmfgmndmemjljmiaec?logo=googlechrome&logoColor=white&label=Add%20to%20Chrome&style=for-the-badge&color=4285F4" height="48"></a>&nbsp;<a href="https://addons.mozilla.org/en-US/firefox/addon/browserforge/"><img alt="Add BrowserForge to Firefox" src="https://img.shields.io/amo/v/browserforge?logo=firefoxbrowser&logoColor=white&label=Add%20to%20Firefox&style=for-the-badge&color=FF7139" height="48"></a>

# Install

There are two parts: the **browser extension** (from the store) and the **local program** (`browserforge`) it talks to.

## 1. The extension

* **Chrome, Edge, Brave:** [Chrome Web Store](https://chromewebstore.google.com/detail/browserforge/ihbkpcclcolaeppmfgmndmemjljmiaec)
* **Firefox:** [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/browserforge/)

## 2. The local program

Needs Node.js 22 or newer (the Windows installer brings its own).

* **Windows:** use the installer, see [[Windows-Setup]].
* **Linux, macOS, or Windows without the installer:** download `browserforge-mcp-<version>.tgz` from the [latest release](https://github.com/zoghlamimostafa/BrowserForge-MCP/releases/latest) and run:

```bash
npm install -g ./browserforge-mcp-<version>.tgz
browserforge setup
```

> The package is not on the npm registry yet ([tracked here](https://github.com/zoghlamimostafa/BrowserForge-MCP/issues/3)), so install from the release file as above.

* **From source (developers):** `npm install && npm run build`, then `node apps/mcp-server/dist/cli.js serve`.

`browserforge setup` prints the next steps with **your** folders and tokens filled in.

## 3. Start and connect

1. Start the program and keep it running: `browserforge serve`
2. Click the extension's toolbar icon, enter `ws://127.0.0.1:7345/ext` and the **extension token** from `browserforge setup` (or `browserforge tokens`), press **Connect**. The dot turns green.
3. Connect your agent: [[Connect-an-Agent]]
4. Check everything: `browserforge doctor`, or open the [[Dashboard]].

Full guide with every system's details: [docs/INSTALL.md](https://github.com/zoghlamimostafa/BrowserForge-MCP/blob/main/docs/INSTALL.md).
