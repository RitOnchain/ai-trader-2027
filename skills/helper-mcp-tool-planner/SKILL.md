---
name: helper-mcp-tool-planner
description: "Plans which connected tools to call, and in what order, to answer a trading question with few calls. Use when a trader says something like: 'Which of my connected tools should you use for this?' 'Answer this with my live data.'"
license: MIT
metadata:
  title: "MCP Tool Planner"
  group: "Everyday helpers"
  id: "SK-130"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# MCP Tool Planner

Plans which connected tools to call, and in what order, to answer a trading question with few calls.

## When to use it

- "Which of my connected tools should you use for this?"
- "Answer this with my live data."

## What you need

- Question.
- Available tool list.

If something is missing, ask for that one thing. A screenshot, a CSV or pasted numbers are fine.

## Steps

1. Map question to required data.
2. Choose tools; batch requests.
3. Validate returned data freshness.
4. Answer with citations to tool outputs.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Plan + answer.

## Rules

- Never call order tools without approval.
- Use code for every sum, and connected tools or the trader's own files for every price. Never invent a price or a figure.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader. Paper first.
- This is education, not financial advice.

## Set up

Claude needs live prices for this. Add a connector marked read-only first: [data and broker connectors for Claude](https://quants.md/mcps/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)
