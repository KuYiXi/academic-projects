# Micron Technology (MU) — Protective Put Strategy

**Context:** Individual derivatives coursework, 2026.

## Objective

Assess how a long put option can reduce downside exposure on a three-month equity position while retaining potential upside in a recovery scenario.

## Methodology

The case study considered a hypothetical long position in Micron Technology and a near-the-money put option. The option contract size meant that 100 of 131 shares could be protected, giving approximately 76.3% hedge coverage. The analysis compared upside, base and downside scenarios at option expiry and examined the impact of the option premium and estimated transaction costs.

The risk-management challenge was not simply whether to purchase protection, but how much protection remained affordable within a fixed portfolio budget.

## Reproducible payoff illustration

The table uses entirely **illustrative** prices and does not reproduce the coursework's market quotes. Assume 100 shares purchased at $100, a put strike of $100, and a premium of $8 per protected share. Ignore transaction costs for this illustration.

| Terminal share price | Unhedged P&L | Fully hedged P&L |
|---:|---:|---:|
| $60 | -$4,000 | -$800 |
| $100 | $0 | -$800 |
| $140 | +$4,000 | +$3,200 |

At expiry, the payoff on each protected share is `max(strike − terminal price, 0)`. The premium is paid upfront and reduces the final net return. A partial hedge leaves uncovered shares exposed to additional downside.

## Interpretation

A protective put can cap losses on covered shares at expiry, but does not guarantee that an entire portfolio is protected. The premium can create a return drag when the underlying rises, while uncovered shares and a mismatch between the investment horizon and option expiry create residual risk.

## Skills

Derivative selection, option-payoff modelling, Excel scenario analysis, hedge coverage, transaction-cost awareness and interpretation of risk.

**Data provenance:** The original academic exercise used historical stock and option pricing from Investing.com and Moomoo. Those vendor data and the assessment submission are not redistributed here. All positions and results are hypothetical.
