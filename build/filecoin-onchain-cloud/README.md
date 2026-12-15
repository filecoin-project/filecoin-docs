---
description: >-
  Filecoin Onchain Cloud is a programmable storage, retrieval, and payments
  stack built on Filecoin, with a warm storage service and an archival storage
  service.
---

# Filecoin Onchain Cloud

Filecoin Onchain Cloud (FOC) is a programmable storage platform built on the Filecoin Virtual Machine. It combines storage, cryptographic storage verification, retrieval, and payments into one stack, and offers two storage services:

* **Filecoin Warm Storage Service (FWSS)** for data that applications read often. Providers keep the data unsealed and hot, and prove it with Proof of Data Possession (PDP).
* **Filecoin archival storage** for archives and large datasets that must be preserved and verifiable but are read rarely. Providers seal two copies of the data with Proof of Replication (PoRep) under deals with service-level terms the client sets.

Both services pay storage providers through Filecoin Pay, in USDFC, on on-chain payment rails.

## Choose a service

| | **Warm storage (FWSS)** | **Archival storage** |
| --- | --- | --- |
| **Best for** | Application data, media, agent artifacts, anything read often | Archives, research and enterprise datasets, backups, from 1 TiB up |
| **Proof** | PDP: providers answer random on-chain challenges on the stored data | PoRep and Proof of Spacetime: providers seal a unique replica and prove it every day |
| **Provider matching** | The FWSS contract selects providers from the on-chain registry | The PoRep Market matches each deal to a provider offer that meets the client's terms |
| **Price** | Fixed by the FWSS contract: $2.50 per TiB per month per copy, plus $0.12 per data set per month | $4 per TiB per month in total for the two copies |
| **Terms the client sets** | Number of copies | Duration (6 months or more), retrievability, bandwidth, latency, and IPNI indexing |
| **Copies** | One or more, chosen by the client; two by default | Two, with two different providers |
| **Retrieval** | Hot, over HTTPS, with Filecoin Beam for faster delivery | From the provider's unsealed copy, about $10 per TiB with one free full retrieval a year. Public, or limited to the client |
| **Start with** | [Synapse SDK](synapse-quickstart.md) | [Archival storage](fcss.md) |

If you only need a managed IPFS pinning-style workflow, start with [Filecoin Pin](../cookbook/filecoin-pin/README.md).

## Core components

| Component | Role |
| --- | --- |
| FWSS | Filecoin Warm Storage Service. Stores data with retrievability-oriented provider selection, proven with PDP. |
| Archival storage | Filecoin archival storage. Stores sealed copies of large datasets under deals with service-level terms, proven with PoRep. |
| PDP | Proof of Data Possession verifies that providers still hold warm data without requiring a full download. |
| PoRep Market | On-chain contracts that match archival storage deals to provider offers, track provider capacity, and pay providers only while they meet each deal's service levels. |
| Filecoin Pay | Payment rails fund storage and settle provider payments based on service delivery, for both services. |
| Filecoin Beam | Retrieval infrastructure for fast delivery of warm data. |
| Synapse SDK | TypeScript SDK for funding warm storage, selecting providers, uploading, downloading, and managing storage operations. |

## Developer paths

| Path | Use when | Start here |
| --- | --- | --- |
| Synapse SDK | You are building a JavaScript or TypeScript application that stores and retrieves warm data with FOC. | [FOC quickstart and Synapse docs](synapse-quickstart.md) |
| Filecoin Pin | You want a CLI or API path for pinning IPFS-compatible content to Filecoin-backed storage. | [Filecoin Pin](../cookbook/filecoin-pin/README.md) |
| Archival storage | You have a dataset of 1 TiB or more to preserve, and want to onboard it with a CLI, a web app, or an AI agent. | [Filecoin archival storage](fcss.md) |
| Warm storage provider | You want to sell FWSS storage from your own hardware (≈5 min Docker setup). | [Provide warm storage](../../provide-storage/provide-warm-storage.md) · [Curio-PDP](https://docs.curiostorage.org/getting-started/curio-pdp) |
| Archival storage provider | You run, or plan to run, a PoRep sealing cluster and want archival storage deals. | [Provide archival storage](../../provide-storage/provide-archival-storage.md) |
| Full FOC docs | You need the complete FOC guides, API reference, architecture, pricing, or contract references. | [docs.filecoin.cloud](https://docs.filecoin.cloud/) |

## Learn more

The FOC documentation is the source of truth for detailed warm storage docs, pricing, API references, and contract addresses:

* [FOC quick start](https://docs.filecoin.cloud/getting-started)
* [Architecture](https://docs.filecoin.cloud/core-concepts/architecture)
* [FWSS overview](https://docs.filecoin.cloud/core-concepts/fwss-overview)
* [PDP overview](https://docs.filecoin.cloud/core-concepts/pdp-overview)
* [Filecoin Pay overview](https://docs.filecoin.cloud/core-concepts/filecoin-pay-overview)
* [Synapse SDK guide](https://docs.filecoin.cloud/developer-guides/synapse)
* [Contract addresses](https://docs.filecoin.cloud/resources/contracts)

For archival storage, see [Filecoin archival storage](fcss.md), the [PoRep Market contracts](https://github.com/fidlabs/porep-market), and the [PoRep Market CLI](https://github.com/fidlabs/filecoin-porep-market-tooling).

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/build/filecoin-onchain-cloud)
