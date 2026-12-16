# market-pulse

![Daily pulse](https://github.com/maupatel/market-pulse/actions/workflows/daily.yml/badge.svg)

A fully automated daily data pipeline, end to end, with zero manual steps:

1. **Ingest**: GitHub Actions wakes up every weekday morning and pulls closing quotes for the S&P 500, Nasdaq 100, and Dow Jones.
2. **Transform**: quotes are normalized and appended to a versioned CSV history.
3. **Serve**: the table below refreshes automatically, and the full history lives in [`data/history.csv`](data/history.csv).

No servers, no credentials, no dependencies. Python stdlib + cron + git as the storage layer. Every green square on my contribution graph from this repo is the pipeline proving it ran.

## Latest

<!-- pulse:start -->
_Last run: 2026-12-16 21:53 UTC_

| Index | Session date | Close | Change |
|---|---|---|---|
| S&P 500 | 2026-12-16 | 6974.08 | 🔺 +1.17% |
| Nasdaq Composite | 2026-12-16 | 23448.5 | 🔺 +1.48% |
| Dow Jones | 2026-12-16 | 47916.42 | 🔺 +0.43% |
| VIX | 2026-12-16 | 23.77 | 🔻 -3.41% |
| 10-Year Treasury Yield | 2026-12-16 | 4.89 | 🔺 +1.05% |
<!-- pulse:end -->

## Why this exists

Small enough to read in five minutes, real enough to demonstrate the whole discipline: scheduling, idempotent runs, data versioning, and self-updating documentation.

Built and maintained by [Maulik Patel](https://github.com/maupatel), Senior Data Analyst at Capital One.
