<a href="docs/ROUND-BY-ROUND.md"><img src="assets/banner.svg" width="100%" alt="IMC Prosperity 4: I wrote code that trades in a simulated market and finished 750th of 18,803 entries."></a>

<p align="center">
  <a href="docs/ROUND-BY-ROUND.md"><img src="assets/btn-rounds.svg" height="36" alt="Round by round"></a>
  <a href="docs/BACKTEST-AUDIT.md"><img src="assets/btn-audit.svg" height="36" alt="Backtest audit"></a>
  <a href="https://daniph04.github.io"><img src="assets/btn-dani.svg" height="36" alt="Ask DANI about it"></a>
</p>

# IMC Prosperity 4

Five rounds, a simulated market and a program that decides on its own when to buy and sell. I entered on my own, under the name Tomato Cartel, got to the finals and finished **750th of 18,803**.

In the last round there were 50 products in ten groups. Trading all of them lost money, so I kept four groups and left six out.

I used AI coding tools a lot. I asked the questions, reviewed the code, ran the tests and chose what to use.

*Want the details? They are below.*

![Official final leaderboard showing Tomato Cartel's result](final-leaderboard-clean.jpg)

## The strategies

I developed and tested Python trading strategies, compared parameters across days and reviewed the official results after each round. The markets changed from round to round, so the work included order-book signals, market making, momentum, options and volatility.

The most useful decision was sometimes to stop trading a product. In the last round, I tested ten categories and left out six after considering spreads, transaction costs and how stable the results were across days.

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
