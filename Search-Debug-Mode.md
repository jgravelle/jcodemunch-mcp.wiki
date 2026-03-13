# Search Debug Mode: See Why Every Result Ranks

*First entry — jcodemunch-mcp wiki*

---

## What

When you search for a function or class in your codebase using `search_symbols`, you get a ranked list back. But until now, the ranking was a black box — you saw *what* ranked, not *why*.

**Debug mode opens that box.**

Pass `debug: true` to `search_symbols` and every result gains a `score_breakdown` — a plain-language accounting of exactly how many points each field contributed to its final score.

---

## Why It Matters

### For everyone

Imagine searching for "authenticate user" and getting a result you didn't expect at the top. With debug mode, you can see at a glance: *"this matched because the word 'authenticate' appeared in the signature and the docstring — but not in the name."* That either explains the ranking or tells you the symbol needs better documentation.

Ranking without explanation is a guess. Ranking with explanation is a tool.

### For engineers

Search quality is a feedback loop. You can't improve what you can't measure, and you can't measure what you can't see. This change exposes the nine scoring dimensions that drive every `search_symbols` result:

| Field | Points |
|---|---|
| `name_exact` — query matches the symbol name exactly | 20 |
| `name_contains` — query is a substring of the name | 10 |
| `name_word_overlap` — each query word found in the name | +5 each |
| `signature_phrase` — full query found in the signature | 8 |
| `signature_word_overlap` — each query word in the signature | +2 each |
| `summary_phrase` — full query found in the AI summary | 5 |
| `summary_word_overlap` — each query word in the summary | +1 each |
| `keywords` — each query word matches a stored keyword | +3 each |
| `docstring_word_overlap` — each query word in the docstring | +1 each |

`_meta` also gains `candidates_scored` — the total number of symbols that produced a non-zero score before `max_results` truncation. This tells you how selective (or broad) a query actually was.

Zero overhead when `debug` is omitted or `false`. It is `false` by default.

---

## How

### Usage

```json
{
  "repo": "owner/myrepo",
  "query": "parse request",
  "debug": true
}
```

### What comes back

Each result includes a `score_breakdown` alongside the normal fields:

```json
{
  "name": "parse_request_body",
  "score": 27,
  "score_breakdown": {
    "name_exact": 0,
    "name_contains": 10,
    "name_word_overlap": 10,
    "signature_phrase": 0,
    "signature_word_overlap": 4,
    "summary_phrase": 0,
    "summary_word_overlap": 2,
    "keywords": 0,
    "docstring_word_overlap": 1
  }
}
```

And `_meta` gains:

```json
"candidates_scored": 14
```

### Where the change lives

Two files changed in this release:

- **`tools/search_symbols.py`** — `debug` parameter, `_score_breakdown()` helper, `candidates_scored` in meta
- **`server.py`** — `debug` added to the MCP tool schema so any MCP client can discover and use it

---

## Connection to the jMRI Spec

jcodemunch-mcp implements the [jMRI v1.0 retrieval spec](https://github.com/jgravelle/mcp-retrieval-spec). One of its core principles is **transparency**: a compliant tool should not be a black box. Debug mode is the first explicit step toward making `search_symbols` a fully inspectable, auditable retrieval tool — consistent with what any spec-grade implementation should offer.

Future work builds on this foundation: per-query scoring weights, relevance feedback, and a benchmark harness that uses these breakdowns to measure ranking quality against a ground-truth corpus.

---

*[jcodemunch-mcp on GitHub](https://github.com/jgravelle/jcodemunch-mcp) · 900+ stars*
