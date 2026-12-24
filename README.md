# Football forecasting platform

A data and machine learning platform that forecasts football matches, stores every forecast before kickoff, and scores it after the result. Paper trading only.

![Scorecard comparing forecasts with a naive baseline](images/scorecard-desktop.png)

*The real app with demo data: the leagues, teams and values on screen are invented.*

> This is a research project. It places no bets, order execution is disabled, and **no profit has been shown or is claimed**.

## The problem

It is easy to build a sports model that looks good and is wrong: a little future information leaks into training, or many ideas are tried and only the best one is reported. I wanted a platform where a forecast can be trusted because of how it was made and tested.

## My role

Solo project. I set the goals, the rules for evidence and the priorities, and made the decisions. Most of the code was written with AI coding agents working under my direction, inside those rules.

## Main features

- Collects match data on a schedule, with a limit on provider calls
- Builds features only from what was known before each kickoff
- Forecasts results, goals, both teams to score, corners, cards and fouls
- Runs new models in "shadow" beside the live one before they can replace it
- Scores stored forecasts with log loss, Brier score and calibration
- Dashboard for forecasts, evaluation and data health

![Forecasts for invented matches](images/forecasts-desktop.png)

## Tech stack

Python 3.12, FastAPI, scikit-learn, PostgreSQL, DVC, Next.js, TypeScript, Docker, GitHub Actions.

```mermaid
flowchart LR
  S[Data sources] --> I[Scheduled ingestion<br/>call budget]
  I --> DB[(PostgreSQL)]
  DB --> F[Features<br/>known before kickoff]
  F --> M[Models<br/>live and shadow]
  M --> A[Forecast archive<br/>saved before kickoff]
  A --> E[Scoring<br/>after the result]
  E --> G{Promotion rules}
  G -->|pass| M
  E --> W[Dashboard]
```

*High-level diagram.*

## Hard problems

**Keeping the future out of the past.** Features are read "as of" a moment in time. Tests then try to break this: they delete or corrupt everything after a match and check that its features do not change. Another test shuffles the results, where a clean model must lose all skill, and a planted cheat confirms that the test would catch a leak.

**Not fooling myself with many experiments.** Models train on the past and are tested on the seasons that follow. The final test period is used once, after choices are frozen. Promotion rules were written down first: a shadow model needs at least 100 settled matches over at least 4 weeks, and betting returns can never justify a promotion.

## Results

![Log loss of three models and the market reference](images/log-loss.png)

Mean log loss on 6,875 matches from seasons 2023/24 to 2025/26. Lower is better.

| Forecast | Live model | Goals model + league level | Strength from past prices | Closing market reference |
|---|---|---|---|---|
| Match result | 0.9803 | 0.9775 | 0.9661 | **0.9612** |
| Over 2.5 goals | 0.6765 | 0.6740 | 0.6716 | **0.6695** |
| Both teams to score | 0.6871 | 0.6839 | 0.6821 | **0.6815** |

The newer models beat the live one, and the market still beats them all. The data behind these figures covers 54,058 results from August 2000 to December 2026. A stored baseline makes the numbers reproducible to within 0.0005.

## Testing

More than 1,200 automated test functions, including a leakage suite. Backend and frontend checks run in GitHub Actions.

<img src="images/scorecard-mobile.png" alt="Scorecard on a phone, demo data" width="280">

## Limitations and next steps

- No model beats the closing market.
- Results are from past seasons. Live forecasts are being collected, but too few have settled to judge.
- One league has data only from 2023.
- Next: judge the shadow models by the promotion rules once enough matches have settled.

## Source code

The source code is private. I can walk through it in an interview.

© 2026 Nektarios Ioannou. All rights reserved.
