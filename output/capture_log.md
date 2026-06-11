# Capture Log — Research Synthesis Run

> Fill this LIVE during the run, not after. The gap between what the model produced and what you verified is the value of this entry.

---

## Run metadata

- **Date run:** 2026-06-09
- **Corpus:** 45 usable sources (of 50 targeted: B10 and C9 unavailable; A13 and D6 ResearchGate blocked; E6 AEI 404; E2 arXiv abstract deduplicated against PDF upload)
- **Stack:** NotebookLM (RAG) via notebooklm-py v0.7.1 + Claude Code
- **NotebookLM tier used:** Free (45 sources; cap is 50)
- **Notebook ID:** 86041f82-4460-4cb6-b698-366b5d3fa90d
- **Conversation ID:** ee773200-11dd-456f-8114-631a228d7662 (all 5 prompts, single session)
- **Source count confirmed:** 45 ready / 0 errors (verified with `notebooklm source list --json` post-cleanup)
- **Sources by type:** 17 PDFs (user uploads) + 28 web pages

---

## Finding 0 — the retrieval call

Did not hand-build retrieval; used NotebookLM's source-grounded RAG. 50 sources sits within tier headroom (needs Plus minimum; Pro recommended).

**Why this was the right call vs a custom pipeline:**
[Fill: e.g., "A custom pipeline (vector store + embeddings) would have added 2–3 days of setup for no measurably better retrieval on a 50-source corpus. NotebookLM's 1M-token context window is purpose-built for this scale. The tradeoff: less control over chunking and embedding — which we don't need for a one-off synthesis. At 500+ sources the calculus inverts; see scale_architecture.md."]

---

## Prompts used (verbatim)

> Paste each prompt exactly as fed to NotebookLM (from run_prompts.md). Note any modifications made mid-run.

**Prompt 1:**
Across all sources, identify the recurring themes about the relationship between trust in AI financial tools, financial literacy, AI literacy, and user outcomes. For each theme: 1. State the theme in one sentence. 2. List the specific sources that support it with their full citations. 3. Note the direction of the relationship (e.g., trust increases adoption regardless of literacy; AI use correlates with reduced critical thinking). Do not include a theme unless at least two sources support it. Do not invent themes not in the data. For each source you cite, identify the page, section, or passage where the supporting evidence appears.

**Prompt 2:**
Where do the sources disagree or show tension with each other? For each contradiction or tension: 1. State the disagreement clearly (what each side claims). 2. List the specific sources on each side with their citations. 3. Note if the disagreement may be explained by methodology, sample, or context differences (e.g., one study uses CFO surveys, another uses retail investor experiments). Be specific — do not paraphrase. Quote or closely paraphrase the conflicting claims.

**Prompt 3:**
For each theme you identified in the previous query, produce an evidence-grade map: 1. Theme name. 2. Each supporting source, with: (a) study method, (b) sample size or scope, (c) whether the study is finance-specific or general-AI. 3. A brief note on the strength of the evidence — e.g., "N=117 survey; single country; self-reported" vs "71-article systematic review." The goal is to show which themes rest on strong multi-method evidence and which rest on single small studies or advocacy reports.

**Prompt 4:**
For each theme from Prompt 1, pull 1–2 short direct excerpts (quotes or close paraphrases) from the supporting sources. For each excerpt: 1. State the theme it supports. 2. Give the exact quote or close paraphrase. 3. Cite the source (title, author, year, and page/section if available). This is for human verification — a reader will use these to check whether the theme is actually supported by the source text. Accuracy matters more than coverage.

**Prompt 5:**
What in the sources argues AGAINST the following thesis? Thesis: "The population least equipped to evaluate financial advice is adopting and trusting AI financial advice fastest; the tools may erode the very competence they claim to build; and overconfidence turns that into measurable harm." Specifically: 1. Which sources suggest AI financial tools improve financial literacy or outcomes, rather than eroding them? 2. Which sources suggest trust in AI financial tools IS correlated with literacy or competence? 3. Which sources suggest adoption is NOT driven by the least-equipped population? 4. Which sources argue overconfidence does NOT lead to measurable harm? For each counter-argument, cite the source. Do not omit counter-evidence just because it complicates the thesis — that is the point of this query.

---

## Raw cluster output (paste unedited from raw_clusters/)

> Do NOT edit before pasting. Point to the file if pasting inline is impractical.

**Prompt 1 output:** See `raw_clusters/01_theme_extraction.md`
**Prompt 2 output:** See `raw_clusters/02_contradictions.md`
**Prompt 3 output:** See `raw_clusters/03_evidence_grade_map.md`
**Prompt 4 output:** See `raw_clusters/04_quotes_for_verification.md`
**Prompt 5 output:** See `raw_clusters/05_counter_thesis.md`

---

## Breakage log (failure layer)

> Log every failure as it happens. This table is the credibility of the entry — a clean table suggests the run was too easy or wasn't scrutinized.

**Source import failures (pre-run):**

| # | What broke | What I did about it |
|---|------------|---------------------|
| 1 | 12 of 50 source URLs failed on bulk import (all ScienceDirect, T&F, SSRN, MIS Quarterly — paywall blocks automated access) | Gaurav manually downloaded PDFs and uploaded them; 10 of 12 recovered |
| 2 | 3 PMC/NIH URLs returned reCAPTCHA pages (A3, A7, E2) instead of article content | Replaced A3 and A7 with MDPI URLs (same studies, open-access version); E2 recovered via arXiv + Gaurav uploaded PDF |
| 3 | 4 DOI fallback attempts (B2, B4, B5, A4) indexed error pages instead of content | Gaurav uploaded PDFs; DOI stubs deleted from notebook |
| 4 | 2 ResearchGate sources (A13, D6) returned "Temporarily Unavailable" | Both deleted; low-priority supplements, core arms fully covered by remaining sources |
| 5 | E6 AEI PDF returned nginx 404 | Deleted; E1 (Gerlich) and E3 (Shen & Tamkin) cover the same de-skilling mechanism |
| 6 | B10 (Italy young generation, ScienceDirect 2023) — could not locate free copy | Absent from corpus. Acceptable: geographically narrow; B1, B6, B7, B8 cover adoption patterns |
| 7 | C9 (Algorithms to access, ScienceDirect 2025) — could not locate free copy | Absent from corpus. Acceptable: C8 (Springer SLR) covers the financial inclusion + AI angle |

**Synthesis run flags (to be filled by Gaurav during verification):**

| # | What to check | Status |
|---|---------------|--------|
| 8 | Theme 2 (deskilling) — E1/Gerlich and E3/Shen & Tamkin are general-AI studies; finance transfer is an inference | ✅ Addressed — inference flags carried into verified_themes.md, insight statements, and case study; Theme 2 confidence held at Low |
| 9 | Prompt 3 cited "Spatola (2024)" for efficiency-accountability tradeoff — confirm this is E4 (Spatola) from the corpus | ✅ Resolved 2026-06-10 — "Spatola" confirmed in the indexed fulltext of the E4 PDF |
| 10 | Prompt 5 counter-thesis item 3: corpus contains direct evidence that FRA adopters are MORE literate, not less — this directly complicates the thesis's first claim | ✅ Addressed — Theme 1 verified with explicit chat-advice vs robo-advisor product split; carried into insights |
| 11 | Prompt 5 counter-thesis item 4: Chawla et al. (2026) found overconfidence alone NOT significantly associated with fraud loss — harm only appears as interaction with AI use willingness | ✅ Addressed — Theme 3 reframed around the interaction term; all claim language kept associational (cross-sectional data) |
| 12 | All quotes in Prompt 4 need manual spot-check against source PDFs — NotebookLM sometimes slightly paraphrases as if quoting | ✅ Resolved 2026-06-10 — all 8 quotes checked against indexed source fulltext via `notebooklm source fulltext`; every one matched verbatim |

**Audit-caught failures (post-run fulltext audit, 2026-06-10):**

| # | What broke | What I did about it |
|---|------------|---------------------|
| 13 | NotebookLM rendered an author **affiliation** as an author name: Prompt 1 cited "Alinia AI et al. (2025), 'Overreliance on LLMs'" for arXiv:2509.08010 — the actual paper is "Measuring and Mitigating Overreliance to Build Human-Compatible AI," lead author Lujain Ibrahim; "Alinia AI" is institution #9 in the author list. Prompt 3 cited the same paper correctly, making it look like two sources (false "source drift") | Caught by pulling indexed fulltext and reading the author list. Corrected in verified_themes.md; raw cluster files left unedited per protocol; documented in case study failure layer. Lesson: validate citation author fields against the source — at scale, automate against Crossref |

---

## Constraint layer (what I kept for myself, and why)

> These are the judgment steps I refused to delegate. Each one is a defensible reason this entry has value.

**Theme verification against raw text:**
I took each of the four candidate themes through the quote file (04) and the evidence map (03) before accepting it. Two survived only partially: Theme 1 I ratified with a product split the model's framing didn't have (chat-style advice vs robo-advisors), and Theme 2 only as a "non-learning" claim rather than "erosion." Theme 3 I accepted only as an interaction effect, not a main effect. Theme 4 survived clean. The 2026-06-10 fulltext audit then checked all eight verification quotes against the indexed source text — every one matched verbatim.

**Evidence weighting across grades:**
I treated the corpus as a hierarchy, not a list. Stradi & Verdickt (N=3,000, incentivized) and Chawla (drawn from a 25,539 nationally representative sample) carry weight that Hanson & Ott (N=117 college students, one campus) cannot — regardless of how quotable the smaller study is. I ratified confidence downgrades on two themes (Theme 2 → Low; Theme 3 → Low–Medium) when adversarial review showed the support was thinner or more internally conflicted than the first pass implied. Advocacy sources (🟠) were used as positioning evidence only, never as findings.

**Writing the insight statements:**
The model clusters; I interpret. The numbered statements in insight_statements.md are assembled from my ratified theme reads, each anchored to a source I can cite in an interview. If the model wrote them unprompted, the entry would be a summary of NotebookLM output wearing my name — the interpretive risk (what to claim, what to flag as inference, what to refuse to say) is the part I'm accountable for.

**Deciding what to cut:**
Three cuts mattered. (1) "AI erodes financial judgment" — cut to "AI tools don't build literacy in passive delegators"; the erosion framing rests on general-AI inference the corpus can't carry. (2) "AI financial tools" as a single category — cut; chat advice and robo-advisors show opposite adoption-literacy patterns and can't share one claim. (3) Verma as a clean Theme 3 support — partially recategorized to the contradicting column, since it frames overconfidence as *resistance* to AI, not harm via AI.

**One sentence I can defend in an interview about where I stay in the loop and why:**
"The model found the patterns; I decided whether the evidence was strong enough to stake a claim on — and in two of four cases, decided it wasn't, quite."

---

## Counter-thesis check — what argued against my framing

> From Prompt 5. Document what the corpus said against the thesis. A counter-thesis section that's empty = corpus was too one-sided = worth flagging as a limitation.

**What the corpus argued against the thesis:**

Three substantive counter-arguments surfaced — see `raw_clusters/05_counter_thesis.md` for full citations and quotes:

1. **AI tools may improve outcomes, not erode them** — Choukhmane et al. (2026) found following LLM advice would move most individuals closer to life-cycle-optimal behavior. The InvestSuite source documents measurable reductions in overconfidence and loss aversion with AI use. Nourallah et al. (2026) scoping review cites evidence robo-advisors reduce behavioral biases.

2. **Adoption is NOT driven by the least-literate** — Eichler & Schwab (2024) and Nourallah et al. (2026) both cite evidence that FRA users are *more* financially literate than average, and explicitly flag the paradox that the supposedly target group (lower-literacy) isn't actually adopting. This directly challenges the thesis's first claim.

3. **Overconfidence alone doesn't cause harm** — Chawla et al. (2026) found the main effect of financial knowledge miscalibration was NOT significantly associated with fraud loss. The harm only appears as an *interaction* between overconfidence and AI use willingness. The thesis's third claim holds but requires that nuance.

**What was missing from the corpus (under-represented counter-evidence):**

- No studies specifically measuring literacy change over time among robo-advisor users in a longitudinal design (the strongest possible counter to the de-skilling claim)
- Counter-evidence is mostly from advocacy sources (CGAP, WEF) or meta-reviews that cite conceptual potential rather than empirical behavioral change
- De-skilling studies (E1, E3, E4) are all general-AI, not finance-specific — the corpus lacks a longitudinal finance-specific de-skilling study




**What I changed in my framing as a result:**

Three changes. First, the thesis's "least equipped adopting fastest" claim is now product-scoped: defensible for chat-style AI advice, arguably inverted for robo-advisors — I no longer collapse "AI financial tools" into one category. Second, the harm claim became an interaction, not a main effect: AI willingness was associated with *lower* fraud loss on average; the damage appears only where overconfidence and AI willingness meet — and all wording stays associational because the data is cross-sectional. Third — the biggest — the project's target population changed: the dangerous trait is not ignorance but miscalibrated confidence. That redirected the follow-on design work toward the overconfident user of low-friction AI advice — the group hardest to protect, and the one the market has the least incentive to protect.
