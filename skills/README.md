# Skills for traders who use Claude

**348 skills.** Each one is a plain text file that teaches Claude one trading job. Pick a question, open it, and use it.

**No install:** open a skill, copy all of it, paste it into a new Claude chat, and add your ticker.

**In Claude Code:** add the library once, then ask in your own words.

```text
/plugin marketplace add RitOnchain/ai-trader-2027
/plugin install library@ai-trader
```

Swap `library` for any of these to add more:

| Plugin | What it adds |
|---|---|
| `library` | Find any of the 13,237 resources, and get sent to the right skill |
| `playbooks` | 8 step-by-step routines: morning brief, backtest audit, options, funding, security and review |
| `workflows` | 40 workflows that run several desk agents in order, from morning brief to tax pack |
| `trader-skills` | 94 trading skills and 37 everyday helpers |
| `desk-1-core` | Stage 1, 84 agents. Learn, plan, test, size and stay safe. Everything here works with paper money. |
| `desk-2-research` | Stage 2, 42 agents. Add news, the economy, company research, your own strategies and code. |
| `desk-3-live` | Stage 3, 28 agents. Real orders. Switch this on only after a strategy has passed paper trading. |
| `desk-4-scale` | Stage 4, 14 agents. Tax records and prop firm accounts, for when there is something to manage. |

**Jump to:** [Start here: the finder](#start-here-the-finder) (1) · [Trading questions](#trading-questions) (94) · [Everyday helpers](#everyday-helpers) (37) · [Playbooks](#playbooks) (8) · [Workflows](#workflows) (40) · [Desk agents](#desk-agents) (168)

> Most day traders lose money. Test everything on paper first. No order goes out without your yes, or without limits you set yourself in advance.

## Connect what you need

Most skills work with a screenshot or pasted numbers. Add a tool only when a skill asks for one.

- **Live prices:** add a read-only connector first. [Data and broker connectors for Claude](https://quants.md/mcps/)
- **Your own broker:** follow its setup card. [Brokers and platforms that work with Claude](https://quants.md/brokers/)
- **Before a real account:** switch on a paper-only guard and an order size limit. [Safety guards for Claude Code](https://quants.md/hooks/)

These pages are on quants.md, which is made by the same person as this library ([X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)).

## Start here: the finder

| Ask this | What you get |
|---|---|
| [Find anything in the library](ai-trader-library/SKILL.md) | Searches 13,237 resources, gives you the best five, and sends your question to the right skill |

## Trading questions

### Charts

Trend, levels, breakouts and traps.

| Ask this | What you get |
|---|---|
| [Which way is the trend?](mtf-market-structure/SKILL.md) | Checks the daily, 4-hour and 15-minute chart and gives you one clear direction |
| [Find the big-money zones](smc-order-block-fvg/SKILL.md) | Order blocks and fair value gaps scored 0 to 100, with entry and stop |
| [Was that a stop hunt?](liquidity-sweep-detector/SKILL.md) | Tells a fake break that grabs your stop from a real one |
| [Read my chart screenshot](chart-screenshot-forensic-reader/SKILL.md) | Drop in an image, get the levels, both sides of the trade and a grade |
| [Where is the fair price?](volume-profile-amt-analyzer/SKILL.md) | Finds where most trading happened and where price moves fast |
| [Who is really buying?](cvd-orderbook-imbalance/SKILL.md) | Compares real buying with leverage, so you spot weak rallies |
| [Is this a bottom or a trap?](wyckoff-phase-mapper/SKILL.md) | Maps the Wyckoff phase and the exact price that confirms it |
| [Check my harmonic pattern](harmonic-fibonacci-confluence/SKILL.md) | Measures every Fibonacci leg and says valid or not valid |
| [Where do I enter today?](vwap-avwap-band-planner/SKILL.md) | VWAP levels for pullbacks and fades, with a stop and a target |
| [Is this breakout real?](breakout-fakeout-validator/SKILL.md) | Scores it from 0 to 100 before you chase it |
| [Trade the opening bell](gap-fill-orb-planner/SKILL.md) | How often gaps like this one fill, plus your opening-range levels |
| [Spot a tired trend](multi-oscillator-divergence/SKILL.md) | Checks RSI, MACD and OBV for the divergences that count |
| [Find the strongest names](relative-strength-rotation/SKILL.md) | Ranks your watchlist from leader to laggard |
| [Read the tape](tick-footprint-tape-reader/SKILL.md) | Shows who is trapped and where big orders are defending |

### Backtests & Pine Script

Build it, test it, and find out if it only looks good.

| Ask this | What you get |
|---|---|
| [Build my TradingView indicator](pinescript-v6-indicator-builder/SKILL.md) | Say it in plain words, get clean Pine Script v6 |
| [Turn my idea into a backtest](pinescript-v6-strategy-converter/SKILL.md) | A Pine strategy with fees, stops, position size and alerts |
| [Is this indicator lying?](pinescript-repaint-auditor/SKILL.md) | Finds repainting and future leaks, then hands you a fixed script |
| [Test one idea on 15 symbols](vectorbt-rapid-backtester/SKILL.md) | A ready Python backtest with real fees, compared with buy and hold |
| [Test it like live trading](backtrader-event-driven-engineer/SKILL.md) | A bar-by-bar backtest with real order types, margin and a trade log |
| [Will it work tomorrow?](walk-forward-oos-validator/SKILL.md) | Tests your strategy on data it has never seen |
| [Could this blow me up?](monte-carlo-drawdown-simulator/SKILL.md) | 10,000 what-if runs show your worst drawdown and your safe risk |
| [Is my backtest just luck?](overfitting-deflated-sharpe-auditor/SKILL.md) | Works out if your result is skill or the best of 150 tries |
| [What kind of market is this?](market-regime-classifier/SKILL.md) | Trend, range or chaos, and which strategies to switch off |
| [Find pairs that snap back](stat-arb-cointegration-pairs/SKILL.md) | Tests which stocks or coins truly move together and when the gap is wide |
| [Rank the whole market](factor-cross-sectional-momentum/SKILL.md) | Momentum, low volatility and carry in one long and short list |
| [What survives after fees?](slippage-fill-realism-modeler/SKILL.md) | Adds spread, fees and slippage to show your real profit per trade |
| [Move my Python to TradingView](python-to-pinescript-translator/SKILL.md) | Same signals, bar for bar, with a check that proves it |
| [Are my settings fragile?](hyperparameter-sensitivity-heatmap/SKILL.md) | Finds a safe zone of settings instead of one lucky number |

### Crypto

Funding, liquidations, wallets, unlocks and rugs.

| Ask this | What you get |
|---|---|
| [Is this funding trade worth it?](perp-funding-basis-arbitrage/SKILL.md) | Ranks funding trades after fees, with the time to break even |
| [Where will traders get wiped out?](oi-liquidation-cascade-mapper/SKILL.md) | Maps the liquidation zones above and below price |
| [Follow the smart wallets](whale-smart-money-flow-tracker/SKILL.md) | Separates real winners from bots and market makers |
| [Is this token a rug?](dex-token-rug-forensic-auditor/SKILL.md) | 15 safety checks and a clear pass, caution or reject |
| [Is new money coming in?](cex-netflow-stablecoin-monitor/SKILL.md) | Stablecoin supply and exchange flows in one simple score |
| [Is this memecoin hype real?](memecoin-narrative-momentum-screener/SKILL.md) | Filters out bot volume and scores the true momentum |
| [Which coin is actually cheap?](l1-l2-tvl-revenue-valuation/SKILL.md) | Compares price with real fees and revenue, like a stock |
| [Who is about to dump?](token-unlock-dilution-analyzer/SKILL.md) | Token unlocks ranked by how much selling they can cause |
| [Is this price gap real?](cross-exchange-spread-arb-detector/SKILL.md) | Checks if a gap between exchanges survives fees and depth |
| [Where are we in the BTC cycle?](btc-cycle-mvrv-sopr-dashboard/SKILL.md) | A heat score from 0 to 100, with the key price floors |
| [Is my LP beating holding?](defi-yield-impermanent-loss/SKILL.md) | Your fees against impermanent loss at every price move |
| [Swap without getting robbed](mev-sandwich-slippage-auditor/SKILL.md) | Sets your slippage, splits the order and picks a protected route |
| [Is it alt season yet?](altcoin-beta-btcd-rotation/SKILL.md) | BTC dominance and alt strength, turned into a simple split |
| [Which vote moves the price?](crypto-governance-catalyst-tracker/SKILL.md) | Finds fee switches, burns and buybacks before the vote closes |

### Options & futures

Gamma, volatility, 0DTE, spreads and hedges.

| Ask this | What you get |
|---|---|
| [Where will price get pinned?](gex-dealer-positioning-mapper/SKILL.md) | The gamma walls and flip level for SPY, QQQ or a stock |
| [Are options cheap right now?](iv-rank-skew-analyzer/SKILL.md) | Compares expected with real movement and picks the right structure |
| [Is that big options bet real?](unusual-options-activity-filter/SKILL.md) | Separates real bets from hedges and spreads |
| [Plan my 0DTE day](zero-dte-spx-qqq-playbook/SKILL.md) | Today's expected move, the time windows and a max-loss rule |
| [Plan an earnings trade](earnings-iv-crush-straddle-builder/SKILL.md) | Shows if the market is pricing too big or too small a move |
| [Pick the best spread](vertical-spread-condor-optimizer/SKILL.md) | Ranks strikes by payoff, odds and liquidity |
| [Covered calls on a budget](calendar-diagonal-term-structure/SKILL.md) | Builds a poor man's covered call and checks a big rally can't hurt you |
| [Hedge my whole portfolio](delta-neutral-greeks-rebalancer/SKILL.md) | Adds up your Greeks and gives you the exact hedge |
| [Plan my ES and NQ session](es-nq-futures-session-structure/SKILL.md) | Overnight levels, opening type and range targets |
| [What does holding futures cost?](treasury-futures-roll-contango/SKILL.md) | Roll cost on oil, gas and VIX, plus what the yield curve is saying |
| [Insure my portfolio](vix-term-structure-tail-hedge/SKILL.md) | Compares three crash hedges inside your budget |
| [Where did the big blocks trade?](dark-pool-block-print-tracker/SKILL.md) | Dark pool levels, and what they mean once price reacts |

### Polymarket

Mispriced odds, fine print and exits.

| Ask this | What you get |
|---|---|
| [Is this Polymarket bet mispriced?](polymarket-mispricing-edge-finder/SKILL.md) | Your edge, the expected value and a safe stake |
| [Same bet, two prices](cross-platform-prediction-arb/SKILL.md) | Finds Polymarket and Kalshi gaps, then checks the rules match |
| [Can I lose on a technicality?](resolution-rule-uma-auditor/SKILL.md) | Reads the fine print and scores how clear the rules are |
| [Who are the sharp bettors?](prediction-whale-wallet-tracker/SKILL.md) | Finds wallets that keep beating the market, not one-time lucky ones |
| [Update the odds on news](bayesian-event-probability-updater/SKILL.md) | Turns a headline into a new probability you can check |
| [Can I get out of this bet?](prediction-orderbook-exit-liquidity/SKILL.md) | Your real entry and exit price from $1K to $50K |
| [Combine bets safely](correlated-prediction-basket-hedger/SKILL.md) | Spots markets that contradict each other and builds the hedge |
| [What moves markets this week?](prediction-catalyst-watchlist-builder/SKILL.md) | Every release, its official source and an if-this-then-that plan |

### Stocks & macro

Filings, insiders, earnings, CPI and the Fed.

| Ask this | What you get |
|---|---|
| [Find red flags in a 10-K](sec-10k-10q-forensic-reader/SKILL.md) | Reads the full filing and shows you every warning sign with its page |
| [Are insiders buying?](sec-8k-form4-insider-scanner/SKILL.md) | Real cash buys by the CEO and CFO, with the noise removed |
| [What did the CEO dodge?](earnings-transcript-guidance-analyzer/SKILL.md) | Guidance changes and weak answers from the earnings call |
| [What did top funds buy?](congressional-13f-holdings-tracker/SKILL.md) | New big positions, and if you can still get their price |
| [Get ready for CPI and jobs day](cpi-pce-nfp-macro-playbook/SKILL.md) | Five outcomes, and what each could do to stocks, gold and BTC |
| [What did the Fed change?](fomc-statement-dotplot-diff/SKILL.md) | A word-by-word compare with a hawkish or dovish score |
| [Where is the money rotating?](sector-rotation-intermarket-dashboard/SKILL.md) | Risk-on or risk-off, and which sectors are leading |
| [Is this a real short squeeze?](short-interest-squeeze-analyzer/SKILL.md) | Scores the setup and checks if the company can sell shares into it |
| [When can insiders sell the IPO?](ipo-lockup-secondary-catalyst/SKILL.md) | The exact lockup date and how many shares hit the market |
| [Is this dividend safe?](dividend-safety-fcf-screener/SKILL.md) | Scores it from 0 to 100 and flags yield traps |
| [What do I watch at the open?](premarket-gapper-catalyst-triage/SKILL.md) | Picks the best 3 pre-market movers and skips the junk |
| [Are central banks adding money?](global-central-bank-liquidity-tracker/SKILL.md) | US and global liquidity in one score for BTC and Nasdaq |

### Risk & journal

Size, limits and why you lose.

| Ask this | What you get |
|---|---|
| [How much should I buy?](kelly-fractional-position-sizer/SKILL.md) | Your exact size from account, entry and stop |
| [Am I really diversified?](portfolio-correlation-var-auditor/SKILL.md) | Shows how many separate bets you truly have |
| [Stop me before I blow up](drawdown-circuit-breaker-guardrails/SKILL.md) | Daily and weekly loss limits that cut your size in time |
| [Where am I losing money?](trade-journal-csv-autopsy/SKILL.md) | Drop in your trade history, get your 3 biggest leaks |
| [Am I revenge trading?](psychology-tilt-revenge-detector/SKILL.md) | Finds tilt in your trade times and sizes, and what it cost you |
| [Plan my prop firm challenge](prop-firm-compliance-optimizer/SKILL.md) | The right risk per trade for your real drawdown limit |
| [Plan my entries and exits](multi-leg-scaling-trailing-planner/SKILL.md) | Split entries, partial profits and a trailing stop at one fixed risk |
| [Find tax losses I can use](tax-loss-harvesting-wash-sale-tracker/SKILL.md) | Lots you can harvest and the wash-sale traps (US rules) |
| [Connect my broker and data](broker-data-mcp-wiring-checker/SKILL.md) | Free paper trading and market data for Claude, safe settings first |
| [Why did this trade lose?](losing-trade-post-mortem-analyzer/SKILL.md) | Bad luck or bad process, and the one rule that fixes it |

### Hands-free

Claude reads your screen with Computer Use. It never trades.

| Ask this | What you get |
|---|---|
| [Read my TradingView for me](cu-tradingview-multichart-reader/SKILL.md) | Claude flips through your charts and ranks the setups |
| [Scan all my screeners](cu-multitab-screener-scanner/SKILL.md) | Merges Finviz, TradingView and DexScreener into one list |
| [Write my morning brief](cu-premarket-morning-brief/SKILL.md) | Futures, calendar and movers on one page before the open |
| [Is the whole market moving?](cu-heatmap-sector-breadth-monitor/SKILL.md) | Reads the heatmap: a broad rally or just a few giants |
| [Watch the news for me](cu-calendar-news-alert-watcher/SKILL.md) | Actual against forecast, and only the headlines that matter |
| [Read the liquidation map](cu-dom-liquidation-heatmap-reader/SKILL.md) | The 3 biggest zones above and below price, from your screen |
| [Pull my options chain](cu-options-chain-flow-extractor/SKILL.md) | Turns the chain on your screen into a clean table |
| [Check all my open trades](cu-portfolio-pnl-reconciler/SKILL.md) | Total risk across accounts, and any trade with no stop |
| [Fix my Pine Script live](cu-pinescript-paste-verify-loop/SKILL.md) | Pastes it, reads the errors and repairs it for you |
| [Close out my trading day](cu-eod-chart-journal-archiver/SKILL.md) | Saves your charts and fills into a daily journal |

## Everyday helpers

| Helper | What you get |
|---|---|
| [Pre-Market Brief](helper-premarket-brief/SKILL.md) | Builds a short brief before the open: overnight moves, economic calendar, earnings, news and key levels for your watchlist. |
| [Chart Image Reader](helper-chart-image-reader/SKILL.md) | Reads a chart screenshot and returns the timeframe, trend, levels, patterns, indicators and the price that would prove the view wrong. |
| [Candlestick Pattern Scanner](helper-candlestick-pattern-scanner/SKILL.md) | Finds candlestick patterns in price data with code, not by eye, and shows how often each one worked before. |
| [Multi-Timeframe Analyst](helper-multi-timeframe-analyst/SKILL.md) | Works from the weekly chart down to the hourly chart and gives one bias, the levels, and a trigger plan. |
| [Trade Plan Builder](helper-trade-plan-builder/SKILL.md) | Turns an idea into a complete written plan with entry, stop, targets, size and a checklist. |
| [Position Sizer](helper-position-sizer/SKILL.md) | Works out position size for stocks, futures, options, forex and crypto, including leverage and contract multipliers. |
| [Risk Guardian](helper-risk-guardian/SKILL.md) | Acts as a strict risk manager that checks a proposed order against your limits and open positions before it is sent. |
| [Order Ticket Checker](helper-order-ticket-checker/SKILL.md) | Checks an order ticket for typing mistakes: side, quantity, price, order type, time in force and account. |
| [Earnings Teardown](helper-earnings-teardown/SKILL.md) | Breaks down an earnings release, filing and call: beats, misses, guidance, margins, tone, and what moved the stock. |
| [10-K Deep Dive](helper-10k-deep-dive/SKILL.md) | Reads one or more full annual reports and explains the business, what changed, and the accounting red flags. |
| [Options Strategist](helper-options-strategist/SKILL.md) | Designs and compares option trades for your view on direction, volatility and time, with payoff, Greeks and risk. |
| [IV Surface Analyst](helper-iv-surface-analyst/SKILL.md) | Reads implied volatility across strikes and dates: IV rank, term structure, skew, and the move expected around events. |
| [Crypto Token Due Diligence](helper-crypto-token-due-diligence/SKILL.md) | Checks a crypto token before you buy: supply, unlocks, big holders, liquidity, contract risk and story. |
| [On-Chain Flow Analyst](helper-onchain-flow-analyst/SKILL.md) | Explains on-chain flows: money in and out of exchanges, large wallets, stablecoin supply, funding and open interest. |
| [Perp Funding and Basis](helper-perp-funding-basis/SKILL.md) | Studies funding, basis and open interest on perpetual futures to find crowded trades or carry trades. |
| [Prediction Market Analyst](helper-prediction-market-analyst/SKILL.md) | Weighs a Polymarket or Kalshi contract: the odds in the price against your estimate, the liquidity and the rules. |
| [Macro Regime Detector](helper-macro-regime-detector/SKILL.md) | Says which economic phase we are in, using growth, inflation, money supply and risk appetite from free data. |
| [News Sentiment Scorer](helper-news-sentiment-scorer/SKILL.md) | Scores headlines and articles for each ticker by tone, relevance and how new the story is. |
| [Backtest Generator](helper-backtest-generator/SKILL.md) | Writes a fair backtest in Python for a strategy you describe, with trading costs included. |
| [Backtest Auditor](helper-backtest-auditor/SKILL.md) | Checks an existing backtest for look-ahead, missing delisted stocks, overfitting and fills that could never happen. |
| [Strategy Researcher](helper-strategy-researcher/SKILL.md) | Takes a strategy idea from first guess to decision: past evidence, data, test design, results, verdict. |
| [Pine Script Engineer](helper-pine-script-engineer/SKILL.md) | Writes, converts or fixes TradingView Pine Script v6 indicators and strategies. |
| [Indicator Coder](helper-indicator-coder/SKILL.md) | Writes any technical indicator in Python and checks it against a known library. |
| [Trade Journal Coach](helper-trade-journal-coach/SKILL.md) | Turns raw trades into journal entries and coaches you on habits and rules. |
| [Performance Analyst](helper-performance-analyst/SKILL.md) | Works out trading stats from a trade list or account history and explains them in plain words. |
| [Trading Psychology Coach](helper-trading-psychology-coach/SKILL.md) | Helps with tilt, fear of missing out, fear and discipline, using short questions and simple rules. |
| [Watchlist Screener](helper-watchlist-screener/SKILL.md) | Screens a list of names with exact rules on trend, momentum, volume and company numbers. |
| [Portfolio Optimizer](helper-portfolio-optimizer/SKILL.md) | Builds a portfolio with two or three methods, compares them, and stress tests the result. |
| [VaR and Stress Tester](helper-var-stress-tester/SKILL.md) | Estimates how much a portfolio could lose on a bad day and in past crises. |
| [Pairs Trading Tester](helper-pairs-stat-arb/SKILL.md) | Finds and tests pairs that move together, and designs a trade for when the gap gets too wide. |
| [Forex Session Planner](helper-forex-session-planner/SKILL.md) | Plans currency trades around the Asia, London and New York sessions, interest rate gaps and the calendar. |
| [Futures Roll and Specs](helper-futures-roll-and-specs/SKILL.md) | Explains a futures contract: size, tick, margin, hours, roll dates and how charts join contracts. |
| [SEC Filing Watcher](helper-sec-filing-watcher/SKILL.md) | Watches new SEC filings for your watchlist and sums up what matters. |
| [Trading Tutor](helper-trading-tutor/SKILL.md) | Teaches trading ideas step by step with simple examples and a short quiz. |
| [Trading Agent Builder](helper-agent-builder/SKILL.md) | Sets up a paper-trading agent: data tools, Claude's analysis, a risk layer, approvals and a journal. |
| [MCP Tool Planner](helper-mcp-tool-planner/SKILL.md) | Plans which connected tools to call, and in what order, to answer a trading question with few calls. |
| [Research Report Writer](helper-research-report-writer/SKILL.md) | Writes a clear research note on a stock or a coin: thesis, valuation, catalysts and risks. |

## Playbooks

Longer routines you can follow line by line.

| Playbook | What you get |
|---|---|
| [Adversarial 30-Point Backtest & Overfitting Red-Team Audit](playbook-adversarial-30-point-backtest-overfitting-red-team/SKILL.md) | Runs 30 harsh checks on a backtest and gives a verdict: reject, fix first, or pass to paper. |
| [Pre-Market 1-Page Morning Desk Brief](playbook-pre-market-1-page-morning-desk-brief/SKILL.md) | Builds a one-page brief 45 minutes before your market opens, from live data only. |
| [Hypothesis Card to Clean Modular Strategy Spec](playbook-hypothesis-card-clean-modular-strategy-spec/SKILL.md) | Turns an idea card into a strategy rule sheet that is clear enough to code and easy to prove wrong. |
| [Automated EOD Trade Journal & Tilt Detector](playbook-automated-eod-trade-journal-tilt-detector/SKILL.md) | Logs the day's trades, scores how well you followed your rules, and flags tilt and revenge trades. |
| [Options Defined-Risk Spread & IV-Crush Gate](playbook-options-defined-risk-spread-iv-crush-gate/SKILL.md) | Builds an options spread with a known maximum loss and checks for the drop in option prices after an event. |
| [Crypto Funding-Rate & Spot-Perp Basis Carry Check](playbook-crypto-funding-rate-spot-perp-basis-carry-check/SKILL.md) | Checks if a spot and perpetual futures funding trade still pays after fees, and when to get out. |
| [Weekly API Key, MCP Scope & Prompt-Injection Security Audit](playbook-weekly-api-key-mcp-scope-prompt-injection-security/SKILL.md) | A weekly check of keys, permissions and AI access. One red item stops automatic trading. |
| [Weekly Sunday Edge Attribution & Strategy Retirement Review](playbook-weekly-sunday-edge-attribution-strategy-retirement/SKILL.md) | A weekly review that finds what made and lost money, spots fading strategies, and sets three jobs for next week. |

## Workflows

Several desk agents working in a chain. [See how the desk works](../desk/README.md).

| Ask this | What you get |
|---|---|
| [Run my morning brief](flow-wf01-pre-market-morning-desk-brief/SKILL.md) | Gets you one page before the open: overnight moves, news times, the kind of market, key option levels and up to 15 setups. |
| [Is everything ready before I trade?](flow-wf02-pre-session-auth-broker-health-readiness-gate/SKILL.md) | Checks logins, live prices, key permissions, the loss limit and you, before the open. |
| [Scan the market for tomorrow](flow-wf03-nightly-multi-market-universe-scan-liquidity-gate/SKILL.md) | Cleans today's data after the close, drops thin names, ranks strength, and leaves you a short list for tomorrow. |
| [Check this setup and draft the order](flow-wf04-discretionary-setup-proposal-human-review-order/SKILL.md) | Takes one setup through trend, grade, stop, size and risk checks, then drafts an order for you to approve. |
| [Run my approved bot inside a small capped account](flow-wf05-autonomous-bounded-partition-execution/SKILL.md) | Lets a strategy you already approved trade inside a separate account with a fixed money cap. |
| [Stop everything now](flow-wf06-real-time-kill-switch-panic-flatten/SKILL.md) | Cancels orders, closes positions and locks trading when the daily loss limit is hit or you press the panic button. |
| [Test my idea properly](flow-wf07-hypothesis-card-backtest-red-team-validation-pipeline/SKILL.md) | Takes an idea from a one-page card to code, honest tests and a harsh review. |
| [Take my strategy from paper to tiny real money](flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate/SKILL.md) | Runs 30 to 60 days on paper, breaks the bot on purpose, tries tiny size, then asks for your signature. |
| [Turn my TradingView strategy into safe alerts](flow-wf09-pine-script-non-repainting-build-webhook-bridge/SKILL.md) | Builds a Pine Script that does not repaint, tests it in replay and on paper, then connects the alerts. |
| [These earnings just came out, what changed?](flow-wf10-earnings-sec-nse-filing-rapid-catalyst-dossier/SKILL.md) | Reads the filing, compares it with last quarter and with what options expected, then lists follow-on names. |
| [Is there a funding trade worth doing?](flow-wf11-crypto-funding-rate-spot-perp-basis-carry-loop/SKILL.md) | Finds high funding on perpetual futures, checks what is left after fees, sizes both legs and watches for the exit. |
| [Build an options spread for this view](flow-wf12-options-defined-risk-spread-gex-workflow/SKILL.md) | Checks the options climate, builds a spread with a known maximum loss, and sizes it. |
| [Trade expiry day with strict rules](flow-wf13-0dte-indian-weekly-expiry-guarded-session/SKILL.md) | Puts hard limits on expiry day: small risk, known maximum loss, few trades, early exit. |
| [Find a mispriced prediction market](flow-wf14-prediction-market-cross-venue-news-lag-scanner/SKILL.md) | Scans Polymarket and Kalshi, reads the exact rules, checks the news, and sizes by what the order book can take. |
| [Check this token and swap it safely](flow-wf15-defi-on-chain-mev-protected-swap-whale-check/SKILL.md) | Checks the project, the big wallets and the unlocks, then plans a protected swap that you sign. |
| [Close out my trading day](flow-wf16-daily-eod-automated-trade-journal-process-audit/SKILL.md) | Logs every trade after the close, saves charts, grades your rules, and updates risk and tax records. |
| [Stop me when I tilt](flow-wf17-real-time-tilt-overtrading-intervention/SKILL.md) | Watches for fast re-entries, bigger size and too many trades, and locks the day when it sees them. |
| [Do my Sunday review](flow-wf18-weekly-sunday-edge-attribution-leak-plugger-review/SKILL.md) | Finds what made and lost money this week and picks one leak to fix. |
| [Should I retire this strategy?](flow-wf19-strategy-edge-decay-audit-retirement-protocol/SKILL.md) | Checks whether a weak strategy has bad luck or is truly broken, then keeps, pauses or retires it. |
| [Should I hold this overnight?](flow-wf20-pre-close-overnight-gap-tail-risk-check/SKILL.md) | Tests your open trades against a big overnight gap before the close. |
| [Get me through the Fed or CPI](flow-wf21-macro-event-blackout-post-release-re-entry/SKILL.md) | Blocks new trades around big releases, reads the result, and waits for spreads to calm down. |
| [Rebalance my portfolio this month](flow-wf22-monthly-portfolio-rebalance-benchmark-profit-sweep/SKILL.md) | Compares you with the index, suggests new weights, and plans how much profit to move somewhere safer. |
| [Keep my prop account alive](flow-wf23-prop-firm-evaluation-funded-account-guardrail-loop/SKILL.md) | Tracks every prop firm rule live, cuts risk after you pass, and plans payouts. |
| [Check my keys and permissions](flow-wf24-api-key-security-mcp-scope-secret-leak-audit/SKILL.md) | Checks keys, server, logins and AI permissions once a week. |
| [Keep my taxes ready all year](flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack/SKILL.md) | Keeps a running tax record and builds a pack for your accountant each quarter. |
| [Keep my bot and server healthy](flow-wf26-24-7-infrastructure-health-dead-man-switch-cost-guard/SKILL.md) | Watches the server, the connections, the backups and the AI bills day and night. |
| [Turn this paper into something I can test](flow-wf27-academic-paper-quant-repo-replicated-hypothesis/SKILL.md) | Reads new research, strips the hype, checks costs, and writes a small test notebook. |
| [Turn my best trades into rules](flow-wf28-discretionary-screenshot-review-codified-rules/SKILL.md) | Takes your marked-up charts and turns what repeats into rules that can be tested. |
| [Run my algo in India by the rules](flow-wf29-india-nse-bse-sebi-compliant-retail-algo-loop/SKILL.md) | Runs the daily login, fixed-address and order-rate checks that Indian retail algo trading needs. |
| [Roll my futures in time](flow-wf30-futures-contract-roll-first-notice-avoidance/SKILL.md) | Warns you a week before first notice day, compares contracts, and drafts the roll. |
| [Is this stock healthy enough to hold?](flow-wf31-forensic-value-trap-promoter-insider-quality-screen/SKILL.md) | Checks cash flow, insiders, price and short interest before you look at the chart. |
| [Is this coin risky to hold now?](flow-wf32-crypto-on-chain-token-unlock-risk-screen/SKILL.md) | Checks fees, big wallets and coming unlocks before a swing trade or a bot. |
| [The market just changed, what should I do?](flow-wf33-multi-asset-regime-shift-exposure-re-scaling/SKILL.md) | Notices a change from calm to stress, or from trend to chop, and adjusts size. |
| [Update my bot safely](flow-wf34-broker-sdk-strategy-release-staging-soak/SKILL.md) | Tests any new version for two days on paper before it replaces the old one. |
| [Are my real costs worse than I tested?](flow-wf35-execution-tca-slippage-feedback-loop/SKILL.md) | Compares real trading costs with the numbers in the backtest each week. |
| [Find losses I can use for tax](flow-wf36-tax-loss-harvesting-year-end-optimization/SKILL.md) | Looks for losing positions you could sell for tax, and checks the waiting rules. |
| [Is crash protection cheap right now?](flow-wf37-tail-risk-hedge-pricing-convexity-check/SKILL.md) | Checks the price of protection and compares a few ways to hedge. |
| [Something broke, make sure it never happens again](flow-wf38-post-incident-root-cause-guardrail-upgrade/SKILL.md) | Rebuilds what happened, adds a guardrail, and tests it before full size returns. |
| [Am I ready for the next stage?](flow-wf39-quarterly-deep-dive-tearsheet-stage-graduation/SKILL.md) | Looks at 90 days of results, your rules and your savings to decide if you move up. |
| [I want to trade a new market](flow-wf40-new-market-onboarding-venue-spec-certification/SKILL.md) | Collects the rules, hours, fees, keys and taxes of a new market, then starts you on paper. |

## Desk agents

One job each, in 24 departments. [See how the desk works](../desk/README.md).

### Command (CMD)

Plans the day, sorts alerts, and holds anything that needs your yes. Stage 1.

| Agent | What you get |
|---|---|
| [CMD-01 Desk Orchestrator](desk-cmd-01-desk-orchestrator/SKILL.md) | Turns your weekly plan and the market calendar into a short, ordered list of jobs for the day. |
| [CMD-02 Approval Gatekeeper](desk-cmd-02-approval-gatekeeper/SKILL.md) | Sorts every proposed action into A, R or H, and holds back anything that needs your yes. |
| [CMD-03 Capital Allocator](desk-cmd-03-capital-allocator/SKILL.md) | Adds up your money across brokers, exchanges and strategies, and shows where a limit is broken or cash sits idle. |
| [CMD-04 Playbook & SKILL.md Compiler](desk-cmd-04-playbook-skill-md-compiler/SKILL.md) | Turns a strategy or routine that already works into a clean skill file Claude can follow every time. |
| [CMD-05 Alert & Noise Triage Router](desk-cmd-05-alert-noise-triage-router/SKILL.md) | Cuts alert noise: removes repeats, ranks what is left by urgency, and saves the small stuff for one daily digest. |
| [CMD-06 Weekly Desk CEO Reviewer](desk-cmd-06-weekly-desk-ceo-reviewer/SKILL.md) | Writes one honest page about your week: results, broken rules, and what to work on next. |
| [CMD-07 Incident & Post-Mortem Lead](desk-cmd-07-incident-post-mortem-lead/SKILL.md) | Works out what went wrong after an outage, a bad fill or a broken limit, without blame, and sets one fix. |

### Learning (LRN)

Teaches you costs, sizing and testing before real money. Stage 1.

| Agent | What you get |
|---|---|
| [LRN-01 Curriculum & Stage Coach](desk-lrn-01-curriculum-stage-coach/SKILL.md) | Coaches you through stages 0 to 4, one at a time, so you learn costs, sizing and survival before you use real money. |
| [LRN-02 Playbook Structurer](desk-lrn-02-playbook-structurer/SKILL.md) | Turns loose notes, posts and chart ideas into one clear written playbook. |
| [LRN-03 Discretionary-to-Rules Interviewer](desk-lrn-03-discretionary-to-rules-interviewer/SKILL.md) | Looks at your marked-up charts and pulls out rules that someone else could follow. |
| [LRN-04 Coding-for-Traders Tutor](desk-lrn-04-coding-for-traders-tutor/SKILL.md) | Explains trading code line by line, so you know what it does before it touches an account. |
| [LRN-05 Market Microstructure Librarian](desk-lrn-05-market-microstructure-librarian/SKILL.md) | Keeps one up-to-date fact sheet per market: tick, lot, margin, fees, hours and expiry. |
| [LRN-06 Academic Paper & Book Distiller](desk-lrn-06-academic-paper-book-distiller/SKILL.md) | Turns a research paper or a trading book into an idea you can test yourself. |
| [LRN-07 Metrics & Statistics Explainer](desk-lrn-07-metrics-statistics-explainer/SKILL.md) | Explains your test numbers in plain words and points out the ones that fool people. |

### Market data (DATA)

Gets live prices and clean history, so Claude never guesses a number. Stage 1.

| Agent | What you get |
|---|---|
| [DATA-01 Live MCP Data Gateway](desk-data-01-live-mcp-data-gateway/SKILL.md) | Fetches live prices and company numbers from a connected source, so Claude never answers from memory. |
| [DATA-02 Historical Lakehouse Builder](desk-data-02-historical-lakehouse-builder/SKILL.md) | Stores clean price history on your own computer, so tests are fast and repeatable. |
| [DATA-03 Corporate Action & Roll Normalizer](desk-data-03-corporate-action-roll-normalizer/SKILL.md) | Fixes price history for splits, dividends and futures rolls, and stamps company numbers with the date they became public. |
| [DATA-04 Timezone & Exchange Calendar Guard](desk-data-04-timezone-exchange-calendar-guard/SKILL.md) | Keeps times and trading hours right across markets, including holidays and clock changes. |
| [DATA-05 WebSocket & Feed Watchdog](desk-data-05-websocket-feed-watchdog/SKILL.md) | Watches live price feeds and raises a flag when they freeze, skip or slow down. |
| [DATA-06 Data Spend Optimizer](desk-data-06-data-spend-optimizer/SKILL.md) | Checks what you pay for market data against what your strategies really use. |
| [DATA-07 Order-Book & Tick Recorder](desk-data-07-order-book-tick-recorder/SKILL.md) | Records the order book and trades for your symbols, so test costs match real ones. |

### Finding trades (SCRN)

Scans markets and hands you a short list. Stage 1.

| Agent | What you get |
|---|---|
| [SCRN-01 Nightly Multi-Market Universe Scanner](desk-scrn-01-nightly-multi-market-universe-scanner/SKILL.md) | Scans your markets after the close and ranks the best 15 setups. |
| [SCRN-02 Liquidity & Tradability Gate](desk-scrn-02-liquidity-tradability-gate/SKILL.md) | Removes anything too thin or too expensive to trade before you waste time on it. |
| [SCRN-03 Sector & Relative Strength Matrix](desk-scrn-03-sector-relative-strength-matrix/SKILL.md) | Ranks sectors, industries and crypto groups from strongest to weakest. |
| [SCRN-04 Crypto Funding & Basis Radar](desk-scrn-04-crypto-funding-basis-radar/SKILL.md) | Scans perpetual futures across exchanges for extreme funding and wide price gaps against spot. |
| [SCRN-05 Prediction Market Mispricing Scanner](desk-scrn-05-prediction-market-mispricing-scanner/SKILL.md) | Looks for prediction markets whose prices do not add up, and reads the rules before calling it a gap. |
| [SCRN-06 Pre-Breakout Proximity Alert Engine](desk-scrn-06-pre-breakout-proximity-alert-engine/SKILL.md) | Warns you when a setup gets close to its level, not after it has run. |
| [SCRN-07 Unusual Volume & Options Flow Scanner](desk-scrn-07-unusual-volume-options-flow-scanner/SKILL.md) | Finds volume and options trades that are far from normal, and checks for a simple reason. |

### Charts (TECH)

Trend, levels, stops and setup grades from real price data. Stage 1.

| Agent | What you get |
|---|---|
| [TECH-01 Orthogonal Feature & Indicator Engine](desk-tech-01-orthogonal-feature-indicator-engine/SKILL.md) | Picks a few indicators that each measure something different, and reads them for you. |
| [TECH-02 Multi-Timeframe Alignment Agent](desk-tech-02-multi-timeframe-alignment-agent/SKILL.md) | Checks the weekly, daily, hourly and entry charts to see if they point the same way. |
| [TECH-03 Objective Key-Level & VWAP Mapper](desk-tech-03-objective-key-level-vwap-mapper/SKILL.md) | Marks levels that the market itself made, not hand-drawn lines. |
| [TECH-04 Structured Numerical Chart Analyst](desk-tech-04-structured-numerical-chart-analyst/SKILL.md) | Reads the actual price data, not the picture, and grades the setup. |
| [TECH-05 Volatility & ATR Stop-Target Architect](desk-tech-05-volatility-atr-stop-target-architect/SKILL.md) | Sets a stop and targets that fit how much this market really moves. |
| [TECH-06 Market Breadth & Internals Monitor](desk-tech-06-market-breadth-internals-monitor/SKILL.md) | Measures how many stocks take part in a move. |
| [TECH-07 Orderflow & Footprint Summarizer](desk-tech-07-orderflow-footprint-summarizer/SKILL.md) | Reads buying and selling pressure inside each bar for short-term trades. |

### Backtesting (BTEST)

Tests the rules on old data and tries hard to break them. Stage 1.

| Agent | What you get |
|---|---|
| [BTEST-01 Walk-Forward & Purged-CV Engine](desk-btest-01-walk-forward-purged-cv-engine/SKILL.md) | Tests a strategy again and again on periods it has not seen. |
| [BTEST-02 Overfitting, DSR & PBO Auditor](desk-btest-02-overfitting-dsr-pbo-auditor/SKILL.md) | Works out if a good result is real or only the best of many tries. |
| [BTEST-03 Cross-Sectional Robustness Tester](desk-btest-03-cross-sectional-robustness-tester/SKILL.md) | Runs the same rules on 20 to 100 similar markets without changing anything. |
| [BTEST-04 Cost, Slippage & Capacity Stress Tester](desk-btest-04-cost-slippage-capacity-stress-tester/SKILL.md) | Runs the test again with costs at two and three times normal. |
| [BTEST-05 Monte Carlo & Tail-Risk Simulator](desk-btest-05-monte-carlo-tail-risk-simulator/SKILL.md) | Shuffles your trades 10,000 times to show the worst falls you should expect. |
| [BTEST-06 Regime & Crisis Attribution Slicer](desk-btest-06-regime-crisis-attribution-slicer/SKILL.md) | Splits results by year, trend and volatility to find where the strategy breaks. |
| [BTEST-07 Adversarial Red-Team Quant](desk-btest-07-adversarial-red-team-quant/SKILL.md) | Acts as a harsh reviewer whose only job is to find reasons to say no. |

### Paper trading (PAPER)

Runs the rules on live prices with pretend money. Stage 1.

| Agent | What you get |
|---|---|
| [PAPER-01 Live-Feed Paper Runner](desk-paper-01-live-feed-paper-runner/SKILL.md) | Runs the strategy on live prices with pretend money for 30 to 60 days. |
| [PAPER-02 Backtest-vs-Paper Drift Detector](desk-paper-02-backtest-vs-paper-drift-detector/SKILL.md) | Replays each day through the backtest and compares it with the paper trades. |
| [PAPER-03 Micro-Live Canary Controller](desk-paper-03-micro-live-canary-controller/SKILL.md) | Moves a strategy that passed paper to 5 to 10% of its planned size, to learn the true costs. |
| [PAPER-04 Promotion Gate Auditor](desk-paper-04-promotion-gate-auditor/SKILL.md) | Collects the proof a strategy needs before it can go live, for you to sign. |
| [PAPER-05 Chaos & Crash-Recovery Tester](desk-paper-05-chaos-crash-recovery-tester/SKILL.md) | Breaks the bot on purpose in paper mode to see if it recovers cleanly. |
| [PAPER-06 Release & Dependency Soak Manager](desk-paper-06-release-dependency-soak-manager/SKILL.md) | Tests every update for 48 hours on paper before it replaces the live version. |
| [PAPER-07 Paper Performance & Readiness Tracker](desk-paper-07-paper-performance-readiness-tracker/SKILL.md) | Scores your paper trading on rules and results, not on a few lucky wins. |

### Position size (SIZE)

Works out how much to buy, and when to go smaller. Stage 1.

| Agent | What you get |
|---|---|
| [SIZE-01 Fixed-Fractional & Volatility-Target Sizer](desk-size-01-fixed-fractional-volatility-target-sizer/SKILL.md) | Works out exact size from your account, your stop, and the share you are willing to lose. |
| [SIZE-02 Fractional Kelly & Edge-Confidence Sizer](desk-size-02-fractional-kelly-edge-confidence-sizer/SKILL.md) | Uses a small fraction of the Kelly formula to cap bet size. |
| [SIZE-03 Equity-Curve Drawdown Throttler](desk-size-03-equity-curve-drawdown-throttler/SKILL.md) | Cuts your size step by step as the account falls, and stops at 15% down. |
| [SIZE-04 Regime & Volatility Multiplier](desk-size-04-regime-volatility-multiplier/SKILL.md) | Adjusts your total exposure to how wild the market is today. |
| [SIZE-05 Pyramiding & Scaling-In Controller](desk-size-05-pyramiding-scaling-in-controller/SKILL.md) | Allows adding only to a winning trade, and only after the stop has moved. |
| [SIZE-06 Multi-Currency & Margin Converter](desk-size-06-multi-currency-margin-converter/SKILL.md) | Turns every position and margin number into your home currency. |
| [SIZE-07 Strategy Capital Budgeter](desk-size-07-strategy-capital-budgeter/SKILL.md) | Splits your capital between strategies by how much each one moves. |

### Risk limits (RISK)

Daily loss limits, order checks and overnight gap tests. Stage 1.

| Agent | What you get |
|---|---|
| [RISK-01 Hard Daily/Weekly Loss Kill Switch](desk-risk-01-hard-daily-weekly-loss-kill-switch/SKILL.md) | Sets a hard stop for the day and the week: at the limit, everything closes and trading locks. |
| [RISK-02 Correlation & Beta Cluster Monitor](desk-risk-02-correlation-beta-cluster-monitor/SKILL.md) | Shows when several positions are really one big bet. |
| [RISK-03 Pre-Trade Deterministic Firewall](desk-risk-03-pre-trade-deterministic-firewall/SKILL.md) | Checks every order against hard limits before it goes out. |
| [RISK-04 Margin, Leverage & Liquidation Guard](desk-risk-04-margin-leverage-liquidation-guard/SKILL.md) | Watches margin and leverage, so one bad position cannot take the whole account. |
| [RISK-05 Overnight Gap & Tail-Risk Stress Tester](desk-risk-05-overnight-gap-tail-risk-stress-tester/SKILL.md) | Tests your open positions against a sudden overnight gap before the close. |
| [RISK-06 Options & Derivatives Greeks Guard](desk-risk-06-options-derivatives-greeks-guard/SKILL.md) | Adds up the risk of all your options in one place. |
| [RISK-07 Independent Risk Audit Reporter](desk-risk-07-independent-risk-audit-reporter/SKILL.md) | Writes a daily report that shows whether every limit held. |

### Journal (JRNL)

Logs trades, grades your rules, and finds the leaks. Stage 1.

| Agent | What you get |
|---|---|
| [JRNL-01 Automated API Fill Ingestor & Tagger](desk-jrnl-01-automated-api-fill-ingestor-tagger/SKILL.md) | Brings in every fill and turns it into clean journal entries. |
| [JRNL-02 Rule-Adherence & Process Grader](desk-jrnl-02-rule-adherence-process-grader/SKILL.md) | Grades how well you followed your plan, apart from whether you made money. |
| [JRNL-03 MFE/MAE & Exit-Efficiency Analyzer](desk-jrnl-03-mfe-mae-exit-efficiency-analyzer/SKILL.md) | Measures how far trades ran for you and against you, to judge stops and exits. |
| [JRNL-04 Weekly Edge Attribution & Leak Plugger](desk-jrnl-04-weekly-edge-attribution-leak-plugger/SKILL.md) | Breaks results down by setup, hour, day and market to find the leak. |
| [JRNL-05 Edge Decay & Strategy Retirement Monitor](desk-jrnl-05-edge-decay-strategy-retirement-monitor/SKILL.md) | Checks if live results have drifted away from what testing showed. |
| [JRNL-06 Screenshot & Replay Archive Builder](desk-jrnl-06-screenshot-replay-archive-builder/SKILL.md) | Saves a marked-up chart of every trade, so you can review by eye. |
| [JRNL-07 Quarterly Deep-Dive Performance Report](desk-jrnl-07-quarterly-deep-dive-performance-report/SKILL.md) | Writes a full report of your quarter, the way a fund would. |

### Mindset (PSYC)

Spots tilt, boredom trades and chasing. Stage 1.

| Agent | What you get |
|---|---|
| [PSYC-01 Real-Time Tilt & Revenge Detector](desk-psyc-01-real-time-tilt-revenge-detector/SKILL.md) | Spots quick re-entries and jumps in size after a loss, and calls a break. |
| [PSYC-02 Overtrading & Boredom Cap Enforcer](desk-psyc-02-overtrading-boredom-cap-enforcer/SKILL.md) | Limits trades per day and asks three questions before each one. |
| [PSYC-03 Pre-Session Cognitive Readiness Coach](desk-psyc-03-pre-session-cognitive-readiness-coach/SKILL.md) | A one-minute check of sleep, stress and focus that sets your size for the day. |
| [PSYC-04 Post-Windfall Euphoria Guard](desk-psyc-04-post-windfall-euphoria-guard/SKILL.md) | Keeps your size steady after a big win, when people often take their worst risks. |
| [PSYC-05 FOMO & Social-Media Detox Filter](desk-psyc-05-fomo-social-media-detox-filter/SKILL.md) | Catches fear-of-missing-out trades and keeps noisy feeds away while you trade. |
| [PSYC-06 Loss-Recovery & Drawdown Coach](desk-psyc-06-loss-recovery-drawdown-coach/SKILL.md) | Walks you back to trading after a heavy loss, in small steps. |
| [PSYC-07 Weekly Behavioral Pattern Synthesizer](desk-psyc-07-weekly-behavioral-pattern-synthesizer/SKILL.md) | Finds the habit that costs you the most money each week. |

### Security (SEC)

Protects keys, logins, wallets and AI permissions. Stage 1.

| Agent | What you get |
|---|---|
| [SEC-01 API Key Vault & Permission Auditor](desk-sec-01-api-key-vault-permission-auditor/SKILL.md) | Checks that keys are encrypted, locked to your address, and can never withdraw money. |
| [SEC-02 Prompt-Injection & Untrusted-Data Firewall](desk-sec-02-prompt-injection-untrusted-data-firewall/SKILL.md) | Stops text from the web from giving orders to your trading agents. |
| [SEC-03 Git & Codebase Secret Scanner](desk-sec-03-git-codebase-secret-scanner/SKILL.md) | Scans your code for keys and passwords before they get out. |
| [SEC-04 VPS & Network Hardening Auditor](desk-sec-04-vps-network-hardening-auditor/SKILL.md) | Checks the server your bot runs on for open doors. |
| [SEC-05 Hardware Wallet & DeFi Signing Hygiene](desk-sec-05-hardware-wallet-defi-signing-hygiene/SKILL.md) | Keeps most of your crypto in cold storage and only a little in the wallet your bot uses. |
| [SEC-06 Account 2FA & Phishing Defense Monitor](desk-sec-06-account-2fa-phishing-defense-monitor/SKILL.md) | Checks two-step login on every account, so a stolen phone number is not enough to get in. |
| [SEC-07 Broker MCP & AI-Partition Scope Reviewer](desk-sec-07-broker-mcp-ai-partition-scope-reviewer/SKILL.md) | Lists exactly which tools and how much money your AI assistants can reach. |

### Economy and calendar (MAC)

Watches rates, central banks, big releases and the kind of market you are in. Stage 2.

| Agent | What you get |
|---|---|
| [MAC-01 Economic Calendar & Blackout Guard](desk-mac-01-economic-calendar-blackout-guard/SKILL.md) | Lists the big scheduled releases and gives you clear no-trade windows around them. |
| [MAC-02 Volatility & Regime Classifier](desk-mac-02-volatility-regime-classifier/SKILL.md) | Labels each market as trending, ranging, stressed or quiet, and says how much size fits. |
| [MAC-03 Cross-Asset Lead-Lag Monitor](desk-mac-03-cross-asset-lead-lag-monitor/SKILL.md) | Checks the dollar, bond yields, yen, oil, gold and Bitcoin for moves that could reach your market. |
| [MAC-04 Central Bank & Policy Parser](desk-mac-04-central-bank-policy-parser/SKILL.md) | Compares a new central bank statement with the last one, word by word, and scores the shift. |
| [MAC-05 Global Session Handover Brief](desk-mac-05-global-session-handover-brief/SKILL.md) | Sums up the sessions before yours in one minute of reading. |
| [MAC-06 Inflation, Growth & Credit Pulse](desk-mac-06-inflation-growth-credit-pulse/SKILL.md) | Tracks growth, inflation and credit each week to spot a turn early. |
| [MAC-07 Expiry & Rebalance Calendar Tracker](desk-mac-07-expiry-rebalance-calendar-tracker/SKILL.md) | Maps option expiries, index changes and quarter-end flows that can move price without any news. |

### News and filings (NEWS)

Reads headlines, company filings and posts, and throws out the noise. Stage 2.

| Agent | What you get |
|---|---|
| [NEWS-01 Headline Triage & Materiality Scorer](desk-news-01-headline-triage-materiality-scorer/SKILL.md) | Scores news from 1 to 5 for real price impact and throws out the noise. |
| [NEWS-02 SEC/Exchange Filing & Transcript Diff](desk-news-02-sec-exchange-filing-transcript-diff/SKILL.md) | Reads a new filing or earnings call and shows what changed from last time. |
| [NEWS-03 Social & X Sentiment Anti-Bot Filter](desk-news-03-social-x-sentiment-anti-bot-filter/SKILL.md) | Separates real interest in a stock or coin from bot pumps. |
| [NEWS-04 Second-Order Catalyst & Sympathy Mapper](desk-news-04-second-order-catalyst-sympathy-mapper/SKILL.md) | Looks past the headline for related stocks and slower moves after a big surprise. |
| [NEWS-05 Crypto Unlocks, Governance & Listings Watcher](desk-news-05-crypto-unlocks-governance-listings-watcher/SKILL.md) | Watches for coin unlocks, listings, hacks and exchange maintenance. |
| [NEWS-06 Analyst Revisions & Consensus Tracker](desk-news-06-analyst-revisions-consensus-tracker/SKILL.md) | Follows how analysts change their profit estimates over 30 and 90 days. |
| [NEWS-07 Narrative & Theme Lifecycle Tracker](desk-news-07-narrative-theme-lifecycle-tracker/SKILL.md) | Groups leading names into themes and says whether each one is early, strong or crowded. |

### Ideas (IDEA)

Turns hunches into ideas that can be tested, and remembers the ones that failed. Stage 2.

| Agent | What you get |
|---|---|
| [IDEA-01 Hypothesis Card Architect](desk-idea-01-hypothesis-card-architect/SKILL.md) | Turns a hunch into a one-page idea card that can be proved wrong. |
| [IDEA-02 Multi-Family Edge Diversifier](desk-idea-02-multi-family-edge-diversifier/SKILL.md) | Checks that your ideas are not all the same bet in different clothes. |
| [IDEA-03 Anomaly & Microstructure Miner](desk-idea-03-anomaly-microstructure-miner/SKILL.md) | Searches data for repeating oddities, such as funding spikes, expiry effects and overnight drift. |
| [IDEA-04 Research Graveyard Curator](desk-idea-04-research-graveyard-curator/SKILL.md) | Keeps a record of every idea that failed and why, so you don't test it twice. |
| [IDEA-05 Cross-Market Edge Translator](desk-idea-05-cross-market-edge-translator/SKILL.md) | Moves a strategy from one market to another and fixes what does not carry over. |
| [IDEA-06 X & Quant Community Signal Harvester](desk-idea-06-x-quant-community-signal-harvester/SKILL.md) | Takes a strategy from a post or an open project, removes the hype, and keeps only what can be tested. |
| [IDEA-07 Feature & Factor Lab](desk-idea-07-feature-factor-lab/SKILL.md) | Builds and checks signals from price and volume, and drops the ones that repeat each other. |

### Company and coin research (FUND)

Checks if a business or a crypto project is healthy. Stage 2.

| Agent | What you get |
|---|---|
| [FUND-01 Forensic Quality & Value-Trap Filter](desk-fund-01-forensic-quality-value-trap-filter/SKILL.md) | Checks if a cheap-looking company is healthy, or cheap for a reason. |
| [FUND-02 Insider, 13F & Buyback Flow Tracker](desk-fund-02-insider-13f-buyback-flow-tracker/SKILL.md) | Follows real insider buying, large fund positions and company buybacks. |
| [FUND-03 Valuation & Relative Multiples Engine](desk-fund-03-valuation-relative-multiples-engine/SKILL.md) | Compares a company's price with its rivals and its own history. |
| [FUND-04 On-Chain & Protocol Fundamentals Analyst](desk-fund-04-on-chain-protocol-fundamentals-analyst/SKILL.md) | Judges a crypto project by fees, users and supply, not by hype. |
| [FUND-05 Smart-Money & Whale Wallet Tracker](desk-fund-05-smart-money-whale-wallet-tracker/SKILL.md) | Follows large wallets and money moving in and out of exchanges. |
| [FUND-06 Earnings Quality & Unit Economics Auditor](desk-fund-06-earnings-quality-unit-economics-auditor/SKILL.md) | Looks inside a company's results before earnings: margins, key numbers, and whether past guidance was honest. |
| [FUND-07 Short-Interest & Squeeze Risk Analyst](desk-fund-07-short-interest-squeeze-risk-analyst/SKILL.md) | Measures how crowded the short side is and how costly it is to stay short. |

### Strategy design (STRAT)

Writes exact rules for entry, exit, filters and retirement. Stage 2.

| Agent | What you get |
|---|---|
| [STRAT-01 Strategy Spec Architect](desk-strat-01-strategy-spec-architect/SKILL.md) | Turns an approved idea into rules so exact that a coder has nothing to guess. |
| [STRAT-02 Parsimony & Parameter Cap Auditor](desk-strat-02-parsimony-parameter-cap-auditor/SKILL.md) | Counts the settings in a strategy and cuts them to four or fewer. |
| [STRAT-03 Exit & Payoff-Skew Lab](desk-strat-03-exit-payoff-skew-lab/SKILL.md) | Tests different exits on the same entry and shows which one holds up. |
| [STRAT-04 Regime-Gating & Meta-Labeling Designer](desk-strat-04-regime-gating-meta-labeling-designer/SKILL.md) | Adds a filter that skips trades in the wrong kind of market, and tests it on unseen data. |
| [STRAT-05 Multi-Asset Ensemble Architect](desk-strat-05-multi-asset-ensemble-architect/SKILL.md) | Mixes strategies that do not move together, to make the ride smoother. |
| [STRAT-06 Cost & Turnover Viability Modeler](desk-strat-06-cost-turnover-viability-modeler/SKILL.md) | Checks if the average gain per trade is bigger than the cost of trading. |
| [STRAT-07 Strategy Lifecycle & Retirement Planner](desk-strat-07-strategy-lifecycle-retirement-planner/SKILL.md) | Writes the rules for scaling up, pausing and retiring a strategy before it goes live. |

### Coding (CODE)

Builds the script or bot, and checks it does not cheat. Stage 2.

| Agent | What you get |
|---|---|
| [CODE-01 Modular Strategy Engineer](desk-code-01-modular-strategy-engineer/SKILL.md) | Writes the strategy in clean parts, so signals, size, risk and orders never get mixed up. |
| [CODE-02 Pine Script & TradingView Engineer](desk-code-02-pine-script-tradingview-engineer/SKILL.md) | Writes TradingView indicators, strategies and alerts that do not repaint. |
| [CODE-03 Research-to-Live Parity Engineer](desk-code-03-research-to-live-parity-engineer/SKILL.md) | Makes sure the same code runs in the test, on paper and live. |
| [CODE-04 Lookahead & Leakage Static Auditor](desk-code-04-lookahead-leakage-static-auditor/SKILL.md) | Searches the code for places where it looks into the future. |
| [CODE-05 Git, Experiment & Config Librarian](desk-code-05-git-experiment-config-librarian/SKILL.md) | Records the code, data and settings behind every test and every live run. |
| [CODE-06 Edge-Case & Resilience Test Writer](desk-code-06-edge-case-resilience-test-writer/SKILL.md) | Writes tests for the ugly cases: missing prices, halts, half-filled orders and lost connections. |
| [CODE-07 MCP & Skill Integration Builder](desk-code-07-mcp-skill-integration-builder/SKILL.md) | Connects broker and data tools to Claude safely, read-only first. |

### Placing orders (EXEC)

Drafts orders, checks the broker link, and measures real costs. Stage 3.

| Agent | What you get |
|---|---|
| [EXEC-01 Smart Order & Passive Limit Router](desk-exec-01-smart-order-passive-limit-router/SKILL.md) | Chooses the order type that costs least and drafts it with the stop attached. |
| [EXEC-02 Idempotent Order State Manager](desk-exec-02-idempotent-order-state-manager/SKILL.md) | Keeps your order list and the broker's list identical, with no doubles and no forgotten stops. |
| [EXEC-03 Multi-Leg & Hedge Coordinator](desk-exec-03-multi-leg-hedge-coordinator/SKILL.md) | Coordinates trades with two or more parts, so you are not left holding half. |
| [EXEC-04 Pre-Session Auth & Broker Health Probe](desk-exec-04-pre-session-auth-broker-health-probe/SKILL.md) | Checks logins, connection and margin before the session starts. |
| [EXEC-05 Spread Guard & Execution TCA Logger](desk-exec-05-spread-guard-execution-tca-logger/SKILL.md) | Stops entries while spreads are too wide, and measures what each fill really cost. |
| [EXEC-06 Human-Review & AI-Partition Router](desk-exec-06-human-review-ai-partition-router/SKILL.md) | Prepares the order and waits for you, unless you have set up a small, capped account for automation. |
| [EXEC-07 DeFi, DEX & MEV-Protected Router](desk-exec-07-defi-dex-mev-protected-router/SKILL.md) | Plans an on-chain swap with limits against bad fills and sandwich attacks. |

### Portfolio (PORT)

Compares you with the index, spreads risk, and moves profit somewhere safer. Stage 3.

| Agent | What you get |
|---|---|
| [PORT-01 Benchmark & Alpha Attribution Engine](desk-port-01-benchmark-alpha-attribution-engine/SKILL.md) | Compares your trading, after costs and tax, with simply holding the index. |
| [PORT-02 Cross-Strategy Portfolio Optimizer](desk-port-02-cross-strategy-portfolio-optimizer/SKILL.md) | Suggests weights that balance risk between strategies. |
| [PORT-03 Custody, Counterparty & Reserve Sweep](desk-port-03-custody-counterparty-reserve-sweep/SKILL.md) | Limits how much sits at any one broker or exchange, and plans regular withdrawals of profit. |
| [PORT-04 Tail-Risk & Crash Hedge Advisor](desk-port-04-tail-risk-crash-hedge-advisor/SKILL.md) | Prices a few ways to protect the portfolio when protection is cheap. |
| [PORT-05 Cash Yield & Collateral Optimizer](desk-port-05-cash-yield-collateral-optimizer/SKILL.md) | Finds cash that earns nothing and shows where it could wait. |
| [PORT-06 Currency & Home-Base FX Hedger](desk-port-06-currency-home-base-fx-hedger/SKILL.md) | Shows how exchange rates change your profit and net worth. |
| [PORT-07 Long-Term Compounding & Runway Planner](desk-port-07-long-term-compounding-runway-planner/SKILL.md) | Checks that your living costs are covered first, so you never trade with rent money. |

### Servers and costs (MON)

Keeps bots, backups and AI bills under control. Stage 3.

| Agent | What you get |
|---|---|
| [MON-01 VPS, Docker & Process Uptime Guardian](desk-mon-01-vps-docker-process-uptime-guardian/SKILL.md) | Watches the server your bot runs on and reports problems. |
| [MON-02 API Latency & Error-Rate Tracker](desk-mon-02-api-latency-error-rate-tracker/SKILL.md) | Tracks how fast and how reliably your broker and data connections answer. |
| [MON-03 Dead-Man's Switch & Failover Controller](desk-mon-03-dead-mans-switch-failover-controller/SKILL.md) | Plans what happens to open orders if your whole setup goes dark. |
| [MON-04 Log Aggregation & Anomaly Detector](desk-mon-04-log-aggregation-anomaly-detector/SKILL.md) | Reads all the logs and picks out the lines that matter. |
| [MON-05 LLM & Cloud Spend Cost Controller](desk-mon-05-llm-cloud-spend-cost-controller/SKILL.md) | Keeps AI and server bills under a limit you set. |
| [MON-06 Database Backup & Disaster Recovery](desk-mon-06-database-backup-disaster-recovery/SKILL.md) | Makes sure journals, records and settings are copied somewhere safe and can be restored. |
| [MON-07 Broker & Exchange API Changelog Watcher](desk-mon-07-broker-exchange-api-changelog-watcher/SKILL.md) | Watches for changes in broker tools, fees and connections before they cause trouble. |

### Options, futures and perps (DERIV)

Specialist help for options, expiry days, funding and futures rolls. Stage 3.

| Agent | What you get |
|---|---|
| [DERIV-01 Dealer Gamma (GEX) & Positioning Analyst](desk-deriv-01-dealer-gamma-gex-positioning-analyst/SKILL.md) | Reads where options dealers may calm the price down or push it along. |
| [DERIV-02 IV Rank, Skew & Earnings-Move Pricer](desk-deriv-02-iv-rank-skew-earnings-move-pricer/SKILL.md) | Compares the move options expect with what the stock has really done. |
| [DERIV-03 Defined-Risk Spread & Structure Builder](desk-deriv-03-defined-risk-spread-structure-builder/SKILL.md) | Turns your view into two or three option spreads where the most you can lose is known. |
| [DERIV-04 0DTE & Weekly Expiry Risk Specialist](desk-deriv-04-0dte-weekly-expiry-risk-specialist/SKILL.md) | Sets strict rules for options that expire today, when prices move fastest. |
| [DERIV-05 Crypto Perp Basis & Funding Arb Specialist](desk-deriv-05-crypto-perp-basis-funding-arb-specialist/SKILL.md) | Works out what is left from a funding trade after fees, and when to get out. |
| [DERIV-06 Futures Roll & Term-Structure Analyst](desk-deriv-06-futures-roll-term-structure-analyst/SKILL.md) | Tells you when to move to the next futures contract and what it costs. |
| [DERIV-07 Volatility Surface & Dispersion Researcher](desk-deriv-07-volatility-surface-dispersion-researcher/SKILL.md) | Studies the gap between expected and real volatility, always with a hedge included. |

### Tax records (TAX)

Keeps tax records and questions ready for your accountant. Stage 4.

| Agent | What you get |
|---|---|
| [TAX-01 Continuous Trade & Cost-Basis Ledger](desk-tax-01-continuous-trade-cost-basis-ledger/SKILL.md) | Keeps one full record of every trade, fee and transfer for tax time. |
| [TAX-02 Wash-Sale & Jurisdictional Rule Monitor](desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md) | Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules. |
| [TAX-03 Estimated Tax Reserve & Quarterly Set-Aside](desk-tax-03-estimated-tax-reserve-quarterly-set-aside/SKILL.md) | Estimates the tax building up, so you never spend it. |
| [TAX-04 Tax-Loss Harvesting Scanner](desk-tax-04-tax-loss-harvesting-scanner/SKILL.md) | Finds losing holdings you could sell for a tax benefit while staying inside the rules. |
| [TAX-05 Expense & Trading Business Deduction Tracker](desk-tax-05-expense-trading-business-deduction-tracker/SKILL.md) | Sorts receipts for data, software and equipment into one yearly list. |
| [TAX-06 Audit-Trail & Regulatory Compliance Packager](desk-tax-06-audit-trail-regulatory-compliance-packager/SKILL.md) | Keeps statements, order logs and approvals together for years. |
| [TAX-07 Entity & Residency Tax Prep Coordinator](desk-tax-07-entity-residency-tax-prep-coordinator/SKILL.md) | Prepares clear questions and tidy numbers for a licensed tax adviser. |

### Prop firms (PROP)

Tracks firm rules, fees and payouts. Stage 4.

| Agent | What you get |
|---|---|
| [PROP-01 Firm-Specific Rule & Trailing-DD Guard](desk-prop-01-firm-specific-rule-trailing-dd-guard/SKILL.md) | Tracks your prop firm's exact loss rules live and warns you early. |
| [PROP-02 Evaluation ROI & Expected-Value Modeler](desk-prop-02-evaluation-roi-expected-value-modeler/SKILL.md) | Adds up what you paid in fees against what you were paid out. |
| [PROP-03 Funded-Account Preservation Controller](desk-prop-03-funded-account-preservation-controller/SKILL.md) | Switches you to careful mode once you are funded. |
| [PROP-04 Multi-Account Trade Copier & Sync Guard](desk-prop-04-multi-account-trade-copier-sync-guard/SKILL.md) | Copies an approved trade across accounts and stops if one falls out of step. |
| [PROP-05 Payout Scheduling & Personal-Account Bridge](desk-prop-05-payout-scheduling-personal-account-bridge/SKILL.md) | Tells you when you can ask for a payout and how much cushion to leave. |
| [PROP-06 Prop-Firm Counterparty & Rule-Change Watcher](desk-prop-06-prop-firm-counterparty-rule-change-watcher/SKILL.md) | Watches for rule changes and late payouts at prop firms. |
| [PROP-07 Prop-to-Live Transition Architect](desk-prop-07-prop-to-live-transition-architect/SKILL.md) | Plans the step from prop accounts to your own money. |

---

[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain) · Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice
