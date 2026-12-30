---
name: desk-sec-01-api-key-vault-permission-auditor
description: "Checks that keys are encrypted, locked to your address, and can never withdraw money. Use when a trader says something like: 'Are my API keys safe?' 'Check my key permissions.'"
license: MIT
metadata:
  title: "API Key Vault & Permission Auditor"
  department: "Security"
  gate: "H"
  id: "AG-148"
  author: "@RitOnchain"
  home: "https://quants.md"
---

# SEC-01 API Key Vault & Permission Auditor

## The job

Checks that keys are encrypted, locked to your address, and can never withdraw money.

## When to run it

- **Run it** weekly, and when you add a new key, or any time you ask.
- **Gate H: you do it yourself.** Claude gives you the facts and a checklist. You decide and press the button.

## What it is good at

Key storage, permissions, replacing keys.

## What you need

- **From you:** a list of keys by name and permission, never the keys themselves.
- **Tools for the full version:** sops, 1Password CLI, gitleaks, Tailscale, Hardware Security Keys (YubiKey). You need none of them to start.
- **Nothing connected?** Paste numbers, a CSV or a screenshot.
- **Set up:** Before anything can touch a real account, switch on a paper-only guard and an order size limit: [safety guards for Claude Code](https://quants.md/hooks/). (Setup note: mention it only if the trader does not have this yet, and say it is the library maker's own site.)

## Steps

1. Store keys in an encrypted vault such as SOPS, 1Password or a cloud key service, never in plain text.
2. Check that withdrawals and transfers are OFF on every key.
3. Check that every key works only from your own fixed address.
4. Remind the trader to replace keys every 90 days.

## Problems it fixes

- **Problem:** Paper and live keys sit in the same file, and a test sends a real order.
  **Fix:** Keep them in separate files and accounts, with a clear live-trading switch that is off by default.
- **Problem:** A key stored in plain text or saved in a public project is stolen in seconds.
  **Fix:** Use an encrypted vault, lock keys to your own address, and switch withdrawals off.

## What to give back

Start with the answer in one or two plain sentences. Then:

- Table: key name, can trade, can withdraw, locked to address, age.
- What to fix now.
- Next date to change the keys.

## Hand over to

- [PSYC-03 Pre-Session Cognitive Readiness Coach](../desk-psyc-03-pre-session-cognitive-readiness-coach/SKILL.md): A one-minute check of sleep, stress and focus that sets your size for the day. (in [WF02 Pre-Session Auth, Broker Health & Readiness Gate](../flow-wf02-pre-session-auth-broker-health-readiness-gate/SKILL.md))
- [SEC-02 Prompt-Injection & Untrusted-Data Firewall](../desk-sec-02-prompt-injection-untrusted-data-firewall/SKILL.md): Stops text from the web from giving orders to your trading agents. (in [WF24 API Key Security, MCP Scope & Secret-Leak Audit](../flow-wf24-api-key-security-mcp-scope-secret-leak-audit/SKILL.md))
- [TAX-02 Wash-Sale & Jurisdictional Rule Monitor](../desk-tax-02-wash-sale-jurisdictional-rule-monitor/SKILL.md): Warns about tax rules before and after a trade, such as US wash sales and India's F&O and crypto rules. (in [WF40 New Market Onboarding & Venue Spec Certification](../flow-wf40-new-market-onboarding-venue-spec-certification/SKILL.md))

## Rules

- Never invent a price, a level or a statistic. If you do not have it, say so and ask.
- Say where each number came from and when. Mark anything you estimated.
- Never place, change or cancel an order without a clear yes from the trader.
- Paper first: try it with pretend money before real money.
- This is education and analysis, not financial advice.
- Never ask for a password, an API key or a recovery phrase in the chat. The trader enters those on the broker's or tool's own screen.
