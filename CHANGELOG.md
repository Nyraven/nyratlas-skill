# Changelog

## 0.1.4

- The company is named Nyraven in the license and the plugin manifests.

## 0.1.3

- The color standard is never assumed. `nyr.standardOf(doc)` reads an existing cable's
  standard, else the project's `settings.fiber.standard` from the page, so an empty enclosure
  in a project on another standard gets the right one; the references and /agents.md stop
  calling `tia598` the usual one. A project may be on any standard its settings page lists.

## 0.1.2

- The plan step says what destructive means: existing data is never a placeholder, whatever
  it is called or however little-saved; nothing that exists is cleared, replaced, deleted or
  repurposed without the person's explicit authorization naming the object or the bounded
  batch and the operation; a request to build or update is not that permission, and neither
  is restorable history; when in doubt, add beside it and ask. Only the access given, never
  another person's session, token or credentials. The same section is on /agents.md and
  /mcp.md.

## 0.1.1

- An agent that has NyrAtlas as an MCP server is told to use it: the server's tools, the
  `read-docs` tool or `/mcp.md` for the contract, no signed-in tab needed and none to wait
  for. The browser procedure is for working without a token. An agent holding both had read
  the old text as "the tab or nothing" and stopped.

## 0.1.0

First version. Outside-plant projects only.

- The procedure: establish, preflight, read, plan and ask, write one enclosure at a time,
  rebase once on a 409, settle and verify on screen, report.
- References: the `readOnly` preflight block, the enclosure document and the rules the server
  holds it to, every answer code and its recovery, the on-screen check, the plan file in brief.
- Scripts for the tab's console: `session.js`, `read-state.js`, `save-state.js`,
  `verify-enclosure.js`.
- Install notes for the agents people use.
- `LICENSE.md`: proprietary, free to copy and use with NyrAtlas and nothing else.
- `.claude-plugin/`: the folder is a Claude Code plugin and its own marketplace, so
  `claude plugin install nyratlas --marketplace Nyraven/nyratlas-skill` works; INSTALL.md gains
  the one-command `npx skills add Nyraven/nyratlas-skill` and the exact Codex paths.
