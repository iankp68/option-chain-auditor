# Option-Chain Consistency Auditor

An offline tool that flags no-arbitrage inconsistencies in a single-expiry option
chain. Python performs all arithmetic; an agent interprets and explains; a human
approves any repair.

## Requirements
- Python 3.12
- Standard library only for the checker
- pytest for the test suite

## Inputs
A CSV with columns: underlying, expiry, option_type, strike, bid, ask, quote_time,
underlying_price, rate. Missing values are reported as UNKNOWN and never inferred.
Example inputs: data/clean_chain.csv, data/broken_chain.csv, data/heldout_chain.csv

## How to run
Windows (PowerShell):
    .\.venv\Scripts\python -m checks.auditor data\clean_chain.csv
macOS or Linux:
    python -m checks.auditor data/clean_chain.csv

## What you should see
- data/clean_chain.csv: 3 records checked, zero flags.
- data/broken_chain.csv: 3 records checked, hard=1, rule convexity, row 3
  (mid 10.0 against a chord of 8.0).
- data/heldout_chain.csv: 8 records checked, hard=1 monotonicity (row 9) and
  warning=1 crossed_quote (row 4).

## Outputs
reports/flags.json and reports/flags.md (flag table, counts, rows needing a human
decision). The report always states that a flagged midquote is not proof of a
profitable trade once spreads and costs are counted, and that refit output is
fitted midpoints for review, never a tradable quote.

## Tests
    python -m pytest tests/ -q      # expect: 29 passed

## Limitations
Single expiry, calls validated only, no exercise style in the input contract,
synthetic data only, and the refit is approval-gated and never called automatically.

## Attribution and license
MIT license, see LICENSE. Developed for IEDA 4000H, HKUST, 2026 Fall; the rule set
follows the course lecture materials. Substantial AI assistance was used: a
WorkSwarm/JiuwenSwarm agent on the openJiuwen platform supported scaffolding, code
review, test generation, packaging and report drafting.

## Reusable skill
https://github.com/iankp68/option-chain-auditor-skill
