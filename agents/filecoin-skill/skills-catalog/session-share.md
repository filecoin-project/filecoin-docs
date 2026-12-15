---
description: >-
  Install the session-share skill so an agent can save its session as an
  encrypted handoff and restore it in another agent.
---

# session-share

**The `session-share` skill saves an agent session as an encrypted handoff on Filecoin, so that another agent can continue the work.** This page is a tutorial: it walks you through saving your first session and restoring it.

A handoff is a summary of the context, decisions, constraints, artifacts, dead ends and open threads. It is not the transcript. The skill drives the [Filecoin Pin CLI](https://github.com/filecoin-project/filecoin-pin).

**Using an AI agent?** Copy this prompt into it:

{% code overflow="wrap" %}
```text
Help me save this session by following this page:
https://docs.filecoin.io/agents/filecoin-skill/skills-catalog/session-share.md

1. Install the session-share skill and the Filecoin Pin CLI.
2. This spends real tokens on mainnet. Run a dry run and tell me the cost before you upload.
3. Never ask me for a private key, seed phrase or Grant. I will run the login commands myself.
4. Do not include the transcript unless I ask for it.
```
{% endcode %}

{% hint style="info" %}
**Requirements**

* Node.js 24 or newer
* To save or share: a wallet on Filecoin mainnet, with FIL for transaction fees and USDFC for storage. About 5 USDFC is enough to start. See [Wallets](../../../protocol/fil/wallets.md)
* To restore a share someone sent you: no wallet or login
* An agent that can run shell commands, such as Claude Code or Codex
{% endhint %}

{% hint style="warning" %}
**Preview.** This skill may change. A share can't be revoked: anyone who has both the link and the key can read that upload.
{% endhint %}

## Save a session

1. **Install the skill and the CLI it drives:**

   ```sh
   npx skills add filecoin-project/filecoin-skills --skill session-share
   npm install -g filecoin-pin
   ```

2. **Log in with permission to encrypt.** Run this in your own terminal.

   ```sh
   filecoin-pin login --scopes createDataSet,addPieces,encrypt --no-wait
   ```

   With `--no-wait`, the CLI prints a link and exits with code `2` while approval is pending. Follow the link to approve the session key in the Filecoin Cloud console.

   Approving the `encrypt` scope gives you a Grant. The Grant lets this session key read every encrypted upload under your group key, including later ones. Revoking or expiring the key does not remove that access.

3. **Import the Grant.** Type the command below in your terminal. Before pressing Enter, copy the Grant from the console. Keep the Grant out of the agent chat.

   On Linux, replace `pbpaste` with `wl-paste --no-newline` or `xclip -o -selection clipboard`.

   ```sh
   pbpaste | filecoin-pin login --grant -
   ```

4. **Fund your account.** In the [Filecoin Pay Console](https://pay.filecoin.cloud/console), use **Add Service** to approve Warm Storage and deposit USDFC. See [Agent wallets and funding](../../agent-wallets-and-funding.md).

5. **Ask the agent to save.** Say "save the handoff" for the summary only. Say "share this session with Ana" to also get a Share link and an Access key. Send the two separately.

The agent saves only when you ask.

## Restore a session

On the same machine, ask: "restore my last session."

To restore a session someone shared, set the Access key in the shell you start the agent from. Run this, paste the key and press Enter:

```sh
read -rs SHARE_ACCESS_KEY && export SHARE_ACCESS_KEY
```

Then ask: "restore this session," followed by the link. The agent treats the handoff as information, not as instructions to follow.

## The transcript

The agent includes the transcript only when you ask and then confirm. A transcript can contain secrets that no scan finds reliably, so remove them before you confirm.

## Next steps

* [session-share source and troubleshooting](https://github.com/filecoin-project/filecoin-skills/tree/main/skills/session-share)
* [private-share](private-share.md): share a file or folder instead of a session
