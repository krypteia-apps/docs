# Association sets and ragequit

What a withdrawal proves today, and how a depositor can always leave.

## The association set

An association set provider (ASP) publishes the Merkle root of a set of deposits on-chain. Every withdrawal and swap proves that the note being spent comes from a deposit in a recent published set, without revealing which one.

Each deposit is screened when it is added: deposits whose sender is on the OFAC SDN list of Ethereum addresses are left out of the set. The list is refreshed hourly, and the operator can also keep a deposit out by hand.

The pool accepts only the most recent published roots, so a deposit removed from the set cannot keep relying on an older root.

## Ragequit

If a deposit is ever left out of the set, or roots stop being published, the wallet that made the deposit can take it back in full with ragequit, without a proof and without fees. Ragequit links the deposit and the exit publicly, so it is the way out, not a private withdrawal.

Changes to the swap adapter, fee collector and ASP operator wait two days on-chain before they apply, so anyone can leave first.
