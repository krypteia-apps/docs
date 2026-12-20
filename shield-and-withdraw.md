# Shield and withdraw

Put funds into the pool from one wallet and take them out to another, with nothing on-chain joining the two.

## Shielding

Pick an asset and an amount in the Vault. Your browser draws a random secret and nullifier, keeps them as a note, and sends only their Poseidon hash to the pool. That hash is all the chain ever sees. For tokens, the app asks your wallet for an approval of that exact amount first, then submits the deposit.

The pool credits a note only for the tokens it actually receives, so the amount in your note always matches what is held for it. Shielding has no protocol fee; you pay only the network gas for the deposit transaction.

Download the note backup when the app offers it. Without the note the deposit can't be spent, and nobody, including Krypteia, can recover it for you.

## Withdrawing

Choose an asset, an amount and a recipient. The browser rebuilds your note's Merkle path from public pool data, checks it against the current association set, and produces a Groth16 proof. Recipient, amount and relayer fee are public inputs bound into the proof, so nobody can alter them after the fact.

With Relayer selected, the relayer submits the proof and pays the gas, taking its tip from the withdrawn amount. With My wallet selected, you send the same proof yourself from a wallet you control and pay the gas directly.

You can withdraw part of a note. The rest returns to you as a new change note, inserted into the pool in the same transaction, with the same privacy as the original.

## Getting a bigger crowd

A withdrawal hides among every note added to the pool before it, so the longer you wait and the more activity the pool sees, the larger your crowd becomes. The privacy meter on each note shows that crowd in real time, along with how many other notes used the same amount.

The withdrawal form also warns you when a choice would be easy to link, for example withdrawing exactly the amount you deposited when few others used that amount. Following that advice is the simplest way to stay private.

## Importing a note

Notes can be moved between browsers and devices. Paste a note into Import note at the bottom of the Vault and it appears in your list with its live status and privacy meter.

Anyone who has a note can spend it, so treat note text like a private key: never paste it into websites or chats you don't trust, and never share it with anyone claiming to offer support.
