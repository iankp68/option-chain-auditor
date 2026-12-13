# Option-Chain Consistency Auditor

A small offline tool that flags no-arbitrage inconsistencies in a single-expiry
option chain. Interpretation is done by an agent; all arithmetic is done in Python;
and a human approves any repair.

Status: implemented and tested. Six deterministic checks, 29 passing tests
(24 checker tests plus 5 for the approval-gated refit). A clean chain returns zero
flags; the known-bad chain returns exactly one convexity flag.

Reusable skill: https://github.com/iankp68/option-chain-auditor-skill
