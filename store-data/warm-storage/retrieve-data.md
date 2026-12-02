---
description: >-
  Retrieve data from Filecoin Cloud by PieceCID over HTTPS from the storage
  provider; use `filecoin get` or the SDK's download to verify the bytes
  match.
---

# Retrieve data

**To get your data back, ask for it by its PieceCID.** The CLI and SDK download it from a provider over HTTPS and check that the bytes match the PieceCID. A plain download link is faster to share but checks nothing.

## Retrieve

{% tabs %}
{% tab title="Agent" %}
Ask your agent for the file by its PieceCID, or by the reference it saved when it stored the file. The agent runs `filecoin get` and tells you whether the check passed.

Agents without a shell, such as chat apps, can't download files. They can still look up your stored pieces and give you their links through the read-only MCP server.
{% endtab %}

{% tab title="CLI" %}
```sh
filecoin get res_… --output ./copy     # by the reference from filecoin put
filecoin get bafy… --output ./copy     # or by the root CID
filecoin get bafkzcib… --output ./copy # or by PieceCID
```

What you get depends on what you ask for:

* **A reference or root CID** returns the file or folder, unpacked. `get` checks every block against its CID as it writes. A new upload can fail with a retryable `not_found` for a few minutes, until the provider serves it.
* **A PieceCID** returns the exact stored bytes, checked against the PieceCID. For a file or folder stored as a CAR, that is the CAR, saved as `<name>.car`.

If a check fails, `get` keeps nothing and returns an error.
{% endtab %}

{% tab title="SDK" %}
```ts
const bytes = await synapse.storage.download({ pieceCid })
```

The SDK finds which of your providers has the piece, downloads from the first one that answers, and checks the bytes against the PieceCID.
{% endtab %}
{% endtabs %}

## Share a link

`filecoin put` returns two links:

* `urls.browser`: the link to share. Content stored as a CAR, which is the default, opens through [inbrowser.link](https://inbrowser.link), which checks the blocks in the browser. A file stored with `--raw` shows directly in the browser.
* `urls.piece`: the exact stored bytes: the CAR, or the file itself if you stored it with `--raw`.

Both go through `api.filecoin.io/get/{cid}`, which sends you to a provider that has the content. A new upload's link can return "404 Not Found" for a short time, until the network has indexed it. `filecoin inspect res_… --check` tells you when the link works.

## What each way checks

| Method | Retrieves | Checks the bytes? |
| --- | --- | --- |
| `filecoin get` by reference or root CID | The file or folder, unpacked | Yes, every block against its CID |
| `filecoin get` by PieceCID | The exact stored bytes | Yes, against the PieceCID |
| SDK `download()` | The bytes | Yes, against the PieceCID |
| `urls.browser` for content stored as a CAR | The file or folder, in a browser | Yes, block by block in the browser |
| `urls.browser` for a `--raw` file, or `urls.piece` | The bytes | No |

When the content must be exactly right, use `filecoin get` or the SDK. If you hand someone a link that checks nothing, tell them.

## Retrieve over IPFS

Files and folders stored with the CLI, unless you used `--raw`, and content stored with Filecoin Pin, also have a root CID. Any IPFS tool or gateway can fetch them by that CID. See [Filecoin and IPFS](../../core-concepts/filecoin-and-ipfs.md).

## Find what you stored

* `filecoin ls` lists what you stored from this machine. A new machine starts with an empty list, but your data is still on Filecoin.
* To list everything your wallet stored, use the MCP tool `list_pieces` with your wallet as `owner`, or `GET /{network}/pieces?owner=<wallet>` on [api.filecoin.io](https://api.filecoin.io/docs).
* To look up one data set, provider or PieceCID, use [PDP Explorer](https://pdp.filecoin.cloud).

## Next steps

* [Manage data sets](manage-data-sets.md).

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/store-data/warm-storage/retrieve-data)
