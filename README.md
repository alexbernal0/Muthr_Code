```
███╗   ███╗██╗   ██╗████████╗██╗  ██╗██████╗      ██████╗ ██████╗ ██████╗ ███████╗
████╗ ████║██║   ██║╚══██╔══╝██║  ██║██╔══██╗    ██╔════╝██╔═══██╗██╔══██╗██╔════╝
██╔████╔██║██║   ██║   ██║   ███████║██████╔╝    ██║     ██║   ██║██║  ██║█████╗
██║╚██╔╝██║██║   ██║   ██║   ██╔══██║██╔══██╗    ██║     ██║   ██║██║  ██║██╔══╝
██║ ╚═╝ ██║╚██████╔╝   ██║   ██║  ██║██║  ██║    ╚██████╗╚██████╔╝██████╔╝███████╗
╚═╝     ╚═╝ ╚═════╝    ╚═╝   ╚═╝  ╚═╝╚═╝  ╚═╝     ╚═════╝ ╚═════╝ ╚═════╝ ╚══════╝
```

<div align="center">

# MUTHR_CODE

### Elite Agentic Coding & Data Science Harness · Agent Swarm Management Platform

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  M.O.T.H.E.R. CODING INTERFACE ACTIVE · ALL SYSTEMS NOMINAL                 ║
║  "I can't lie to you about your chances, but... you have my sympathies."     ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

[![Status](https://img.shields.io/badge/STATUS-IN__DEVELOPMENT-00f0ff?style=flat-square&labelColor=0a0a0f)]()
[![Rust](https://img.shields.io/badge/lang-Rust-dea584?style=flat-square&logo=rust&labelColor=0a0a0f)](https://rust-lang.org)
[![Tauri](https://img.shields.io/badge/GUI-Tauri_v2-ffc131?style=flat-square&logo=tauri&labelColor=0a0a0f)](https://v2.tauri.app)
[![License](https://img.shields.io/badge/license-MIT-00ff88?style=flat-square&labelColor=0a0a0f)](LICENSE)
[![Built by](https://img.shields.io/badge/BUILT__BY-Obsidian_Quantitative-00f0ff?style=flat-square&labelColor=0a0a0f)](https://obsidianquantitative.com)
[![Agents](https://img.shields.io/badge/AGENTS-5__SPECIALIST-ff00ff?style=flat-square&labelColor=0a0a0f)]()
[![MQ](https://img.shields.io/badge/MQ__SCORING-ACTIVE-00ff88?style=flat-square&labelColor=0a0a0f)]()

[Overview](#overview) · [Architecture](#architecture) · [Agents](#agent-fleet) · [Data Science](#data-science-mode) · [Quickstart](#quickstart) · [Docs](#documentation)

</div>

---

> **Note:** This repository contains architecture specifications, documentation, configuration schemas, and module references for MUTHR_CODE. Implementation source code will be released in a future version. Collaboration inquiries: [alex@obsidianquantitative.com](mailto:alex@obsidianquantitative.com)

---

## Overview

**MUTHR_CODE** is a self-contained AI coding agent and data science harness built entirely in **Rust**. It combines a native macOS desktop app (Tauri v2), a full-featured terminal UI (ratatui), and a browser-based DataView panel into a single ~10MB binary. The orchestration engine — codenamed **WEYLAND** — routes tasks across multiple LLM providers and multiple specialized agents with built-in quality scoring, persistent memory, and security containment.

Built and operated by [Obsidian Quantitative](https://obsidianquantitative.com) as an elite alternative to OpenCode, Cursor, and Claude Code for data science, quantitative research, and agentic software engineering workflows.

### Why MUTHR_CODE?

| Problem | MUTHR_CODE Solution |
|---------|---------------------|
| OpenCode has no quality scoring | **MQ Score** — composite 0.0-1.0 fitness metric per task |
| Cursor can't run Python data science | **Persistent Python Kernel** — Plotly, Pandas, Matplotlib, DataView |
| No multi-agent swarm management | **WEYLAND** routes across Commander, Scout, Builder, Fixer, Oracle |
| Agents drift without quality control | **RALPH Loop** — Reason-Act-Loop-Plan-Handle with up to 25 iterations |
| AI tools send code to the cloud | **Containment Guard** — path ACLs, command filtering, autonomy gating |
| No council/consensus for hard problems | **Council Mode** — multi-model voting across all providers |
| Context window mismanagement | **Compaction engine** — automatic summarization at configurable thresholds |
| Can't route tasks to right model | **Category Router** — intent-based model selection per task type |

### Comparison

| Feature | MUTHR_CODE | OpenCode | Cursor | Claude Code | Aider |
|---------|-----------|----------|--------|-------------|-------|
| Built in Rust | ✅ | ✅ | ❌ | ❌ | ❌ |
| Native desktop app | ✅ Tauri | ❌ | ✅ | ❌ | ❌ |
| Terminal UI | ✅ ratatui | ✅ | ❌ | ❌ | ✅ |
| Python data science kernel | ✅ | ❌ | ❌ | ❌ | ❌ |
| Multi-agent swarm | ✅ | ❌ | ❌ | ❌ | ❌ |
| Quality scoring (MQ) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Council mode (multi-model) | ✅ | ❌ | ❌ | ❌ | ❌ |
| Hot-reload skills | ✅ TOML | ✅ MD | ❌ | ✅ MD | ❌ |
| Security containment | ✅ | ❌ | ❌ | ❌ | ❌ |
| Ollama (local LLM) | ✅ | ✅ | ❌ | ❌ | ✅ |
| BLACKOUT dark theme | ✅ | ❌ | ✅ | ❌ | ❌ |

---

## Architecture

MUTHR_CODE is a **Cargo workspace** with two members: the core library + TUI (`muthrcode`), and the Tauri GUI bridge (`muthrcode-gui`). Both share the same core library.

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                     MUTHR_CODE SYSTEM ARCHITECTURE                         ║
╠═══════════════════════════════════════════════════════════════════════════╣
║                                                                             ║
║   config/                    providers/              containment/           ║
║   (MuthrConfig)              (LlmProvider)           (Guard)               ║
║        │                          │                      │                  ║
║        └──────────────────────────┼──────────────────────┘                 ║
║                                   │                                         ║
║                          ┌────────▼────────┐                               ║
║                          │   WEYLAND        │  ← Orchestrator               ║
║                          │  Orchestrator    │    (7-stage pipeline)         ║
║                          └────────┬─────────┘                              ║
║                                   │                                         ║
║        ┌──────────────────────────┼──────────────────────┐                 ║
║        │                          │                       │                 ║
║   agents/                   tools/                  memory/                 ║
║   RALPH Loop               ToolRegistry             SQLite WAL              ║
║   Intent Gate              File·Shell·Search        6 tables                ║
║   Sub-agents               Python·TaskComplete                              ║
║   Swarm·Council                                                             ║
║        │                          │                       │                 ║
║        └──────────────────────────┼──────────────────────┘                 ║
║                                   │                                         ║
║   ┌─────────────┬─────────────────┼──────────────────┐                    ║
║   │             │                 │                   │                    ║
║  TUI          Tauri           DataView           context/                  ║
║ (ratatui)     GUI             (Axum/WS)          TokenTracker              ║
║               BLACKOUT        Plotly·Pandas       FileCache                ║
║               3-column        Browser panel       Compaction               ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

### WEYLAND — The Orchestration Pipeline

Every message goes through **7 stages**:

```
1. CLASSIFY    → Intent gate classifies: Code / Explore / Fix / Question / DataScience / Deploy / Meta
2. GATE        → Autonomy check: supervised (confirm) / trusted (log) / autonomous (proceed)
3. ROUTE       → Category router selects optimal model for this task type
4. ACTIVATE    → Skill registry loads matching T1/T2/T3 skills
5. EXECUTE     → RALPH Loop runs (max 25 iterations: LLM → tool calls → loop)
6. SCORE       → MQ Score computed: accuracy × cost × speed × context_health
7. PERSIST     → Task metrics written to SQLite for historical tracking
```

---

## Agent Fleet

5 specialist agents, each assigned to a specific LLM provider in config:

| Agent | Role | Default Model | Intent Types |
|-------|------|--------------|-------------|
| **Commander** (M.O.T.H.E.R.) | Primary orchestrator — receives all user input, coordinates sub-agents | Claude Sonnet | All |
| **Scout** | Codebase exploration, file discovery, context gathering | Ollama devstral | Explore |
| **Builder** | Heavy implementation tasks, multi-file changes, architecture | Claude Opus | Code / Deploy |
| **Fixer** | Bug diagnosis, targeted repairs, test failures | Ollama devstral | Fix |
| **Oracle** | Architecture decisions, design review, strategic analysis | Claude Opus | Question / Meta |

### RALPH Loop — Core Execution Engine

**R**eason · **A**ct · **L**oop · **P**lan · **H**andle

```
┌─────────────────────────────────────────────────────────────────────┐
│                      RALPH LOOP (max 25 iter)                        │
│                                                                      │
│   ┌─────────┐    ┌──────────────┐    ┌─────────────────────────┐   │
│   │ LLM Call│ →  │ Tool Calls?  │ →  │ Execute each tool       │   │
│   └─────────┘    └──────┬───────┘    └────────────┬────────────┘   │
│                         │ no                       │                 │
│                         ▼                          ▼                 │
│                   ┌─────────────┐      ┌──────────────────────┐    │
│                   │   DONE      │      │  Append results      │    │
│                   │ (no tools   │      │  to context          │    │
│                   │  or task    │      └──────────┬───────────┘    │
│                   │  complete)  │                 │                  │
│                   └─────────────┘                 └──→ LOOP          │
└─────────────────────────────────────────────────────────────────────┘
```

### Swarm Mode

Parallel task decomposition across multiple agents simultaneously:

```bash
/swarm "Refactor auth module, update tests, and update docs"
# → Builder handles refactor in parallel with Scout (docs) and Fixer (tests)
```

### Council Mode

Multi-model consensus voting for high-stakes decisions:

```bash
/council "Should we use SQLite or PostgreSQL for this use case?"
# → Claude Opus + Claude Sonnet + devstral each respond
# → WEYLAND synthesizes consensus + dissenting views
```

---

## Data Science Mode

MUTHR_CODE ships a **persistent Python kernel** — a subprocess running `muthr_runner.py` with JSON-line communication. It behaves like a Jupyter kernel: variables survive between executions, namespace state persists across the session.

### Rich Output Types

| Type | Trigger | Rendered As |
|------|---------|-------------|
| `plotly` | `fig.show()` or `display(fig)` | Interactive Plotly chart in DataView |
| `datatable` | `display(df)` on a DataFrame | DataTables.js interactive grid |
| `image` | Matplotlib `savefig` hook | Base64 PNG in DataView |
| `html` | Large DataFrames (>5000 rows) | Scrollable HTML table |
| `text` | `print()` or string eval | Plain terminal output |
| `error` | Exception raised | Traceback + line number |

### DataView Browser Panel

A browser-based rich output panel running on `localhost:8765` (Axum HTTP + WebSocket). Opens automatically when Python output is generated. New browser tabs receive **full history replay** — no output is lost.

```
╔══════════════════════════════════════════════════════════╗
║  MUTHR DATAVIEW · ws://localhost:8765                     ║
╠══════════════════════════════════════════════════════════╣
║  [DataFrame: df_signals — 15,432 rows × 24 cols]         ║
║  [Plotly: Factor Score Heatmap — 2026-Q1]                ║
║  [Image: momentum_backtest.png]                           ║
║  MQ: 0.847 · Cost: $0.0042 · Tokens: 4,821               ║
╚══════════════════════════════════════════════════════════╝
```

---

## MQ Scoring System

**MUTHR Quality (MQ)** is a composite 0.0–1.0 score computed after every task. Tracks agent performance over time and identifies degradation.

```
MQ = (0.4 × accuracy) + (0.2 × cost_efficiency) + (0.2 × speed) + (0.2 × context_health)

Where:
  accuracy       = completion_rate × (1 − tool_failure_rate)
  cost_efficiency = 1 − (actual_cost / budget_ceiling)
  speed          = 1 − (elapsed_secs / time_ceiling)
  context_health = (1 − compactions/max) × (1 − waste_ratio)
```

MQ scores are stored per-task in SQLite. The sidebar displays running average, trend sparkline, and a live MQ gauge. Use `/mq` to get a full breakdown.

---

## Security & Containment

MUTHR_CODE ships a **Containment Guard** that enforces security at the tool execution layer.

```
AUTONOMY LEVELS
─────────────────────────────────────────────────────────────────────
  supervised   Agent asks before file writes and shell commands
  trusted      Agent proceeds but logs all actions
  autonomous   Full autonomy, minimal confirmation
─────────────────────────────────────────────────────────────────────

PATH ACLs (configurable)
  **/.env          → Always denied (secrets protection)
  **/.ssh/**       → Always denied
  **/secrets/**    → Always denied
  /etc/passwd      → Always denied
  Project boundary → Enforced in supervised mode

COMMAND FILTERING
  rm -rf / and variants → Blocked
  Credential-touching commands → Require confirmation
  Destructive patterns → Scanned before execution
```

---

## Skill System

Skills are hot-reloadable TOML files that inject context into the agent's system prompt when triggered:

```toml
# ~/.config/muthrcode/skills/quantitative-research.toml
name = "quantitative-research"
description = "Quantitative finance and data science research patterns"
tier = "T1"
trigger = "backtest|factor model|signal|returns|alpha|portfolio"
prompt_injection = """
You are working on quantitative finance code. Apply these standards:
- Use vectorized operations (pandas/numpy) over loops
- Validate data quality before any computation
- Never look ahead in time series data
- All returns should be log returns unless specified
"""
```

**Tier system:**
- **T1** — Always-loaded critical skills (14 max)
- **T2** — Dormant, activated on trigger match (8 max)
- **T3** — Heavy skills loaded only on explicit request

Skills are scanned every 300s by the autoskills heartbeat. New `.toml` files appear without restart.

---

## Quickstart

> Full guide: [docs/QUICKSTART.md](docs/QUICKSTART.md)

```bash
# Prerequisites: Rust 1.75+, Python 3.10+

# Clone
git clone https://github.com/alexbernal0/Muthr_Code.git
cd Muthr_Code

# Configure
mkdir -p ~/.config/muthrcode
cp config.example.toml ~/.config/muthrcode/config.toml
# Edit config.toml with your API keys

# Run TUI
cargo run

# Build + run native GUI (macOS)
cargo tauri build
open target/release/bundle/macos/MuthrCode.app
```

---

## Slash Commands

| Command | Description |
|---------|-------------|
| `/clear` | Clear chat history |
| `/compact` | Force context compaction |
| `/tokens` | Token usage and cost |
| `/model` | Switch active model |
| `/ultrawork` | Deep autonomous execution mode |
| `/council` | Multi-model consensus vote |
| `/scout` | Dispatch Scout agent for codebase exploration |
| `/code-review` | AST + LSP code review |
| `/debloat` | Kill orphaned processes, vacuum DB |
| `/mq` | Full MQ Score breakdown |
| `/health` | System health status |
| `/skills` | List loaded skills (T1/T2/T3) |
| `/lessons` | View and add development learnings |
| `/swarm` | Launch parallel multi-agent task decomposition |
| `/run-intelligence` | Intelligence gathering cycle |

---

## Configuration

Full reference: [docs/CONFIGURATION.md](docs/CONFIGURATION.md)

```toml
# ~/.config/muthrcode/config.toml

autonomy = "supervised"          # supervised | trusted | autonomous
database_path = "~/.config/muthrcode/muthrcode.db"
skills_dir = "~/.config/muthrcode/skills"

[providers.anthropic]
type = "anthropic"
api_key = "$ANTHROPIC_API_KEY"

[providers.ollama]
type = "openai_compatible"
base_url = "http://localhost:11434/v1"
api_key = "ollama"

[agents]
commander = "anthropic/claude-sonnet-4-20250514"
scout     = "ollama/devstral"
builder   = "anthropic/claude-opus-4-20250514"
fixer     = "ollama/devstral"
oracle    = "anthropic/claude-opus-4-20250514"

[categories]
deep        = "anthropic/claude-opus-4-20250514"
quick       = "ollama/devstral"
exploration = "ollama/devstral"
ultrabrain  = "anthropic/claude-opus-4-20250514"
```

---

## GUI — BLACKOUT Theme

```
╔═══════════════════════════════════════════════════════════════════════════╗
║  MUTHRCODE ▸ claude-sonnet              CONNECTED  MQ: 0.84  [📁] [📊]   ║
╠════════════════════╦══════════════════════════════════╦═══════════════════╣
║ M.O.T.H.E.R. 3.7  ║                                  ║  DATAVIEW         ║
║ ● CORE             ║  > analyze this backtest data    ║                   ║
║ ● CONNECTION       ║                                  ║  [DataFrame]      ║
║ ● AGENTS           ║  ◆ Scout exploring codebase...   ║  [Plotly Chart]   ║
║ ● TOKEN MONITOR    ║  ◆ Builder implementing changes  ║  [ZQ Dashboard]   ║
║ ● SKILLS (T1: 14) ║                                  ║                   ║
║ ● SUPERMEMORY      ║  █ Analyzing 15,432 rows         ║                   ║
║ ● AUTO SYSTEMS     ║                                  ║                   ║
║ ● SECURITY         ║  ┌─────────────────────────────┐ ║                   ║
║ ● SYSTEM HEALTH    ║  │ Ask M.O.T.H.E.R. anything    │ ║                   ║
║ ● MCPS             ║  └─────────────────────────────┘ ║                   ║
╠════════════════════╩══════════════════════════════════╩═══════════════════╣
║  CONNECTED ▸ anthropic  ·  Tokens: 4,821  ·  Cost: $0.0042  ·  MQ: 0.84  ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

**Visual style:** Pure black (`#000000`) background · Cyan (`#00f0ff`) accents · Green (`#00ff88`) status · Amber (`#ffb000`) warnings · CRT scanline effect

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Core language** | Rust, Tokio async runtime, Serde |
| **Terminal UI** | ratatui + crossterm |
| **Desktop GUI** | Tauri v2 + vanilla HTML/CSS/JS |
| **DataView server** | Axum HTTP + WebSocket |
| **Database** | SQLite via rusqlite (WAL mode) |
| **Python kernel** | Subprocess with JSON-line protocol |
| **LLM providers** | Anthropic native API + OpenAI-compatible |
| **Security** | SHA256 hashline, glob-based path ACLs |
| **Charts** | Plotly.js, DataTables.js (browser-side) |
| **Build** | Cargo workspace, LTO release profile (~10MB binary) |

---

## Repository Structure

```
Muthr_Code/
├── README.md                    ← This file
├── LICENSE                      ← MIT
├── config.example.toml          ← Configuration template (no zon refs)
├── manifest.yaml                ← Capability index
│
├── docs/
│   ├── ARCHITECTURE.md          ← Full module reference
│   ├── AGENTS.md                ← RALPH Loop, WEYLAND, 5 agents
│   ├── DATA_SCIENCE.md          ← Python kernel, DataView, rich outputs
│   ├── SKILLS.md                ← Skill system T1/T2/T3, TOML format
│   ├── SECURITY.md              ← Containment, autonomy, hashline
│   ├── MQ_SCORE.md              ← MQ scoring formula and tracking
│   ├── CONFIGURATION.md         ← Full annotated config reference
│   └── QUICKSTART.md            ← 5-minute setup guide
│
├── src/                         ← Module structure (no .rs code)
│   ├── STRUCTURE.md             ← All modules described
│   ├── agents/                  ← RALPH loop, intent gate, sub-agents, swarm
│   ├── orchestrator/            ← WEYLAND, MQ scorer, category router
│   ├── providers/               ← Anthropic, OpenAI-compatible
│   ├── tools/                   ← File, shell, search, Python, task-complete
│   ├── memory/                  ← SQLite 6-table schema
│   ├── containment/             ← Security guard
│   ├── skills/                  ← TOML skill registry
│   ├── context/                 ← Token tracker, compaction, file cache
│   └── ui/                      ← ratatui TUI, DataView server, BLACKOUT theme
│
├── frontend/
│   └── FRONTEND.md              ← BLACKOUT theme, 3-column layout, IPC
│
└── assets/
    └── ASSETS.md                ← Python kernel protocol, DataView spec
```

---

## Roadmap

- [x] Core Rust architecture — Cargo workspace, Tokio async
- [x] WEYLAND orchestration engine — 7-stage pipeline
- [x] RALPH Loop — agentic execution with max 25 iterations
- [x] 5 specialist agents — Commander, Scout, Builder, Fixer, Oracle
- [x] MQ Score — composite quality metric with SQLite persistence
- [x] BLACKOUT GUI — Tauri v2 native desktop app
- [x] ratatui TUI — full-featured terminal interface
- [x] Python kernel — persistent data science subprocess
- [x] DataView — browser-based Plotly/Pandas rendering panel
- [x] Skill system — hot-reload TOML, T1/T2/T3 tiers
- [x] Containment Guard — security, path ACLs, autonomy levels
- [x] Swarm mode — parallel multi-agent task decomposition
- [x] Council mode — multi-model consensus voting
- [ ] Public release — source code
- [ ] Linux native builds
- [ ] Windows support (partial)
- [ ] MuthrCode Cloud — hosted MQ score analytics

---

## About

**MUTHR_CODE** is built and maintained by [Obsidian Quantitative](https://obsidianquantitative.com) — a boutique agentic AI engineering and quantitative research firm based in Montecito, California.

**Contact:** [alex@obsidianquantitative.com](mailto:alex@obsidianquantitative.com)
**Website:** [obsidianquantitative.com](https://obsidianquantitative.com)
**MUTHR_ULACP:** [github.com/alexbernal0/Muthr_ULACP](https://github.com/alexbernal0/Muthr_ULACP)
**MUTHR_CLAW:** [github.com/alexbernal0/Muthr_Claw](https://github.com/alexbernal0/Muthr_Claw)

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

```
╔════════════════════════════════════════════════════════════════╗
║  M.O.T.H.E.R. ONLINE · WEYLAND ENGINE ACTIVE · MQ: NOMINAL    ║
║  "Stay organized. Deep simplicity. The best ability: delete."  ║
╚════════════════════════════════════════════════════════════════╝
```

`rust` `tauri` `ratatui` `agentic-ai` `coding-agent` `multi-agent` `llm-orchestration`
`opencode-alternative` `cursor-alternative` `claude-code-alternative` `anthropic` `ollama`
`local-llm` `data-science` `python-kernel` `plotly` `pandas` `ai-coding` `ai-swarm`
`langgraph-alternative` `terminal-ui` `native-app` `sqlite` `ai-security` `containment`
`quantitative-finance` `obsidian-quantitative` `muthr` `weyland` `ralph-loop` `mq-score`
`council-mode` `swarm-mode` `skill-system` `hot-reload` `toml-skills` `ai-quality-scoring`

</div>
