---
description: >-
  Software components, sealing processes, and system design for storage provider operations.
---

# Architecture

{% hint style="info" %}
This page describes the older `lotus-miner`, `lotus-worker` and Boost stack. [Curio](https://docs.curiostorage.org/) replaces all three, and Boost doesn't work with current Curio releases. The concepts still apply. To set up a provider today, see [Build a sealing cluster](../../provide-storage/build-a-sealing-cluster.md) or [Switch from lotus-miner to Curio](../../provide-storage/switch-from-lotus-miner-to-curio.md).
{% endhint %}

This section covers the software stack, sealing pipeline, and operational tooling that storage providers use to run their systems.

## Table of contents

* [Software components](lotus-components.md) — the major Lotus components in a storage provider setup
* [Storage provider automation](lotus-automation.md) — one-click deployment tools for the Lotus and Boost stack
* [Sealing pipeline](sealing-pipeline.md) — the step-by-step process of preparing sectors for storage
* [Sealing rate](sealing-rate.md) — factors that determine how fast a provider can seal new sectors
* [Sealing as a service](sealing-as-a-service.md) — outsourcing sector sealing to third-party providers
* [Network indexer](network-indexer.md) — how the IPNI maps content identifiers to storage providers

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill\_Page+URL=https://docs.filecoin.io/storage-providers/architecture)
