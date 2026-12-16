---
description: >-
  A session key signs storage operations for your wallet without being able to
  move funds; authorize one with limited permissions and an expiry, then
  revoke it when done.
---

# Delegate access with session keys

**A session key lets an app, script or agent store data for your wallet without holding your wallet key.** It can create data sets, add files, delete files and end service, but it can never move your funds. Each permission expires, and you can revoke the key at any time.

## When to use one

* **Apps:** users approve once, instead of a wallet popup for every upload.
* **AI agents:** the agent gets a key it can use, never your wallet key.
* **CI and cloud agents:** a key stored as a secret, which you can revoke when the job is done.

## What a session key can do

| Permission | Lets the key | CLI scope |
| --- | --- | --- |
| Create data sets | Start a new data set with a provider | `createDataSet` |
| Add pieces | Upload files to a data set | `addPieces` |
| Schedule piece removals | Delete files | `schedulePieceRemovals` |
| Terminate service | End a data set | `terminateService` |

No permission lets a session key move funds. You fund your account from your own wallet.

## Create and approve a key

{% tabs %}
{% tab title="Agent" %}
**Local agents** (Claude Code, Codex, Cursor): the first time the agent stores data, it runs `filecoin login`. This makes a key and opens a link on the [Filecoin Console](https://pay.filecoin.cloud/console). Connect your wallet and approve the key there.

**Cloud agents**, whose files are deleted when the session ends:

1. On the Filecoin Console's [Session keys page](https://pay.filecoin.cloud/console/session-keys), create a key with at least `createDataSet` and `addPieces`.
2. In the agent's environment settings, add the key as the secret `FILECOIN_SESSION_KEY`, and your wallet address as `FILECOIN_ROOT_ADDRESS`.

Never paste a session key into a chat. Store it only as a secret.

A new session has no refs from earlier sessions. `filecoin ls` still lists what your wallet stores, and `filecoin get <root CID>` downloads it. See [Retrieve data](retrieve-data.md).
{% endtab %}

{% tab title="CLI" %}
```sh
filecoin login
```

This makes a key, saves it on your machine, and opens the Filecoin Console so you can approve it. By default it asks for `createDataSet`, `addPieces` and `schedulePieceRemovals`, for 30 days; add others with `--scopes`, and change the expiry with `--days`. Once you approve, `filecoin login --check` reports `Logged in on <network> as <your wallet> with <permissions>`. `filecoin status` shows when each permission expires.
{% endtab %}

{% tab title="SDK" %}
Create a key, approve it from the main wallet, then pass it to `Synapse`:

```ts
import * as SessionKey from "@filoz/synapse-core/session-key"
import { generatePrivateKey } from "viem/accounts"

const sessionKey = SessionKey.fromSecp256k1({
  privateKey: generatePrivateKey(),
  root: rootAccount,
  chain: calibration,
})

// The main wallet approves the key onchain
await SessionKey.loginSync(rootClient, { address: sessionKey.address })

// Load the permissions you just approved
await sessionKey.syncExpirations()

const synapse = Synapse.create({
  account: rootAccount,
  chain: calibration,
  transport: http(rpcUrl),
  source: "my-app",
  sessionKey,
})
```

**Use a key from the Filecoin Console.** A key made in the Filecoin Console, as in the [Quickstart](../../getting-started/quickstart.md), has two permissions: create data sets and add pieces. `Synapse` checks all four permissions by default, so tell it to check only these two. Pass your wallet address as the account, because the key signs for it:

```ts
import { Synapse, mainnet } from "@filoz/synapse-sdk"
import * as SessionKey from "@filoz/synapse-core/session-key"

const sessionKey = SessionKey.fromSecp256k1({
  privateKey: process.env.FILECOIN_SESSION_KEY as `0x${string}`,
  root: process.env.FILECOIN_ROOT_ADDRESS as `0x${string}`,
  chain: mainnet,
})

// Load the permissions the Console approved
await sessionKey.syncExpirations()

const synapse = Synapse.create({
  account: process.env.FILECOIN_ROOT_ADDRESS as `0x${string}`,
  chain: mainnet,
  source: "my-app",
  sessionKey,
  requiredPermissions: [
    SessionKey.CreateDataSetPermission,
    SessionKey.AddPiecesPermission,
  ],
})
```

Without `requiredPermissions`, `Synapse.create` throws an error that lists the missing permissions. To delete files or end service, make a key with those permissions and add them to the list.
{% endtab %}
{% endtabs %}

## Expiry

Permissions expire. The CLI default is 30 days, and the SDK default is one hour. When a permission expires, approve the key again: run `filecoin login` again, or call `loginSync` again in the SDK.

## Revoke a key

* **Filecoin Console:** revoke it on the [Session keys page](https://pay.filecoin.cloud/console/session-keys). This works for keys made by any tool.
* **SDK:** `await SessionKey.revokeSync(rootClient, { address: sessionKey.address })`

`filecoin logout` only deletes the key from your machine. The key stays approved until it expires or you revoke it.

## Next steps

* [Session keys reference](../../reference/filecoin-sdk/session-keys.md): the full API, custom permissions and expiry tracking.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/store-data/warm-storage/delegate-access-with-session-keys)
