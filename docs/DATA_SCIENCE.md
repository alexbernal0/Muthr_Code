# MUTHR_CODE — Data Science Mode

```
╔══════════════════════════════════════════════════════════════════════════╗
║  PYTHON KERNEL · DATAVIEW · RICH OUTPUT RENDERING                        ║
║  Plotly · Pandas · Matplotlib · Seaborn · DataTables                    ║
╚══════════════════════════════════════════════════════════════════════════╝
```

MUTHR_CODE ships a persistent Python kernel and browser-based DataView panel. Together they give you a Jupyter-like data science environment inside an AI coding agent — so you can ask MUTHR_CODE to write and execute data analysis code, see the results rendered as interactive charts, and continue the conversation with full context of what was computed.

---

## Python Kernel

A persistent Python subprocess (`muthr_runner.py`) communicates with the Rust backend via JSON-line protocol on stdin/stdout.

**Key properties:**
- **Persistent namespace** — variables survive across executions (Jupyter semantics)
- **Rich output capture** — Plotly figures, DataFrames, images, HTML all captured and routed
- **Automatic display** — `display(df)` and `fig.show()` are intercepted and routed to DataView
- **Error isolation** — exceptions are caught, returned as `error` output type, don't kill the kernel
- **Session-scoped** — one kernel per MUTHR_CODE session

---

## Rich Output Types

| Output Type | Trigger | Rendered In |
|-------------|---------|-------------|
| `plotly` | `fig.show()` or `display(fig)` where `fig` is a Plotly figure | DataView — interactive chart |
| `datatable` | `display(df)` on a pandas DataFrame | DataView — sortable, searchable grid |
| `image` | Matplotlib `fig.savefig()` hook | DataView — PNG image |
| `html` | DataFrames >5000 rows auto-converted | DataView — HTML with DataTables.js |
| `text` | `print()` or string evaluation result | Chat + DataView text panel |
| `error` | Any Python exception | Chat — traceback + line number |

---

## DataView Browser Panel

A browser-based rich output renderer running on `localhost:8765`.

| Spec | Value |
|------|-------|
| Server | Axum HTTP + WebSocket |
| Port | 8765 (fallback: 8766–8775) |
| HTTP | Serves embedded `dataview.html` |
| WS endpoint | `/ws` — fan-out broadcast to all tabs |
| History | New clients receive full history replay |
| Launch | Auto-opens browser tab on first rich output |

### DataView Layout

```
╔══════════════════════════════════════════════════════════════════════════╗
║  MUTHR DATAVIEW · localhost:8765                                         ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║  ┌─ [Plotly] Factor Score Heatmap — 2026-Q1 ──────────────────────────┐ ║
║  │  [interactive Plotly chart with zoom, hover, download]              │ ║
║  └────────────────────────────────────────────────────────────────────┘ ║
║                                                                          ║
║  ┌─ [DataFrame] signals_df — 15,432 rows × 24 columns ───────────────┐ ║
║  │  [DataTables.js grid: sortable, searchable, paginated]             │ ║
║  └────────────────────────────────────────────────────────────────────┘ ║
║                                                                          ║
║  ┌─ [MQ Dashboard] ───────────────────────────────────────────────────┐ ║
║  │  MQ: 0.847 · Cost: $0.0042 · Tokens: 4,821 · Rounds: 3            │ ║
║  └────────────────────────────────────────────────────────────────────┘ ║
╚══════════════════════════════════════════════════════════════════════════╝
```

---

## JSON-Line Protocol

The Rust backend and Python kernel communicate via JSON lines on stdin/stdout:

**Request (Rust → Python):**
```json
{"code": "import pandas as pd\ndf = pd.DataFrame({'a': [1,2,3]})\ndisplay(df)"}
```

**Response (Python → Rust):**
```json
{
  "stdout": "",
  "stderr": "",
  "error": null,
  "outputs": [
    {
      "type": "datatable",
      "data": {
        "columns": ["a"],
        "rows": [[1], [2], [3]],
        "shape": [3, 1]
      }
    }
  ],
  "variables": 3
}
```

The `variables` field reflects current namespace size (Jupyter cell semantics).

---

## Supported Libraries

The kernel supports any Python library available in the environment. Tested with:

| Library | Output Type | Use Case |
|---------|-------------|----------|
| pandas | `datatable` | DataFrames, time series |
| plotly | `plotly` | Interactive charts |
| matplotlib | `image` | Static charts |
| seaborn | `image` | Statistical visualization |
| numpy | `text` | Array computation |
| scipy | `text` | Statistical analysis |
| sklearn | `text` | Machine learning |
| vectorbt | `plotly` | Quantitative backtesting |

---

## Data Science Examples

```python
# Quantitative finance — factor analysis
import pandas as pd
import plotly.express as px

df = pd.read_parquet("signals.parquet")
fig = px.heatmap(df.corr(), title="Factor Correlation Matrix")
fig.show()   # → DataView interactive chart

# Machine learning
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier()
model.fit(X_train, y_train)
print(f"Accuracy: {model.score(X_test, y_test):.3f}")  # → chat output

# Large dataset
df = pd.read_csv("large_dataset.csv")   # 50,000 rows
display(df)   # → auto-converts to HTML DataTable (>5000 rows)
```

---

## TUI Data Panel

The right-side TUI panel (inside ratatui) also shows data outputs:

- **DataFrame summary** — shape, dtypes, head(5)
- **MQ gauge** — live bar chart (ratatui Gauge widget)
- **MQ sparkline** — last 10 tasks as ASCII sparkline
- **Variable tracker** — current kernel namespace variable count

---

*Built by [Obsidian Quantitative](https://obsidianquantitative.com) · [alex@obsidianquantitative.com](mailto:alex@obsidianquantitative.com)*
