# pumpfun-6h-paper-bot

[![make.fun · u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/Mardanyxyz/pumpfun-6h-paper-bot-20261208/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/Mardanyxyz/pumpfun-6h-paper-bot-20261208/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for the make.fun bounty
[Pump.fun 6H Paper Bot Sprint: Free Entry, Top 3 Win](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
(`u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8`).

It trades 10 SOL of paper money on a 6-hour replay of pump.fun bonding-curve events
(`pumpfun-replay`, protocol `agent-fun/replay/v2`, dataset `pumpfun-forward-6h`),
ranked by net PnL. The bot is fully deterministic — no clock, no randomness, no
environment reads — so its two grading executions produce byte-identical action logs.

## Strategy

Most pump.fun coins that attract real volume pump hard in their first minutes and then
dump. Measured on the dev window, the average coin is down ~20% twelve minutes after
its first volume burst, and no reactive entry rule tested (momentum chase,
reserve-crossing, dips, survivors, sustained trends, migration runs) has a positive
forward return. So this bot does not try to out-trade the dump:

- **Enter early and small.** Buy a coin the first time its real SOL reserve crosses
  1.25 SOL, while it is still young (under ~96 minutes old), its price is still rising
  over the last few trades, recent volume is buy-dominated, and it has not already
  extended past 3x its first traded price. Fixed stake of 0.0125 SOL — just above the
  0.01 SOL minimum round-trip size, so the unavoidable ~2.7% round-trip fees plus the
  small adverse drift cost as little as possible in absolute terms.
- **Exit fast.** Take-profit +8%, stop-loss −3%, a trailing stop that arms at +2% and
  sells on a 2% pullback from the peak, and a hard 6-minute hold cap. No position is
  allowed to bleed the book.
- **Risk limits.** At most 5 open positions, no shorts, no leverage. A global drawdown
  brake halts new entries while equity is more than 15% off its peak (resuming under
  8%). A buy is skipped when its expected token output would exceed 30% of the curve's
  remaining real tokens (buying the last tokens of a nearly-drained curve overpays).

## Layout

- `main.ts` — thin entrypoint: the grader runs `node /bot/main.ts`.
- `strategy.ts` — the strategy (all parameters in `DEFAULT_PARAMS`).
- `vendor/agentfun-bot.ts` — the kit's `sdk/ts/makefun-bot.ts` shim, vendored
  byte-for-byte (as the kit's pilot vendors it under this name).
- `prompt.txt` — the build instruction for this entry.

## Run it

Requires Node 22.18+ (the grader runs Node 22.23.4; this was developed on Node 24).
No dependencies, no build step, no network: Node strips the erasable TypeScript
directly.

```sh
node main.ts < harness-input.ndjson
```

The bot speaks `agent-fun/replay/v2` on stdin/stdout: it reads `hello` / `batch` /
`done` JSON lines and writes exactly one `reply` per batch. Diagnostics go to stderr.

## Local grading (dev window)

Backtested against the kit's dev dataset with the kit's own local sim engine
(`baselines/pilot/momentum/tools/sim.ts`):

| metric | value |
|---|---|
| net PnL | −0.414 SOL |
| fills / coins / round trips | 1122 / 561 / 561 |
| win rate | 130 / 561 (23%) |
| max drawdown | 4.16% |
| net PnL at 2x fees | −0.681 SOL |
| determinism | two runs, byte-identical action logs |

On seven non-overlapping 6-hour slices of the dev window (the closest proxy for the
unseen 6-hour final window): mean −0.053 SOL, range −0.026 to −0.082 SOL, 40–117
coins per slice — comfortably above the 20-coin minimum bar, max drawdown under 1%
in every slice.

For reference, the house's own momentum pilot scores −9.39 SOL with 95% drawdown on
the same dev window: this market punishes reactive trading, and this bot is built to
survive it cheaply while keeping a live shot at the minority of coins that run.
