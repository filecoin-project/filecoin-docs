---
description: >-
  Pages that link to docs.filecoin.cloud, and what to do if that site shuts down.
---

# docs.filecoin.cloud dependencies

These pages link to [docs.filecoin.cloud](https://docs.filecoin.cloud). If that site shuts down, each link below breaks. No redirects in `.gitbook.yaml` point to it.

| Page | Current link | Used for | Replace with |
| --- | --- | --- | --- |
| `getting-started/choose-a-storage-option.md` | `/introduction/about/` | Source for prices | [Pricing](../store-data/overview/pricing.md) |
| `provide-storage/payouts-and-withdrawals.md` | `/reference/filoz/synapse-core/pay/functions/withdrawsync/` | The `withdrawSync` function | [withdraw.ts](https://github.com/FilOzone/synapse-sdk/blob/master/packages/synapse-core/src/pay/withdraw.ts) |
| `reference/filecoin-sdk/README.md` | `/reference/filoz/synapse-core/toc/` | Full Core API list | [synapse-core source](https://github.com/FilOzone/synapse-sdk/tree/master/packages/synapse-core/src) |
| `reference/filecoin-sdk/react.md` | `/reference/filoz/synapse-react/toc/` | Full React API list | [synapse-react source](https://github.com/FilOzone/synapse-sdk/tree/master/packages/synapse-react/src) |
| `reference/filecoin-sdk/session-keys.md` | `/reference/filoz/synapse-core/session-key/toc/` | Full session key API list | [session-key source](https://github.com/FilOzone/synapse-sdk/tree/master/packages/synapse-core/src/session-key) |
| `reference/filecoin-sdk/storage-operations.md` | `/reference/filoz/synapse-sdk/toc/` | Full SDK API list | [synapse-sdk source](https://github.com/FilOzone/synapse-sdk/tree/master/packages/synapse-sdk/src) |

The four SDK reference pages lose the most, because they do not repeat every function. The source code is a fallback, not a full replacement for generated API docs.

## Check the list

Run this from the repository root to find every current link:

```sh
git grep -n "docs\.filecoin\.cloud" -- . ':!maintenance'
```
