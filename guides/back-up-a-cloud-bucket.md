---
description: >-
  Back up a Google Cloud Storage bucket to Filecoin with one command, for about
  $5 per TiB per month with two copies, and restore it on any machine.
---

# Back up a Google Cloud Storage bucket

**Copy every object in a Google Cloud Storage bucket to Filecoin with `filecoin-pin backup`, and run the same command again to add what is new or changed.** Two storage providers outside Google Cloud each keep a copy, and prove onchain that they still hold it. That costs $5 per TiB per month, plus small fees. See [Pricing](../store-data/overview/pricing.md). Your bucket is only read, never changed; Google may charge you for the download.

Anyone can read the stored objects unless you [encrypt the backup](#choose-who-can-read-it).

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

## Install and log in

```sh
npm install -g filecoin-pin
filecoin-pin login
```

`login` prints a link. Open it, sign in the way you do in the Console, and approve the session key, a limited key for this machine. It can store data but can't move your funds.

## Fund your account

Storage is paid from a deposit of USDFC, a stablecoin worth about one US dollar. To size it, get the size of the bucket with `gcloud storage du -s gs://<bucket>`. Two copies cost $5 per TiB per month, plus $0.24 a month and small one-time fees. The deposit must cover at least 30 days of storage, plus a refundable reserve of about 0.50 USDFC per copy.

* **Mainnet:** in the [Filecoin Console](https://pay.filecoin.cloud/console), select **Deposit and Add Service**, choose **Filecoin Warm Storage**, and deposit.
* **Calibration:** get both test tokens from the faucets above, then run this once. Use the wallet you log in with, and only one that holds nothing but test tokens:

  ```sh
  PRIVATE_KEY=0x<test-wallet-key> filecoin-pin payments setup --network calibration
  ```

Then check your balance. The backup itself checks only that you can pay for the first piece of about 1000 MiB:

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

### Choose who can read it

Choose before the first run: a bucket keeps its mode.

| Command | Who can read the objects |
| --- | --- |
| `filecoin-pin backup gs://<bucket>` | Anyone |
| `filecoin-pin backup gs://<bucket> --encrypt` | Only your keys. Anyone can download the encrypted data |
| `filecoin-pin backup gs://<bucket> --private --copies 1` | Only your keys, and providers serve the encrypted data only to readers you authorize. One copy for now |

For the last two, first log in with permission to encrypt:

```sh
filecoin-pin login --scopes createDataSet,addPieces,encrypt
```

### Run it

Run the command you chose.

To back up one folder, add its prefix: `gs://<bucket>/<prefix>/`.

The backup lists the bucket, downloads each object, packs many objects together so small files don't each cost a transaction, and uploads the result to storage providers. It prints progress as it goes and a summary at the end:

```
Backup summary
CIDs: <n> total, <n> downloaded, 0 failed, 0 pending, 0 oversized
Stored: <size>
Provider <id> (primary, data set <data-set-id>): <n> committed, 0 collected, 0 failed, 0 unconfirmed
Manifest: <manifest-piece-cid>
```

**Save the manifest line somewhere other than this machine.** The manifest is the backup's index: it lists every object and where it is stored. You need its ID to [restore on another machine](#step-3-restore). It changes when a run stores something new, so keep the latest one.

Each object is counted by its content ID (CID), a fingerprint of its bytes, so identical objects count once. Anything that failed is listed by name. Note the data set IDs: you use them to [check proofs](../store-data/warm-storage/monitor-balance-and-proofs.md).

## Step 3: Restore

Do this once now, before you rely on the backup. On any machine, install Filecoin Pin and log in with the same wallet, the same `--network`, and the same `--scopes` if the backup is encrypted. Then pass the manifest ID the backup printed:

```sh
filecoin-pin restore gs://<bucket> ./restored --manifest <manifest-piece-cid>
```

To restore less, name a folder (`gs://<bucket>/<prefix>/`) or a single object. You don't need access to the bucket. On the machine that ran the backup, you can leave `--manifest` out.

To see what the backup holds without restoring it, put `--list` in place of `./restored`.

Restore downloads whole pieces of about 1000 MiB, checks each one, and writes the objects under their original paths. It never replaces a file: one that already matches is skipped, so you can run the same command again after a failure. It ends with:

```
Restore summary: <n> restored, 0 skipped, 0 failed
```

Exit code `0` means every object you asked for is on disk.

## Step 4: Keep the backup current

Run the same command again, with the same flags, by hand or on a schedule.

Each run lists the bucket again and uploads only objects that are new or changed since the last run. An object you delete from the bucket stays in the backup.

**Your login expires**, after 30 days unless you pick another date when you approve it. Run the same `filecoin-pin login` command again before then, or scheduled backups stop. Alert on any exit code other than `0`.

The backup keeps its record of what is already stored in `migrate/migrate-gcs.db` in the Filecoin Pin data directory: `~/.local/share/filecoin-pin` on Linux, `~/Library/Application Support/filecoin-pin` on macOS. Run later backups from the same machine. In a container or CI runner, keep that directory between runs: without it, the next run stores every object again.

## Step 5: Watch your balance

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
| Restore says a file exists with different content | Move that file away, or restore into an empty folder |
| The backup stopped partway | Run the same command again. It continues where it left off |

For other errors, see [Errors and troubleshooting](../store-data/resources/errors-and-troubleshooting.md).

## Next steps

* [Monitor balance and proofs](../store-data/warm-storage/monitor-balance-and-proofs.md)
* [Filecoin Pin](../store-data/tools/filecoin-pin.md)
* [Archive large datasets](archive-large-datasets.md)

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/guides/back-up-a-cloud-bucket)
