---
description: >-
  The PoRep Market contracts behind archival storage: how deals are
  matched to providers, how storage is checked, and how providers are paid.
---

# PoRep Market contracts

**The PoRep Market is the set of contracts behind Filecoin archival storage.** It matches each client deal to a storage provider's offer, checks that the provider sealed the data, and controls when Filecoin Pay pays the provider.

Source: [fidlabs/porep-market](https://github.com/fidlabs/porep-market). Addresses: [Contract addresses](addresses.md#archival-storage-porep-market). Archival storage runs on Mainnet only.

## The contracts

| Contract | What it does |
| --- | --- |
| PoRep Market | Holds each deal's terms and state, decides what each provider is owed, and moves deals through their lifecycle |
| SP Registry | Lists archival storage providers and their offers, picks the offer for each new deal, and tracks each provider's free, reserved and committed capacity |
| Sector Evidence Adapter | Checks that the provider sealed every piece of the deal into its sectors, and that those sectors are still proven |
| Validator and Validator Factory | One Validator per deal, created by the factory. It is the Filecoin Pay operator for the deal's payment rail, and asks the PoRep Market how much to pay at each settlement |
| SLI Oracle and SLI Scorer | Record providers' measured service levels (retrievability, bandwidth, latency, indexing) and check them against the deal's terms at each settlement |
| PoRep Market View Helper | Read-only views of deals, for tools and dashboards |

**Two registries.** The PoRep Market's SP Registry is separate from the [Service Provider Registry](service-provider-registry.md) that warm storage uses. A provider that offers both kinds of storage registers in both. Archival storage providers first register their organization at [peertopool.fidl.tech](https://peertopool.fidl.tech/), and approved providers are listed in the [archival storage provider directory](https://peertopool.fidl.tech/directory).

## How a deal works

1. **Providers publish offers** in the SP Registry: the deal sizes and durations they accept, their price, and the service levels they promise.
2. **The client proposes a deal** for a dataset's manifest, with the service levels it needs. The PoRep Market matches it to an eligible offer and reserves the provider's capacity. The deal starts in the `ACCEPTED` state.
3. **Two copies, two providers.** Each dataset is stored as two deals. The market never matches the same provider organization twice for the same client and manifest, so the two copies always sit with different providers.
4. **The client sets up payment.** A Validator is created for the deal, and a Filecoin Pay rail opens from the client to the provider.
5. **The provider seals the data.** It seals every piece with a notification that the Sector Evidence Adapter checks against the manifest.
6. **The deal activates.** Once every piece is proven, the deal moves to `ACTIVE`, its service period starts, and payment starts.
7. **Settlement.** Filecoin Pay settles the rail through the Validator. The provider is paid only while it meets the deal's terms. A 0.5% Filecoin Pay network fee comes off when payments settle.
8. **The deal ends** as `FINALIZED` after its service period, or as `EARLY_TERMINATED` if it ends early. A deal can also end as `REJECTED` or `EXPIRED` before it activates.

Deals use 32 GiB sectors only, last at least 6 months, and count a month as 30 days.

## Tools

* [PoRep Market CLI](https://github.com/fidlabs/filecoin-porep-market-tooling): client and provider commands for every step above.
* [`fcss-client` agent skill](https://github.com/fidlabs/agent-skills): does everything needed to onboard two copies of a dataset.
* [FCSS client app](https://clients.fcss.fidl.tech): a guided web flow for clients.

## Next steps

* [Archival storage](../../store-data/cold-storage/cold-storage-for-archival-data.md): store a dataset with archival storage.
* [Provide archival storage](../../provide-storage/provide-archival-storage.md): take archival storage deals as a provider.
* [Filecoin Pay contract](filecoin-pay.md): the contract that pays providers.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/reference/contracts/porep-market)
