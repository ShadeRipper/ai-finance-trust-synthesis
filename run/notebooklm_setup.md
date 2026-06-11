# NotebookLM Setup — Auth & Notebook Creation

## Tool stack
- **NotebookLM** — Google's source-grounded RAG engine. Indexes uploaded sources; all answers cite back to them.
- **notebooklm-py** — unofficial Python/CLI wrapper. Uses undocumented Google APIs. Not affiliated with Google, can break, rate-limited. Fine for a one-off research run. State this plainly; don't imply an official integration.
- **Claude Code** — drives notebooklm-py; Gaurav makes the judgment calls.

## Source caps (verified June 2026)

| Tier   | Sources | Context window |
|--------|---------|----------------|
| Free   | 50      | 1M tokens      |
| Plus   | 100     | 1M tokens      |
| Pro    | 300     | 1M tokens      |
| Ultra  | 600     | 1M tokens      |

> **50-source corpus needs at least Plus.** Free's 50-cap leaves zero headroom for errors, retries, or split sources. **Pro recommended** (300 cap = comfortable).

Per-source limit: 500,000 words / 200 MB.

---

## Step 1 — Install

```bash
pip install "notebooklm-py[browser]"
playwright install chromium
```

Verify install:
```bash
notebooklm --version
```

---

## Step 2 — Authenticate

```bash
notebooklm login
```
This opens a browser window. Sign in with the Google account that has NotebookLM access (Plus or Pro tier).

Check auth:
```bash
notebooklm auth check --test --json
# Expected: {"status": "ok", "account": "your@email.com", "tier": "Pro"}
```

If auth check fails:
- Re-run `notebooklm login` — token may have expired.
- Check if the account has a valid NotebookLM tier at notebooklm.google.com.
- Check rate limits — notebooklm-py can be blocked on repeated fast calls.

---

## Step 3 — Install the agent skill for Claude Code

```bash
notebooklm skill install
```

This registers the notebooklm-py tools with Claude Code so it can drive the notebook programmatically.

---

## Step 4 — Create a notebook

```bash
notebooklm notebook create --name "AI Finance Trust Synthesis" --description "50-study corpus on trust-literacy decoupling in AI financial tools"
```

Note the notebook ID returned — needed for all subsequent commands.

---

## Step 5 — Import sources

Two options:

**Option A — URL list (preferred for web papers):**
```bash
notebooklm source add --notebook <NOTEBOOK_ID> --urls corpus/sources/urls.txt
```

**Option B — PDF upload (for papers with PDF only):**
```bash
notebooklm source add --notebook <NOTEBOOK_ID> --files corpus/sources/*.pdf
```

Import all 50 approved sources before running queries. Verify import:
```bash
notebooklm source list --notebook <NOTEBOOK_ID> --json | jq '. | length'
# Expected: 50
```

---

## Step 6 — Verify source grounding

Before running the synthesis queries, run a quick grounding check:
```bash
notebooklm query --notebook <NOTEBOOK_ID> \
  "List all imported sources by title and confirm they are indexed."
```

If any sources failed to import, re-add them individually and document in the breakage log.

---

## Known failure modes to watch

1. **Rate limiting** — notebooklm-py may be throttled after bulk imports. Add ~2s delay between source adds if batching.
2. **URL import fails for paywalled papers** — switch to PDF upload for those.
3. **Source count discrepancy** — verify with `source list` before running queries.
4. **Session expiry mid-run** — if queries start failing, re-run `notebooklm login`.
5. **Hallucinated citations** — NotebookLM can occasionally cite a source that doesn't contain the claimed text. Verify all quotes in Prompt 4 against raw source text.

All failures go in the breakage table in `output/capture_log.md` as they happen.
