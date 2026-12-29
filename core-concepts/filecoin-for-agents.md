---
description: >-
  How AI agents can use Filecoin warm storage for storage that is
  persistent, portable, open, and verifiable, with a session key
  you approve once.
---

# Filecoin for Agents

**Give your agents a place to publish what they build, share context across sessions and tools, and keep a record of what they did.** Your data stays portable across agents and vendors, providers prove they still hold it, and you approve once what the agent can do.

This page is a starting point for building agents that use Filecoin warm storage. It links out to the CLIs, SDKs, and console you'll actually use, rather than repeating their full documentation here.

## Overview

Agents forget. When a session ends, a tool gets swapped, or a vendor shuts down, whatever an agent learned or produced usually disappears with it. Every skill built on Filecoin warm storage aims to fix that around four ideas:

* **Persistent.** Your agent's context, artifacts, and records survive the session, the tool, and the vendor. Nothing it learns or makes disappears when the window closes.
* **Portable.** Move useful state across agents, models, frameworks, and teammates, including across org boundaries.
* **Open.** Neutral infrastructure with exportable ownership and no lock-in of valuable agent state.
* **Verifiable.** The bytes you retrieve are the bytes you wrote, and you can check it.

## What do you want your agent to do?

| What you want | Where to go |
| --- | --- |
| Publish reports, dashboards or pages and share a link | [`publish` skill](../agents/filecoin-skill/skills-catalog/publish.md) |
| Hand a session to another agent or a teammate | [`session-share` skill](https://github.com/filecoin-project/filecoin-skills/tree/main/skills/session-share) |
| Keep a verifiable record of what an agent did | [Keep verifiable agent records](../guides/keep-verifiable-agent-records.md) |
| Keep memory between sessions | [Give an agent persistent memory](../guides/give-an-agent-persistent-memory.md) |
| Back an onchain agent identity | [Register an agent with ERC-8004](../guides/register-an-agent-with-erc-8004.md) |

## Pick a surface

There are two entrypoints. Pick the one that matches where your agent runs:

| Entrypoint | Use it when | Install | Page |
| --- | --- | --- | --- |
| Filecoin Skill | Your agent runs a shell, such as Claude Code, Codex, Cursor, or a cloud sandbox, and should store and share files | `npx skills add filecoin-project/agents` | [Filecoin Skill](../agents/filecoin-skill/README.md) |
| MCP server | Your agent can only call remote tools, such as Claude or ChatGPT with connectors. Read-only | `https://mcp.filecoin.io` | [MCP server](../agents/mcp-server.md) |

The Filecoin CLI (`filecoin`) is part of the skill: the agent runs it to store files. In Claude Code and Codex, the Filecoin plugin installs the skill and the MCP server together. To run the CLI from your own scripts, see [Filecoin CLI agent mode](../agents/filecoin-skill/filecoin-cli-agent-mode.md). For more skills, see the [Skills Catalog](../agents/filecoin-skill/skills-catalog/README.md).

In every case, a person owns the account and approves what the agent may do, and the agent never holds the wallet key. See [Agent wallets and funding](../agents/agent-wallets-and-funding.md).

## Get started

Create your account in the [Filecoin Console](https://pay.filecoin.cloud/console), then install the [Filecoin Skill](../agents/filecoin-skill/README.md) or the [`publish` skill](../agents/filecoin-skill/skills-catalog/publish.md). To store a first file yourself, follow the [Quickstart](../getting-started/quickstart.md). Storing more than 100 TB or building agents for a team? [Talk to our team](https://filecoin.io).

## Check balances, messages and contracts

The Filecoin Console and PDP tools are for storage, funding and proof workflows. For general chain activity, use a block explorer or read-only JSON-RPC endpoint on the network where the operation happened.

| Network | EVM chain ID | Native Filecoin explorer | FEVM explorer | Network and RPC reference |
| --- | --- | --- | --- | --- |
| Mainnet | `314` | [Filfox](https://filfox.info/en/) | [Blockscout](https://filecoin.blockscout.com/) | [Mainnet](../protocol/networks/mainnet.md) |
| Calibration | `314159` | [Filfox](https://calibration.filfox.info) | [Blockscout](https://filecoin-testnet.blockscout.com) | [Calibration](../protocol/networks/calibration.md) |

These are third-party explorers; availability and historical coverage may vary. Choose the lookup for the identifier you have:

* Native Filecoin address: use the native explorer or [`Filecoin.WalletBalance`](../reference/json-rpc/wallet.md#walletbalance) for a balance in attoFIL.
* Native message CID: use the native explorer or [`Filecoin.ChainGetMessage`](../reference/json-rpc/chain.md#chaingetmessage) to inspect message contents. Contents alone do not prove execution success.
* EVM address: use the FEVM explorer or [`Filecoin.EthGetBalance`](../reference/json-rpc/eth.md#ethgetbalance) for native FIL balance; [`Filecoin.EthGetCode`](../reference/json-rpc/eth.md#ethgetcode) queries bytecode at a selected block. Token balances require a token-specific lookup.
* EVM transaction hash: use the FEVM explorer or [`Filecoin.EthGetTransactionReceipt`](../reference/json-rpc/eth.md#ethgettransactionreceipt) to inspect execution status and logs. A missing receipt is not evidence that a transaction failed.

These lookups do not need a wallet signature or a funded account. Verify the network before interpreting results and avoid sending private keys or session keys to public explorers.

## Common questions

**How does an agent verify its data is still stored, instead of just trusting the upload succeeded?**
Storage providers submit proof, on a recurring schedule, that they still hold the data ([Proof of Data Possession](proof-of-data-possession.md), or PDP). An agent can query this directly at any time (for example with `filecoin-pin data-set show <DATASET_ID>`) rather than relying on a one-time confirmation.

**Can an AI agent use Filecoin without a human approving each transaction?**
Yes. Once you've funded your account and approved the agent's session key (a one-time step), the agent can store data and pay for it from your deposit. No per-transaction approval is required.

**Does an agent need to hold FIL and USDFC?**
No. You keep FIL (for transaction fees) and USDFC (the storage-payment stablecoin) in your own account, and deposit USDFC to pay for storage. The agent uses a session key that can store data but can't move your funds. See [Agent wallets and funding](../agents/agent-wallets-and-funding.md).

**How does an agent authenticate for payments today?**
With a scoped, revocable session key instead of your wallet's private key. The agent runs `filecoin login` (or `filecoin-pin login` for the [`publish` skill](../agents/filecoin-skill/skills-catalog/publish.md)) and sends you a link. You approve the key once from your wallet, and the agent holds only that limited key afterward. See [Agent wallets and funding](../agents/agent-wallets-and-funding.md).
