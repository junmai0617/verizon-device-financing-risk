# Approve Smarter, Earn More: Device-Financing Risk Model for Verizon

A credit-risk review of Verizon's in-store device-financing program, based on 300,000 applications from 2023–2024. The project audits the data, explains why defaults rose in 2024, builds a better default model than Verizon's internal risk score, and turns it into an approval policy worth **up to +$23M profit per 1 million applications**.

📄 **Proposal deck:** [Device_Financing_Risk_Proposal.pdf](presentation/Device_Financing_Risk_Proposal.pdf)
📓 **Full analysis:** [notebooks/verizon_analysis.ipynb](notebooks/verizon_analysis.ipynb)

## Key Findings

| Finding | Number |
|---|---|
| Holdout AUC: credit score / internal risk score / **my model** | 0.564 / 0.586 / **0.617** |
| Gain over the internal score (bootstrap 95% range) | **+0.031** (+0.025 to +0.037) |
| Break-even default probability | **41.7%** |
| Predicted default: approved / counteroffered / denied applicants | 10.1% / 14.9% / 20.6% |
| Extra profit per 1M applications under the new policy | **+$22.8M (+19%)** |

- **Defaults rose because of the economy, not the applicants.** On May 1, 2024, defaults jumped from 6.7% to 10.7%. Applicants' credit score, income and age did not change, and defaults rose within every risk band at once, even the safest 20%. Tightening approvals did not cause the rise.
- **Two policy breaks were hidden in the data.** Verizon loosened approvals on 2023-08-01 (a promotion) and tightened them on 2024-05-01. I found both breaks from overnight jumps in approval rate, approval cutoff and mean risk score, and I controlled for them in the model.
- **Counteroffers do not pay.** A larger down payment (p = 0.78) or a cheaper phone (p = 0.18) did not reduce default. Meanwhile, 40% of applicants walked away from the counteroffer, and revised plans earned $108 vs. $164 for original plans.
- **Even denied applicants are profitable on average.** Their predicted default (20.6%) is far below break-even (41.7%), so Verizon is turning away profitable customers. Because these estimates are extrapolated, the proposal recommends a pilot before approving them at scale.

## Slides

![Defaults rose because of the economy](docs/images/slide03.png)

![Model performance](docs/images/slide06.png)

![Break-even analysis](docs/images/slide08.png)

<details>
<summary>More slides: policy recommendation and profit impact</summary>

![Policy recommendation](docs/images/slide09.png)

![Profit impact](docs/images/slide10.png)

</details>

## Method

1. **Data audit.** Found age heaping at 18/21/25/30/40/65/79 and an income top-code at $200k. Found that the 34,940 unfunded applicants have no default outcome (selection bias), and that 62% of them score above every funded applicant, so any prediction for them is extrapolation.
2. **Structural breaks.** Detected two policy-regime changes from daily approval rates, cutoff scores and risk scores. Tested each variable before and after each break to separate changes in applicants from changes in Verizon's rules.
3. **Model.** Logistic regression with a spline on credit score, a spline on log income plus a top-code flag, age buckets (18–24 / 25–65 / 66+, chosen from the step pattern in default rates), existing-customer status and regime dummies. Validated on a 30% holdout with bootstrap confidence intervals, and checked across 24 customer subgroups.
4. **Business case.** Derived the profit rule from the data (+25% of price if repaid, −35% if defaulted, down payment has no effect). This gives a break-even of 41.7% default probability. Simulated the new policy on May–Dec 2024 applications and scaled to 1M applications.

**Why logistic regression:** it is explainable (store reps can give reasons for a denial, as US lending law requires), it uses no race or gender inputs, it runs as one formula in the in-store app, and it is easy to retrain each quarter.

## My Role

Course project for ADSP 31016 at the University of Chicago. I built everything in this repository: the data audit, the analysis and modeling in the notebook, and the proposal deck.

## Reproduce

The course dataset (`Verizon Data.csv`, 300,000 rows) is licensed for class use only, so it is not included in this repository. To rerun, place it at `data/Verizon Data.csv`, then:

```bash
pip install -r requirements.txt
cd notebooks && jupyter notebook verizon_analysis.ipynb
```

## Tech Stack

Python (pandas, NumPy, statsmodels, scikit-learn, SciPy, Matplotlib), Jupyter, PowerPoint
