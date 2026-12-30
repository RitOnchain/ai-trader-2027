[Library](../README.md) / [Metrics](README.md) / Metrics

# Metrics

The numbers used to judge a strategy, each with its formula in words. 45 in total.

**How to use this**

- Start with yearly return, worst fall and number of trades. A high score from very few trades means little.
- Work every number out after fees and slippage, which is the gap between the price you wanted and the price you got.
- To test your own idea with one command, add /backtest and /walkforward: [trading commands for Claude Code](https://quants.md/commands/).

| ID | Metric | What it tells you | How to work it out |
|---|---|---|---|
| ME-001 | CAGR | Yearly growth rate as if it were smooth | End value divided by start value, to the power of 1 over years, minus 1 |
| ME-002 | Total return | Everything gained or lost | End divided by start, minus 1 |
| ME-003 | Annualised volatility | How bumpy the ride was | Daily standard deviation times the square root of 252 |
| ME-004 | Maximum drawdown | Worst fall from a peak | Lowest value of price divided by running peak, minus 1 |
| ME-005 | Average drawdown | The usual size of a dip | Mean of all drawdowns |
| ME-006 | Longest underwater period | Days spent below the old peak | Longest gap between new highs |
| ME-007 | Calmar ratio | Return for each unit of worst loss | CAGR divided by maximum drawdown |
| ME-008 | Sharpe ratio | Return for each unit of total risk | Return above cash divided by volatility |
| ME-009 | Sortino ratio | Return for each unit of bad risk | Return above cash divided by downside deviation |
| ME-010 | Omega ratio | Gains against losses around a target | Sum of gains above target divided by sum of losses below it |
| ME-011 | Information ratio | Skill against a benchmark | Active return divided by tracking error |
| ME-012 | Treynor ratio | Return for each unit of market risk | Return above cash divided by beta |
| ME-013 | Deflated Sharpe ratio | Sharpe after allowing for how many ideas you tried | Probability that the true Sharpe beats the best lucky one |
| ME-014 | Probability of backtest overfitting | Chance your best version is just luck | Share of splits where the best in training ranks below middle in testing |
| ME-015 | Win rate | How often you win | Winning trades divided by all trades |
| ME-016 | Average win | Size of a typical winner | Mean of winning trades |
| ME-017 | Average loss | Size of a typical loser | Mean of losing trades |
| ME-018 | Payoff ratio | Winner size against loser size | Average win divided by average loss |
| ME-019 | Profit factor | Money won for each unit lost | Gross profit divided by gross loss |
| ME-020 | Expectancy | What one trade earns on average | Win rate times average win, minus loss rate times average loss |
| ME-021 | R-multiple | Result measured in units of risk | Profit divided by planned loss |
| ME-022 | System quality number | Edge adjusted for number of trades | Square root of trades times mean R divided by deviation of R |
| ME-023 | Kelly fraction | Growth-optimal bet size | Edge divided by odds, use a quarter to a half of it |
| ME-024 | Risk of ruin | Chance of losing a set share of capital | Simulate thousands of random trade orders |
| ME-025 | Value at risk | A bad but normal day | The 5th percentile of daily returns |
| ME-026 | Expected shortfall | The average of the really bad days | Mean of returns below the value at risk |
| ME-027 | Ulcer index | Pain of long and deep dips | Square root of the mean squared drawdown |
| ME-028 | Tail ratio | Big wins against big losses | 95th percentile divided by the size of the 5th percentile |
| ME-029 | Skewness | Which side has the long tail | Third moment of returns |
| ME-030 | Kurtosis | How fat the tails are | Fourth moment of returns |
| ME-031 | Beta to benchmark | How much of the result is just the market | Covariance with the market divided by market variance |
| ME-032 | Alpha to benchmark | What is left after the market | Return minus cash minus beta times market premium |
| ME-033 | Correlation to benchmark | How closely you follow the market | Correlation of daily returns |
| ME-034 | Exposure time | Share of days with a position | Days in market divided by all days |
| ME-035 | Turnover | How much you trade | Value traded per year divided by capital |
| ME-036 | Implementation shortfall | Cost of getting from idea to fill | Fill price against price at the decision |
| ME-037 | Slippage in basis points | Gap between expected and real fill | Difference divided by price, times 10,000 |
| ME-038 | Capacity | How much money the idea can hold | Capital at which market impact eats the edge |
| ME-039 | Maximum adverse excursion | How far trades go against you first | Worst open loss in each trade |
| ME-040 | Maximum favourable excursion | How much open profit you had | Best open profit in each trade |
| ME-041 | Exit efficiency | How much of the move you kept | Captured profit divided by best open profit |
| ME-042 | Best and worst month | The range you should expect | Highest and lowest monthly return |
| ME-043 | Streak length | Longest run of losses | Longest sequence of losing trades |
| ME-044 | Recovery factor | How well profit repays pain | Net profit divided by maximum drawdown |
| ME-045 | Serenity against buy and hold | Was it worth the effort | Your return, drawdown and hours against simply holding an index |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
