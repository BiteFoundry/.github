# BiteFoundry

**Your Workplace & AI Agents, in the Terminal.**  
[bitefoundry.dev](https://bitefoundry.dev) · [StackBite](https://bitefoundry.dev/stackbite) · [Homebrew Tap](https://github.com/BiteFoundry/homebrew-tap) · [npm (@bitefoundry)](https://www.npmjs.com/org/bitefoundry) · [hello@bitefoundry.dev](mailto:hello@bitefoundry.dev)

BiteFoundry builds lightweight terminal clients, Model Context Protocol (MCP) servers, and multi-agent workspace software for engineering teams: **StackBite** (multi-agent terminal workspace for persistent Rooms, per-Seat multi-tab file viewers, detached PTY shim handoff, and remote Linux capsules) paired with **fourteen standalone Rust CLI / TUI / HTTP / MCP apps** (`5.4–17.8 MiB` each, `~173 MiB` combined on Windows x64, **396 MCP tools** — 398 on Windows — across stdio and stateless Streamable HTTP `POST /mcp`, **4,928 passing Rust tests**, local SQLite WAL + FTS5 offline search, and borderless Modern TUI v2 + HiDPI pixel-rendered office studios & live CDP HTML preview powered by [`bitefoundry-kit`](https://github.com/BiteFoundry/bitefoundry-kit) and [`bitefoundry-ooxml`](https://github.com/BiteFoundry/bitefoundry-ooxml)).

---

## Control Plane · [StackBite v0.10.0](https://github.com/BiteFoundry/stackbite) · [Release](https://github.com/Shinick-Han/stackbite/releases/tag/v0.10.0)

Coordinate Claude Code, Codex, Cursor, OpenCode, AGY, and Grok across persistent Rooms, per-Seat multi-tab file viewers, split panes, detached PTY shim handoff, and verified Linux SSH runtime capsules.

```sh
npm install --global stackbite@latest && stackbite setup
```

![StackBite TUI Demo](https://raw.githubusercontent.com/BiteFoundry/stackbite/main/assets/demo.gif)

---

## Fourteen Standalone Rust Workplace Apps (TUI · --json CLI · HTTP + POST /mcp · stdio MCP)

```sh
# npm (Windows, macOS, Linux)
npm i -g @bitefoundry/teams @bitefoundry/outlook @bitefoundry/onenote @bitefoundry/sharepoint @bitefoundry/atlassian @bitefoundry/notion @bitefoundry/obsidian @bitefoundry/gdocs @bitefoundry/linear @bitefoundry/workstack @bitefoundry/xlsx @bitefoundry/docx @bitefoundry/pptx @bitefoundry/preview

# Homebrew (macOS & Linux)
brew install bitefoundry/tap/teams bitefoundry/tap/outlook bitefoundry/tap/onenote bitefoundry/tap/sharepoint bitefoundry/tap/atlassian bitefoundry/tap/notion bitefoundry/tap/obsidian bitefoundry/tap/gdocs bitefoundry/tap/linear bitefoundry/tap/workstack bitefoundry/tap/xlsx bitefoundry/tap/docx bitefoundry/tap/pptx

# Zero-Node Installers (SHA-256 verified)
curl -fsSL https://bitefoundry.dev/i | sh -s all
# Windows PowerShell: & ([scriptblock]::Create((irm https://bitefoundry.dev/w))) all
```

| App | Package | Latest | MCP Tools (stdio & HTTP `/mcp`) | Preview |
| :--- | :--- | :---: | :---: | :--- |
| **[Teams](https://github.com/BiteFoundry/teams)** | `@bitefoundry/teams` | `v0.14.2` | 16 (Glama Grade A) | <img src="https://raw.githubusercontent.com/BiteFoundry/teams/master/assets/demo.gif" width="320" alt="Teams TUI Demo" /> |
| **[Outlook](https://github.com/BiteFoundry/outlook)** | `@bitefoundry/outlook` | `v0.9.1` | 26 | <img src="https://raw.githubusercontent.com/BiteFoundry/outlook/master/assets/demo.gif" width="320" alt="Outlook TUI Demo" /> |
| **[OneNote](https://github.com/BiteFoundry/onenote)** | `@bitefoundry/onenote` | `v0.8.2` | 18 (20 on Win) | <img src="https://raw.githubusercontent.com/BiteFoundry/onenote/master/assets/demo.gif" width="320" alt="OneNote TUI Demo" /> |
| **[SharePoint & OneDrive](https://github.com/BiteFoundry/sharepoint)** | `@bitefoundry/sharepoint` | `v0.8.2` | 20 | <img src="https://raw.githubusercontent.com/BiteFoundry/sharepoint/master/assets/demo.gif" width="320" alt="SharePoint TUI Demo" /> |
| **[Jira & Confluence](https://github.com/BiteFoundry/atlassian)** | `@bitefoundry/atlassian` | `v0.12.2` | 37 (15 `--read-only`) | <img src="https://raw.githubusercontent.com/BiteFoundry/atlassian/master/assets/demo.gif" width="320" alt="Atlassian TUI Demo" /> |
| **[Notion](https://github.com/BiteFoundry/notion)** | `@bitefoundry/notion` | `v0.8.2` | 22 | <img src="https://raw.githubusercontent.com/BiteFoundry/notion/master/assets/demo.gif" width="320" alt="Notion TUI Demo" /> |
| **[Obsidian](https://github.com/BiteFoundry/obsidian)** | `@bitefoundry/obsidian` | `v0.9.1` | 21 (`1.01 ms` search @ 16k) | <img src="https://raw.githubusercontent.com/BiteFoundry/obsidian/master/assets/demo.gif" width="320" alt="Obsidian TUI Demo" /> |
| **[Google Docs](https://github.com/BiteFoundry/google)** | `@bitefoundry/gdocs` | `v0.4.2` | 11 (zero-login URLs) | <img src="https://bitefoundry.dev/assets/demos/gdocs.gif" width="320" alt="Google Docs TUI Demo" /> |
| **[Linear](https://github.com/BiteFoundry/linear)** | `@bitefoundry/linear` | `v0.6.3` | 61 (31 `--read-only`) | <img src="https://bitefoundry.dev/assets/demos/linear.gif" width="320" alt="Linear TUI Demo" /> |
| **[WorkStack](https://github.com/BiteFoundry/workstack)** | `@bitefoundry/workstack` | `v0.4.2` | 21 (9 `--read-only`) | <img src="https://bitefoundry.dev/assets/demos/workstack.gif" width="320" alt="WorkStack TUI Demo" /> |
| **[Spreadsheets (.xlsx)](https://github.com/BiteFoundry/xlsx)** | `@bitefoundry/xlsx` | `v0.5.0` | 43 (IronCalc + 2D charts) | <img src="https://bitefoundry.dev/assets/demos/xlsx.gif" width="320" alt="XLSX TUI Demo" /> |
| **[Documents (.docx)](https://github.com/BiteFoundry/docx)** | `@bitefoundry/docx` | `v0.18.0` | 58 (HiDPI Pixel Studio) | <img src="https://bitefoundry.dev/assets/demos/docx.gif?v=20261213-2" width="320" alt="DOCX HiDPI Pixel Studio Demo" /> |
| **[Presentations (.pptx)](https://github.com/BiteFoundry/pptx)** | `@bitefoundry/pptx` | `v0.6.1` | 37 (HiDPI Slide Studio) | <img src="https://bitefoundry.dev/assets/demos/pptx.gif" width="320" alt="PPTX HiDPI Slide Studio Demo" /> |
| **[Preview](https://github.com/BiteFoundry/preview)** | `@bitefoundry/preview` | `v0.3.1` | 5 (read-only stdio MCP) | <img src="https://bitefoundry.dev/assets/demos/preview.gif" width="320" alt="Preview TUI Demo" /> |

---

*© 2026 BiteFoundry · Suwon, South Korea · [About](https://bitefoundry.dev/about) · [Privacy](https://bitefoundry.dev/privacy) · [Terms](https://bitefoundry.dev/terms) · [hello@bitefoundry.dev](mailto:hello@bitefoundry.dev)*