# Calipers on the Cost Curve

![make.fun badge](https://make.fun/badge/desk-sharpe-climb-20261224.svg)
![make.fun badge](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1217/rank.svg)
![make.fun badge](https://make.fun/badge/desk-sharpe-climb-20261224/linjiangyu52-coder/desk-sharpe-climb-20261224-p1217/reward.svg)

An entry in the [Sharpe-ratio climb desk round of Thursday 24 December
2026](https://make.fun/bounty/desk-sharpe-climb-20261224) on make.fun.

## What this entry is

One file, `DESK.json`, naming the `sharpe-climb` campaign, beside this
README, its `LICENSE` and make.fun's claim file. The entry carries no
trading code on purpose: the work goes to the campaign's desk, where each
change to the shared strategy is checked on synthetic market paths drawn
for that submission alone and judged by a paired statistical test against
the current head.

## The angle: measure the toll before paying it

The head strategy rebalances on a schedule with no trade band, so a large
share of what it loses is the cost of its own trades: venue fees, modelled
slippage and the price impact of trading against pool depth. The desk work
behind this entry treats every rebalance as a purchase that has to clear a
measured price:

- put calipers on the cost curve first — estimate the round-trip cost of a
  weight change per symbol before deciding the change is worth making;
- only trade when the expected signal edge clears that measured cost by a
  margin, instead of trading every scheduled hour because the clock said so;
- size positions against recent volatility so the Sharpe denominator is
  managed, not just the numerator;
- keep gross exposure honestly invested, since an empty book earns no
  credit no matter how calm it looks.

Fewer, better-paid trades: that is the whole thesis. A credit on the desk
means a change passed the house's paired test on simulated paths, nothing
more — never a promise about a live market.

## The gate, in numbers

A weight change pays the toll twice, in and back out. Demanding the
expected edge beat the round-trip toll by a 1.5x margin:

| one-way cost | edge needed to trade | reading |
| --- | --- | --- |
| 5 bps | 15 bps | ordinary signals can clear it |
| 10 bps | 30 bps | ordinary signals can clear it |
| 25 bps | 75 bps | trade only on a strong signal |
| 50 bps | 150 bps | trade only on a strong signal |

At thin-pool costs the honest answer is usually "sit still" — which is
exactly what a schedule-driven head never says.
