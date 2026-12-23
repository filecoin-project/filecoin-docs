---
description: >-
  Start storing data on Filecoin in minutes. Set up and fund your account,
  create a session key, and upload with the tool you prefer.
---

# Quickstart

**Storing data on Filecoin takes three steps: fund your account, create a session key, and connect the tool you want to store data with.**

You'll need an email or Google account, or a wallet you already use, plus a payment card, USDC, or USDFC to add funds.

## 1. Set up and fund your account

1. **Open the console.** Go to [pay.filecoin.cloud/console](https://pay.filecoin.cloud/console?utm_source=docs&utm_medium=quickstart&utm_campaign=relaunch&foc_ref=docs-quickstart).
2. **Sign in.** New to crypto? Continue with email or Google, and the console creates a Filecoin Pay wallet for you. Already use MetaMask or another wallet? Connect it instead.
3. **Add funds.** Select **Add funds** and choose a method:
   * **Buy USDC with card:** buy USDC on Base, then swap and deposit it into Filecoin Pay.
   * **Swap to USDFC:** pay USDC from another chain and deposit the resulting USDFC.
   * **Deposit token:** deposit USDFC you already hold on Filecoin.
4. **Add the storage service.** Select **Deposit and Add Service**, choose **Filecoin Warm Storage**, enter a deposit amount, and confirm in your wallet. Funds stay in your account, and the service bills them as you use it. If you already deposited with **Add funds**, leave the amount empty.

> Your wallet also needs a little FIL for transaction fees. Buying with a card or swapping to USDFC adds 0.05 FIL by default. If you deposit USDFC you already hold, the console shows how much FIL to add and lets you add it.

## 2. Create a session key

A session key lets a tool upload data for you without holding your wallet key. It can't move your funds.

1. Open [Session keys](https://pay.filecoin.cloud/console/session-keys) in the console and select **+ New session key**.
2. Select the scopes **Create data set** and **Add pieces**, and pick an expiration (30 days by default).
3. Select **Create session key** and confirm in your wallet.
4. Copy the key or select **Download .env**. The key is shown only once, so save it before you close the dialog.

You can revoke a key on the same page at any time.

This key can create data sets and add pieces, and nothing else. To use it from the SDK, see [Delegate access with session keys](../store-data/warm-storage/delegate-access-with-session-keys.md).

## 3. Start storing data

Pick the tool that fits how you work, then use your session key to connect it.

* **[Filecoin CLI](../store-data/tools/filecoin-cli.md):** store files and folders from your terminal with `filecoin`.
* **[Filecoin Pin CLI](../store-data/tools/filecoin-pin.md):** store IPFS content from your terminal with `filecoin-pin`, under the same CIDs.
* **[Bucket backup](../guides/back-up-a-cloud-bucket.md):** copy a Google Cloud Storage bucket. That guide creates its own session key, so you can skip step 2.
* **[Filecoin SDK](../store-data/tools/filecoin-sdk.md):** build storage into your app.
* **[Agent skill](../core-concepts/filecoin-for-agents.md):** let your AI agent store files for you.

The console works on Mainnet, so use your tool on Mainnet too. Filecoin Pin uses Mainnet by default. The Filecoin CLI and the Filecoin SDK use the Calibration testnet unless you choose Mainnet: pass `--network mainnet` to the CLI, or set `chain: mainnet` in the SDK.
