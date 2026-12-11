---
description: >-
  Recover encryption keys, share access to encrypted files, and manage
  permissions for data stored on Filecoin.
---

# Keys and sharing

Keysmith manages recoverable keys for encrypted files. The Filecoin Encryption Envelope library uses those keys to encrypt and decrypt file contents. Both run in your application before upload and after retrieval.

Start with [Encryption](README.md) for the complete storage example.

## Group keys and groups

A **group key** is the root of a tree of encryption keys. Keysmith derives it from the owner's wallet signature over a **group key id**, 16 random bytes the application chooses. The id is independent of data set and provider identifiers, so copying an encrypted piece to another provider does not change its key.

A **group** is a named subtree within a group key. Groups can contain other groups: a holder of `app-data` can derive keys for `app-data/notes`, but a holder of `app-data/notes` cannot derive keys for its parent or sibling groups.

Each **piece** gets its own key, derived from its group's key and a random salt. Generate a fresh salt and key for every new encrypted object, including a replacement for an existing file. A piece can also belong directly to the group key without a group.

Group paths affect key derivation. Each name is 1 to 32 lowercase letters, digits, `.`, `_` or `-`, starting with a letter or digit, and a path has up to 8 names joined with `/`. Keep names stable: renaming or moving a group changes its keys. Use opaque names when descriptive ones would expose sensitive information.

{% hint style="warning" %}
Keysmith 0.2.0 and later use format 2, which renamed keyspaces to group keys and scopes to groups. Data encrypted with keysmith 0.1.0 can't be opened with later versions.
{% endhint %}

## Recovery metadata

Encryption keys stay off chain. The application supplies two kinds of public metadata:

| Location | What it records | Purpose |
| --- | --- | --- |
| Each piece's envelope | Owner, group key id, group, and salt | Identify the key needed to decrypt that piece. |
| Data set metadata | Group key id and a public commitment | Select keys for new writes and check a recovered key. |

Generate the envelope entries with [`pieceMetadata()`](https://github.com/FilOzone/synapse-sdk/blob/master/packages/keysmith/README.md#api). Generate the data set entries with `dataSetMetadata()` and pass them explicitly through the SDK's `metadata` option; Synapse does not derive or add them automatically.

The envelope travels with the encrypted piece and identifies its group key. Group names, owner addresses, and salts are visible without a key. Do not put secrets in these fields.

## Recover keys

Recovery requires the owner's wallet, a compatible signer that produces the same signature for the same message, and access to the encrypted bytes and their envelopes. It cannot recover a lost wallet or missing stored data.

A compatible externally owned account (EOA) wallet can sign without exposing its private key. Keysmith requires ECDSA owner signatures; smart-contract accounts cannot initialize a group key.

Approve key-derivation requests only in applications you trust; anyone who obtains that signature can derive the group key's keys.

Read the group key id from the piece's envelope with `readPieceMetadata()` and check that its owner matches the account you expect. Call [`deriveGroupKey()`](https://github.com/FilOzone/synapse-sdk/blob/master/packages/keysmith/README.md#api) with that group key id and owner. Use a data set's commitment only when its group key id matches the one in the envelope.

With a commitment, Keysmith signs once and checks the derived key against it. Without one, it signs twice to check deterministic signing.

Pass the recovered key to [`keyResolver()`](https://github.com/FilOzone/synapse-sdk/blob/master/packages/keysmith/README.md#api) when decrypting. Keysmith derives the piece key from that piece's metadata, even if its copy has moved to another data set.

## Share access

A **grant** wraps a key for a recipient. Your application delivers and stores the grant; issuing one does not require rewriting the encrypted piece or storing a key on chain.

| Key shared | What the recipient can decrypt |
| --- | --- |
| Group key | Every piece under the group key. |
| A group's key | Pieces in that group and its descendants, including future pieces. |
| Piece key | One piece. Keysmith refuses piece grants for writing new objects. |

Recipients need a local private key to unwrap grants. A browser wallet that keeps its private key inaccessible cannot unwrap one directly. Keep the complete grant alongside its key so Keysmith can check what the key covers. A bare grant does not prove who issued it; verify a received key's origin before using it for new uploads.

## Permissions and access changes

Holding a group key or a group's key enables both encryption and decryption beneath it. Storage write permission is separate. When delegating uploads, align the session key's permissions with the encryption keys it receives.

Revoking a session key does not erase encryption keys already shared. Creating a child group also leaves an ancestor-key holder with access. To exclude that holder from new versions, create a new group key and re-encrypt the content with new keys. Previously shared keys and copies remain usable.

For API details, see [Keysmith](https://github.com/FilOzone/synapse-sdk/blob/master/packages/keysmith/README.md#api) and the [encryption envelope](https://github.com/FilOzone/synapse-sdk/blob/master/packages/filecoin-encryption-envelope/README.md).

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/store-data/overview/encryption/keys-and-sharing)
