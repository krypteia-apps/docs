# Bridge in

Move Bitcoin, Zcash or Solana into a private ETH balance on Robinhood Chain.

## How it works

The bridge runs on NEAR Intents, a cross-chain network in which solvers compete to fill swaps between chains. You choose a coin and an amount, and Krypteia asks NEAR Intents for a quote that delivers native ETH on Robinhood Chain. The quote shows how much ETH you'll receive, its dollar value and the expected time.

When you continue, you receive a one-time deposit address on the source chain and enter a refund address there. Send the exact amount to the deposit address in a single transaction. Solvers swap the coins and deliver ETH to an address your browser created for this bridge alone.

As soon as the ETH lands, that address shields it into the pool, signed by its own one-time key, and you get a note exactly like any other deposit, along with the option to download its backup.

## Why it stays private

Your Robinhood Chain wallet never appears in the process. The landing address is brand new, holds the ETH only for a moment, and its only transaction is the deposit into the pool.

The landing key is kept in your browser until the funds are shielded. Keep the tab open or come back later: an open bridge resumes automatically where it left off, and its progress is shown step by step, from waiting for your deposit to the funds being private.

## Refunds and timing

If the swap can't complete before its deadline, for example because the deposit arrived late or was a different amount, NEAR Intents refunds the coins to the refund address you gave on the source chain.

Most bridges finish a few minutes after the deposit confirms on the source chain. Bitcoin confirmations can take longer, so Bitcoin bridges have a longer deadline.
