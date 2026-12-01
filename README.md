### Hi, I'm Isuekebho Excel

I'm a data analyst working in **SQL** (T-SQL, DuckDB), **Python** (pandas, scikit-learn) and **Power BI**. Each project below has a script that recomputes its numbers from the public data, so you can check my work with one command.

Computer Science, Federal University of Agriculture, Abeokuta (Nigeria) · open to remote data analyst roles · [xcelisuekebho@gmail.com](mailto:xcelisuekebho@gmail.com)

| Project | Question | Result |
|---|---|---|
| [**Market Risk VaR**](https://github.com/XLHNT/market-risk-var) · SQL + Python + Power BI | How much can a bank's trading book lose in a bad day, and does the model hold up? | Daily 99% VaR on a $120M Treasury, equity and peso book, 2016-2026. Basel backtests show the normal-based models **break twice as often as they should**; stress tests show Treasuries **hedged COVID but not the 2022 rate shock** |
| [**Fraud Alert Analytics**](https://github.com/XLHNT/fraud-alert-analytics) · SQL + Python + Power BI | How many alerts should a fraud team review a day? | A 4-signal SQL rule tuned on day 1 caught **78% of day-2 fraud at 83% precision** with 200 reviews/day, beating a logistic-regression benchmark (69%) |
| [**Credit Risk Analysis**](https://github.com/XLHNT/credit-risk-analysis) · SQL + Power BI | Which borrowers default, and can simple rules flag them? | 3+ risk flags → **4.5× baseline default rate** on 5.4% of the book; showed why 91% "accuracy" is meaningless at a 6.7% base rate |
| [**MTN Nigeria Churn**](https://github.com/XLHNT/MTN-Nigeria-Customer-Churn-Analysis) · SQL + Power BI | Why do telecom customers leave? | Found the data was purchase-level (974 rows, **496 customers**) before computing rates; **51% of churn is price/competition**; satisfaction does not predict churn |
| [**ER Wait Times**](https://github.com/XLHNT/ER-Wait-Time-Analysis) · SQL + Power BI | What makes ER patients wait? | Nurse load drives wait (r = 0.69) and satisfaction (4.45 → 1.11); specialists and beds don't |
| [**Global Cancer Analysis**](https://github.com/XLHNT/GLOBAL-CANCER-ANALYSIS) · SQL + Power BI | Can this dataset support clinical decisions? | Proved it is synthetic (survival flat across all stages) and **recovered the hidden severity formula (R² = 1.000)** |

**Toolkit:** SQL (CTEs, window functions, ROLLUP, UNPIVOT) · Python (pandas, DuckDB, scikit-learn, matplotlib) · Power BI · Excel · Git
