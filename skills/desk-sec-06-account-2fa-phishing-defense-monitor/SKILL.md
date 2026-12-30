---
name: desk-sec-06-account-2fa-phishing-defense-monitor
description: "Checks two-step login on every account, so a stolen phone number is not enough to get in. Use when a trader says something like: 'Is my broker login safe?' 'Check my two-step logins.'"
license: MIT
metadata:
  title: "Account 2FA & Phishing Defense Monitor"
  department: "Security"
  gate: "H"
  id: "AG-153"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SEC-06 Account 2FA & Phishing Defense Monitor

## The job

Checks two-step login on every account, so a stolen phone number is not enough to get in.

## When to run it

- **Run it** monthly, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Two-step login, phishing, recovery codes.

## What you need

- **From you:** a list of brokers, exchanges and email accounts.
- **Tools for the full version:** sops, 1Password CLI, gitleaks, Tailscale, Hardware Security Keys (YubiKey). You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Check that every broker and exchange uses an app or a hardware key, never text messages.
2. Check that the email account behind them has a hardware key too.
3. Alert on a login from an unknown place or a new API key.
4. Keep a checklist for recovery codes stored offline.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: account, login type, safe or weak.
- Fix first: email, and codes sent by text message.
- Recovery codes: stored or not.

## Hand over to

- [SEC-07 Broker MCP & AI-Partition Scope Reviewer](../desk-sec-07-broker-mcp-ai-partition-scope-reviewer/SKILL.md): Lists exactly which tools and how much money your AI assistants can reach. (in [WF24 API Key Security, MCP Scope & Secret-Leak Audit](../flow-wf24-api-key-security-mcp-scope-secret-leak-audit/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
