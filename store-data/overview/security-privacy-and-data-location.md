---
description: >-
  Data in Filecoin warm storage is public by default and readable by anyone with its
  CID; encrypt before upload for privacy, choose providers by region for data
  location, and audit every proof and payment onchain.
---

# Security, privacy and data location

**You choose which providers keep your data, you can audit every proof and payment onchain, and you control who can read it.** Warm storage is public by default: anyone with a file's ID can download it. To keep data private, encrypt it before you upload, so providers store bytes they can't read. For access-controlled storage, use a private archival storage deal or [Fil One](https://fil.one), which keeps buckets private by default and scopes access keys to a bucket.

## Who can read your data

* **Warm storage.** Providers serve your files over HTTPS to anyone who has the PieceCID. Links are not secret. Providers can also read what they store.
* **Archival storage.** Each deal is public or private. Anyone can retrieve a public deal's data. Only you, and wallets you approve, can retrieve a private deal's data.

If your data is sensitive, encrypt it first.

## Encrypt before you upload

Encrypt files on your own machine, then upload the encrypted files. You keep the keys, and Filecoin never sees them. To read the data later, download it and decrypt it with your key.

See [Encryption](encryption/README.md) and [Privacy and access control](privacy-and-access-control.md) for more on encrypting data and controlling who can access it.

## Control who can store and delete

Only your wallet can pay for storage. To let an app or agent store data for you, give it a session key: it can upload and delete, but it can't move your funds, and you can revoke it at any time. See [Delegate access with session keys](../warm-storage/delegate-access-with-session-keys.md).

## Where your data is stored

Providers are independent operators, listed onchain in the [Service Provider Registry](../../reference/contracts/service-provider-registry.md). By default the SDK picks providers for you. You can choose specific providers instead, for example to keep copies in one region. See [Select providers by region](../../guides/select-providers-by-region.md).

## Proof that your data is intact

* Providers prove they have your data in every proving period, and each proof is recorded onchain.
* The PieceCID is made from your data, so the CLI and SDK can check that what you download is exactly what you stored.

See [Reliability and proofs](reliability-and-proofs.md).

## Deleting data

You can delete one file or a whole data set. The provider records each deletion onchain and removes the files from its disks. See [Manage data sets](../warm-storage/manage-data-sets.md) for how to delete data and track each deletion.

## Common questions from security teams

| Question | Answer |
| --- | --- |
| Does Filecoin warm storage encrypt my data? | Not by default. Encrypt before you upload. See [Encryption](encryption/README.md). [Fil One](https://fil.one) encrypts objects at rest by default, but its storage operator holds the keys, so encrypt before you upload if you need to hold them yourself. |
| Who can download my data? | Anyone with its ID, for warm storage. Only you, for a private archival storage deal. |
| Can I keep data in one region? | Yes, by choosing providers in that region. |
| Can I audit storage and payments? | Yes. Every proof and payment is onchain. |
| What about certifications and contracts? | [Schedule a call](https://filecoin.io) with our team. |

## Next steps

* [Keep immutable, auditable records](../../guides/keep-immutable-auditable-records.md): check your storage from the onchain record.
* [Choose a storage option](../../getting-started/choose-a-storage-option.md).
* [Enterprise developers](../../getting-started/paths/enterprise-developers.md): storing company data on Filecoin.
* [AI developers](../../getting-started/paths/ai-developers.md): storing agent memory, datasets and model weights.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/store-data/overview/security-privacy-and-data-location)
