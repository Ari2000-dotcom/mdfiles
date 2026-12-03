# Strategy: SL and Target Logic (short options, 1-min candles)

Applies to every short option leg. Prices in the parquet lake are stored in paise, so divide by 100.

## Parameters (the user sets these)

| Name | Meaning | Example |
|---|---|---|
| `sl_pct` | Stop loss as % above entry | 50 |
| `tgt_pct` | Target as % below entry | 50 |
| `sl_slippage` | Extra ₹ paid on an SL exit (0 = none) | 0.5 |
| `tgt_slippage` | Extra ₹ paid on a target exit (0 = none) | 0.5 |

## Entry

- Entry price = **close of the previous candle**. For a 9:20 entry, use the close of the 09:19 candle (the price at 9:19:59).
- Start checking SL and target from the **next candle** (09:20). Never check the entry candle's own high or low.

## Stop loss (candle high)

1. `sl_price = entry × (1 + sl_pct / 100)`
2. The SL is hit when **candle high ≥ sl_price**.
3. Exit price = `sl_price + sl_slippage`, but never above the candle high.
4. If the candle **opens at or above** `sl_price` (gap), exit at `open + sl_slippage`, capped at the high.

## Target (candle low)

1. `tgt_price = entry × (1 − tgt_pct / 100)`
2. The target is hit when **candle low ≤ tgt_price**.
3. Exit price = `tgt_price + tgt_slippage`, but never below the candle low.
4. If the candle **opens at or below** `tgt_price` (gap), exit at `open + tgt_slippage`, floored at the low.

On a short, buying back higher is worse, so slippage always adds to the exit price.

## Same candle hits both

OHLC cannot show which came first. Count the **SL as hit first**.

## Exit time label

AlgoTest shows the touch candle's stamp **+ 1 minute** (the candle's end time). Use the same label when comparing with AlgoTest.

## Worked example

Sold at ₹10, `sl_pct` 50, `sl_slippage` 0.5.

| Candle | Open | High | Result |
|---|---|---|---|
| Normal | 12 | 20 | SL price 15, high 20 ≥ 15 → exit **15.5** (not 20) |
| Gap | 17 | 20 | open 17 ≥ 15 → exit **17.5** |
| Safe | 11 | 13 | high 13 < 15 → hold |

With `tgt_pct` 50 the target is ₹5. A candle with low 4.8 hits it, so exit at 5 + `tgt_slippage`.

## Checked against AlgoTest (17 Nov 2026, NIFTY)

- Exit price was exactly the SL or target level in all 9 legs checked, with no slippage.
- Exit time was the touch candle's stamp + 1 minute in all 9 legs.
- Entry prices were within about ₹1 of the previous candle's close (different price feed).
