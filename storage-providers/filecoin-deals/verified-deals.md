---
description: >-
  Verified deals and Filecoin Plus ended with the Solstice upgrade in October
  2026. This page explains what changed for storage providers.
---

# Verified deals

**Filecoin Plus and verified deals ended with the Solstice network upgrade** (network version 29, [FIP-0118](https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0118.md)), which activated on Mainnet on 19 October 2026.

Before Solstice, a client whose use case was approved by Filecoin Plus allocators received _DataCap_. Deals that used DataCap were _verified deals_, and the sectors that held them earned 10x quality-adjusted power (QAP). That gave storage providers a reason to look for verified clients.

## What changed at Solstice

* **Every new sector gets 10x quality-adjusted power for its whole life,** whether it holds client data or not. Committed capacity sectors and SnapDeals into them get 10x too.
* **DataCap is gone.** No new DataCap is minted or allocated. Unused DataCap balances can't be used, and pending allocations can't be claimed.
* **Existing sectors keep the power they had.** A provider can upgrade an existing sector to 10x with `UpgradeSectorQuality`, which also tops up the sector's initial pledge.
* **Existing claims are historical records.** They no longer affect power or how long a sector can be extended.
* **The initial pledge formula is unchanged,** but it now uses the 10x power of every new sector, so plan your collateral for 10x power. Penalties for faults scale with power in the same way. See [FIL collateral](../filecoin-economics/fil-collateral.md) and [Slashing](../filecoin-economics/slashing.md).
* **Part of each block reward now goes to services that bring paying clients,** and the consensus share steps down over time. See [Block rewards](../../protocol/economics/block-rewards.md).

## What this means for storage providers

You no longer need verified clients to earn the 10x multiplier. Client deals still matter for revenue: clients pay storage fees through the Filecoin Cold Storage Service (archival storage) and the Filecoin Warm Storage Service. See [How storage providers earn](../../provide-storage/how-storage-providers-earn.md).

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill\_Page+URL=https://docs.filecoin.io/storage-providers/filecoin-deals/verified-deals)
