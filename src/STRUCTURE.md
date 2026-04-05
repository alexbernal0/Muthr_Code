# MUTHR_CODE — Source Structure Reference

All modules are in the `muthrcode` Rust crate. The GUI bridge is in `muthrcode-gui` (Tauri v2).

---

## Core Modules (`src/`)

### `main.rs` — CLI Entry Point
Parses CLI arguments via `clap`: `--config`, `--work-dir`, `--no-tui`, `--gui`. Initializes the Tokio runtime, loads `MuthrConfig`, builds the provider registry, creates the orchestrator, and launches either the TUI or hands control to Tauri.

### `lib.rs` — Public API
Re-exports all public module interfaces. Entry point for the Tauri GUI bridge (`muthrcode-gui`) to access the core library without duplicating imports.

---

### `config/` — Configuration

| File | Purpose |
|------|---------|
| `mod.rs` | `MuthrConfig::load(path)` — TOML parser with `~` expansion and `$ENV_VAR` substitution |
| `types.rs` | All config types: `AutonomyLevel`, `ProviderConfig`, `ModelConfig`, `AgentsConfig`, `CategoriesConfig`, `AutoskillsConfig`, `ContextConfig`, `ContainmentConfig` |

The config loader: parses TOML → expands home directories → substitutes environment variables → validates required fields → returns `MuthrConfig`.

---

### `providers/` — LLM Abstraction

| File | Purpose |
|------|---------|
| `mod.rs` | `LlmProvider` trait with `chat_complete()`, `ProviderRegistry`, `LlmResponse`, `ToolCall` |
| `anthropic.rs` | Anthropic Messages API — `anthropic-version: 2023-06-01`, native tool use |
| `openai_compatible.rs` | Any `/chat/completions` endpoint — Ollama, xAI, vLLM, local servers |

`ProviderRegistry::resolve_model("anthropic/claude-sonnet")` returns `(&provider, "claude-sonnet")`. All providers return `LlmResponse` with unified fields.

---

### `agents/` — Agent Execution

| File | Purpose |
|------|---------|
| `mod.rs` | `AgentRole` enum (Commander/Scout/Builder/Fixer/Oracle), `AgentMessage`, `AgentContext` |
| `ralph_loop.rs` | `run_ralph_loop()` — core iterative execution engine (max 25 iterations) |
| `intent_gate.rs` | `Intent` enum, `classify_intent()`, `gate_check()` against autonomy level |
| `sub_agents.rs` | `run_sub_agent()`, `scout_explore()`, `council_vote()` |

---

### `tools/` — Tool Implementations

| File | Tool(s) | Description |
|------|---------|-------------|
| `mod.rs` | `Tool` trait, `ToolRegistry` | Registration, dispatch, JSON Schema generation |
| `file_tools.rs` | ReadFile, WriteFile, ListDirectory, SearchReplace | All containment-checked before execution |
| `shell.rs` | ShellTool | Command execution with 30s timeout, containment pre-check |
| `search.rs` | SearchTool | Regex content search with glob filtering |
| `task_complete.rs` | TaskCompleteTool | Signals RALPH loop termination |
| `python_execute.rs` | PythonExecuteTool | Manages persistent Python subprocess, routes rich output to DataView |
| `url_fetch.rs` | UrlFetchTool | HTTP GET with content extraction |
| `web_search.rs` | WebSearchTool | Search API integration |
| `rtk_filter.rs` | RtkFilterTool | Output truncation and filtering |

---

### `orchestrator/` — WEYLAND Engine

| File | Purpose |
|------|---------|
| `mod.rs` | `Orchestrator` (WEYLAND) — `process_message()` 7-stage pipeline |
| `zq_scorer.rs` | `MqScorer`, `MqScore`, `TaskMetrics` — composite quality scoring |
| `category_router.rs` | `CategoryRouter`, `RouteDecision` — intent-to-model routing |
| `swarm.rs` | `SwarmCoordinator` — parallel multi-agent task decomposition |

---

### `context/` — Token Management

| File | Purpose |
|------|---------|
| `mod.rs` | `ContextManager` — compaction trigger, compaction execution, phase-aware tool filtering |
| `token_tracker.rs` | `TokenTracker` — per-model input/output/cost tracking |
| `file_cache.rs` | `FileCache` — LRU cache with file-watcher invalidation |

Compaction: when usage crosses `compact_trigger_pct` (70%), older messages are summarized keeping `hot_turns` (4) most recent turns verbatim. Target is `compact_target_pct` (40%).

---

### `memory/` — SQLite Persistence

6-table SQLite database at `~/.config/muthrcode/muthrcode.db` (WAL mode):

| Table | Purpose |
|-------|---------|
| `sessions` | Session tracking with project path |
| `messages` | Full conversation history with token/cost metadata |
| `learnings` | Persistent lessons learned across sessions |
| `task_metrics` | Per-task MQ scores, tool stats, timing |
| `harness_versions` | Version checkpoints with config/prompt hashes |
| `shared_memory` | Key-value store for cross-session shared context |

---

### `containment/` — Security Guard

| Method | Checks |
|--------|--------|
| `check_path(path)` | Forbidden glob patterns + project boundary enforcement |
| `check_command(cmd)` | Dangerous shell patterns blocked unconditionally |
| `is_within_project(path)` | Whether path is under current working directory |

Autonomy-aware: supervised = strict, trusted = relaxed (logs), autonomous = allows + logs.

---

### `skills/` — Skill Registry

TOML skill files in `skills_dir`. Each skill: `name`, `description`, `tier` (T1/T2/T3), `trigger` (regex), `prompt_injection` (text injected to system prompt).

`SkillRegistry::match_skills(message)` — returns skills whose trigger regex matches the message. `scan_and_reload()` — hot reload from disk without restart (called by autoskills heartbeat every 300s).

---

### `ui/` — TUI & Infrastructure

| File | Purpose |
|------|---------|
| `app.rs` | Main TUI event loop, key handling, draw dispatch (largest file — ~85K) |
| `layout.rs` | 3-column layout: [sidebar] [chat] [data panel] |
| `widgets.rs` | Individual draw functions: header, sidebar sections, chat messages, input area, status bar |
| `theme.rs` | BLACKOUT color constants — `#000000` bg, cyan `#00f0ff`, green `#00ff88`, amber `#ffb000` |
| `bridge.rs` | Async `UiEvent` channel between orchestrator and UI |
| `bootup.rs` | Animated M.O.T.H.E.R. ASCII boot sequence |
| `data_panel.rs` | Right-side TUI panel: DataFrame summary, MQ gauge, sparkline |
| `dataview_server.rs` | Axum HTTP + WebSocket server for browser DataView on port 8765 |
| `sounds.rs` | Sound effect stubs (future: macOS afplay integration) |

---

## GUI Bridge (`src-tauri/`)

### `src/main.rs`
Tauri builder: registers all 11 IPC commands, initializes shared `AppState` (Mutex-wrapped), configures plugins.

### `src/commands.rs`
11 Tauri IPC commands accessible from the frontend:

| Command | Description |
|---------|-------------|
| `initialize` | Boot sequence — loads config, connects providers, starts kernel |
| `send_message` | Send user message through WEYLAND pipeline |
| `get_config` | Return current MuthrConfig as JSON |
| `get_sidebar_data` | All 15 sidebar sections with live data |
| `get_chat_messages` | Full conversation history |
| `execute_command` | Run slash command |
| `get_mq_score` | Current and historical MQ scores |
| `toggle_data_panel` | Switch right panel between DataView and Files |
| `get_data_panel_cells` | Rich output cells for DataView |
| `get_boot_status` | Boot sequence progress for boot screen |
| `get_project_files` | File tree for Files panel |

---

## Frontend (`frontend/`)

| File | Lines | Contents |
|------|-------|----------|
| `index.html` | 151 | Boot screen + 3-column app layout + status bar |
| `styles.css` | 829 | Full BLACKOUT theme — flexbox, sidebar, chat, file tree, CRT scanline |
| `app.js` | 649 | Tauri IPC bridge, boot sequence, sidebar toggle, chat rendering, file tree |
| `workspace.js` | ~600 | Workspace management, session state |
| `workspace.css` | ~400 | Workspace styles |
| `commander.html` | ~200 | Commander terminal view |

---

## Assets (`assets/`)

| File | Purpose |
|------|---------|
| `muthr_runner.py` | Persistent Python kernel — JSON-line protocol, rich output capture (Plotly, Pandas, Matplotlib, Seaborn) |
| `dataview.html` | Browser DataView panel — embedded at compile time via `include_str!()` — Plotly.js, DataTables.js |

---

*Built by [Obsidian Quantitative](https://obsidianquantitative.com)*
