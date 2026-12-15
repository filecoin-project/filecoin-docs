---
description: >-
  Filecoin Pin keeps IPFS content pinned with Filecoin warm storage providers
  that prove they hold it, so your CIDs stay the same and keep working with
  IPFS tools and gateways.
---

# Filecoin Pin

**Filecoin Pin keeps your IPFS content stored on Filecoin.** Storage providers prove they still have it, and you pay only while they do. Your CIDs stay the same, so IPFS tools and gateways keep working. Filecoin Pin is live on mainnet.

## Who it's for

* **People moving from another pinning service,** such as Storacha or Pinata, who want their IPFS content kept and reachable.
* **Developers building on IPFS** who need storage that is proven, not just promised.

**Moving an existing pinning account?** [Migrate pinned data with ipfs2foc](../../guides/migrate-pinned-data-with-ipfs2foc.md) copies your pins and keeps their CIDs. For archives over 500 GB, [schedule a call](https://filecoin.io) and we'll help you plan the migration. To compare costs with your pinning service, see [IPFS on Filecoin](https://filecoin.cloud/ipfs2filecoin).

## What you get

* **Proven storage.** Providers prove they still have your data, and every proof is recorded onchain.
* **Pay for proven storage only.** Providers are paid when their proofs pass.
* **Your choice of providers.** No dependence on one company.
* **Works with IPFS.** Keep using Kubo, Helia and IPFS gateways.

## How it works

1. Filecoin Pin packs your file into an IPFS CAR file and uploads it to storage providers. It stores two copies by default.
2. The providers announce the content to IPFS, so it can be found through gateways.
3. The upload is recorded onchain as a piece in your data set.
4. Providers prove they still have it, and Filecoin Pay pays them as the proofs pass.

For how Filecoin and IPFS fit together, see [Filecoin and IPFS](../../core-concepts/filecoin-and-ipfs.md).

## Before you start

You need:

* **A wallet on Filecoin.** MetaMask is the easiest. See [Wallets](../../protocol/fil/wallets.md).
The quickest way to fund storage is the [Filecoin Console](https://pay.filecoin.cloud/console), which takes USDC.

* **FIL** in the wallet, to pay transaction fees.
* **USDFC** in the wallet, to pay for storage. USDFC is the stablecoin used for storage. The easiest way to get some is to [swap FIL for USDFC on Sushi](https://www.sushi.com/filecoin/swap?token0=NATIVE&token1=0x80b98d3aa09ffff255c3ba4a241111ff1262f045).
* **Node.js 24 or newer.** Install it from [nodejs.org](https://nodejs.org/) or with your package manager.

Filecoin Pin uses mainnet unless you choose another network, so storage costs real USDFC.

## Install

```sh
npm install -g filecoin-pin@latest
```

Check the install, and list all commands:

```sh
filecoin-pin --version
filecoin-pin --help
```

## Sign in

{% tabs %}
{% tab title="Session key" %}
Run:

```sh
filecoin-pin login
```

It opens the [Filecoin Console](https://pay.filecoin.cloud/console), where you approve a session key for this machine from your wallet. The key can store data but can't move funds. `filecoin-pin logout` deletes it from this machine.
{% endtab %}

{% tab title="Private key" %}
The CLI signs with your wallet's private key, which you give it as an environment variable. The CLI reads the key directly and never stores it on disk.

{% hint style="danger" %}
**Treat your private key like a password.** Anyone with your private key has full control of your wallet and any funds in it. Never paste it into a website, share it over chat, commit it to a repository, or store it in plain text on a shared system.
{% endhint %}

**Export the key from MetaMask:**

1. Open the MetaMask extension.
2. Click the three dots next to your account name.
3. Select **Account details**.
4. Click **Show private key**.
5. Enter your MetaMask password.
6. Copy the private key shown.

The private key is a 64-character hex string, with or without a `0x` prefix.

**Save or export the key.** The CLI does not store your key, but a `.env` file is still a local file on disk. Use a private working directory, keep `.env` out of git, and delete the file when you no longer need it.

Create a file named `.env` in your working directory containing:

```sh
export PRIVATE_KEY="0xYOUR_PRIVATE_KEY_HERE"
```

Then secure it and load it into your shell:

```sh
printf '.env\n' >> .gitignore
chmod 600 .env
source .env
```

For a one-off shell session, you can avoid writing the key to disk and export it directly instead:

```sh
export PRIVATE_KEY="0xYOUR_PRIVATE_KEY_HERE"
```
{% endtab %}
{% endtabs %}

## Set up payments

Filecoin Pin uses [Filecoin Pay](https://github.com/FilOzone/filecoin-pay) to manage storage payments. Before you can pin anything, you need to:

1. Authorize the Warm Storage service contract to spend USDFC on your behalf.
2. Deposit USDFC into Filecoin Pay so storage providers can be paid.

To do both steps from the CLI, sign in with your private key and run the command below. If you signed in with a session key, which can't move funds, fund your account in the Console instead. See [Fund storage](../warm-storage/fund-storage.md).

```sh
filecoin-pin payments setup
```

The CLI walks you through these stages:

1. **Connect and check balances.** The CLI confirms it can connect to Filecoin mainnet and reports your wallet's FIL and USDFC balances.

   {% hint style="info" %}
   If you don't have enough FIL for fees or USDFC for storage, the CLI tells you and stops. Top up your wallet and try again.
   {% endhint %}

2. **Review pricing.** The CLI shows current storage pricing per GiB and per TiB per month. Use it to estimate how much USDFC to deposit.
3. **Choose a deposit amount.** The CLI asks **"Would you like to deposit USDFC to enable storage?"** Answer **Yes**. It then shows example monthly costs for common storage amounts (100 GiB, 1 TiB, 10 TiB). When it asks **"How much USDFC would you like to deposit?"**, enter an amount. A first deposit of `10.0` USDFC is a reasonable start.

   {% hint style="info" %}
   **Not sure how much to deposit?** Run `filecoin-pin payments setup` and use the example costs it shows for your dataset size.
   {% endhint %}

4. **Confirm the deposit.** The CLI submits the deposit onchain and shows the transaction hash and your new storage capacity.

   {% hint style="success" %}
   You should see something like:

   ```
   ✓ Deposit complete
     Deposit tx: 0x1234...abcd

   New Storage Capacity:
     Total deposit: 10.00 USDFC
     Capacity: ~XX GiB for 1 month
   ```
   {% endhint %}

### Keep your runway

To make your deposit cover a number of days at your current storage, run:

```sh
filecoin-pin payments fund --days 30
```

This deposits or withdraws the right amount of USDFC to give you exactly 30 days of runway at what you store now. Use any number of days.

To check your deposit balance, runway and payment status at any time:

```sh
filecoin-pin payments status
```

## Pin your first file

Create a test file:

```sh
echo "Hello Filecoin Pin @ $(date)!" > demo.txt
```

Pin it to Filecoin:

```sh
filecoin-pin add demo.txt
```

The CLI will:

1. Pack your file into an IPFS-compatible CAR file.
2. Select storage providers automatically.
3. Store your file with two providers for redundancy.
4. Verify the upload was advertised to [IPNI indexers](https://github.com/filecoin-project/filecoin-pin/blob/master/documentation/glossary.md#ipni).

{% hint style="success" %}
You should see something like:

```
✓ File validated (20 B)
✓ Connected to Filecoin Mainnet
✓ File packed with root CID: bafybeihkoviema7g3gxyt6la7vd5ho32ictqbilu3wnlo3rs7ewhnp7lly
✓ IPFS content loaded (96 B)

━━━ Add Complete ━━━

Root CID:  bafybeihkoviema7g3gxyt6la7vd5ho32ictqbilu3wnlo3rs7ewhnp7lly
Piece CID: bafkzcibcfab4grpgq6e6rva4kfuxfcvibdzx3kn2jdw6q3zqgwt5cou7j6k4wfq
Copies:    2/2

Add completed successfully
```
{% endhint %}

The **Root CID** is your IPFS content identifier. You use it to retrieve your data, so save it.

To pin a directory, pass the directory path instead of a file:

```sh
mkdir my-data
echo "File 1" > my-data/file1.txt
echo "File 2" > my-data/file2.txt
filecoin-pin add my-data/
```

## Get your file back

Your file is retrievable with standard IPFS tools by its root CID. For example:

```text
https://<YOUR_ROOT_CID>.ipfs.inbrowser.link
```

Or through the dweb.link gateway:

```text
https://dweb.link/ipfs/<YOUR_ROOT_CID>
```

Open one of those addresses in your browser and your file should load. You can also retrieve it with any IPFS-compatible client, such as Kubo, Helia or Lassie, using the root CID. See [Retrieve data](../warm-storage/retrieve-data.md).

## Check your storage proofs

Storage providers must prove every day that they still hold your data. You can inspect those proofs and the onchain payment rails at any time.

List the data sets for your wallet:

```sh
filecoin-pin data-set list
```

Then get the full onchain detail for one data set:

```sh
filecoin-pin data-set show <DATASET_ID>
```

This reads the smart contracts directly, so the values are live blockchain state.

{% hint style="success" %}
You'll see something like:

```
Data Set #279 • live
  Managed by Warm Storage: yes
  Pieces stored: 2
  Total size: 672.0 B
  PDP rail ID: 631
  Payer: 0xYOUR_WALLET_ADDRESS
  Payee: 0xPROVIDER_ADDRESS

Provider
  Provider: <provider-name> (ID <N>)

Provider Service
  Service URL: https://<provider-service-url>
  Min proving period: 30 epochs

Pieces
  #0
    CommP: bafkzcib...
    Root CID: bafybei...
```
{% endhint %}

Look for:

* **Status `live`:** your data set is active and being proved.
* **PDP rail ID:** your active storage-proof payment rail.
* **Min proving period:** how often the provider must submit a fresh proof.
* **Service URL:** the provider's direct retrieval address for your pieces.
* **CommP and Root CID** for each piece: the piece CID is what the provider proves. The root CID is what you use to retrieve.

## What you can do

| Command | What it does | Guide |
| --- | --- | --- |
| `filecoin-pin login` | Approve a session key for this machine | [Delegate access with session keys](../warm-storage/delegate-access-with-session-keys.md) |
| `filecoin-pin payments setup`, `payments fund` | Approve payments and set your deposit | [Fund storage](../warm-storage/fund-storage.md) |
| `filecoin-pin add`, `import` | Upload a file, a folder or a CAR file | [Upload data](../warm-storage/upload-data.md) |
| `filecoin-pin get` | Download an upload and check it | [Retrieve data](../warm-storage/retrieve-data.md) |
| `filecoin-pin data-set list`, `remove` | List data sets and remove pieces | [Manage data sets](../warm-storage/manage-data-sets.md) |
| `filecoin-pin balance`, `payments status` | Show your balances and runway | [Monitor balance and proofs](../warm-storage/monitor-balance-and-proofs.md) |

The [Filecoin Pin CLI reference](../../reference/filecoin-pin-cli.md) lists every command and option. Run `filecoin-pin --help` for more, including auto-funding and custom provider selection.

## Ways to use it

| Way | Use it when |
| --- | --- |
| [Filecoin Pin CLI](../../reference/filecoin-pin-cli.md) | You want to pin from a terminal |
| [GitHub Action](../../guides/pin-a-website-with-github-actions.md) | You want to pin a website or build output on every release |
| [`publish` agent skill](../../agents/filecoin-skill/skills-catalog/publish.md) | You want an AI agent to pin content for you |
| [Demo app](https://github.com/filecoin-project/filecoin-pin-website) | You want a browser upload example to fork |

## Guides

| Use case | Guide |
| --- | --- |
| Move content you already pinned elsewhere | [Migrate pinned data with ipfs2foc](../../guides/migrate-pinned-data-with-ipfs2foc.md) |
| Host a static website | [Host a static website](../../guides/host-a-static-website.md) |
| Pin a website on every release | [Pin a website with GitHub Actions](../../guides/pin-a-website-with-github-actions.md) |
| Give an agent memory that persists between sessions | [Give an agent persistent memory](../../guides/give-an-agent-persistent-memory.md) |
| Back an agent's onchain identity with stored metadata | [Register an agent with ERC-8004](../../guides/register-an-agent-with-erc-8004.md) |

## Learn more

* [FAQ](../resources/faq.md)
* [Filecoin Pin on GitHub](https://github.com/filecoin-project/filecoin-pin)
* [Behind the scenes of adding a file](https://github.com/filecoin-project/filecoin-pin/blob/master/documentation/behind-the-scenes-of-adding-a-file.md): a deep dive into each step.
* Help and discussion: Filecoin Slack, [#fil-foc](https://filecoinproject.slack.com/archives/C07CGTXHHT4).
* Found a bug or want a feature? [Open an issue](https://github.com/filecoin-project/filecoin-pin/issues) on GitHub.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/store-data/tools/filecoin-pin)
