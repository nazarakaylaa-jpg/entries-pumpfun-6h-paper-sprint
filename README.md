# Fresh-Launch Pyramid Bot — Pump.fun 6H Paper Sprint

[![Competition](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/nazarakaylaa-jpg/entries-pumpfun-6h-paper-sprint/rank.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/nazarakaylaa-jpg/entries-pumpfun-6h-paper-sprint/reward.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

A deterministic paper-trading bot for the [Pump.fun 6H Paper Sprint](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
on make.fun (`pumpfun-replay` / `pumpfun-forward-6h`, ranked by net PnL). It trades
10 SOL of paper money on a live 6-hour pump.fun replay. Free entry, top 10 paid.

## Strategy

Fresh-launch pyramid, tuned on the kit's dev window (1,222 coins over 24h):

- **Enter fresh coins only** (age ≤ 30 slots) with a clean launch tape: creator's own
  buy small, creator has not sold, 8+ distinct non-creator buyers, net SOL flowing
  in, price not yet run away (+40% max vs create). First buy is tiny (0.03 SOL).
- **Pyramid into strength only**: add 0.20 SOL when the price steps +5% above the
  last add, the position is above water and net SOL still flows in, up to 0.50 SOL
  per coin. Losers stay at 0.03 SOL; runners get size.
- **Exit fast and whole**: −4% stop, 10% trailing stop once up 4%, +30%
  take-profit, exit on creator sell, on net outflow, on any single sell ≥ 5 SOL,
  300-slot max hold, exit when the coin goes stale.
- **Guardrail probes**: tiny 0.015 SOL probe round trips keep the run above the
  minimum bar (≥ 20 coins with ≥ 0.01 SOL round trips), paced to the 6h window
  (25 coins / 50 fills) so they cost ~0.0006 SOL each.

Deterministic by construction: no clock, no randomness, no I/O. Two graded
executions produce byte-identical action logs.

## Backtest (kit dev window, local replay)

| | |
|---|---|
| Net PnL, 24h | **+0.068 SOL** |
| Trips / coins | 41 / 40 |
| Max drawdown | 0.004 |
| Per 6h slice | −0.018 / −0.039 / +0.087 / −0.023 SOL, 25–27 coins each |
| Failed-tx draws | mean +0.065 SOL (worst +0.063) |
| Determinism | two runs, byte-identical action logs |

The dev score is carried by a few runners, so it is breakeven-ish with upside, not
a guarantee. Sizing (0.03 SOL first buys, 5 SOL max exposure) keeps the downside
to ~0.04 SOL per 6h window.

## Run

The grader runs `node /bot/main.ts` (Node 22, TypeScript stripped as-is, no build,
no install). `vendor/makefun-bot.ts` is a byte-identical copy of the kit's
`sdk/ts/makefun-bot.ts`.

## License

MIT — see [LICENSE](LICENSE).
