# Limit orders

Buy or sell from the pool at a price you set. The order waits inside the pool contract until the swap can pay at least your minimum.

## Placing an order

In the Terminal, switch the trade panel from Market to Limit, choose the token to receive, the amount to spend and the minimum you want back. Your browser builds a proof that spends a note, exactly as for a swap, and the relayer submits it. Limit orders are always placed through the relayer.

The pool takes the amount out of the note and holds it as an open order. It records the asset, the token to receive, the amount, the minimum, the precommitment of the note that will receive the result and a one-time cancel key that only you hold. Everything a later fill or cancel needs is checked when the order is placed, so an order cannot get stuck.

## Filling

Anyone can call `fillOrder`. It reverts until a swap through the Uniswap v4 route pays at least your minimum. The Terminal and a scheduled job call it for open orders. When it succeeds, the output goes into the pool as a new note that you can open with your note keys, and the order is closed. The protocol fee and the relayer tip are taken when the order is placed.

## Cancelling

Sign the cancel message with your one-time key. Anyone can submit the signature, so a relayer can pay the gas. The held amount goes back into the pool as a new note, and the order is closed. An order that is filled or cancelled cannot be used again.

## Limits

- Both tokens must be listed in the pool, and the token to receive must differ from the one you spend.
- The minimum and the amount must be above zero.
- If the price never reaches your minimum, the order stays open until you cancel it.
