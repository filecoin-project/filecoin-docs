---
description: >-
  Copy a Google Cloud Storage bucket to Filecoin with one command, and keep the copy current by running it again.
---

# Back up a cloud bucket

**Copy every object in a Google Cloud Storage bucket to Filecoin with `filecoin-pin backup`, and keep the copy current by running the same command again.** Your bucket is only read, never changed. Storage providers prove onchain that they still hold the copy.

**Using an AI agent?** Copy this prompt into it:

{% code overflow="wrap" %}
```text
Help me back up a Google Cloud Storage bucket to Filecoin by following this page:
https://docs.filecoin.io/guides/back-up-a-cloud-bucket.md

1. Use the Calibration testnet until I tell you to use mainnet.
2. Send me any approval or funding link, then wait for me. Never ask me for a private key or seed phrase.
3. Run the steps in order, and check each one worked before you go on.
4. If a step fails, stop and tell me which step and what happened.
```
{% endcode %}

{% hint style="info" %}
**Requirements**

* Node.js 24 or newer
* A Filecoin Console account with funds. Create one with email, Google or your own wallet, and pay by card, USDC or USDFC. See [Networks and tokens](#networks-and-tokens) and the [Quickstart](../getting-started/quickstart.md)
* The [gcloud CLI](https://cloud.google.com/sdk/docs/install), signed in to an account that can read the bucket. The Storage Object Viewer role (`roles/storage.objectViewer`) is enough
* At least 4 GiB of free disk on the machine that runs the backup. Objects pass through local disk on their way to Filecoin, and the backup cycles through whatever space it has
{% endhint %}

## Networks and tokens

Filecoin Pin uses mainnet by default. To test, add `--network calibration` to `filecoin-pin login`; later commands use the same network. Calibration is for testing only. Don't keep anything there that you need.

| Network | FIL, for transaction fees | USDFC, for storage |
| --- | --- | --- |
| Calibration testnet | Free from the [Calibration faucet](https://forest-explorer.chainsafe.dev/faucet/calibnet) | Free from the [tUSDFC faucet](https://forest-explorer.chainsafe.dev/faucet/calibnet_usdfc) |

**Mainnet:** set up and fund your account in the [Filecoin Console](https://pay.filecoin.cloud/console) with email, Google or your own wallet, and pay by USDC or USDFC. See the [Quickstart](../getting-started/quickstart.md). Already hold FIL and USDFC? You can deposit them directly.

## Install and log in

```sh
npm install -g filecoin-pin
filecoin-pin login
```

`login` prints a link. Open it, connect your wallet, and approve the session key. The key can store data but can't move your funds.

## Fund your account

Storage is paid from a USDFC deposit in Filecoin Pay. What you need depends on the size of the bucket. The backup packs objects into pieces of about 1000 MiB, and the one-time fee for adding a file applies to each piece, not to each object. See [Pricing](../store-data/overview/pricing.md).

In the [Filecoin Console](https://pay.filecoin.cloud/console), use **Add Service** to approve Filecoin Warm Storage and deposit USDFC in one transaction. Before it starts, the backup checks only that you can pay for the first piece, so check your balance against the size of the bucket yourself:

```sh
filecoin-pin payments status
```

See [Fund storage](../store-data/warm-storage/fund-storage.md).

## Step 1: Give the backup read access to the bucket

```sh
gcloud auth application-default login
```

The backup reads the bucket with these credentials. To run it unattended, set `GOOGLE_APPLICATION_CREDENTIALS` to a service account key file instead.

## Step 2: Run the backup

```sh
filecoin-pin backup gs://<bucket>
```

To back up one folder, add its prefix: `gs://<bucket>/<prefix>/`.

The backup lists the bucket, downloads each object, packs many objects together so small files don't each cost a transaction, and uploads the result to storage providers. It prints progress as it goes and a summary at the end:

```
Backup summary
CIDs: <n> total, <n> downloaded, 0 failed, 0 pending, 0 oversized
Stored: <size>
Provider <id> (primary, data set <data-set-id>): <n> committed, 0 collected, 0 failed, 0 unconfirmed
```

Each object is counted by its CID, so identical objects count once. Anything that failed is listed by name. Note the data set IDs: you use them to [check proofs](../store-data/warm-storage/monitor-balance-and-proofs.md).

You can stop it at any point. Run the same command again and it continues where it left off.

## Step 3: Keep the backup current

Run the same command again, by hand or on a schedule:

```sh
filecoin-pin backup gs://<bucket>
```

Each run lists the bucket again and uploads only objects that are new or changed since the last run.

The backup keeps its record of what is already stored in `migrate/migrate-gcs.db` in the Filecoin Pin data directory: `~/.local/share/filecoin-pin` on Linux, `~/Library/Application Support/filecoin-pin` on macOS. Run later backups from the same machine. In a container or CI runner, keep that directory between runs.

## Step 4: Watch your balance

```sh
filecoin-pin payments status
```

Storage is paid continuously from your deposit. Top it up before it runs low. See [Monitor balance and proofs](../store-data/warm-storage/monitor-balance-and-proofs.md).

## Good to know

* **Write the source the same way every time.** `gs://<bucket>/reports` and `gs://<bucket>/reports/` are separate backups. Switching between them stores every object again.
* **One run at a time.** Don't start a second backup of the same bucket while one is running.
* **Large objects.** An object over about 63 GiB is reported in the summary and not backed up, and each run exits `1` while it's in the source. An object larger than one piece (about 1000 MiB) is stored as its own piece and needs about twice its size in free disk space while it uploads.
* **Exit code.** `0` means every object is stored. `1` means something needs attention; the summary says what, and running again is safe.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Not enough USDFC | Deposit more, then run the command again. See [Fund storage](../store-data/warm-storage/fund-storage.md) |
| The bucket can't be read | Run `gcloud auth application-default login` again with an account that has the Storage Object Viewer role on the bucket |
| A Requester Pays bucket is refused | Set a project to bill the reads to: `gcloud auth application-default set-quota-project <project>` |
| The backup stopped partway | Run the same command again. It continues where it left off |

For other errors, see [Errors and troubleshooting](../store-data/resources/errors-and-troubleshooting.md).

## Next steps

* [Monitor balance and proofs](../store-data/warm-storage/monitor-balance-and-proofs.md)
* [Filecoin Pin](../store-data/tools/filecoin-pin.md)
* [Archive large datasets](archive-large-datasets.md)

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/guides/back-up-a-cloud-bucket)
