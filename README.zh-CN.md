<div align="center">

<img src="img/logo.gif" alt="Reina" width="180" />

# Reina

### 本地桌面与命令行 AI 智能体 —— 多智能体并行协作、插件与 MCP / Skills、自带模型

[English](./README.md) · **中文**

[![Release](https://img.shields.io/github/v/release/Reina-Agent/Reina?color=blue)](https://github.com/Reina-Agent/Reina/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Reina-Agent/Reina/total?color=brightgreen)](https://github.com/Reina-Agent/Reina/releases)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20CLI-lightgrey.svg)](#下载与安装)
![GitHub stars](https://img.shields.io/github/stars/Reina-Agent/Reina?style=social)

[官网](https://reina-agent.github.io/) · [核心能力](#核心能力) · [下载安装](#下载与安装) · [命令行](#命令行) · [源码课](#看懂它怎么写的) · [反馈与建议](#反馈与建议)

</div>

---

**Reina** 是一个完全运行在本机的桌面与命令行 AI 智能体。它围绕本地工作区保持持久化对话，遇到可拆分任务时能拉起多个并行子智能体协作，也支持带预算与验收的长程自主执行。自带模型与 API Key（仅存在本机 `~/.reina/`），不经由厂商后台，没有产品级 HTTP 服务。

## 核心能力

- **工作区级会话与侧边对话（`/btw`）** —— 围绕本地项目组织持久化会话，内置 SQLite 索引与跨会话检索，长对话经上下文压缩也不会遗忘最初目标。随时打开 **Side Chat** 作为只读伴随分支，实时感知主对话进展——查资料、看代码、问细节，或直接向运行中的主对话转达指令，不打断当前执行。
- **多智能体并行团队与天才模式** —— 开启**团队模式（`/team`）**后，可并发派发多个 worker 子智能体协作，支持 git worktree 隔离、共享项目笔记、机器可验的 `doneWhen` 验收条件，以及运行中实时纠偏与热切模型，在 Agent Team 面板与顶栏小队视图中一目了然。开启**天才模式（`/genius`）**用于深度研究、多假说排查与复杂架构取舍。
- **自主目标、定时自动化与后台守护进程** —— 使用 `/goal` 设定 token、轮次与时长预算，由宿主管理多轮续跑与完成校验。支持在桌面端配置定时 **Automations**，或通过 `reina daemon` 在本地私有 Unix Socket 上提供 7×24 无头运行能力。
- **插件、MCP、Skills 与 Hooks** —— 统一插件机制同时支持原生 `.reina-plugin/` 包及 Claude Code、Codex 插件格式，内置 [`Reina-Agent/plugins`](https://github.com/Reina-Agent/plugins) 目录、Claude Marketplace 以及自定义 GitHub / 本地目录来源。统一管理 stdio / 远程 MCP 服务器、Skills 与跨平台生命周期钩子，所有会执行命令的内容在安装与变更前均需逐条预览确认。
- **自带模型与密钥** —— 支持 OpenAI（`openai-responses` / `openai-chat`）、Anthropic（`anthropic-messages`）及任意 OpenAI 兼容端点（DeepSeek、Kimi、本地 vLLM 等），可按会话或按 worker 切换模型与推理强度。API Key 仅保存在本机 `~/.reina/`，绝不进入渲染层。
- **可控、透明的桌面工作区** —— 提供 `plan` / `default` / `accept-edits` / `bypass` 权限模式、交互式审批提示、项目信任门控与明确的暂停/继续控制。多窗口分区承载聊天、设置与工作区面板，集成 Git diff、文件树、内置终端（支持 Kitty / iTerm2 / Sixel 内联图片）、项目笔记与上下文检视器。
- **桌面端、命令行与编辑器共用一套引擎** —— 桌面应用与独立 `reina` 命令行共用 `~/.reina/` 里的配置、模型、会话与插件；覆盖交互式 TUI、适合脚本与自动化的 `-p` / JSON / RPC 模式、面向 Zed 等编辑器的 `reina acp`，以及面向基准评测与 RL 轨迹采集的 `--stateless` / `--trace-llm` 模式。

## 下载与安装

### 桌面应用

前往 [Releases](https://github.com/Reina-Agent/Reina/releases) 下载 macOS 安装包：

- **macOS（Apple 芯片，macOS 13+）** —— 提供 DMG 与 ZIP，支持应用内增量自动更新。

将 `Reina.app` 拖入「应用程序」后启动。由于安装包目前仅做 ad-hoc 签名、未经 Apple 公证，首次打开如提示「已损坏，无法打开」「无法验证开发者」或错误 `-47`，在终端执行一次以下命令清除隔离属性即可：

```bash
xattr -dr com.apple.quarantine /Applications/Reina.app
```

首次使用：选择本地工作区 → 在**设置**中填入你的模型与 API Key → 输入任务即可开始。

> [!NOTE]
> 桌面端预编译包仅支持 Apple Silicon（`arm64`）；Windows 桌面版与命令行已于 `v0.0.35` 后停止发布。

### 命令行

独立版 `reina` 命令与桌面应用分开安装、分开更新——单个自包含可执行文件，支持 **macOS** 与 **Linux**，无需预先安装 Node.js 或桌面版：

```bash
curl -fsSL https://github.com/Reina-Agent/Reina/releases/latest/download/install.sh | sh
```

也可在桌面版的 **设置 → 通用 → 命令行** 中一键安装。命令行与桌面端共用 `~/.reina/` 里的设置、模型、会话与插件。

```bash
reina                     # 进入终端交互界面
reina -p "解释这个项目"    # 一次性无头模式（支持 --mode json|result|rpc）
reina acp                 # 通过 stdio 提供 ACP 协议（供 Zed 等编辑器调用）
reina plugin catalog      # 浏览并安装插件
reina daemon start        # 启动本地后台守护进程
reina update              # 自更新独立版命令行
```

完整参数、worker 选项及评测/轨迹采集开关可运行 `reina --help` 或 `reina plugin help` 查看。

## 看懂它怎么写的

想知道这样一个 coding agent 内部到底如何实现？Reina 的核心机制——agent 循环、上下文压缩、提示词缓存工程、子代理看门狗、权限审批与 Provider 兼容层——都在 **[learn-agent](https://github.com/7-e1even/learn-agent)** 中拆解为 15 篇可运行的零依赖课程，每篇均从 Reina 的真实实现简化移植而来。

<details>
<summary>架构一览</summary>

```text
桌面端 (React + Tailwind v4：聊天 / 工作区 / 设置窗口)
  └─ 预加载桥 (preload) → 主进程 IPC (JSON-line stdio)
命令行 (`reina` TUI / -p / RPC / ACP / Daemon)
  └─ 进程内 ReinaClient / 本地私有 Unix Socket
        │
        ▼
  AgentHost → AgentEngine → 模型 Provider 与本地工具 / MCP / 插件
```

完整运行在本机，无产品级 HTTP 服务，无云端后台。

</details>

## 反馈与建议

本仓库用于发布 Reina 桌面安装包与命令行二进制文件。欢迎在 [Issues](https://github.com/Reina-Agent/Reina/issues) 中提交 Bug 反馈与功能建议。

## 安全

发现安全问题请通过 [GitHub Security Advisories](https://github.com/Reina-Agent/Reina/security/advisories/new) 私下反馈，**不要**直接开公开 Issue。

## 许可证

本项目采用 [AGPL-3.0](./LICENSE)。

你可以自由使用、修改、分发，但**任何修改版本——包括通过网络对外提供的服务——都必须以 AGPL-3.0 开放其完整源码**。如需在闭源 / 商业产品中使用，请联系作者获取商业授权。

---

<div align="center">
<sub>如果 Reina 对你有用，点个 ⭐ Star 支持一下 —— 这是对独立开发者最大的鼓励。</sub>
<br/>
<sub>Copyright © 2026 7-e1even</sub>
</div>
