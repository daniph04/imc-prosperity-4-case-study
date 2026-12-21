<a href="docs/ROUND-BY-ROUND.md"><img src="assets/banner.svg" width="100%" alt="IMC Prosperity 4: I wrote code that trades in a simulated market and finished 750th of 18,803 entries."></a>

<p align="center">
  <a href="docs/ROUND-BY-ROUND.md"><img src="assets/btn-rounds.svg" height="36" alt="Round by round"></a>
  <a href="docs/BACKTEST-AUDIT.md"><img src="assets/btn-audit.svg" height="36" alt="Backtest audit"></a>
  <a href="https://daniph04.github.io"><img src="assets/btn-dani.svg" height="36" alt="Ask DANI about it"></a>
</p>

# IMC Prosperity 4

**A global competition where you write code that trades in a simulated market. I finished 750th of 18,803 entries.**

**The problem.** There are five rounds, and the market changes in each one. You have to write a program that decides on its own when to buy and sell.

**What I did.** I entered on my own, under the name Tomato Cartel. I wrote and tested my strategies in Python with a lot of help from AI coding tools. I asked the questions, reviewed the code, ran the tests and chose what to use.

**What came out.** I made it to the finals and finished **750th of 18,803 entries (top 4%)**. It's a simulation, so no real money was involved.

**What I learned.** Many ideas stop working once you count the cost of buying and selling. In the last round I tested ten groups of products and left out six, because of the costs or because the results weren't steady from day to day. I also learned that a good result on my computer didn't always happen in the real competition.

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
