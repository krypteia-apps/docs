# How it works

The cryptography and contracts behind a private balance, step by step.

## Notes and commitments

A note is made of three values: a precommitment, an asset and an amount. The precommitment is Poseidon(nullifier, secret), where nullifier and secret are random numbers in the BN254 scalar field, chosen by your browser using its secure random number generator.

The note's commitment, Poseidon(precommitment, asset, amount), is the only thing the pool stores. Poseidon is a cryptographic hash designed to be efficient inside zero-knowledge circuits. Like any good hash it is one-way: the commitment reveals nothing about the secret, and two notes with the same asset and amount still produce completely unrelated commitments.

Because the asset and amount are part of the commitment, a note can't be spent as a different asset or for more than it holds. Because the nullifier and secret are part of it, only someone who knows both can ever spend it.

## The pool tree

Every commitment becomes a leaf in an incremental Poseidon Merkle tree with 20 levels, which has room for over one million notes. Inserting a leaf updates the path from that leaf to the root, and the root summarises the entire set of notes in a single number.

The pool keeps a ring of the 64 most recent roots. A proof is built against whichever root your browser saw when it fetched the tree, and it stays valid while that root is still in the ring. This means new deposits arriving while you build a proof don't invalidate it.

## Spending a note

To spend, your browser builds a Groth16 proof using the transact circuit. In one proof it shows that you know the secret behind a leaf in the pool tree; that the same leaf is a member of a current association set; the nullifier hash, Poseidon(nullifier), which marks the note as spent; that the amount released plus the change amount equals the original amount, with every value range-checked to prevent overflow; and that the change note carries the same asset.

The proof is also bound to an extData hash covering the kind of action, the recipient, the relayer, the relayer fee and, for swaps, the output token, the minimum output and the precommitment of the output note. Changing any of these after the proof is made makes it invalid, which is what stops a relayer or anyone else from redirecting your funds.

On-chain, the pool verifies the proof, records the nullifier hash so the note can never be spent again, inserts the change note into the tree, pays the protocol fee and relayer tip, and then either sends the released amount to the recipient or swaps it and inserts the output as a new note.

## Association sets

Alongside the pool tree, an association set provider (ASP) maintains a second Merkle tree containing the deposits it accepts, and publishes that tree's root on-chain. The pool keeps a ring of the most recent ASP roots, and every proof must show membership in one of them.

This lets a withdrawal demonstrate that it comes from accepted funds without revealing which deposit is yours. Because only recent roots are valid, the set stays current: if a deposit is later excluded, it can't continue withdrawing against an older set that still contained it.

## The relayer

The relayer is a server that submits proofs to the chain and pays their gas, so the address receiving funds doesn't need to hold ETH beforehand. It can't change a proof's recipient, amount or fee, because they are all bound into the proof; it can only submit the proof as it is or decline.

It is paid from the amount being spent: about 0.0005 ETH, or the same value in the token being spent, priced from live market data and checked by the relayer before it submits. Any user can bypass the relayer entirely and submit the same proof from their own wallet.

## Swaps

Private swaps go through the Krypteia swap adapter, a contract that routes each token through Uniswap V4 only; a token without a configured V4 route cannot be swapped. Every route passes through ETH, so a swap between two tokens is two legs, each on the venue that suits that token best.

V4 routes use only pools without hooks. The adapter accepts callbacks only from Uniswap's PoolManager and holds nothing between swaps. The pool itself measures how much it actually received and rejects the swap if it is below the minimum output bound into the proof, so a swap either fills at a price you accepted or doesn't happen at all.
