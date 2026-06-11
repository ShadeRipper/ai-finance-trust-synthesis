# Corpus Master — AI Research Synthesis Experiment

> **⚠️ Final corpus status (post-import, 2026-06-09):** 45 of the 50 sources below are in the indexed corpus. Five never made it in — **A13** and **D6** (ResearchGate access-blocked), **E6** (AEI PDF 404), **B10** and **C9** (paywalled ScienceDirect, no free copy located). Their absence and the coverage judgment for each is logged in `output/capture_log.md` (breakage rows 4–7). E2 was indexed once (arXiv abstract deduplicated against the uploaded PDF).

> **50 studies total.** Flat list — do NOT pre-cluster. Clustering happens in the run.
> Studies span very different evidence grades. A 71-study review ≠ a N=117 survey. Do not weight equally.
> Sources tagged with evidence grade: 🟢 systematic review / meta-analysis | 🟡 empirical study (survey/experiment) | 🔵 field study / mixed-method | 🟠 advocacy / industry report (flag as positioning)

---

## SEED STUDIES (20 included — do not re-source)

### Arm A — Trust, literacy, and the decoupling (core)

**A1.** *Trust in Financial Technology* — JRFM 2026, 19(2):97
- **Method/Sample:** Survey, N=117
- **Key finding:** Trust in AI had no significant correlation with any literacy measure; trust was the sole predictor of fintech use → adoption is trust-driven, not competence-driven.
- **URL:** https://www.mdpi.com/1911-8074/19/2/97
- **Evidence grade:** 🟡 Empirical survey — small N; useful for trust/literacy decoupling claim

**A2.** *AI for Financial Advice, Fraud Loss & Knowledge Miscalibration* — IJFS 2026, 14(6):137
- **Method/Sample:** NFCS 2024 dataset; regression
- **Key finding:** Significant interaction: willingness to use AI × overconfidence predicts fraud loss.
- **URL:** https://doi.org/10.3390/ijfs14060137
- **Evidence grade:** 🟡 Empirical (large national dataset) — strong for overconfidence × fraud claim

**A3.** *Trust Formation, Error Impact & Repair in Human–AI Financial Advisory* — PMC
- **Method/Sample:** Two experiments, N=189 and N=294
- **Key finding:** Algorithmic appreciation initially; single error → big trust drop; financial literacy moderates (high-literacy = sharper drop + stronger recovery).
- **URL:** https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12561693/
- **Evidence grade:** 🟡 Experimental — notable for literacy-as-moderator finding

**A4.** *Explainable-AI fraud detection / DFL behavioral proxies* — ScienceDirect 2026
- **Method/Sample:** Behavioral study with digital-financial-literacy proxies
- **Key finding:** Low digital-financial-literacy + overconfidence → elevated fraud vulnerability; "illusion of invulnerability."
- **URL:** https://www.sciencedirect.com/science/article/pii/S2214845026000608
- **Evidence grade:** 🟡 Empirical — overconfidence + DFL finding strong

**A5.** *Don't Trust Your Gut: AI & Behavioral Finance* — InvestSuite (synthesizing Lisauskiene & Darskuviene 2025; Khan et al. 2024)
- **Method/Sample:** Synthesis / commentary
- **Key finding:** Algorithmic deference erodes literacy over time — more dependent, not more capable; awareness ≠ enough to override bias.
- **URL:** https://www.investsuite.com/insights/blogs/don-t-trust-your-gut-ai-and-behavioral-finance-applications-in-investment-decision-making
- **Evidence grade:** 🟠 Industry commentary — treat as positioning; underlying papers stronger

---

### Arm B — Robo-advisors: adoption mechanics & behavioral effects

**B1.** *AI attitudes & resistance to robo-advisors* — Frontiers in AI 2025 (India)
- **Method/Sample:** Survey, India sample (Tier-II/III cities included)
- **Key finding:** Overconfidence present; inertia strongest barrier; trust/relationship-bound; Tier-II/III trust issues noted.
- **URL:** https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1623534/full
- **Evidence grade:** 🟡 Empirical survey — geographically specific; useful for adoption mechanics

**B2.** *Robo-advisors in behavioural finance* — Cogent/T&F 2025
- **Method/Sample:** N=461, SEM (structural equation modeling)
- **Key finding:** Robo-advisors influence loss-aversion and overconfidence biases, driving more usage.
- **URL:** https://www.tandfonline.com/doi/full/10.1080/23322039.2025.2571403
- **Evidence grade:** 🟡 Empirical (SEM) — solid for bias-reinforcement claim

**B3.** *Evolution of Robo-Advisors: systematic review* — Wiley IJCS 2025
- **Method/Sample:** Systematic review of 71 articles
- **Key finding:** Adoption driven by attitude/social influence; literacy and trust mediate/moderate.
- **URL:** https://onlinelibrary.wiley.com/doi/10.1111/ijcs.70131
- **Evidence grade:** 🟢 Systematic review (71 articles) — highest-weight source in Arm B

**B4.** *Financial robo-advisors: scoping review* — ScienceDirect 2026
- **Method/Sample:** Scoping review
- **Key finding:** Propensity to delegate rises with trust in the algorithm; experience reduces perceived risk.
- **URL:** https://www.sciencedirect.com/science/article/pii/S2214635026000201
- **Evidence grade:** 🟢 Scoping review — good for delegation-trust link

**B5.** *Robo-advisors redefining wealth management* — ScienceDirect 2026
- **Method/Sample:** Review/conceptual
- **Key finding:** Democratize access; outcomes framed as return max, risk min, inclusion.
- **URL:** https://www.sciencedirect.com/science/article/pii/S3050700626000022
- **Evidence grade:** 🟠 Conceptual/review — inclusion framing; flag optimism bias

**B6.** *Customer Trust & Satisfaction with Robo-Adviser Technology* — FPA Journal 2024
- **Method/Sample:** Mixed evidence synthesis; ~$870B robo-AUM 2022 figure
- **Key finding:** Mixed evidence on algorithmic appreciation → trust.
- **URL:** https://www.financialplanningassociation.org/learning/publications/journal/AUG24-customer-trust-and-satisfaction-robo-adviser-technology-OPEN
- **Evidence grade:** 🟡 Review with mixed evidence — useful for nuance / counter-thesis

---

### Arm C — Literacy baseline & the inclusion narrative

**C1.** *Americans' financial literacy at 10-year low* — TIAA/CBS 2025
- **Method/Sample:** National survey
- **Key finding:** 47% correct (down from 52%); very-low-literacy share up to 25%; "system too complex"; low literacy 4× more likely to struggle.
- **URL:** https://www.cbsnews.com/news/financial-literacy-10-year-low/
- **Evidence grade:** 🟡 Survey (national) — strong baseline for literacy decline

**C2.** *AI's Promise: A New Era for Financial Inclusion* — CGAP 2025
- **Method/Sample:** Advocacy / synthesis
- **Key finding:** AI literacy apps + conversational interfaces for low-literacy/remote users.
- **URL:** https://www.cgap.org/blog/ais-promise-new-era-for-financial-inclusion
- **Evidence grade:** 🟠 Advocacy (CGAP) — flag as positioning; inclusion narrative, not outcome data

**C3.** *The new frontier of AI-powered financial inclusion* — WEF 2025
- **Method/Sample:** Advocacy / synthesis
- **Key finding:** Voice-first local-dialect interfaces; alt-data credit scoring.
- **URL:** https://www.weforum.org/stories/2025/12/this-is-what-the-new-frontier-of-ai-powered-financial-inclusion-looks-like/
- **Evidence grade:** 🟠 Advocacy (WEF) — flag as positioning; no outcome data

**C4.** *Trustworthy AI fosters adoption in financial advisory* — Springer Discover AI 2026 (Thailand)
- **Method/Sample:** Survey/structural model, Thailand
- **Key finding:** Advisor shortage (593 planners, <0.001% pop); AI advisors to bridge gap; trust determinants mapped.
- **URL:** https://link.springer.com/article/10.1007/s44163-026-01451-5
- **Evidence grade:** 🟡 Empirical (geographically specific) — useful for advisor-gap claim

---

### Arm D — Institutional trust gap & the trust paradox

**D1.** *US CFO 2025 Survey* — Kyriba
- **Method/Sample:** Survey, N=1,000 CFOs
- **Key finding:** Trust gap (security/privacy/accuracy); 76% say AI literacy vital for future CFOs.
- **URL:** https://www.kyriba.com/blog/us-cfos-share-insights-on-ai-adoption-in-finance/
- **Evidence grade:** 🟠 Industry survey — institutional perspective; vendor-adjacent

**D2.** *AI Adoption Trends 2026 / trust paradox* — Informatica
- **Method/Sample:** Survey, N=600 data leaders
- **Key finding:** 65% trust the data, but 75% need data-literacy and 74% AI-literacy upskilling; "blind trust = Achilles' heel."
- **URL:** https://www.informatica.com/blogs/cdo-insights-2026-ai-adoption-accelerates-but-trust-and-governance-lag-behind.html
- **Evidence grade:** 🟠 Vendor survey — flag positioning; institutional literacy gap claim useful

**D3.** *State of AI Trust 2026* — McKinsey
- **Method/Sample:** Survey, ~500 organizations
- **Key finding:** Agentic shift; knowledge/training gaps the leading barrier to responsible AI; maturity low.
- **URL:** https://www.mckinsey.com/capabilities/tech-and-ai/our-insights/tech-forward/state-of-ai-trust-in-2026-shifting-to-the-agentic-era
- **Evidence grade:** 🟠 Consulting survey — broad, agentic-era framing; flag consulting bias

---

### Arm E — Cognitive offloading & de-skilling (the erosion mechanism)

**E1.** *AI Tools in Society: Cognitive Offloading & Critical Thinking* — Gerlich 2025, Societies 15(1):6
- **Method/Sample:** Survey + structural model, N=666
- **Key finding:** Negative correlation AI use ↔ critical thinking, mediated by cognitive offloading; younger users more vulnerable; education moderates; relationship non-linear.
- **URL:** https://www.mdpi.com/2075-4698/15/1/6
- **Evidence grade:** 🟡 Empirical (N=666) — ⚠️ GENERAL-AI, not finance-specific. Transfer = inference.

**E2.** *Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task* — Kosmyna et al. 2025, MIT Media Lab
- **Method/Sample:** EEG experiment, 3-group longitudinal (LLM / Search Engine / Brain-only), 4 sessions over 4 months
- **Key finding:** LLM users consistently underperformed at neural, linguistic, and behavioral levels over 4 months; reduced alpha/beta connectivity = under-engagement; cognitive debt accumulates over time with AI use.
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC12723506/
- **Evidence grade:** 🟡 Experimental (EEG + NLP + longitudinal) — ⚠️ GENERAL-AI (essay writing), not finance-specific. Transfer = inference. Stronger design than Gerlich (longitudinal + neural measures).

---

## APPROVED ADDITIONAL STUDIES (30 — all approved by Gaurav)

### Arm A — Trust, Literacy & Decoupling (8 more)

**A6.** *Algorithm Aversion, Appreciation, and Investor Return Beliefs* — Stradi & Verdickt 2024
- **Method/Sample:** 4 incentivized experiments, N=3,400 U.S. participants
- **Key finding:** Average investor is algorithm-averse with AI analyst forecasts; sophisticated investors and those with higher AI literacy show algorithm appreciation. Retail vs. institutional trust split.
- **URL:** https://papers.ssrn.com/sol3/Delivery.cfm/4952791.pdf?abstractid=4952791&mirid=1
- **Evidence grade:** 🟡 Working paper (large N, 4 experiments) — pending peer review; finance-specific

**A7.** *Trust Dynamics in Financial Decision Making: Behavioral Responses to AI and Human Expert Advice Following Structural Breaks* — Behavioral Sciences 2024
- **Method/Sample:** Experiment, N=157 (MTurk); stock price forecasting
- **Key finding:** AI trust more resilient to sustained market-level shifts than human expert trust. Counter-thesis candidate.
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11505338/
- **Evidence grade:** 🟡 Experimental (finance-specific) — MTurk sample; single domain

**A8.** *Trust and Reliance on AI — An Experimental Study on the Extent and Costs of Overreliance* — Computers in Human Behavior 2024
- **Method/Sample:** Behavioral experiment
- **Key finding:** Mere knowledge that advice is AI-generated causes overreliance even when it contradicts contextual information. Documented costs for third parties.
- **URL:** https://www.sciencedirect.com/science/article/pii/S0747563224002206
- **Evidence grade:** 🟡 Experimental — ⚠️ not finance-specific; mechanism transfer = inference

**A9.** *Algorithm Appreciation or Aversion: The Effects of Accuracy Disclosure on Users' Reliance on Algorithmic Suggestions* — Behaviour & IT, T&F 2025
- **Method/Sample:** Experimental
- **Key finding:** Accuracy disclosure shifts users from aversion to appreciation — but only for users who can evaluate accuracy, i.e., literacy moderates.
- **URL:** https://www.tandfonline.com/doi/full/10.1080/0144929X.2025.2535732
- **Evidence grade:** 🟡 Experimental — not finance-specific; general HCI

**A10.** *LLMs Can't Be Trusted for Financial Advice* — FPA Journal, May 2024
- **Method/Sample:** Evaluative; financial planning professionals tested LLMs on financial decision prompts
- **Key finding:** LLM responses "seemingly authoritative but riddled with arithmetic and critical-thinking mistakes"; participants overestimated GPT accuracy at 79.3%.
- **URL:** https://www.financialplanningassociation.org/learning/publications/journal/MAY24-llms-cant-be-trusted-financial-advice-OPEN
- **Evidence grade:** 🟡 Evaluative (practitioner publication) — finance-specific; not an RCT

**A11.** *AI Financial Advice: Supply, Demand, and Life Cycle Implications* — De Silva, working paper
- **Method/Sample:** Theoretical / economic modeling
- **Key finding:** Models the demand-shift as AI advice enters market — who uses it, at what life stage, and implications for financial outcomes.
- **URL:** https://www.timdesilva.me/files/papers/llm_advice.pdf
- **Evidence grade:** 🟠 Working paper, theoretical — flag as modeling, not empirical; finance-specific

**A12.** *Exploring Automation Bias in Human–AI Collaboration: A Review and Implications for Explainable AI* — AI & Society, Springer 2025
- **Method/Sample:** Systematic review
- **Key finding:** Taxonomy of automation bias mechanisms; bias amplifies when AI "appears accurate"; XAI proposed as mitigation.
- **URL:** https://link.springer.com/article/10.1007/s00146-025-02422-7
- **Evidence grade:** 🟢 Review — ⚠️ not finance-specific; general HCI/AI

**A13.** *Using Large Language Models for Financial Advice* — Research paper 2025
- **Method/Sample:** Evaluation study
- **Key finding:** LLMs achieve 58–67% accuracy on financial literacy tests; exhibit anchoring and overconfidence; fine-tuning on financial data can exacerbate irrational tendencies.
- **URL:** https://www.researchgate.net/publication/388904444_Using_Large_Language_Models_for_Financial_Advice
- **Evidence grade:** 🟡 Evaluative study — finance-specific; verify peer review status

---

### Arm B — Robo-Advisors: Outcomes, Demographics, Behavior (6 more)

**B7.** *Differences in Investment Behavior: A Quantitative Study on the Effects of Robo-Advisors and Human Financial Advisors* — JABE 2024
- **Method/Sample:** Quantitative comparative
- **Key finding:** Robo-advisor adopters show 15.8% drop in volatility and 27.6% reduction in idiosyncratic risk; improved Sharpe ratios. Counter-thesis: outcome improvement is real — but outcome improvement ≠ competence development.
- **URL:** https://articlegateway.com/index.php/JABE/article/view/7607
- **Evidence grade:** 🟡 Quantitative comparative — finance-specific; verify sample details

**B8.** *Evaluating Robo-Advisors Through Behavioral Finance: A Critical Review of Technology Potential, Rationality, and Investor Expectations* — Frontiers in Behavioral Economics 2024
- **Method/Sample:** Critical review
- **Key finding:** Gamification risks in robo-advisor design (push notifications, badges, swipe-to-trade) may boost engagement but encourage impulsive behavior and poor risk assessment.
- **URL:** https://www.frontiersin.org/journals/behavioral-economics/articles/10.3389/frbhe.2024.1489159/full
- **Evidence grade:** 🟡 Critical review — finance-specific; design-harm framing

**B9.** *Robo-Advisors: A Systematic Literature Review* — Finance Research Letters / ScienceDirect 2024
- **Method/Sample:** Systematic literature review
- **Key finding:** Adoption driven by trust and perceived usefulness; mixed results on outcomes; demographic adoption splits documented.
- **URL:** https://www.sciencedirect.com/science/article/abs/pii/S1544612324001491
- **Evidence grade:** 🟢 Systematic review — finance-specific

**B10.** *The Potential Use of Robo-Advisors Among the Young Generation: Evidence from Italy* — Finance Research Letters / ScienceDirect 2023
- **Method/Sample:** Survey, Italy, younger cohort
- **Key finding:** Low-literacy young users rely more on interface simplicity than competence judgment when trusting robo-advisors. Demographic split evidence.
- **URL:** https://www.sciencedirect.com/science/article/abs/pii/S1544612322002835
- **Evidence grade:** 🟡 Survey — finance-specific; 2023 (slightly outside window); geographically specific

**B11.** *Robo-Advisors Beyond Automation: Principles and Roadmap* — arXiv 2025
- **Method/Sample:** Conceptual / roadmap
- **Key finding:** Argues for human-in-the-loop design in next-gen robo-advisors; behavioral design principles for responsible automation.
- **URL:** https://arxiv.org/pdf/2509.09922
- **Evidence grade:** 🟠 Preprint — not peer-reviewed; conceptual, not empirical

**B12.** *An Integrative Perspective on Algorithm Aversion and Appreciation in Decision-Making* — MIS Quarterly 2024
- **Method/Sample:** Integrative review / meta-analytic synthesis
- **Key finding:** Conditions under which aversion vs. appreciation dominates; experience, transparency, and stakes all moderate the relationship.
- **URL:** https://misq.umn.edu/misq/article/48/4/1575/2300/An-Integrative-Perspective-on-Algorithm-Aversion
- **Evidence grade:** 🟢 Integrative review (top-tier IS journal) — ⚠️ not finance-specific; general decision-making

---

### Arm C — Literacy Baseline & Inclusion: Measured Outcomes (6 more)

**C5.** *OECD/INFE 2023 International Survey of Adult Financial Literacy* — OECD 2023
- **Method/Sample:** Nationally representative surveys, 39 countries
- **Key finding:** Only 56% of adults globally achieve minimum target score for financial knowledge; wide cross-country variation; digital financial literacy dimensions included.
- **URL:** https://www.oecd.org/content/dam/oecd/en/publications/reports/2023/12/oecd-infe-2023-international-survey-of-adult-financial-literacy_8ce94e2c/56003a32-en.pdf
- **Evidence grade:** 🟢 Large-scale multi-country survey — strongest cross-national literacy baseline

**C6.** *Assessing Financial Literacy Among the Young* — GFLEC Working Paper 2024
- **Method/Sample:** Cross-wave analysis of PISA financial literacy data (2012–2022)
- **Key finding:** Longitudinal youth literacy trends; determinants of improvement or decline across four assessment waves.
- **URL:** https://gflec.org/wp-content/uploads/2024/06/GFLEC-WP2024-3.pdf
- **Evidence grade:** 🟡 Cross-wave longitudinal analysis — youth-specific; strong methodology

**C7.** *PISA 2022 Results (Volume IV): How Financially Smart Are Students?* — OECD 2024
- **Method/Sample:** Standardized assessment, 20 countries, 15-year-old students
- **Key finding:** 18% of students below basic financial literacy proficiency; new digital financial risk indicators; gap between digital-native tech comfort and financial judgment.
- **URL:** https://www.oecd.org/content/dam/oecd/en/publications/reports/2024/06/pisa-2022-results-volume-iv_125a58b3/5a849c2a-en.pdf
- **Evidence grade:** 🟢 Standardized cross-national assessment — strongest youth literacy source

**C8.** *AI for Financial Inclusion and Sustainable Development: A Systematic Literature Review* — Springer Discover AI 2025
- **Method/Sample:** Systematic literature review, PRISMA, 2017–2025
- **Key finding:** AI holds transformative potential for financial inclusion but outcome data is sparse relative to the promise literature. Gap between advocacy claims and measured results is itself a finding.
- **URL:** https://link.springer.com/article/10.1007/s44163-025-00668-0
- **Evidence grade:** 🟢 Systematic review — useful for balancing advocacy pieces (C2, C3) in corpus

**C9.** *From Algorithms to Access: Role of AI in Revolutionizing Financial Inclusion* — ScienceDirect 2025
- **Method/Sample:** Review
- **Key finding:** Documents credit scoring and access improvements; notes risk that AI algorithms without inclusive design intent can deepen exclusion.
- **URL:** https://www.sciencedirect.com/science/article/abs/pii/S0160791X2500288X
- **Evidence grade:** 🟡 Review — inclusion ≠ guaranteed; nuanced counter to WEF/CGAP framing

**C10.** *Harnessing AI to Enhance Financial Inclusion: Insights from a Cross-Sectional Study* — Futurity Economics & Law 2025
- **Method/Sample:** Cross-sectional survey
- **Key finding:** Quantitative evidence on AI financial inclusion effects; cross-sectional design limits causal claims.
- **URL:** https://www.futurity-econlaw.com/index.php/FEL/article/view/322
- **Evidence grade:** 🟡 Cross-sectional survey — verify journal tier before weighting

---

### Arm D — Institutional Trust Gap & Governance (5 more)

**D4.** *AI Act: Implications for the EU Banking and Payments Sector* — EBA Factsheet, November 2025
- **Method/Sample:** Regulatory mapping exercise across EBA-supervised institutions
- **Key finding:** Majority of AI use cases in banking are high-risk under EU AI Act; creditworthiness/credit-scoring AI explicitly listed; compliance framework being built for 2026 full application.
- **URL:** https://www.eba.europa.eu/sites/default/files/2025-11/d8b999ce-a1d9-4964-9606-971bbc2aaf89/AI%20Act%20implications%20for%20the%20EU%20banking%20sector.pdf
- **Evidence grade:** 🟠 Regulatory report — authoritative; not peer-reviewed research; primary governance source

**D5.** *XAI-Compliance-by-Design: A Modular Framework for GDPR- and AI Act-Aligned Decision Transparency in High-Risk AI Systems* — MDPI Laws 2026
- **Method/Sample:** Framework / case study
- **Key finding:** Evidence-centric governance pipeline for audit-ready XAI compliance; explainability as compliance requirement, not optional, by August 2026.
- **URL:** https://www.mdpi.com/2624-800X/6/2/43
- **Evidence grade:** 🟡 Framework paper — governance-architecture implications; not an outcome study

**D6.** *Explainable AI as a Tool for Regulatory Compliance in Financial Institutions* — Research paper
- **Method/Sample:** Review
- **Key finding:** XAI alignment with model risk management, reporting obligations, and ethical finance; regulators increasingly expect human validation of AI decisions affecting users.
- **URL:** https://www.researchgate.net/publication/400280888_Explainable_AI_as_a_Tool_for_Regulatory_Compliance_in_Financial_Institutions
- **Evidence grade:** 🟡 Review — verify journal; regulatory-requirements framing

**D7.** *Engineering Explainable AI Systems for GDPR-Aligned Decision Transparency* — MDPI Laws 2025
- **Method/Sample:** Framework
- **Key finding:** XAI-Compliance lifecycle framework; audit trail requirements throughout AI lifecycle; routes explainability into structured evidence.
- **URL:** https://www.mdpi.com/2624-800X/6/1/7
- **Evidence grade:** 🟡 Framework paper — complements D5; check overlap before weighting both equally

**D8.** *EU AI Act for Financial Services: What Banks and Insurers Must Do* — Legal analysis 2025
- **Method/Sample:** Policy analysis
- **Key finding:** Operational compliance implications for financial institutions under high-risk AI classification; consumer-facing tools most affected.
- **URL:** https://alicelabs.ai/en/insights/eu-ai-act-for-financial-services
- **Evidence grade:** 🟠 Industry/legal analysis — practitioner framing; flag as positioning

---

### Arm E — De-Skilling & Overreliance (5 more)

**E3.** *How AI Impacts Skill Formation* — Shen & Tamkin, arXiv 2026
- **Method/Sample:** Randomized experiment (coding domain)
- **Key finding:** AI use caused 17% lower comprehension scores vs no-AI condition; delegation pattern = skill loss; six interaction patterns identified — only three preserve learning. Strongest de-skilling mechanism paper.
- **URL:** https://arxiv.org/abs/2601.20245
- **Evidence grade:** 🟡 Randomized experiment — ⚠️ coding domain, not finance. Transfer = inference. Well-designed.

**E4.** *The Efficiency-Accountability Tradeoff in AI Integration: Effects on Human Performance and Over-Reliance* — ScienceDirect 2024
- **Method/Sample:** Experimental
- **Key finding:** Accountability pressures reduce overreliance; efficiency framing increases it. Mechanism: how task framing shapes the overreliance dynamic.
- **URL:** https://www.sciencedirect.com/science/article/pii/S2949882124000598
- **Evidence grade:** 🟡 Experimental — ⚠️ not finance-specific; mechanism transfer = inference

**E5.** *Measuring and Mitigating Overreliance to Build Human-Compatible AI* — arXiv 2025
- **Method/Sample:** Survey + framework
- **Key finding:** Formal definition and operationalization of overreliance; proposes measurement protocol; documents 27.7% reduction in decision-making skills in students relying heavily on AI dialogue systems.
- **URL:** https://arxiv.org/pdf/2509.08010
- **Evidence grade:** 🟠 Preprint — not peer-reviewed; useful for operationalization; ⚠️ not finance-specific

**E6.** *De-Skilling the Knowledge Economy* — AEI/COSM 2025
- **Method/Sample:** Policy essay / synthesis
- **Key finding:** Documents de-skilling pattern across knowledge workers using AI; historical parallels to prior technological transitions; names financial services as high-risk domain.
- **URL:** https://cosm.aei.org/wp-content/uploads/2025/06/De-Skilling-the-Knowledge-Economy-1.pdf
- **Evidence grade:** 🟠 Policy essay — flag as advocacy-adjacent; not peer-reviewed

**E7.** *How AI Assistance Impacts the Formation of Coding Skills* — Anthropic Research 2025
- **Method/Sample:** Experiment (companion to Shen & Tamkin)
- **Key finding:** AI assistance correlated with reduced skill formation; depth of engagement with the problem — not just presence/absence of AI — determines skill outcome.
- **URL:** https://www.anthropic.com/research/AI-assistance-coding-skills
- **Evidence grade:** 🟡 Empirical study — ⚠️ coding domain. Note: same research thread as E3 — do not double-weight; treat together.

---

## Import checklist

- [ ] All 20 seed studies confirmed importable (URL or PDF)
- [ ] ~30 candidates presented to Gaurav, approved list finalized
- [ ] Total sources ≤ NotebookLM tier cap (50 needs Plus; recommend Pro)
- [ ] No duplicate primary studies (e.g., don't import 7 papers that only cite Gerlich)
- [ ] Advocacy/vendor sources flagged in notebook notes, not treated as neutral evidence
