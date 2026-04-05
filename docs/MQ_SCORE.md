# MUTHR_CODE — MQ Scoring System

```
╔══════════════════════════════════════════════════════════════════════════╗
║  MUTHR QUALITY (MQ) · COMPOSITE AGENT PERFORMANCE SCORING               ║
╚══════════════════════════════════════════════════════════════════════════╝
```

**MQ Score** (MUTHR Quality) is a composite 0.0–1.0 performance metric computed after every task. It quantifies how well the agent performed on accuracy, cost efficiency, execution speed, and context hygiene — giving you an objective, trackable view of agent quality over time.

---

## Formula

```
MQ = (w_a × accuracy) + (w_c × cost_efficiency) + (w_s × speed) + (w_x × context_health)

Default weights:
  w_a = 0.40   (accuracy — most important)
  w_c = 0.20   (cost efficiency)
  w_s = 0.20   (speed)
  w_x = 0.20   (context health)
```

---

## Components

### Accuracy (weight: 0.40)

```
accuracy = completion_rate × (1 − tool_failure_rate)

Where:
  completion_rate    = tasks completed without abort / total tasks attempted
  tool_failure_rate  = tool_failures / total_tool_calls
```

High accuracy means: the agent finished what it started, and its tools succeeded.

---

### Cost Efficiency (weight: 0.20)

```
cost_efficiency = 1 − (actual_cost_usd / budget_ceiling_usd)
                  [clamped to 0.0 – 1.0]
```

High cost efficiency means: the agent achieved the result without burning excessive tokens. Rewards use of cheaper models (devstral vs opus) where appropriate.

---

### Speed (weight: 0.20)

```
speed = 1 − (elapsed_seconds / time_ceiling_seconds)
        [clamped to 0.0 – 1.0]
```

High speed means: the task completed well within the expected time window. Rewards efficient tool use and minimal unnecessary iterations.

---

### Context Health (weight: 0.20)

```
context_health = (1 − compactions/max_compactions) × (1 − waste_ratio)

Where:
  compactions     = number of context compactions triggered during the task
  waste_ratio     = tokens in repeated/redundant content / total tokens
```

High context health means: the agent managed its context window well — didn't need to compact repeatedly and didn't waste tokens on noise.

---

## MQ Score Ranges

| Range | Meaning |
|-------|---------|
| 0.90 – 1.00 | Exceptional — ideal execution |
| 0.75 – 0.89 | Good — standard high-quality session |
| 0.60 – 0.74 | Acceptable — minor inefficiencies |
| 0.40 – 0.59 | Below average — tool failures or context issues |
| 0.00 – 0.39 | Poor — significant problems |

---

## Storage & Tracking

Every task's MQ score is persisted to the `task_metrics` SQLite table:

| Column | Type | Description |
|--------|------|-------------|
| `task_id` | TEXT | Unique task identifier |
| `session_id` | TEXT | Parent session |
| `description` | TEXT | Task summary |
| `mq_score` | REAL | 0.0 – 1.0 composite score |
| `zq_accuracy` | REAL | Accuracy component |
| `zq_cost` | REAL | Cost efficiency component |
| `zq_speed` | REAL | Speed component |
| `zq_context` | REAL | Context health component |
| `llm_rounds` | INTEGER | Total RALPH loop iterations |
| `tool_calls` | INTEGER | Total tool invocations |
| `tool_failures` | INTEGER | Failed tool calls |
| `compactions` | INTEGER | Context compactions triggered |
| `cost` | REAL | USD cost of task |
| `duration_secs` | REAL | Wall time |
| `model` | TEXT | Primary model used |

---

## MQ Dashboard

The sidebar displays:
- **Live MQ gauge** — current task score (0-100%)
- **Session average** — mean MQ for this session
- **Trend sparkline** — last 10 tasks as a mini chart
- **Per-component breakdown** — tap `/mq` for full detail

The right DataView panel shows the full **MQ Dashboard** with:
- Historical task scores chart (Plotly)
- Per-model score breakdown
- Cost vs quality scatter plot
- Context health trend

---

## Using MQ to Improve

High MQ drift over time signals:
- **Low accuracy** → Tool definitions may be ambiguous; task descriptions need more specificity
- **Low cost** → WEYLAND may be over-routing to expensive models; tune `[categories]` in config
- **Low speed** → Tasks may be under-scoped; consider breaking into sub-tasks with `/swarm`
- **Low context health** → Compaction triggering too often; reduce `compact_trigger_pct` or use `/compact` proactively

---

```
/mq       ← Show current MQ breakdown in chat
/health   ← Full system health including MQ trend
```

---

*Built by [Obsidian Quantitative](https://obsidianquantitative.com) · [alex@obsidianquantitative.com](mailto:alex@obsidianquantitative.com)*
