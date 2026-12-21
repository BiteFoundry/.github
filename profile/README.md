# BiteFoundry

**Your Workplace & AI Agents, in the Terminal.**  
[bitefoundry.dev](https://bitefoundry.dev) · [StackBite](https://bitefoundry.dev/stackbite) · [Homebrew Tap](https://github.com/BiteFoundry/homebrew-tap) · [npm (@bitefoundry)](https://www.npmjs.com/org/bitefoundry) · [hello@bitefoundry.dev](mailto:hello@bitefoundry.dev)

BiteFoundry builds standalone native Rust terminal clients, Model Context Protocol (MCP) servers, and multi-agent workspace software for engineering teams: **StackBite** (multi-agent terminal workspace for persistent Rooms, per-Seat multi-tab file viewers, detached PTY shim handoff, and remote Linux capsules) paired with **fourteen standalone Rust CLI / TUI / HTTP / MCP apps** (`5.4–18.4 MiB` each, **`175.69 MiB` combined** on Windows x64; **all 14 live MCP servers simultaneously in `38.26 MiB` total Private RAM**; **`7.2–34.2 ms`** MCP handshake; **`0.00%` idle CPU**; **396 cross-platform / 398 Windows MCP tools** across stdio and Streamable HTTP `POST /mcp`; **`987,613` lines of pure Rust** and **`6,912` automated Rust tests** across 14 apps, [`bitefoundry-kit`](https://github.com/BiteFoundry/bitefoundry-kit), and [`bitefoundry-ooxml`](https://github.com/BiteFoundry/bitefoundry-ooxml); **13/13 active** on the Official MCP Registry and **10/13 Glama Grade A**).

---

## Measured Runtime & Memory Footprint

> Directly measured on shipped Windows x64 native release binaries (AMD Ryzen 9 9950X, 61.4 GiB RAM) and hosted Ubuntu CI (`#48866808115` / `#48834377792`). Every claim is reproducible locally.

| Dimension | Typical Electron + Node MCP Stack | BiteFoundry Native Rust Suite (14 Apps) |
| :--- | :--- | :--- |
| **Disk footprint (14 apps)** | Multiple GBs (Electron + Chromium + Node + LibreOffice) | **`175.69 MiB` total** (`5.40–18.37 MiB` each; `~77 MiB` total macOS ARM64 download) |
| **All 14 live MCP servers RAM** | ~800 MiB – 1.8 GiB+ (14 separate Node/Python VMs) | **`38.26 MiB` total Private RAM** (`1.68–5.29 MiB` each; `199.03 MiB` combined WS) |
| **CLI & MCP startup latency** | 400 – 2,000+ ms (`npx` / V8 cold start) | **`7.9–18.8 ms`** CLI · **`7.2–34.2 ms`** full MCP `initialize` + `tools/list` |
| **Steady-state idle CPU** | Polling timers / GC / renderer ticks | **`0.00%`** across all 14 apps (OS-blocking `EventReader`, `next_ui_deadline() == None`) |
| **Incremental TUI render cache** | Full-frame DOM/line rebuilds | Teams **`1/500`** edit / **`0/500`** hover & scroll (`FxHashMap` LRU + `O(log S)` `prefix_sums` + `Copy` layout) |
| **DOCX → PDF vs LibreOffice** | `938–1,083 ms` headless LibreOffice (Ubuntu CI) | **`10–27 ms`** pure-Rust (**35×–108× faster**, `0` OpenXML SDK 3.5.1 errors, zero bundled fonts) |
| **16,000-note Markdown vault** | Heavy Electron renderer / plugin index | **`1.01 ms`** HTTP search · **`6.16 ms`** MCP `create_note` · **`4.82 ms`** `list_notes` (`obsidian`) |
| **Security & supply chain** | Browser cookies / cloud relays / telemetry | **OS keychain only**, zero cloud relay, zero telemetry, `cargo auditable` SBOM + SLSA Provenance |

---

## Control Plane · [StackBite v0.10.0](https://github.com/BiteFoundry/stackbite) · [Release](https://github.com/Shinick-Han/stackbite/releases/tag/v0.10.0)

Coordinate Claude Code, Codex, Cursor, OpenCode, AGY, and Grok across persistent Rooms, per-Seat multi-tab file viewers, split panes, detached PTY shim handoff, and verified Linux SSH runtime capsules.

```sh
npm install --global stackbite@latest && stackbite setup
```

![StackBite TUI Demo](https://bitefoundry.dev/assets/demos/stackbite.gif?v=20261221-2)

---

## Fourteen Standalone Rust Workplace Apps (TUI · --json CLI · HTTP + POST /mcp · stdio MCP)

```sh
# npm (Windows, macOS, Linux)
npm i -g @bitefoundry/teams @bitefoundry/outlook @bitefoundry/onenote @bitefoundry/sharepoint @bitefoundry/atlassian @bitefoundry/notion @bitefoundry/obsidian @bitefoundry/gdocs @bitefoundry/linear @bitefoundry/workstack @bitefoundry/xlsx @bitefoundry/docx @bitefoundry/pptx @bitefoundry/preview

# Homebrew (macOS & Linux)
brew install bitefoundry/tap/teams bitefoundry/tap/outlook bitefoundry/tap/onenote bitefoundry/tap/sharepoint bitefoundry/tap/atlassian bitefoundry/tap/notion bitefoundry/tap/obsidian bitefoundry/tap/gdocs bitefoundry/tap/linear bitefoundry/tap/workstack bitefoundry/tap/xlsx bitefoundry/tap/docx bitefoundry/tap/pptx bitefoundry/tap/preview

# Zero-Node Installers (SHA-256 verified)
curl -fsSL https://bitefoundry.dev/i | sh -s all
# Windows PowerShell: & ([scriptblock]::Create((irm https://bitefoundry.dev/w))) all
```

| App | Package | Latest | Binary / MCP RAM | MCP Tools (stdio & HTTP `/mcp`) | Preview |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **[Teams](https://github.com/BiteFoundry/teams)** | `@bitefoundry/teams` | `v0.14.2` | `12.7 MiB` / `2.3 MiB` | 16 · Glama **A** · `12.6 ms` MCP | <img src="https://bitefoundry.dev/assets/demos/teams.gif?v=20261221-4" width="320" alt="Teams TUI Demo" /> |
| **[Outlook](https://github.com/BiteFoundry/outlook)** | `@bitefoundry/outlook` | `v0.9.2` | `12.8 MiB` / `2.6 MiB` | 26 · Glama **A** · `11.6 ms` MCP | <img src="https://bitefoundry.dev/assets/demos/outlook.gif?v=20261221-4" width="320" alt="Outlook TUI Demo" /> |
| **[OneNote](https://github.com/BiteFoundry/onenote)** | `@bitefoundry/onenote` | `v0.8.2` | `11.7 MiB` / `2.3 MiB` | 18 (20 Win) · Glama **A** · `10.5 ms` | <img src="https://bitefoundry.dev/assets/demos/onenote.gif?v=20261221-4" width="320" alt="OneNote TUI Demo" /> |
| **[SharePoint & OneDrive](https://github.com/BiteFoundry/sharepoint)** | `@bitefoundry/sharepoint` | `v0.8.2` | `11.5 MiB` / `2.3 MiB` | 20 · Glama **A** · `11.0 ms` MCP | <img src="https://bitefoundry.dev/assets/demos/sharepoint.gif?v=20261221-4" width="320" alt="SharePoint TUI Demo" /> |
| **[Jira & Confluence](https://github.com/BiteFoundry/atlassian)** | `@bitefoundry/atlassian` | `v0.12.2` | `14.0 MiB` / `2.8 MiB` | 37 (`15` RO) · Glama **A** · `12.0 ms` | <img src="https://bitefoundry.dev/assets/demos/atlassian.gif?v=20261221-4" width="320" alt="Atlassian TUI Demo" /> |
| **[Notion](https://github.com/BiteFoundry/notion)** | `@bitefoundry/notion` | `v0.8.2` | `11.9 MiB` / `2.1 MiB` | 22 · Glama **A** · `10.4 ms` MCP | <img src="https://bitefoundry.dev/assets/demos/notion.gif?v=20261221-4" width="320" alt="Notion TUI Demo" /> |
| **[Obsidian](https://github.com/BiteFoundry/obsidian)** | `@bitefoundry/obsidian` | `v0.9.2` | `11.1 MiB` / `2.7 MiB` | 21 · Glama **A** · `1.01 ms` @ 16k | <img src="https://bitefoundry.dev/assets/demos/obsidian.gif?v=20261221-4" width="320" alt="Obsidian TUI Demo" /> |
| **[Google Docs](https://github.com/BiteFoundry/google)** | `@bitefoundry/gdocs` | `v0.4.2` | `5.4 MiB` / `2.0 MiB` | 11 · Glama **A** · `9.1 ms` · `0` `unsafe` | <img src="https://bitefoundry.dev/assets/demos/gdocs.gif?v=20261221-4" width="320" alt="Google Docs TUI Demo" /> |
| **[Linear](https://github.com/BiteFoundry/linear)** | `@bitefoundry/linear` | `v0.6.4` | `12.3 MiB` / `2.4 MiB` | 61 (`31` RO) · 16 live WS · `11.6 ms` | <img src="https://bitefoundry.dev/assets/demos/linear.gif?v=20261221-4" width="320" alt="Linear TUI Demo" /> |
| **[WorkStack](https://github.com/BiteFoundry/workstack)** | `@bitefoundry/workstack` | `v0.4.2` | `6.2 MiB` / `2.6 MiB` | 21 (`9` RO) · 100% local SQLite | <img src="https://bitefoundry.dev/assets/demos/workstack.gif?v=20261221-4" width="320" alt="WorkStack TUI Demo" /> |
| **[Spreadsheets (.xlsx)](https://github.com/BiteFoundry/xlsx)** | `@bitefoundry/xlsx` | `v0.5.2` | `17.2 MiB` / `3.6 MiB` | 43 (`14` RO) · IronCalc · `9,457` tok | <img src="https://bitefoundry.dev/assets/demos/xlsx.gif?v=20261221-2" width="320" alt="XLSX TUI Demo" /> |
| **[Documents (.docx)](https://github.com/BiteFoundry/docx)** | `@bitefoundry/docx` | `v0.18.2` | `17.8 MiB` / `5.3 MiB` | 58 (`19` RO) · Glama **A** · `19,785` tok · `10–27 ms` PDF | <img src="https://bitefoundry.dev/assets/demos/docx.gif?v=20261221-2" width="320" alt="DOCX HiDPI Pixel Studio Demo" /> |
| **[Presentations (.pptx)](https://github.com/BiteFoundry/pptx)** | `@bitefoundry/pptx` | `v0.6.3` | `18.4 MiB` / `3.5 MiB` | 37 (`13` RO) · `10.7 ms` · `9,983` tok | <img src="https://bitefoundry.dev/assets/demos/pptx.gif?v=20261221-2" width="320" alt="PPTX HiDPI Slide Studio Demo" /> |
| **[Preview](https://github.com/BiteFoundry/preview)** | `@bitefoundry/preview` | `v0.3.1` | `13.0 MiB` / `1.7 MiB` | 5 (RO stdio) · Glama **A** · `7.2 ms` | <img src="https://bitefoundry.dev/assets/demos/preview.gif?v=20261221-2" width="320" alt="Preview TUI Demo" /> |

---

*© 2026 BiteFoundry · Suwon, South Korea · [About](https://bitefoundry.dev/about) · [Privacy](https://bitefoundry.dev/privacy) · [Terms](https://bitefoundry.dev/terms) · [hello@bitefoundry.dev](mailto:hello@bitefoundry.dev)*
