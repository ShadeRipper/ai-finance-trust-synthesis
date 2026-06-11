# Scale Architecture — The Production Stack at 500–5,000+ Sources

> The 45-source run used NotebookLM. This file describes the stack I *would* build at scale — not one I ran. Drafted from the run's actual failure modes; every design choice below traces to something that broke or almost broke in the real run.

---

## The threshold question

NotebookLM works for this run. When does it stop being the right tool?

- **50 sources:** NotebookLM is fine. This experiment ran on the Free tier at 45 sources — with zero headroom, which itself was a (logged) mistake.
- **~300 sources:** NotebookLM Pro at cap. Still viable for a one-off run.
- **500+ sources:** NotebookLM breaks (hits tier cap, and you've lost reproducibility long before that). Custom pipeline.
- **5,000+ sources:** The problem changes shape — you're not asking "what does this corpus say?" but "what patterns emerge from a living literature?" Continuous ingestion, dedup, and drift detection become load-bearing.

The switch from NotebookLM to a custom pipeline is not about answer quality — at 50 sources the difference is negligible. It's about **control at volume** and **reproducibility over time**. The run's own evidence: source citations drifted between prompts, one affiliation got rendered as an author name, and none of it was detectable without manual fulltext pulls. At 45 sources a human can audit that by hand. At 5,000, the audit has to be built in.

---

## 1. Ingestion layer

**What it does:** Source collection → dedup → quality filtering → structured storage.

**At 500+ sources, the problems that emerge:**
- Duplicate primary studies cited by dozens of secondaries (this run already hit it at 45: the same overreliance paper appeared under two different author renderings)
- Quality variance (peer-reviewed vs preprint vs advocacy vs blog)
- Update cadence — papers get retracted, revised, superseded; preprints get published under new DOIs

**Stack:**
- **Source discovery:** OpenAlex + Semantic Scholar APIs for search and citation graphs; Crossref for DOI canonicalization. (This run's paywall failures — 12 of 50 URLs — argue for resolving every source to a canonical DOI *first*, then hunting open-access versions via Unpaywall's API rather than ad-hoc.)
- **Dedup:** Two passes. Exact: canonical DOI match (catches preprint/published twins after Crossref resolution). Semantic: abstract-embedding cosine ≥ 0.95 flags pairs for review (catches the same study under different titles — the exact failure this run caught manually).
- **Citation-field validation:** Author lists validated against Crossref metadata at ingest. *Direct lesson from this run:* NotebookLM rendered an affiliation ("Alinia AI") as an author name; at scale that check cannot be a human reading the author block — it has to be automated.
- **Quality gate:** Structured inclusion criteria as data, not vibes — year, method type, sample size extractable, peer-review status, evidence grade (🟢🟡🔵🟠). An LLM pre-screener applies the criteria; a human spot-checks 10% plus every borderline. The human sets the criteria; the machine applies them.
- **Storage:** Postgres for structured metadata (title, year, DOI, method, N, arm tag, evidence grade, rights status); object storage (S3-compatible) for raw PDFs and extracted text. Metadata and fulltext separated so rights-restricted text can be access-controlled without hiding the catalog.

---

## 2. RAG layer

**What it does:** Indexes source text for retrieval at query time.

**Why NotebookLM isn't the answer at scale:**
- Source caps (600 max on Ultra)
- No programmatic control over chunking, embedding model, or retrieval parameters
- Can't version the index or audit what was retrieved for a given answer — the exact gap that made this run's source-drift undiagnosable from the outside
- Rate limits under load; unofficial API access can break without notice

**Stack:**
- **Chunking:** Section-aware chunks (~600 tokens) aligned to paper structure — abstract, methods, results, discussion — with tables kept atomic. Academic papers have load-bearing structure; fixed-token windows cut findings off from their qualifiers, which is precisely how "associated with" becomes "causes" downstream.
- **Embedding model:** text-embedding-3-large as the baseline; evaluate SPECTER2 (trained on academic citation graphs) for the scholarly-similarity case. Decide on a retrieval benchmark built from this run's verified quotes — we already know eight ground-truth passage→claim pairs.
- **Vector store:** pgvector inside the same Postgres. One-system argument: metadata, vectors, and audit log in one place, one backup story, SQL joins between "what was retrieved" and "what do we know about the source." A dedicated store (Pinecone/Weaviate) only if query volume demands it — for synthesis workloads it won't.
- **Retrieval:** Hybrid — BM25 + dense, fused with reciprocal rank fusion. Finance terms are keyword-exact ("disposition effect," "NFCS," "robo-advisor") and pure semantic retrieval blurs them.
- **Citation enforcement:** Every chunk carries (source_id, DOI, section, char-offsets) end to end. No grounding without provenance — a synthesis claim must be traceable to a chunk, the chunk to a section, the section to a DOI.

**The switch pays off at:** ~300 sources, or the first time you need to re-run a query months later and get an answer you can compare — whichever comes first. (For this corpus: reproducibility would have justified it already; the cap did not.)

---

## 3. LLM synthesis layer

**What it does:** Clusters retrieved chunks → extracts themes → enforces grounding → produces structured output.

**Scale problems that don't exist at 45 sources:**
- Context limits: 5,000 sources can't sit in one window
- Theme drift: themes extracted from batch 1 may not be comparable to batch 2's
- Citation hallucination: rises with context length; this run caught one garbled attribution at 45 sources — assume the rate scales

**Stack:**
- **Hierarchical synthesis:** Within-arm first (batches ≤ 50 sources — the size this run proved a human can still audit), cross-arm second. Preserves the arm structure that made the evidence map readable.
- **Grounding enforcement:** Structured output (JSON schema) — every claim must list supporting chunk IDs; a validator rejects any output asserting a theme without citations *before* a human ever sees it. The five-prompt pattern from this run (themes → contradictions → evidence grades → quotes → counter-thesis) becomes the fixed pipeline, one schema per stage.
- **Theme reconciliation:** Embedding clustering on theme statements across batches; auto-merge above 0.85 similarity with human review of every merge — prevents "trust-literacy decoupling" and "literacy doesn't predict adoption" surviving as two themes.
- **Counter-thesis as a first-class stage:** Prompt 5 earned its keep in this run (it produced the product-split and the interaction nuance — the two findings that most changed the conclusions). At scale it runs per-arm, not just globally.
- **Models:** Sonnet-class for within-arm volume calls (sufficient reasoning, economical at hundreds of calls); frontier-class (Opus / current best) for cross-arm synthesis and contradiction surfacing, where the reasoning is the product. Model and version logged per call — synthesis output is not reproducible if the model isn't pinned.

---

## 4. Security & governance

**Why this matters:** A synthesis pipeline running on academic papers still touches:
- Paywalled content (rights to store and process)
- PII in metadata (author emails, affiliations)
- Prompt injection: papers can contain adversarial text aimed at the LLM that processes them
- Audit: can you reproduce a synthesis result 12 months later?

**Stack:**
- **Source rights:** Open-access (CC-BY/CC-BY-NC) or licensed content only; rights status recorded per source at ingest; paywalled papers stored as metadata + legally-obtained excerpts, never bulk text. (This run's manual-PDF workaround was fine for personal research; a production system needs the rights question answered in the schema.)
- **PII handling:** Author emails and affiliations stripped from indexed text at ingest, stored in an access-controlled metadata table.
- **Prompt injection:** Ingested text is data, never instructions — synthesis calls run with no tool access; instruction-shaped spans ("ignore previous…") flagged at ingest for review.
- **Grounding integrity:** SHA-256 per chunk at ingest, verified at retrieval — detects index corruption and silent re-indexing.
- **Audit trail:** Append-only log of every query: prompt, retrieved chunk IDs, model + version, output hash, timestamp. Index versioned separately from the query log. This is the production answer to the question this run answered manually with `source fulltext` and grep.

---

## 5. Human-in-the-loop at scale

**The key insight:** At 45 sources I read every source that mattered. At 5,000 I can't. The judgment doesn't disappear — it changes shape and moves to the edges.

**How judgment survives volume:**
- **Verification shifts from per-source to sampling:** Stratified random 5% per arm; 100% read of every source behind a headline insight — the claim layer never rests on unread sources. Oversample 🟠 advocacy sources 3× (most likely to smuggle positioning as finding); systematic reviews can largely stand for themselves.
- **Quality gates replace full reads:** The structured pre-screen (year, method, N, peer-review status) filters before the LLM sees anything. The human writes the criteria and owns the borderline calls.
- **Breakage detection as automation:** This run's failure layer, converted to detectors — theme supported by N < 2 sources; theme contradicting > 30% of its own arm; citation pointing to a source not in the index; author field failing Crossref validation; quote not string-matching its cited chunk. Each fires a human-review flag, not an auto-fix.
- **The insight layer stays human, period.** The model extracts and clusters at any scale; the human decides what the evidence is strong enough to claim. That boundary is scale-invariant — it's the same rule at 45 sources and at 5,000.

**The sophisticated point:** volume doesn't remove judgment — it relocates it. Upstream into corpus criteria, downstream into claim-staking, and the middle becomes statistical instead of exhaustive. The verification quote-check that took an hour by hand in this run becomes a string-match detector that runs on every synthesis call.

---

## Honest scope statement for this section

The 45-source run used NotebookLM as described in the case study. Everything in this section is the stack I would build — not the stack I ran. The design decisions are real and each traces to a failure mode the actual run exhibited; the implementation is hypothetical. This is stated plainly.
