<div align="center">

<img src="img/logo.gif" alt="Reina" width="180" />

# Reina

### Local desktop & CLI AI agent — parallel multi-agent teams, plugins, MCP & Skills, bring your own models

**English** · [中文](./README.zh-CN.md)

[![Release](https://img.shields.io/github/v/release/Reina-Agent/Reina?color=blue)](https://github.com/Reina-Agent/Reina/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Reina-Agent/Reina/total?color=brightgreen)](https://github.com/Reina-Agent/Reina/releases)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20CLI-lightgrey.svg)](#download--install)
![GitHub stars](https://img.shields.io/github/stars/Reina-Agent/Reina?style=social)

[Website](https://reina-agent.github.io/) · [Features](#features) · [Download](#download--install) · [CLI](#command-line) · [Internals](#learn-the-internals) · [Feedback](#feedback--issues)

</div>

---

**Reina** is a local-first AI agent for your desktop and terminal. It holds persistent, workspace-aware conversations around your local projects, scales out to parallel worker sub-agents when tasks split across modules, and runs autonomous budgeted goals — all directly on your machine. Bring your own models and API keys (stored locally in `~/.reina/`); there is no vendor cloud backend and no product HTTP server.

## Features

- **Workspace-aware sessions & Side Chat (`/btw`)** — Persistent per-workspace conversations backed by local SQLite indexing and cross-session search, with context compaction that preserves your original goal. Open **Side Chat** anytime as a read-only companion fork with live awareness of the main run — ask side questions, inspect files, or relay mid-turn instructions without interrupting active work.
- **Parallel multi-agent teams & Genius mode** — Toggle **Team mode** (`/team`) to dispatch parallel worker sub-agents with optional git worktree isolation, shared project notes, machine-verifiable `doneWhen` checks, and live steering or model hot-switching, all visible in the Agent Team board and topbar squad view. Switch on **Genius mode** (`/genius`) for deep research, multi-hypothesis debugging, and architectural tradeoffs.
- **Autonomous Goals, Automations & Daemon** — Run `/goal` with token, turn, and wall-clock budgets for host-managed multi-turn continuation and completion verification. Schedule recurring **Automations** in the desktop app, or run `reina daemon` over a private local Unix socket for 24×7 headless workflows.
- **Plugins, MCP, Skills & Hooks** — Unified plugin system supporting native `.reina-plugin/` packages as well as Claude Code and Codex formats, with the built-in [`Reina-Agent/plugins`](https://github.com/Reina-Agent/plugins) catalog, Claude Marketplace, and custom GitHub/local sources. Connect stdio or remote MCP servers, Skills, and cross-platform lifecycle Hooks — every executable command is previewed and approval-gated before running.
- **Bring your own models** — Works with OpenAI (`openai-responses` / `openai-chat`), Anthropic (`anthropic-messages`), and any OpenAI-compatible endpoint (DeepSeek, Kimi, local vLLM, etc.). Switch models and reasoning effort per session or per worker; API keys stay in `~/.reina/` and never reach the UI layer.
- **Permissioned & inspectable workspace** — Fine-grained permission modes (`plan`, `default`, `accept-edits`, `bypass`), interactive approval prompts, project-trust gates, and explicit pause/continue controls. Multi-window desktop surfaces separate chat, settings, and workspace tools — Git diff, file tree, built-in terminal (with Kitty / iTerm2 / Sixel inline images), notes, and context inspector.
- **One engine across Desktop, CLI & Editors** — The desktop app and standalone `reina` CLI share the exact same `~/.reina/` settings, models, sessions, and plugins — from interactive TUI and scriptable `-p` / JSON / RPC modes to `reina acp` for ACP-compatible editors (such as Zed) and `--stateless` / `--trace-llm` harness support for benchmarks and RL rollouts.

## Download & Install

### Desktop app

Download the macOS build from [Releases](https://github.com/Reina-Agent/Reina/releases):

- **macOS (Apple Silicon, macOS 13+)** — DMG installer, with incremental in-app auto-updates.

Drag `Reina.app` into `/Applications` and launch. Because releases are currently ad-hoc signed and not notarized with Apple, macOS Gatekeeper may block the first launch ("Reina is damaged and can't be opened", "cannot be verified", or error `-47`). Clear the quarantine attribute once in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Reina.app
```

First time: pick a local workspace → add your model and API key in **Settings** → start a task.

> [!NOTE]
> Prebuilt macOS desktop releases target Apple Silicon (`arm64`) only; Windows desktop and CLI releases were discontinued after `v0.0.35`.

### Command line

The standalone `reina` binary installs and updates independently of the desktop app — a single self-contained executable for **macOS** and **Linux**, with no Node.js or desktop app required:

```bash
curl -fsSL https://github.com/Reina-Agent/Reina/releases/latest/download/install.sh | sh
```

You can also install it from the desktop app via **Settings → General → Command line**. Both share `~/.reina/` for configuration, models, sessions, and plugins.

```bash
reina                     # interactive terminal UI
reina -p "explain this"   # one-shot headless mode (supports --mode json|result|rpc)
reina acp                 # Agent Client Protocol server over stdio (e.g. Zed)
reina plugin catalog      # browse and install plugins
reina daemon start        # run the background local daemon
reina update              # self-update the standalone binary
```

Run `reina --help` or `reina plugin help` for all flags, worker options, and eval/RL tracing switches.

## Learn the Internals

Curious how a coding agent like this works under the hood? Reina's core mechanisms — the agent loop, context compaction, prompt-cache engineering, sub-agent watchdogs, permission gates, and the provider compatibility layer — are taught in **[learn-agent](https://github.com/7-e1even/learn-agent)**: 15 runnable, zero-dependency lessons, each ported and simplified from Reina's real implementation.

<details>
<summary>Architecture at a glance</summary>

```text
Desktop UI (React + Tailwind v4: chat / workspace / settings)
  └─ preload bridge → Electron main IPC (JSON-line stdio)
CLI (`reina` TUI / -p / RPC / ACP / Daemon)
  └─ in-process ReinaClient / private Unix socket
        │
        ▼
  AgentHost → AgentEngine → Model Providers & Local Tools / MCP / Plugins
```

Everything runs locally on your machine — no product HTTP server, no cloud backend.

</details>

## Feedback & Issues

This repository distributes Reina releases (desktop installers and standalone CLI binaries). Bug reports, feature requests, and feedback are welcome in [Issues](https://github.com/Reina-Agent/Reina/issues).

## Security

Found a security issue? Please report it privately via [GitHub Security Advisories](https://github.com/Reina-Agent/Reina/security/advisories/new) — **don't** open a public issue.

## License

Reina is licensed under [AGPL-3.0](./LICENSE).

You may freely use, modify, and distribute it, but **any modified version — including a service offered over a network — must release its complete source under AGPL-3.0**. For use in closed-source / commercial products, contact the author for a commercial license.

---

<div align="center">
<sub>If Reina is useful to you, drop a ⭐ Star — it's the biggest encouragement for a solo developer.</sub>
<br/>
<sub>Copyright © 2026 7-e1even</sub>
</div>
