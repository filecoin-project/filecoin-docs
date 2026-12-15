---
description: >-
  Storage onramps are services that store data on Filecoin for you behind a
  familiar interface; Fil One, Akave, Lighthouse and CID Gravity are some of
  them.
---

# Storage onramps

**Storage onramps are services that store data on Filecoin for you behind a familiar interface, such as an S3-compatible API or a web app.** Fil One, Akave, Lighthouse and CID Gravity are some of them, each with its own docs and billing.

## When to use a storage onramp

Pick a storage onramp if you want:

* A familiar interface, such as an S3-compatible API.
* Simple billing, without managing tokens or deposits.
* Filecoin-backed storage without running anything yourself.

If you want to control providers, copies and payments yourself, use [Filecoin warm storage](../README.md) directly.

## Fil One

Fil One is object storage that works like Amazon S3, backed by Filecoin. Point any S3 tool or SDK at its endpoint and store data as you do today. Pricing is a flat rate per terabyte, with no fees for downloading your data.

Best for teams that want to switch from S3 without changing their code.

Buckets are private by default, and objects are encrypted at rest. Access keys can be limited to one bucket. See the [Fil One docs](https://docs.filone.com) for the endpoint, SDKs and API reference.

## Akave

Akave provides open network object storage and data lakes backed by Filecoin, with built-in encryption.

See the [Akave docs](https://docs.akave.xyz/).

## Lighthouse

[Lighthouse](https://lighthouse.storage/) offers permanent, open network storage powered by Filecoin.

## CID Gravity

[CID Gravity](https://app.cidgravity.com/) is a web app for uploading files to Filecoin and IPFS.

## Not sure which to use?

See [Choose a storage option](../../getting-started/choose-a-storage-option.md).

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/store-data/tools/storage-onramps)
