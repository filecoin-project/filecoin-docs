---
description: >-
  How to add and edit pages in the Filecoin docs: page structure, page types,
  writing style, terms, formatting, and GitBook blocks.
---

# Writing guide

**Use this guide when you add or edit a page in the Filecoin docs.** It keeps pages consistent for readers and for AI agents that read them.

## Make a change

These docs are built with [GitBook](https://www.gitbook.com/) from the [`filecoin-docs`](https://github.com/filecoin-project/filecoin-docs) repository.

1. Fork the repository and create a branch.
2. Edit the Markdown files.
3. Open a pull request against `main`.
4. Fix any failing checks, and reply to review comments.

If you are new to pull requests, see [GitHub's guide to contributing to a project](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project).

## How the repository is organized

| File or folder | What it does |
| --- | --- |
| `SUMMARY.md` | Defines the sidebar. |
| `WELCOME.md` | The home page. |
| `.gitbook.yaml` | Sets the root, the home page, and redirects. |
| Section folders, such as `store-data` | Hold the pages of each section. |
| `assets` folders | Hold the images that pages use. |

* List every new page in `SUMMARY.md`. Do not list a file twice.
* When you move or rename a page, add a redirect in `.gitbook.yaml`, so that old links keep working.
* Link to other pages with relative file paths, such as `forums-and-fips.md`. Use full URLs for external links.

## Page structure

Each page has a description, one title, and a first line that gives the answer.

```markdown
---
description: >-
  One or two sentences that say what the reader can do or learn here.
---

# Upload data

**Upload a file or folder with one command or one SDK call.**

## Before you start
```

| Frontmatter field | What it does |
| --- | --- |
| `description` | Summary shown in search results and link previews. Add it to every page. |
| `icon` | Optional Font Awesome icon name, such as `book-open`. |
| `hidden: true` | Optional. Hides the page from the sidebar. |
| `layout.width` | Optional. `default` or `wide`. |

## Page types

Decide which type a page is before you write it. Each page has one job.

| Type | Job | Shape |
| --- | --- | --- |
| Overview | Say what a section helps the reader do, and why. | Short introduction and links. |
| Concept | Explain what something is and how it connects to other things. | What it is, why it matters, related topics. No steps. |
| Tutorial | Take the reader to a finished result. | Numbered steps with a check for each result. |
| Reference | List exact commands, methods, values, or addresses. | Tables and code, with little explanation. |

### Tutorials

Use these parts, in this order. Leave out a part only if it does not apply.

1. A first line that says what the reader will have at the end.
2. A prompt that the reader can copy into an AI agent.
3. A **Requirements** box.
4. Networks and tokens.
5. How to fund the account.
6. Steps.
7. Troubleshooting.
8. Next steps.

The agent prompt names the page to follow and tells the agent when to stop:

{% code overflow="wrap" %}
```text
Help me host my static website on Filecoin by following this page:
https://docs.filecoin.io/guides/host-a-static-website.md

1. Use the Calibration testnet until I tell you to use mainnet.
2. Send me any approval or funding link, then wait for me. Never ask me for a private key or seed phrase.
3. Run the steps in order, and check each one worked before you go on.
4. If a step fails, stop and tell me which step and what happened.
```
{% endcode %}

## Write clearly

* Put the answer first, then the details.
* Use plain words and short sentences. Address the reader as "you".
* Make each page understandable on its own, because readers and agents can land on any page.
* Explain or link a new term the first time you use it.
* Use one term for one thing across pages.
* Do not repeat content from another page. Link to it.
* Do not skip steps.
* Say what success looks like after a command or a step.
* Say what to do when something fails, such as when a balance is too low.
* Test code samples against the current release of the tool or SDK.
* Give a source for numbers, such as prices, limits, and time periods.
* Remove outdated content.

## Names and terms

| Write | Notes |
| --- | --- |
| Filecoin | The project, protocol, or network. |
| FIL | The token. Write `100 FIL`. The smallest unit is `attoFIL` (10^-18 FIL). |
| Filecoin warm storage | Storage with copies that are ready to retrieve. |
| archival storage | Long-term storage in sealed sectors. |
| Filecoin SDK, Filecoin CLI, Filecoin Pin, Filecoin Pay | Product names. |
| Filecoin Console | The web console for accounts and payments. |
| storage provider | Use the full term first, then "provider". |
| Mainnet, Calibration testnet | Network names. Say which one a command uses. |
| onchain | One word. |
| Lotus | The software. Use `lotus` in code for the command. |

## Grammar and formatting

* Use American English and the serial comma: "one, two, and three".
* Use sentence case for titles and headings.
* Spell out an acronym the first time you use it on a page. Common ones, such as IPFS, are fine as they are.
* Use numbered lists for steps and bulleted lists for everything else.
* Use **bold** for buttons, fields, and window names that the reader interacts with.
* Put commands, file names, paths, and version numbers in `code`.
* Write keyboard shortcuts as `Ctrl` + `C`.
* Add a language to every code block. Put command output in its own block, marked `text`.
* Add alt text to every image.

For Markdown rules, use [markdownlint](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md). It is also available as a [VS Code extension](https://github.com/DavidAnson/vscode-markdownlint).

## GitBook blocks

Close every block that you open.

**Hints** draw attention to something. The styles are `info`, `success`, `warning`, and `danger`. Use `warning` for beta, alpha, and risk notices.

```markdown
{% hint style="warning" %}
This feature is in beta.
{% endhint %}
```

**Tabs** show alternatives, such as agent, CLI, and SDK instructions.

````markdown
{% tabs %}
{% tab title="CLI" %}
```sh
filecoin put ./report.pdf
```
{% endtab %}
{% tab title="SDK" %}
```ts
await synapse.storage.upload(data)
```
{% endtab %}
{% endtabs %}
````

**Code blocks with titles** name a file.

````markdown
{% code title="hardhat.config.js" %}
```javascript
module.exports = {
  solidity: "0.8.17",
};
```
{% endcode %}
````

**Expandable sections** hide optional detail.

```markdown
<details>
<summary>Advanced settings</summary>

Detail that most readers do not need.

</details>
```

**Cards** make a grid of links.

```markdown
<table data-view="cards">
  <thead>
    <tr><th>Title</th><th data-card-target data-type="content-ref">Target</th></tr>
  </thead>
  <tbody>
    <tr><td>Quickstart</td><td><a href="../getting-started/quickstart.md">Start here</a></td></tr>
  </tbody>
</table>
```

## Before you open a pull request

* Check that every link and heading link works.
* Check that new pages are in `SUMMARY.md`, and moved pages have redirects.
* Preview GitBook blocks to make sure they display correctly.
* Read the page as a new reader, and run each step.
