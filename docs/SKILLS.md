# MUTHR_CODE — Skill System

```
╔══════════════════════════════════════════════════════════════════════════╗
║  HOT-RELOAD TOML SKILLS · T1/T2/T3 TIERS · AUTOSKILLS HEARTBEAT        ║
╚══════════════════════════════════════════════════════════════════════════╝
```

Skills are hot-reloadable TOML files that inject domain-specific context into the agent's system prompt when triggered. They are the primary mechanism for extending MUTHR_CODE without code changes.

---

## Skill File Format

```toml
# ~/.config/muthrcode/skills/my-skill.toml

name        = "my-skill"
description = "Brief description of what this skill adds"
tier        = "T1"                          # T1 | T2 | T3
trigger     = "keyword|pattern|regex"       # Matched against user messages
prompt_injection = """
This is injected into the system prompt when the trigger matches.
Write clear, specific instructions here.
No limit on length — be thorough.
"""
```

---

## Tier System

| Tier | Load Behavior | Max Count | Use For |
|------|--------------|-----------|---------|
| **T1** | Always loaded at session start | 14 | Critical domain context, always-needed rules |
| **T2** | Loaded when trigger matches | 8 | Specialized tools, domain-specific patterns |
| **T3** | Loaded only on explicit `/skills load <name>` | Unlimited | Heavy reference material, large injections |

**T1 skills** are the foundation — they shape every interaction. Keep them focused and concise.
**T2 skills** activate on demand — they add depth when relevant without polluting every session.
**T3 skills** are on-demand reference material — loaded explicitly when you need them.

---

## Skill Discovery (Autoskills)

The autoskills heartbeat scans `skills_dir` every 300 seconds for new or modified `.toml` files. No restart required.

```toml
[autoskills]
enabled            = true
heartbeat_interval = 300    # seconds
scan_dirs          = ["~/.config/muthrcode/skills"]
```

The `/skills` command shows current state:
```
/skills
→ T1 (14 loaded): code-review, security-scan, python-patterns, ...
→ T2 (8 ready):   quantitative-research, options-analysis, ...
→ T3 (3 available): full-style-guide, api-reference, ...
```

---

## Example Skills

### Quantitative Research (T1)

```toml
name    = "quantitative-research"
tier    = "T1"
trigger = "backtest|factor|signal|returns|alpha|portfolio|strategy"
prompt_injection = """
You are working on quantitative finance code.
Standards:
  - Use vectorized operations (pandas/numpy) — never Python loops over rows
  - Validate data quality before any computation (check for NaN, inf, zero prices)
  - NEVER look ahead in time-series — no future data in features
  - Use log returns for financial math unless specified otherwise
  - Validate backtest assumptions: transaction costs, slippage, liquidity
  - Always check for look-ahead bias when building features
"""
```

### Code Review (T1)

```toml
name    = "code-review"
tier    = "T1"
trigger = "review|audit|check|analyze"
prompt_injection = """
When reviewing code:
  1. Security first: credential exposure, injection vulnerabilities, unsafe operations
  2. Logic correctness: edge cases, error handling, off-by-one
  3. Performance: O(n²) patterns, unnecessary allocations, blocking calls
  4. Maintainability: naming, documentation, test coverage
  Return findings as: [CRITICAL] / [HIGH] / [MEDIUM] / [LOW] / [INFO]
"""
```

### Data Science (T2)

```toml
name    = "data-science-patterns"
tier    = "T2"
trigger = "dataframe|pandas|numpy|sklearn|model|predict|feature"
prompt_injection = """
Data science standards:
  - Validate schema before processing: check dtypes, null counts, value ranges
  - Use display(df) to render DataFrames in DataView
  - Use fig.show() for Plotly — it renders interactively in DataView
  - Split train/test BEFORE any feature engineering (prevent leakage)
  - Log all hyperparameters and metrics for reproducibility
"""
```

---

## Skill Directory Layout

```
~/.config/muthrcode/skills/
├── code-review.toml          ← T1: Always-on code quality
├── security-scan.toml        ← T1: Security pattern recognition
├── python-patterns.toml      ← T1: Python best practices
├── quantitative-research.toml ← T1 (OBQ): Quant finance standards
├── data-science.toml         ← T2: Pandas/ML patterns (trigger-activated)
├── options-analysis.toml     ← T2: Options-specific patterns
└── api-reference.toml        ← T3: Heavy reference (explicit load only)
```

---

## Slash Commands

```
/skills              → List all skills by tier with status
/skills load <name>  → Manually load a T3 skill
/skills unload <name>→ Unload a skill from current session
/skills reload       → Force rescan and reload all skills
```

---

*Built by [Obsidian Quantitative](https://obsidianquantitative.com) · [alex@obsidianquantitative.com](mailto:alex@obsidianquantitative.com)*
