# BiteFoundry

**Your Workplace & AI Agents, in the Terminal.**  
[bitefoundry.dev](https://bitefoundry.dev) · [StackBite](https://bitefoundry.dev/stackbite) · [npm (@bitefoundry)](https://www.npmjs.com/org/bitefoundry) · [hello@bitefoundry.dev](mailto:hello@bitefoundry.dev)

BiteFoundry builds lightweight terminal clients, Model Context Protocol (MCP) servers, and multi-agent workspace software for engineering teams: **StackBite** (multi-agent terminal workspace for persistent Rooms, Seats, and remote Linux capsules) paired with **seven standalone Rust CLI / TUI / HTTP / MCP apps** (~17.7–27.1 MiB each, ~160 MiB combined, 155+ MCP tools, local SQLite FTS5 offline search).

---

## Control Plane · [StackBite v0.8.0](https://github.com/BiteFoundry/stackbite)

Coordinate Claude Code, Codex, Cursor, OpenCode, AGY, and Grok across persistent Rooms, split panes, bounded Files previews, and verified Linux SSH runtime capsules.

```sh
npm install --global stackbite@latest && stackbite setup
```

![StackBite v0.8.0 TUI Demo](https://raw.githubusercontent.com/BiteFoundry/stackbite/main/assets/demo.gif)

---

## Seven Standalone Rust Workplace Apps (TUI · --json CLI · Local HTTP · MCP)

```sh
npm i -g @bitefoundry/teams @bitefoundry/outlook @bitefoundry/onenote @bitefoundry/sharepoint @bitefoundry/atlassian @bitefoundry/notion @bitefoundry/obsidian
```

| App | Package | MCP Tools | Preview |
| :--- | :--- | :---: | :--- |
| **[Teams](https://github.com/BiteFoundry/teams)** | @bitefoundry/teams | 16 (Glama Grade A) | <img src="https://raw.githubusercontent.com/BiteFoundry/teams/master/assets/demo.gif" width="320" alt="Teams TUI Demo" /> |
| **[Outlook](https://github.com/BiteFoundry/outlook)** | @bitefoundry/outlook | 24 | <img src="https://raw.githubusercontent.com/BiteFoundry/outlook/master/assets/demo.gif" width="320" alt="Outlook TUI Demo" /> |
| **[OneNote](https://github.com/BiteFoundry/onenote)** | @bitefoundry/onenote | 18 (20 on Win) | <img src="https://raw.githubusercontent.com/BiteFoundry/onenote/master/assets/demo.gif" width="320" alt="OneNote TUI Demo" /> |
| **[SharePoint & OneDrive](https://github.com/BiteFoundry/sharepoint)** | @bitefoundry/sharepoint | 20 | <img src="https://raw.githubusercontent.com/BiteFoundry/sharepoint/master/assets/demo.gif" width="320" alt="SharePoint TUI Demo" /> |
| **[Jira & Confluence](https://github.com/BiteFoundry/atlassian)** | @bitefoundry/atlassian | 37 (15 --read-only) | <img src="https://raw.githubusercontent.com/BiteFoundry/atlassian/master/assets/demo.gif" width="320" alt="Atlassian TUI Demo" /> |
| **[Notion](https://github.com/BiteFoundry/notion)** | @bitefoundry/notion | 20 | <img src="https://raw.githubusercontent.com/BiteFoundry/notion/master/assets/demo.gif" width="320" alt="Notion TUI Demo" /> |
| **[Obsidian](https://github.com/BiteFoundry/obsidian)** | @bitefoundry/obsidian | 20 | <img src="https://raw.githubusercontent.com/BiteFoundry/obsidian/master/assets/demo.gif" width="320" alt="Obsidian TUI Demo" /> |

---

*© 2026 BiteFoundry · Suwon, South Korea · [About](https://bitefoundry.dev/about) · [Privacy](https://bitefoundry.dev/privacy) · [Terms](https://bitefoundry.dev/terms) · [hello@bitefoundry.dev](mailto:hello@bitefoundry.dev)*