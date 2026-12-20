# InkDraft Claude Plugin & Marketplace

Official Claude plugin bundle (`plugins/inkdraft`) and self-hosted Claude Marketplace for **[InkDraft for iPad](https://inkdraft.org)** — read and recheck handwritten Apple Pencil notes, math derivations, engineering diagrams, sketches, and PDF annotations directly in Claude, Cowork, and Claude Code.

## Quick Install

**Start on your iPad:** [Download InkDraft from the App Store](https://apps.apple.com/us/app/inkdraft/id6814674280), then follow the [pairing guide](https://inkdraft.org/connect). Connected reading needs InkDraft Cloud and the same InkDraft account on iPad and when you authorize Claude. Open a document on iPad and wait for **Synced**. In Claude, have the connector finish a full read of that document before editing. After your edit, wait for **Synced** again and ask Claude to read the changed pages in the same conversation.

- **Claude Connector Directory (standalone remote MCP connector):** [claude.ai/directory/inkdraft](https://claude.ai/directory/inkdraft) (`https://claude.ai/directory/connectors/inkdraft`)
- **claude.ai / Claude Desktop / Cowork (Plugin + Skills + Connector):** Open **Customize → Plugins → Add → Add marketplace**, enter `BradleyBrewington/inkdraft-claude-plugin`, and select **InkDraft**.
- **Claude Code:** To choose where the plugin is installed, add the marketplace and then select an install scope in the plugin details:
  ```text
  /plugin marketplace add BradleyBrewington/inkdraft-claude-plugin
  ```
  Open `/plugin`, go to **Discover**, and choose **InkDraft** from `inkdraft-marketplace`. Select the install scope in the plugin details.

  The one-command shortcut requires Claude Code 2.1.275 or later. Starting with 2.1.339 it installs from this GitHub source at user scope without asking for confirmation:
  ```text
  /plugin install inkdraft --marketplace BradleyBrewington/inkdraft-claude-plugin
  ```
  See [Claude Code’s installation guide](https://code.claude.com/docs/en/plugins/install#add-a-marketplace-and-install-in-one-command).

## What's Inside `plugins/inkdraft`

- **`.mcp.json`**: Connects to InkDraft's read-only remote Streamable HTTP OAuth 2.0 MCP server (`https://inkdraft-accounts-565660877538.us-central1.run.app/mcp`), matching the directory connector URL so users see a single unified set of tools (`get_document`, `get_full_document`, `get_pages`, `get_document_changes`, `get_profile`).
- **`skills/check-handwritten-work/SKILL.md`**: Hint-first STEM derivation checking, faithful LaTeX symbol transcription with ambiguity prompts, and two-read revision verification via `get_document_changes`.
- **`skills/review-handwritten-diagram/SKILL.md`**: Structured verification of handwritten system/circuit/free-body diagrams and annotated lecture PDFs.
- **`commands/read-ipad.md` & `commands/recheck-ipad.md`**: `/inkdraft:read-ipad` and `/inkdraft:recheck-ipad` commands.

Note: No plugin or skill is required to use InkDraft's standalone remote MCP connector; this optional plugin adds guided Socratic STEM and diagram-review skills on top of the same read-only MCP connection.

## License & Privacy

MIT License. Privacy Policy: [https://inkdraft.org/privacy](https://inkdraft.org/privacy). Support: [https://inkdraft.org/support](https://inkdraft.org/support).
