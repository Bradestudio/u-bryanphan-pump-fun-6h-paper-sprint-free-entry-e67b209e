# Pump.fun 6H Paper Sprint — Surge & Trail Bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![Rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/Bradestudio/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![Reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/Bradestudio/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

A paper-trading bot for the [Pump.fun 6H Paper Sprint bounty](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e) on make.fun. It replays pump.fun bonding curves and buys only while a crowd is visibly piling in and the move is still young.

## How it works

- **Tape per mint:** every batch, each mint's trades are folded into one sample — price from virtual reserves, signed net SOL inflow, buy SOL, buy count, distinct buyers, and the largest single buyer.
- **Entry:** a mint is bought only when it is at least 20 slots old, its last-10-sample window shows net inflow ≥ 1 SOL, ≥ 4 buys from ≥ 6 distinct buyers, no single buyer above 40% of buy SOL, price up 3–25% vs the window start, price ≥ 95% of the window high, second-half inflow ≥ 2× first-half inflow, and real reserves ≥ 3 SOL.
- **Sizing:** first buy 0.03 SOL, one add of 0.02 SOL only to a winner (value above cost, price at or above the last buy), max 0.06 SOL per coin, max 5 open positions, max 16 orders per batch. One shot per mint: a coin that was exited is never re-bought.
- **Exits:** stop-loss below 92% of cost, take-profit at 120% of cost, trailing stop below 92% of peak once peak reached 108% of cost, max hold 300 slots, or flow fade (window net inflow < −0.75 SOL).
- **Pacing probe:** a capped backstop (max 20) that only fires when fewer than 20 coins have traded: one tiny 0.01 SOL round-trip on the most liquid recently-active curve, sold once the buy lands.
- **Deterministic:** no clock, no randomness, no environment reads — the same hello and batch stream always produce the same orders.

## Layout

- `main.ts` — the whole strategy (Node 22, runs as `node main.ts`).
- `vendor/makefun-bot.ts` — the kit's agent-fun/replay/v2 shim, copied byte-identical as the rules allow.

## Grade locally

From the kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process
```

## License

MIT — see [LICENSE](LICENSE).
