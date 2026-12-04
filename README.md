# Stoxxo — How the Trading Strategy Works

**Languages:** **English** · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ਪੰਜਾਬੀ](README.pa.md) · [தமிழ்](README.ta.md)

> This document explains **only the trading logic**: how a signal becomes an order, how risk is attached to it, and how the position is closed. It deliberately leaves out installation, licensing, updates and other internals.

**Tags used everywhere in this document**

| Tag | Meaning |
|---|---|
| **[E]** | **E**vidence — the name or value was found as literal text inside the shipped application (string analysis). |
| **[P]** | **P**ublished — part of the strategy set the vendor publishes under the Stoxxo name. |
| **[A]** | **A**ssumption — a reasonable default or interpretation, **not** proof from the app. Verify before trading. |

## About the author and this analysis

This analysis was written by an author who **regularly trades** Indian markets — cash equities, index and stock futures, and options — and who checked every statement against what the software itself exposes. The rule followed throughout: what the software shows is stated as fact and tagged **[E]**; what comes from trading experience is tagged **[A]** and called an assumption. Where there is no evidence, no certainty is pretended.

This document is educational. It is not investment advice, it promises no profit, and it is no substitute for your own testing.

---

## 1. In one paragraph

Stoxxo is a **bridge**, not an indicator engine. A strategy program (TradingView Pine, AmiBroker, MetaTrader, NinjaTrader, Excel, or the vendor's own signal service) decides **when** to buy or sell. Stoxxo takes that signal, turns it into a broker order with a **target, stop-loss, trailing stop, break-even and timeout** attached, sends it to the broker (Zerodha Kite Connect), watches it, and closes it when one of those exit rules fires. In short: **signal in → bracketed order → managed exit**.

Because the strategy maths runs outside the application, this document specifies the **strategy contract** (inputs, risk fields, exit rules) plus the standard definitions of the seven strategies published under the Stoxxo name.

---

## 2. The trade loop

```
  candles (3/5/10/15/30/60 min)  +  LTP / BID / ASK          [E]
                    │
                    ▼
        strategy decides direction & timing                   [P]
                    │  BUY / SELL + signal price + strategy tag
                    ▼
        order is created: MARKET | LIMIT | SL-M               [E]
        product: MIS (intraday) | NRML (carry)                [E]
        validity: DAY                                         [E]
                    │
                    ▼
        risk bracket attached at entry                        [E names, A behaviour]
        target · stop-loss · trailing SL · target trailing
        break-even · max slippage · spread guard · timeout
                    │
                    ▼
        position is monitored; whichever exit hits first wins
                    │
                    ▼
        exit: target | stop-loss | trail | timeout |
              square-off this strategy | square-off everything
```

**Step 0 — Data.** The bridge subscribes to market data and receives last price, bid and ask; it also works with 3, 5, 10, 15, 30 and 60-minute candles. **[E]**

**Step 1 — Signal.** The strategy watches a **closed** candle (important: acting on a forming candle causes repainting) and emits a direction plus a reference price. **[P][A]**

**Step 2 — Order.** The signal becomes a real broker order. Market orders take whatever price is available; limit orders wait; SL-M orders wait for a trigger. **[E]**

**Step 3 — Bracket.** At the moment of entry, the exit plan is fixed: how much profit is enough, how much loss is too much, and how the stop follows price. **[E names][A values]**

**Step 4 — Management.** The three exits (target, stop, time) are **OCO** — one-cancels-other. Only one can fire. Trailing moves the stop in the profitable direction only; break-even moves the stop to the entry price after a small profit. **[A]**

**Step 5 — Close.** Exit can also be forced: close everything for one strategy, or close every position for the user. **[E]**

---

## 3. The strategy set

These are the seven strategies published under the **Stoxxo** name and used as signal sources. The app carries their **contract**, not their maths. **[P]**

| # | Strategy | Core idea | Typical timeframe |
|---|---|---|---|
| 1 | **Super Trend** | Trend-following. ATR band flips with price. | 5–15 min |
| 2 | **PSAR Super Trend** | Parabolic SAR flip, confirmed by Super Trend direction. | 5–15 min |
| 3 | **Pivot Point Super Trend** | Pivot level break, filtered by Super Trend. | 15–60 min |
| 4 | **Moving Average Exponential** | Fast EMA crosses slow EMA. | 5–15 min |
| 5 | **Channel BreakOut** | Price escapes the recent high/low channel. | 15–60 min |
| 6 | **Stochastic Oscillator** | Momentum cross from oversold/overbought. | 3–10 min |
| 7 | **Volty Expan** | Volatility expansion + range breakout. | 5–15 min |

### 3.1 Super Trend

- **Indicator:** Average True Range (ATR) over *n* bars, multiplied by a factor, plotted above and below price. **[A: n = 10, factor = 3]**
- **Long:** the Super Trend line flips **below** price (close crosses up) while the trend was down. **[A]**
- **Short:** the line flips **above** price. **[A]**
- **Exit:** opposite flip, or the stop-loss — which is the Super Trend line itself, so the stop **trails automatically**. **[A]**
- **Why it suits the bridge:** one decision per bar, one stop level, natural trailing.

### 3.2 PSAR Super Trend

- **Indicator:** Parabolic SAR (step 0.02, maximum 0.2) combined with Super Trend direction. **[A]**
- **Long:** PSAR dots move **below** price **and** Super Trend is up. Both must agree — one is the trigger, the other the filter. **[A]**
- **Exit:** PSAR flip, or Super Trend flip, whichever comes first. **[A]**
- **Note:** two trend tools agreeing reduces whipsaws but delays entry.

### 3.3 Pivot Point Super Trend

- **Indicator:** classic pivot `P = (High + Low + Close) / 3` from the previous session, with `R1` and `S1`. **[A]**
- **Long:** price closes **above P** (aggressive) or **above R1** (conservative) with Super Trend up. **[A]**
- **Short:** mirror image below P / S1. **[A]**
- **Exit:** back to P, or Super Trend flip. **[A]**

### 3.4 Moving Average Exponential

- **Indicator:** two EMAs — fast and slow. **[A: 9 and 21]**
- **Long:** fast EMA crosses **above** slow EMA on a closed candle. **[A]**
- **Short:** fast crosses **below** slow. **[A]**
- **Exit:** opposite cross, or stop-loss. Works in trends, loses in sideways markets — hence the stop is essential. **[A]**

### 3.5 Channel BreakOut

- **Indicator:** Donchian channel — highest high and lowest low of the last *n* bars. **[A: n = 20]**
- **Long:** close **above** the upper channel (new *n*-bar high). **[A]**
- **Short:** close **below** the lower channel. **[A]**
- **Exit:** opposite channel, or an ATR-based trailing stop. **[A]**
- **Note:** breakouts need volume/volatility confirmation; otherwise false breaks are common.

### 3.6 Stochastic Oscillator

- **Indicator:** `%K` over 14 bars, smoothed to `%D` over 3. **[A]**
- **Long:** `%K` crosses **up** through `%D` while both are below 20 (oversold). **[A]**
- **Short:** `%K` crosses **down** through `%D` while both are above 80 (overbought). **[A]**
- **Exit:** opposite cross, the 50 level, or stop-loss. **[A]**
- **Warning:** in a strong trend the oscillator stays pinned; it is a **mean-reversion** tool, so do not fight a strong trend with it.

### 3.7 Volty Expan

- **Indicator:** volatility expansion — the current bar's range compared with ATR, plus a break of the previous bar's range. **[A: range > 1.5 × ATR(14)]**
- **Long:** range expands upward and price closes **above** the previous bar's high. **[A]**
- **Short:** mirror image below the previous bar's low. **[A]**
- **Exit:** tight stop at the breakout bar's low/high, then trail; target can be a multiple of the entry risk (1R–2R). **[A]**

---

## 4. Relevance — where each strategy works, and where it does not

All seven are **directional, single-instrument, closed-candle** rules. That one sentence explains most of their fit: they need a market that keeps moving one way long enough to pay for the stop, and they say nothing about volatility, premium, correlation or margin.

Everything in this section is trading judgement, tagged **[A]** — it comes from using these tools in live markets, not from the software.

### 4.1 By market condition

| Condition | What the seven do | Verdict |
|---|---|---|
| Strong trend (day or week) | Super Trend, PSAR Super Trend, Pivot Point Super Trend and EMA all align with it | ✅ their best case |
| Quiet range | trend tools flip repeatedly and bleed the stop; Stochastic is the only one built for this | ⚠️ Stochastic only, small size |
| Volatility expanding out of a squeeze | Channel BreakOut and Volty Expan fire early, while the move is still young | ✅ for **buying** options or futures |
| Volatility collapsing / theta decay | none of them measures implied volatility or time value | ❌ no strategy here |
| Event days (results, budget, expiry) | stops gap through the level; ATR-based stops lag reality | ❌ stand aside |

### 4.2 By instrument

| Instrument | Which strategies fit | Why |
|---|---|---|
| Index futures (NIFTY, BANKNIFTY) | all except Stochastic | trends are cleaner and costs are low; `MIS` intraday or `NRML` carry |
| Stock futures | Super Trend, EMA, Channel BreakOut | liquidity varies by name; keep `MaxLTPDifference` tight |
| Cash equity, delivery | EMA and Super Trend on daily candles | slow, and overnight gaps sit inside the stop |
| **Option buying** | Channel BreakOut, Volty Expan, Super Trend | long gamma matches expansion and trend; loss is capped at premium |
| **Option selling** | ❌ none as a strategy; four of them only as a directional filter | needs IV, greeks, SPAN margin, hedges and adjustments — all absent |
| Multi-leg spreads, straddles, condors | ❌ none | the bridge places one order per message; no atomic multi-leg, no margin benefit |

### 4.3 Strategy by strategy

| Strategy | Use it for | Do not use it for | Why |
|---|---|---|---|
| Super Trend | trend following on futures; a regime filter for put selling | range markets, expiry-day scalps | flips repeatedly without a trend; its stop is the band, so it needs range to breathe |
| PSAR Super Trend | confirming a trend that already exists; trailing an option-buying trade | catching the first move | confirmation arrives late; two filters mean fewer, later entries |
| Pivot Point Super Trend | intraday levels; a weekly strike reference for sellers | fast 3–5 minute trading | pivots are session statistics, not intraday triggers |
| EMA cross | slow swing on 60 minute or daily; regime filter | choppy 3–5 minute charts | crossovers lag and whipsaw in sideways markets |
| Channel BreakOut | buying options ahead of expansion; futures breakouts | selling premium | it detects expansion — the worst regime for a short option |
| Stochastic | range trading; timing entries inside a range | strong trends | pins at 0 or 100 in a trend, and mean reversion fights momentum |
| Volty Expan | buying options or strangles before a move; intraday momentum | any short-volatility position | it fires exactly when a seller's position starts to hurt |

### 4.4 The "selling options with Stoxxo" claim

The bridge can place the sell orders: `NRML`, CE or PE, a per-leg `StopLoss`, and `SquareOffStrategy` as a kill switch. What it cannot do is decide the trade.

None of the seven strategies is a premium-selling strategy. Four are direction filters, one is mean reversion, two are long-volatility triggers. A seller still needs implied-volatility rank, delta-based strike selection, SPAN margin, hedge construction, adjustment ladders and rollover rules — not one of which appears in the software's vocabulary.

Practical reading: use Super Trend or EMA as a **filter** ("sell puts only while the trend is up"), never as the reason to sell. And note that `MIS` is squared off by the broker near 15:20 IST, so a short option meant to decay overnight must be placed as `NRML`. **[A]**


## 5. The risk fields (what the bracket is made of)

Every one of these names appears as literal text in the shipped interface definition, so the **fields exist**; their exact arithmetic is the platform's, not the app's. **[E names][A behaviour]**

| Field (exact string) **[E]** | Meaning | How it is used **[A]** |
|---|---|---|
| `Target` / `ProfitValue` | Profit exit | Exit when P&L reaches this value; cancels the stop (OCO). |
| `StopLoss` / `StoplossValue` | Loss exit | Exit when loss reaches this value; cancels the target. |
| `TrailingStoploss` / `SLTrailingValue` | Stop that follows price | Once price moves favourably, the stop is pulled closer, never loosened. |
| `TgtTrailingValue` | Target that follows price | Lets a winning trade run past its first target. |
| `BreakEvenPoint` | Risk-free switch | After this much profit, the stop moves to the entry price. |
| `SignalLTP` | Price the signal saw | Reference for slippage; the fill should be near it. |
| `MaxLTPDifference` | Slippage limit | Reject the entry if price has moved too far from `SignalLTP`. |
| `PriceSpread` / `TriggerSpread` | Spread guard | Skip the trade if bid-ask spread (or trigger spread) is too wide. |
| `CancelIfNotCompleteInSeconds` | Order timeout | If a limit/SL order has not filled in time, cancel it. |
| `StrategyTag` / `StrategyID` | Grouping | All legs of one strategy share a tag, so they can be squared off together. |
| `ScheduleTime` | Delayed entry | Place the order at a chosen time instead of immediately. |
| `SquareOff` / `SquareOffStrategy` / `SquareOffAll` | Forced exit | Close one user's position, one strategy's positions, or everything. |
| `MTM` | Mark-to-market | Running profit/loss used by the exit and risk logic. |

Exit priority: **whichever of target / stop / timeout happens first** closes the trade; the others are cancelled. **[A]**

---

## 6. Instruments, sessions and order types

| Item | Values carried by the app **[E]** |
|---|---|
| Candle intervals | `3minute`, `5minute`, `10minute`, `15minute`, `30minute`, `60minute` |
| Order types | `MARKET`, `LIMIT`, `SL-M` |
| Product types | `MIS` (intraday), `NRML` (carry forward) |
| Validity | `DAY` |
| Session flags | `regular`, `overnight` |
| Order states | `COMPLETE`, `CANCELLED`, `REJECTED`, `triggered`, `expired` |

**Intraday rule of thumb [A]:** with `MIS`, everything must be flat before the market closes (the broker auto-squares off around 15:20 IST). If a strategy is meant to hold overnight it must use `NRML` and carry a stop that survives the gap.

---

## 7. Worked example

> **BUY RELIANCE, 5-minute Super Trend flip.** **[A — illustrative numbers]**

1. 10:15 candle closes above the Super Trend line → signal `BUY`, `SignalLTP = 2,951.20`, tag `ST-REL-5m`.
2. Entry is `MARKET` (or `LIMIT 2,951.50` with `CancelIfNotCompleteInSeconds = 30`).
3. Slippage guard: `MaxLTPDifference = 0.25 %` → if price is already above ~2,958.60, skip the trade.
4. Risk plan on 250 shares:
   - `Target` 2,975 → +₹5,950
   - `StopLoss` 2,938 → −₹3,300
   - `TrailingStoploss` 0.5 % → stop follows price upward
   - `BreakEvenPoint` +0.4 % → at ~2,963 the stop moves to 2,951.20
5. Price rises to 2,982 → target hits, position closes, stop is cancelled.
6. If instead price falls to 2,938 first → stop hits, target is cancelled.
7. At 15:20 IST, `SquareOffAll` closes anything still open. **[A]**

Result: fixed risk per trade, defined reward, and no position left unmanaged — that is the whole point of the design.

---

## 8. Assumptions (read this before using anything above)

1. **The application contains no indicator maths.** It routes orders and prices; the strategy runs in TradingView/AmiBroker/MT/NinjaTrader or the vendor's signal service. **[E]**
2. **All numeric parameters are defaults, not recovered values.** ATR length, multipliers, EMA periods, Donchian length, Stochastic settings, breakout thresholds — none of these constants appear in the app. They are marked **[A]** and must be tuned and tested.
3. **Bracket behaviour is assumed to be server/broker-side.** The app carries the field *names*; the arithmetic (how trailing steps, when break-even triggers, how OCO is enforced) was not observed directly.
4. **Exit priority is OCO.** Target, stop and timeout are mutually exclusive. If two would fire on the same tick, assume the more conservative (stop) wins.
5. **Signals are evaluated on closed candles.** Anything else repaints and cannot be back-tested honestly.
6. **One strategy tag = one unit of risk.** Square-off by `StrategyID` assumes all legs of a strategy are tagged consistently.
7. **Costs are ignored above.** Brokerage, STT, exchange charges, GST, stamp duty and slippage all reduce the edge; a 0.1 % move is not a 0.1 % profit.
8. **No claim of profitability.** These are mechanical rules, not advice, and the sample parameters are untested starting points.

---

## 9. How this was gathered (string analysis)

Method: **static string analysis** — reading the literal text that the published application and its interface library carry (identifier names, UI labels, protocol fields). No debugger, no execution, no strategy source code, and no attempt to recover compiled logic. Strings tell you *what vocabulary the program speaks*; they do not tell you the numbers behind it.

| What was read | Representative strings | What it proves |
|---|---|---|
| Timeframe vocabulary in the app | `3minute` `5minute` `10minute` `15minute` `30minute` `60minute` | The strategy layer is candle-based, multi-timeframe. |
| Order serialiser | `\|OrderTargetPrice = ` `\|OrderTrailingPrice = ` | Target and trailing price travel with the order — a bracket, not a bare order. |
| Order vocabulary | `MARKET` `LIMIT` `SL-M` `MIS` `NRML` `DAY` `regular` `overnight` | Execution modes available to a strategy. |
| Interface definitions in the companion library | `MappedOrder` `PlaceOrder` `ModifyOrder` `SquareOff` `SquareOffStrategy` `SquareOffAll` `MTM` `SignalLTP` `Target` `StopLoss` `TrailingStoploss` `ProfitValue` `StoplossValue` `SLTrailingValue` `TgtTrailingValue` `BreakEvenPoint` `MaxLTPDifference` `PriceSpread` `TriggerSpread` `CancelIfNotCompleteInSeconds` `StrategyTag` `StrategyID` `ScheduleTime` | The full risk/exit vocabulary a strategy can use. |
| Market-data endpoints | `https://api.kite.trade` `https://kite.trade/connect/login` `wss://ws.kite.trade/` | Prices and orders come from Kite Connect; ticks from its WebSocket. |
| Strategy names | published as *Stoxxo STD …* strategy pages by the vendor | The seven strategy families listed in §3. |

**Why this method is honest:** a name like `BreakEvenPoint` proves the feature exists, not that it triggers at 0.4 %. A timeframe string proves candles, not which period a given strategy uses. Everything above the level of "the field exists" is labelled **[A]** for exactly this reason.

---

## 10. What this document cannot tell you

- The **numbers**: ATR length/multiplier, EMA periods, thresholds, trailing step, break-even trigger.
- **Which** of the seven strategies a given user is running (that is configuration, not code).
- Whether the bracket is enforced by the broker, by a server, or emulated by the bridge.
- Whether any of it is **profitable** — that requires back-testing with costs, and forward-testing on paper.

---

## 11. Glossary

| Term | Plain meaning |
|---|---|
| **Bracket order** | An entry with a profit target and a stop-loss attached; one cancels the other. |
| **Stop-loss (SL)** | The price at which a losing trade is closed. |
| **Trailing stop** | A stop that follows price in the profitable direction and never moves back. |
| **Break-even** | Moving the stop to the entry price so the trade can no longer lose. |
| **OCO** | One-Cancels-Other: only one of the attached exits can execute. |
| **MIS / NRML** | Intraday product (auto squared off) / carry-forward product. |
| **SL-M** | Stop-loss market order: becomes a market order once the trigger is hit. |
| **MTM** | Mark-to-market: unrealised profit or loss right now. |
| **Slippage** | Difference between the signal price and the actual fill. |
| **Repaint** | A signal that changes while the candle is still forming. |

---

*English is the authoritative version of this document. Translations: [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ਪੰਜਾਬੀ](README.pa.md) · [தமிழ்](README.ta.md).*
