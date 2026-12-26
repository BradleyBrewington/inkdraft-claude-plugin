# InkDraft for Claude

Work through your iPad handwriting, math derivations, system diagrams, Apple Pencil sketches, and annotated PDFs directly inside Claude without taking and uploading a new screenshot after every edit.

This plugin pairs the read-only **InkDraft** remote MCP connector with structured workflows for checking handwritten STEM steps, reviewing diagrams and PDF annotations, and re-reading only the pages you revised on your iPad.

## Start on your iPad

[Download InkDraft from the App Store](https://apps.apple.com/us/app/inkdraft/id6814674280) and check the [setup and eligibility guide](https://inkdraft.org/connect) before starting any subscription. The iPad app can be installed and used for local handwriting independently; connected reads require an active InkDraft Cloud entitlement and a Claude account that supports the connector. The optional plugin does not install the iPad app or grant Cloud access.

## Install the optional Claude plugin

Choose **one** plugin source. If InkDraft is already listed in the official Claude Code plugin directory, open the Discover tab, search for InkDraft and choose an install scope (or use the shell command below for this project only):

```sh
claude plugin install inkdraft@anthropic-plugin-directory --scope local
```

If it is not listed in your Claude Code client, use the self-hosted marketplace instead (the one-command shortcut on recent Claude Code versions installs at user scope; see the [official install guide](https://code.claude.com/docs/en/plugins/install) for other scopes):

```text
/plugin install inkdraft --marketplace BradleyBrewington/inkdraft-claude-plugin
```

Or on `claude.ai` and Claude Desktop (**Customize → Plugins → Add → Add marketplace**), enter `BradleyBrewington/inkdraft-claude-plugin` and add **InkDraft**, or connect the standalone **InkDraft** connector at [claude.ai/directory/inkdraft](https://claude.ai/directory/inkdraft).

## Use it

1. Install **InkDraft** on your iPad from the [App Store](https://apps.apple.com/us/app/inkdraft/id6814674280). Open Start writing, then the account icon and **Account & connections**. Sign into your InkDraft account; check Claude availability first, then confirm InkDraft Cloud is active. If already subscribed, use **Restore Purchases** rather than paying twice.
2. Connect the bundled **InkDraft** connector in Claude using the exact same sign-in method and InkDraft account as on your iPad.
3. Open a notebook document or annotated PDF in InkDraft on your iPad and wait until it shows **Synced**.
4. Ask Claude to finish reading the entire open InkDraft document—for example, to find the first incorrect step in a derivation without spoiling the full solution, transcribe equations while preserving your notation, or verify the blocks, arrows, and labels in a diagram.
5. Revise your handwriting on your iPad, wait for **Synced**, and ask Claude to recheck in the same conversation. A complete changed-page read uses the prior revision, retains unchanged pages, and follows all continuation cursors. If the old revision is unavailable or the document changed during the read, a new complete read is needed. See the [MCP reference](https://inkdraft.org/mcp-reference).

Included skills and commands:

- `check-handwritten-work`: Hint-first verification and faithful notation reading for handwritten math, physics, proofs, and problem sets, with incremental re-checks after iPad edits.
- `review-handwritten-diagram`: Structured inspection of handwritten block diagrams, circuits, free-body sketches, architecture drawings, and annotated PDF pages.
- `/inkdraft:read-ipad`: Read every page of the currently open synced iPad notebook in order.
- `/inkdraft:recheck-ipad`: Fetch changed pages since the last read in this conversation and verify revisions.

## Data and privacy

This plugin contains only Markdown instructions, an icon image, and JSON configuration. It runs no local scripts, hooks, or background code, and stores nothing itself.

When you connect and call the InkDraft MCP server at `https://inkdraft-accounts-565660877538.us-central1.run.app/mcp`, Claude authenticates via OAuth 2.0 with read-only permission (`paper.read`) to fetch metadata and rendered page images for the single document currently open and synced in InkDraft on your iPad. Local folders, inactive documents, and historical server snapshots are never accessible through the connector. Syncing a page shares source material for reading only and never authorizes external actions.

Requires the InkDraft iPad app, an active InkDraft Cloud connection, Internet access, and a Claude account that supports connectors. See [inkdraft.org/privacy](https://inkdraft.org/privacy), [inkdraft.org/terms](https://inkdraft.org/terms), and [inkdraft.org/support](https://inkdraft.org/support) for full service documentation.
