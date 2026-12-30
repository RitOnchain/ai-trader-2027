---
name: flow-wf24-api-key-security-mcp-scope-secret-leak-audit
description: "Checks keys, server, logins and AI permissions once a week. Use when a trader says something like: 'Check my keys and permissions.'"
license: MIT
metadata:
  title: "API Key Security, MCP Scope & Secret-Leak Audit"
  group: "Workflows"
  gate: "R"
  id: "WF-024"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# WF24 API Key Security, MCP Scope & Secret-Leak Audit

## What it does

Checks keys, server, logins and AI permissions once a week.

**In detail:** Checks that keys cannot withdraw, that they work only from your address, that no key has leaked, that the server is private, and that AI accounts have the right money cap.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

**Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

Work through the agents in order and pass each result to the next one. If an agent's skill is not installed, do its job from the line below. If a check fails, stop and say so.

1. **[SEC-01 API Key Vault & Permission Auditor](../desk-sec-01-api-key-vault-permission-auditor/SKILL.md).** Checks that keys are encrypted, locked to your address, and can never withdraw money. *The trader does this step.*
2. **[SEC-02 Prompt-Injection & Untrusted-Data Firewall](../desk-sec-02-prompt-injection-untrusted-data-firewall/SKILL.md).** Stops text from the web from giving orders to your trading agents.
3. **[SEC-03 Git & Codebase Secret Scanner](../desk-sec-03-git-codebase-secret-scanner/SKILL.md).** Scans your code for keys and passwords before they get out.
4. **[SEC-04 VPS & Network Hardening Auditor](../desk-sec-04-vps-network-hardening-auditor/SKILL.md).** Checks the server your bot runs on for open doors. *Stop here for a clear yes.*
5. **[SEC-06 Account 2FA & Phishing Defense Monitor](../desk-sec-06-account-2fa-phishing-defense-monitor/SKILL.md).** Checks two-step login on every account, so a stolen phone number is not enough to get in. *The trader does this step.*
6. **[SEC-07 Broker MCP & AI-Partition Scope Reviewer](../desk-sec-07-broker-mcp-ai-partition-scope-reviewer/SKILL.md).** Lists exactly which tools and how much money your AI assistants can reach. *Stop here for a clear yes.*

## If something goes wrong

If a key has leaked or has a permission it should not have, cancel it at once.

## What to give back

- GREEN or RED report, with what to fix first.
- Which steps passed, which failed, and which were skipped.
- The one thing to do next.

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
