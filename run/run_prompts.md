# Run Prompts — NotebookLM Synthesis Queries

> Run these in order. Save each raw answer **unedited** to `output/raw_clusters/` before any review.
> Every prompt demands source grounding — do not accept ungrounded answers.
> Claude Code saves output; Gaurav judges what the output means.

---

## Prompt 1 — Theme extraction

**File:** `output/raw_clusters/01_theme_extraction.md`

```
Across all sources, identify the recurring themes about the relationship between trust in AI financial tools, financial literacy, AI literacy, and user outcomes. For each theme:
1. State the theme in one sentence.
2. List the specific sources that support it with their full citations.
3. Note the direction of the relationship (e.g., trust increases adoption regardless of literacy; AI use correlates with reduced critical thinking).

Do not include a theme unless at least two sources support it. Do not invent themes not in the data. For each source you cite, identify the page, section, or passage where the supporting evidence appears.
```

---

## Prompt 2 — Contradiction surfacing

**File:** `output/raw_clusters/02_contradictions.md`

```
Where do the sources disagree or show tension with each other? For each contradiction or tension:
1. State the disagreement clearly (what each side claims).
2. List the specific sources on each side with their citations.
3. Note if the disagreement may be explained by methodology, sample, or context differences (e.g., one study uses CFO surveys, another uses retail investor experiments).

Be specific — do not paraphrase. Quote or closely paraphrase the conflicting claims.
```

---

## Prompt 3 — Evidence-grade map

**File:** `output/raw_clusters/03_evidence_grade_map.md`

```
For each theme you identified in the previous query, produce an evidence-grade map:
1. Theme name.
2. Each supporting source, with: (a) study method, (b) sample size or scope, (c) whether the study is finance-specific or general-AI.
3. A brief note on the strength of the evidence — e.g., "N=117 survey; single country; self-reported" vs "71-article systematic review."

The goal is to show which themes rest on strong multi-method evidence and which rest on single small studies or advocacy reports.
```

---

## Prompt 4 — Quote pull for verification

**File:** `output/raw_clusters/04_quotes_for_verification.md`

```
For each theme from Prompt 1, pull 1–2 short direct excerpts (quotes or close paraphrases) from the supporting sources. For each excerpt:
1. State the theme it supports.
2. Give the exact quote or close paraphrase.
3. Cite the source (title, author, year, and page/section if available).

This is for human verification — a reader will use these to check whether the theme is actually supported by the source text. Accuracy matters more than coverage.
```

---

## Prompt 5 — Counter-thesis check

**File:** `output/raw_clusters/05_counter_thesis.md`

```
What in the sources argues AGAINST the following thesis?

Thesis: "The population least equipped to evaluate financial advice is adopting and trusting AI financial advice fastest; the tools may erode the very competence they claim to build; and overconfidence turns that into measurable harm."

Specifically:
1. Which sources suggest AI financial tools improve financial literacy or outcomes, rather than eroding them?
2. Which sources suggest trust in AI financial tools IS correlated with literacy or competence?
3. Which sources suggest adoption is NOT driven by the least-equipped population?
4. Which sources argue overconfidence does NOT lead to measurable harm?

For each counter-argument, cite the source. Do not omit counter-evidence just because it complicates the thesis — that is the point of this query.
```

> **Why Prompt 5 matters:** Forces the model to argue against the thesis. Exposes confirmation bias in the corpus and in the framing. Document what it surfaces — including if the corpus has too few counter-thesis sources (itself a finding about corpus balance).

---

## Running order and save protocol

1. Run Prompt 1 → save raw output to `output/raw_clusters/01_theme_extraction.md`
2. Run Prompt 2 → save raw output to `output/raw_clusters/02_contradictions.md`
3. Run Prompt 3 → save raw output to `output/raw_clusters/03_evidence_grade_map.md`
4. Run Prompt 4 → save raw output to `output/raw_clusters/04_quotes_for_verification.md`
5. Run Prompt 5 → save raw output to `output/raw_clusters/05_counter_thesis.md`

**Do not edit the raw outputs.** Copy them verbatim. The gap between raw output and verified themes is the documented value of this experiment.

Log every run (timestamp, prompt used, any errors) in `output/capture_log.md` as it happens.
