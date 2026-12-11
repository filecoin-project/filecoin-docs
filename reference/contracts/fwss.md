---
description: >-
  The functions of the Filecoin Warm Storage Service (FWSS) contract, grouped by who calls them.
---

# Filecoin Warm Storage Service contract

**FWSS runs warm storage on Filecoin Cloud.** It keeps the list of approved providers, sets prices, and connects storage proofs to payments:

* In **Filecoin Pay**, it is the operator that creates and manages payment rails for each data set.
* In the **PDP Verifier**, it is the listener. The PDP Verifier calls FWSS when data sets and pieces change and when proofs pass.

Source: [FilOzone/filecoin-services](https://github.com/FilOzone/filecoin-services). Addresses: [Contract addresses](addresses.md).

Call FWSS at its proxy address for both transactions and reads. Since FWSS 1.5.0, the proxy also serves the read functions that used to live in the separate FilecoinWarmStorageServiceStateView contract. The old StateView contracts are still deployed, but new integrations should read from the FWSS proxy.

**Storage terms.** Since FWSS 1.6.0, the owner registers storage terms, each a fixed currency and price. Each new data set picks its terms when it's created and keeps them for its whole life, so a later price change only affects new data sets. Data sets created before 1.6.0 keep the original (legacy) terms. Read a data set's terms with `getDataSetV2(dataSetId)` and list a wallet's data sets with `getClientDataSetsV2(client, offset, limit)`.

## Main contract

### Functions a client calls

| Function | What it does |
| --- | --- |
| `terminateService(dataSetId)` | Ends storage for a data set and its payments |
| `topUpCDNPaymentRails(dataSetId, cdnAmountToAdd, cacheMissAmountToAdd)` | Adds funds for FilBeam downloads |
| `terminateCDNService(dataSetId)` | Stops FilBeam downloads for a data set |

### Functions a provider calls

| Function | What it does |
| --- | --- |
| `retargetDataSetPayee(dataSetId)` | After the registry owner changes a provider's payee, moves a live data set's payment rails to the new payee. The provider's current worker calls it |

### Functions other contracts call

You don't call these. The **PDP Verifier** calls `dataSetCreated`, `piecesAdded`, `piecesScheduledRemove`, `possessionProven`, `nextProvingPeriod` and `dataSetDeleted`. **Filecoin Pay** calls `validatePayment` and `railTerminated`.

### Owner-only functions

`addApprovedProvider`, `removeApprovedProvider`, `configureProvingPeriod`, `announceMigration` and `migrate`. These manage the approved list, proving settings and upgrades.

## Read functions

Read-only. Call them on the FWSS proxy.

| Function | Returns |
| --- | --- |
| `getDataSet(dataSetId)` | A data set's details |
| `getClientDataSets(client)` | The data sets a wallet pays for |
| `getDataSetMetadata(dataSetId, key)`, `getAllDataSetMetadata(dataSetId)` | Data set metadata |
| `getDataSetPayerAndRailId(dataSetId)` | The payer and payment rail of a data set |
| `getDataSetStatus(dataSetId)` | Whether a data set is active |
| `getApprovedProviders(offset, limit)` | Approved provider IDs |
| `isProviderApproved(providerId)` | Whether a provider is approved |
| `getCurrentPricingRates()` | Current storage prices |
| `provingDeadline(setId)`, `provenThisPeriod(dataSetId)` | Proving deadline, and whether the current period is proven |
| `railToDataSet(railId)` | The data set behind a payment rail |

## Next steps

* [Pricing](../../store-data/overview/pricing.md): what warm storage costs.
* [PDP Verifier contract](pdp-verifier.md): the contract that checks storage proofs.
* [Filecoin Pay contract](filecoin-pay.md): the contract that pays providers.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/reference/contracts/fwss)
