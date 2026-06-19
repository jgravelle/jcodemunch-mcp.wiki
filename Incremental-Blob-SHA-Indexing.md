# Incremental Blob SHA Indexing

Re-index GitHub repos in seconds, not minutes — by skipping files that haven't changed.

## What

When you call `index_repo` on a repository you've already indexed, jcodemunch-mcp needs to know what changed. Until now, it did this by downloading every file, hashing the content, and comparing hashes — even if only two files changed out of 150.

**The GitHub Trees API already sends a blob SHA for every file in the tree. We now use those SHAs to diff before downloading anything.**

---

## Why It Matters

### For everyone

Re-indexing a large repository used to take roughly as long as the first index — every file downloaded, every file hashed. Now, if three files changed, three files are downloaded. The rest are skipped entirely. The result feels instant.

### For engineers

The optimization works in three tiers:

| Level | Condition | What happens |
|-------|-----------|--------------|
| 1 (existing) | Tree SHA unchanged | Skip everything — zero downloads |
| 2 (new in v1.3.5) | Tree SHA changed, blob SHAs stored | Diff blob SHAs → download only changed/new files |
| 3 (fallback) | No stored blob SHAs (first run after upgrade) | Download all → compare content hashes → save blob SHAs for next time |

After the first re-index following upgrade, Level 2 kicks in automatically. Fallback to Level 3 is transparent and self-healing.

Failed fetches are handled conservatively: if a file fails to download, its old blob SHA is preserved so it will be retried on the next run.

`file_blob_shas` is stored in the index JSON alongside the existing `file_hashes`. It is omitted from the serialized output when empty, so index size is unchanged for local (`index_folder`) repos, which have no GitHub blob SHAs.

---

## How

### Usage

No API change. `index_repo` behavior is unchanged — the optimization is automatic.

```json
{
  "url": "fastapi/fastapi",
  "incremental": true
}
```

### What comes back

When blob SHA diffing is used, the response is identical to the existing incremental response:

```json
{
  "success": true,
  "repo": "fastapi/fastapi",
  "incremental": true,
  "changed": 3,
  "new": 0,
  "deleted": 0,
  "symbol_count": 1361,
  "duration_seconds": 1.4
}
```

vs. the previous behavior on the same repo with 3 changed files: `duration_seconds` was typically 8–12s due to downloading all 156 files.

### Where the change lives

- **`tools/index_repo.py`** — `discover_source_files` now returns `(files, blob_shas, truncated)`; `index_repo` diffs blob SHAs before fetching, builds `files_to_fetch` set
- **`storage/index_store.py`** — `CodeIndex` gains `file_blob_shas` field; `save_index` and `incremental_save` accept and persist it with correct merge semantics (remove deleted, update changed/new, keep unchanged)

---

## Connection to the jMRI Spec

The [jMRI v1.0 spec](https://github.com/jgravelle/mcp-retrieval-spec) defines retrieval as a discover → search → retrieve pipeline. Efficient re-indexing is what makes `discover` fast enough to be called on demand rather than once-and-never-again. This change completes the incremental indexing story for remote GitHub repos.

Next on the roadmap: a benchmark harness that measures token savings and re-index latency against a ground-truth corpus.

---

_[jcodemunch-mcp on GitHub](https://github.com/jgravelle/jcodemunch-mcp) · 900+ stars_
