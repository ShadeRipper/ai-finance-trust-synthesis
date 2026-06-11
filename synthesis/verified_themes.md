# Verified Themes (Gaurav's — post-checking)

> **Gaurav fills this after running all 5 prompts and verifying each theme against the actual source text.**
> Do not fill from the model's output alone. Each theme must be verified against the source it claims to cite.
> Themes that don't survive verification go in the breakage log in `capture_log.md`.

---

## How to use this file

1. Take each theme from `raw_clusters/01_theme_extraction.md`
2. Verify it against the quote/passage in `raw_clusters/04_quotes_for_verification.md`
3. Check the evidence grade from `raw_clusters/03_evidence_grade_map.md`
4. If the theme survives verification: add it below with your confidence rating
5. If it doesn't: log the failure in `capture_log.md` and skip it here

---

## Theme template (copy for each verified theme)

```
### Theme [N]: [One-sentence theme statement]

**Verified:** Yes / Partial / No
**Confidence:** High / Medium / Low

**Supporting sources (verified):**
- [Source title, year] — [what it specifically says]
- [Source title, year] — [what it specifically says]

**Evidence-grade note:**
[e.g., "Rests primarily on one 71-study review (B3) + one large empirical study (A2). Strong." 
or "Three small surveys, all self-reported, all from same region. Weak."]

**Inference flag:**
[If any supporting source is general-AI (not finance-specific), flag it: "E1/Gerlich is general-AI; transfer to finance is an inference, not established."]

**Contradicting sources:**
[From raw_clusters/02_contradictions.md — what argues against this theme]

**My read:**
[Your interpretation — what the theme actually means for the thesis]
```

---

## Verified themes

### Theme 1: Consumer trust in AI financial tools drives adoption more than literacy does, and that gap creates measurable overreliance among users who can't evaluate the advice.

**Verified:** Partial
**Confidence:** Medium

**Supporting sources (verified):**
- Hanson & Ott, 2026 (Journal of Risk and Financial Management, 19(2), 97) — Finds that trust in AI is a stronger predictor of fintech adoption than financial literacy, digital financial literacy, or technological literacy in their sample. Explicitly names this as a vulnerability: consumers adopt without the ability to evaluate. (Finance-specific.)
- Klingbeil, Grützner & Schreck, 2024 (Computers in Human Behavior, 160, 108352) — Incentivized behavioral experiment showing the mere AI label causes overreliance: participants followed AI advice even when it contradicted their own assessment and available context. (General-AI — see inference flag.)
- Eichler & Schwab, 2024 (Frontiers in Behavioral Economics) — 80-article content review concluding robo-advisors do not engage users in learning and instead compensate for lack of expertise, meaning low-literacy users adopt without building competence. (Finance-specific.)

**Evidence-grade note:**
Rests on one small finance-specific survey (Hanson & Ott, N=117 Midwestern college students — weak generalizability), one strong general-AI behavioral experiment (Klingbeil et al., N=319 with incentives — strong internal validity but external transfer to finance is an inference), and one 80-article content review (Eichler & Schwab — moderate, not a PRISMA systematic review). No single piece of strong finance-specific causal evidence; the strength is in convergence across designs.

**Inference flag:**
Klingbeil et al. (2024) is general-AI (an abstract trust game, not a financial decision task). Its "AI label causes overreliance" finding transfers to finance only as an inference. The finance-specific evidence (Hanson & Ott + Eichler & Schwab) carries the finance claim; Klingbeil is corroborating mechanism evidence.

**Contradicting sources:**
Two strands argue against this theme — both important:
1. Algorithm aversion direction: Stradi & Verdickt (2025, N=3,000 incentivized) found average investors are LESS responsive to forecasts when AI is incorporated — aversion, not over-trust. A 2019 HSBC survey cited in the same paper showed 53% unlikely to trust AI robo-advisors. So the "trust drives adoption" pattern does not hold uniformly.
2. Adoption-literacy direction reversed: Eichler & Schwab cite a 2022 study finding higher-literacy users are MORE likely to adopt robo-advisors, and Nourallah et al. (2026) scoping review explicitly states "FRA users are more financially literate... than do other investors." These directly contradict the theme's claim that the less-equipped are adopting fastest — at least for robo-advisors specifically.

**My read:**
The theme survives, but only with an explicit product split that the original framing didn't have. The "trust over literacy" pattern fits AI chatbot / LLM-as-advisor use (where Hanson & Ott + Klingbeil land) — but robo-advisor adoption looks like the opposite pattern: it skews toward more-literate users. The thesis's first claim ("the population least equipped is adopting fastest") needs to specify which AI financial tools — it's defensible for general AI chat-style advice and arguably wrong for robo-advisors. For my insight statements, I should not collapse "AI financial tools" into one category.

---

### Theme 2: Excessive reliance on AI financial tools and automated assistants correlates with cognitive offloading, leading to long-term erosion of critical thinking, independent problem-solving abilities, and objective financial literacy.

**Verified:** Partial
**Confidence:** Low

**Supporting sources (verified):**
- Gerlich, 2025 (Societies, 15(1), 6) — Mixed-methods UK study finding a significant negative correlation between frequent AI tool usage and critical thinking abilities, mediated by increased cognitive offloading. Explicitly frames AI use as cognitive offloading that displaces independent reasoning. (General-AI — virtual assistants, search algorithms, daily cognitive tasks; not finance.)
- Shen & Tamkin, 2026 (arXiv:2601.20245 / Anthropic) — Randomized controlled trial finding "AI use impairs conceptual understanding, code reading, and debugging abilities," with full delegators showing productivity gains "at the cost of learning the library." (The Prompt 4 verification quote stops here; the often-cited "17% lower on mastery quizzes" detail comes via Prompt 2's paraphrase, not the directly verified excerpt.) (General-AI — coding, not finance.)
- Eichler & Schwab, 2024 (Frontiers in Behavioral Economics, 3, 1489159) — 80-article content review concluding robo-advisors "do not actively engage users in the learning process" and instead compensate for lack of expertise, which "might keep inexperienced investors from actively increasing their objective financial literacy." Cites Oberrauch & Kaiser (2024) confirming empirically that robo-advisor users "do not learn from the experience" with no measurable literacy gains. (Finance-specific.)
- Spatola, 2024 (efficiency-accountability tradeoff paper) — Two randomized behavioral experiments (N=136 and N=122 on Prolific) using reasoning tests, finding chatbot assistance tracks automation complacency growing over time and degrades actual reasoning performance. (General-AI — chatbot assistance, not finance.)

**Evidence-grade note:**
The finance-specific evidence is thin and largely secondary: Eichler & Schwab is an 80-article review (not PRISMA) and its strongest empirical citation (Oberrauch & Kaiser 2024) reaches us second-hand through that review. The bulk of the empirical weight — Gerlich (N=666 survey + 50 interviews, but self-reported critical thinking), Shen & Tamkin (RCT on coding tasks), and Spatola (two small Prolific reasoning experiments, N=136 and N=122) — is general-AI. There is no large finance-specific RCT directly measuring financial literacy decline from AI use. Note also the citation instability across prompts: Prompt 1 cited "Alinia AI et al. (2025), 'Overreliance on LLMs'" for arXiv:2509.08010, while Prompt 3 cited "Ibrahim et al. (2025), 'Measuring and Mitigating Overreliance to Build Human-Compatible AI'" — the 2026-06-10 fulltext audit confirmed these are the **same paper** (lead author Lujain Ibrahim; "Alinia AI" is affiliation #9 in the author list, which NotebookLM rendered as an author name with an invented short title). The apparent source-drift was therefore partly citation-rendering instability rather than a shifting evidence base — still a documented tool failure (logged in capture_log.md), but a different one. Ibrahim et al. is explicitly a conceptual review/measurement framework — not new empirical data — adding taxonomy but no independent test of the deskilling claim. Once it is set aside as non-empirical, the empirical load on this theme rests on Gerlich (general-AI), Shen & Tamkin (coding), Spatola (general reasoning), and Eichler & Schwab's review-level citation of Oberrauch & Kaiser — narrower than the prompt list suggests.

**Inference flag:**
REQUIRED. Three of the four strongest supports are general-AI, not finance-specific:
- Gerlich (2025) measures cognitive offloading in everyday AI use (virtual assistants, search) — the financial-literacy transfer is inference, not established.
- Shen & Tamkin (2026) is a coding RCT — transfer to financial reasoning/decision-making is inference. What is directly established: delegating a cognitive task to AI degrades the learner's mastery of that specific task domain.
- Spatola (2024) measures general reasoning under chatbot assistance — finance transfer is inference.

Only Eichler & Schwab (and its citation of Oberrauch & Kaiser) directly establishes the finance claim, and it does so via review rather than primary RCT. The chain "general AI deskilling exists → therefore AI financial tools deskill users financially" is the central inference this theme rests on.

**Contradicting sources:**
Three strands push back, all material:
1. **AI as behavioral scaffolding (Prompt 5, section 1):** "Don't Trust Your Gut" — which Prompt 1 actually cited *in support* of the theme — also reports the Adaptive Financial Advisory Network producing "measurable reductions in loss aversion and overconfidence... improved savings discipline and more balanced portfolio diversification," and notes robo-advisor users are "measurably less susceptible to panic-selling during downturns." Same source cuts both ways depending on which passage is read.
2. **Improved outcomes via LLM advice (Prompt 5, section 1):** Choukhmane et al. (2026) finds following LLM financial advice moves most individuals *closer* to life-cycle theory prescriptions — broader diversification, age-declining equity, larger saving buffers. Outcome-improvement, not erosion.
3. **AI's literacy-improving potential (Prompt 2 Tension 2, Side B):** D'Acunto & Rossi (2023b) argue FRAs have "a potential role in improving financial literacy"; Marak & Ayyagari (2024) describe AI offering "personalised financial education, behavioural nudges, and real-time budgeting tools." Nourallah et al. (2026) scoping review also cites the literacy-improvement potential and finds robo-advisors reduce disposition effect and trend-chasing.

Prompt 2 itself frames Tension 2 as a design-question split: empirical studies of *actual delegation* show degradation; sources claiming literacy benefits often describe *theoretical potential* of nudges and interactive features. That framing is important — it doesn't eliminate the contradiction, but it suggests the form factor matters (passive delegation vs. active educational scaffolding).

**My read:**
What survives: the narrow claim that *passive delegation to AI in a cognitive task domain produces measurable decline in that domain's skill* is well-supported in coding (Shen & Tamkin), reasoning (Spatola), everyday cognition (Gerlich), and — by review-level evidence — robo-advisor financial literacy (Eichler & Schwab citing Oberrauch & Kaiser). What doesn't survive cleanly: the strong version of the theme as written — "long-term erosion of critical thinking, independent problem-solving, and objective financial literacy" as a general consequence of AI financial tool use. Choukhmane et al. and the AFAN evidence show AI can produce *better* observable financial outcomes even if literacy isn't built, and the literacy-improving-AI camp (D'Acunto & Rossi, Marak & Ayyagari, Nourallah) describes a real design space the theme ignores.

Recommended nuance for insight statements: split *outcome quality* from *skill formation*. AI financial tools can simultaneously (a) improve a user's portfolio outcomes and (b) fail to build the user's own competence — and Eichler & Schwab is exactly the source that says this. The honest insight is "AI financial tools tend not to build literacy in users who passively delegate" — which is narrower and defensible — rather than "AI financial tools erode critical thinking." Also flag that the heaviest empirical lifters here are general-AI; the finance-specific causal evidence for *deskilling* (as opposed to *non-learning*) is mostly absent from this corpus.

Interaction with Theme 1: this theme's "passive delegation" risk lands on the same population Theme 1's verification narrowed to — LLM/chat-advice users, not robo-advisor users (who actually skew more literate per Nourallah). The deskilling concern is strongest precisely where the trust-over-literacy concern is strongest. That coherence is real and worth preserving in the synthesis, but it also means both themes are concentrated on the same product surface rather than "AI financial tools" broadly.

---

### Theme 3: When users' subjective financial confidence exceeds their objective literacy (overconfidence), their willingness to use AI financial tools correlates with measurable harm — increased fraud loss and uncritical delegation.

**Verified:** Partial
**Confidence:** Low–Medium (downgraded because two of the three cited "supporting" sources — Kulkarni and Verma — contain elements that either contradict or do not directly support the "exacerbates" framing; the theme effectively rests on a single interaction term in Chawla.)

**Supporting sources (verified):**
- Chawla, Joseph, White & Scantling, 2026 (International Journal of Financial Studies, 14(6), 137) — Finds that overconfidence is positively associated with fraud loss specifically among individuals willing to use AI for financial advice, and the association is absent among those unwilling to use AI. The mechanism stated: "overconfident users may accept AI-generated financial information with less verification, trusting their ability to distinguish sound from fraudulent advice." (Finance-specific.)
- Kulkarni, Patil & Pramod, 2025 (Cogent Economics & Finance, 13(1), 2571403) — SEM study of N=461 Indian retail investors examining how robo-advisor design features interact with behavioural biases including overconfidence. Theme citation rests on the hypothesis-development section linking overconfidence to investment decisions via AI tools. (Finance-specific.)
- Verma, Schulze, Goswami & Upreti, 2025 (Frontiers in Artificial Intelligence, 8, 1623534) — Survey of Indian investors examining overconfidence bias as a driver of *resistance* to financial robo-advisors (Section 3.4). Note: Verma frames overconfidence as reducing AI uptake, which is in tension with the theme's "overconfidence + AI = harm" framing and arguably belongs partly in the contradicting column. (Finance-specific.)

**Evidence-grade note:**
Rests on one strong large-N study (Chawla et al., N=3,689 fraud-targeted respondents drawn from a nationally representative 2024 NFCS sample of 25,539 — cross-sectional, self-reported but the dataset is gold-standard for U.S. fraud research), and two moderate single-country SEM/survey studies in India (Kulkarni N=461; Verma N not detailed in excerpt). Methods do not converge: Chawla tests an interaction in observational fraud data, Kulkarni argues AI design features neutralize overconfidence, Verma frames overconfidence as a driver of resistance. The "exacerbates" claim is carried almost entirely by Chawla's interaction term.

**Inference flag:**
Not required — all three cited sources are finance-specific.

**Contradicting sources:**
Multiple serious counter-strands, most internal to the theme's own evidence base:
1. Chawla et al.'s main effect contradicts a simpler version of the theme. The Prompt 5 counter-thesis surfaces that overconfidence alone ("financial knowledge miscalibration was not significantly associated with losing money to fraud") was NOT a significant standalone predictor of fraud loss. The harm only emerges as the INTERACTION (overconfidence × willingness to use AI). Additionally, Chawla found willingness to use AI was generally associated with LOWER odds of fraud loss across models — meaning AI use is protective on average and only harmful for the overconfident subgroup.
2. Kulkarni et al. argues the opposite causal direction: AI tool design features actively neutralize overconfidence. Specifically, "personalisation lowers overconfidence by showing how customised advice promotes reliance on system recommendations rather than one's perceived competence level." Under this view, AI doesn't exacerbate overconfidence vulnerability — it suppresses it. This is one of the same three sources cited as SUPPORTING the theme, which is a structural problem with the theme as originally framed.
3. From Prompt 5 #2: Kulkarni separately finds "financially aware persons are better aware of their cognitive limitations and are more inclined to trust RA's unbiased counsel" — linking competence to trust, which complicates the overconfidence-as-driver framing.
4. From Prompt 5 #1: "Don't Trust Your Gut: AI And Behavioral Finance Applications In Investment Decision-Making" reports that an Adaptive Financial Advisory Network produced "measurable reductions in loss aversion and overconfidence... as well as improved savings discipline and more balanced portfolio diversification," and that robo-advisor users are "measurably less susceptible to panic-selling during downturns." This argues AI tools actively suppress overconfidence harm rather than amplifying it — a second source (alongside Kulkarni) pointing in the opposite direction from the theme.

**My read:**
The theme survives in a narrower form: overconfidence interacted with AI use predicts fraud loss in one large U.S. dataset (Chawla). What does NOT survive is the broader "overconfidence + AI = harm" framing — the main effect of overconfidence is null in the strongest study, one of the three supporting sources (Kulkarni) literally argues AI design neutralizes overconfidence, and a separate AFAN finding shows AI tools producing measurable reductions in overconfidence and panic-selling. For insight statements I should: (a) lead with the Chawla interaction finding precisely — "among consumers willing to use AI for financial advice, overconfidence predicted fraud loss" — not "overconfidence + AI causes harm" generically; (b) explicitly flag that AI willingness was protective on average and harmful only for the overconfident subgroup, which is a more interesting and defensible story than "AI amplifies bad judgment"; (c) acknowledge the Kulkarni/AFAN counter-argument that well-designed AI may suppress overconfidence — so the harm is not a property of "AI" in general but of un-personalized or low-friction AI advice channels where verification friction is absent. This theme interacts with Theme 1: the population that trusts AI without literacy (Theme 1) overlaps with the overconfident-and-willing-to-use-AI subgroup that Chawla identifies as the fraud-loss carrier — that's the actionable seam.

---

### Theme 4: Higher financial and AI literacy calibrates trust in AI financial tools — producing algorithm appreciation at baseline, sharper trust decline after errors, and stronger recovery after explanations.

**Verified:** Yes
**Confidence:** High

**Supporting sources (verified):**
- Han & Ko, 2025 (Behavioral Sciences, 15(10), 1370) — Two mixed-design behavioral experiments find algorithmic advisors yield higher trust, satisfaction, and reliance intention than human advisors at baseline, but "financial literacy moderated these patterns, with higher-expertise users showing sharper decline after errors and stronger recovery following explanations." Directly establishes the calibration-by-literacy mechanism in a finance task. (Finance-specific.)
- Stradi & Verdickt, 2025 (Algorithm Aversion, Appreciation, and Investor Return Beliefs) — Three incentivized experiments (total N=3,000) measuring mathematical belief updating against priors find that while the average investor shows algorithm aversion, "investors with high levels of AI literacy update their return beliefs toward the signal relatively more when receiving AI forecasts, consistent with algorithm appreciation." Establishes that literacy flips aversion into appreciation. (Finance-specific.)
- Romeo & Conti, 2025 (AI & SOCIETY, "Exploring automation bias in human–AI collaboration") — PRISMA systematic review of 35 experimental studies concludes "Higher levels of AI literacy enable appropriate reliance on automation," citing Horowitz & Kahn (2024) that those with minimal AI background are more prone to aversion while those with extensive AI knowledge show "the most balanced reliance." (General-AI with finance sub-section — see inference flag.)

**Evidence-grade note:**
Strongest evidence base of any theme in the corpus. Han & Ko combine two mixed-design behavioral experiments (N=189 + N=294) with repeated-measures tracking of trust trajectories — rigorous internal validity for the dynamic error-and-repair claim, though both samples are drawn from a single South Korean panel database, a minor external validity caveat. Stradi & Verdickt run three incentivized experiments totaling N=3,000 U.S. investors with mathematical belief-updating measured against baseline priors — very strong external and internal validity for the literacy-as-calibrator claim in finance. Romeo & Conti is a PRISMA SLR aggregating 35 experimental studies (2015–2025) — strong synthesis. Two finance-specific empirical pieces plus one rigorous general-AI review with finance sub-sections converging on the same pattern.

**Inference flag:**
Romeo & Conti (2025) is a general-AI PRISMA review covering finance, healthcare, and other domains. Its "AI literacy enables appropriate reliance" conclusion transfers to finance as an inference, supported by their finance sub-section. The finance-specific claim is directly carried by Han & Ko and Stradi & Verdickt; Romeo & Conti is corroborating cross-domain meta-evidence. The Horowitz & Kahn (2024) finding cited within Romeo & Conti is general-AI background-knowledge research, not a finance-task study.

**Contradicting sources:**
The theme is unusually well-supported and survives most adversarial probes, but three strands of tension remain:
1. From Prompt 2 Tension 1 (aversion vs. appreciation): This theme actually reconciles rather than is contradicted by the tension — Han & Ko explicitly note that algorithm appreciation dominates initial encounters while aversion emerges after error observations. But the broader Stradi & Verdickt finding that the *average* investor shows aversion implies the appreciation pattern is not universal — it is conditional on literacy. If most users are not high-literacy, the theme's "calibration" benefit applies to a minority.
2. From Prompt 2 Tension 2 (AI's impact on skill formation): Oberrauch & Kaiser (2024) and Eichler & Schwab (2024) find robo-advisor use does not raise financial literacy — implying the calibrator (literacy) cannot be built by the tool itself, so the calibration benefit is exogenous to AI use and cannot be expected to self-correct over time.
3. From Prompt 5 section 1 and 2: Choukhmane et al. (2026) and the AFAN evidence in "Don't Trust Your Gut" suggest AI may improve outcomes broadly, not only for high-literacy users — slightly softening the "literacy is required for appropriate calibration" claim. Kulkarni et al. (2025) directly support the literacy-trust link ("financially aware persons... are more inclined to trust RA's unbiased counsel"), reinforcing rather than contradicting the theme.

**My read:**
The theme survives cleanly — this is the strongest-supported claim in the corpus, with a finance-specific behavioral experiment, a large incentivized finance experiment, and a PRISMA review all converging. What does NOT survive is any implied universality: the calibration effect is conditional on users actually having higher literacy, which Prompt 5 evidence shows is a minority (FRA users skew literate, but the broader population the thesis is concerned with does not). The important cross-theme interaction to flag: this theme complicates Theme 1. If literacy calibrates trust appropriately, then the Theme 1 claim that "trust drives adoption regardless of literacy" needs to be re-scoped — it is the *low-literacy* population where trust-without-calibration creates vulnerability; the *high-literacy* population shows appropriate trust calibration (skepticism after errors, recovery after explanations). For insight statements, recommend the nuance: literacy does not just affect adoption rates — it changes the *shape* of the trust trajectory (baseline level, error sensitivity, repair sensitivity). The practical implication for product design is that explanation/repair mechanisms only pay off for users with the background knowledge to evaluate them, which means transparency features may widen rather than close the literacy gap. Do not frame literacy as a binary "protective factor" — it is a calibrator that makes trust responsive to evidence rather than absolute.
