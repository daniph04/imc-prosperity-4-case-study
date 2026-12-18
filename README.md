<a href="docs/ROUND-BY-ROUND.md"><img src="assets/banner.svg" width="100%" alt="IMC Prosperity 4: strategy evaluation, backtesting and failure analysis. Solo entry as Tomato Cartel, 750th of 18,803."></a>

<p align="center">
  <a href="docs/ROUND-BY-ROUND.md"><img src="assets/btn-rounds.svg" height="36" alt="Round by round"></a>
  <a href="docs/BACKTEST-AUDIT.md"><img src="assets/btn-audit.svg" height="36" alt="Backtest audit"></a>
  <a href="https://daniph04.github.io"><img src="assets/btn-dani.svg" height="36" alt="Ask DANI about it"></a>
</p>

# IMC Prosperity 4

I entered IMC's five-round simulated trading competition **solo as Tomato Cartel** and finished **750th of 18,803 entries worldwide (top 4%)**. IMC labels each entry a team, including solo entries.

![Official final leaderboard showing Tomato Cartel's result](final-leaderboard-clean.jpg)

## What I did

I developed and tested Python trading strategies, compared parameters across days and reviewed the official results after each round. The markets changed from round to round, so the work included order-book signals, market making, momentum, options and volatility.

The most useful decision was sometimes to stop trading a product. In the last round, I tested ten categories and left out six after considering spreads, transaction costs and how stable the results were across days.

AI coding tools substantially assisted the implementation and research. I set the questions, reviewed the code, ran the tests, investigated failures and chose which strategies to use.

## Why the testing matters

An attractive local result did not always match the competition platform. I investigated differences in data, time horizons and execution instead of treating a backtest as a promise.

This led to a separate open-source tool, **[prosperity-fidelity](https://github.com/daniph04/prosperity-fidelity)**, which replays the market data from an official run and compares individual fills and positions with the community backtester.

The [August backtest audit](docs/BACKTEST-AUDIT.md) uses full market-data files and an older backtester version. The later fidelity tool uses the exact data from retained official logs. These are different experiments; their totals should not be compared as if they were the same replay.

## Explore the work

- [All five rounds: strategies and decisions](docs/ROUND-BY-ROUND.md)
- [Code structure](docs/CODE-ARCHITECTURE.md)
- [Backtest comparisons and reproduction commands](docs/BACKTEST-AUDIT.md)
- [Official evidence and scope](docs/EVIDENCE-AND-LIMITS.md)
- [Finals qualification screen](qualified-for-finals.png)

The ranking and profit figures belong to a simulated competition, not real-money trading. The complete submissions and private working archive are not published here.
