# Tokenizer-True Benchmark Harness

Reproducible, real-tokenizer evidence that replaces a rough bytes/4 proxy with honest, publishable numbers.

## What

jcodemunch-mcp has always tracked "tokens saved" using a `(raw_bytes - response_bytes) / 4` estimate -- a fast, consistent internal yardstick, but not proof. The benchmark harness closes that gap. **It measures actual token counts using `tiktoken cl100k_base` across five standard queries on three real-world repos, and compares the jcodemunch retrieval workflow directly against an open-every-file baseline.**

Results across 15 task-runs (expressjs/express, fastapi/fastapi, gin-gonic/gin):

| Repo | Avg reduction | Ratio |
|------|----------:|------:|
| expressjs/express | 98.4% | 129.7x |
| fastapi/fastapi | 92.7% | 49.5x |
| gin-gonic/gin | 98.0% | 50.7x |
| **Grand total** | **95.0%** | **20.2x** |

The fastapi "router route handler" query is the honest worst-case at 79.7% -- a large handler body gets fetched in full. That's the floor, not hidden.

---

## Why It Matters

### For everyone

Ask yourself how much it costs an AI agent to read every file in a codebase before answering a question. The harness measures that cost vs. what jcodemunch actually spends -- with a real tokenizer, on real repos, on real queries. The answer is roughly 20 times fewer tokens on average.

### For engineers

| Dimension | Detail |
|-----------|--------|
| Tokenizer | `tiktoken` `cl100k_base` -- matches GPT-4 family and is a conservative proxy for Claude |
| Baseline | All raw source files concatenated (minimum cost for any "read everything first" strategy) |
| jMunch workflow | `search_symbols` (top 5) + `get_symbol` x 3 for the top hits |
| Repos | `expressjs/express` (34 files, 117 symbols), `fastapi/fastapi` (156 files, 1,359 symbols), `gin-gonic/gin` (40 files, 805 symbols) |
| Task queries | `router route handler`, `middleware`, `error exception`, `request response`, `context bind` |
| Output | Markdown table (per-task + per-repo summary + grand summary) + optional JSON dump |

---

## How

### Usage

```bash
# Run against all three canonical repos (must already be indexed):
python benchmarks/harness/run_benchmark.py

# Single repo:
python benchmarks/harness/run_benchmark.py fastapi/fastapi

# Save results:
python benchmarks/harness/run_benchmark.py --out results.md --json results.json
```

Repos must be indexed first:
```bash
jcodemunch index_repo expressjs/express
```

### What comes back

```
jcodemunch-mcp benchmark harness  |  tokenizer: cl100k_base
Repos: expressjs/express, fastapi/fastapi, gin-gonic/gin
Tasks: 5 queries x 3 repos = 15 measurements

  benchmarking expressjs/express ... done (0.3s)  avg reduction 98.4%
  benchmarking fastapi/fastapi   ... done (1.8s)  avg reduction 92.7%
  benchmarking gin-gonic/gin     ... done (1.2s)  avg reduction 98.0%

## Grand Summary

| | Tokens |
|--|-------:|
| Baseline total (15 task-runs) | 1,865,210 |
| jMunch total                  |    92,515 |
| Reduction                     |    95.0%  |
| Ratio                         |    20.2x  |
```

Each repo section also includes a collapsible detail table showing search tokens, fetch tokens, hits fetched, and search latency per query.

### Where the change lives

- `benchmarks/harness/run_benchmark.py` -- standalone CLI harness; imports jcodemunch tools directly, no server needed
- `benchmarks/harness/results_latest.md` -- snapshot of results from the canonical three repos

---

## Connection to the jMRI Spec

The jMRI spec's core claim is that a `search -> retrieve` pattern is structurally more token-efficient than "read everything." This harness operationalizes that claim: it defines the canonical measurement methodology (tokenizer, workflow, baseline, task corpus) that future jMRI implementations can benchmark against, creating a shared, comparable standard across retrieval tools.

---

_[jcodemunch-mcp on GitHub](https://github.com/jgravelle/jcodemunch-mcp) · 900+ stars_
