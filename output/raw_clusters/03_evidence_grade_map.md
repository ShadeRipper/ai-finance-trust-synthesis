# Prompt 3 — Evidence Grade Map (Raw NotebookLM Output)

**Run date:** 2026-06-09
**Notebook:** 86041f82-4460-4cb6-b698-366b5d3fa90d
**Conversation ID:** ee773200-11dd-456f-8114-631a228d7662 (turn 1)
**Source count at run time:** 45 (cleaned corpus)

---

**Prompt used:**

> For each theme you identified in the previous query, produce an evidence-grade map:
> 1. Theme name.
> 2. Each supporting source, with: (a) study method, (b) sample size or scope, (c) whether the study is finance-specific or general-AI.
> 3. A brief note on the strength of the evidence — e.g., "N=117 survey; single country; self-reported" vs "71-article systematic review."
>
> The goal is to show which themes rest on strong multi-method evidence and which rest on single small studies or advocacy reports.

---

**Raw output (unedited):**

**Theme 1: Trust Drives Adoption Over Literacy, Leading to Vulnerability and Overreliance**

*   **Source:** Hanson, T. A., & Ott, C. (2026). "Trust in Financial Technology: The Role of Financial Literacy, Digital Financial Literacy, Technological Literacy, and Trust in Artificial Intelligence."
    *   *(a) Study Method:* Online survey utilizing multi-item Likert scales and linear regression [1-3].
    *   *(b) Sample Size/Scope:* N=117 college students at a Midwestern university [1, 4].
    *   *(c) Context:* Finance-specific (assessing trust in consumer fintech, robo-advisors, and chatbots) [1, 5].
    *   **Strength of Evidence:** Weak to Moderate. The study relies on a small, demographically homogeneous convenience sample (18-24 years old) and self-reported cross-sectional data, limiting generalizability [4, 6].
*   **Source:** Klingbeil, A., Grützner, C., & Schreck, P. (2024). "Trust and reliance on AI — An experimental study on the extent and costs of overreliance on AI."
    *   *(a) Study Method:* Incentivized, interactive behavioral experiment based on an adapted trust game [7, 8].
    *   *(b) Sample Size/Scope:* N=319 participants recruited from the UK via Prolific [9].
    *   *(c) Context:* General-AI (abstract interactive setting with a third party) [10].
    *   **Strength of Evidence:** Strong. It utilizes a medium-sized randomized behavioral experiment with financial incentives, measuring actual reliance behavior under ambiguity rather than relying solely on self-reported attitudes [8, 11].
*   **Source:** Eichler, K. S., & Schwab, E. (2024). "Evaluating robo-advisors through behavioral finance: a critical review of technology potential, rationality, and investor expectations."
    *   *(a) Study Method:* Content analysis / mini-review [12, 13].
    *   *(b) Sample Size/Scope:* 80 peer-reviewed articles and publications [12, 13].
    *   *(c) Context:* Finance-specific (robo-advisors) [12].
    *   **Strength of Evidence:** Moderate. It provides a broad synthesis of existing conceptual and empirical work but does not generate new experimental data or utilize a systematic PRISMA methodology [13, 14].

**Theme 2: AI Reliance Correlates with Cognitive Deskilling and Reduced Critical Thinking**

*   **Source:** Gerlich, M. (2025). "AI Tools in Society: Impacts on Cognitive Offloading and the Future of Critical Thinking."
    *   *(a) Study Method:* Mixed methods combining a quantitative survey (random forest regression) and qualitative semi-structured interviews [15, 16].
    *   *(b) Sample Size/Scope:* N=666 valid survey respondents and a subset of 50 interviews in the UK [15, 17].
    *   *(c) Context:* General-AI (virtual assistants, search algorithms, daily cognitive tasks) [18, 19].
    *   **Strength of Evidence:** Moderate to Strong. The sample size is robust and mathematically validated, but the findings rely heavily on cross-sectional, self-reported evaluations of one's own critical thinking skills [17, 19, 20].
*   **Source:** Spatola, N. (2024). "The efficiency-accountability tradeoff in AI integration: Effects on human performance and over-reliance."
    *   *(a) Study Method:* Two systematic behavioral experiments with reasoning tests [21, 22].
    *   *(b) Sample Size/Scope:* N=136 (Experiment 1) and N=122 (Experiment 2) recruited via Prolific [23, 24].
    *   *(c) Context:* General-AI (chatbot assistance) [21, 22].
    *   **Strength of Evidence:** Strong. Randomized controlled experiments directly assessing actual reasoning performance and tracking automation complacency over time [22, 25]. 
*   **Source:** Ibrahim, L. et al. (2025). "Measuring and Mitigating Overreliance to Build Human-Compatible AI."
    *   *(a) Study Method:* Conceptual review and measurement framework proposal [26, 27].
    *   *(b) Sample Size/Scope:* Broad overview of historical and cross-disciplinary overreliance research [27].
    *   *(c) Context:* General-AI (LLMs) [26].
    *   **Strength of Evidence:** Theoretical/Synthesizing. It provides a conceptual roadmap and taxonomy of risks based on prior literature rather than presenting a novel empirical trial [27, 28].

**Theme 3: Financial Knowledge Miscalibration (Overconfidence) Exacerbates AI Vulnerabilities**

*   **Source:** Chawla, I., Joseph, M., White, K., & Scantling, C.W. (2026). "AI for Financial Advice, Fraud Loss, and the Moderating Effect of Financial Knowledge Miscalibration." 
    *   *(a) Study Method:* Multivariate logistic regression models [29, 30].
    *   *(b) Sample Size/Scope:* N=3,689 adults who reported being targeted by fraud, drawn from a larger nationally representative sample of 25,539 U.S. adults [30].
    *   *(c) Context:* Finance-specific [31].
    *   **Strength of Evidence:** Strong. The study draws on a very large, nationally representative dataset (2024 National Financial Capability Study), though the evidence is cross-sectional and relies on self-reported fraud categorization [30, 32].
*   **Source:** Kulkarni, M. S., Patil, K. P., & Pramod, D. (2025). "The role of robo-advisors in behavioural finance, shaping investment decisions."
    *   *(a) Study Method:* Structural Equation Modelling (SEM) using SmartPLS [33, 34].
    *   *(b) Sample Size/Scope:* N=461 retail investors in India [33, 35].
    *   *(c) Context:* Finance-specific (AI-powered robo-advisors) [33].
    *   **Strength of Evidence:** Moderate. Uses validated multi-item scales and a decent sample size, but employs purposive sampling within a single geographic context [34, 36].
*   **Source:** Verma, B., Schulze, M., Goswami, D., & Upreti, K. (2025). "Artificial intelligence attitudes and resistance to use robo-advisors: exploring investor reluctance toward cognitive financial systems."
    *   *(a) Study Method:* Survey analysis using measurement scales [37].
    *   *(b) Sample Size/Scope:* Investors in India (exact N not detailed in excerpt) [37].
    *   *(c) Context:* Finance-specific [38].
    *   **Strength of Evidence:** Moderate. Standard survey methodology focusing specifically on resistance factors within a single country [37].

**Theme 4: Literacy as a Calibrator for Trust and Error Sensitivity**

*   **Source:** Han, J., & Ko, D. (2025). "Trust Formation, Error Impact, and Repair in Human–AI Financial Advisory: A Dynamic Behavioral Analysis."
    *   *(a) Study Method:* Two mixed-design behavioral experiments (ANOVA/ANCOVA and repeated-measures analyses) [39, 40].
    *   *(b) Sample Size/Scope:* N=189 (Study 1) and N=294 (Study 2) from a South Korean panel database [41, 42].
    *   *(c) Context:* Finance-specific [43, 44].
    *   **Strength of Evidence:** Strong. Employs a rigorous repeated-measures experimental design that dynamically tracks trust trajectories (formation, shock, repair) over multiple interactions [39, 45].
*   **Source:** Stradi, F., & Verdickt, G. (2025). "Algorithm Aversion, Appreciation, and Investor Return Beliefs."
    *   *(a) Study Method:* Three incentivized online experiments measuring belief updating (posterior vs. prior return expectations) [46, 47].
    *   *(b) Sample Size/Scope:* Total N=3,000 U.S. participants with investment experience (N=1,800 in Exp 1; N=600 in Exp 2; N=600 in Exp 3) [46, 48, 49].
    *   *(c) Context:* Finance-specific (analyst forecasts) [46, 50].
    *   **Strength of Evidence:** Very Strong. Features a large-scale, randomized, and incentivized design that calculates exact mathematical belief updating against baseline priors [46, 48].
*   **Source:** Romeo, G., & Conti, D. (2025). "Exploring automation bias in human–AI collaboration: a review and implications for explainable AI."
    *   *(a) Study Method:* Systematic literature review using the PRISMA method [51].
    *   *(b) Sample Size/Scope:* 35 experimental studies published between 2015 and 2025 [52].
    *   *(c) Context:* General-AI, with specific sub-sections on finance and healthcare [51, 52].
    *   **Strength of Evidence:** Strong. It aggregates data across 35 experimental setups to identify meta-patterns regarding expertise, AI literacy, and automation bias [52, 53].
