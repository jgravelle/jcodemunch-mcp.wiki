# Suite-Wide Tool Profile Config

Trim each munch down to a tier (core / standard / full) or a hand-picked subset so the full jcm + jdoc + jdata suite fits under tight tool-count caps.

## What

Google Antigravity and other agent runtimes cap the number of MCP tools an agent can see at 50. The full munch suite ships 81 + 60 + 35 = **176 tools** by default — over the cap by 3.5x. jcodemunch-mcp has had `tool_profile` + `disabled_tools` config since v1.78, but jdocmunch-mcp and jdatamunch-mcp shipped with no config knob at all, so users were forced to deactivate whole servers.

**jdocmunch-mcp v1.64.0 and jdatamunch-mcp v1.13.0 close that sibling-parity gap: every munch now supports both tiered tool sets and an explicit per-tool disable list, with the same shape and semantics across the suite.**

Companion fix in jcodemunch-mcp v1.108.8 (issue #298, reported by @kecsap): `jcodemunch_guide` now honors `disabled_tools` instead of being force-included. Documentation tools should never be undisableable.

---

## Why It Matters

### For everyone

If you use Antigravity, Codex, or any agent runtime with a tool-count limit, you can now run all three munches without one of them getting silently killed. Pick `core` on each, and the whole suite weighs in at about 40 tools.

### For engineers

| Munch | Version | Core | Standard | Full | Config surface |
|---|---|---|---|---|---|
| jcodemunch-mcp | 1.108.8 | 17 | 70 | 81 | `tool_profile` + `disabled_tools` in `.jcodemunch.jsonc` |
| jdocmunch-mcp | 1.64.0 | 13 | ~50 | 60 | `JDOCMUNCH_TOOL_PROFILE` + `JDOCMUNCH_DISABLED_TOOLS` env vars |
| jdatamunch-mcp | 1.13.0 | 10 | ~30 | 35 | `JDATAMUNCH_TOOL_PROFILE` + `JDATAMUNCH_DISABLED_TOOLS` env vars |
| **Suite (core)** | | **40** | | **176** | |

The asymmetry is deliberate. jcm has a full JSONC config layer with per-project overrides, descriptions, and the indexing settings it accumulated over 100+ minor releases. jdoc and jdata only needed the tool-list knobs, so they get env-var-only config — no JSONC parser ported, no per-project layering. If demand surfaces, env vars can become an override on top of a future JSONC layer without breaking the existing interface.

All three munches honor the same `_ALWAYS_PRESENT_TOOLS` / `_UNDISABLEABLE_TOOLS` split introduced by jcm v1.108.8:

- `_ALWAYS_PRESENT_TOOLS` survives tier filtering (so a one-line CLAUDE.md pointing at `*_guide` keeps working at any tier).
- `_UNDISABLEABLE_TOOLS` survives `disabled_tools` (runtime tier controls only — empty on jdoc/jdata).
- `jcodemunch_guide`, `jdocmunch_guide`, `jdatamunch_guide` are tier-survivors but **disable-honoring**. Documentation is not a control surface.

---

## How

### Usage

Antigravity recipe to fit under the 50-tool cap with all three munches active:

```jsonc
{
  "mcpServers": {
    "jcodemunch": {
      "command": "jcodemunch-mcp"
      // tool_profile: "core" in .jcodemunch.jsonc
    },
    "jdocmunch": {
      "command": "jdocmunch-mcp",
      "env": { "JDOCMUNCH_TOOL_PROFILE": "core" }
    },
    "jdatamunch": {
      "command": "jdatamunch-mcp",
      "env": { "JDATAMUNCH_TOOL_PROFILE": "core" }
    }
  }
}
```

Mix tier + per-tool disables when `core` is too tight:

```jsonc
"jdocmunch": {
  "env": {
    "JDOCMUNCH_TOOL_PROFILE": "standard",
    "JDOCMUNCH_DISABLED_TOOLS": "tune_weights,analyze_perf,check_embedding_drift"
  }
}
```

### What comes back

Filtering applies at both schema and call time. A client that cached the schema gets a clear error if it invokes a disabled tool:

```json
{
  "error": "Tool 'analyze_perf' is disabled via JDOCMUNCH_DISABLED_TOOLS. Remove it from the env var to re-enable."
}
```

`list_tools()` returns the filtered set, so most agents never see the disabled tools at all.

### Where the change lives

- `jdocmunch-mcp/src/jdocmunch_mcp/server.py` — `_TOOL_TIER_CORE` / `_TOOL_TIER_STANDARD` frozensets, `_filter_tools()` helper, `_all_tools()` refactor of the original `list_tools()` body, call-time guard in `call_tool()`.
- `jdocmunch-mcp/tests/test_tool_profile.py` — nine tests covering full / core / standard / invalid-profile / disabled / compose / call-time-rejection.
- `jdatamunch-mcp/src/jdatamunch_mcp/server.py` — same scaffolding with jData's tier curation.
- `jdatamunch-mcp/tests/test_tool_profile.py` — eight tests mirroring the jdoc set.
- `jcodemunch-mcp/src/jcodemunch_mcp/server.py` — v1.108.8 split `_ALWAYS_PRESENT_TOOLS` into two scopes so `jcodemunch_guide` honors `disabled_tools`.

---

## Connection to the jMRI Spec

jMRI v1.0 standardizes the request/response shape across retrieval MCPs; tool-budget management has been an implementation concern outside that scope. With three munches now sharing identical tier semantics and a documented core/standard/full ladder, the next jMRI revision can take a defensible position on minimum tool surfaces — what every conforming retrieval MCP must expose at `core` to claim spec compliance. The munches now provide a working reference.

---

_[jcodemunch-mcp on GitHub](https://github.com/jgravelle/jcodemunch-mcp) · 1500+ stars_
