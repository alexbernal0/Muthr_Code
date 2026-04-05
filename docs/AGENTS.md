# MUTHR_CODE — Agent Fleet & RALPH Loop

```
╔══════════════════════════════════════════════════════════════════════════╗
║  5 SPECIALIST AGENTS · WEYLAND ORCHESTRATION · RALPH LOOP EXECUTION     ║
╚══════════════════════════════════════════════════════════════════════════╝
```

---

## The WEYLAND Orchestration Engine

Every message flows through the **7-stage WEYLAND pipeline** before any agent touches it:

```
Stage 1: CLASSIFY   → Intent gate → Code/Explore/Fix/Question/DataScience/Deploy/Meta
Stage 2: GATE       → Autonomy check → supervised(confirm) / trusted(log) / autonomous(go)
Stage 3: ROUTE      → Category router → selects optimal model for this task type
Stage 4: ACTIVATE   → Skill registry → loads T1/T2/T3 skills that match this message
Stage 5: EXECUTE    → RALPH Loop → LLM → tool calls → loop (max 25 iterations)
Stage 6: SCORE      → MQ Scorer → accuracy × cost × speed × context_health
Stage 7: PERSIST    → SQLite → task_metrics table with full trace
```

---

## The RALPH Loop

**R**eason · **A**ct · **L**oop · **P**lan · **H**andle

The core agentic execution engine. Every task runs through RALPH regardless of which agent handles it.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    RALPH LOOP (max 25 iterations)                        │
│                                                                          │
│  context = [system_prompt + skill_injections + conversation + tools]    │
│                              │                                           │
│                     ┌────────▼────────┐                                 │
│                     │   LLM API Call   │ ←─ Provider: Anthropic/Ollama  │
│                     └────────┬─────────┘                                │
│                              │                                           │
│                    ┌─────────▼──────────┐                               │
│                    │   Tool calls in     │                               │
│                    │   response?         │                               │
│                    └──┬──────────────┬──┘                               │
│                    YES│              │NO                                 │
│                       ▼              ▼                                   │
│              ┌─────────────┐   ┌───────────┐                            │
│              │ Execute each│   │   DONE    │ ← Return RalphResult       │
│              │ tool call   │   └───────────┘                            │
│              └──────┬──────┘                                             │
│                     │                                                    │
│              ┌──────▼──────┐                                             │
│              │ __task_      │ YES → DONE                                 │
│              │ complete__?  │                                             │
│              └──────┬──────┘                                             │
│                    NO                                                    │
│                     │                                                    │
│              ┌──────▼──────┐                                             │
│              │ Append tool  │                                            │
│              │ results to   │                                            │
│              │ context      │                                            │
│              └──────┬──────┘                                             │
│                     └──────────────────────────────────────────────────→│
│                                                              LOOP        │
└─────────────────────────────────────────────────────────────────────────┘
```

**RalphResult** contains: `final_response`, `tool_call_count`, `tool_failure_count`, `llm_rounds`, `total_tokens`, `total_cost`, `duration_secs`, `compactions`.

---

## Intent Classification

The **Intent Gate** classifies every message before routing:

| Intent | Triggers | Routed To |
|--------|----------|-----------|
| `Code` | "implement", "write", "create function" | Builder (heavy) or Commander |
| `Explore` | "find", "show me", "where is", "what files" | Scout |
| `Fix` | "fix", "debug", "error", "failing test" | Fixer |
| `Question` | "why", "how does", "explain", "what is" | Oracle |
| `DataScience` | "dataframe", "plot", "analyze", "pandas" | Commander → Python kernel |
| `Deploy` | "build", "deploy", "release", "package" | Builder |
| `Meta` | "settings", "model", "clear", "status" | Commander → Command handler |

---

## 5 Specialist Agents

### Commander (M.O.T.H.E.R.)
**Default model:** `anthropic/claude-sonnet-4-20250514`

The primary orchestrator. Receives all user input directly, handles the full breadth of task types, coordinates sub-agent dispatch, and delivers the final synthesized response. If in doubt, Commander handles it.

**Excels at:** General coding tasks, data science, conversational Q&A, multi-step coordination

---

### Scout
**Default model:** `ollama/devstral`

Exploration specialist. Reads files, maps codebases, collects context. Sent ahead of Builder or Fixer to gather information before destructive/constructive operations begin.

**Excels at:** File discovery, codebase mapping, dependency analysis, research gathering
**Slash command:** `/scout <query>`

---

### Builder
**Default model:** `anthropic/claude-opus-4-20250514`

Heavy implementation agent. Multi-file changes, architecture implementation, complex refactors. Uses the most capable model. Expensive — WEYLAND routes here only for tasks that need it.

**Excels at:** Large refactors, new feature implementation, architecture work, complex rewrites

---

### Fixer
**Default model:** `ollama/devstral`

Surgical repair agent. Diagnosis first (reads error, finds cause), then minimal targeted fix. Intentionally uses a fast, cheap model — bug fixes should not require opus-level reasoning.

**Excels at:** Test failures, runtime errors, type errors, regression fixes, specific bug hunting

---

### Oracle
**Default model:** `anthropic/claude-opus-4-20250514`

Strategic intelligence. Architecture decisions, technology choices, design review, complex analysis. No tools — Oracle reasons from context only.

**Excels at:** "Should we use X or Y?", architecture review, security analysis, algorithmic design

---

## Swarm Mode

Parallel multi-agent task decomposition. WEYLAND decomposes a complex task into sub-tasks, assigns each to the appropriate agent, executes in parallel, and synthesizes results.

```bash
/swarm "Refactor the auth module, update all related tests, and update the README"
# WEYLAND decomposes:
#   Sub-task 1 → Builder: refactor auth module
#   Sub-task 2 → Fixer:   update tests  (parallel)
#   Sub-task 3 → Scout:   update README (parallel)
# All three run simultaneously. Results merged by Commander.
```

---

## Council Mode

Multi-model consensus voting for high-stakes architectural decisions.

```bash
/council "Should we use a message queue or direct API calls for inter-service communication?"
# All council models respond independently:
#   → claude-opus-4:     [full response]
#   → claude-sonnet-4:   [full response]
#   → devstral:          [full response]
# Commander synthesizes: consensus + dissenting views + recommendation
```

Configure council participants in `config.toml`:
```toml
[agents]
council = [
    "anthropic/claude-opus-4-20250514",
    "anthropic/claude-sonnet-4-20250514",
    "ollama/devstral",
]
```

---

## Sub-Agent Functions

Beyond the main 5 agents, WEYLAND exposes two sub-agent functions:

| Function | Description |
|----------|-------------|
| `scout_explore(path, query)` | Focused Scout run — returns structured exploration result |
| `council_vote(question, models)` | Multi-model vote — returns per-model responses + synthesis |

---

*Built by [Obsidian Quantitative](https://obsidianquantitative.com) · [alex@obsidianquantitative.com](mailto:alex@obsidianquantitative.com)*
