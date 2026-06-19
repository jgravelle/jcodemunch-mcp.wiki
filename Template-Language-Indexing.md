# Template-Language Indexing

Index the real source symbols inside templating-engine files like `user.ts.j2`, where TypeScript (or Python, or any supported language) lives under a Jinja2 or Twig wrapper.

## What

A file named `name.<underlying-ext>.<engine-ext>` (a Jinja2 template of TypeScript `user.ts.j2`, Jinja of Python `service.py.jinja`, or a Twig template of TypeScript `widget.ts.twig`) carries real source symbols (functions, classes, interfaces, imports) inside the template body. Until now those files were dropped at discovery as `wrong_extension`, so every symbol inside them was invisible to the index. jCodeMunch now recognizes them: it masks the engine constructs while preserving byte offsets and line numbers, then re-parses the body as its underlying language. **The symbols, signatures, imports, and exact line and byte positions all come back correct, because the mask never moves anything.**

---

## Why It Matters

### For everyone

If your project generates code from templates (scaffolding, codegen, infrastructure-as-code), those template files used to be a blind spot. Search and "go to definition" simply didn't see the code inside them. Now a `user.ts.j2` template shows up in your results just like a plain `.ts` file would, so nothing in your repo hides from the index anymore.

### For engineers

The underlying language is inferred from the middle extension, so every language jCodeMunch already supports works as the template body with zero per-language work.

| Dimension | Behavior |
| --- | --- |
| Engines | Jinja2 (`.j2`, `.jinja`, `.jinja2`) and Twig (`.twig`) |
| Underlying language | Inferred from the middle extension (`foo.ts.j2` → `typescript`); any supported language works |
| Masking | Each engine hole (`{{ }}` / `{% %}` / `{# #}`) is replaced with a same-length `_` filler; newlines preserved, so byte offsets and line numbers are unchanged |
| Engine directives | `{% macro %}` and `{% block %}` definitions are surfaced as their own symbols |
| Discovery guard | The extension resolver only ever turns an unresolved path into a language; it can never re-resolve a `.d.ts` / `.test.ts` / `.blade.php` that already matched |
| Bare templates | `report.j2` (no underlying-language extension) is skipped; there is nothing to parse as source |
| Index impact | Purely additive (previously-skipped files only add symbols); no `INDEX_VERSION` bump, so a re-index picks them up |

Because the mask is offset-preserving, the re-parsed body needs no block re-wrapping, which makes this simpler than the Astro and Razor mixed-language parsers rather than another copy of them. A best-effort caveat applies (same contract as dbt SQL parsing): a hole at a *name* position (`function {{ name }}()`) erases that one symbol, and free template text emitted inside a block body can disrupt the declaration immediately after it.

---

## How

### Usage

No flags or configuration. Index a folder that contains template files, and they are recognized automatically:

```
jcodemunch-mcp index ./templates
```

Given `user.ts.j2`:

```jinja
import { Helper } from "./helper";

export interface User {
  id: number;
  name: string;
}

export function buildUser(id: number): User {
  const label = "{{ default_label }}";
  return { id, name: label };
}

{% macro greeting(name) %}{{ name }}{% endmacro %}
```

### What comes back

The TypeScript symbols index with their real line numbers, and the Jinja macro is surfaced too:

| Symbol | Kind | Language | Line |
| --- | --- | --- | --- |
| `User` | type | typescript | 3 |
| `buildUser` | function | typescript | 8 |
| `greeting` | function | jinja | 13 |

The `./helper` import resolves through the normal import graph, so `find_importers` and dependency tooling treat the template like any other source file.

### Where the change lives

- `parser/template_shared.py` — new: pluggable `TemplateEngine` registry, the offset-preserving `mask_template_keep_offsets`, and `{% macro %}` / `{% block %}` directive extraction
- `parser/languages.py` — `get_language_for_path` engine-strip fallback (runs after the compound and last-extension checks) plus `template_underlying_language`
- `parser/extractor.py` — `_parse_template_symbols`: mask, then recursively `parse_file` the body as its underlying language
- `parser/imports.py` — template branch that masks then runs the underlying language's import extractor
- `parser/sql_preprocessor.py` — `extract_dbt_directives` generalized to accept a directive-keyword set, reused for Jinja/Twig (the dbt default set stays byte-identical)

---

## Connection to the jMRI Spec

jMRI is about giving an agent a complete, symbol-aware map of a repository at minimal token cost. Templated source files were a gap in that map; closing it means codegen, scaffolding, and infrastructure-as-code repos return the same ranked, winnowed symbol view as plain source. The engine registry is pluggable, so widening coverage to more templating engines on demand is a small, additive step.

---

_[jcodemunch-mcp on GitHub](https://github.com/jgravelle/jcodemunch-mcp) · 900+ stars_
