---
name: dex-token-rug-forensic-auditor
description: "Runs a 15-point smart-contract, liquidity-lock, holder-concentration, and deployer-history forensic scan on EVM and Solana DEX tokens before capital deployment. Use when a trader asks: Is this token a rug?"
license: MIT
effort: high
metadata:
  title: "Is this token a rug?"
  category: "Crypto"
  markets: "Crypto"
  computer-use: "no"
  author: "@RitOnchain"
  home: "https://quants.md/opus-5.6"
---

# DEX Token Safety & Rug-Pull Forensic Auditor

**Is this token a rug?** 15 safety checks and a clear pass, caution or reject.

## How to answer

1. Do all the maths yourself. Never ask the trader to work anything out.
2. Start with the answer in one to three plain sentences: what it says, what to do about it, and the price or event that would prove it wrong. Explain any trading term the first time. Then show the tables below.
3. If something is missing, ask for one thing only: a token address. If you can't reach a data source, ask for a screenshot, a CSV or pasted numbers.
4. Never invent a price, level or statistic. Say where each number came from and when. Mark anything you estimated.
5. This is analysis, not financial advice. Never place, change or cancel an order. Suggest paper trading first.

## When to use

- "Run a full rug-pull and honeypot audit on this Solana/Base token contract."
- "Check LP lock status, mint/freeze authority, and top-10 holder clustering on this DEX pair."
- "Audit the deployer wallet's past token launches for serial rug patterns."
- "Is this token safe to trade or a hidden tax/blacklist honeypot?"

## What you need

- Token contract address (EVM or Solana) and chain name.
- **Free data:** GoPlus Security Free API, RugCheck.xyz Free API, DexScreener Public API, Etherscan/Solscan Public API

## Steps

1. Query GoPlus Security API (EVM/Solana) or RugCheck API (Solana) plus DexScreener pair data for contract permissions and pool stats.
2. Audit Hard Kill-Switches: Honeypot simulation pass, Buy/Sell Tax <= 5%, Mint Authority revoked (Solana) / No hidden mint function (EVM), Freeze/Blacklist Authority disabled, Proxy/Upgradeable contract check, and Ownership renounced.
3. Audit Liquidity Quality: Total USD Liquidity, Liquidity-to-FDV Ratio (flag < 3% as fragile/manipulable), LP Burned/Locked % and unlock date, and 24h Volume-to-Liquidity ratio.
4. Audit Holder Concentration & Sybil Clusters: Top-10 non-exchange/non-LP holder % (flag > 25% as severe dump risk) and check whether top holders were funded by the same source wallet within minutes of launch (bundled insider snipers).
5. Audit Deployer Wallet History: check prior contracts deployed by the same creator address for abandoned or rugged launches.
6. Compute a 0-100 Safety Score and strict Traffic-Light Verdict: PASS (>= 80), CAUTION / SMALL SIZE ONLY (55-79), or HARD REJECT / DO NOT TRADE (< 55 or any kill-switch triggered).

## What to give back

- | Audit Check | Observed Value | Threshold | Status (PASS/WARN/FAIL) |
- Safety Score (0-100), Traffic-Light Verdict, and Top-10 Holder / Insider Bundle Summary.
- Max Recommended Position Size (as % of pool liquidity, capped at <= 1% of LP depth).

## Rules

- Any single Hard Kill-Switch failure (active honeypot, unrenounced mint/freeze on memecoin, > 15% sell tax, unlocked LP owned by EOA) forces an automatic HARD REJECT regardless of score.
- Even a 100/100 contract audit cannot prevent social-engineering dumps by bundled insider wallets; always cap size to <= 1% of active LP.
- Never execute swaps directly without checking exact contract address checksum against impostor tickers.

## Example

```text
Run dex-token-rug-forensic-auditor on contract address [ADDRESS] on Base using GoPlus Security and DexScreener public APIs. Complete the 15-point safety table, check LP lock & top-10 concentration, and give a PASS/CAUTION/REJECT verdict.
```
