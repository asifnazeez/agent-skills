# TradeGuard — Full: Improvement Spec

## Context

Pine Script v5 overlay indicator for TradingView. Targets US equity options traders on 1–5 minute charts during regular session (09:30–16:00 ET). Signals BUY CALL / BUY PUT based on EMA alignment, volume confirmation, key price levels, and multi-timeframe confluence. Users trade 0DTE and weekly options.

**Do not change:** EMA defaults (13/48/200), state machine integer IDs (1–13), zone depth cap of 5, all three `max_*_count=500` limits, Saty volume formula concept (only fix the zero-division guard).

---

## Section 1 — Bugs

### BUG 1 — Division by zero on doji / halted bars (Critical)

**Location:** Saty Volume block

```pine
// BROKEN — when high == low, denominator is 0; buy_volume becomes na,
// silently disabling all volume-gated entry signals for that bar
buy_volume  = volume * (close - low)  / (high - low)
sell_volume = volume * (high - close) / (high - low)

// FIXED
_hlRange    = high - low
buy_volume  = _hlRange > 0 ? volume * (close - low)  / _hlRange : volume * 0.5
sell_volume = _hlRange > 0 ? volume * (high - close) / _hlRange : volume * 0.5
```

Also guard the downstream `buyers_winning` assignment:

```pine
buyers_winning = na(buy_volume) ? na : buy_volume >= sell_volume
```

---

### BUG 2 — Wrong variable in demand zone pruning (Critical)

**Location:** Supply & Demand Zones block — demand box pruning

```pine
// BROKEN — demandZoneBottom is a float, not a box[]; array never pruned,
// grows to 500 entries, then all box drawing stops silently
if array.size(demandZoneBottom) > 5

// FIXED
if array.size(demandBoxes) > 5
```

---

### BUG 3 — `barsSinceTouch` resets on every bar (High)

**Location:** Exit Conditions block

```pine
// BROKEN — (close > fastEMA or close < fastEMA) is true on virtually every bar,
// so barsSinceTouch resets to 0 almost every bar; noBounce never fires
barsSinceTouch := (emaTouchedCall or emaTouchedPut) ? 1 :
                  (close > fastEMA or close < fastEMA) ? 0 :
                  barsSinceTouch + 1

// FIXED — only reset when price moves clearly away from EMA
_awayFromEMA   = close > fastEMA * 1.003 or close < fastEMA * 0.997
barsSinceTouch := (emaTouchedCall or emaTouchedPut) ? 1 :
                  _awayFromEMA ? 0 :
                  barsSinceTouch + 1
```

---

### BUG 4 — `stalled` / `timeStop` never fires on real price data (High)

**Location:** Exit Conditions block

```pine
// BROKEN — exact float equality almost never occurs on real instruments
stalled := close != close[1] ? 0 : stalled + 1

// FIXED — ATR-relative threshold; atrVal = ta.atr(14) already exists
stalled := math.abs(close - close[1]) < atrVal * 0.1 ? stalled + 1 : 0
```

---

### BUG 5 — Level-broken flags and EMA flags bleed across sessions (Medium)

**Location:** Inside the existing `if newDay` block — add these 6 lines

```pine
if newDay
    // ... existing newDay assignments ...
    pmhBroken    := false
    pmlBroken    := false
    pdhBroken    := false
    pdlBroken    := false
    emaBrokeDown := false
    emaBrokeUp   := false
```

---

### BUG 6 — ORB window off-by-one (Medium)

**Location:** ORB block

```pine
// BROKEN — at exactly orbMins minutes, bar is still inside orbWindow,
// so orbSet is set one bar late and the first breakout bar is missed
orbWindow = minsSinceOpen >= 0 and minsSinceOpen <= orbMins and isRegularSession

// FIXED
orbWindow = minsSinceOpen >= 0 and minsSinceOpen < orbMins and isRegularSession
```

---

### BUG 7 — `newDay` fires at UTC midnight, not EST midnight (Medium)

**Location:** Key Levels block

```pine
// BROKEN — on UTC-timezone charts, daily boundary triggers at 19:00 EST
// causing pdHigh/pdLow to update mid prior-evening session
newDay = ta.change(time("D")) != 0

// FIXED
newDay = ta.change(time("D", "0930-1600:23456", "America/New_York")) != 0
```

---

### BUG 8 — `minsSinceOpen` timezone mismatch (Medium)

**Location:** Session block

```pine
// BROKEN — timestamp() without timezone arg uses the chart's local timezone,
// which disagrees with hour/minute on non-EST charts
minsSinceOpen = (time - timestamp(year, month, dayofmonth, 9, 30, 0)) / 60000

// FIXED
minsSinceOpen = (time - timestamp("America/New_York", year, month, dayofmonth, 9, 30, 0)) / 60000
```

---

### BUG 9 — Retest and EMA-reclaim signals not gated by `inSession` (Medium)

**Location:** Entry Conditions block — `pmhRC`, `pdhRC`, `pmlRP`, `pdlRP`, `emaRC`, `emaRP`

Add `and inSession` to every retest and EMA-reclaim definition. Only `pullbackCall` / `pullbackPut` currently have this guard; level-retest signals can fire after 15:30 when `is0DTE` is false.

```pine
pmhRC = pmhBroken and bsPmh>0 and bsPmh<=10 and low<=pmHigh*1.0015  and close>=pmHigh and close>open and volConfirmedUp and inSession
pmlRP = pmlBroken and bsPml>0 and bsPml<=10 and high>=pmLow*0.9985  and close<=pmLow  and close<open and volConfirmedDn and inSession
pdhRC = pdhBroken and bsPdh>0 and bsPdh<=10 and low<=pdHigh*1.0015  and close>=pdHigh and close>open and volConfirmedUp and inSession
pdlRP = pdlBroken and bsPdl>0 and bsPdl<=10 and high>=pdLow*0.9985  and close<=pdLow  and close<open and volConfirmedDn and inSession
emaRC = emaBrokeDown and low<=fastEMA*1.002  and close>fastEMA and close>open and uptrend   and volConfirmedUp and inSession
emaRP = emaBrokeUp   and high>=fastEMA*0.998 and close<fastEMA and close<open and downtrend and volConfirmedDn and inSession
```

---

## Section 2 — Logic Fixes

### LOGIC 1 — `expiryStr` ternary order: `past2pm` must precede `mixedTF`

When both `mixedTF` and `past2pm` are true, the current chain surfaces "WAIT - TFs mixed" instead of "0DTE - last chance". Time-of-day urgency outranks TF disagreement after 2pm.

```pine
// REPLACE the entire expiryStr ternary chain with:
expiryStr = (chop15m or chop5m)                              ? "WAIT - HTF choppy"  :
            past2pm                                           ? "0DTE - last chance" :
            mixedTF                                           ? "WAIT - TFs mixed"   :
            (allBull and trendStrong15m)                      ? "LEAPS / Weekly"     :
            (allBear and trendStrong15m)                      ? "LEAPS / Weekly"     :
            ((bull5m and bull15m) or (bear5m and bear15m))   ? "Weekly preferred"   :
            (trendWeak15m and inSession)                      ? "0DTE only"          :
                                                                "Weekly preferred"
```

---

### LOGIC 2 — HTF chop check divides by `na` on first bars

**Location:** Higher Timeframe block

```pine
// REPLACE:
chop5m  = math.abs(fastEMA_5m  - slowEMA_5m)  / slowEMA_5m  * 100 < choppyThresh
chop15m = math.abs(fastEMA_15m - slowEMA_15m) / slowEMA_15m * 100 < choppyThresh

// WITH:
chop5m  = na(slowEMA_5m)  or math.abs(fastEMA_5m  - slowEMA_5m)  / slowEMA_5m  * 100 < choppyThresh
chop15m = na(slowEMA_15m) or math.abs(fastEMA_15m - slowEMA_15m) / slowEMA_15m * 100 < choppyThresh
```

---

### LOGIC 3 — Consecutive bar signal deduplication

Without this, a pullback that persists across 3 bars fires 3 triangles and 3 alerts.

Add immediately after `buyCall` / `buyPut` are declared:

```pine
var int _barsSinceCall = 999
var int _barsSincePut  = 999
_barsSinceCall := buyCall ? 0 : _barsSinceCall + 1
_barsSincePut  := buyPut  ? 0 : _barsSincePut  + 1
buyCall := buyCall and _barsSinceCall == 0 and _barsSincePut  > 3
buyPut  := buyPut  and _barsSincePut  == 0 and _barsSinceCall > 3
```

---

## Section 3 — Performance

### PERF 1 — Consolidate 8 `request.security` calls into 2 (High)

```pine
// REPLACE all 8 individual request.security calls with:
f_htf(len1, len2, len3) =>
    [ta.ema(close, len1), ta.ema(close, len2), ta.ema(close, len3), close]

[fastEMA_5m,  slowEMA_5m,  slow200_5m,  close_5m]  = request.security(syminfo.tickerid, "5",  f_htf(fastLen, slowLen, slowestLen))
[fastEMA_15m, slowEMA_15m, slow200_15m, close_15m] = request.security(syminfo.tickerid, "15", f_htf(fastLen, slowLen, slowestLen))
```

Reduces security call budget consumption by 75%.

---

### PERF 2 — Cache repeated `ta.stdev` call

```pine
// REPLACE:
bbUpper = bbBasis + 2.0 * ta.stdev(close, bbLength)
bbLower = bbBasis - 2.0 * ta.stdev(close, bbLength)

// WITH:
_bbStdev = ta.stdev(close, bbLength)
bbUpper  = bbBasis + 2.0 * _bbStdev
bbLower  = bbBasis - 2.0 * _bbStdev
```

---

### PERF 3 — Extend zone box right edge on each bar

Current boxes freeze their right edge at `bar_index+15` when drawn. Add after both zone creation blocks:

```pine
if array.size(supplyBoxes) > 0
    box.set_right(array.get(supplyBoxes, array.size(supplyBoxes) - 1), bar_index + 5)
if array.size(demandBoxes) > 0
    box.set_right(array.get(demandBoxes, array.size(demandBoxes) - 1), bar_index + 5)
```

---

## Section 4 — Missing Alert Conditions

Append these 13 `alertcondition` calls after the existing alert block:

```pine
alertcondition(orbHB,    "ORB Break Up",      "TradeGuard: ORB High broken. Watch for retest.")
alertcondition(orbLB,    "ORB Break Down",    "TradeGuard: ORB Low broken. Watch for retest.")
alertcondition(emaRC,    "EMA Reclaim Call",  "TradeGuard: EMA reclaimed bullish.")
alertcondition(emaRP,    "EMA Reclaim Put",   "TradeGuard: EMA reclaimed bearish.")
alertcondition(pmhRC,    "PMH Retest Call",   "TradeGuard: PMH retest CALL setup.")
alertcondition(pdhRC,    "PDH Retest Call",   "TradeGuard: PDH retest CALL setup.")
alertcondition(pmlRP,    "PML Retest Put",    "TradeGuard: PML retest PUT setup.")
alertcondition(pdlRP,    "PDL Retest Put",    "TradeGuard: PDL retest PUT setup.")
alertcondition(pmlBD,    "PML Break",         "TradeGuard: PML broken. Watch for retest.")
alertcondition(pdlBD,    "PDL Break",         "TradeGuard: PDL broken. Watch for retest.")
alertcondition(noBounce, "Bounce Failed",     "TradeGuard: EMA touch, no bounce. Consider exit.")
alertcondition(timeStop, "Stall Exit",        "TradeGuard: Price stalled. Consider exit.")
alertcondition(sqzOn,    "Squeeze Active",    "TradeGuard: BB/KC squeeze. Breakout incoming.")
```

---

## Section 5 — New Features

### FEATURE 1 — ATR-based stop loss levels plotted on chart

New inputs (add to Filters group):

```pine
showStops   = input.bool(true,  "Show ATR stops", group="Filters")
stopAtrMult = input.float(1.5,  "Stop ATR mult",  group="Filters", step=0.1)
```

Add after entry signal declarations:

```pine
_atrStop = ta.atr(14) * stopAtrMult
callStop = buyCall ? low  - _atrStop : na
putStop  = buyPut  ? high + _atrStop : na
plot(showStops ? callStop : na, "Call Stop", color=color.new(color.red, 40), style=plot.style_cross, linewidth=2)
plot(showStops ? putStop  : na, "Put Stop",  color=color.new(color.red, 40), style=plot.style_cross, linewidth=2)
```

---

### FEATURE 2 — Confluence score (0–5) in table

Add after all entry signal logic, before the table block:

```pine
_confUp    = (uptrend    ? 1 : 0) + (bull5m  ? 1 : 0) + (bull15m ? 1 : 0) + (volConfirmedUp ? 1 : 0) + (close > vwapVal ? 1 : 0)
_confDn    = (downtrend  ? 1 : 0) + (bear5m  ? 1 : 0) + (bear15m ? 1 : 0) + (volConfirmedDn ? 1 : 0) + (close < vwapVal ? 1 : 0)
_confScore = buyCall ? _confUp : buyPut ? _confDn : math.max(_confUp, _confDn)
_confCol   = _confScore >= 4 ? color.new(color.green, 10) : _confScore >= 3 ? color.new(color.orange, 10) : color.new(color.red, 10)
```

Add table row (update `table.new` row count from 14 → 17 to accommodate all new rows):

```pine
table.cell(tbl, 0, 14, "Confluence", text_color=color.new(color.gray, 20), text_size=size.small)
table.cell(tbl, 1, 14, str.tostring(_confScore) + "/5", text_color=_confCol, text_size=size.small)
```

---

### FEATURE 3 — ORB range size and midpoint

Add after ORB variable declarations:

```pine
_orbRange = (not na(orbHigh) and not na(orbLow)) ? orbHigh - orbLow : na
_orbMid   = (not na(orbHigh) and not na(orbLow)) ? (orbHigh + orbLow) / 2 : na
```

Plot the midpoint line (add near existing ORB line declarations):

```pine
plot(showORB and not na(_orbMid) ? _orbMid : na, "ORB Mid", color=color.new(color.aqua, 50), linewidth=1, style=plot.style_dashed)
```

Add table row:

```pine
table.cell(tbl, 0, 15, "ORB Range", text_color=color.new(color.gray, 20), text_size=size.small)
table.cell(tbl, 1, 15, not na(_orbRange) ? str.tostring(math.round(_orbRange, 2)) : "Building", text_color=color.new(color.aqua, 10), text_size=size.small)
```

---

### FEATURE 4 — Relative Volume (RVOL) in table

Add after `volAvg` declaration:

```pine
_rvolRatio = volume / volAvg
_rvolText  = str.tostring(math.round(_rvolRatio, 1)) + "x"
_rvolCol   = _rvolRatio >= 2.0 ? color.new(color.green, 10) : _rvolRatio >= 1.0 ? color.new(color.orange, 10) : color.new(color.red, 10)
```

Add table row:

```pine
table.cell(tbl, 0, 16, "RVOL",    text_color=color.new(color.gray, 20), text_size=size.small)
table.cell(tbl, 1, 16, _rvolText, text_color=_rvolCol, text_size=size.small)
```

---

### FEATURE 5 — Timeframe warning label

Add near the top of the script, after session declarations:

```pine
if barstate.isfirst and timeframe.in_seconds() > 300
    label.new(bar_index, close, "TradeGuard: Designed for 1-5m charts", style=label.style_label_right, color=color.new(color.red, 20), textcolor=color.white, size=size.normal)
```

---

## Section 6 — Implementation Order

Apply changes in this sequence to avoid breaking intermediate states:

| Step | Section | Change |
|------|---------|--------|
| 1 | BUG 2 | Fix `array.size(demandZoneBottom)` → `array.size(demandBoxes)` |
| 2 | BUG 1 | Fix `buy_volume` / `sell_volume` division by zero + `buyers_winning` na guard |
| 3 | BUG 4 | Fix `stalled` counter to use ATR threshold |
| 4 | BUG 3 | Fix `barsSinceTouch` condition |
| 5 | BUG 5 | Add flag resets inside `if newDay` block |
| 6 | BUG 6 | Change `orbWindow` `<=` to `<` |
| 7 | BUG 7 | Fix `ta.change(time("D"))` to use NY timezone session string |
| 8 | BUG 8 | Fix `timestamp()` to use `"America/New_York"` |
| 9 | BUG 9 | Add `and inSession` to all 6 retest / EMA-reclaim signals |
| 10 | LOGIC 1 | Reorder `expiryStr` ternary chain |
| 11 | LOGIC 2 | Guard HTF chop division by `na` |
| 12 | LOGIC 3 | Add signal deduplication vars after `buyCall`/`buyPut` |
| 13 | PERF 1 | Replace 8 `request.security` calls with 2 tuple calls |
| 14 | PERF 2 | Cache `ta.stdev` into `_bbStdev` |
| 15 | PERF 3 | Add `box.set_right` extension after zone blocks |
| 16 | Alerts | Append all 13 missing `alertcondition` calls |
| 17 | FEAT 1 | Add ATR stop inputs + `callStop`/`putStop` plots |
| 18 | FEAT 2 | Add confluence score vars + table row 14 |
| 19 | FEAT 3 | Add `_orbRange`/`_orbMid` vars + midpoint plot + table row 15 |
| 20 | FEAT 4 | Add `_rvolRatio` vars + table row 16; update `table.new` to 17 rows |
| 21 | FEAT 5 | Add timeframe warning label at `barstate.isfirst` |
