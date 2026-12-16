---
description: >-
  Filecoin archival storage preserves large datasets as sealed,
  verifiable copies with storage providers, under deals with service-level
  terms that the client sets.
keywords: "Filecoin archival storage, archival storage, PoRep Market, data preservation, Singularity, paid retrievals"
---

# Filecoin archival storage

Filecoin archival storage is the archival storage option of [Filecoin Onchain Cloud](README.md), next to the Filecoin Warm Storage Service (FWSS). It gives clients verifiable, off-site preservation for datasets of 1 TiB and up.

Each dataset is stored as two sealed copies, with two separate storage providers, for $4 per TiB per month in total. The client sets the terms of each deal: how long the data is kept, and the service levels the provider must meet for retrievability, bandwidth, latency, and IPNI indexing. Providers prove the data with Proof of Replication (PoRep) and Proof of Spacetime, and are paid in USDFC through Filecoin Pay only while they meet those terms.

## When to use archival storage

Archival storage is a good fit when you need:

* **Long-term preservation** of a large dataset, such as research data, media archives, or enterprise backups, that is read rarely.
* **Enforceable service levels** written into an on-chain deal, not a vendor's promise.
* **Control over access.** A deal is either public, so anyone can retrieve the data, or private, so only the client and the wallets it authorizes can.

For data that applications read often, use the [Filecoin Warm Storage Service](README.md#choose-a-service) instead.

## How it works

1. **Prepare the dataset.** [Singularity](https://github.com/data-preservation-programs/singularity) packs the raw files into CAR files. Each CAR file is a piece with a PieceCID. A manifest lists every piece in the dataset.
2. **Publish the pieces.** The client uploads the pieces and the manifest to storage it controls, such as an S3, Cloudflare R2, or Google Cloud Storage bucket, so providers can download them. The client's machine can then go offline.
3. **Propose two deals.** The client proposes one deal per copy on the [PoRep Market](https://github.com/fidlabs/porep-market) with the manifest URL and the deal terms. The market matches each copy to a provider offer that meets those terms, reserves the provider's capacity, and never puts both copies with the same provider organization.
4. **Fund the deals.** The client creates each deal's payment rail in Filecoin Pay and deposits USDFC.
5. **Send the pieces.** The client submits every piece to the provider's Curio as a DDO deal.
6. **Store and prove.** The provider downloads the pieces and seals them into 32 GiB sectors, each with a placement notification the market checks against the manifest. Once every piece is proven, the deal becomes active, and payments start.
7. **Get paid only while the terms are met.** An oracle records each provider's service-level indicators on chain. When the payment rail settles, the deal's validator pays the provider only while it meets the deal's terms.

Since the Solstice upgrade ([FIP-0118](https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0118.md)) ended DataCap, the PoRep Market checks storage through sector placement evidence instead of DataCap allocations.

## Tools

Archival storage has the same kinds of tools as warm storage, for clients, agents, and providers:

| Tool | What it does |
| --- | --- |
| [PoRep Market CLI](https://github.com/fidlabs/filecoin-porep-market-tooling) | Command-line deal making for clients, and onboarding and offer management for providers |
| [FCSS client app](https://clients.fcss.fidl.tech) | A web app for clients: sign up, review and fund a storage term, follow deal status and storage proofs, and repair a dataset |
| [`fcss-client` agent skill](https://github.com/fidlabs/agent-skills/tree/main/fcss-client) | Does everything needed to onboard two copies of a dataset |
| [Dataset dashboards](https://status.fcss.fidl.tech) | Review each dataset's deals, providers, and storage status |
| SLA dashboards | Track each provider's service levels against the deal terms. Coming soon |
| [Paid retrievals](https://github.com/fidlabs/large-paid-retrievals) | A retrieval client for dataset consumers, and a proxy that lets providers charge for retrievals through Filecoin Pay |
| Repairs | A repair moves your dataset to a new provider. Start it from the client app's dashboard or the PoRep Market CLI |
| [Provider registration](https://peertopool.fidl.tech/) | Provider sign-up with KYC, and the public [directory of archival storage providers](https://peertopool.fidl.tech/directory) |

## Pricing

Storage costs $4 per TiB per month in total for the two copies, for a term of at least 6 months. Retrieval costs about $10 per TiB, with one free full-dataset retrieval a year. Storage proofs and heartbeat checks are always free. The client app has two tiers today:

* **Archive** for static data you rarely access.
* **Backup**, which adds continuous heartbeat monitoring and a deal health dashboard.

## Store a dataset

{% hint style="warning" %}
**Archival storage runs on Filecoin mainnet.** Proposing deals and depositing USDFC spend real FIL and USDFC.
{% endhint %}

You need:

* A dataset of 1 TiB or more.
* A bucket you control that can serve the pieces publicly, such as AWS S3, Cloudflare R2, Google Cloud Storage, or another S3-compatible service.
* A wallet with FIL for gas and USDFC to pay for storage. A Lotus wallet keeps the private key out of the tooling.

{% tabs %}
{% tab title="AI agent" %}
The `fcss-client` skill needs only Docker, Docker Compose, git, Python 3.10 or newer, curl, and jq. It installs Singularity, the PoRep Market CLI, and rclone on its own. Add it to your agent, then ask the agent to archive your dataset on Filecoin:

```sh
npx skills add fidlabs/agent-skills --skill fcss-client
```

The skill does everything needed to onboard two copies of your dataset.
{% endtab %}

{% tab title="CLI" %}
Prepare the dataset with Singularity and publish the pieces and manifest first. Then install the [PoRep Market CLI](https://github.com/fidlabs/filecoin-porep-market-tooling), which needs Python 3.10 or newer:

```sh
git clone https://github.com/fidlabs/filecoin-porep-market-tooling
cd filecoin-porep-market-tooling
python3 -m pip install -r requirements.txt
cp .env.mainnet .env
```

Set your wallet in `.env`. Then, for each of the two copies, propose a deal, initialize its payment rail, send its pieces to the provider, and fund it:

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

Every transaction asks you to confirm before it is sent. `client get-deals` shows whether the market matched your deal; only the `ACTIVE` state means the data is stored.
{% endtab %}

{% tab title="Web app" %}
1. Create an account in the [FCSS client app](https://clients.fcss.fidl.tech/signup), verify your email, and complete identity verification.
2. Prepare your dataset and publish its manifest, following the app's data preparation guide.
3. Review the size and price of your storage term, then approve the deal from your wallet.
4. Follow deal status and storage proofs from your dashboard for the life of the term.
{% endtab %}
{% endtabs %}

## Retrieve a dataset

Providers serve archival storage data from an unsealed copy over HTTP, one piece at a time. Retrieval costs about $10 per TiB, with one free full-dataset retrieval a year.

[`retrieval-client`](https://github.com/fidlabs/large-paid-retrievals#for-dataset-consumers) finds the providers that store each piece, compares their prices, pays when needed, and downloads the CAR files. Repeat `--cid` for several pieces:

```sh
retrieval-client fetch --filpay-private-key-file ./client.key --cid <pieceCid> --out-dir ./downloads
```

Add `--dry-run` to see the cost without paying. Anyone can retrieve a public deal's data. Only the client can retrieve a private deal's data, unless it signs a retrieval voucher for another wallet with `client sign-retrieval-voucher`.

## Monitor and repair

* **Deals and datasets.** The client app's dashboard, the [dataset dashboards](https://status.fcss.fidl.tech), or `client get-deals` in the CLI show each deal's state, providers, and storage proofs.
* **Service levels.** Each deal's payments already depend on the provider's service levels. SLA dashboards that show them over time are coming soon.
* **Repairs.** If a provider stops delivering, start a repair from the client app's dashboard or the PoRep Market CLI. A repair moves your dataset to a new provider.

## Provide archival storage

Archival storage deals are sealed PoRep deals, so archival storage providers run a PoRep sealing cluster. See [Provide archival storage](../../provide-storage/provide-archival-storage.md) to register, publish offers, and take archival storage deals.

## Learn more

* [PoRep Market contracts](https://github.com/fidlabs/porep-market): deal lifecycle, provider registry, and payment validation
* [PoRep Market CLI](https://github.com/fidlabs/filecoin-porep-market-tooling): client and provider workflows
* [`fcss-client` skill](https://github.com/fidlabs/agent-skills/tree/main/fcss-client)
* [Paid retrievals](https://github.com/fidlabs/large-paid-retrievals): protocol, pricing, and the provider proxy
* [Singularity](https://github.com/data-preservation-programs/singularity): data preparation

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/build/filecoin-onchain-cloud/fcss)
