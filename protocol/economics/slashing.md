---
description: >-
  What triggers slashing on Filecoin, how much a fault costs, and when fault
  fees stop.
---

# Slashing

**Slashing is the set of penalties the network applies when a storage provider fails to keep its sectors available, ends a sector early, or acts maliciously against consensus.**

For how proofs work, see [Storage proving](storage-proving.md). If you run a provider, see [Monitor proofs and faults](../../provide-storage/monitor-proofs-and-faults.md).

## Storage fault penalties

A sector becomes _faulty_ when its provider misses a WindowPoSt. It loses its storage power immediately, which lowers the provider's chance of winning block rewards.

| Penalty | When it applies |
| --- | --- |
| Fault fee | For each day a sector stays faulty. The fee is based on 3.51 days of the sector's expected block rewards. |
| Termination fee | When a sector is terminated, whether the provider ends it or the network does. The network terminates a sector that has been faulty for 42 days in a row. |

Penalty payments are burned: they go to the burn account `f099`. A fee that a provider can't pay right away becomes _fee debt_, which is paid from its block rewards as they become available.

## Consensus fault slashing

A provider that commits a consensus fault, meaning it acts maliciously against the network's consensus, is slashed. This is a separate penalty from the storage fault penalties above.

## Missed proofs and recovery

If a missed WindowPoSt causes a new fault, [FIP-0002](https://github.com/filecoin-project/FIPs/blob/master/FIPS/fip-0002.md) gives the provider until the sector's next daily deadline to recover before fault fees start.

Once the provider declares recovery and submits a valid WindowPoSt, the sector regains its power. Fault fees stop, but earlier charges still apply.

## Next steps

* [Committed capacity](committed-capacity.md): storage a provider must keep online to avoid these penalties.
* [Block rewards](block-rewards.md): what a provider earns when it wins a block.
* [The FIL token](../fil/the-fil-token.md): what FIL pays for, its supply and its units.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/protocol/economics/slashing)
