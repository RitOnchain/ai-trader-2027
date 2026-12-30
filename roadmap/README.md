# The roadmap: from zero to your own AI trading desk

Five stages. Each one ends with a test. Do not move on until you pass it.

The money figures are rough guides, not targets.

| Stage | How long | Money at risk | How you trade | The test to pass |
|---|---|---|---|---|
| **0. Survive** | 0 to 3 months | None. Paper only | Every trade on paper | 50 paper trades, rules followed at least 85% of the time, still positive after doubling your costs, kill switch tested |
| **1. AI helps, you decide** | 3 to 9 months | Small | Claude researches and prepares. You approve every trade | 6 months net positive, worst fall under 10%, at least 100 live trades |
| **2. First bot** | 9 to 18 months | Medium | One or two simple tested bots inside a capped account | Live results match the backtest at least 95% of the time, no unresolved outages |
| **3. Several strategies** | 18 to 36 months | Larger | Three to five strategies that do not move together | Beats an index fund plus cash after costs, across two different kinds of market |
| **4. Your own desk** | 3 years and beyond | Yours to decide | You set the limits, the desk does the routine work | Keep capital safe, keep taxes clean, keep worst fall under 12% |

## Stage 0. Survive

Most people quit here because it is boring. That is why it works.

1. Learn five words: [expectancy, drawdown, slippage, position size, stop](../library/glossary/README.md).
2. Open a paper account with a [broker that works with Claude](https://quants.md/brokers/). Pick **one** market from the [world guides](../library/world/README.md).
3. Pick **one** strategy from the [strategy library](../library/strategies/README.md). Not three.
4. Ask Claude to size every trade so one loss costs you half a percent of the account.
5. Write every trade down with the [end of day journal playbook](../skills/README.md).

**Read next:** [What is going wrong with your trading?](../problems/README.md)

## Stage 1. AI helps, you decide

1. Install the library and the playbooks in Claude Code: see the [front page](../README.md#quick-start).
2. Run the morning brief before the market opens.
3. Let Claude find setups, check the chart, set the stop and work out the size. **You** press the button.
4. Set a hard daily loss limit with your broker, not only in your head. Add the [paper-only guard and order size limit](https://quants.md/hooks/) to Claude Code.
5. Every Sunday, find your worst habit and remove it.

## Stage 2. First bot

1. Write the idea on one page: who loses money to you, and why?
2. Use four settings or fewer. More settings means you are fitting noise.
3. Test it with [/backtest and /walkforward](https://quants.md/commands/), then ask Claude to attack the test with the red-team playbook.
4. Run it on paper for 30 to 60 days. Compare each fill with the backtest.
5. Go live with 5 to 10% of the planned size, in a separate account with a spending cap.

## Stage 3. Several strategies

1. Add a strategy only if it makes money at different times from the ones you have. The [strategy runner](https://quants.md/151-strategies/) shows several families side by side.
2. Give each one its own risk limit.
3. Retire a strategy when its live results fall out of the range you tested.

## Stage 4. Your own desk

Switch on the [AI trading desk](../desk/README.md) in full: 24 departments, 168 agents. Your job is now one or two hours a day: check the limits, read the report, move profits somewhere safe.

## Three rules for every stage

1. **Paper first.** Always.
2. **The AI never holds the keys alone.** Limits and the kill switch sit outside it.
3. **Never ask Claude to guess a price.** Give it live data or a screenshot.

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
