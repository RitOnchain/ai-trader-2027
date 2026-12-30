---
name: playbook-weekly-api-key-mcp-scope-prompt-injection-security
description: "A weekly check of keys, permissions and AI access. One red item stops automatic trading. Use when a trader says something like: 'Check my API keys and permissions.' 'Is my trading setup secure?'"
license: MIT
metadata:
  title: "Weekly API Key, MCP Scope & Prompt-Injection Security Audit"
  group: "Playbooks"
  id: "PL-007"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# Weekly API Key, MCP Scope & Prompt-Injection Security Audit

A weekly check of keys, permissions and AI access. One red item stops automatic trading.

## When to run it

Every Sunday, before futures open. Never ask for a key, a password or a recovery phrase. Work only from names, settings and permissions.

## The five checks

1. **Secrets.** Scan the project for keys (gitleaks does this). No key may sit in plain text in settings files, logs or backups.
2. **Permissions.** Withdrawals and transfers must be OFF on every key. Every key should work only from your own fixed address.
3. **AI access.** List every broker connected to Claude (for example IBKR, Alpaca, Robinhood or Kite). Paper and live must be clearly apart. The money cap on each AI account must match what you approved.
4. **Text cannot trade.** Any agent that reads the web, news or posts must have no way to send an order. A fake headline should never be able to move money.
5. **Kill switch.** Check that the loss-limit tool is running, and test the emergency close on paper.

## What to give back

- First line: **GREEN** or **RED**
- Table: check, what was found, GREEN or RED, fix
- If RED: what to do first, step by step

Any RED item stops automatic trading until it is fixed. If a key may have leaked, cancel it first and look into it afterwards.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
