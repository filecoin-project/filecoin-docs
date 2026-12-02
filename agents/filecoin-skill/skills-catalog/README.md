---
description: >-
  Agent skills for Filecoin: what each one does, how to install it, and its
  status.
---

# Skills Catalog

**Agent skills for Filecoin, with what each one does and how to install it.** Each skill installs on its own. This list grows as new skills ship.

{% hint style="warning" %}
**Beta.** Skills marked Prototype or Preview may change.
{% endhint %}

| Name | Type | What it does | Install | Status |
| --- | --- | --- | --- | --- |
| [Filecoin Skill](https://claude.ai/artifact/JM9of4EhFurmMABPn2DCFF#cf75b6ef-d6ce) | Skill and plugin | Stores files and folders on Filecoin with the `filecoin` CLI, and returns links to share. See [Filecoin Skill](https://claude.ai/artifact/JM9of4EhFurmMABPn2DCFF#cf75b6ef-d6ce) for how it works and how to install it. | `npx skills add filecoin-project/agents` | Prototype |
| [`publish`](https://github.com/filecoin-project/filecoin-skills/tree/main/skills/publish) | Skill | Publishes a file or folder with Filecoin Pin and returns a link | `npx skills add filecoin-project/filecoin-skills --skill publish` | Stable |
| [`private-share`](https://github.com/filecoin-project/filecoin-skills/tree/main/skills/private-share) | Skill | Encrypts a file or folder and shares it with one person or agent, as a Share link and a separate Access key. Also opens a share you received. | `npx skills add filecoin-project/filecoin-skills --skill private-share` | Preview |
| [`session-share`](https://github.com/filecoin-project/filecoin-skills/tree/main/skills/session-share) | Skill | Saves an agent session as an encrypted handoff, shares it, and restores it in another agent. | `npx skills add filecoin-project/filecoin-skills --skill session-share` | Preview |
| [`filecoin-pdp-agent`](https://github.com/filecoin-project/filecoin-skills/tree/main/skills/filecoin-pdp-agent) | Skill | Deploys and runs a Curio PDP storage provider, with health and earnings checks, recovery, and upgrades. | `npx skills add filecoin-project/filecoin-skills --skill filecoin-pdp-agent` | Preview |
| [Filecoin MCP server](https://claude.ai/artifact/JM9of4EhFurmMABPn2DCFF#76b96fd3-1aed) | MCP server | Looks up providers, data sets, files, and payments | `https://mcp.filecoin.io` | Prototype |
| [Filecoin Cloud CLI](https://github.com/FIL-Builders/foc-cli) | Skill and MCP server | Uploads, downloads, and pays for storage. Built by FIL Builders | `npx skills add FIL-Builders/foc-cli` | Community |
 
To install any of these skills for your user instead of the current project, add `-g` to the install command above (for example, `npx skills add filecoin-project/filecoin-skills --skill publish -g`). This is the generic skills installer's flag. The `filecoin` CLI's own installer, covered on the Filecoin Skill page, works differently: `filecoin skills install` uses `--scope global` for the same thing.
 
`private-share` and `session-share` run the [filecoin-pin](https://github.com/filecoin-project/filecoin-pin) CLI, version 2.3.0 or later, and store on mainnet by default. To send a share, the login needs the `encrypt` scope:
 
```sh
filecoin-pin login --scopes createDataSet,addPieces,encrypt
```
 
> **Security:** `filecoin-pdp-agent` gives the agent full control of the storage provider, including the private keys that Curio uses. The agent can sign transactions and spend the funds those keys control. Use it only with a provider and a wallet that you intend to put under the agent's control. See the [Curio setup guide](https://github.com/filecoin-project/curio/blob/main/documentation/en/filecoin-pdp-agent.md) for the control model.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/agents/filecoin-skill/skills-catalog)
