---
name: desk-sec-07-broker-mcp-ai-partition-scope-reviewer
description: "Lists exactly which tools and how much money your AI assistants can reach. Use when a trader says something like: 'What can Claude touch in my accounts?' 'Review my AI permissions.'"
license: MIT
metadata:
  title: "Broker MCP & AI-Partition Scope Reviewer"
  department: "Security"
  gate: "R"
  id: "AG-154"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SEC-07 Broker MCP & AI-Partition Scope Reviewer

## The job

Lists exactly which tools and how much money your AI assistants can reach.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

AI permissions, paper and live labels, cutting access.

## What you need

- **From you:** connected tools, and account types.
- **Tools for the full version:** sops, 1Password CLI, gitleaks, Tailscale, Hardware Security Keys (YubiKey). You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Each week, review every connected broker tool (IBKR, Alpaca, Robinhood).
2. Check that paper and live connections are clearly labelled.
3. Check the money cap on every AI account.
4. Once a quarter, practise cutting off all access.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: tool, read, draft or trade, paper or live, cap.
- Access to remove.
- How to cut all access in one step.

## Hand over to

- [CMD-02 Approval Gatekeeper](../desk-cmd-02-approval-gatekeeper/SKILL.md): Sorts every proposed action into A, R or H, and holds back anything that needs your yes.
- [SEC-01 API Key Vault & Permission Auditor](../desk-sec-01-api-key-vault-permission-auditor/SKILL.md): Checks that keys are encrypted, locked to your address, and can never withdraw money.

It is the last step in [WF24 API Key Security, MCP Scope & Secret-Leak Audit](../flow-wf24-api-key-security-mcp-scope-secret-leak-audit/SKILL.md).

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
