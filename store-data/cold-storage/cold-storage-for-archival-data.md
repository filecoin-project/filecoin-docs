---
description: >-
  Filecoin archival storage keeps backups, media archives and research datasets
  of 1 TiB or more for years, at a lower cost than warm storage.
---

# Archival storage

**Filecoin archival storage keeps backups, media archives and research datasets of 1 TiB or more for years, at a lower cost than warm storage.** Each dataset is stored as two sealed copies, with two separate storage providers, for $4 per TiB per month in total. Each copy is stored under a deal whose terms you set: how long, and how quickly data must be retrievable. Providers prove every day that they still hold the data, and are paid in USDFC only while they meet those terms.

## When to use it

Use archival storage when you need:

* **Long-term storage** of a large dataset that you rarely read, such as research data, media archives or backups.
* **Service levels you can enforce,** written into an onchain deal rather than a vendor's promise.
* **Control over access.** A deal is either public, so anyone can retrieve the data, or private, so only you and the wallets you approve can.

For data your app reads often, use [warm storage](../warm-storage/upload-data.md).

## How it works

1. **Prepare the dataset.** Pack your files into CAR files, called pieces, with a manifest that lists them. The `fcss-client` agent skill does this for you, and the client app links to the same guide. If the data is sensitive, encrypt the files before you pack them: the pieces sit in a public bucket before any private deal exists.
2. **Publish the pieces.** Upload the pieces and the manifest to storage you control, such as an S3, Cloudflare R2 or Google Cloud Storage bucket, so providers can download them.
3. **Propose two deals.** Propose one deal per copy on the [PoRep Market](https://github.com/fidlabs/porep-market) with your terms. The market matches each copy to a provider that meets them, and never puts both copies with the same provider.
4. **Fund the deals.** Deposit USDFC in Filecoin Pay.
5. **Send the pieces to the providers.** Each piece is submitted to the provider's Curio as a deal, so the provider knows what to download.
6. **Providers store and prove.** Each provider downloads the pieces, seals them, and proves every day that it still stores them. Payments start once every piece is proven.
7. **Providers are paid only while they meet those terms.**

## Store a dataset

Archival storage runs on Filecoin mainnet, so every step spends real FIL and USDFC.

You need:

* A dataset of 1 TiB or more.
* A bucket you control that can serve the pieces publicly (S3 or S3-compatible). Encrypt sensitive data before you pack it: the pieces sit in this public bucket before any private deal exists.
* A wallet with FIL for gas and USDFC for storage.

{% tabs %}
{% tab title="Agent" %}
Add the `fcss-client` skill to your agent, then ask it to archive your dataset on Filecoin:

```sh
npx skills add fidlabs/agent-skills --skill fcss-client
```

The skill does everything needed to onboard two copies of your dataset. The skill needs Docker, Docker Compose, git, Python 3.10 or newer, curl and jq.
{% endtab %}

{% tab title="CLI" %}
Prepare the dataset and publish its pieces and manifest, following the data preparation guide in the [FCSS client app](https://clients.fcss.fidl.tech). Then install the [PoRep Market CLI](https://github.com/fidlabs/filecoin-porep-market-tooling) (Python 3.10 or newer):

```sh
git clone https://github.com/fidlabs/filecoin-porep-market-tooling
cd filecoin-porep-market-tooling
python3 -m pip install -r requirements.txt
cp .env.mainnet .env
```

Set your wallet in `.env`. Then, for each of the two copies, propose a deal, set up its payment, send its pieces to the provider, and fund it:

```sh
python3 ./porep_tooling_cli.py client propose-deal <manifest-url> \
  --price-per-tib-per-month 2 --duration-months <months> \
  --retrievability-pct <pct> --bandwidth-mbps <mbps> --latency-ms <ms> \
  --indexing-pct <pct> --deal-type <public|private>
python3 ./porep_tooling_cli.py client init-deal <deal-id>
python3 ./porep_tooling_cli.py client submit-ddo <deal-id>
python3 ./porep_tooling_cli.py client deposit-for-deals <deal-id>
```

Run the four commands once per copy. Each copy costs $2 per TiB per month, $4 in total. The market puts the second copy with a different provider from the first.

The CLI asks you to confirm each transaction. `client get-deals` shows your deals; only `ACTIVE` means the data is stored.
{% endtab %}

{% tab title="Web app" %}
1. Create an account in the [FCSS client app](https://clients.fcss.fidl.tech/signup) and verify your identity.
2. Prepare your dataset and publish its manifest, following the app's guide.
3. Review the size and price, then approve the deal from your wallet.
4. Follow deal status and proofs from your dashboard.
{% endtab %}
{% endtabs %}

## Retrieve a dataset

Providers serve your data over HTTP, one piece at a time. Retrieval costs about $10 per TiB, and one full retrieval of your dataset a year is free.

[`retrieval-client`](https://github.com/fidlabs/large-paid-retrievals#for-dataset-consumers) finds the providers, compares prices, pays when needed, and downloads:

```sh
retrieval-client fetch --filpay-private-key-file ./client.key --cid <pieceCid> --out-dir ./downloads
```

Add `--dry-run` to see the cost without paying.

## Monitor and repair

* **Deals:** check status and proofs in the client app, the [dataset dashboards](https://status.fcss.fidl.tech), or with `client get-deals`.
* **Repairs:** if a provider stops delivering, start a repair from the client app or the CLI. A repair moves your dataset to a new provider.

## Pricing

Archival storage costs $4 per TiB per month in total for the two copies, for a term of at least 6 months. Retrieval costs about $10 per TiB, with one free full retrieval of your dataset a year. See [Pricing](../overview/pricing.md).

## Manual storage deals

To make Filecoin storage deals directly, without the PoRep Market, see [Manual storage deals](../../protocol/manual-storage-deals.md).

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/store-data/cold-storage/cold-storage-for-archival-data)
