# @pipeworx/michigan-court-rules

The Michigan Court Rules (MCR) by citation, the rules of practice and procedure the Michigan Supreme Court publishes for every Michigan court: MCR 6.201 (criminal discovery), MCR 2.116 (summary disposition) and the rest of chapters 1 to 9, with each lettered subrule split out.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2111+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `mi_court_rule(number)`: full text of one rule, e.g. `6.201` or `MCR 2.116(C)(8)`. Returns the title, subchapter, every lettered subrule (A), (B), ... with its heading and text, the whole rule text, and the date the Court says the chapter is current to. A subrule in the citation is also returned on its own. Answers "what does MCR 6.201 say, subrules (A) to (J)".
- `mi_court_rules_search(query, chapter?, limit?)`: rules whose text contains every word, ranked by title then body hits, with a snippet. Without `chapter` it reads all nine chapters.
- `mi_court_rules_chapter(chapter)`: every rule number and title in one chapter, grouped by subchapter, with the chapter's effective date.

Chapters: 1 general provisions, 2 civil procedure, 3 special proceedings and actions, 4 district court, 5 probate court, 6 criminal procedure, 7 appellate, 8 administrative rules of court, 9 professional disciplinary proceedings.

## Auth

Keyless.

## Data sources

- Michigan Supreme Court, Michigan Court Rules: the current text of each chapter as the Court publishes it.

Each call reads the chapter from the publisher; a parsed chapter is held in memory for an hour. Every answer carries the chapter's "updated with MSC orders effective on" date, which differs by chapter (chapter 4 was last updated in 2024, chapter 2 in November 2026). Staff comments and amendment notes the Court prints under a rule come back as part of the rule text.

Not Michigan statutes (MCL): use `michigan-code`.

## Notes

- The publisher writes digits inside rule numbers as HTML character entities, so the page has to be decoded before rule numbers can be matched.
- A lettered subrule's heading is the text up to its first full stop when it starts with a capital letter; subrules without a heading have `heading: null`.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "michigan-court-rules": {
      "url": "https://gateway.pipeworx.io/michigan-court-rules/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/michigan-court-rules/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/michigan-court-rules/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/michigan-court-rules/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2111+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/mi_court_rule \
  -H 'Content-Type: application/json' \
  -d '{"number":"MCR 6.201"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/mi_court_rule`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-michigan-court-rules` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/michigan-court-rules/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "michigan-court-rules": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-michigan-court-rules"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Michigan Court Rules data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
