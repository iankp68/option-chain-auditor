# Option-Chain Consistency Audit

- Chain: `data\heldout_chain.csv`
- Records checked: 8

## Summary

Count by severity: hard=1, warning=1

Count by rule: crossed_quote=1, monotonicity=1

## Flag table

| row | rule | severity | evidence |
|---|---|---|---|
| row 4 | crossed_quote | warning | bid=9.9; ask=9.7 |
| row 9 | monotonicity | hard | underlying=SPY; expiry=2026-12-18; option_type=call; strike=120.0; mid=2.5; prev_strike=115.0; prev_mid=1.9 |

## Rows needing a human decision

- row 4: crossed_quote
- row 9: monotonicity

> A flagged midquote is not proof of a profitable trade once spreads and costs are counted.

> Refit output, when produced, is fitted midpoints for review and never a tradable quote.
