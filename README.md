# Do simple trend rules protect a portfolio?

**Status: criterion published, result not computed yet.**

I tested seven textbook trend-following strategies on ETFs and cryptos. None passed my acceptance gate. This page asks another question about the three ETF strategies: did they at least limit the losses?

## The criterion, set before the calculation

- **Tested:** the average of three long-only trend rules (3 or 12-month momentum, channel breakout, moving-average filter) on 10 ETFs: SPY, QQQ, IWM, EFA, EEM, TLT, IEF, GLD, DBC, VNQ.
- **Compared with:** the same 10 ETFs in equal weights, rebalanced monthly, with as much cash as the rules hold on average (29%).
- **Period:** July 2017 to September 2025, walk-forward, 0.05% cost on each side of a trade.
- **The rules protect if both are true:** their worst fall is at least one third smaller, and their Sharpe ratio is at least as high.
- **Last check:** only if they protect, the same test runs once on a year not used so far, October 2025 to September 2026.

The result will be published here, good or bad.

## What I already knew when writing this

Each rule's own result (Sharpe ratio 0.64 to 0.68, worst fall 6.6% to 14.2%) and how much cash the rules hold. The comparison itself had not been computed.

Built with Claude Code. Research only, not investment advice.
