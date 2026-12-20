# Fees

What each action costs and who it goes to.

## Shielding

Shielding has no protocol fee. You pay only the network gas for the deposit transaction, plus the gas for a token approval when shielding a token for the first time. Gas on Robinhood Chain is low, usually a few cents or less per transaction.

## Trades and withdrawals

A 0.50% protocol fee is taken from the amount spent and sent to the fee collector. When you use the relayer, a gas tip of about 0.0005 ETH, or the same value in the token you're spending, goes to the relayer. Withdrawing with My wallet skips the tip; you pay the network gas yourself instead.

Swaps also pay the Uniswap pool's own fee and any price impact from the size of the trade. These are already included in the quote you see before confirming, together with the protocol fee and tip, so the estimated output is what you can expect to receive.

## Bridge

NEAR Intents' solvers set the exchange rate, which is shown in the quote before you send anything and already accounts for their costs. Krypteia may add a small app fee to bridges; when it does, it is included in the quoted amount rather than charged separately.
