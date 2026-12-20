# Krypteia docs

How [Krypteia](https://krypteia.vercel.app) works: a shielded balance on Robinhood Chain, where you deposit into a shared pool,
then swap, trade, pay and withdraw without an on-chain link to your wallet. These pages describe what the app and the contracts do
today. For the contract source see [krypteia-apps/contracts](https://github.com/krypteia-apps/contracts).

## Pages

| Page | What it covers |
| :--- | :--- |
| [Getting started](getting-started.md) | From a wallet with some ETH to a private balance you can trade, pay and withdraw from |
| [How it works](how-it-works.md) | Notes, the pool tree, spending a note, association sets, the relayer and swaps |
| [Shield and withdraw](shield-and-withdraw.md) | Put funds in from one wallet and take them out to another |
| [Trading](trading.md) | Swap from the pool, the terminal, quotes and slippage |
| [Limit orders](limit-orders.md) | Orders that the pool holds until the price is met |
| [Assets](stock-tokens.md) | Which assets the pool holds |
| [Pay a name](names.md) | Stealth payments to a name |
| [Association sets and ragequit](association-sets.md) | What a withdrawal proves and how a depositor can always leave |
| [Bridge in](bridge.md) | Bitcoin, Zcash or Solana into a private ETH balance |
| [Fees](fees.md) | What each action costs and who it goes to |
| [Points](points.md) | How points are earned |
| [Security](security.md) | How funds and privacy are protected |
| [Known limits](known-limits.md) | What is not covered and what you rely on |

## Contracts

Robinhood Chain mainnet, chain ID `4663`.

| Contract | Address |
| :--- | :--- |
| `ShieldedPool` | [`0x0D8309714E714CdEe4219aeDe1293F5108Ae406A`](https://robinhoodchain.blockscout.com/address/0x0D8309714E714CdEe4219aeDe1293F5108Ae406A) |
| `UniswapAdapter` | [`0x35A4D9B00BE28152B9EF43EAd962DfDCD222d6C9`](https://robinhoodchain.blockscout.com/address/0x35A4D9B00BE28152B9EF43EAd962DfDCD222d6C9) |
| `StealthRegistry` | [`0x152D29bFE68832C12004E722Ad155198CB69E0c1`](https://robinhoodchain.blockscout.com/address/0x152D29bFE68832C12004E722Ad155198CB69E0c1) |
| `Groth16Verifier` | [`0x0d08FE76e404C8b2F505d75b0cFAB2eb1964067F`](https://robinhoodchain.blockscout.com/address/0x0d08FE76e404C8b2F505d75b0cFAB2eb1964067F) |

The app is at [krypteia.vercel.app](https://krypteia.vercel.app), the public read API at `https://krypteia.vercel.app/api`
([reference](https://github.com/krypteia-apps/api)), and the contracts on Robinhood Chain mainnet (chain ID 4663):
[contracts](https://github.com/krypteia-apps/contracts) · [circuits](https://github.com/krypteia-apps/circuits) ·
[interfaces](https://github.com/krypteia-apps/interfaces) · [verify](https://github.com/krypteia-apps/verify).

## License

MIT
