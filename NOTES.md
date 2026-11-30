# NOTES — u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7

## Assessment (30 Nov 2026, ~22:00 WIB)
- Verdict: **BUILDABLE**. Kit dir name matches the competition id.
- Harness: pumpfun-replay/v2, entry `main.ts` on Node 22 (grader: Node 22.23.4).
  Paper trading only: 10 SOL paper capital, no real SOL, no real funds move.
- No paid external account, no entry fee, no Claude Code / Codex restriction.
- Dev dataset IS provided (3 parts, 128,058 events, 24 h window 2026-11-02→03,
  1-in-16 mint sample) and runs locally via the kit's own sim port.
- Guardrails: ≥20 distinct mints with round trips ≥0.01 SOL each, max drawdown 50%,
  max 5 open positions, max order 100 bps of real reserve, 2-slot latency,
  fees ~95+30 bps curve + 5,000 + 100,000 lamports tx fee per order, 2% failed-tx rate.
- Determinism: run twice, action logs must match byte for byte — no clock, no
  environment, no Math.random; only the hello seed may seed randomness (this bot
  uses no randomness at all).
- Kit: bundle sha 7ceda15e…, harness@f8a952cf… node v26.13.1, scorer@7ca463b8….

## Execution-risk flag (recorded per brief)
- The `makefun init` exec result (30 Nov ~22:01 WIB) was flagged by a system
  execution-risk check. The init itself had already succeeded before the flag
  (anchor `d5eea6a8674438df53e292e11945c8f15119527a`, drand round 34415833,
  LICENSE committed). Per the brief's safety rule: that step was stopped, not
  retried through any other tool or agent, and no git command was run in the
  entry repo afterwards; the flagged files (LICENSE, .makefun/freshness.json,
  .git) were not opened, copied, or processed. All other steps (fresh bot
  files written by hand, verification against the unflagged kit sim) continued.
- No other flag hits in this session.

## Strategy — "tight momentum scalper" (fresh, written this session)
- Per-mint tape of recorded trades (slots, side, SOL, buyer, price = vq/vt).
- Entry (one stake per mint, no pyramid): young thin curve (real SOL 0.5–10);
  age ≥200 slots; price up ≥15% over the last 60 slots and within 3% of the
  window high; ≥5 buy trades from ≥3 distinct buyers; net inflow ≥0.3 SOL;
  cooldown 300 slots after an exit; max 2 entries per mint.
- Stake: fixed 0.015 SOL per position (fee-aware: round trip costs ~2.5% curve
  fees + 0.00021 SOL tx fees, so the bot trades only the strongest surges —
  109 trips on the 24 h dev window).
- Exits (whole position): stop-loss −8% vs cost; big-sell exit on any single
  recorded sell ≥2 SOL; max hold 1200 slots. Take-profit, trailing stop and
  flow-fade exits are OFF — sweeps showed they cut the runners that pay for
  the losers on this window.
- Guardrail pacing: if distinct coins or fills lag the pace (scaled by elapsed
  block time), tiny 0.01 SOL probe round trips on liquid curves until back on pace.
- The hello message starts the run, each batch yields at most 16 orders, and
  every order is decided from the batch's slot and the tapes — fully deterministic.

## Verification (local sim port of the kit engine, dev window)
- Reference: kit pilot momentum baseline on the same dev window:
  net −9.387258 SOL, 410 fills, 48 coins, 80 trips, 5 wins, dd 0.9502
  (near-wipeout — momentum-chasing without tight exits fails here).
  Pilot reversion −3.871225 SOL (425 trips, dd 0.4806); pilot sniper −0.491616 SOL
  (352 trips, 44 wins, dd 0.0536).
- Forward-return diagnostic (own analysis of the dev data): after a >+15%
  60-slot surge, average forward return +0.09% / +0.50% / +2.15% over
  30 / 60 / 120 slots; the edge concentrates in thin young curves
  (real SOL < 10: +6.40% / +6.25% over 60 / 120 slots) while late-stage
  curves (real SOL 40–85) mean-revert (−2.06% over 60 slots). After a
  <−15% dump, price keeps falling (−5.28% over 30 slots) — never catch it.
- Sweep history (each line = one full dev-window run, best kept):
  v1 defaults −0.573678 SOL (240 trips, dd 0.0586) → stricter entry + looser
  fade −0.354860 → late-stage band (rq 20–85) −0.282944 → early-surge band
  (rq 0.5–10, +15%) −0.089419 → tighter stop −8% −0.086485 → stake 0.03
  −0.063561 → stake 0.015 −0.052359 → TP/trail/fade OFF, maxHold 1200,
  buySlip 5000 −0.037748 SOL (final). Wider stops, longer holds with a
  trailing stop, and looser entries all tested worse.
- FINAL (defaults as shipped, run twice):
  net −0.037748 SOL, 218 fills, 75 coins, 109 trips, 11 wins, dd 0.0096,
  0 rejected orders, 3 failed txs; without failed txs −0.036542 SOL;
  at 2× fees −0.091794 SOL.
- Determinism: two full runs byte-identical, stdout sha256
  `9c8ae071e362d7f54e2d072d1597b35e8ba19bf64cf515ea46b892e09d775630`;
  order-stream sha256 (246→221 orders after the minBuys fix)
  `fabf58c73d6784ff4755a5639dc0c414fd8d52ecccee252593a9c4edc4f23bb4`,
  identical across both runs.
- Guardrail: PASS — 75 coins with buy totals ≥ 0.01 SOL (need ≥ 20),
  max drawdown 0.96% (limit 50%).
- Honest note: dev-window net PnL is still slightly negative (−0.38% of
  capital). The price edge is real but small (~+0.1–0.25% of stake per trip)
  and the ~2.5% round-trip curve fees dominate it. No momentum, reversion or
  sniper variant tested — including all three kit pilots — went positive on
  this window. This entry is the least-negative verified configuration:
  smallest stake, fewest trips, tightest stop, widest hold. The final 6 h
  window is a different regime; a trending window could print positive.
- main.ts smoke test: hello → done over stdin, exit 0 (Node v24.22.1;
  grader runs Node 22.23.4 with type stripping).
- LICENSE: written by `makefun init` (SPDX-License-Identifier: MIT per the
  kit's init; the file was not re-opened after the execution-risk flag —
  confirm with `makefun check` at submit time, parent's step).

## Files
- main.ts — entrypoint, hands the strategy to runBot.
- strategy.ts — the strategy (own work, written fresh this session).
- vendor/makefun-bot.ts — byte-identical copy of the kit's sdk/ts/makefun-bot.ts
  (as the kit instructs; excluded from authorship counts).
- LICENSE — SPDX-License-Identifier: MIT (written by `makefun init`).
- .makefun/owner.json — {"wallet": "9UUSuZVY8tTuAuUs2tr93miyp6fQb7vFhCvQXZyo3fcg"}.
- README.md — badges from the kit template (live make.fun URLs).
