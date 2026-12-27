# Solana 1H Bar Paper Sprint (Dec 27)

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/Kroco365/solana-1h-bar-paper-sprint-dec27/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-4f6b32c7/Kroco365/solana-1h-bar-paper-sprint-dec27/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-4f6b32c7)

A deterministic paper-trading bot for make.fun's `solana-bars-1h` template:
hourly bars for FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF, long only,
orders decided on one bar filling at the next bar's open.

The strategy is written from scratch for this edition. It reads no clock, no
network and no randomness: the same bars always produce the same orders, byte
for byte, across the grader's two runs.

Entry point: `main.ts` (Node 22), speaking `agent-fun/bars-replay/v1` through
the vendored shim in `vendor/makefun-bars.ts`. Paper money only; no real
funds are traded.
