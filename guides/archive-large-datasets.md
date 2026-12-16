---
description: >-
  Archive a dataset of 1 TiB or more with Filecoin archival storage: choose your terms, store, monitor, and retrieve.
---

# Archive large datasets

**Archive a large dataset that you rarely read with Filecoin archival storage.** Your dataset is stored as two sealed copies with two different providers, for $4 per TiB per month in total, and providers are paid only while they meet your terms.

**Using an AI agent?** Copy this prompt into it:

{% code overflow="wrap" %}
```text
Help me archive a large dataset with Filecoin archival storage by following this page:
https://docs.filecoin.io/guides/archive-large-datasets.md

1. This guide runs on mainnet and spends real tokens. Tell me the cost before each paid step.
2. Send me any approval or funding link, then wait for me. Never ask me for a private key or seed phrase.
3. Run the steps in order, and check each one worked before you go on.
4. If a step fails, stop and tell me which step and what happened.
```
{% endcode %}

{% hint style="info" %}
**Requirements**

* A dataset of 1 TiB or more
* A bucket you control that can serve files publicly, such as S3, Cloudflare R2, or Google Cloud Storage. Encrypt sensitive data before you pack it: the pieces sit in this public bucket before any private deal exists
* A Filecoin Console account with funds. Create one with email, Google or your own wallet, and pay by card, USDC or USDFC. See [Networks and tokens](#networks-and-tokens) and the [Quickstart](../getting-started/quickstart.md)
{% endhint %}

## Networks and tokens

Archival storage runs on mainnet only. Every step spends real tokens.

**Mainnet:** set up and fund your account in the [Filecoin Console](https://pay.filecoin.cloud/console) with email, Google or your own wallet, and pay by USDC or USDFC. See the [Quickstart](../getting-started/quickstart.md). Already hold FIL and USDFC? You can deposit them directly.

## Fund your account

Archival storage deals are paid in USDFC through Filecoin Pay. How you deposit depends on the way you store: the client app, the agent skill, or the CLI. See [Archival storage](../store-data/cold-storage/cold-storage-for-archival-data.md).

## Step 1: Decide your terms

| Term | What you choose |
| --- | --- |
| Duration | 6 months or more |
| Retrievability, bandwidth, latency | The service levels providers must meet |
| IPNI indexing | Whether the data is findable by CID |
| Access | Public, or private to you and wallets you approve |

Storage costs $4 per TiB per month in total for the two copies. See [Pricing](../store-data/overview/pricing.md).

## Step 2: Store the dataset

Pick one way, then follow its steps in [Archival storage](../store-data/cold-storage/cold-storage-for-archival-data.md):

| Way | Best for |
| --- | --- |
| [FCSS client app](https://clients.fcss.fidl.tech) | A guided web flow |
| `fcss-client` agent skill | Letting an AI agent do everything needed to onboard two copies of your dataset |
| PoRep Market CLI | Scripting each step yourself |

Only the `ACTIVE` deal state means the data is stored.

## Step 3: Monitor

Check deal status and proofs in the client app, on the [dataset dashboards](https://status.fcss.fidl.tech), or with `client get-deals` in the CLI.

If a provider stops delivering, start a repair from the client app or the CLI. A repair moves the dataset to a new provider.

## Step 4: Retrieve

```sh
retrieval-client fetch --filpay-private-key-file ./client.key --cid <pieceCid> --out-dir ./downloads
```

Retrieval costs about $10 per TiB, with one free full retrieval of your dataset a year. Add `--dry-run` to see the cost first.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| A deal isn't `ACTIVE` | Wait for the provider to seal and prove it. Check its state with `client get-deals` |
| A provider stops meeting its terms | Start a repair from the client app or the CLI |

For other errors, see [Archival storage](../store-data/cold-storage/cold-storage-for-archival-data.md).

Prefer to have archival storage set up with you? [Schedule a call](https://filecoin.io) and we'll come back with a plan.

## Next steps

* [Archival storage](../store-data/cold-storage/cold-storage-for-archival-data.md)
* [Keep immutable, auditable records](keep-immutable-auditable-records.md)

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/guides/archive-large-datasets)
