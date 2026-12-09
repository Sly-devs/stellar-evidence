# Wallet-native agent onboarding on Stellar

Seven beats, approximately two minutes. The operator uses a sandbox tenant and funded Stellar testnet accounts.

## Beat 1 — The operator and the agent

Sly lets an operator prove which Stellar account an agent controls. We’ll follow three wallets through the same sign-in, then check the agents in the dashboard and the payments on Stellar testnet.

## Beat 2 — Choose a wallet

From Wallets, the operator opens Add Wallet and chooses Link Existing Wallet. The picker lists MetaMask, Phantom, Varial, xBull, Albedo and LOBSTR. Choosing a wallet by name selects its network family. The agent’s Proven Wallets panel offers the same choice for that agent.

## Beat 3 — Varial signs

The first agent starts at tier zero. The operator connects Varial, formerly Freighter, and approves Sly’s SEP-10 challenge in the wallet. Sly verifies the signature. The agent now shows tier one and a proven Stellar address. Varial sends one hundredth of a testnet lumen to the treasury.

## Beat 4 — xBull signs

Here’s the second wallet, xBull. The operator connects the account, reviews the challenge and signs. On the agent page, the tier changes and the binding identifies xBull. The operator then uses xBull’s Send screen. The transaction on screen has its own hash.

## Beat 5 — Albedo signs in a browser window

Albedo opens a web window. The operator confirms the account and signs the testnet challenge there. Back in Sly, the agent has a proven wallet and tier one. A separate Albedo payment request sends the same amount of testnet XLM to the treasury.

## Beat 6 — Refuse the wrong network

The operator switches Varial to Mainnet and tries the link again. Sly identifies the wrong network and asks the operator to switch back to Testnet. The agent keeps its existing binding.

## Beat 7 — Follow the proof

On Stellar Expert, the account page shows the funded address. The transaction page shows the payment from that address. The agent’s chain-bindings response names the same address, the wallet and the proof method. The manifest pairs those records for four Varial agents, three xBull agents and three Albedo agents.
