# Seven strategies tested, none passed

**The trend rules fell less (9.6% against 16.7%) but paid for it with a lower Sharpe ratio (0.72 against 0.75). The Sharpe difference is within noise.**

## Question and method

Can textbook trend-following rules pass a strict acceptance gate? I fixed and committed each strategy before its single run through the gate. The gate tests walk-forward (settings chosen on 18 months, tested on the next 6), after costs (0.25% per side plus spread and slippage on cryptos, 0.05% on ETFs). Passing required a Sharpe ratio above 1.5, a worst fall under 15%, a Newey-West t-stat above 2, a deflated Sharpe ratio of at least 0.95 given every setting tried (24 in the end), and minimum profit factor, hit rate and trades. October 2025 to September 2026 was held out for any strategy that passed.

## Seven rejections

| Market | Family | Test period | Sharpe | Worst fall | Failed on |
|---|---|---|---|---|---|
| BTC and ETH, hourly | Channel breakout | Jul 2022 to Sep 2025 | -1.69 | 71.8% | Sharpe, worst fall, t-stat, profit factor, hit rate |
| 7 cryptos, daily | Momentum | Jul 2022 to Sep 2025 | 0.90 | 18.1% | Sharpe, worst fall, t-stat |
| 7 cryptos, daily | Channel breakout | Jul 2022 to Sep 2025 | 0.51 | 14.3% | Sharpe, t-stat |
| 7 cryptos, daily | Moving-average filter | Jul 2022 to Sep 2025 | 0.46 | 16.8% | Sharpe, worst fall, t-stat, hit rate |
| 10 ETFs, daily | Momentum | Jul 2017 to Sep 2025 | 0.65 | 14.2% | Sharpe, t-stat |
| 10 ETFs, daily | Channel breakout | Jul 2017 to Sep 2025 | 0.64 | 6.6% | Sharpe, t-stat |
| 10 ETFs, daily | Moving-average filter | Jul 2017 to Sep 2025 | 0.68 | 11.9% | Sharpe, t-stat |

All seven also missed the deflated Sharpe bar. None has a t-stat above 2.

## Protection test

The ETF rules hold 29% cash on average, which alone softens falls. Did they protect better than the same ETFs with that cash? I published the criterion below on 6 December 2026 at 17:50 UTC ([first version](https://github.com/fizzler00/quant-research/blob/cdd58adea4781d63c77ca6aa329f32de6ae76f76/README.md)), then ran the calculation once.

### The criterion, set before the calculation

- **Tested:** the average of three long-only trend rules (3 or 12-month momentum, channel breakout, moving-average filter) on 10 ETFs: SPY, QQQ, IWM, EFA, EEM, TLT, IEF, GLD, DBC, VNQ.
- **Compared with:** the same 10 ETFs in equal weights, rebalanced monthly, with as much cash as the rules hold on average (29%).
- **Period:** July 2017 to September 2025, walk-forward, 0.05% cost on each side of a trade.
- **The rules protect if both are true:** their worst fall is at least one third smaller, and their Sharpe ratio is at least as high.
- **Last check:** only if they protect, the same test runs once on a year not used so far, October 2025 to September 2026.

### Result

| Portfolio | Sharpe | Worst fall | Annual return |
|---|---|---|---|
| Trend rules, average of the three | 0.72 | 9.6% | 4.8% |
| Same 10 ETFs, same average cash | 0.75 | 16.7% | 6.3% |
| Same 10 ETFs, fully invested | 0.75 | 23.2% | 8.8% |

![Drawdowns of the three portfolios](drawdowns.png)

By my criterion, the rules did not protect, so the held-out year stays closed. Sharpe difference, 90% interval (paired block bootstrap): -0.50 to 0.41. With costs doubled: Sharpe 0.66 against 0.75.

## Forecasting model audit

I also audited a commercial forecasting model, unnamed here: 79,130 replayed forecasts (one per hour and asset, BTC and ETH) on three yes/no questions. Judged on October 2023 to September 2025, about 35,000 per question, the recalibrated model beat the base rate on two questions but never improved on classic indicators.

## Limits

- I knew the ETF rules' results and cash share before writing the criterion.
- One market period; each worst fall is one episode (March 2020 for the baskets, March 2023 for the rules).
- No risk-free rate in the Sharpe ratios, no interest on cash.
- Positions reset at each six-month window.
- Signals skipped when cash runs short, same-day ties broken alphabetically.
- 13 sessions where windows meet are removed from both sides (2,059 kept).
- The held-out year had already passed when I wrote the rules.

Built with Claude Code. Research only, not investment advice.
