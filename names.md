# Pay a name

Claim a name once. Every payment to it arrives at a one-time address that only you can spend.

## Claiming a name

Open Send, switch to Receive and press Unlock. Your wallet signs a fixed message, and your browser derives a spending key and a viewing key from that signature. Signing is free and sends nothing on-chain; the same wallet always derives the same keys, so you can unlock again on any device.

Claiming a name takes three short steps: your two public keys are published in the canonical ERC-6538 registry, the name is reserved with a hidden commitment, and about a minute later it is revealed and claimed. The commitment stops anyone who sees your claim from taking the name first. The private keys never leave your browser. Wallets that sign the same message differently each time, such as many smart accounts, are refused, because the keys could not be recovered later.

## Paying and receiving

To pay, a sender enters your name and an amount. The payment is sent from the sender's connected wallet, so the sender's address is visible on-chain; the recipient's is not. Their browser generates a throwaway key, combines it with your public keys to derive an address that has never been used before, sends the funds there and posts an announcement. Only your viewing key can recognise that the payment is meant for you.

Once you unlock, your browser watches announcements live with your viewing key and lists payments meant for you as they arrive, with no button to press. From there you can shield any payment into the pool with one click; the transaction is signed by that payment's one-time key, so your main wallet stays out of it.

## Standards

Keys are stored in the canonical ERC-6538 registry and payments are announced through the canonical ERC-5564 announcer, with view tags that let your browser skip announcements that aren't yours quickly. Any wallet or tool that follows these standards can find your payments.
