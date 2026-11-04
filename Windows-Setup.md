<a href="https://github.com/zoghlamimostafa/BrowserForge-MCP/releases/latest"><img alt="Download the Windows installer" src="https://img.shields.io/badge/Windows-installer%20(.exe)-0078D6?logo=windows&logoColor=white&style=for-the-badge" height="48"></a>&nbsp;<a href="https://chromewebstore.google.com/detail/browserforge/ihbkpcclcolaeppmfgmndmemjljmiaec"><img alt="Add BrowserForge to Chrome" src="https://img.shields.io/chrome-web-store/v/ihbkpcclcolaeppmfgmndmemjljmiaec?logo=googlechrome&logoColor=white&label=Add%20to%20Chrome&style=for-the-badge&color=4285F4" height="48"></a>&nbsp;<a href="https://addons.mozilla.org/en-US/firefox/addon/browserforge/"><img alt="Add BrowserForge to Firefox" src="https://img.shields.io/amo/v/browserforge?logo=firefoxbrowser&logoColor=white&label=Add%20to%20Firefox&style=for-the-badge&color=FF7139" height="48"></a>

# Windows setup

## With the installer (recommended)

> **Status:** the installer is built and tested on a real Windows machine by every run of the [Windows installer workflow](https://github.com/zoghlamimostafa/BrowserForge-MCP/actions/workflows/windows-installer.yml), and is attached to releases **from the next version on**. The current release (0.1.0) does not include it yet: until then use [[Install|the manual route]] below.

1. Download `BrowserForge-Setup-<version>.exe` from the [latest release](https://github.com/zoghlamimostafa/BrowserForge-MCP/releases/latest) once it is attached. Windows 10 or newer, 64-bit.
2. Run it. If Windows says **"Windows protected your PC"**, choose **More info**, then **Run anyway**. The installer is not code-signed yet ([tracked here](https://github.com/zoghlamimostafa/BrowserForge-MCP/issues/4)).
3. It installs for your user only (no administrator rights) into `%LOCALAPPDATA%\Programs\BrowserForge`, with its own copy of Node.js, and adds the `browserforge` command to your PATH.
4. On the last page keep **Show the setup steps** ticked: it prints your extension token and the command to connect Claude Code or Codex.
5. Install the extension from the [Chrome Web Store](https://chromewebstore.google.com/detail/browserforge/ihbkpcclcolaeppmfgmndmemjljmiaec) or [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/browserforge/), open its popup, paste the token, press **Connect**.

**Start menu:** *BrowserForge server* (keep this window open while your agent works), *BrowserForge dashboard*, *Setup steps and tokens*, store links. Tick *Start the BrowserForge server when I sign in* if you want it to start automatically.

**Your data** (settings, tokens, flows, logs) lives in `%APPDATA%\browserforge`. Uninstalling removes the program and its PATH entry and **keeps that folder**.

## Connect Claude Code from PowerShell

```powershell
claude mcp add --transport http browserforge http://127.0.0.1:7345/mcp --header "Authorization: Bearer $((Get-Content "$env:APPDATA\browserforge\mcp-token").Trim())"
```

`browserforge setup` prints this with your real paths. For Codex see [[Connect-an-Agent]].

## Without the installer

Install [Node.js 22](https://nodejs.org), then `npm install -g .\browserforge-mcp-<version>.tgz` (from the release page) and `browserforge setup`. Plugins that run programs (RenderCV) need the program's full path in their settings, for example `C:\Users\you\rendercv\.venv\Scripts\rendercv.exe`.

## Known differences on Windows

* Windows does not enforce the private-folder modes Linux uses; the folder is protected by your user profile's permissions. Do not move it to a shared drive.
* Chrome shows a "Disable developer mode extensions" notice after each restart if you load the extension unpacked; the store version does not.
* Everything was first written and run on Linux. Please [report problems](https://github.com/zoghlamimostafa/BrowserForge-MCP/issues).

Details: [docs/INSTALL.md](https://github.com/zoghlamimostafa/BrowserForge-MCP/blob/main/docs/INSTALL.md).
