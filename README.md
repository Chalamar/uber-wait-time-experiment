# Uber Express Pool: A/B Testing Wait Times (2 min vs. 5 min)

**Should Uber make Express Pool riders wait longer to get better driver matches? A switchback-experiment analysis says no — the 5-minute wait significantly increases rider cancellations.**

Python · pandas · statsmodels (OLS, probit) · SciPy (Mann-Whitney U) · seaborn

## The Experiment

Uber ran a switchback experiment on Express Pool in **Boston (Feb 19 – Mar 5, 2018)**: 126 time periods randomly assigned between the standard **2-minute** wait (control, n=63) and an extended **5-minute** wait (treatment, n=63). A longer wait gives the matching algorithm more time to pool riders — better efficiency on paper, but at what cost to the rider experience?

- **Customer-experience metrics:** rider cancellations, commute-hour interactions, total driver payout
- **Efficiency metrics:** total matches, double matches, pool trips

## Findings

| Result | Evidence |
|---|---|
| **The 5-minute wait significantly increases rider cancellations** | Mann-Whitney U = 2602.0, p = 0.0026; OLS treatment coefficient significant at p = 0.043 (controlling for pool volume) |
| **Commute hours drive cancellations independently of wait time** | Probit: cancellations significantly predict commute-hour rides (p = 0.03); cancellations are elevated during commutes in *both* groups |
| **Driver payout scales linearly with matches** | Positive linear relationship between total matches and total driver payout |

## Recommendation

Keep the **2-minute wait**. The cancellation cost of the longer wait outweighs the matching-efficiency gains. Two complementary levers:

1. **Commute-hour promotions** (e.g., discounted rides) to offset the structurally higher cancellation rate during peak windows
2. **Driver-side incentives** — since payout and matches move together, raising effective driver pay in thin markets should attract supply and lift match rates without touching rider wait time

## Why This Project

This is the analysis pattern used for real product decisions: a randomized experiment, a non-parametric test that doesn't lean on normality assumptions, a regression that controls for confounds, and a recommendation written for a decision-maker rather than a statistician.

## Repository

```
uber_wait_time_analysis.ipynb   # full analysis: tests, regressions, visuals
data/uber_express_pool.csv      # 126 experiment periods (Boston)
docs/                           # written report (docx + pdf)
```

```bash
pip install -r requirements.txt
jupyter notebook uber_wait_time_analysis.ipynb
```

---

*More projects: [NFL win prediction](https://github.com/Chalamar/NFL-ML-project) · [Betting engagement sentiment analysis](https://github.com/Chalamar/Betting-engagement-using-sentiment-analysis) · [Social media analysis](https://github.com/Chalamar/Social-Media-Analysis)*
