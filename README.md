# AI Research Synthesis Experiment

A portfolio entry for Gaurav's AI Labs section — documenting how AI-assisted research synthesis works on a real problem, including where the tooling breaks and where human judgment stays in the loop.

---

## What this is

An AI-assisted synthesis of 45 sources (50 targeted; 5 lost to access failures, all logged) on **trust–competence decoupling in AI financial tools**.

**Thesis under test:**
> The population least equipped to evaluate financial advice is adopting and trusting AI financial advice fastest; the tools may erode the very competence they claim to build; and overconfidence turns that into measurable harm.

This is not a published literature review. It's a documented workflow — showing what AI-assisted synthesis can do, where it breaks, and what judgment it cannot replace. Credibility comes from verifiable depth and an honest failure layer, not from source count.

---

## The thesis in plain terms

Three claims, each independently interesting:

1. **Trust-literacy decoupling:** Low-literacy users adopt AI financial tools faster than high-literacy users — not because they evaluate them better, but because they trust more without knowing what to trust. (Core claim; A1–A5.)

2. **Competence erosion:** Using AI for financial decisions may reduce the user's own financial competence over time — the tool that promises to help may create dependency. (Mechanism claim; E1–E2 — ⚠️ general-AI studies, finance transfer is an inference.)

3. **Overconfidence as harm amplifier:** The interaction of overconfidence × AI use predicts measurable outcomes like fraud loss — not just bad decisions, but documented damage. (Outcome claim; A2, A4.)

The synthesis asks whether these three claims hold together across the corpus, where the evidence is strong, and what argues against them.

---

## The stack (honest framing)

| Component | Role | Honesty note |
|-----------|------|--------------|
| NotebookLM | RAG engine — indexes 50 sources, answers grounded in them | Google's tool; not hand-built retrieval |
| notebooklm-py | CLI/Python wrapper to drive NotebookLM programmatically | Unofficial; undocumented Google APIs; can break |
| Claude Code | Runs queries, saves outputs, drives the workflow | Drives the tools; does not write the insights |
| Gaurav | Verifies themes, weights evidence, writes insights | The judgment that makes the synthesis defensible |

We did not build a custom RAG pipeline. NotebookLM provides retrieval out of the box. This is stated plainly; don't infer a hand-built system.

**NotebookLM source caps:** Free 50 | Plus 100 | Pro 300 | Ultra 600. This run completed on Free with 45 sources — zero headroom for retries or split sources; Plus or Pro recommended for a corpus this size.

---

## The workflow

1. Approve the ~30 sourced studies → finalize `corpus/corpus_master.md` (50 total)
2. Claude Code creates a NotebookLM notebook and imports the corpus — 45 of 50 sources survived import; every failure logged (`run/notebooklm_setup.md`, `output/capture_log.md`)
3. Claude Code runs 5 synthesis queries in order; saves raw answers to `output/raw_clusters/` (`run/run_prompts.md`)
4. Gaurav verifies each theme against source text; logs breakage live in `output/capture_log.md`
5. Gaurav writes `synthesis/insight_statements.md`
6. Gaurav writes the production-stack section in `synthesis/scale_architecture.md`
7. Verified themes + insights + capture log → portfolio write-up

---

## Division of labor

**NotebookLM + Claude Code do:**
- Import and index sources
- First-pass theme extraction (Prompt 1)
- Contradiction surfacing (Prompt 2)
- Evidence-grade mapping (Prompt 3)
- Quote pulling for verification (Prompt 4)
- Counter-thesis check (Prompt 5)
- Save all raw outputs unedited

**Gaurav does (and only Gaurav):**
- Verify each theme against actual source text
- Weight by evidence grade (71-study review ≠ N=117 survey)
- Write the insight statements — the model clusters, Gaurav interprets
- Decide what to cut — especially whether general-AI de-skilling studies legitimately transfer to finance
- Log every failure in the breakage table as it happens

---

## File map

| File | What it is |
|------|-----------|
| `corpus/corpus_master.md` | All 50 studies, flat list with evidence grades |
| `corpus/sources/` | PDFs and/or `urls.txt` for NotebookLM import |
| `run/notebooklm_setup.md` | Auth + notebook creation steps |
| `run/run_prompts.md` | The 5 queries, verbatim, in run order |
| `output/raw_clusters/` | Unedited NotebookLM output, one file per query |
| `output/capture_log.md` | **The failure layer** — live log of breakage + constraint decisions |
| `synthesis/verified_themes.md` | Gaurav's verified themes post-checking |
| `synthesis/insight_statements.md` | **The payoff** — Gaurav's 4–6 defensible insights |
| `synthesis/scale_architecture.md` | **The scale story** — the production stack at 500–5,000+ sources |
| `writeup/research_case_study.md` | **The portfolio write-up** — findings + process + failure layer, web-ready |
| `writeup/findings_dashboard.html` | **Visual findings** — standalone interactive dashboard (themes, quadrant, failure ledger + labeled design-phase visuals); open directly in a browser |

---

## Limitations (stated, not buried)

- `notebooklm-py` uses undocumented APIs. Unofficial, not affiliated with Google.
- De-skilling studies (E1, E2) are general-AI — transfer to finance is an inference, flagged throughout.
- Advocacy/industry sources (CGAP, WEF, Kyriba, Informatica, McKinsey) flagged as positioning, not neutral evidence.
- Not a systematic review. Not peer-reviewed. A documented synthesis run.
- The 500+ source production stack is described, not built.
