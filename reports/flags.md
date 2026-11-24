# Option-Chain Consistency Audit

- Chain: `data\broken_chain.csv`
- Records checked: 3

## Summary

Count by severity: hard=1

Count by rule: convexity=1

## Flag table

| row | rule | severity | evidence |
|---|---|---|---|
| row 3 | convexity | hard | underlying=SPY; expiry=2026-12-18; option_type=call; strike=100.0; mid=10.0; left_strike=90.0; left_mid=12.0; right_strike=110.0; right_mid=4.0; chord=8.0 |

## Rows needing a human decision

- row 3: convexity

> A flagged midquote is not proof of a profitable trade once spreads and costs are counted.

> Refit output, when produced, is fitted midpoints for review and never a tradable quote.
