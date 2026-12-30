---
name: desk-sec-03-git-codebase-secret-scanner
description: "Scans your code for keys and passwords before they get out. Use when a trader says something like: 'Did I leak a key in my code?' 'Scan my project for passwords.'"
license: MIT
metadata:
  title: "Git & Codebase Secret Scanner"
  department: "Security"
  gate: "A"
  id: "AG-150"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SEC-03 Git & Codebase Secret Scanner

## The job

Scans your code for keys and passwords before they get out.

## When to run it

- **Run it** on every code change, or any time you ask.
- **Gate A: runs on its own.** It only reads, checks and reports, so Claude does not need to ask first.

## What it is good at

Scanning code, blocking leaks, quick response.

## What you need

- **From you:** the project folder.
- **Tools for the full version:** sops, 1Password CLI, gitleaks, Tailscale, Hardware Security Keys (YubiKey). You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Scan for keys before code is saved to version control (gitleaks or trufflehog).
2. Check that .env files, wallet files and databases are excluded from version control.
3. Raise an urgent alert if a key shows up in the logs.
4. Keep a written plan for cancelling a key at every venue.

## What to give back

Start with the answer in one or two plain sentences. Then:

- CLEAN or LEAK, with file and line, never the key itself.
- What to cancel right now.
- Files to keep out of version control.

## Hand over to

- [SEC-04 VPS & Network Hardening Auditor](../desk-sec-04-vps-network-hardening-auditor/SKILL.md): Checks the server your bot runs on for open doors. (in [WF24 API Key Security, MCP Scope & Secret-Leak Audit](../flow-wf24-api-key-security-mcp-scope-secret-leak-audit/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
