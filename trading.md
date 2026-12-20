# Trading from the pool

Swap without leaving the pool. The output comes back as a new note only you can open.

## What happens on a trade

You prove you own a note. The pool hands the input to its swap adapter, which routes it through Uniswap V4 with the minimum output you accepted, and the proceeds go straight back into the pool as a fresh commitment that only your browser can open.

Any unspent part of the note returns to you as a change note. A 0.50% protocol fee is taken from the amount spent, and the relayer's tip is taken from it too. Because the relayer sends the transaction, your wallet never appears on the trade.

## The terminal

The terminal lists every market Krypteia supports: memecoins, Robinhood Stock Tokens and the main assets. Each row shows the live price, 24-hour change, liquidity, volume and fully diluted value, and you can filter by gainers or stocks, or search by name.

Selecting a market opens a live candlestick chart built from real on-chain trades, with 5-minute, 15-minute, hourly, 4-hour and daily timeframes, volume bars and a crosshair that shows each candle's open, high, low and close. Alongside it you see your position in that market with its current value and P&L, and a trade panel that spends from your private balance.

## Quotes and slippage

Before you confirm, the app quotes the exact route the adapter will take, using Uniswap's official V4 quoter, and shows the estimated output, the minimum you'll accept and the fees.

The minimum output is calculated from your slippage setting and bound into the proof. The pool checks what it actually receives against it, so the trade either fills at or above that minimum or doesn't happen. For memecoins and small pools you may need a slightly higher slippage setting; for deep markets the default of 1% is usually enough.
