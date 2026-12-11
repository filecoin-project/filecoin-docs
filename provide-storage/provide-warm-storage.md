---
description: >-
  Run a warm storage provider on one server with the Curio-PDP Docker stack,
  and register with Filecoin Warm Storage.
---

# Provide warm storage

**Curio-PDP is the Docker build of Curio for warm storage.** One command starts three containers: **Forest** (the chain node), **YugabyteDB** (the database) and **Curio-PDP** (the storage node with a web dashboard). A setup guide in the dashboard walks you through the rest. You don't need lotus-miner, Boost or sealing hardware.

Want an AI agent to set this up and run it for you? See [Provide warm storage with an agent](provide-warm-storage-with-an-agent.md).

## Before you start

* A Linux server with 16 threads, 64 GB RAM, 1 TiB NVMe or SSD, and 10 TiB or more of hard disk. No GPU.
* A public IPv4 address. Open TCP ports 80 and 443 to the internet for the PDP API, and Forest's peer-to-peer ports so other Filecoin nodes can reach your chain node. Forest picks random ports unless you pin them; see [Curio-PDP](https://docs.curiostorage.org/getting-started/curio-pdp) for how. Keep every other port closed.
* A domain, such as `pdp.example.com`, with an A record that points to your server.
* FIL for your PDP wallet: about 8 test FIL on Calibration Testnet (free from a faucet), or about 8 FIL on Mainnet. Registering costs a one-time fee of 5 FIL (5 test FIL on Calibration), which is burned; the rest pays for proof messages.

Start on Calibration Testnet. Move to Mainnet once your node has proved for a few days.

## Step 1: Install Docker

```sh
sudo apt update && sudo apt install -y ca-certificates curl git
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"   # log out and back in afterwards
docker compose version
```

## Step 2: Get Curio and set your disks and domain

Clone Curio onto your fast disk:

```sh
cd /mnt/nvme
git clone https://github.com/filecoin-project/curio.git
cd curio/docker/skiff
```

Edit `.env` in this folder **before the first start**:

```bash
SKIFF_IMAGE=filecoin/curio-pdp:calibnet     # Calibration Testnet
# SKIFF_IMAGE=filecoin/curio-pdp:latest     # Mainnet

SKIFF_HTTP_DOMAIN=pdp.example.com

# Fast disk: database, chain, Curio files
YUGABYTE_DATA=/mnt/nvme/curio-pdp/yugabyte
FOREST_DATA=/mnt/nvme/curio-pdp/forest
FOREST_TOKEN_DATA=/mnt/nvme/curio-pdp/forest-token
SKIFF_REPO_DATA=/mnt/nvme/curio-pdp/skiff

# Hard disk: client data, shown as /data inside the container
SKIFF_STORAGE=/mnt/hdd/curio-pdp-pieces
```

Create those folders:

```sh
mkdir -p /mnt/nvme/curio-pdp/{yugabyte,forest,forest-token,skiff} /mnt/hdd/curio-pdp-pieces
```

Already run a synced Lotus or Forest node? Set `FULLNODE_API_INFO` in `.env` to use it. Inside the container, use `host.docker.internal` or a LAN IP, not `127.0.0.1`.

## Step 3: Start the stack

```sh
# Calibration Testnet
docker compose -f docker-compose.yaml -f docker-compose.calibnet.yaml up -d

# Mainnet
docker compose up -d
```

Check that all three containers are healthy:

```sh
docker compose ps
```

On first start, Forest downloads a copy of the chain. On Calibration Testnet this takes about 20 minutes; Mainnet takes longer. Wallet balances and registration only work once Forest has caught up. Watch it with `docker compose logs -f forest`.

## Step 4: Open the dashboard

The dashboard runs on port 4701 and is bound to localhost, so never open that port to the internet. From your laptop, use an SSH tunnel:

```sh
ssh -fN -L 4701:127.0.0.1:4701 youruser@your-server
```

Then open `https://127.0.0.1:4701`. The dashboard is HTTPS-only, and a self-signed certificate warning is expected on this address. On first visit, create an admin username and password; every page then requires that login. You can change the password from the sidebar.

You land on the **PDP Guide**, a checklist that ticks itself as each step works.

## Step 5: Follow the PDP Guide

1. **Fund the PDP worker wallet.** Select **Create wallet**, or import a key you already have. If you create one, **the private key is shown only once**: save it in your password manager. Send FIL to the 0x address on screen. This wallet signs your proof messages, so keep it topped up.
2. **Attach at least 100 GiB of storage.** On the Storage page, attach a folder under `/data`. This is the hard disk you set as `SKIFF_STORAGE`.
3. **Set your domain.** On the Configuration page, check that `HTTP.DomainName` is your domain. Curio gets an HTTPS certificate for it automatically. If you'd rather not open inbound ports, the guide can run a Cloudflare Tunnel instead: create one in the Cloudflare Zero Trust dashboard and paste its token into the guide.
4. **Register with FOC.** When the first three steps are green, fill in a provider name, a description, your location (for example `C=US;ST=California;L=San Francisco`), your storage capacity in GiB (at least 100) and, optionally, a contact email. Payments go to the PDP worker wallet unless you choose **Use an external payee wallet**, such as a hardware wallet. Select **Register with FOC**.

Registration publishes your service URL, piece sizes, price and capacity for you, so there's nothing to add by hand. You don't set a price: the contract sets the same price for every provider.

## Step 6: Check it works

From a machine **outside** your network:

```sh
curl https://pdp.example.com
```

You should get a short "Hello" from Curio.

Registering puts you in the provider list, but client data doesn't arrive right away. Anyone can register a warm storage provider. To be picked for new clients by default, your node also needs to pass FilOz's tests and be added to the approved provider list. Until then, clients can still choose you by your provider ID. Keep the node online and proving while you wait. The **PDP Overview** page shows your data, proofs, income, wallet balance and alerts.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Wallet balance shows an error | Forest is still catching up. Wait and check `docker compose logs -f forest`. |
| Curio can't reach the chain node | Check the `forest` container is healthy. For your own node, use `host.docker.internal` or a LAN IP. |
| "PDP wallet not configured" | Finish the wallet step in the PDP Guide. |
| No storage paths | Attach a folder under `/data`, and check the container can write to it. |
| HTTPS works on the server but not from outside | Check the A record points to your public IP, ports 80 and 443 are open, and nothing else uses port 443. |
| Register button stays off | Fund the wallet, wait for Forest to catch up, and check the domain points to this server. |

Back up the `YUGABYTE_DATA` folder before you move or rebuild the server. Your PDP wallet key is stored there.

## Keep it up to date

Running containers don't update themselves. From `curio/docker/skiff`, update Forest and Curio-PDP separately (add `-f docker-compose.yaml -f docker-compose.calibnet.yaml` on Calibration Testnet):

```sh
docker compose up -d --no-deps --pull always forest
docker compose up -d --no-deps --no-build --pull always skiff
```

Back up YugabyteDB first: Curio-PDP runs database migrations when it starts, and going back to an older image doesn't undo them. Upgrading YugabyteDB itself takes more steps; see [Curio-PDP](https://docs.curiostorage.org/getting-started/curio-pdp).

## Next steps

* [Verify and go live](verify-and-go-live.md)
* [Payouts and withdrawals](payouts-and-withdrawals.md)
* [Monitor proofs and faults](monitor-proofs-and-faults.md)

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/provide-storage/provide-warm-storage)
