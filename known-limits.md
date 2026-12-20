# Known limits

What Krypteia does not do, and what you rely on when you use it.

| Topic | What is true today |
| :--- | :--- |
| Audit | The contracts and the circuit had an internal review and are tested with real proofs. They have not been audited by an independent firm. Do not shield more than you can afford to lose |
| Contract owner | The owner of the pool and the swap adapter is an externally owned account, not a multisig. The owner can list and delist assets, set Uniswap routes and propose a new swap adapter, fee collector or ASP operator, which waits two days. The owner cannot move funds held by the pool or spend a note |
| Association set provider | One operator publishes the set. If it leaves out a deposit or stops publishing, the wallet that made the deposit can leave with ragequit, which links the deposit and the exit |
| Frozen balances | The issuers of USDG, cbBTC and the Stock Tokens can freeze balances, including the balance held by the pool. ETH cannot be frozen |
| Change notes | A change note inherits the approval of the deposit it came from. If a deposit is excluded from the set after some of it was spent into change, the change cannot be excluded |
| Name claims | A name records the address that claimed it. Claim names from a wallet you do not mind linking to the name |
| Relayer | One relayer submits transactions. It cannot change what a proof says, but it can refuse to send it. You can submit the same proof from your own wallet |
| Browser storage | Notes live in your browser until you back them up. Clearing site data removes them |
| Upgrades | The contracts cannot be upgraded. A fix ships as a new pool, and the notes in the old pool stay there |
| Privacy | Amounts and times of deposits and withdrawals are public. Privacy depends on the crowd of other notes and on the habits described in [Getting started](getting-started.md) |
