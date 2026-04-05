# MUTHR_CODE — Quickstart Guide

```
╔══════════════════════════════════════════════════════════════════════════╗
║   M.O.T.H.E.R. INITIALIZING · PLEASE STAND BY                           ║
╚══════════════════════════════════════════════════════════════════════════╝
```

Get MUTHR_CODE running in under 5 minutes.

---

## Prerequisites

| Requirement | Version | Install |
|-------------|---------|---------|
| Rust | 1.75+ | [rustup.rs](https://rustup.rs) |
| Python | 3.10+ | [python.org](https://python.org) |
| Ollama (optional) | Latest | [ollama.com](https://ollama.com) |
| Git | 2.0+ | [git-scm.com](https://git-scm.com) |

> Node.js is **not required** — the frontend is vanilla HTML/CSS/JS.

---

## Step 1 — Clone

```bash
git clone https://github.com/alexbernal0/Muthr_Code.git
cd Muthr_Code
```

---

## Step 2 — Configure

```bash
mkdir -p ~/.config/muthrcode
cp config.example.toml ~/.config/muthrcode/config.toml
```

Edit `~/.config/muthrcode/config.toml`:

```toml
[providers.anthropic]
type = "anthropic"
api_key = "sk-ant-your-key"    # or: export ANTHROPIC_API_KEY=...

[agents]
commander = "anthropic/claude-sonnet-4-20250514"
```

---

## Step 3a — Run the TUI

```bash
cargo run
```

The terminal UI (ratatui) starts immediately. No build step required for development.

---

## Step 3b — Run the Native GUI (macOS)

```bash
# Build the .app bundle
cargo tauri build

# Launch
open target/release/bundle/macos/MuthrCode.app

# Or in development mode (hot reload)
cargo tauri dev
```

---

## Step 4 — Verify Boot

At boot you should see:
```
M.O.T.H.E.R. ONLINE
✓ Providers: anthropic [connected]
✓ Database: ~/.config/muthrcode/muthrcode.db [opened]
✓ Skills: 14 T1 loaded
✓ Containment: supervised mode active
✓ Python kernel: connected
✓ WEYLAND orchestrator: ready

INTERFACE ACTIVE. ALL SYSTEMS NOMINAL.
Awaiting directive.
```

---

## Step 5 — First Task

Type anything in the chat:
```
> analyze this Python file for performance issues
```

WEYLAND will classify the intent, route to the appropriate agent, and execute via RALPH Loop.

---

## Optional: Local Models with Ollama

```bash
# Install Ollama
brew install ollama   # macOS

# Pull models
ollama pull devstral       # Fast, capable coding model
ollama pull qwen2.5-coder  # Alternative

# Add to config
[providers.ollama]
type     = "openai_compatible"
base_url = "http://localhost:11434/v1"
api_key  = "ollama"
```

---

## Key Paths

| Path | Purpose |
|------|---------|
| `~/.config/muthrcode/config.toml` | Main configuration |
| `~/.config/muthrcode/muthrcode.db` | SQLite database (sessions, MQ scores, learnings) |
| `~/.config/muthrcode/skills/` | Hot-reload skill TOML files |
| `target/release/zon` | TUI binary |
| `target/release/bundle/macos/MuthrCode.app` | macOS app bundle |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `cargo: command not found` | Install Rust via rustup.rs |
| API key invalid | Check `$ANTHROPIC_API_KEY` in shell |
| Python kernel failed | Ensure Python 3.10+ is on PATH |
| Ollama timeout | Run `ollama serve` first |
| Build fails (Tauri) | `cargo install tauri-cli` |
| Database locked | Kill any other running instances |

---

*Built by [Obsidian Quantitative](https://obsidianquantitative.com) · [alex@obsidianquantitative.com](mailto:alex@obsidianquantitative.com)*
