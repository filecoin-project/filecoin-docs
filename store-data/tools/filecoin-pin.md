---
description: >-
  Filecoin Pin keeps IPFS content pinned on Filecoin Cloud storage providers
  that prove they hold it, so your CIDs stay the same and keep working with
  IPFS tools and gateways.
---

# Filecoin Pin

**Filecoin Pin keeps your IPFS content stored on Filecoin.** Storage providers prove they still have it, and you pay only while they do. Your CIDs stay the same, so IPFS tools and gateways keep working. Filecoin Pin is live on mainnet.

## Who it's for

* **People moving from another pinning service,** such as Storacha or Pinata, who want their IPFS content kept and reachable.
* **Developers building on IPFS** who need storage that is proven, not just promised.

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

## Install

You need Node.js 24 or newer.

```sh
npm install -g filecoin-pin
```

It uses Filecoin mainnet unless you choose another network, so storage costs real USDFC.

## Pin your first file

1. **Log in.** Run `filecoin-pin login`. It opens the [Filecoin Pay Console](https://pay.filecoin.cloud/console), where you approve a session key for this machine from your wallet. The key can store data but can't move funds.
2. **Fund your account.** A session key can't move funds, so you do this step yourself from your wallet, in the Pay Console. See [Fund storage](../warm-storage/fund-storage.md). `filecoin-pin balance` then shows your funds and how many days of storage they cover.
3. **Pin a file.** Run `filecoin-pin add ./my-file.txt`. Add `--dry-run` first to see the cost without uploading. The command prints the file's root CID.
4. **Get it back.** Run `filecoin-pin get <cid> ./output`. It downloads the upload into `./output` and checks it against its CID.

## What you can do

| Command | What it does | Guide |
| --- | --- | --- |
| `filecoin-pin login` | Approve a session key for this machine | [Delegate access with session keys](../warm-storage/delegate-access-with-session-keys.md) |
| `filecoin-pin payments setup`, `payments fund` | Approve payments and set your deposit, signed with your wallet's private key | [Fund storage](../warm-storage/fund-storage.md) |
| `filecoin-pin add`, `import` | Upload a file, a folder or a CAR file | [Upload data](../warm-storage/upload-data.md) |
| `filecoin-pin get` | Download an upload and check it | [Retrieve data](../warm-storage/retrieve-data.md) |
| `filecoin-pin data-set ls`, `remove` | List data sets and remove pieces | [Manage data sets](../warm-storage/manage-data-sets.md) |
| `filecoin-pin balance` | Show your balances and runway | [Monitor balance and proofs](../warm-storage/monitor-balance-and-proofs.md) |

The [Filecoin Pin CLI reference](../../reference/filecoin-pin-cli.md) lists every command and option.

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

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/store-data/tools/filecoin-pin)
