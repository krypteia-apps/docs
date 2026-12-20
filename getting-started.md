# Getting started

From a wallet with some ETH to a private balance you can trade, pay and withdraw from, in a few minutes.

## Before you begin

You need a browser wallet connected to Robinhood Chain (chain ID 4663), holding a little ETH. The ETH pays for one ordinary transaction: the deposit that shields your funds. Once your balance is shielded, the relayer covers gas for trades and withdrawals and takes a small tip from the amount you move, so you never have to fund a new address from an old one.

Krypteia runs entirely in your browser. There is no account to create, no email address to give and no form to fill in. When you connect a wallet, the app only reads its address and asks it to sign the transactions you approve; it never asks for a seed phrase or private key, and you should never give either to anyone.

Your private balance is a set of notes: cryptographic receipts, created and kept by your browser, that prove ownership of funds inside the pool. Understanding notes is the single most important thing about using Krypteia well, and the rest of this guide explains how to create, protect and spend them.

## Step 1: Shield

Open the Vault, choose ETH, USDG, cbBTC or a Stock Token, enter an amount and press Shield. For tokens, your wallet first asks you to approve the pool to move that exact amount; for ETH there is a single transaction. Your browser generates a random secret and a random nullifier, keeps them together as a note, and sends only their Poseidon hash to the pool contract.

On-chain, the deposit becomes one leaf in the pool's Merkle tree. The leaf is a hash that reveals nothing about the secret behind it, and nothing in it points back to your note. From this moment the funds belong to whoever holds the note, which is you.

Round amounts such as 0.1, 1 or 10 ETH blend in with everyone else's deposits, because many people use them. Unusual amounts, like 0.4371 ETH, are easier to recognise when they leave the pool later. If you want the strongest privacy, shield round amounts and withdraw different round amounts.

When the deposit confirms, the app shows your note and offers a backup. Download it and keep it somewhere safe and offline. The note is the only key to those funds: Krypteia cannot see it, recover it or replace it.

## Step 2: Use your private balance

Trade in the Terminal or swap in the Vault. Each swap spends from the pool with a fresh zero-knowledge proof: a short piece of data that proves you own some balance inside the pool without revealing which deposit it came from. The relayer submits the transaction, so your wallet address never appears on it.

Every swap returns its output to the pool as a brand-new note, together with a change note for anything you didn't spend. Your balance therefore stays private between actions: you can move from ETH into a Stock Token and back without your holdings ever sitting on a public address.

Next to each note, the privacy meter shows how many notes have joined the pool after yours and how many others used the same amount. It updates live as new notes arrive. The larger that crowd, the harder any later withdrawal is to trace back to your deposit.

## Step 3: Withdraw

When you're ready to take funds out, open Withdraw, choose a brand-new address as the recipient and leave Relayer selected. The relayer pays the gas and takes its tip from the withdrawn amount, so the new address receives funds with no history behind it and never needs to be funded from your old wallet.

Before you confirm, the form shows the protocol fee, the relayer tip and exactly what the recipient will receive, along with the privacy meter for the note you're spending and advice if the amount would be easy to link. You can withdraw only part of a note; the remainder returns to you as a new change note.

If you prefer, choose My wallet to submit the same proof from a wallet you control and pay the gas yourself. This is always available as an alternative route.

## Coming from another chain

Holding BTC, ZEC or SOL instead of ETH? Open Bridge, choose the coin and the amount, and the app shows a live quote of how much private ETH you'll receive and roughly how long it takes. When you continue, you get a one-time deposit address on the source chain.

Send the exact amount to that address in a single transaction. The coins are swapped for ETH through NEAR Intents and delivered to an address your browser created for this bridge alone, which then shields the ETH straight into the pool. The result is a note in your Vault, exactly as if you had shielded ETH yourself, without a Robinhood Chain wallet ever being involved.

## Good habits

Download every note backup, and store backups offline, ideally in more than one place. Treat note text exactly like a private key: anyone who has it can spend it.

Give your deposit time to gather a crowd before withdrawing, and watch the privacy meter rather than guessing. Withdraw to fresh addresses that have never interacted with your other wallets, and avoid sending funds straight back to an address already linked to you.

Vary the amounts you take out compared with what you put in, and avoid withdrawing immediately after depositing. Small, consistent habits like these make a much bigger difference to your privacy than any single setting.
