# Healthcare Denied Claims Analysis (SQL)

Where is the money lost in denied claims? An SQL analysis of 1,000 synthetic healthcare claims, written from the point of view of a medical billing team.

👉 **Full analysis:** [`analysis/where_is_the_money_lost.ipynb`](analysis/where_is_the_money_lost.ipynb)

## Key findings
- **17.4% of claims were denied**, almost double the usual 10% target. Those claims represent **22.9% of the billed amount** ($97,500): denied claims are more expensive than average.
- **Imaging explains 78.8% of the denied money** ($76,831), and all of it comes from **three Radiology providers**.
- The top denial reason is **missing prior authorization: 62.6%** of the denied money ($61,028), an avoidable error.
- The problem is getting worse: the denial rate went from **14.6% in Q1 to 20.5% in Q2**.
- **51% of pending claims are more than 90 days old** ($12,063), with a high risk of never being paid.

## Recommendations
1. **Start with the three Radiology providers**, Desert Sun Radiology first: they hold 78.8% of the denied money.
2. **Track every prior authorization before submitting the claim**, linked to the patient, the date of service and the service provided.
3. **Review pending claims every week**, with a clear owner, so no claim passes 90 days without follow-up.

## Dataset
Synthetic data (January–June 2026) generated with Python ([`scripts/generate_data.py`](scripts/generate_data.py)). All data is fake: no real patients, providers or payers.

| Table | Rows | Description |
|---|---|---|
| `claims` | 1,000 | one row per claim: dates, amounts, status and denial reason |
| `patients` | 200 | patient details and insurance plan |
| `providers` | 13 | provider name, specialty and state |
| `procedures` | 13 | CPT codes and service type |

## What's inside
- `analysis/`: the final analysis, "Where is the money lost?"
- `exercises/`: 45 SQL exercises in 8 notebooks, from basics to window functions and dates
- `data/`: the CSV tables
- `scripts/`: the script that generates the dataset

## Tools
SQL (DuckDB) · Python · Jupyter · Git

## About me
I hold a bachelor's degree in Industrial Engineering and have 5 years of experience working for U.S. companies, including about 2 years in U.S. healthcare: billing, denials, prior authorizations and medical interpreting. I also worked in cost and planning roles, where I learned how much good data matters. I'm now moving into data engineering, combining SQL and Python with real knowledge of how the revenue cycle works.

[LinkedIn](https://www.linkedin.com/in/josue-sucso-zavalaga/)
