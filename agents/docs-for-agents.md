---
description: >-
  Read docs.filecoin.io as Markdown, find the files that list its pages, and
  search it with the MCP server's search_docs tool.
---

# Docs for agents

docs.filecoin.io serves every page as Markdown, and files that list its pages. The MCP server's `search_docs` tool searches the pages.

## Markdown versions

Every page has a Markdown version. To get it, add `.md` to the path, such as [`/agents/mcp.md`](https://docs.filecoin.io/agents/mcp.md), or send `Accept: text/markdown`:

```sh
curl -H 'Accept: text/markdown' https://docs.filecoin.io/agents/mcp
```

## Discovery files

| Path | Contents |
| --- | --- |
| [`/llms.txt`](https://docs.filecoin.io/llms.txt) | An index of every page in Markdown, from [llmstxt.org](https://llmstxt.org) |
| [`/llms-full.txt`](https://docs.filecoin.io/llms-full.txt) | Every page in one Markdown file |
| [`/sitemap.xml`](https://docs.filecoin.io/sitemap.xml) | Every page |
| [`/.well-known/mcp/server-card.json`](https://docs.filecoin.io/.well-known/mcp/server-card.json) | The card that describes the docs MCP server |

## Search the docs

The [MCP server](mcp.md) has a `search_docs` tool that searches docs.filecoin.io. The tool takes a `query` and returns the matching page excerpts, each with the page title and link. To read the whole page, the agent adds `.md` to the link.

[Was this page helpful?](https://airtable.com/apppq4inOe4gmSSlk/pagoZHC2i1iqgphgl/form?prefill_Page+URL=https://docs.filecoin.io/agents/docs-for-agents)
