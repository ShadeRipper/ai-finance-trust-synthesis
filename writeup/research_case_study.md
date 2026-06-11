# Trust Without Competence: An AI-Assisted Synthesis of 45 Sources on AI Financial Advice

*AI Labs · Research synthesis case study*

---

## What this is

An AI-assisted synthesis of 45 sources — peer-reviewed studies, working papers, regulatory reports, and clearly-flagged industry and advocacy pieces — on one question: **what happens to people when they trust AI financial advice they can't independently evaluate?**

It is not a published literature review. It is a documented research workflow — built to show what AI-assisted synthesis can actually do, where the tooling breaks, and which judgments stayed human. The credibility here doesn't come from the number of sources. It comes from a verifiable trail: every finding traces to a named study, every weak finding is labelled weak, and every failure in the process is logged rather than hidden.

I'll say the honest thing up front: the most interesting result is not the one I went looking for.

---

## The question I started with

I went in with a three-part thesis I wanted to test against the literature:

> The population least equipped to evaluate financial advice is adopting and trusting AI financial advice fastest; the tools may erode the very competence they claim to build; and overconfidence turns that into measurable harm.

Three claims, each independently checkable:

1. **Decoupling** — low-competence users adopt and trust AI financial tools faster than their ability to judge them.
2. **Erosion** — using AI for financial decisions degrades the user's own competence over time.
3. **Harm** — overconfidence plus AI use produces measurable damage, not just bad decisions.

The point of the synthesis was never to confirm this. It was to find out where it holds, where it breaks, and what the evidence actually argues *against* it.

---

## How the research was done (the process)

### The corpus

I targeted 50 studies — 20 seed sources I selected, plus 30 candidates surfaced and approved during sourcing — spread across five evidence arms: trust & literacy, robo-advisors, financial inclusion, governance, and cognitive de-skilling. Each was graded on a simple scale before it entered the corpus: 🟢 systematic review · 🟡 empirical study · 🔵 field study · 🟠 advocacy / industry.

**45 of the 50 made it into the final indexed corpus.** The five that didn't are documented below in the failure layer — that gap is part of the record, not swept under it.

### The stack (stated plainly)

| Component | Role | The honest caveat |
|-----------|------|-------------------|
| **NotebookLM** | Source-grounded RAG — indexes the corpus, answers only from it, cites back to source | Google's tool. Not a hand-built retrieval pipeline. I did not build a vector store. |
| **notebooklm-py** | Unofficial CLI wrapper to drive NotebookLM programmatically | Uses undocumented APIs. Not affiliated with Google. Can break, and did. |
| **Claude Code** | Ran the queries, saved raw output, drove the cleanup and verification scaffolding | Drove the tools. Did **not** write the conclusions. |
| **Me** | Verified each theme against source text, weighted by evidence grade, decided what survives, wrote the interpretation | The judgment that makes the synthesis defensible. |

I want to be precise about that first row: NotebookLM provides retrieval out of the box. I did not construct a custom RAG system, and nothing here should be read as implying one. For a one-off 45-source synthesis, building embeddings and a vector store would have added days of plumbing for no better retrieval. (At 500+ sources the calculus inverts — that's a separate scale-architecture question, deliberately out of scope here.)

### The five-prompt synthesis pattern

The corpus was queried in one continuous session with five prompts, run in a fixed order so each built on the last. The design intent matters more than the wording:

1. **Theme extraction** — what recurs across sources, with a hard rule: no theme unless ≥2 sources support it, and cite the passage.
2. **Contradiction surfacing** — where do the sources *disagree*, and is the disagreement explained by method or sample?
3. **Evidence-grade map** — for each theme, what's the method, sample size, and is it finance-specific or general-AI?
4. **Quote pull for verification** — short direct excerpts so a human can check whether the theme is actually in the text.
5. **Counter-thesis check** — what in the corpus argues *against* my thesis? (Deliberately adversarial — see below.)

The whole raw output of all five prompts was saved verbatim, before any editing. The gap between that raw output and the verified findings is the actual work.

### Verification and weighting

Raw output is a starting point, not a finding. Each theme went through a draft → adversarial-review → finalize pass: the candidate theme was checked against the Prompt 4 quotes and the Prompt 3 evidence grades, then a second adversarial read tried to *refute* it — looking for quotes that supported only a narrower claim than stated, general-AI studies smuggled in as finance evidence, or counter-evidence quietly dropped. Themes that didn't survive intact were downgraded, not deleted. Two of the four ended up with their confidence lowered and their wording narrowed as a direct result.

---

## The failure layer

This is the part most write-ups bury. I'm putting it in the middle, because a clean process is usually a process nobody looked at hard.

**Source import — 12 of 50 URLs failed on first pass.** Every failure was a paywalled publisher (ScienceDirect, Taylor & Francis, SSRN, MIS Quarterly) blocking automated access. Recovered 10 of 12 by manually downloading PDFs and uploading them.

**reCAPTCHA poisoning — 3 sources indexed as garbage.** Three NIH/PMC URLs returned "Checking your browser" CAPTCHA pages instead of article text — and indexed *successfully*, so they looked fine until I read the indexed content. Fixed by swapping to the open-access MDPI and arXiv versions of the same papers.

**DOI redirects returned error pages — 4 sources.** Four DOI fallback links indexed "DOI Not Found" error pages as if they were the paper. Caught only by spot-checking the actual indexed character count. Replaced with manual PDF uploads; the broken stubs were deleted.

**5 sources never made it in.** Two ResearchGate links were access-blocked, one AEI PDF 404'd, and two ScienceDirect papers (B10, C9) had no locatable free copy. I judged each acceptable: the core of every evidence arm was already covered by other sources, and I logged exactly which angle each missing source would have added.

**Source drift between prompts.** This is the subtle one. The set of sources NotebookLM cited for a given theme was not perfectly stable across prompts — Prompt 1 leaned on one set for the de-skilling theme, Prompt 3 surfaced a partly different set. That instability is itself a finding about the tool: a RAG engine's "which sources support this" answer is not deterministic, and treating any single pass as ground truth would be a mistake.

**A garbled citation, caught by audit.** Part of that drift resolved into something sharper: one "new" source in Prompt 3 (Ibrahim et al.) and one Prompt 1 source ("Alinia AI et al.") turned out to be the *same paper*. NotebookLM had rendered an author **affiliation** ("Alinia AI" — institution #9 in the author list of the overreliance paper, arXiv:2509.08010) as an author name, and invented a short title for it. The content it cited was real; the citation was garbled. Caught only by pulling the indexed fulltext and reading the author list — the kind of failure that survives every plausibility check and dies only on verification.

**Quote fidelity needs a human.** NotebookLM occasionally renders a close paraphrase as if it were an exact quote. Every quote used downstream needs a manual check against the source text before it can be trusted in a published claim. **Done for this run:** on 2026-06-10 all eight verification quotes were checked against the indexed source fulltext — every one matched verbatim. The check cost an hour; skipping it would have meant publishing on trust.

The full log lives in `output/capture_log.md`.

---

## What the synthesis found

Four themes survived. None survived *unqualified* — and that's the honest result. Verification status and confidence are stated for each. Full evidence maps are in `synthesis/verified_themes.md`.

### Theme 1 — Trust drives adoption more than literacy does
**Verified: Partial · Confidence: Medium**

Trust in AI predicts adoption of financial tools more strongly than financial, digital, or technological literacy (Hanson & Ott, 2026, finance-specific but small N=117; Eichler & Schwab, 2024, 80-article review). The mechanism — the mere *label* of "AI" inducing overreliance even against a user's own judgment — is shown experimentally by Klingbeil et al. (2024).

*The qualification:* this holds for chat-style / LLM advice. For robo-advisors it appears to **invert** — those users skew *more* literate (see counter-thesis below). The claim is defensible only when the product surface is named.

> ⚠️ **Inference flag:** Klingbeil et al. is a general-AI experiment, not a finance task. Its mechanism transfers to finance as an inference, not an established finding.

### Theme 2 — AI reliance correlates with cognitive de-skilling
**Verified: Partial · Confidence: Low**

Passive delegation to AI degrades skill in the delegated domain: shown for coding (Shen & Tamkin, 2026, RCT), general reasoning (Spatola, 2024, two experiments), and everyday cognition (Gerlich, 2025, N=666). In finance specifically, robo-advisor users were found not to gain financial literacy from use (Eichler & Schwab citing Oberrauch & Kaiser, 2024).

*The qualification — and it's heavy:* three of the four strongest sources are **general-AI, not finance.** There is no large finance-specific study in this corpus directly measuring literacy decline from AI use. The defensible version of this theme is narrow: *AI financial tools tend not to build competence in users who passively delegate* — which is "non-learning," not "erosion." The stronger "AI erodes financial judgment" framing rests on inference across domains.

> ⚠️ **Inference flag:** This is the most inference-dependent theme in the synthesis. Gerlich, Shen & Tamkin, and Spatola are all general-AI. Treat the finance transfer as a hypothesis.

### Theme 3 — Overconfidence turns AI use into measurable harm
**Verified: Partial · Confidence: Low–Medium**

The strongest finance-specific study in the corpus (Chawla et al., 2026 — N=3,689 fraud-targeted respondents drawn from a nationally representative U.S. sample of 25,539) found that overconfidence predicted fraud loss **specifically among people willing to use AI for financial advice.** The mechanism: overconfident users "accept AI-generated financial information with less verification, trusting their ability to distinguish sound from fraudulent advice."

*The qualification, which changes the whole story:* the **main effect of overconfidence alone was null** — not significantly associated with fraud loss. And willingness to use AI was associated with *lower* fraud odds on average. **For most people, AI willingness went together with less fraud loss; the elevated loss appeared only in the overconfident subgroup.** (Cross-sectional data — these are associations, not established causation.) The original thesis ("overconfidence × AI = harm") holds, but only as an interaction, not as a general property of AI use.

### Theme 4 — Literacy calibrates trust (the strongest finding)
**Verified: Yes · Confidence: High**

This is the best-supported claim in the corpus, and three methods converge on it: a finance-specific behavioral experiment tracking trust over time (Han & Ko, 2025), a large incentivized finance experiment (Stradi & Verdickt, 2025, N=3,000), and a PRISMA systematic review of 35 studies (Romeo & Conti, 2025).

Higher literacy doesn't just raise or lower trust — it changes the **shape** of trust: appropriate appreciation at baseline, *sharper* loss of trust after an AI error, and *stronger* recovery when given an explanation. Literacy makes trust responsive to evidence rather than fixed. The low-literacy user, by contrast, trusts flatly — without the error-sensitivity that would protect them.

> ⚠️ **Inference flag:** Romeo & Conti is general-AI with finance sub-sections; the finance-specific weight is carried by Han & Ko and Stradi & Verdickt.

---

## What the corpus argued *against* me

I ran the counter-thesis prompt specifically to surface confirmation bias — mine and the corpus's. It found three substantive counter-arguments, and I'm keeping all of them:

1. **AI may improve outcomes, not erode them.** Choukhmane et al. (2026) found following LLM financial advice moved most people *closer* to life-cycle-optimal behavior. An industry source (InvestSuite, 🟠 advocacy — flagged) reported measurable reductions in overconfidence and panic-selling among tool users.

2. **Adoption may not be driven by the least-equipped.** Eichler & Schwab and Nourallah et al. (2026) both cite evidence that robo-advisor users are *more* literate than average, and explicitly flag the paradox that the supposed target group — lower-literacy users — isn't the one adopting. This directly challenges claim 1 of my thesis for that product class.

3. **Overconfidence alone doesn't cause harm.** This is the Theme 3 qualification, surfaced as counter-evidence: the harm is an interaction, not a main effect.

**What was missing from the corpus** is also part of the record: no longitudinal study measuring literacy change over time in financial-tool users (the strongest possible test of the erosion claim), and a counter-evidence base weighted toward advocacy sources and "conceptual potential" rather than measured behavior. A corpus that can't fully argue against itself is a corpus worth flagging — so I'm flagging it.

---

## My read — the insight layer

> The model clustered the evidence; the interpretation of what it *means* is the judgment I keep. Each statement below is anchored to a source I can defend in an interview; the full versions with citations live in `synthesis/insight_statements.md`. Five are findings. The sixth is openly an interpretation — the difference is the point.

**1. AI financial advice is associated with protection on average — the harm concentrates in the people most confident they don't need it.** In a nationally representative U.S. dataset, AI willingness went together with *lower* fraud-loss odds; overconfidence predicted fraud loss only among the AI-willing. *(Chawla et al. 2026 — cross-sectional, association not causation.)*

**2. Financial literacy doesn't change how much people trust AI — it changes whether trust moves.** Literate users punish errors and reward explanations; low-literacy users trust flat. The protective trait was never skepticism; it's responsiveness to evidence. *(Han & Ko 2025; Stradi & Verdickt 2025; Romeo & Conti 2025 — three methods converging; the strongest-evidenced claim in the corpus.)*

**3. The least-equipped users aren't on the safest AI surfaces — they're on the most frictionless ones.** Robo-advisor users skew *more* literate (the literature calls it a paradox); trust-driven adoption shows up in chat-style advice. *(Nourallah et al. 2026; Hanson & Ott 2026 — ⚠️ cross-surface contrast is partly inference.)*

**4. AI can improve financial outcomes without building competence — the two are separable.** Robo-advisor users don't learn from use, yet LLM advice moved people toward textbook-optimal behavior. The tool compensates for what you don't know; it doesn't fix it. *(Eichler & Schwab 2024 citing Oberrauch & Kaiser 2024; Choukhmane et al. 2026 — ⚠️ stronger erosion claims are general-AI inference.)*

**5. The mechanism of harm is skipped verification, not wild risk-taking.** Overconfident users accept AI financial information with less verification because they trust their own ability to spot bad advice — confidence removes exactly the behavior that protects. *(Chawla et al. 2026 §2.2; reinforced by Klingbeil et al. 2024 — ⚠️ general-AI.)*

**6. *(Interpretation, not a finding.)* The feature that would protect the most-harmed user is the one that user would rate worst — so the market won't build it unprompted.** Verification friction protects the overconfident; the overconfident read imposed checking as condescension, and satisfaction metrics punish it. *(Built on Chawla + Han & Ko + Klingbeil + Verma; untested in this corpus; the bridge to the design phase.)*

---

## What stayed human

The division of labor is the actual subject of this case study, so it's worth stating exactly:

**The AI-assisted layer did:** index 45 sources, surface candidate themes, find contradictions, map evidence grades, pull verification quotes, run the adversarial counter-thesis, and save every raw output unedited.

**I did, and only I did:** verify each theme against the source text rather than the model's summary; weight a small single-country survey differently from a 3,000-person incentivized experiment; decide that the de-skilling theme was too inference-heavy to assert at full strength and downgrade it; keep the counter-evidence that complicated my own thesis; and write the interpretation.

The one sentence I'd defend in an interview: *the model found the patterns; I decided whether the evidence was strong enough to stake a claim on — and in two of four cases, decided it wasn't, quite.*

---

## Limitations (stated, not buried)

- **Not a systematic review.** No PRISMA protocol, no exhaustive search, not peer-reviewed. A documented synthesis run.
- **The tooling is unofficial.** notebooklm-py uses undocumented APIs and can break without notice.
- **Two themes lean on cross-domain inference.** The de-skilling and trust-mechanism claims draw on general-AI studies; finance transfer is flagged throughout as inference, not fact.
- **The corpus is 45, not 50,** and skews toward open-access and recent sources — paywalled and older work is under-represented by construction of the method, not by design.
- **Advocacy sources are positioning, not neutral evidence** (CGAP, WEF, McKinsey, Kyriba, InvestSuite) and are graded 🟠 accordingly.

The value of this entry is not that the synthesis was clean. It's that the failure layer is visible, the weak findings are labelled weak, and the one judgment that matters — what the evidence means — was kept human and put on the record to be argued with.
