# Pump.fun Sharpe Sprint — Early-Entry Momentum Bot

![make.fun](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532.svg)
![rank](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/Biose-dot/pump-fun-sharpe-sprint-20261127/rank.svg)
![reward](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/Biose-dot/pump-fun-sharpe-sprint-20261127/reward.svg)

A paper-trading bot for the [Pump.fun Sharpe Sprint](https://make.fun/c/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532) on make.fun.
It trades a 6-hour pump.fun replay and is ranked by hourly Sharpe ratio — steady,
controlled gains beat one lucky moonshot.

## Strategy

Buy a coin only when its tape shows **slow, broad-based momentum**: over a
300-slot (~2 minute) window the price is up at least 1% and sitting near its
window high, net SOL inflow is at least 0.5 SOL from at least 5 distinct
buyers with no single buyer over half the flow, and the curve is at least
1500 slots (~10 minutes) old with 2–60 SOL of real reserves. One small
equal-weight stake (0.02 SOL) per coin, never pyramided, never re-entered.
Exit the whole position on the first of:

- **−3% stop-loss** on liquidation value vs cost,
- **8% trailing stop**, armed once the position is up 2%,
- **240-slot (~96 second) time limit**.

Why this shape: everything faster loses money on the kit's dev window.
Chasing a coin after it already ran (+5% in 12 seconds) loses −9.4 SOL;
buying every fresh curve the moment its real reserves reach 2 SOL loses
−2.3 SOL; the pilot sniper loses −0.5 SOL and mean-reversion −4.0 SOL. The
2-slot fill latency is the killer — early curves are so thin that a single
trade moves the price 10–30%, so any edge measured at decision-time prices
evaporates by fill time. What survives is a slow signal on a seasoned curve:
this rule, re-tuned by grid sweep (windows 15–900 slots, holds 60–1500,
stops 3–10%), bottoms out at −0.072 SOL net on the 24h dev window with 165
round trips over 86 coins, 15 wins and 0.8% max drawdown — a broad, flat
plateau, not a knife-edge optimum. Gross trading edge is slightly positive;
the round-trip fees (~3.5% at 0.02 SOL stakes) are what keep the dev net
just below zero. Small stakes, tight stops and short holds keep volatility —
the thing Sharpe punishes — minimal while the book waits for the final
window's fresh coins. A pace-based probe mechanism (tiny 0.01 SOL round
trips) guarantees the 20-distinct-mint guardrail even if a final window
runs slow.

## Running

Node 22+, standard library only, no dependencies, no network, no clock:

```sh
node main.ts
```

The bot speaks `agent-fun/replay/v2` on stdin/stdout: the harness sends
`hello`, then one `batch` per slot, then `done`; the bot answers each batch
with exactly one `reply` carrying its orders. It is deterministic — no
randomness, no wall-clock time — so two graded executions produce identical
action logs.

## Guardrails

- Max 5 open positions (the harness cap is respected, entries are limited per batch).
- Round trips of at least 0.01 SOL on many distinct mints (hundreds on the dev window).
- Small stakes and tight stops keep max drawdown far below the 50% limit.

## Files

- `main.ts` — the whole bot: wire protocol + strategy, standard library only.
- `LICENSE` — MIT.
