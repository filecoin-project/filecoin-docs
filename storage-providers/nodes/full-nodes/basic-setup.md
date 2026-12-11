---
description: >-
  This page gives a very basic overview of how to install Lotus on your
  computer.
---

# Basic setup

To install Lotus on your computer, follow these steps:

1. Download the latest release from the [Lotus releases page](https://github.com/filecoin-project/lotus/releases/latest). Release binaries are built for Mainnet, for Linux (`linux_amd64`) and macOS on Apple silicon (`darwin_arm64`). For the Calibration Testnet or other platforms, [build Lotus from source](https://lotus.filecoin.io/lotus/install/linux/).
2. Extract the archive and install the `lotus` binary. For example, for v1.39.2 on Linux:

```sh
tar -xzf lotus_v1.39.2_linux_amd64_v1.tar.gz
sudo install lotus_v1.39.2_linux_amd64_v1/lotus /usr/local/bin/lotus
lotus --version
```

3. Start the Lotus daemon:

```sh
lotus daemon
```

4. Lotus connects to the Filecoin network and starts synchronizing with other nodes. To sync faster, import a recent snapshot first; see [Build a sealing cluster](../../../provide-storage/build-a-sealing-cluster.md#step-2-run-the-lotus-chain-node).
5. To provide storage and mine blocks, run [Curio](https://docs.curiostorage.org/) next to your Lotus node. Curio replaces the older `lotus-miner` and `lotus-worker`. See [Build a sealing cluster](../../../provide-storage/build-a-sealing-cluster.md).



[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill\_Page+URL=https://docs.filecoin.io/storage-providers/nodes/full-nodes/basic-setup)
