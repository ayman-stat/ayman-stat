# Mohamed Ayman

**Senior Data Scientist: customer analytics, experimentation and applied statistics**

I build models and experiments that help companies keep their customers and choose the right offer for each one. I work at Leejam Sports (Saudi Arabia), remotely from Cairo. Before that I worked in healthcare diagnostics at IDH, in banking at Credit Agricole Egypt and in telecom at Huawei. I have also freelanced as a statistician and data scientist since 2019.

[Portfolio](https://mohamedaymanstat.vercel.app) · [CV (PDF)](https://mohamedaymanstat.vercel.app/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/mohamed-ghareb/) · [Upwork](https://www.upwork.com/freelancers/~014329e93fb9620b00) · [Email](mailto:mohammed.ayman.stat@gmail.com)

## What I have done at work

| Where | What | Result |
| :--- | :--- | :--- |
| Leejam Sports | Retention engine of personalised offers | 260 offer programs, each measured against a holdout group |
| Leejam Sports | Member 360 on Microsoft Fabric | 80+ features behind churn scoring, segmentation and next-best offer |
| IDH | Machine-learning segmentation in place of rule-based lists | Monthly campaign impact grew from about EGP 10M to about EGP 40M in three months |

These results come from my jobs, and that code and data are private. Everything below uses public data only.

## Start here

| Project | The question it answers | What is inside |
| :--- | :--- | :--- |
| [**experiment-stats**](https://github.com/ayman-stat/experiment-stats) | Did the campaign really work? | Python package for A/B tests and holdouts: sample ratio check, sample size, CUPED, early stopping and false-discovery control. The tests check the statistics by simulation. |
| [**churn-scoring-service**](https://github.com/ayman-stat/churn-scoring-service) | What does a churn model need after the notebook? | Point-in-time features, a FastAPI service in Docker, MLflow tracking, drift monitoring and a retraining rule replayed over six months. AUC 0.77 to 0.80 on months it had not seen. |
| [**Who should get the promotion?**](https://github.com/ayman-stat/cvm-experiments/tree/main/promotion-policy) | Who is worth the cost of an offer? | A randomised test of 126,184 customers, worked through in ten steps. Sending to everyone loses $54 per 1,000 customers; a simple two-field rule earns $21 (95% CI $6 to $37), assuming $10 profit per sale. |

## Case studies

Six business problems, each with notebooks, a model card, automated tests and a Power BI report.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/cvm-experiments"><img src="https://raw.githubusercontent.com/ayman-stat/cvm-experiments/main/docs/img/01-base-health.png" alt="CVM Command Centre report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/cvm-experiments">CVM Command Centre</a></strong><p><em>Which customers are about to leave, and which offer should they get?</em></p><p>The churn model scores AUC 0.770 against 0.761 for the benchmark, on a later period it had not seen. Personalising the e-mail offer showed no clear gain, so I recommend one offer for everyone.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/cvm-command-centre">Case study</a> · <a href="https://github.com/ayman-stat/cvm-experiments/tree/main/ds">Notebooks</a> · <a href="https://github.com/ayman-stat/cvm-experiments/blob/main/ds/model_card.md">Model card</a></td>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/telecom-churn-value"><img src="https://raw.githubusercontent.com/ayman-stat/telecom-churn-value/main/docs/img/01-subscriber-base.png" alt="Telecom Churn &amp; Subscriber Value report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/telecom-churn-value">Telecom Churn &amp; Subscriber Value</a></strong><p><em>When does a retention offer pay for itself?</em></p><p>A $25 offer seems to earn $234K, but the sample has too many churners. At an illustrative 2% monthly churn it loses about $80K. A $5 offer sent only where it is expected to pay stays profitable.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/telecom-churn-subscriber-value">Case study</a> · <a href="https://github.com/ayman-stat/telecom-churn-value/tree/main/ds">Notebooks</a> · <a href="https://github.com/ayman-stat/telecom-churn-value/blob/main/ds/model_card.md">Model card</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/card-portfolio-risk"><img src="https://raw.githubusercontent.com/ayman-stat/card-portfolio-risk/main/docs/img/01-portfolio.png" alt="Card Portfolio &amp; Risk report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/card-portfolio-risk">Card Portfolio &amp; Risk</a></strong><p><em>Which accounts and transactions should a small team review first?</em></p><p>Checking the riskiest 0.1% of transactions catches 76% of the fraud, and 84% of the alerts are real fraud, tested on later transactions.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/card-portfolio-risk">Case study</a> · <a href="https://github.com/ayman-stat/card-portfolio-risk/tree/main/ds">Notebooks</a> · <a href="https://github.com/ayman-stat/card-portfolio-risk/blob/main/ds/model_card.md">Model card</a></td>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/retail-network"><img src="https://raw.githubusercontent.com/ayman-stat/retail-network/main/docs/img/01-network-overview.png" alt="Retail Network Performance report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/retail-network">Retail Network Performance</a></strong><p><em>How much will each of 1,115 stores sell in the next six weeks?</em></p><p>Average error of 7.9% against 11.0% for a simple rule, and better than that rule in all four backtests.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/retail-network-performance">Case study</a> · <a href="https://github.com/ayman-stat/retail-network/tree/main/ds">Notebooks</a> · <a href="https://github.com/ayman-stat/retail-network/blob/main/ds/model_card.md">Model card</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/bank-campaign-strategy"><img src="https://raw.githubusercontent.com/ayman-stat/bank-campaign-strategy/main/docs/img/01-campaign-overview.png" alt="Retail Bank Campaign Strategy report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/bank-campaign-strategy">Retail Bank Campaign Strategy</a></strong><p><em>Which clients should the bank call, and when should it stop?</em></p><p>One model scored AUC 0.80 in random testing but 0.72 on later months. A simpler model reached 0.75 on later data, so I kept it, with a limit of five calls per client.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/retail-bank-campaign-strategy">Case study</a> · <a href="https://github.com/ayman-stat/bank-campaign-strategy/tree/main/ds">Notebooks</a> · <a href="https://github.com/ayman-stat/bank-campaign-strategy/blob/main/ds/model_card.md">Model card</a></td>
<td width="50%" valign="top"><a href="https://github.com/ayman-stat/olist-marketplace"><img src="https://raw.githubusercontent.com/ayman-stat/olist-marketplace/main/docs/img/01-executive-summary.png" alt="Olist Marketplace Performance report preview" width="100%"></a><br><strong><a href="https://github.com/ayman-stat/olist-marketplace">Olist Marketplace Performance</a></strong><p><em>Which orders will arrive late, and what should we promise?</em></p><p>When promised dates changed, the chosen model fell to AUC 0.60 while a one-feature rule held at 0.78. In simulation, shifting the promised dates cuts missed promises by 11%.</p><a href="https://mohamedaymanstat.vercel.app/case-studies/olist-marketplace-performance">Case study</a> · <a href="https://github.com/ayman-stat/olist-marketplace/tree/main/ds">Notebooks</a> · <a href="https://github.com/ayman-stat/olist-marketplace/blob/main/ds/model_card.md">Model card</a></td>
</tr>
</table>

## Skills

| Area | Tools and methods |
| :--- | :--- |
| Experimentation and statistics | A/B testing, holdouts, uplift modelling, causal inference, R, statsmodels |
| Machine learning | Python, scikit-learn, LightGBM, SHAP, churn, propensity, credit risk, forecasting |
| Model serving and monitoring | FastAPI, Docker, MLflow, drift monitoring, GitHub Actions |
| Data and BI | SQL, Microsoft Fabric, Power BI, DAX |
| Applied AI | Amazon Bedrock knowledge bases, assistants grounded in agreed KPI definitions |

## Work with me

- **Full-time:** senior or lead data science roles, remote or relocating to Saudi Arabia, the UAE or Qatar. [Hire me](https://mohamedaymanstat.vercel.app/hire)
- **Part-time:** 10 to 20 hours a week on analytics, experiment design or statistical review. [Contract work](https://mohamedaymanstat.vercel.app/hire#contract)
- **One project:** customer analytics, Power BI or research statistics. [Services](https://mohamedaymanstat.vercel.app/services)
