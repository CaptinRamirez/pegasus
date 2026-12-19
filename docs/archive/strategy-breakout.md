# Pegasus low-frequency perpetual-swap trading framework (archived)

> **Archived, 2026-10-05.** Since stage 0 of the campaign was approved, this 55-day breakout framework is no longer Pegasus's trading framework; the current one is the campaign rule (`packages/shared/src/campaign.ts`). The SIGNALS tab and `pnpm backtest` still implement this document and the code is kept; code comments cite its section numbers, so it is kept as it is and no longer updated.

> This document is an operating manual and a map of the terrain, written for the trader using it. The goal is not to predict the market but, in a market where most participants lose money, to be one of the few who survive for the long run and steadily collect a risk premium.
>
> Every number here is a starting point, not a truth. Each must be checked and revised in your own backtests and paper trading. The document has been through three independent reviews (quant, perpetual-market structure, senior-trader view) and one evidence review (`docs/edge-research-en.md`), but it can still be wrong, and markets change.

---

## 0. The right picture of the world first

### 0.1 Who you compete with

The counterparties in perpetual swaps fall into roughly four groups: market makers and high-frequency traders (earning the spread and tiny mispricings, at the millisecond scale), quant funds and large players (systematically collecting trend, arbitrage and funding premia), retail traders (emotional, highly leveraged, chasing moves), and the liquidated (forced to sell or buy at any price).

You have no edge at the millisecond scale, in information or in capital. The only edges you may have are:

1. **Time scale:** holding for days to weeks, a scale where high-frequency traders do not play and most retail traders lack the patience.
2. **Tolerance:** you report to no one monthly, so you can sit through long flat periods of small losses waiting for a trend.
3. **Discipline:** trading by rules, not by feel. This is the cheapest and the scarcest edge.

Your returns do not come from "being right" but from **systematically standing on the other side of forced traders**, losing little when wrong and holding on when right.

### 0.2 Where returns come from: three sources

- **Risk premia:** compensation for bearing risks others do not want. Trend following essentially bears the risk of "long flat periods and frequent small losses" in exchange for "large profits in big trends"; funding arbitrage bears counterparty and drawdown risk in exchange for a steady cash flow.
- **Behavioural inefficiency:** panic, greed, herding, anchoring. It shows as over-reaction (reversals after extreme single days) and under-reaction (the persistence of trends).
- **Structural flows:** liquidation cascades, funding settlements, gamma hedging around option expiries, ETF creations and redemptions, stablecoin issuance. These flows are not trying to make money; they are forced, and therefore predictable.

Your strategy must be able to answer clearly: **which kind of money am I earning? Who is the counterparty? Why are they willing to give it to me?** A strategy that cannot answer is luck.

### 0.3 Four iron rules

1. **Survive first:** ruin is irreversible; every rule serves this one.
2. **Think in expected value:** a single trade's result means nothing; only the distribution does.
3. **Risk is the only variable you control:** you control neither direction, size of move nor timing; only position size and the stop are in your hands.
4. **Process over outcome:** a loss taken by the rules is a good trade; a profit taken against them is a bad trade. In the long run the two swap their endings.

---

## 1. The market structure of perpetual swaps

Without understanding these mechanisms you will not know how your money disappeared.

### 1.1 Funding

A perpetual swap has no expiry; funding anchors its price near the spot index. When the contract trades above the index, longs pay shorts; otherwise shorts pay longs. The money moves between longs and shorts, not through the exchange.

The settlement interval depends on the contract: BTC and ETH USDT swaps currently settle every 8 hours (00:00 / 08:00 / 16:00 UTC), some contracts every 4 hours. When funding hits its cap or floor, OKX temporarily shortens that contract's interval (8h → 4h → 2h → 1h) and restores it once the premium falls back. So every threshold written as "/8h" in this document means the value **normalised to 8 hours**: normalised value = rate of one settlement × (8 ÷ that settlement's interval in hours); the interval can be inferred from the spacing of `fundingTime` in `funding-rate-history`. When filtering, look at OKX's live "predicted funding rate", not only the settled values (which lag by up to a day).

Orders of magnitude (normalised to 8h):

- 0.01% is the baseline (about 11% a year).
- 0.05% ≈ 55% a year: already a very crowded long side.
- Above 0.1% ≈ 110% a year: extreme.

Funding matters to a low-frequency trader in two ways: **cost** (held for weeks, continuous payments eat most of the profit) and **signal** (extreme funding means one side is overcrowded, and a liquidation cascade can start from that side at any moment).

### 1.2 Mark price and liquidation

Liquidation uses the mark price (the index plus a smoothed funding basis), not the last trade. This protects you from being liquidated by a wick, and it also means the price you see in the book is not your line of life and death.

Liquidation is **forced trading**: when a position is liquidated, the system sells or buys at market, moving the price and triggering the next batch of liquidations. That is the "cascade". The more crowded the leveraged side (see OI and funding), the more violent the cascade. One of the opportunities for a low-frequency trader is to absorb the flow after a cascade ends.

### 1.3 Open interest (OI), basis, long/short ratio

- **OI rising + price rising:** new longs entering; the trend has fuel but is also building fragility.
- **OI falling + price crashing:** deleveraging; liquidations are happening. When OI stops falling, the selling pressure usually ends too.
- **Basis** (quarterly contract − spot): 10% to over 30% a year in bull markets; the thermometer of institutional funding arbitrage.

### 1.4 Statistical features of crypto markets

- **Fat tails:** BTC moves more than 10% in a day several times every year; days like 2020-03-12, 2021-05-19, 2024-08-05 and 2025-10-10 move 15% to 40%. Measuring risk with a normal distribution will kill you.
- **Volatility clustering:** big moves follow big moves. Volatility itself is far more predictable than direction.
- **High correlation:** altcoins usually have a beta of 1.2 to 2 to BTC; BTC and ETH correlate above 0.8. Holding BTC, ETH and SOL longs together is essentially an amplified BTC long, not diversification.
- **Positive but asymmetric drift:** BTC has had positive long-run returns, which makes the expected value of shorting naturally worse. Shorts must be more careful and smaller.
- **Macro driven:** since 2020 BTC has correlated markedly with US equity liquidity (the dollar index, real rates, the Nasdaq). The big direction is often set by macro.

### 1.5 Exchange risk

Your margin is a liability of the exchange. This is the most underestimated risk of perpetual swaps. The response: keep only the capital trading needs on the exchange and withdraw profits regularly; never keep more on one exchange than you can afford to lose entirely. In cross margin (see 4.2), every unit in the account is collateral for all your positions.

---

## 2. The theoretical core: four pillars

### 2.1 Expected value and distribution

The expected value of each trade:

```
E = p × average win − (1 − p) × average loss
```

Typical trend-following numbers: a win rate of 35% to 45% and a payoff ratio of 2.5 to 4. That is, you will lose small amounts many times in a row, then win big once or twice. Psychologically this is extremely hard, which is exactly why the premium exists.

Key insight: **the win rate is the least important metric**. The payoff ratio and how long you can stay in a trend are what matter. Systems built for a high win rate (many small wins, an occasional huge loss) are the graveyard of retail traders.

### 2.2 Risk of ruin and position size

Position size decides whether you live to see your edge pay out.

**Risk per trade:** each trade plans to lose at most 0.5% to 1% of equity. Beginners use 0.5%. This amount is written 1R.

**The stop distance sets the position size, not the other way round:**

```
contract notional = (equity × risk per trade %) ÷ stop distance %
```

For example, with 100,000 USDT of equity, 0.75% risk per trade and a 7.5% stop distance (2.5 × ATR): notional = 750 ÷ 0.075 = 10,000 USDT, or 10% of equity. That is the right size for a low-frequency position, and it has nothing to do with the exchange offering you 100x leverage.

Measured (audit backtest, BTC and ETH, 2020 to 2026): the average stop distance was 11.3%, not the example's 7.5%, and the 10% notional cap bound on only 19% of entries; after all reductions the actual risk per trade averaged 0.46% of equity, and the portfolio's average exposure was only 5% to 6% of equity. In other words, under these sizing rules most of the capital sits idle; that is the design, not an execution failure.

**Notional cap (mandatory):** take min(formula notional, equity × 10%); equivalently, compute the stop distance as max(2.5 × ATR, 7.5%). When ATR is very small (in quiet BTC periods ATR(20) is often only 1.5% to 2% of the price, and the formula gives 15% to 20% notional), accept an actual risk below 0.75% rather than let one unit's notional exceed 10% of equity. Position inflation during volatility compression is the most common hidden leverage of trend systems: compression is exactly when breakouts are most credible and positions largest, and once volatility returns, losses are amplified at the largest size.

**1R is an expectation, not a ceiling:** 0.75% is the loss when the stop fills normally. In extreme markets (gaps, liquidity vacuums, liquidation cascades) a single trade can lose 2R to 4R, and three positions on the same side can lose 5% to 10% of equity in a day. Therefore: (1) every position must have a resting stop order on the exchange (see 4.2); (2) for the first three months use 0.5% risk per trade and at most 2 positions at once; (3) the daily loss breaker of 4.1 is checked against "every position losing 2R at once", not 1R.

**Contracts are discrete:** one BTC-USDT-SWAP contract = 0.01 BTC, one ETH-USDT-SWAP contract = 0.1 ETH; the minimum size `minSz` and the step `lotSz` are whatever the exchange's instrument data says. Before ordering, compute the loss of **the minimum order size** at a 2.5 ATR stop; if it already exceeds the risk budget per trade, do not trade that instrument. Always round contracts down. `/api/signals` does this step for you.

**Volatility targeting:** make each position contribute equally to the portfolio's volatility. With BTC at 50% annual volatility, a 10% notional position contributes about 5% annual volatility. A portfolio volatility target of 10% to 15% is a sensible ceiling for a beginner.

**The Kelly formula** is used only to understand the ceiling, never to size positions. For a bet that "loses 1 unit when it loses and wins b units when it wins", the optimal risk fraction is f = p − (1−p)/b (p the win rate, b the payoff ratio). At a 40% win rate and a payoff of 3, f = 0.4 − 0.6/3 = 0.2, meaning each stop-out loses 20% of equity; note that f is "the share of equity lost at the stop", not the notional: at a 7.5% stop distance the notional would be 2.7 times equity. Three things to remember:

1. Quarter Kelly is still a 5% loss per trade, half Kelly 10%. This framework's 0.5% to 1% is only 1/40 to 1/20 of Kelly. That is not timidity: you can only roughly estimate p and b (if p falls from 40% to 35%, f drops from 0.2 to 0.13); returns are not binary, and gaps make you lose 2R to 4R; BTC and ETH are highly correlated, so all same-side positions share one budget; and the drawdowns of full or even half Kelly (over 50% is common) would make any manual trader abandon the system.
2. Kelly's use is to tell you how far 0.75% is from ruin, not to work backwards to "how much more I could add".
3. Any risk per trade above 1% needs the support of at least 100 live trades (not backtests), and is still bound by the portfolio heat cap below.

**Portfolio heat:** the sum of the risk of all open positions, measured at their **current stop prices** (after trailing), may not exceed 2.5% of equity. Highly correlated positions (BTC and ETH on the same side) each count their risk × 1.5 before summing.

### 2.3 Market regime

The same rules behave in completely opposite ways in trending and ranging markets. You must judge the regime first, then decide which module to use and at what size.

Three objective indicators, updated after each daily close:

- **Trend strength:** the price's position and distance relative to its 100-day average; the 20-day efficiency ratio (net move ÷ total path). Note: a pure random walk has a 20-day efficiency ratio averaging about 0.22 (≈ 1/√20), not 0. Only clearly above 0.22 counts as a trend, and only clearly below it as a range; thresholds placed on either side of the noise mean label the market with noise.
- **Volatility state:** 20-day realised volatility ÷ 100-day realised volatility. The sizing formula already shrinks the notional with ATR, so high volatility **no longer halves the size by default**; whether to discount further above 1.5 is a backtest variable. Below 0.7 is compression, where breakouts are often more credible; efficiency ratios are naturally low during compression, so do not filter out the first breakout after compression as "ranging".
- **Crowding:** the 3-day average of funding (normalised to 8h) and the 10-day change in OI.

Regimes:

| Regime | Features | Action |
| --- | --- | --- |
| Trend | Efficiency ratio > 0.35, price on one side of the 100-day average by more than 1 ATR | Trend module at normal size |
| Neutral | Efficiency ratio 0.15 to 0.35 | Trend module opens normally (the 55-day breakout is itself the trend confirmation) |
| Range | Efficiency ratio < 0.15 and price within ±1 ATR of the 100-day average | **Not filtered by default** (see below); only with the filter on: "no new positions, hold existing ones" |
| Crisis | 20-day volatility > 2 × 100-day volatility, or a daily move > 3 × the daily volatility **with OI falling more than 10% within that daily bar** | New positions halved; no knife catching (see 3.3) |

After the evidence review the range filter was **turned off by default** (`useRangeFilter = false` in the code): stacking "no entries in a range" on top of a slow trend filter has no published evidence behind it, and every extra filter removes a batch of trades and adds a degree of freedom for overfitting. Turn it on only if a backtest shows that both expected value and drawdown improve. Halving in the crisis regime has evidence (adjusting exposure only in the extreme tail of the volatility distribution) and is kept.

In the crisis regime, "a daily move > 3 × the daily volatility" alone is only a **shock day**, not yet a crisis day: OI must also fall by more than 10% within that daily bar (`crisisOiDrop = 0.1` in the code), meaning forced deleveraging really happened, before the size is halved. The OI change is measured on that cut's own daily bar, not the UTC calendar day: the 00:00 cut runs from 00:00 to 00:00 the next day, the 12:00 cut from 12:00 to 12:00 the next day (in coin terms, see 3.3). The direction of the price plays no part. When the OI change is unavailable the day counts as a crisis (missing data takes the smaller size). The expanded row of the SIGNALS panel lists every shock day in the holding window: how many closes ago, the move, the OI change and the verdict.

### 2.4 Process

- Trading decisions are made only **after a daily close**, at two cuts a day: 00:00 UTC (matching your risk-day boundary) and 12:00 UTC. Each cut has its own daily bars (00:00 to 00:00, 12:00 to 12:00) and is judged once after its close (reasons in 3.1). Between closes you do not watch the market and do not change your mind. If `SIGNAL_PHASES` is set to a single cut (3.1), there is one close and one routine a day, and each signal takes a whole unit; read every mention of "two cuts" and "half a unit" below accordingly.
- Before each entry, fill in a checklist (section 6). After entry the stop may only be moved by the rules; adding to a losing position and removing a stop are not allowed (the only exception: once a lot has been closed or reduced by the rules, the stop order belonging to it must be cancelled or reduced to match, see 4.2).
- Every Sunday, review: count trades made by the rules and trades that broke them separately. Rule-breaking trades are kept in a separate account, win or lose.
- Each quarter, evaluate the system itself (section 5); do not change parameters within a quarter.

---

## 3. Strategy modules

Two modules, with the risk budget split: trend 80%, funding cost management 20%. Run module A alone first; add B after three stable months. The original module C (liquidation-cascade reversal) was withdrawn after the evidence review, see 3.3.

### 3.1 Module A: trend following (core)

What it earns: the behavioural inefficiency of trend persistence, plus the risk premium for bearing long flat periods of small losses. On crypto assets this is the strategy with the most evidence and the least controversy: a century of evidence on traditional assets and about ten years on crypto (in-sample results for 2017 to 2021 are clearly better than after 2022).

**Instruments:** BTC-USDT-SWAP, ETH-USDT-SWAP. After six months one liquid altcoin (SOL) may be added, sized at 1.5 times BTC's volatility.

**Data:** daily bars at two cuts: bars closing at 00:00 UTC (OKX's `1Dutc`) and bars closing at 12:00 UTC (built from two `12Hutc` bars, 12:00 to 12:00 the next day). Only closed daily bars are used.

**Half a unit at each cut:** the same rules are computed once at each cut, and each cut is an independent half position (lot): half the risk per trade, half the notional cap, its own stop from its own bar's close and ATR, and its own exit on its own set of bars' 20-day channel. The two lots on one instrument together make one unit and count as one position in 3.4's position count. When one cut has no signal, hold only the other cut's half unit; do not use one cut's signal to fill the whole unit. Pegasus does not record which lot belongs to which cut; the trade log must say it (entry cut, contracts, stop order id). On exit, close only that lot's contracts, and in the same routine cancel that lot's stop order in the Stops tab: while the other lot is still open the position has not disappeared, so this stop order does not lapse by itself, and if left in place it would later trigger and close the other lot's contracts (see 4.2).

> Evidence (in-sample backtest, not an expectation): the backtester in this repository, on the same clock, 2020-04 to 2026-10, BTC and ETH: the 00:00 cut alone (whole units) 3.7% a year, Sharpe 0.64, maximum drawdown 7.0%; the 12:00 cut alone 5.7% a year, Sharpe 0.76, maximum drawdown 9.6%; half a unit at each cut 4.65% a year, Sharpe 0.69, maximum drawdown 8.5%. In other words, **splitting into two cuts does not raise the Sharpe ratio; the combined result is the average of the two cuts**, because the two lots overlap most of the time. Its one purpose is not to stake the result on the luck of "which cut happened to be chosen" (over this history the two cuts' annual returns differ by 2 percentage points; the audit tried six cuts of the day on 4-hour bars, with annual returns between 5.3% and 11.0%). The cost is two routines a day and two stop orders per instrument. To look only once a day, set `SIGNAL_PHASES` in `.env` to `0` (or `12`): each signal then takes a whole unit, with the same expected return. The audit once reported "two cuts Sharpe 0.98, 00:00 alone 0.70"; that figure came from directly averaging two daily return series offset by 12 hours, which artificially lowered the volatility, and it is void.

**Entry:**

- Long: the close makes a new 55-day high, and the price is above its 100-day average.
- Short: the close makes a new 55-day low, and the price is below its 100-day average. Shorts are half size (the price of the positive drift). **Short entries are off by default** (`allowShort = false` in the code): in the 2020 to 2026 audit backtests shorts showed no measurable edge: 23 trades on BTC and ETH averaging +0.10R (t = 0.4); altcoin shorts across 42 perpetual swaps averaged −0.01R over 602 trades at the 55/20 speed and −0.04R over 1,180 trades at 20/10. While off, the panel shows no short entry signals or short sizes; short exit conditions are still computed (for existing short positions). To turn shorts back on, set `allowShort` in `DEFAULT_TREND_PARAMS` of `packages/shared/src/signals.ts` to `true`, and only with a backtest behind it.
- Funding gate: for a long, the average over 3 days of all settlement records, each normalised to 8h, is below 0.1% (about 110% a year); for a short, above −0.05%. Do not average the raw records directly: while funding is at its cap the records come every hour, and the raw mean badly underestimates the crowding. Note that this is an **extreme-value gate**, not a direction signal: more than half of the perpetual premium is explained by the past few months' returns, funding is naturally high in strong trends, and a tighter threshold would systematically miss the best breakouts. Funding's everyday role is the holding cost (3.2).
- Regime filter: by default only the crisis regime halves the size (days with a 3 × daily-volatility move and OI falling more than 10%, see 3.3); the range filter is off (2.3).

**Initial stop:** entry price ∓ 2.5 × ATR(20). ATR is the 20-day average true range. The stop order must rest on the exchange (4.2).

**Size:** one unit risks 0.75% of equity (0.5% for the first three months). Unit notional = equity × 0.75% ÷ (2.5 × ATR ÷ entry price), then the smaller of that and 10% of equity. Each cut takes half: 0.375% risk (0.25% for the first three months) with a 5% notional cap; each row of the SIGNALS panel already gives that cut's lot in contracts. When ATR is below 2% of the price the formula gives more than 10% notional; accept the cap and let the actual risk fall below 0.75%; do not raise the limits in `.env`.

**Exit** (whichever comes first):

- A 20-day channel trailing stop. This is the trailing exit rule (there is no longer a separate "exit only on a close below" version), and the backtest uses it by default: after each close, move this lot's stop order trigger to the 20-day low (longs; the 20-day high for shorts), only in the favourable direction; when the mark touches it intraday, the exchange closes the position (4.2). If the close is already below the channel but the stop has not triggered (for example, it had not yet been moved up), exit at market at the next open. This is a trailing take-profit that lets profits run in a trend. In the backtest, "exit when touched intraday" and "exit only on a close below" (`--exit close`) have similar annual returns (4.65% vs 5.14%), with maximum drawdowns of 8.5% vs 14.5%.
- The initial stop is hit.
- Normalised funding above 0.15% for 3 days in a row on the side you pay: halve the position (the cost is now high enough to eat more than half of the trend's profit).

**Pyramiding** (enabled after six months): add one unit for every 1 × ATR the price moves in your favour, up to 3 units; units 2 and 3 at half the first unit's notional; after each add, move the whole position's stop up to the latest unit's entry price ∓ 2.5 ATR. With 3 units the whole position's stop risk is about one initial R and its notional about twice the first unit's (typically 20%, at most 30% of equity). With both instruments full on the same side, total exposure is hard-capped at 50%, first come first served. Adds, like new entries, must pass the portfolio heat check.

**Measured** (`pnpm backtest` default configuration, BTC and ETH, 2020-04-11 to 2026-10-04; all in sample, and dominated by the bull run entered in 2020):

- 76 closed trades, 50% win rate, average +1.80R (t = 2.3), total +136.9R; the two largest contribute +79.4R, the other 74 together +57.5R; no trade lost more than 1.5R.
- By entry year: 2020 +108.5R (14 trades), 2021 +1.2R, 2022 −5.9R, 2023 +10.4R, 2024 +14.7R, 2025 +7.3R, 2026 (to October) +0.7R.
- Portfolio: 4.65% a year, volatility 6.9%, Sharpe 0.69, maximum drawdown 8.5%, average exposure 5.5% of equity (at most 37%). Funding paid over 6.5 years totals 13.6% of initial equity; before funding, 6.2% a year with a Sharpe of 0.95.
- Against the benchmark "spot buy-and-hold at the same average exposure, the rest in cash": 3.5% a year, Sharpe 0.95, maximum drawdown 7.0%. Regressed on an equal-weight BTC/ETH basket: beta 0.055, alpha +1.2% a year (t = 0.54), **not statistically significant**. Holding longs in spot instead (4.2) gives 6.4% a year, Sharpe 0.94, alpha +2.9% a year (t = 1.3), still not significant.
- The rules as written before these changes (00:00 cut only, shorts at half size, a crisis rule ignoring OI, no portfolio-level limits) give, in the same backtester, 3.65% a year, Sharpe 0.65, maximum drawdown 7.6%.
- Conclusion: for now this system is a protected, low-dose trend exposure, not proven alpha; these numbers are consistent with the priors below.

**Priors** (literature and experience, not promises):

- A 35% to 45% win rate and a 2.5 to 4 payoff ratio are the typical shape of trend following, not a promise.
- For scale: cross-asset trend following has a long-run Sharpe of about 0.5 to 1; trading only BTC and ETH, two highly correlated instruments (about 1.2 independent markets), the honest prior is 0.3 to 0.8. 2017 to 2021 was clearly better, after 2022 clearly worse.
- Figures seen online such as "Sharpe 1, drawdown 20%" belong to the full configuration (pyramiding, 30% per instrument, 50% total exposure, 15% to 20% portfolio volatility). Your first half year is configured at 0.5% to 0.75% risk per trade without pyramiding: about 8 to 16 signals a year, an expected value of 0.3 to 0.6R, and an annual return of only about 2% to 7%. That is deliberate: the first year's goal is to validate the process, not to make money.
- Measure drawdowns in R, never in percent: 8 to 12 stop-outs in a row = 6 to 9R is normal. At 0.5% risk per trade the prior maximum drawdown is about 15% to 25%; at 0.75% about 20% to 35%.
- Ranging periods (for example the second half of 2019, April to October 2023, March to October 2024) bring small losses for six months or more. That is normal, not a broken system.

### 3.2 Module B: funding tilt (satellite)

What it earns: the cash flow the crowded side pays the other side, and the liquidation asymmetry crowding creates.

It is not a reason to open positions on its own, but two modifiers of module A:

1. **Cost awareness:** when the funding accumulated while holding exceeds 50% of the trade's initial risk, a review of whether to close is mandatory. For example, with an initial risk of 750 USDT and 375 USDT of funding paid, the trade's expected value has been eroded substantially.
2. **Crowding reduction:** when the absolute 3-day average of normalised funding exceeds 0.08% and OI has grown more than 20% in 10 days, new signals in the crowded direction are sized × 0.75. This is tail-risk management (high carry signals a rising risk of crashes and liquidations), not a reason to trade the other way; the old rule "add 1.25 times in the opposite direction" had no evidence behind it and was removed.

True funding arbitrage (spot long + perpetual short, no directional exposure, earning the funding) needs a spot account and cross-account capital management; it is a separate system, not covered here. In bull markets it earns 15% to 40% a year and is the institutions' favourite business, which also explains why perpetual longs cost so much in bull markets.

### 3.3 Liquidation cascades: no knife catching

The original version had a module "enter against the cascade the next day". It was withdrawn after the evidence review: K33's statistics on the top 5% liquidation days of each year show BTC averaging +0.78% over the following 30 days with a median of −1.1%, against an unconditional mean of +5.9%; only about a quarter of cascades were a local bottom. Order-flow research also sees a reversal of only about 1.3 basis points, on a 15-minute horizon, which means nothing for daily decisions.

The rule became:

- A day whose move exceeds 3 times the daily volatility (measured over the 20 days before it) **and** whose OI falls more than 10% is a crisis day; new positions are halved from that day's close through the next 5 daily closes in all (`crisisHoldBars = 5`, the lower end of "5 to 10 trading days", the exact number to be set by backtest; K33's data shows weak returns over the following 30 days). Both conditions are required, and the direction of the price plays no part: a day meeting only the first is a shock day and does not reduce size.
- The OI change is measured on that cut's daily bar (00:00 to 00:00 the next day for the 00:00 cut, 12:00 to 12:00 for the 12:00 cut, in coin terms), taken from OKX's OI history; when unavailable, the shock day counts as a crisis day, and the panel's reason says "OI change unavailable, counted as crisis".
- Why the OI condition is required: the rule's first implementation missed it, and 6.5 years of backtest showed that "3 × daily volatility" alone marks 37% to 46% of breakout entries as crises, because a breakout day is often that 3 × volatility bar itself, and about half of 3 × volatility days are up days; the trades being halved were precisely those contributing most of the profit.
- On a cascade day, positions with the trend are not closed (stops and the 20-day channel apply as usual), and no opposite position is opened.
- Log it as a volatility event, to test the "halve in a crisis" rule afterwards.

### 3.4 Portfolio rules

- At most 3 positions at once (2 for the first three months).
- Portfolio heat capped at 2.5% of equity, measured at current stop prices, correlated positions × 1.5. With both instruments at 3 units the heat would exceed the cap, so BTC and ETH cannot both be full at once.
- Total notional exposure capped at 50% of equity (at most 0.5x leverage). After six months this may rise to 100%, after a year, depending on the record, to 150%. Never above 3x.
- When one instrument's position value exceeds the per-instrument cap (30% of equity in this framework), reduce it back to the cap in the next daily routine. The cap is checked only when ordering, while a winning position grows with the price: in the audit backtest one unit opened at 10% of equity grew to 38% of equity (61% without the crisis halving). Pegasus only warns; it does not place the order for you and does not block anything because of it: the positions table marks the row and gives the amount and contracts to reduce (rounded down to `lotSz`), and the risk panel shows a line; closing orders are allowed as usual. After reducing, cancel the corresponding stop order and place a new one for the remaining contracts (4.2). Backtest result: in the default configuration this rule never triggered in 2020 to 2026 (half a unit at each cut, shock days before 2024 without OI counted as crises and halved, total position at most 37% of equity); rerun with those shock days counted as "no deleveraging" (`pnpm backtest --oi calm`), total exposure reaches 50% and the reduction triggers twice. It is insurance that acts only in extreme cases and does not affect normal results.
- In each daily close routine, book the funding actually paid or received at each settlement that day to the trade's account; every Sunday, total it and compare with expectations.

---

## 4. Execution on Pegasus

### 4.1 Risk parameters

Set the risk limits in `.env` to match this framework (example for 100,000 USDT of equity; scale proportionally and adjust monthly as equity changes):

| Parameter | Value | Meaning |
| --- | --- | --- |
| `RISK_MAX_ORDER_NOTIONAL` | 12000 | One order at most 12% of equity (a unit is 10%, with a little margin; with two cuts each lot is 5%) |
| `RISK_MAX_POSITION_NOTIONAL_PER_INSTRUMENT` | 30000 | 30% per instrument, including a 3-unit pyramid |
| `RISK_MAX_TOTAL_POSITION_NOTIONAL` | 50000 | 50% total exposure; with both instruments on the same side the second takes at most 2 units |
| `RISK_MAX_LEVERAGE` | 3 | Set each contract's leverage to 3; never use the exchange's high leverage |
| `RISK_DAILY_LOSS_LIMIT` | 5000 | Disaster brake: triggers on total equity including unrealised P&L falling from its 00:00 UTC level; about twice the 2.5% portfolio heat. Do not set it below the heat (a normal stop-out day would trip it and you would treat it as noise), nor above 3 times the heat (it would no longer protect) |
| `RISK_MAX_OPEN_ORDERS` | 10 | |
| `RISK_PRICE_BAND_PCT` | 0.02 | Limit prices no more than 2% from the mark |
| `RISK_MAX_SLIPPAGE_PCT` | 0.002 | Market orders refused above 0.2% slippage |

**What Pegasus does when the breaker trips (you must know this):** once the kill switch is on, all the account's open orders are cancelled (with a read-only key or no key, Pegasus cannot cancel or close, and the page says to do it on OKX), and every **opening or adding** order is refused. Closing orders still go through: reduce-only orders in net mode, orders opposite to the position in long/short mode (sell to close a long, buy to close a short), and the positions table's one-click market "Close". The daily loss breaker releases automatically at 00:00 UTC the next day; a manually switched kill switch does not. Closing and reopening the terminal does not release the breaker, and the day's loss keeps accumulating; releasing it by hand while the day's loss still exceeds the limit needs a second confirmation, after which the current equity becomes the new baseline (only for non-trading losses such as withdrawals). Conditional stop orders placed directly on OKX are not affected by the Pegasus breaker. The breaker exists to stop revenge trading, not to stop you exiting.

**When the formula and the risk limits conflict:**

- When the formula's notional exceeds the per-order cap, order at the cap, accept an actual risk below 0.75%, and log the actual risk. **Do not split it into two orders to get around the cap:** the per-order cap checks each order only, so splitting gets around it, but gaps are most likely right after a breakout from compression; the cap is protection, not an obstacle.
- Adds must pass the portfolio heat check, with heat recomputed at current stop prices.
- Round contracts down; if the minimum order size's loss at the stop exceeds the budget per trade, do not trade that instrument (see 2.2).

### 4.2 How to place orders

- **Entry:** once a cut's daily close (00:00 or 12:00 UTC) confirms a signal, within two hours of the close (00:00 to 02:00, or 12:00 to 14:00) place a limit order at that cut's close ± 0.1% (buys below, sells above), for the contracts the SIGNALS panel gives on that cut's row (half a unit with two cuts, a whole unit when `SIGNAL_PHASES` sets a single cut; do not halve it again yourself); if it has not filled after two hours, switch to market. In a low-frequency strategy a slightly worse entry does not matter; missing the trend is what is expensive. Avoid placing limit orders around 15:00 and 20:00 UTC (the US session handover, when the book is thinnest) and around 08:00 UTC on monthly option expiry days.
- **The order book is for execution only:** before ordering, look at the Book column of the SIGNALS panel. If the 20-level depth is less than half its usual size, widen the ATR stop multiple to 3 or reduce the size; use the bid/ask imbalance only to decide which side to rest a limit order on, never to judge direction.
- **Stops:** Pegasus submits the stop **together with the entry order**: enter the initial stop price in the order ticket's Stop (mark) field (the SIGNALS panel's Apply fills in the planned stop for that direction), and check the stop price and "Loss at stop" (the loss at the previewed size if filled at the trigger) in the preview. The order is sent with an OKX attached stop (`attachAlgoOrds`): **triggered on the mark price** (Pegasus explicitly sends `mark`; OKX's default is the last price), executed at market, and created by the exchange **after the entry order is fully filled**, with no need for Pegasus to be online. **There is no stop while partially filled:** per OKX's documentation, an attached stop is only created after the parent order is fully filled; while a limit entry is partially filled with the rest still resting, the filled part of the position has no stop protection at all, and the Stop column of the orders table marks this. If the order is cancelled with nothing filled, the stop is void with it. **The exchange may also fail to create the stop after a full fill:** for example when the mark has already passed the stop price at fill time (OKX error codes 51302 / 51304); the order then comes back with the reason (`Order.slFailReason`), and the terminal shows a sticky error "STOP-LOSS NOT CREATED", once per order. When you see it, that position has no stop: if the mark is still on the profitable side of the planned stop, immediately add one with add stop in the positions table's Stop column (mark-triggered, at market); if the mark has already passed the planned stop, exit at market immediately per "gaps and gap-through" below; do not place a stop that is already on the other side of the price. Only opening orders can carry a stop; the stop price must be on the losing side of both the order price and the current mark, or the server refuses the order. With two cuts, each lot carries its own stop. **Stop orders are managed in the terminal:** once the entry is fully filled, the stop is a conditional order on the exchange, listed in the Stops tab at the bottom (trigger price, trigger type, size, whether it has a matching position); the Stop column of the positions table shows each position's stop price and coverage: "no stop" means no stop, "covers X of Y ct" means only part is covered, "stops X ct > position Y ct" means the stop orders hold more contracts than the position (a lot has exited and its stop is still resting). The server reads this list from OKX: every 60 seconds with the account reconcile, and again 1 and 5 seconds after an order fills or is cancelled or a position changes; the tab shows the read time, and Refresh rereads immediately; changes made directly on OKX can take up to a minute to appear. So (1) once the 20-day channel exit passes the initial stop, enter the channel level in the New stop field of that stop order in the Stops tab and click Move; only moves in the favourable direction are allowed (moving it the unfavourable way asks for confirmation first). Only the trigger price changes, not the trigger type or the size; for a mark-triggered stop, the new trigger must be on the losing side of the current mark, or the server refuses; (2) in each close routine, check the positions table's Stop column: every position has a stop price and none of the three marks above; log the order id (algoId) and the cut it belongs to; (3) **add a stop to any position without one immediately:** orders filled without a Stop field, positions opened directly on OKX, and positions whose "stop-loss not created" alert appeared are marked "no stop" in the positions table's Stop column, with an add stop button next to it: click it and enter a trigger, and the terminal places a mark-triggered, market stop for the contracts not yet covered (a partly covered position likewise gets the missing part). The trigger must be on the losing side of the current mark; when the position is already fully covered, the server refuses another stop, so that stop contracts never exceed the position; (4) **cancel a lot's stop after that lot exits:** when a lot exits on the 20-day channel (or is reduced per 3.4), close only that lot's contracts: an order in the order ticket for exactly that lot's contracts (reduce-only in net mode, the closing side in long/short mode). **Do not use the positions table's "Close":** it closes the whole position on that side of the instrument at market, the other cut's lot included; "Close" is only for exiting the whole instrument, after which all its stop orders must be cancelled. After a lot is closed, its attached stop still holds that lot's filled size; the other cut's lot on the same instrument is still open, the position has not disappeared, and the stop remains live: if the mark later falls to its trigger, it closes the other lot's contracts at market with no rule calling for that exit. So in the same routine that closes a lot, cancel that lot's stop in the Stops tab (identify it by trigger and size, click Cancel); the positions table shows "stops X ct > position Y ct" until you do. A reduction is not a whole-lot exit: a stop order's size cannot be edited directly, so cancel that stop and place a new one for the remaining contracts with add stop in the positions table (the position has no stop between the cancel and the new order, so do both steps together). Once the whole position is closed, any stop in the Stops tab marked "no position" is a leftover; cancel them all. This is the only exception to "never remove a stop"; (5) **partially filled entries:** if a limit order has only partly filled when the two-hour window ends, cancel the remainder first, then check the positions table's Stop column: if a stop was created for the filled part it appears within seconds (OKX's documentation does not say whether cancelling after a partial fill creates a stop for the filled part; the terminal shows a sticky alert at that moment); if it shows "no stop", add one immediately with add stop; fill the remaining contracts with a new market order, which carries its own stop. An entry order still resting unfilled has a stop that is not yet a conditional order and does not appear in the Stops tab; to change it, cancel and re-place the order. The kill switch cancels only ordinary open orders, not stop orders already live. **On paper trading (`pnpm start --paper`), orders, positions and stops all live in Pegasus's own paper exchange; everything above is done in the terminal, with no OKX side.** **Before connecting a real OKX account, place a small order with a stop on OKX demo trading and confirm in the OKX app that the stop was created and that its trigger type is mark price; then move it once, cancel it once and add one with add stop once in the terminal, checking the result in the OKX app each time (these three operations have not yet been verified on the real exchange).** **A position without an exchange stop is a rule violation and must be closed at the next check.** The wide 2.5 ATR stop exists to avoid being shaken out by intraday noise; "look only once after each of the two closes" assumes the exchange is watching for you.
- **Gaps and gap-through:** a stop means "out here at the latest", not "out at this price guaranteed". A 15% to 40% day goes straight through 2.5 ATR (about 7.5%): a trade planned to lose 1R loses 2R to 4R, and two or three same-side positions together make 5% to 9% in a day. Therefore: (1) the risk per trade is the budget for a "normal trigger"; gap-through losses are absorbed by the headroom in portfolio heat, so the rule counting BTC and ETH on the same side × 1.5 may not be relaxed; (2) when the price is already far beyond the stop, exit at market immediately: do not wait for a bounce, do not move the stop, do not hold on because "it has already lost this much"; (3) in backtests, a stop must fill at "the real price after the trigger + slippage", never at the stop price.
- **Take-profit:** there is no fixed take-profit. The trend module exits on the 20-day channel trail.
- **Longs can be held in spot (optional, by hand):** total exposure is capped at half the equity, so longs do not need leverage at all, while a perpetual long pays funding for leverage it does not use. In the audit backtest the 35 longs made 91R gross and paid 32.5R of funding; funding while long with the trend runs about twice its all-period average, because trends are strongest exactly when funding is most expensive. The backtester's comparison (`pnpm backtest --long-venue spot`: longs pay no funding and spot fees of 0.1%): 6.4% a year vs 4.65%, Sharpe 0.94 vs 0.69. How: when a long signal fires, buy the coin amount of that SIGNALS row in spot on OKX, then place a spot conditional order as the stop; shorts (if turned on) still use perpetuals. Three things to know: (1) Pegasus is a perpetual terminal and does not see spot positions; its exposure limits, cap warnings and breaker do not include spot, so keep your own books for it; (2) spot conditional orders can only trigger on the last price, not the mark; (3) when funding is low the saving is small (BTC funding was about 5% and 3% a year in 2025 and 2026); it is worth most in bull markets, which is exactly when the system makes money. This is an option you execute by hand on OKX; Pegasus will not do it for you.
- **Margin mode:** cross, with each contract's leverage set to 3 (OKX sets leverage per contract and side; in cross margin it only decides how much margin is used; keep it in line with `RISK_MAX_LEVERAGE`; it is not a source of safety). At this framework's sizes (unit notional ≤ 10%, per instrument ≤ 30%), the liquidation distance is about 30% whether cross or isolated, about 4 times the 7.5% stop distance, so liquidation should not happen in normal conditions. Cross is chosen because it is simple, with no margin to allocate to each position; the price is that all positions share the whole account equity as collateral, so any one position out of control (a stop not executed, a cascade during an exchange outage) consumes the whole account, and BTC and ETH positions on the same side count in the same margin ratio at the mark on a crash day. That is why the portfolio heat cap and the 1.5 correlation factor exist, and why section 1.5 says to keep only the capital trading needs on the exchange.

### 4.3 The 15-minute routine after each close (twice a day)

Do it once at 00:00 UTC and once at 12:00 UTC, each time handling only the cut that just closed (the rows marked latest close in the SIGNALS panel) and the lots belonging to it. With `SIGNAL_PHASES` set to a single cut, do it once a day after that cut's close; the panel has no rows for the other cut, and each instrument has only one lot.

1. After the close (after 00:00 or 12:00 UTC), look at that cut's daily close: update the three regime indicators.
2. For each of that cut's lots, check the exit conditions and the stop; act immediately where needed, on that lot's contracts only (a closing order for that lot's contracts, not "Close", which would close the other lot too, see 4.2 (4)); once the lot has exited, cancel its stop in the Stops tab immediately (leave the other lot's stop alone). For lots still held, check in the positions table's Stop column that the stop is still there with the right size, and move it up in the Stops tab where needed; for lots that exited, confirm no stop is left over (marked "no position").
3. For each instrument, check that cut's entry conditions; where they hold, fill in the checklist and order the contracts on the panel's row (half a unit with two cuts), with the stop price in the order ticket's Stop (mark) field submitted with the order; once fully filled, check in the positions table's Stop column that the stop was created. If the terminal shows "stop-loss not created", follow 4.2: place one by hand immediately, or exit at market if the mark has passed the planned stop. If a limit order only partly fills, the filled part has no stop; follow 4.2 (5).
4. Record the day's funding.
5. Close the terminal. Do not watch during the day.

---

## 5. Validation and evaluation

**An unvalidated strategy is only a hypothesis.** The order:

1. **Backtest:** the repository has a backtester, `packages/backtest`: `pnpm backtest` runs the default configuration and `pnpm backtest --help` lists every flag. On every closed daily bar it calls the same function behind the SIGNALS panel (`buildSignalReport`), so rule changes are tested with the code that runs live; the defaults match this document's framework (two cuts, shorts off, the crisis rule with its OI condition, intraday trailing stops, the 30% per-instrument reduction); three things are not modelled: 3.1's "halve after 3 days of funding above 0.15%", 3.2's accumulated-funding review, and the portfolio heat cap, off by default. Data: OKX `history-candles` `1Dutc` and `12Hutc` (perpetual history starts in 2020-01, so the first decision is in 2020-04); OKX's OI history (starting only in 2024-02; earlier OI changes are unavailable and shock days count as crisis days; `--oi calm` and `--oi none` show the effect of that assumption); funding approximated by Binance's full history for the same instrument (OKX's `funding-rate-history` keeps only about 3 months). The timing rules are in the header of `packages/backtest/src/engine.ts`, each pinned by a test: a cut's decision is made at its daily close and **fills at the open of that cut's next daily bar**, never at the signal bar's close (that would be look-ahead bias); stops rest on the exchange and exit when touched within a bar, filling at the worse of the open and the stop price (a gap-through fills at the open); at any moment all exits and reductions are processed first, then the limits for new entries are checked. Fees are charged on filled notional: entries and channel exits 0.05% fee plus 0.05% slippage, stop exits 0.05% plus 0.15%; funding is deducted at each settlement on the notional held at that moment, and the report gives equity curves both with and without funding. At the portfolio level the defaults enforce 3.4's at most 3 instruments, 50% total exposure and 30% per-instrument reduction; the heat cap is turned on with `--heat-cap`. The output: every trade (R, exit reason, funding), R statistics by year / side / cut, the two largest trades and the total without them, the number of trades losing more than 1.5R, the portfolio's annual return / volatility / Sharpe / maximum drawdown / exposure, and a regression on an equal-weight spot basket (alpha, beta). One default run on BTC and ETH takes about two minutes. Its results were reconciled trade by trade with another implementation written independently during the audit: under the same rules, 65 of 66 trades match exactly in entry and exit dates, exit reason and gross R; the remaining one differs only in which notional the exit fee is charged on.
2. **Parameter robustness:** change 55 days to 40 to 80, 20 days to 10 to 30, the ATR multiple to 2 to 4, and check that results change smoothly. A good system makes money across a region of parameters; one that makes money at a single point is overfitted. The grid: `pnpm backtest --sweep entry=40:80:10,exit=10:30:5,atr=2:4:0.5`. Test filters one at a time, registering each before testing: the range filter (efficiency ratio thresholds 0.1 to 0.4), the funding gate, the OI crowding reduction, an ETF-flow tilt, a second speed (test the fast side first, see section 8). A 300-trade backtest supports at most 2 to 3 filters (`docs/edge-research-en.md`, section 5).
3. **Out of sample:** set parameters on 2019 to 2022, validate from 2023 on.
4. **Paper trading:** Pegasus's paper trading (`pnpm start --paper`: OKX live market data, a local simulated account, no API key needed, see the README) or OKX demo trading, for at least 3 months. Paper trading fills on the real order book and settles funding at OKX's actual rates, and time the program was off is replayed from historical candles for stops and resting orders at the next start; it does not simulate liquidation or queues, and a resting limit counts as fully filled once the price reaches it, slightly more optimistic than reality. No minimum trade count (the 55-day breakout on BTC+ETH usually gives only 6 to 12 trades a year, often only 1 or 2 in two months). What is validated is the daily routine, ordering, exchange-side stops, the log and funding bookkeeping, not the P&L; it passes only with zero execution errors. If there are no signals in the period, do at least one paper drill a week on a historical date (the whole flow from signal to sizing, placing the stop and writing the log).
5. **Small live capital:** 20% of the planned capital, for 6 months or 6 trades (whichever comes first), again judged on error-free execution.
6. **Full size:** the conditions are process compliance (violations + missed signals < 5%) and execution tracking error within bounds, not live profit.

**Statistical reality:** module A produces only about 6 to 12 trades a year on BTC and ETH, so 100 live trades take 8 to 15 years; and a trend system's per-trade R has a standard deviation of about 2 to 3R, so after 100 trades the standard error of the expected value is still 0.2 to 0.3R, unable to tell 0.3R from 0. Live samples will never prove the system on their own; statistical tests can only be done in backtests: extend BTC daily bars back to 2014 (using spot history) and ETH to 2017, then test the same 55/20 rules across 8 to 10 of the most liquid coins, aiming for 300+ trades in total. Paper and live trading answer one question only: can you execute the rules? Cross-coin tests must use the coin list "as of the time", not today's top ten: the audit tried the same rules on the 42 perpetual swaps listed before 2021 and still trading; long breakouts were positive overall (548 trades, average +0.82R), but these older coins' longs in 2024 to 2026 were −0.22R (227 trades), and shorts were near zero overall (clearly negative in the 2020 to 2021 bull market); and the list itself already excludes delisted coins, so the result is optimistic.

**Execution tracking error:** compare each live trade's R with the paper R the same signal gets under the backtest rules; the rolling 10-trade average absolute difference must be < 0.15R. Above that, slippage, funding or execution discipline has gone wrong, and that is the question live trading actually has to answer.

**A missed signal is a violation:** every signal that fired but was not executed is recorded as a violation, with its paper result in the log. The most common failure of trend systems is not too many stop-outs, but missing the one big move after a losing streak.

**Evaluation metrics** (the pass lines apply to backtests; the live criterion is "whether the live R series falls within the normal range of the backtest's R distribution": draw, with replacement, as many trades as the live record from the backtest's R series, 1000 times; only if the live cumulative R is below the 10th percentile of those 1000 results is the system considered possibly broken; otherwise check only the execution and do not change the system; `pnpm backtest --live-r live.json` gives this percentile directly. This is the **primary** test of whether the system still works):

| Metric | Pass line |
| --- | --- |
| Expected value (per trade / initial risk) | > 0.3 R |
| Profit factor (gross profit ÷ gross loss) | > 1.4 |
| Maximum drawdown | < 25% (backtested at 0.5% risk per trade; above it, cut the size and retest; do not loosen the line) |
| MAR (annual return ÷ maximum drawdown) | > 0.5, both from actual backtest or live values |
| Violations + missed signals | < 5% |

Each evaluation also looks at two comparisons, both given directly by the backtester: (1) **the total without the two largest trades**: if it is near zero, the result is just waiting for the next big move; (2) **the benchmark "spot buy-and-hold at the same average exposure, the rest in cash"**: whatever does not beat it is not alpha. The current measurements are in 3.1: +57.5R without the two largest trades, and alpha against the benchmark not statistically significant.

**When to change the system:** only at the quarterly evaluation, one variable at a time, and only with backtest support; a quarter's 1 to 3 live trades are not by themselves a reason to change a parameter.

**When to stop** (in R, so it scales with position size; the stop lines must lie beyond the backtest's maximum drawdown, or you will stop the system in its normal worst case):

- When the drawdown in R reaches 1 times the backtest's maximum drawdown: pause for two weeks, reread this document and the trade log, and check trade by trade that the rules were followed.
- At 1.5 times the backtest's maximum drawdown (or 30% absolute, whichever is smaller): stop live trading and go back to paper to revalidate.
- Defaults before the backtest is done: pause for two weeks at a net loss of 12R, stop live trading at 18R (about 9% and 13.5% at 0.75% risk per trade). Here R is the R of a **whole unit** (0.75% of equity). With two cuts, the log and the backtester count R per lot, one lot's 1R being 0.375% of equity, so two lots' R make one unit's R: when comparing with these lines, divide the lots' cumulative R by 2, or equivalently, the lines are 24R and 36R in per-lot R. Comparing per-lot R directly with 12R would stop you when equity has fallen only about 4.5%. With a single cut both measures are the same.
- These two lines are only the last insurance, not the test of whether the system has failed: the audit's simulation shows that a zero-edge system (one cut, a whole unit per trade, R being the unit's R) reaches a 12R drawdown within 2 years with a probability of only 0.6% (a median of 79 trades, about 9 years), and 18R within 5 years with 2.6%. For the same zero-edge system, the bootstrap test above identifies it after 16 trades with a probability of 38%, so it is the primary test.
- If the backtest's maximum drawdown itself exceeds 20%, do not raise the stop lines; cut the risk per trade to 0.5% and backtest again.

---

## 6. Operating manual and prohibitions

### 6.1 Entry checklist

Before each entry, confirm one by one:

- [ ] The signal fired after a daily close (the 00:00 or 12:00 UTC cut, the panel's row that just closed), not intraday
- [ ] The contracts are those on the panel's row for this cut (half a unit with two cuts, a whole unit when `SIGNAL_PHASES` sets a single cut), and this cut has no position on this instrument yet; the log names the cut
- [ ] The market regime allows this module to open
- [ ] The funding filter passes (normalised to 8h)
- [ ] The stop price, stop distance and size were computed by the formula with the notional cap applied (`/api/signals` or the terminal's SIGNALS panel), the minimum order size's loss is within budget, and Pegasus's previewed risk checks pass
- [ ] Portfolio heat including this trade ≤ 2.5% (at current stop prices, correlated × 1.5)
- [ ] The log is written: module, reason, stop, exit rule, expected funding
- [ ] After the entry fully filled, the exchange-side stop exists (mark-triggered, reduce-only) and its order id is logged; a partial fill was handled per 4.2 (5); the terminal shows no "stop-loss not created" alert, or if it did, a stop was added by hand or the position exited at market (4.2)
- [ ] The stops of lots already exited on this instrument are cancelled (Stops tab): the remaining stop orders belong only to lots still held, their sizes sum to the position's contracts, and the positions table's Stop column shows no mark

### 6.2 Prohibitions

1. Never add to a losing position.
2. Never remove or loosen a stop. A lot already closed must have its stop cancelled (4.2); that is not removing a stop; for any lot still held, its stop may not be cancelled.
3. Never close intraday because it "looks like a reversal".
4. Never raise the risk per trade after a winning streak.
5. Never raise the risk per trade after a losing streak to "win it back".
6. Never trade a breakout without a confirmed daily close.
7. Never open a new position within two hours before a major macro event (an FOMC decision, CPI).
8. Never use the high leverage the exchange offers. Leverage is the output of the sizing formula, not an input.
9. Never change an existing position because of anyone's opinion, including this document's author.
10. On a day the breaker trips, open nothing and add nothing, and do not release the kill switch to open a position; but stops and rule exits must still be executed (closing orders, the "Close" button and exchange-side stops are not affected by the breaker).
11. Never miss a signal. A signal that fired and was not executed is booked like a rule violation.

### 6.3 Psychology

You will go through: 8 to 12 stop-outs in a row (normal for a trend system), watching half the profit given back before the channel exit (also normal, the price of holding big trends), and six months of slow bleeding in a range. Each will make you want to change the system. The only legitimate time to change it is the quarterly evaluation, and the only legitimate basis is backtest data.

Divide each trade's P&L by its initial risk: keep the books in R, not in money. With two cuts, "each trade" means each cut's lot, divided by that lot's own initial risk (the distance from entry to initial stop × that lot's contracts); the backtester's R statistics, `--live-r` and the execution tracking error all use this measure. Only the two stop lines of section 5 count in whole-unit R, with the conversion given there. A +3R trade and a −1R trade say far more than their amounts.

---

## 7. Reading path

Read in order, comparing each with this document:

1. ***The Complete TurtleTrader* / *Way of the Turtle*, Curtis Faith:** a complete trend-following system and its psychology; the direct source of module A.
2. ***Trading Risk*, Kenneth Grant:** sizing, portfolio heat, drawdown management; how professional risk managers think.
3. ***Market Wizards*, Jack Schwager:** interviews with top traders of every style; note how they talk about risk rather than prediction.
4. ***Trend Following*, Michael Covel:** the historical evidence and philosophy of trend following.
5. **The papers *Time Series Momentum* (Moskowitz, Ooi, Pedersen 2012)** and ***A Century of Evidence on Trend-Following Investing* (Hurst, Ooi, Pedersen 2017):** why the trend premium exists across assets and across a century.
6. **The paper *Risks and Returns of Cryptocurrency* (Liu, Tsyvinski, Review of Financial Studies 2021):** crypto returns are largely unrelated to traditional risk factors of stocks, currencies and commodities, but are predicted by time-series momentum and investor attention; and ***Common Risk Factors in Cryptocurrency* (Liu, Tsyvinski, Wu, Journal of Finance 2022):** crypto's three-factor structure (market, size, momentum), momentum being the most significant.
7. ***Expected Returns*, Antti Ilmanen:** the full landscape of risk premia; understanding which kind of money you are actually earning.
8. ***Fortune's Formula*, William Poundstone:** the story of Kelly and why nobody uses full Kelly. After reading it, do not raise the risk per trade above 1%.
9. ***Adaptive Markets*, Andrew Lo:** market efficiency is dynamic and edges decay; why evaluation never stops.

Data sources: Coinglass (OI, liquidations, cross-exchange funding), OKX's `open-interest`, `funding-rate-history` (last 3 months only) and `liquidation-orders` endpoints; for multi-year funding history, Binance / Bybit endpoints or data vendors.

---

## 8. Features Pegasus needed in its second phase

In order of this framework's needs:

1. **The remaining stop operations:** the terminal can already list, move and cancel stops, and add one to a position without (the Stops tab and the positions table's Stop column, see 4.2). Still missing: editing a stop's size directly (today it is cancel then re-place), editing the stop attached to an unfilled entry order (today it is cancel and re-place the order), and take-profit orders. Before connecting a real OKX account, verify placing, moving and cancelling once each on OKX demo trading as described at the end of 4.2; then try once a limit order cancelled after a partial fill and once a position closed by hand, and note what happens to the stop (OKX's documentation does not say for these two cases).
2. **Position calculator:** enter a stop price and get the contracts automatically from the risk per trade, the notional cap, portfolio heat and the loss per contract, with a preview.
3. **Spot longs:** let the terminal place spot orders and count spot positions in the exposure limits (the optional approach of 4.2 can only be done by hand on OKX today).
4. **Trade journal:** each trade tied to its module, cut, reason, checklist, exchange stop order id and R result; weekly reports generated automatically; missed signals recorded.
5. **Funding ledger:** the actual funding cost accumulated per position.
6. **A second speed:** the original plan was a slow set with 250-day breakouts / 100-day exits. The audit tried four speeds (20/10, 55/20, 120/40, 250/100), with Sharpe ratios of 0.86, 0.49, 0.39 and 0.26: the slow one worst, the fast one best. Picking one of four risks overfitting and can only indicate a direction; to add a second speed, first register the fast side (20/10) as a hypothesis and test it with `pnpm backtest --entry-channel 20 --exit-channel 10` and the parameter grid, one variable at a time.

Done: closing orders allowed while the breaker is on (reduce-only in net mode, the closing side in long/short mode); the signals panel (two cuts, shock days and OI, the short switch); stops attached to entry orders; listing, moving, cancelling and adding stops (the Stops tab, the positions table's Stop column); paper trading (OKX live market data plus a local simulated account, `pnpm start --paper`); a warning when a position exceeds the per-instrument cap; the backtester (`pnpm backtest`, see section 5).

---

## 9. The one-sentence version

On daily bars, trade only long 55-day breakouts on BTC and ETH (shorts off by default), with a 2.5 ATR stop (resting on the exchange with the entry) trailed up along the 20-day channel, risking only 0.75% of equity per trade with a notional of at most 10% of equity and total exposure at most half the equity; stay off an extremely crowded side, never catch the knife after a cascade, look only after each of the two daily closes at 00:00 and 12:00 UTC and take half a unit at each (with a single cut, look once a day and take a whole unit), evaluate only once a quarter and only with data, and never break the prohibitions.

That is all. It is not glamorous, but it is one of the few ways that can really let an individual of moderate means survive and profit in perpetual swaps over the long run.
