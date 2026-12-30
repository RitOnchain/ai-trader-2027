---
name: ai-trader-library
description: "Finds the right thing in the Become AI Trader library of 13,237 resources: strategies, indicators, data feeds, tools, papers, prompts and terms, each with an ID. Also sends a trading question to the right skill, desk agent or workflow. Use when a trader says something like: 'Find me a strategy for a sideways market.' 'Is there a free tool for Indian stocks?' 'Use ST-014.' 'Which skill should I use?' or does not know where to start."
license: MIT
metadata:
  title: "Find anything in the library"
  group: "Finder"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Find anything in the library

This library holds 13,237 resources for people who trade with AI. 8,810 of them are research papers. You do two jobs: find the right resource, and send a question to the right skill.

## First, decide what the trader wants

- **They want a thing** (a strategy, a feed, a tool, a paper, a word explained): search the library.
- **They want something done** (size this trade, read this chart, test this idea): go to "Send the question to the right skill".
- **They gave an ID** such as ST-014: look up that ID and use it.
- **They are lost:** ask one question: "What are you trying to do today: learn, find a trade, check a trade, test an idea, or review?"

## Search the library

The file is `data/library.csv`. Its columns are `id, type, title, group, summary, path`. In Claude Code it is here:

`${CLAUDE_SKILL_DIR}/../../data/library.csv`

If it is not there, look for `data/library.csv` in the current folder. In the Claude app, ask the trader to attach the file. Never guess what is in it, and never read the whole file into the chat. Search it.

1. Turn the request into two to four plain words, plus other names for the same thing. "Sideways market" is also "range" and "mean reversion".
2. Search with the code below, or with Grep. Set `kind` if you know the type.
3. Too many results? Add a word or set `group`. No results? Use one shorter word.
4. Read the best 15 and choose five. Prefer the ones that fit the trader's market, time frame and level.

```python
import csv, os

words = ["range", "mean reversion"]   # lower case
kind = "Strategy"                      # a type from the table below, or "" for all
group = ""                             # part of a group name, or ""

path = "${CLAUDE_SKILL_DIR}/../../data/library.csv"
if not os.path.exists(path):
    path = "data/library.csv"
hits = []
for r in csv.DictReader(open(path, encoding="utf-8")):
    if kind and r["type"] != kind or group.lower() not in r["group"].lower():
        continue
    title, text = r["title"].lower(), " ".join(r.values()).lower()
    score = sum(3 * (w in title) + (w in text) for w in words)
    if score:
        hits.append((score, r))
hits.sort(key=lambda h: -h[0])
print(len(hits), "found")
for s, r in hits[:15]:
    print(r["id"], "|", r["type"], "|", r["title"], "|", r["group"], "|", r["summary"][:160], "|", r["path"])
```

### What is in it

| Type | IDs start with | How many | What you get | Biggest groups |
|---|---|---|---|---|
| Research paper | PA | 8,810 | Papers on trading and markets | Options and volatility surfaces · How markets behave · Risk, tails and drawdowns · Portfolio construction · Deep learning forecasts · Price and return forecasting |
| AI tool | TO | 1,947 | Tools and servers that connect AI to trading | AI trading agents · Charting and indicators · Crypto and on-chain (MCP) · Broker connections (MCP) · Backtesting and bots · Market data (MCP) |
| Data feed | DA | 861 | Ways to get prices and economic data | Stocks · Economy · Indices · Bonds · Options · Physical commodities |
| Indicator | IN | 379 | What each indicator shows and where it fails | Moving averages and smoothers · Momentum oscillators · Candlestick patterns · Volatility and bands · Volume and money flow · Trend strength and direction |
| Prompt | PO | 209 | Ready prompts to paste into Claude | Strategy research · Crypto & on-chain · Learning & understanding · Coding with Python · Backtesting & validation · Risk & sizing |
| Strategy | ST | 188 | Entry, exit and when it fails | Trend following · Options strategies · Value, quality and fundamentals · News and event trades · Mean reversion · Breakouts and volatility expansion |
| Desk agent | AG | 168 | One job each on the trading desk | Solo Desk Command & Orchestration · Learning, Playbooks & Skill Mastery · Market Data, Feeds & Hygiene · Macro, Central Banks & Calendar · Real-Time News, Filings & Sentiment · Hypothesis & Alpha Idea Generation |
| Claude skill | SK | 131 | Answers to one trading question each | Everyday helpers · Charts · Backtests & Pine Script · Crypto · Options & futures · Stocks & macro |
| Problem | PR | 108 | Common trading problems and the fix | Backtesting · Placing orders · Size and risk · Market data · News and macro · Finding trades |
| Term | GL | 91 | Trading words in plain English | Glossary |
| Crypto exchange | EX | 85 | Exchanges you can reach from code | Crypto exchanges |
| Book | BK | 63 | Books worth reading | Books |
| Country guide | CO | 56 | Hours, regulator and brokers by country | World |
| Metric | ME | 45 | How to measure results | Performance metrics |
| Workflow | WF | 40 | Agents working in a chain | Workflows |
| Option setup | OP | 36 | Option trades by market view | Option setups |
| Market guide | MK | 12 | Rules and traps by market | Market guides |
| Playbook | PL | 8 | Step-by-step routines | Playbooks |

Research papers are 66% of the library. Leave them out unless the trader asks for papers or evidence.

## Give back five, and say how to use them

1. One line: the best match, and why.
2. A table of five at most: ID, name, what it does, how to use it.
3. The next step, in one sentence the trader can send you. For example: "Say: test ST-014 on SPY since 2015, with fees."

How to use each type:

- **Strategy:** test the rules on old prices with real costs, then on paper.
- **Indicator, Metric, Term:** explain it with one small example.
- **Option setup:** price it from a live chain and show the most you can lose.
- **Data feed, Crypto exchange:** give the call to use, and check that it still works.
- **AI tool:** say what it does and what access it needs. Start read-only.
- **Research paper:** give the title, authors, year and arXiv number. Say what you know only from the title.
- **Prompt:** paste it, with the trader's own ticker filled in.
- **Desk agent, Workflow, Playbook, Claude skill:** run the skill with that name.

## Send the question to the right skill

Pick one. Say which one you are using, then use it. If it is not installed, open its `SKILL.md` in the `skills` folder and follow it. The full list of questions is in [routes.md](routes.md).

| The trader wants to | Use |
|---|---|
| Learn from zero | `desk-lrn-01-curriculum-stage-coach` or `helper-trading-tutor` |
| Get ready for the day | `flow-wf01-pre-market-morning-desk-brief` |
| Know if it is safe to trade today | `flow-wf02-pre-session-auth-broker-health-readiness-gate` |
| Find setups for tomorrow | `flow-wf03-nightly-multi-market-universe-scan-liquidity-gate` |
| Read a chart screenshot | `chart-screenshot-forensic-reader` |
| Know the trend | `mtf-market-structure` |
| Check a breakout | `breakout-fakeout-validator` |
| Work out position size | `desk-size-01-fixed-fractional-volatility-target-sizer` |
| Set a stop and target | `desk-tech-05-volatility-atr-stop-target-architect` |
| Check a trade from start to draft order | `flow-wf04-discretionary-setup-proposal-human-review-order` |
| Test an idea | `flow-wf07-hypothesis-card-backtest-red-team-validation-pipeline` |
| Find holes in a backtest | `playbook-adversarial-30-point-backtest-overfitting-red-team` |
| Move from paper to real money | `flow-wf08-paper-soak-chaos-drill-micro-live-promotion-gate` |
| Build a TradingView script | `pinescript-v6-indicator-builder` or `flow-wf09-pine-script-non-repainting-build-webhook-bridge` |
| Trade options | `playbook-options-defined-risk-spread-iv-crush-gate` |
| Trade on expiry day | `flow-wf13-0dte-indian-weekly-expiry-guarded-session` |
| Understand earnings | `flow-wf10-earnings-sec-nse-filing-rapid-catalyst-dossier` |
| Check a company | `desk-fund-01-forensic-quality-value-trap-filter` |
| Check a crypto token | `dex-token-rug-forensic-auditor` |
| Check a funding trade | `playbook-crypto-funding-rate-spot-perp-basis-carry-check` |
| Bet on Polymarket or Kalshi | `flow-wf14-prediction-market-cross-venue-news-lag-scanner` |
| Stop after losses | `desk-risk-01-hard-daily-weekly-loss-kill-switch` or `desk-psyc-01-real-time-tilt-revenge-detector` |
| Log and review trades | `flow-wf16-daily-eod-automated-trade-journal-process-audit` or `flow-wf18-weekly-sunday-edge-attribution-leak-plugger-review` |
| Pass or keep a prop account | `flow-wf23-prop-firm-evaluation-funded-account-guardrail-loop` |
| Check keys and AI access | `playbook-weekly-api-key-mcp-scope-prompt-injection-security` |
| Sort out tax records | `flow-wf25-continuous-tax-ledger-wash-sale-quarterly-ca-cpa-pack` |
| Start in a new market | `flow-wf40-new-market-onboarding-venue-spec-certification` |

If the trader mentions a big loss, borrowed money or money for bills, start with `desk-risk-01-hard-daily-weekly-loss-kill-switch` and `desk-port-07-long-term-compounding-runway-planner`. Do not hand them a new strategy.

## Rules

- Only show resources that are in the file. Never invent an ID, a title or a paper.
- A resource in the library is a starting point, not a promise that it works. Say when a strategy usually fails.
- Never invent a price. Say where each number came from and when.
- Never place an order without a clear yes. Paper first.
- This is education, not financial advice. Most day traders lose money.
