---
description: >-
  Install the private-share skill so an agent can encrypt a file or folder and
  share it with one person or agent.
---

# private-share

**The `private-share` skill lets an agent encrypt a file or folder, store it on Filecoin and share it with one person or agent.** This page is a tutorial: it walks you through sending your first share and opening one you receive.

The recipient needs two things: a Share link and an Access key. The skill drives the [Filecoin Pin CLI](https://github.com/filecoin-project/filecoin-pin).

**Using an AI agent?** Copy this prompt into it:

{% code overflow="wrap" %}
```text
Help me share a file privately by following this page:
https://docs.filecoin.io/agents/filecoin-skill/skills-catalog/private-share.md

1. Install the private-share skill and the Filecoin Pin CLI.
2. This spends real tokens on mainnet. Run a dry run and tell me the cost before you upload.
3. Never ask me for a private key, seed phrase or Grant. I will run the login commands myself.
4. After the upload, show me the Share link and the Access key separately.
```
{% endcode %}

{% hint style="info" %}
**Requirements**

* Node.js 24 or newer
* To send: a wallet on Filecoin mainnet, with FIL for transaction fees and USDFC for storage. About 5 USDFC is enough to start. See [Wallets](../../../protocol/fil/wallets.md)
* To open a share: no wallet or login
* An agent that can run shell commands, such as Claude Code or Codex
{% endhint %}

{% hint style="warning" %}
**Preview.** This skill may change. A share can't be revoked: anyone who has both the link and the key can read the content for as long as it is stored.
{% endhint %}

## Send a share

1. **Install the skill and the CLI it drives:**

   ```sh
   npx skills add filecoin-project/filecoin-skills --skill private-share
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

5. **Ask the agent to share.** For example, "share ./report.pdf privately with Ana." The agent returns a Share link and an Access key.

6. **Send the two separately.** For example, email the link and send the key in a chat message. The agent shows the key only once.

## Open a share

Set the Access key in the shell you start the agent from, so that it stays out of the chat. Run this, paste the key and press Enter:

```sh
read -rs SHARE_ACCESS_KEY && export SHARE_ACCESS_KEY
```

Then ask the agent: "open this share into ./inbox," followed by the link. The agent checks that the content was not altered, decrypts it and tells you where it saved it. The check does not prove who created the content.

## What stays visible

File contents, names and folder structure are encrypted. The total size and the onchain record of the upload, tied to your wallet, are public. Each upload of new content is paid storage.

## Next steps

* [private-share source and troubleshooting](https://github.com/filecoin-project/filecoin-skills/tree/main/skills/private-share)
* [session-share](session-share.md): share an agent session instead of a file
