<div align="center">

# Football Forecasting Platform

**Match forecasts that are saved before kickoff, scored after the result, and tested for leakage.**

<img alt="Python: 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white">
<img alt="FastAPI: backend" src="https://img.shields.io/badge/FastAPI-backend-009688?style=flat-square&logo=fastapi&logoColor=white">
<img alt="PostgreSQL: database" src="https://img.shields.io/badge/PostgreSQL-database-4169E1?style=flat-square&logo=postgresql&logoColor=white">
<img alt="Next.js: dashboard" src="https://img.shields.io/badge/Next.js-dashboard-000000?style=flat-square&logo=nextdotjs&logoColor=white">
<img alt="source: private" src="https://img.shields.io/badge/source-private-59636e?style=flat-square">

[Results](#results) · [How it works](#how-it-works) · [Engineering](#engineering)

</div>

![Forecast scorecard](images/scorecard-desktop.png)

<sub>The real app with invented leagues, teams and values. Research project: paper trading only, no bets are placed and no profit is claimed.</sub>

## Results

![Log loss of the models and the closing market](images/log-loss.png)

Tested on **6,875 matches** from seasons 2023/24 to 2025/26, always later than the training data. Lower log loss is better.

| Forecast | Live model | Goals + league level | Strength from past prices | Closing market |
|---|:---:|:---:|:---:|:---:|
| Match result | 0.9803 | 0.9775 | 0.9661 | **0.9612** |
| Over 2.5 goals | 0.6765 | 0.6740 | 0.6716 | **0.6695** |
| Both teams to score | 0.6871 | 0.6839 | 0.6821 | **0.6815** |

Each new model beats the live one. None beats the closing market, and the platform is built to say so.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.svg">
  <img alt="Ingestion fills PostgreSQL, features use only what was known before kickoff, live and shadow models are archived and scored, and a promotion gate decides whether a model goes live." src="images/architecture-light.svg" width="100%">
</picture>

## Engineering

- **Leakage is attacked, not assumed away.** Tests corrupt everything after a match and check that its features do not change. Another test shuffles the results, where an honest model must lose all skill. A planted cheat proves the test would catch a leak.
- **Rules before results.** A shadow model needs at least 100 settled matches over 4 weeks before it can go live. Betting returns can never justify a promotion.
- **One look at the final test.** The last test period is used once, after every choice is frozen.
- **Reproducible.** A stored baseline reproduces these figures to within 0.0005. More than 1,200 test functions run alongside it.

## About

Solo project. I set the goals, evidence rules and priorities; most of the code was written with AI coding agents under my direction. Source code is private; I am happy to walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
