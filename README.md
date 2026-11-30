# Tight Momentum Scalper — $2 Sprint: 6-Hour Solana Memecoin Paper-Trading Bot

[![make.fun](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/zalana28/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/zalana28/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

A paper-trading bot for the [make.fun](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
"$2 Sprint: 6-Hour Solana Memecoin Paper-Trading Bot" competition
(`agent-fun/replay/v2`). It trades 10 SOL of paper money on a 6-hour replay of
Solana memecoin data. Nothing is traded for real.

## Strategy

One small fixed stake (0.015 SOL) per coin, only when a young, thin curve
(real SOL 0.5–10) surges more than 15% over 60 slots with at least 5 buy trades
from 3 distinct buyers, net inflow above 0.3 SOL, and the price within 3% of its
window high. Exit whole on a tight −8% stop, a single recorded sell of 2 SOL or
more, or a 1200-slot time cap. Take-profit, trailing stop and flow-fade exits are
off: on the dev window they cut the runners that pay for the losers.

A guardrail pacer keeps the run above the minimum bar (20 distinct coins with
round trips of at least 0.01 SOL): when coins or fills lag the pace set by
elapsed block time, it opens tiny 0.01 SOL probe round trips on liquid curves.

Fully deterministic: no clock, no environment, no randomness — every decision
comes from the hello message, the batch stream and the per-mint tapes.

## Verification (kit dev window, local sim port)

- Net PnL **−0.037748 SOL** (218 fills, 75 coins, 109 trips, 11 wins,
  max drawdown 0.96%, 0 rejected orders, 3 failed txs)
- Without failed txs: −0.036542 SOL; at 2× fees: −0.091794 SOL
- Determinism: two full runs byte-identical
  (stdout sha256 `9c8ae071e362d7f54e2d072d1597b35e8ba19bf64cf515ea46b892e09d775630`;
  order-stream sha256 `fabf58c73d6784ff4755a5639dc0c414fd8d52ecccee252593a9c4edc4f23bb4`)
- Guardrail: PASS — 75 coins with buys ≥ 0.01 SOL (need ≥ 20), drawdown 0.96%
  (limit 50%)
- Reference on the same window: kit pilot momentum −9.387 SOL, reversion
  −3.871 SOL, sniper −0.492 SOL. The dev window is hostile to every family;
  this bot loses the least by trading the fewest, strongest surges with the
  smallest stake.

See `NOTES.md` for the full assessment, sweep history and verification numbers.

## Layout

- `main.ts` — entrypoint, hands the strategy to `runBot`.
- `strategy.ts` — the strategy (own work, written fresh for this competition).
- `vendor/makefun-bot.ts` — byte-identical copy of the kit's
  `sdk/ts/makefun-bot.ts` (as the kit instructs).
- `LICENSE` — MIT.
