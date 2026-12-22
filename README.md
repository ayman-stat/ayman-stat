# Mohamed Ayman

**Senior Data Scientist · Customer Analytics · Experimentation · Applied Statistics**

Decisions measured against a holdout, not assumed. I connect predictive models, experiments and governed analytics to business decisions. My work spans fitness, healthcare diagnostics, telecom and banking, with a focus on customer retention, segmentation, next-best offer and measurable incremental impact.

[Portfolio website](https://mohamedaymanstat.vercel.app) · [Hire me](https://mohamedaymanstat.vercel.app/hire) · [CV (PDF)](https://mohamedaymanstat.vercel.app/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/mohamed-ghareb/) · [Upwork](https://www.upwork.com/freelancers/~014329e93fb9620b00) · [Email](mailto:mohammed.ayman.stat@gmail.com)

## Professional experience

Currently Senior Data Scientist at Leejam Sports (Saudi Arabia), working remotely from Cairo.

| Workstream | Scope and reported business impact |
| :--- | :--- |
| Retention engine | 260 personalized-offer programs, each judged on incremental lift against a holdout group. |
| Member 360 / Microsoft Fabric | 80+ features supporting churn scoring, segmentation, next-best offer and target/control assignment. |
| ML segmentation / IDH | Replaced rule-based campaign lists; monthly campaign impact grew from about EGP 10M to about EGP 40M in three months. |

Employer results above are professional experience, not metrics from the public projects below. Client data, proprietary implementations and confidential details are not published here.

## Three ways to work with me

| | What | Where to start |
| :--- | :--- | :--- |
| **Full-time** | Senior or lead data science roles in customer analytics, CVM, experimentation or decision science. Remote, or relocating to Saudi Arabia, the UAE or Qatar. | [Hire me](https://mohamedaymanstat.vercel.app/hire) · [CV (PDF)](https://mohamedaymanstat.vercel.app/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/mohamed-ghareb/) |
| **Part-time contract** | 10-20 hours a week (Cairo evenings, with Gulf overlap) for analytics, experiment design or statistical review, without a full-time hire. | [Contract work](https://mohamedaymanstat.vercel.app/hire#contract) · [Email](mailto:mohammed.ayman.stat@gmail.com) |
| **Scoped project** | Customer analytics audits, Power BI builds, and research statistics (methodology review and defensible analysis). | [Consulting services](https://mohamedaymanstat.vercel.app/services) · [Upwork](https://www.upwork.com/freelancers/~014329e93fb9620b00) |

## Open-source and production-style projects

**[experiment-stats](https://github.com/ayman-stat/experiment-stats)**: a small Python package for reading out A/B tests and holdout programs: sample ratio check, sample size and minimum detectable effect, lift with confidence intervals, CUPED, always-valid p-values for checking a test daily, and Benjamini-Hochberg across many programs. Its tests prove the statistics by simulation (false-positive rate, interval coverage, the cost of peeking). Worked example on the public Hillstrom e-mail experiment.

**[churn-scoring-service](https://github.com/ayman-stat/churn-scoring-service)**: a churn model run the way a production team would run it, on two years of public online-retail orders. It starts with an exploratory analysis and a model choice made against baselines on months the model never saw (AUC 0.77-0.80, 0.05-0.06 above a recency rule). The model ships as a small JSON file behind a FastAPI service in Docker, with MLflow tracking, drift monitoring and a retraining rule tested by replaying six months of operations.

## Selected public case studies

Six independent projects using public datasets. Each pairs a code-generated Power BI report with Python research, feature engineering, validation, decision analysis, a model card and automated tests. Click a preview to explore the repository.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/cvm-experiments"><img src="https://raw.githubusercontent.com/ayman-stat/cvm-experiments/main/docs/img/01-base-health.png" alt="Customer Value Intelligence report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/cvm-experiments">Customer Value Intelligence</a></strong><br><sub>Customer intelligence · experimentation</sub><p>Churn model AUC 0.770 vs 0.761 benchmark on a later, untouched month. In the randomised e-mail test, personalising adds about $7 per 1,000 customers over the blanket offer (95% CI −$148 to +$171), so the blanket offer stays.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/cvm-command-centre">Case study</a> · <a href="https://github.com/ayman-stat/cvm-experiments/tree/main/ds">Research</a> · <a href="https://github.com/ayman-stat/cvm-experiments/blob/main/ds/model_card.md">Model card</a> · <a href="https://github.com/ayman-stat/cvm-experiments/blob/main/docs/architecture.md">Architecture</a> · <a href="https://github.com/ayman-stat/cvm-experiments/blob/main/docs/batch-ml.md">Executable ML pipeline</a></td>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/telecom-churn-value"><img src="https://raw.githubusercontent.com/ayman-stat/telecom-churn-value/main/docs/img/01-subscriber-base.png" alt="Telecom Churn & Subscriber Value report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/telecom-churn-value">Telecom Churn & Subscriber Value</a></strong><br><sub>Churn · decision economics</sub><p>Hold-out AUC 0.672 (challenger 0.682). A $25 retention offer nets $234K on the over-sampled sample but loses about $80K at an illustrative 2% monthly churn; $5 offers chosen by expected value pay.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/telecom-churn-subscriber-value">Case study</a> · <a href="https://github.com/ayman-stat/telecom-churn-value/tree/main/ds">Research</a> · <a href="https://github.com/ayman-stat/telecom-churn-value/blob/main/ds/model_card.md">Model card</a> · <a href="https://github.com/ayman-stat/telecom-churn-value/blob/main/docs/architecture.md">Architecture</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/card-portfolio-risk"><img src="https://raw.githubusercontent.com/ayman-stat/card-portfolio-risk/main/docs/img/01-portfolio.png" alt="Credit Risk & Fraud Analytics report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/card-portfolio-risk">Credit Risk & Fraud Analytics</a></strong><br><sub>Risk · fraud · model governance</sub><p>Reviewing 0.1% of transactions catches 76% of fraud at 84% precision, tested forward in time; monotone PD model matches the existing benchmark.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/card-portfolio-risk">Case study</a> · <a href="https://github.com/ayman-stat/card-portfolio-risk/tree/main/ds">Research</a> · <a href="https://github.com/ayman-stat/card-portfolio-risk/blob/main/ds/model_card.md">Model card</a> · <a href="https://github.com/ayman-stat/card-portfolio-risk/blob/main/docs/architecture.md">Architecture</a></td>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/retail-network"><img src="https://raw.githubusercontent.com/ayman-stat/retail-network/main/docs/img/01-network-overview.png" alt="Retail Network Performance report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/retail-network">Retail Network Performance</a></strong><br><sub>Forecasting · observational effects</sub><p>Beats a naive rule in all four rolling six-week backtests (MAPE 7.7–8.2% vs 10.3–12.2%); promotion and competitor effects are estimated as observational associations.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/retail-network-performance">Case study</a> · <a href="https://github.com/ayman-stat/retail-network/tree/main/ds">Research</a> · <a href="https://github.com/ayman-stat/retail-network/blob/main/ds/model_card.md">Model card</a> · <a href="https://github.com/ayman-stat/retail-network/blob/main/docs/architecture.md">Architecture</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/bank-campaign-strategy"><img src="https://raw.githubusercontent.com/ayman-stat/bank-campaign-strategy/main/docs/img/01-campaign-overview.png" alt="Bank Campaign Optimization report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/bank-campaign-strategy">Bank Campaign Optimization</a></strong><br><sub>Propensity · temporal validation</sub><p>The same LightGBM scores AUC 0.80 under random CV but 0.72 on later months; the logistic champion reaches 0.75 out of time. Keep the five-call cap and use scores only to order calls.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/retail-bank-campaign-strategy">Case study</a> · <a href="https://github.com/ayman-stat/bank-campaign-strategy/tree/main/ds">Research</a> · <a href="https://github.com/ayman-stat/bank-campaign-strategy/blob/main/ds/model_card.md">Model card</a> · <a href="https://github.com/ayman-stat/bank-campaign-strategy/blob/main/docs/architecture.md">Architecture</a></td>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/olist-marketplace"><img src="https://raw.githubusercontent.com/ayman-stat/olist-marketplace/main/docs/img/01-executive-summary.png" alt="E-commerce Marketplace Intelligence report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/olist-marketplace">E-commerce Marketplace Intelligence</a></strong><br><sub>Model drift · delivery risk</sub><p>Chosen model fell to AUC 0.60 after a promise-rule change; a one-feature slack rule held 0.78. Simulated budget-neutral promise swap: 11% fewer misses.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/olist-marketplace-performance">Case study</a> · <a href="https://github.com/ayman-stat/olist-marketplace/tree/main/ds">Research</a> · <a href="https://github.com/ayman-stat/olist-marketplace/blob/main/ds/model_card.md">Model card</a> · <a href="https://github.com/ayman-stat/olist-marketplace/blob/main/docs/architecture.md">Architecture</a></td>
</tr>
</table>

## Areas of expertise

| Discipline | Methods and tools |
| :--- | :--- |
| Applied machine learning | Python, scikit-learn, LightGBM, Optuna, SHAP, classification, forecasting, calibration, feature engineering |
| Statistics and experimentation | R, statsmodels, A/B testing, uplift modelling, causal inference, fixed effects, difference-in-differences |
| Customer decision science | Churn, segmentation, lifecycle analytics, expected-value targeting, next-best offer, retention economics |
| Analytics engineering | SQL, Microsoft Fabric, Power Query, Power BI, DAX, PBIP, TMDL, PBIR, governed semantic models |
| Applied AI | Amazon Bedrock knowledge bases and Claude-based assistants grounded in governed KPIs |
| Engineering assurance | Git, regression tests, CI, reproducibility, model cards, architecture documentation |
| Model serving and monitoring | FastAPI, Docker, MLflow tracking and registry, drift monitoring (PSI), backtested retraining rules |

## How I approach data science

- **Frame the decision:** define the intervention, target population, success metric and operational constraints.
- **Validate the evidence:** check leakage, compare baselines, choose realistic holdouts, quantify uncertainty and separate prediction from causal impact.
- **Translate models into decisions:** consider calibration, capacity, cost, trade-offs and prospective experimentation.
- **Design for maintainability:** keep research code reviewable, document semantic definitions, test critical logic and specify release gates.
- **Communicate responsibly:** present findings, assumptions, failure modes and limitations alongside recommendations.

## Repository guide

The six case-study repositories share a common structure (experiment-stats and churn-scoring-service are Python packages with their own layout, described in their READMEs):

| Path | Purpose |
| :--- | :--- |
| `etl/` | Data preparation and derived report tables |
| `ds/` | Research notebooks, feature modules, metrics, figures and model cards |
| `build/` | Code-generated Power BI semantic models and reports |
| `docs/` | Architecture and report previews |
| `tests/` and `.github/workflows/` | Synthetic-data regression checks and CI |

The projects are historical public-data analyses, not deployed client solutions. The notebooks document results and challengers; the report retains its published benchmarks. Full raw-data reproduction and desktop report validation are separate from CI.

---

[Visit my portfolio](https://mohamedaymanstat.vercel.app) · [Hire me](https://mohamedaymanstat.vercel.app/hire) · [Consulting services](https://mohamedaymanstat.vercel.app/services) · [Download my CV](https://mohamedaymanstat.vercel.app/resume.pdf) · [Connect on LinkedIn](https://www.linkedin.com/in/mohamed-ghareb/)
