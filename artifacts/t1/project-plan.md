# Project Plan: Option-Chain Consistency Auditor

## Goal
For an options reviewer, build a small offline tool that takes one single-expiry
option chain and reports which quotes break no-arbitrage consistency rules, and
which rows need a human decision instead of an automatic answer.

## Inputs
A CSV with columns: underlying, expiry, option_type, strike, bid, ask, quote_time,
underlying_price, rate.

## Method
Pure-Python deterministic checks on one expiry at a time:
1. Intrinsic lower bound on each quote.
2. Upper bound on each quote.
3. Calls must decrease as strike rises.
4. The drop between adjacent strikes must not exceed the strike spacing.
5. Midpoint convexity across three consecutive strikes.
6. Quote health: crossed bid/ask, stale quote_time, missing fields.
An optional constrained least-squares refit runs only after human approval.
The agent interprets and explains; Python does all arithmetic.

## Outputs
A flag table (rule, severity, evidence fields used) plus a plain-language summary
and a list of records requiring human review.

## Boundaries
No live market data, no brokerage, no trading, no paid services, no keys in the
repo. Files in data/ are never modified. Missing values are reported as unknown,
never inferred. A flagged midquote is not treated as a profitable trade.

## Checks
- A clean chain must return exactly zero flags.
- Calls priced 12 / 10 / 4 at strikes 90 / 100 / 110 must be flagged for a
  convexity failure; the refit must return 12.6667 / 8.6667 / 4.6667.
- The payoff layer is verified against q = (R - d) / (u - d) with backward
  induction, and against replication by solving for Delta and B.
