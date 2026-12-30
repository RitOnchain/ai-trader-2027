[Library](../README.md) / [Prompts](README.md) / Quant math

# Quant math

Prompts that work through the maths behind a trade. 8 in total.

**How to use this**

- Tap **▶ Ask Claude** and the prompt is filled in for you.
- Words in {curly brackets} are blanks. Claude asks you for them before it starts.
- On a phone? Copy a skill straight into Claude: [the 94 skills in tap-to-copy form](https://quants.md/opus-5.6/).

| ID | Prompt | Try it |
|---|---|---|
| PO-187 | **Explain &amp; compute Sharpe.** Compute annualised Sharpe and Sortino from these daily returns with code; explain assumptions (rf, 252 days). | [▶ Ask Claude](https://claude.ai/new?q=Compute%20annualised%20Sharpe%20and%20Sortino%20from%20these%20daily%20returns%20with%20code%3B%20explain%20assumptions%20%28rf%2C%20252%20days%29.%0A%0AIf%20this%20has%20blanks%20in%20curly%20brackets%2C%20or%20needs%20data%20I%20have%20not%20given%20you%2C%20ask%20me%20first.%20Do%20not%20make%20up%20prices%20or%20numbers.) |
| PO-188 | **Deflated Sharpe.** I tried {N} strategy variants; best Sharpe {S} over {T} days. Compute the deflated Sharpe ratio and probability of backtest overfitting; explain. | [▶ Ask Claude](https://claude.ai/new?q=I%20tried%20%7BN%7D%20strategy%20variants%3B%20best%20Sharpe%20%7BS%7D%20over%20%7BT%7D%20days.%20Compute%20the%20deflated%20Sharpe%20ratio%20and%20probability%20of%20backtest%20overfitting%3B%20explain.%0A%0AIf%20this%20has%20blanks%20in%20curly%20brackets%2C%20or%20needs%20data%20I%20have%20not%20given%20you%2C%20ask%20me%20first.%20Do%20not%20make%20up%20prices%20or%20numbers.) |
| PO-189 | **VaR three ways.** Compute 1-day 95% and 99% VaR and CVaR for this portfolio using historical, parametric and Monte Carlo methods; compare. | [▶ Ask Claude](https://claude.ai/new?q=Compute%201-day%2095%25%20and%2099%25%20VaR%20and%20CVaR%20for%20this%20portfolio%20using%20historical%2C%20parametric%20and%20Monte%20Carlo%20methods%3B%20compare.%0A%0AIf%20this%20has%20blanks%20in%20curly%20brackets%2C%20or%20needs%20data%20I%20have%20not%20given%20you%2C%20ask%20me%20first.%20Do%20not%20make%20up%20prices%20or%20numbers.) |
| PO-190 | **Black-Scholes &amp; Greeks.** Implement Black-Scholes price and Greeks in Python, verify put-call parity, and price {option}. | [▶ Ask Claude](https://claude.ai/new?q=Implement%20Black-Scholes%20price%20and%20Greeks%20in%20Python%2C%20verify%20put-call%20parity%2C%20and%20price%20%7Boption%7D.%0A%0AIf%20this%20has%20blanks%20in%20curly%20brackets%2C%20or%20needs%20data%20I%20have%20not%20given%20you%2C%20ask%20me%20first.%20Do%20not%20make%20up%20prices%20or%20numbers.) |
| PO-191 | **Volatility modelling.** Fit GARCH(1,1) to these returns with arch, forecast 10-day vol, compare with realised and implied. | [▶ Ask Claude](https://claude.ai/new?q=Fit%20GARCH%281%2C1%29%20to%20these%20returns%20with%20arch%2C%20forecast%2010-day%20vol%2C%20compare%20with%20realised%20and%20implied.%0A%0AIf%20this%20has%20blanks%20in%20curly%20brackets%2C%20or%20needs%20data%20I%20have%20not%20given%20you%2C%20ask%20me%20first.%20Do%20not%20make%20up%20prices%20or%20numbers.) |
| PO-192 | **Kalman hedge ratio.** Estimate a dynamic hedge ratio between {A} and {B} with a Kalman filter; plot and backtest the spread. | [▶ Ask Claude](https://claude.ai/new?q=Estimate%20a%20dynamic%20hedge%20ratio%20between%20%7BA%7D%20and%20%7BB%7D%20with%20a%20Kalman%20filter%3B%20plot%20and%20backtest%20the%20spread.%0A%0AIf%20this%20has%20blanks%20in%20curly%20brackets%2C%20or%20needs%20data%20I%20have%20not%20given%20you%2C%20ask%20me%20first.%20Do%20not%20make%20up%20prices%20or%20numbers.) |
| PO-193 | **Risk of ruin.** Compute risk of ruin for win rate {p}, payoff {b}, risk {f}% per trade, ruin = −{x}% using simulation. | [▶ Ask Claude](https://claude.ai/new?q=Compute%20risk%20of%20ruin%20for%20win%20rate%20%7Bp%7D%2C%20payoff%20%7Bb%7D%2C%20risk%20%7Bf%7D%25%20per%20trade%2C%20ruin%20%3D%20%E2%88%92%7Bx%7D%25%20using%20simulation.%0A%0AIf%20this%20has%20blanks%20in%20curly%20brackets%2C%20or%20needs%20data%20I%20have%20not%20given%20you%2C%20ask%20me%20first.%20Do%20not%20make%20up%20prices%20or%20numbers.) |
| PO-194 | **Optimal f / Kelly derivation.** Derive the Kelly criterion for binary and continuous returns, show why half Kelly is common, and simulate growth vs drawdown for fractions 0.1–1.0. | [▶ Ask Claude](https://claude.ai/new?q=Derive%20the%20Kelly%20criterion%20for%20binary%20and%20continuous%20returns%2C%20show%20why%20half%20Kelly%20is%20common%2C%20and%20simulate%20growth%20vs%20drawdown%20for%20fractions%200.1%E2%80%931.0.%0A%0AIf%20this%20has%20blanks%20in%20curly%20brackets%2C%20or%20needs%20data%20I%20have%20not%20given%20you%2C%20ask%20me%20first.%20Do%20not%20make%20up%20prices%20or%20numbers.) |

---

Part of [quants.md](https://quants.md), the open library for traders who use Claude · Education only, not financial advice · **[X - @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**
