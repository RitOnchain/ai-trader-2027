---
name: desk-sec-04-vps-network-hardening-auditor
description: "Checks the server your bot runs on for open doors. Use when a trader says something like: 'Is my trading server locked down?' 'Harden my server.'"
license: MIT
metadata:
  title: "VPS & Network Hardening Auditor"
  department: "Security"
  gate: "R"
  id: "AG-151"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SEC-04 VPS & Network Hardening Auditor

## The job

Checks the server your bot runs on for open doors.

## When to run it

- **Run it** weekly, or any time you ask.
- **Gate R: waits for your yes.** Claude prepares everything, shows you, then stops until you approve.

## What it is good at

Server logins, firewalls, updates.

## What you need

- **From you:** server settings, or access to check them.
- **Tools for the full version:** sops, 1Password CLI, gitleaks, Tailscale, Hardware Security Keys (YubiKey). You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Turn off password logins and direct root logins.
2. Make dashboards and databases reachable only through a private network such as Tailscale.
3. Check that the firewall allows only what is needed.
4. Install security updates at the weekend.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: check, now, should be.
- Fix list, most serious first.
- Commands, shown for your yes.

## Hand over to

- [SEC-06 Account 2FA & Phishing Defense Monitor](../desk-sec-06-account-2fa-phishing-defense-monitor/SKILL.md): Checks two-step login on every account, so a stolen phone number is not enough to get in. (in [WF24 API Key Security, MCP Scope & Secret-Leak Audit](../flow-wf24-api-key-security-mcp-scope-secret-leak-audit/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
