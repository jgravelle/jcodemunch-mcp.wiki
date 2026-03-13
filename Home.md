# Each result now includes a score_breakdown

`search_symbols` results have always been ranked — but the ranking was invisible. You got results; you didn't get *why*.

As of the latest update, pass `"debug": true` and each result tells you exactly how it earned its score:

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

If a result surprises you — ranked too high, or missing entirely — the breakdown shows you exactly where the points came from and where they didn't.

Default is `false`. No overhead unless you ask for it.
