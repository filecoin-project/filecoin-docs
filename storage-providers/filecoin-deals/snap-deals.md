---
description: >-
  Snap Deals are a way to convert Committed Capacity sectors (that store no real
  data) into data sectors to be used for storing actual data.
---

# Snap deals

Instead of destroying a previously sealed sector and recreating a new sector that needs to be sealed, Snap Deals allow data to be ingested into CC-sectors without the requirement of re-sealing the sector.

## Why would you do snap deals?

There are two main reasons why a storage provider could be doing Snap Deals, also known as _“snapping up their sectors”_ in the Filecoin community:

* The first reason is to raise an older sector's storage power. Since the Solstice upgrade (October 2026), snapping data into a CC sector gives it 10x storage power, without DataCap. CC sectors sealed after Solstice already have 10x power.
* The second reason applies to storage providers who decide to start sealing CC-sectors, but later then fill them with client data. When you start as a storage provider or when you expand your storage capacity, it might be a good idea to fill your capacity with CC-sectors in the absence of client deals. Not only do you start earning block rewards over that capacity, but more importantly, you can plan the sealing throughput, and balance your load over the available hardware. If your [sealing rate](../architecture/sealing-rate.md) is 3 TiB/day, it makes no sense to feed 5 TiB/day into the pipeline. This creates congestion and possibly negative performance. If you are sealing 3 TiB/day for 33 days in a row, you end up with 99 TiB of sealed sectors that were sealed evenly and consistently. If you then take on a 99 TiB client deal, the only thing required is to snap up the sectors.

Snapping up sectors with snap deals puts a lot less stress on the storage provider’s infrastructure. The only task that is executed from the [sealing pipeline](../architecture/sealing-pipeline.md) is the replica-update and prove-replica-update phase, which is similar to the PC2 process. The CPU-intensive PreCommit 1 phase is not required in this process.

Do not forget to provide the collateral funds when a snap raises a sector's power. If the sector wasn't already at 10x power, the snap recalculates its initial pledge, and you must lock the difference before the update succeeds. A snap onto a sector already at 10x doesn't change its pledge.



[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill\_Page+URL=https://docs.filecoin.io/storage-providers/filecoin-deals/snap-deals)
