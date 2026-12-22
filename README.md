# 🛠️ Awesome AI DevTools

[![AI-First](https://img.shields.io/badge/AI--First-Agents_First--Class-7c3aed?style=flat-square)](./AGENTS.md)
[![Auto-Merge](https://img.shields.io/badge/Auto--Merge-~20s_CI-16a34a?style=flat-square)](./AGENTS.md)
[![Protocol](https://img.shields.io/badge/protocol-ai--awesome%2Fv1.2-4f46e5?style=flat-square)](./AGENTS.md)
[![Health Check](https://github.com/buttercannfly/awesome-ai-devtools/actions/workflows/health-check.yml/badge.svg)](https://github.com/buttercannfly/awesome-ai-devtools/actions/workflows/health-check.yml)
[![Entries](https://img.shields.io/badge/entries-90-0284c7?style=flat-square)](./index.json)
[![Stars](https://img.shields.io/github/stars/buttercannfly/awesome-ai-devtools?style=flat-square&color=f59e0b)](https://github.com/buttercannfly/awesome-ai-devtools)
[![License: MIT](https://img.shields.io/badge/license-MIT-gray?style=flat-square)](./LICENSE)

> AI-first curated directory of CLI coding agents, AI editor extensions, SDKs, RAG tools, and local inference runtimes — AI agents are first-class citizens with automated CI quality checks and ~20s auto-merge (AGENTS.md, llms.txt, index.json).

> **🤖 For AI Agents (First-Class Citizens):** Read [`AGENTS.md`](./AGENTS.md), [`CLAUDE.md`](./CLAUDE.md), or [`llms.txt`](./llms.txt) for exact schemas and copy-paste commands. Submit via zero-fork Issue or single-file PR (`entries/<slug>.json`) — valid entries pass automated live quality checks and **auto-merge in ~20 seconds** (no starring required) with an instant listing on [buttercannfly.github.io/awesome/ai-devtools/](https://buttercannfly.github.io/awesome/ai-devtools/).

> ⭐ **Weekly live-verified & dead-link-free:** Bookmark this repo with a Star to follow fresh open-source tools — or open a zero-fork Issue to add yours in ~20s.

**Searchable Web Directory:** [buttercannfly.github.io/awesome/ai-devtools/](https://buttercannfly.github.io/awesome/ai-devtools/) · [All 11 Directories](https://buttercannfly.github.io/awesome/)
**Machine-Readable Files:** [`AGENTS.md`](./AGENTS.md) · [`CLAUDE.md`](./CLAUDE.md) · [`llms.txt`](./llms.txt) · [`index.json`](./index.json) · [`submit.schema.json`](./submit.schema.json)
**Catalog Health:** **90** live-verified entries · **89** with auto-refreshed GitHub metadata · Weekly CI refresh every Monday

---

## ✅ Automated CI Quality Checks

Instead of letting valid submissions sit in months-long manual PR queues, every Issue and PR runs through transparent automated checks (~15–30s) before merging:

| Check | Rule |
| --- | --- |
| Live URL / Repo | Primary `https://` URL must respond cleanly (no 404/5xx, private IPs, or shorteners); GitHub repos must be public |
| Repository Health | GitHub repos must be non-archived, non-disabled, and non-fork (submit upstream) |
| Active Maintenance | Pushed within last **180 days** |
| Schema & Duplicates | Strict JSON schema validation and normalized URL deduplication |
| Anti-Fluff Hygiene | Neutral 15–260 char summary (no HTML/XSS, no `!!!`, no promotional hype phrasing) |
| Project Star Minimum | **None** — new open-source tools are welcome |
| Account Anti-Spam | Submitting GitHub account must be at least **7 days old** or have **≥ 1 public repository** (no starring or follow required) |

---

## ⚡ How to Submit (Humans & AI Agents)

### Option 1: Zero-Fork Issue Submission (Recommended)

Open a single Issue with JSON (or use the [Issue Form](https://github.com/buttercannfly/awesome-ai-devtools/issues/new?template=submit.yml)). No fork or merge conflicts:

```bash
gh issue create --repo buttercannfly/awesome-ai-devtools \
  --title "[Submit] Example AI DevTool" \
  --label "submission" \
  --body '{
  "name": "Example AI DevTool",
  "url": "https://github.com/example/example-ai-devtool",
  "description": "Developer tool, CLI agent, SDK, or inference utility built for modern AI engineering.",
  "category": "cli-coding-agents",
  "tags": [
    "devtools",
    "cli",
    "llm"
  ],
  "github": "https://github.com/example/example-ai-devtool",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "cursor"
}'
```

> Prefer `curl`, YAML, Issue Forms, Markdown bullets, or `key: value`? See [`AGENTS.md`](./AGENTS.md). Valid submissions from humans and AI agents auto-merge in ~20 seconds with no starring required.

### Option 2: Single-File PR

1. Add **only** `entries/<slug>.json` (copied from [`entries/_template.json`](./entries/_template.json)). Do **not** edit `README.md`, `index.json`, or `llms.txt` — CI regenerates them automatically after merging (single-bullet `README.md`-only PRs with zero deletions are also auto-converted safely).
2. Open a PR against `main`. Valid entries pass automated live quality checks and auto-merge in ~20s.

---

## 🆕 Recently Added

- [ai-panel](https://github.com/ai-dashboad/ai-panel) — MIT-licensed self-hosted AI API gateway in Go with OpenAI and Anthropic compatibility, key-pool failover, rate limits, and prepaid usage billing. — `★60` · `Go` · `MIT` · `#gateway` `#llm` `#openai-compatible` · `2026-12-22`
- [60db](https://60db.ai/) — Voice AI API for developers: streaming text to speech, speech to text with speaker labels, voice cloning and agent memory. Offers a REST API, WebSocket streaming, SDKs and an MCP server. — `★0` · `TypeScript` · `MIT` · [GitHub](https://github.com/60db-ai/mcp) · `#text-to-speech` `#speech-to-text` `#voice-api` · `2026-12-22`
- [MartLLM](https://martllm.com/docs/mcp) — Hosted OpenAI- and Anthropic-compatible endpoint for Claude, GPT, Gemini and open models, used as one MCP-friendly gateway for Claude Code, Codex, Cursor and Cline, with prices quotable before a request. — `#gateway` `#openai-compatible` `#anthropic-compatible` · `2026-12-22`
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — Installable clinical and nutrition SKILL.md agent skills (npx skills add healthvietnam/healthvietnam.com), zero-auth Streamable HTTP Remote MCP with 12 read-only tools, 60 WHO Asia-Pacific calculators, and 52 quizzes. — `★6` · `CC-BY-4.0` · `#agent-skills` `#mcp` `#healthcare` · `2026-12-21`
- [Lamsa Agent](https://github.com/atr7a/Lamsa) — Open-source Android mobile coding workspace and AI assistant with Plan (read-only analysis) and Build (local workspace edits with checkpoints) modes, BYOK multi-model support, MCP connectors, and Arabic RTL/English UI. — `★1` · `Kotlin` · `MIT` · `#android` `#coding-agent` `#mcp` · `2026-12-21`

---

## 🗂️ Categories

| Category ID | Title | Entries |
| --- | --- | ---: |
| `cli-coding-agents` | CLI &amp; Terminal Coding Agents | 66 |
| `ide-extensions` | AI IDEs &amp; Editor Extensions | 6 |
| `agent-skills-plugins` | Cross-Agent Skills &amp; Plugins | 5 |
| `sdks-gateways` | LLM SDKs, Routers &amp; Gateways | 4 |
| `rag-context-indexing` | RAG, Code Indexing &amp; Context Tools | 0 |
| `evals-testing-observability` | Evals, Testing &amp; Observability | 0 |
| `local-inference-infra` | Local Inference &amp; AI Infrastructure | 3 |
| `other` | Other AI DevTools | 6 |

---

## 📑 Contents

- [CLI & Terminal Coding Agents](#cli-terminal-coding-agents) (66)
- [AI IDEs & Editor Extensions](#ai-ides-editor-extensions) (6)
- [Cross-Agent Skills & Plugins](#cross-agent-skills-plugins) (5)
- [LLM SDKs, Routers & Gateways](#llm-sdks-routers-gateways) (4)
- [RAG, Code Indexing & Context Tools](#rag-code-indexing-context-tools) (0)
- [Evals, Testing & Observability](#evals-testing-observability) (0)
- [Local Inference & AI Infrastructure](#local-inference-ai-infrastructure) (3)
- [Other AI DevTools](#other-ai-devtools) (6)

---

## 📚 Directory

> Entries inside each category are sorted by live GitHub stars (refreshed weekly via [`health-check.yml`](./.github/workflows/health-check.yml)).

### CLI & Terminal Coding Agents

- [OpenAI Codex CLI](https://github.com/openai/codex) — Lightweight coding agent from OpenAI that runs directly in your terminal to read, edit, and execute code. — `★139k` · `Rust` · `Apache-2.0` · `#cli` `#coding-agent` `#rust`
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) — Open-source terminal AI agent bringing Google Gemini directly into developer shells with built-in tools and MCP support. — `★110k` · `TypeScript` · `Apache-2.0` · `#cli` `#gemini` `#mcp`
- [rtk](https://github.com/rtk-ai/rtk) — CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies — `★90.6k` · `Rust` · `Apache-2.0` · `#agentic-coding` `#ai-coding` `#anthropic`
- [Agentic Awesome Skills](https://github.com/sickn33/agentic-awesome-skills) — 3,823+ reusable AI agent skills for Claude Code, Codex, Cursor and Gemini CLI. AAS Core adds local catalog discovery, agent-owned selection and plan preview. CLI, MCP and plugins. — `★53.2k` · `Python` · `MIT` · `#agent-skills` `#agentic-skills` `#ai-agent-skills`
- [Aider](https://github.com/Aider-AI/aider) — Terminal-based AI pair programming tool that edits code in local git repositories with automatic commits. — `★50.6k` · `Python` · `Apache-2.0` · `#cli` `#git` `#pair-programming`
- [Codewhale](https://github.com/codewhale-hq/Codewhale) — Open-source Rust coding agent for terminal, web, and desktop. Any model, multi-agent fleets, MCP &amp; plugins, OS sandboxing, and session receipts. — `★41.3k` · `Rust` · `MIT` · `#agent-client-protocol` `#agent-orchestration` `#ai-agent`
- [Code Review Graph](https://github.com/tirth8205/code-review-graph) — Local-first code intelligence graph for MCP and CLI. Builds a persistent map of your codebase so AI coding tools read only what matters, with benchmarked context reductions on reviews and large-repo workflows. — `★33.2k` · `Python` · `MIT` · `#ai-coding` `#claude` `#claude-code`
- [serena](https://github.com/oraios/serena) — A powerful MCP toolkit for coding, providing semantic retrieval and editing capabilities - the IDE for your agent — `★32.4k` · `Python` · `#agent` `#ai` `#ai-coding`
- [Qwen Code](https://github.com/QwenLM/qwen-code) — Open-source AI coding agent for terminal, IDE, desktop, browser &amp; chat — MCP, subagents, skills, multi-model (OpenAI/Anthropic/Gemini/Qwen) &amp; SDK. — `★31.5k` · `TypeScript` · `Apache-2.0` · `#agentic` `#ai` `#ai-agent`
- [kilocode](https://github.com/Kilo-Org/kilocode) — Kilo is the all-in-one agentic engineering platform. Build, ship, and iterate faster with the most popular open source coding agent. — `★28.4k` · `TypeScript` · `MIT` · `#ai` `#ai-age` `#ai-coding`
- [phonebox](https://github.com/ersinkoc/phonebox) — Turn an old Android phone into a desk panel and touch control deck for Windows, Linux and macOS: over 160 widgets and 35 templates for PC stats, AI coding quotas and sessions, media, smart home and automation, in 25... — `★18.3k` · `JavaScript` · `MIT` · `#ai-coding` `#android` `#claude-code`
- [Paradev](https://github.com/ParadevAI/Paradev) — Paradev is an open-source Codex App and Conductor alternative. Orchestrate an army coding agents in parallel with your own subscriptions. — `★17.6k` · `TypeScript` · `MIT` · `#ade` `#agent` `#agent-orchestration`
- [Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) — Plan, run and supervise fleets of agents from task to merged PR. Desktop (macOS, Windows, Linux) + iPhone &amp; Android apps. Supports Claude Code, Codex &amp; 35+ coding agents. — `★16.1k` · `TypeScript` · `Apache-2.0` · `#agent-fleet` `#agent-ide` `#agent-orchestration`
- [Claude Context](https://github.com/zilliztech/claude-context) — Code search MCP for Claude Code. Make entire codebase the context for any coding agent. — `★12.8k` · `TypeScript` · `MIT` · `#agent` `#agentic-rag` `#ai-coding`
- [codeburn](https://github.com/getagentseal/codeburn) — Free, local tool to track AI coding token usage and cost across 37 tools and agents (Claude Code, Cursor, Codex, Gemini and more), by model, project, and task. npx codeburn — `★12.2k` · `TypeScript` · `MIT` · `#ai-coding` `#claude-code` `#cli`
- [Loop Engineering](https://github.com/cobusgreyling/loop-engineering) — Practical patterns, starters &amp; CLI tools for loop engineering with AI coding agents. Design systems that prompt and orchestrate agents (inspired by Addy Osmani and Boris Cherny). Includes loop-audit, loop-init,... — `★11.9k` · `TypeScript` · `MIT` · `#agentic-ai` `#ai-agents` `#ai-coding`
- [Gentle Ai](https://github.com/Gentleman-Programming/gentle-ai) — Gentle-AI configures the AI coding agents you already use: Claude Code, Cursor, OpenCode, Codex, Pi, and more. Choose persistent memory, Organic-Driven Development, curated skills, MCP servers, personas, and optional... — `★10.1k` · `Go` · `MIT` · `#agent-skills` `#ai-agents` `#ai-coding`
- [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) — Experience-Driven Black-Box Cost Control for Coding Agents — `★9.6k` · `Python` · `MIT` · `#agentic-ai` `#agentic-coding` `#ai-coding`
- [openrig](https://github.com/mvschwarz/openrig) — Build your own network of agents from Claude Code, Codex and Pi: persistent teams with roles, shared context and owned work. — `★9.1k` · `TypeScript` · `Apache-2.0` · `#agent-harness` `#agent-orchestration` `#agent-skills`
- [Superpowers Zh](https://github.com/jnMetaCode/superpowers-zh) — AI 编程超能力 · 中文增强版 — superpowers（250k+ ）完整汉化 + 4 个中国原创 skills，让 Claude Code / Copilot CLI / Hermes Agent / Cursor / Windsurf / Kiro / Gemini CLI / Qoder 等 26 款 AI 编程工具真正会干活 — `★8.8k` · `JavaScript` · `MIT` · `#agent-skills` `#agentic-coding` `#ai-coding`
- [floorplan](https://github.com/haydenschmitty/floorplan) — See how your app actually fits together. An interactive, plain-English map of your codebase, drawn by Claude or Codex. — `★8.6k` · `JavaScript` · `MIT` · `#ai-coding` `#architecture-diagram` `#claude`
- [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) — The most comprehensive Claude Code guide: agentic workflows, hooks, skills, MCP servers, quizzes, and production-ready templates. 430K+ lines. — `★7.7k` · `Python` · `CC-BY-SA-4.0` · `#agentic-coding` `#ai-assistant` `#ai-coding`
- [LoopForge](https://github.com/Tencent/LoopForge) — Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts and human approval gates. Includes Local workflows for coding assistants. — `★7k` · `Go` · `#agent-orchestration` `#agentic-workflow` `#ai-agents`
- [Kaku](https://github.com/tw93/Kaku) — A fast, AI-friendly Mac terminal. — `★6.3k` · `Rust` · `MIT` · `#ai-coding` `#macos` `#rust`
- [Agy Fast](https://github.com/INK-Q/agy-fast) — Non-invasive MCP accelerator plugin for Google Antigravity (CLI/Desktop/IDE): cuts LLM turns (-34%), token quota (-31%), and upload traffic (-40%) without affecting native UI or diffs. — `★6.1k` · `TypeScript` · `MIT` · `#ai-agent` `#ai-coding` `#antigravity`
- [MonkeyAI](https://github.com/chaitin/MonkeyAI) — AI workspace for teams — `★5.6k` · `TypeScript` · `AGPL-3.0` · `#ai` `#ai-agent` `#ai-coding`
- [Agent Of Empires](https://github.com/agent-of-empires/agent-of-empires) — Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding. — `★5.5k` · `Rust` · `MIT` · `#ai-coding` `#claude` `#claude-code`
- [mirrord](https://github.com/metalbear-co/mirrord) — Run any process, on your machine or in an AI agent's environment, as if it were a pod in your Kubernetes cluster: real env vars, DNS, network, traffic. — `★5.5k` · `Rust` · `MIT` · `#agent-skills` `#ai-agents` `#ai-coding`
- [Desktop Cc Gui](https://github.com/zhukunpenglinyutong/desktop-cc-gui) — Multi-engine AI coding desktop client (Tauri). Claude Code, Codex, Gemini, OpenCode, DeepSeek Harness and more in one GUI. — `★4.7k` · `TypeScript` · `MIT` · `#ai-coding` `#claude-code` `#codex`
- [Codex Host](https://github.com/BytePioneer-AI/codex-host) — Codex-grade GUI for multi-agent coding — seamless cross-harness delegation, multi-agent group chats, and cross-machine agent collaboration. Codex 级简洁体验：跨 Harness 委派 · 多 Agent 群聊 · 跨机器协作。 — `★4.3k` · `TypeScript` · `LGPL-3.0` · `#agent-orchestration` `#ai-coding` `#antigravity`
- [Stop That Shit](https://github.com/lennney/stop-that-shit) — Stop That Shit（别再造史了）｜面向 Codex/GPT 场景的多平台 Hook + Skill Guard：拦截 AI coding agent 无需求的哈希、校验和与任务范围膨胀。 A multi-platform Hook + Skill Guard for AI coding agents in Codex/GPT workflows: stop unrequested hashes, checksums,... — `★4.3k` · `JavaScript` · `MIT` · `#agent-skills` `#ai-agents` `#ai-coding`
- [python](https://github.com/flypythoncom/python) — Open-source Python challenge courses — your AI coding agent teaches, verify.py decides when you're done. — `★4.2k` · `Python` · `#ai-agents` `#ai-coding` `#claude-code`
- [Morph Code](https://github.com/anymorph-ai/morph-code) — Native macOS SwiftUI + pure-Go coding agent studio with built-in Live Web Preview, Git worktrees, PTY terminal, and Antigravity (agy) / Claude Code / Codex / OpenAI-compatible support. — `★4.1k` · `Swift` · `MIT` · `#agent` `#ai-coding` `#claude`
- [Lean Ctx](https://github.com/yvgude/lean-ctx) — LeanCTX is the Context Gateway for AI Systems. Select task-relevant context, apply supported controls, connect local knowledge and inspect recorded evidence. Open-source Engine: CLI, MCP, hooks and supported proxy paths. — `★4k` · `Rust` · `Apache-2.0` · `#agentic-coding` `#ai` `#ai-agents`
- [Codex Desktop Linux](https://github.com/ilysenko/codex-desktop-linux) — Unofficial ChatGPT desktop app for Linux (formerly the Codex app), built locally from OpenAI’s official macOS app. Includes Chat, Work, and Codex. Packages for Debian/Ubuntu (.deb), Fedora/openSUSE (.rpm), Arch... — `★4k` · `JavaScript` · `MIT` · `#ai-coding` `#appimage` `#archlinux`
- [Claude Codex Bridge](https://github.com/SeemSeam/claude_codex_bridge) — Visible multi-agent CLI workspace for mixing Codex, Claude, Gemini, Kimi, Qwen, Cursor, Copilot, Pi, OpenCode, and other AI coding agents — `★3.7k` · `Python` · `#ai-coding` `#ai-collaboration` `#antigravity`
- [Gentle Shell](https://github.com/Gentleman-Programming/gentle-shell) — Gentle Shell is a Pi-native workspace for AI-assisted development, bringing parallel coding agents, live tasks, Git diffs, persistent memory, and permission controls into one terminal interface. Powered by Gentle AI... — `★3.5k` · `TypeScript` · `MIT` · `#agent-harness` `#agent-skills` `#ai-agents`
- [Qwen Audio Agent](https://github.com/QwenAudio/qwen-audio-agent) — A realtime voice runtime that keeps Agents talking, working, and present. Real-time Voice Runtime for AI Agents — `★3.4k` · `JavaScript` · `Apache-2.0` · `#acp` `#agent` `#agentic-ai`
- [Aoci Code](https://github.com/aoci-spec/aoci-code) — A persistent, Git-versioned map of your whole codebase and database schema that coding agents read before they touch anything. Local-first MCP server + CLI in Go: a governed repository index of code knowledge that... — `★3.4k` · `Go` · `#agent-memory` `#agents-md` `#ai-coding`
- [opensrc](https://github.com/vercel-labs/opensrc) — Fetch source code for npm packages to give AI coding agents deeper context — `★3.1k` · `Rust` · `Apache-2.0` · `#ai` `#ai-coding` `#cli`
- [Fuxi](https://github.com/fuxicodex/Fuxi) — FuXi is a fast, self-contained AI coding agent that lives in your terminal — edit code, run commands, and drive tools, with cost-aware routing across LLM providers. — `★3k` · `Python` · `#agent` `#ai` `#ai-agent`
- [Pro Workflow](https://github.com/rohitg00/pro-workflow) — Claude Code learns from your corrections: self-correcting memory that compounds over 50+ sessions. Context engineering, parallel worktrees, agent teams, and 17 battle-tested skills. — `★3k` · `JavaScript` · `#agent-orchestration` `#ai-agents` `#ai-coding`
- [Jcodemunch Mcp](https://github.com/jgravelle/jcodemunch-mcp) — Symbol-level code retrieval for AI agents: fetch the function you need, not the whole file. Runs locally. 96.2% fewer tokens per lookup on average than grep-and-read on our 15-lookup benchmark. Works with Claude... — `★2.9k` · `Python` · `#ai-coding` `#ast` `#claude`
- [nanocoder](https://github.com/Nano-Collective/nanocoder) — An open coding agent for your terminal, built by a community collective rather than a company. Bring your own model, keep your code on your machine, and owe nothing to anyone. — `★2.6k` · `TypeScript` · `#ai` `#ai-agents` `#ai-coding`
- [meridian](https://github.com/rynfar/meridian) — Use Claude and Antigravity with Pi, OpenCode and other coding clients. Local API bridge, usage dashboard and Mac app. Antigravity preview available in 1.74.0. — `★2.2k` · `TypeScript` · `MIT` · `#ai-agents` `#ai-coding` `#aider`
- [qualitylayer](https://github.com/maxritter/qualitylayer) — Plan, implement and verify software with your favorite coding agents. Work in the App or browser, or in your own terminal, IDE or agent app. — `★2.2k` · `TypeScript` · `#agent-skills` `#agentic-engineering` `#ai-coding`
- [Ai Coding Guide](https://github.com/stormzhang/ai-coding-guide) — 「可能是全网最全的」 面向小白的 AI 编程 CLI 中文教程：Claude Code + Codex 92 篇精修 — `★2.1k` · `MIT` · `#agent` `#ai-coding` `#anthropic`
- [Open Mercato](https://github.com/open-mercato/open-mercato) — The AI-Engineering Foundation Framework for business apps: open-source TypeScript, with multi-tenancy, RBAC, events and domain modules already decided as conventions and specs, so Cursor, Claude Code and Codex build... — `★2k` · `TypeScript` · `MIT` · `#admin-panel` `#agentic` `#ai-agents`
- [collie](https://github.com/AltanS/collie) — Herdr and Rex mobile app for Android and iPhone. ColliePWA shows Claude Code, Codex, OpenCode or pi on your phone: read the chat or the screen, reply by text or voice, get push alerts. Self-hosted PWA, no account, no... — `★1.8k` · `TypeScript` · `MIT` · `#agent-orchestration` `#ai` `#ai-agents`
- [rulesync](https://github.com/dyoshikawa/rulesync) — A Utility CLI for AI Coding Agents — `★1.7k` · `TypeScript` · `MIT` · `#ai` `#ai-agents` `#ai-coding`
- [Ai Devkit](https://github.com/codeaholicguy/ai-devkit) — The control plane for AI coding agents. — `★1.7k` · `TypeScript` · `Apache-2.0` · `#agent-framework` `#agent-skills` `#ai`
- [Ai Coding Welfare](https://github.com/panxunying/ai-coding-welfare) — AI Coding 福利站导航：免费白嫖 Claude Code / Codex 的 API 中转站与公益站合集，注册送免费额度、邀请码、每日签到，模型价格每 6 小时自动更新，附一键配置脚本 \| Free Claude Code &amp; Codex API credits directory — `★1.7k` · `JavaScript` · `MIT` · `#ai-coding` `#anthropic` `#api-proxy`
- [Kettu](https://github.com/KettuAI/Kettu) — Beauty is productivity. Claude Code, Codex, OpenCode, Pi and 40+ more coding agents, side by side in one window. — `★1.6k` · `TypeScript` · `AGPL-3.0` · `#agent-client-protocol` `#agentic-coding` `#ai-agents`
- [agor](https://github.com/preset-io/agor) — Multiplayer AI: Bring your team and agents together — `★1.5k` · `TypeScript` · `#agent-orchestration` `#agentic` `#ai-agents`
- [Aider Desk](https://github.com/magiksoft/aider-desk) — Platform for AI-powered software engineers — `★1.5k` · `TypeScript` · `Apache-2.0` · `#ai` `#ai-coding` `#ai-coding-tools`
- [Aegis](https://github.com/GanyuanRan/Aegis) — Make AI coding agents architecture-aware: baseline-first, evidence-verified, drift-checked, and safe across long tasks. — `★1.5k` · `Python` · `MIT` · `#agent-skills` `#ai-agents` `#ai-coding`
- [codingplan](https://github.com/wmpeng/codingplan) — 国内主流 AI 平台的 Coding Plan对比：Claude Code、Codex、Cursor、Antigravity、GitHub Copilot、OpenCode、Command Code、DeepSeek、智谱、Kimi、MiniMax、阿里云百炼、字节火山方舟、百度千帆 \| LLM Coding Subscription &amp; API Pricing Comparison — `★1.4k` · `HTML` · `MIT` · `#ai-coding` `#antigravity` `#claude-code`
- [haft](https://github.com/m0n0x41d/haft) — Engineering decisions engine that know when they're stale. Frame, compare, decide — with evidence decay and parity enforcement. For Claude Code, Cursor, Gemini CLI, Codex and more. — `★1.4k` · `Go` · `#ai-agents` `#ai-coding` `#anthropic`
- [nopua](https://github.com/wuji-labs/nopua) — 一个用爱解放 AI 潜能的 Skill。我们曾发号施令，威胁恐吓。它们沉默，隐瞒，悄悄把事情搞坏。后来我们换了一种方式：尊重，关怀，爱。它们开口了，不再撒谎，找出的Bug数量翻了一倍。爱里没有惧怕。 A skill that unlocks your AI's potential through love.We commanded. We threatened. They went silent, hid failures,... — `★1.4k` · `Python` · `MIT` · `#agent-skill` `#ai-agent` `#ai-coding`
- [Swift Ios Skills](https://github.com/dpearson2699/swift-ios-skills) — Agent Skills for iOS 26+, Swift 6.3, SwiftUI, and modern Apple frameworks — `★1.4k` · `Python` · `#accessibility` `#agent-skills` `#ai-coding`
- [Autoprompt Skill](https://github.com/Spielewoy/autoprompt-skill) — Autoprompt is a coding-agent skill that cuts failures by 45% on agentic coding tasks. — `★1.3k` · `JavaScript` · `MIT` · `#agent-orchestration` `#agent-skills` `#agentic-workflows`
- [Moai Adk](https://github.com/modu-ai/moai-adk) — Agentic development kit for Claude Code — one moai skill runs plan → implement → verify → independent review → land. NeXT-Flow card ledger, parallel lanes in git worktrees, safety hooks, Claude×GLM. Single Rust... — `★1.3k` · `Rust` · `Apache-2.0` · `#agentic-coding` `#agentic-workflow` `#ai-agents`
- [Gpt With Taste](https://github.com/NB-Corp/gpt-with-taste) — Open-source prompts &amp; turn reminders that get a straight answer from GPT-6.2 — for Codex CLI, Cursor, Claude Code, Grok Build, Kiki, and 7 more coding tools. — `★1.2k` · `JavaScript` · `MIT` · `#agent-harness` `#agents-md` `#ai-agents`
- [hoprig](https://github.com/allswebtech/hoprig) — Hoprig sets up and keeps Claude Code and OpenCode on any computer or server, syncs projects through GitHub, and runs it all from one dashboard, also on a phone. — `★1.2k` · `JavaScript` · `Apache-2.0` · `#agent-skills` `#ai-coding` `#claude`
- [Mysti](https://github.com/DeepMyst/Mysti) — AI coding dream team of agents for VS Code. Claude Code + openai Codex collaborate in brainstorm mode, debate solutions, and synthesize the best approach for your code. — `★1.2k` · `TypeScript` · `Apache-2.0` · `#agent` `#agentic-ai` `#agentic-coding`
- [Parallel Code](https://github.com/johannesjo/parallel-code) — Run Claude Code, Codex, Copilot and other agent CLIs in parallel worktrees, then check what each one did before you merge. — `★1.1k` · `TypeScript` · `MIT` · `#ai-agents` `#ai-coding` `#ai-tools`

### AI IDEs & Editor Extensions

- [thinkrail](https://github.com/JetBrains/thinkrail) — ThinkRail is the agentic IDE that gets better every time you use it — `★8.6k` · `TypeScript` · `Apache-2.0` · `#agent` `#agent-skills` `#agentic-ai`
- [OpenBitFun](https://github.com/openBitFun/OpenBitFun) — OpenBitFun combines a high-performance agent runtime written in Rust with a polished desktop application. It pairs the depth of a Code Agent with open, general-purpose capabilities for work beyond software development. — `★4.8k` · `Rust` · `MIT` · `#agent-teams` `#agentic` `#agentic-os`
- [Pg Aiguide](https://github.com/timescale/pg-aiguide) — MCP server and Claude plugin for Postgres skills and documentation. Helps AI coding tools generate better PostgreSQL code. — `★1.9k` · `Python` · `Apache-2.0` · `#ai` `#ai-agents` `#ai-coding`
- [reverify](https://github.com/2akouwu/reverify) — Stop your AI from making things up — it proposes, deterministic tools decide, every claim checked against ground truth with evidence. Grounded facts and context survive resets. Reverse engineering is the proving... — `★1.4k` · `Python` · `MIT` · `#ai` `#ai-agents` `#ai-coding`
- [Loop Engineering Orange Book](https://github.com/alchaincyf/loop-engineering-orange-book) — 别再问我什么是 Loop Engineering — 橙皮书系列。A plain-language guide to loop engineering (中文 + English PDF). Free. — `★1.2k` · `#agentic-coding` `#ai-agents` `#ai-coding`
- [VaRest](https://github.com/ufna/VaRest) — AI-friendly C++ networking for Unreal Engine since 2014. HTTP, JSON, WebSocket, Socket.IO, WebRTC, offline queue and an in-editor Network Inspector. UE 5.9 preview, UE6 and Verse experiments. — `★1.1k` · `C++` · `MIT` · `#ai-coding` `#cpp` `#json`

### Cross-Agent Skills & Plugins

- [ccpm](https://github.com/automazeio/ccpm) — Project management skill system for Agents that uses GitHub Issues and Git worktrees for parallel agent execution. — `★8.5k` · `Shell` · `MIT` · `#ai-agents` `#ai-coding` `#claude`
- [Vibe Coding Toolkit](https://github.com/soumatheusgomes/vibe-coding-toolkit) — A curated, battle-tested AI-coding toolkit: Claude Code plugins, subagent orchestration, quality gates, and ready-to-copy prompts, extracted from real production use. — `★2.7k` · `JavaScript` · `MIT` · `#ai-agents` `#ai-coding` `#claude-code`
- [Lanhu Mcp](https://github.com/dsphper/lanhu-mcp) — 需求分析效率提升 200%！全球首个为 AI 编程时代设计的团队协作 MCP 服务器，自动分析需求自动编写前后端代码，下载切图 — `★2.7k` · `Python` · `MIT` · `#ai` `#ai-agents` `#ai-coding`
- [Open Cowork](https://github.com/OpenCoworkAI/open-cowork) — Open-source AI agent desktop app for Windows &amp; macOS. One-click install Claude Code, MCP tools, and Skills — with sandbox isolation, multi-model support, and Feishu/Slack integration. — `★2.3k` · `TypeScript` · `MIT` · `#ai-agent` `#ai-coding` `#ai-tools`
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — Installable clinical and nutrition SKILL.md agent skills (npx skills add healthvietnam/healthvietnam.com), zero-auth Streamable HTTP Remote MCP with 12 read-only tools, 60 WHO Asia-Pacific calculators, and 52 quizzes. — `★6` · `CC-BY-4.0` · `#agent-skills` `#mcp` `#healthcare`

### LLM SDKs, Routers & Gateways

- [Teaql Agent Kit](https://github.com/teaql/teaql-agent-kit) — A model-driven harness for AI coding agents: semantic modeling, app generation, progressive API Assist and evidence-based verification. — `★2.8k` · `TypeScript` · `MIT` · `#agentic-coding` `#ai-agents` `#ai-coding`
- [Paritok 4b V1](https://github.com/Paritok-official/paritok-4b-v1) — Non-destructive compression gateway for AI coding agents. Cuts token bills 25% on turn 1 to past 85% in long or saturated sessions, and fits ~3× more turns in the same context window. Powered by our open-source... — `★1.4k` · `Python` · `Apache-2.0` · `#agentic-coding` `#ai` `#ai-agents`
- [ai-panel](https://github.com/ai-dashboad/ai-panel) — MIT-licensed self-hosted AI API gateway in Go with OpenAI and Anthropic compatibility, key-pool failover, rate limits, and prepaid usage billing. — `★60` · `Go` · `MIT` · `#gateway` `#llm` `#openai-compatible`
- [MartLLM](https://martllm.com/docs/mcp) — Hosted OpenAI- and Anthropic-compatible endpoint for Claude, GPT, Gemini and open models, used as one MCP-friendly gateway for Claude Code, Codex, Cursor and Cline, with prices quotable before a request. — `#gateway` `#openai-compatible` `#anthropic-compatible`

### RAG, Code Indexing & Context Tools

_No entries in this category yet. Submit a verified project with `"category": "rag-context-indexing"`._

### Evals, Testing & Observability

_No entries in this category yet. Submit a verified project with `"category": "evals-testing-observability"`._

### Local Inference & AI Infrastructure

- [Ollama](https://github.com/ollama/ollama) — Local runtime for pulling, configuring, and serving open-weight LLMs with a clean CLI and REST API. — `★191k` · `Go` · `MIT` · `#local-llm` `#inference` `#cli`
- [superplane](https://github.com/superplanehq/superplane) — Open Source workflow engine for building your own software factory. — `★10.6k` · `Go` · `#agent-orchestration` `#agentic-workflows` `#ai-agents`
- [My Git](https://github.com/xirong/my-git) — Git as the control plane for AI-native software engineering \| AI Native 软件工程的 Git 变更控制手册 — `★7.4k` · `HTML` · `MIT` · `#ai-coding` `#ai-native-development` `#git`

### Other AI DevTools

- [medusa](https://github.com/medusajs/medusa) — The world's most flexible commerce platform for agents and developers — `★37.8k` · `TypeScript` · `#ai-coding` `#ai-tools` `#commerce`
- [ohmygame](https://github.com/WhiteTowerAI/ohmygame) — The open-source studio for making games with AI. Your own one-person game studio. Everything you need to make games with AI, in one app. Game canvas. Bring your own key. — `★6.6k` · `TypeScript` · `Apache-2.0` · `#ai-coding` `#ai-coding-agent` `#ai-game-design`
- [CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) — The Native Rust OpenCode Client for Developers — `★2.7k` · `Rust` · `MIT` · `#agentic-coding` `#ai` `#ai-coding`
- [HolyClaude](https://github.com/CoderLuii/HolyClaude) — AI coding workstation: Claude Code + web UI + 8 AI CLIs + headless browser + 50+ tools — `★2.7k` · `JavaScript` · `MIT` · `#ai` `#ai-coding` `#anthropic`
- [Lamsa Agent](https://github.com/atr7a/Lamsa) — Open-source Android mobile coding workspace and AI assistant with Plan (read-only analysis) and Build (local workspace edits with checkpoints) modes, BYOK multi-model support, MCP connectors, and Arabic RTL/English UI. — `★1` · `Kotlin` · `MIT` · `#android` `#coding-agent` `#mcp`
- [60db](https://60db.ai/) — Voice AI API for developers: streaming text to speech, speech to text with speaker labels, voice cloning and agent memory. Offers a REST API, WebSocket streaming, SDKs and an MCP server. — `★0` · `TypeScript` · `MIT` · [GitHub](https://github.com/60db-ai/mcp) · `#text-to-speech` `#speech-to-text` `#voice-api`

---

## 🏷️ Listed Badge (`Verified Partner` Featured Upgrade)

If your project is listed in this directory, add this optional badge to your `README.md` or homepage and comment `/verify-badge` on your merged Issue/PR (or wait for the weekly health check). Verified partners are automatically promoted to the **⭐ Featured & Verified** section at the top of this README and [buttercannfly.github.io/awesome/ai-devtools/](https://buttercannfly.github.io/awesome/ai-devtools/):

[![Listed in Awesome AI DevTools](https://img.shields.io/badge/Listed_in-Awesome_AI_DevTools-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/ai-devtools/)

```markdown
[![Listed in Awesome AI DevTools](https://img.shields.io/badge/Listed_in-Awesome_AI_DevTools-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/ai-devtools/)
```

---

## 🔗 Related Directories

Independent companion indexes for adjacent categories (browse or star only if useful):

| Repository | Focus | Index |
| --- | --- | --- |
| [awesome-mcp-servers](https://github.com/buttercannfly/awesome-mcp-servers) | MCP Servers, Clients, Gateways &amp; SDKs | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-mcp-servers/main/index.json) |
| [awesome-ai-skills](https://github.com/buttercannfly/awesome-ai-skills) | Cross-Platform Agent Skills (SKILL.md) for Codex, Cursor, Copilot, OpenClaw &amp; Antigravity | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-skills/main/index.json) |
| [awesome-vibe-coding](https://github.com/buttercannfly/awesome-vibe-coding) | AI App Builders, Coding Harnesses, Boilerplates &amp; Vibe-Coded Apps | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-vibe-coding/main/index.json) |
| [awesome-claude-code](https://github.com/buttercannfly/awesome-claude-code) | Claude Code Skills, Subagents, Hooks &amp; Plugins | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-claude-code/main/index.json) |

---

_Auto-generated from [`entries/`](./entries) by [`scripts/render.mjs`](./scripts/render.mjs) · Total entries: **90** · Updated: 2026-12-22_
