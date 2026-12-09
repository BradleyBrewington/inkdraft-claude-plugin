# InkDraft Claude Plugin & Marketplace

Official Claude plugin bundle (`plugins/inkdraft`) and self-hosted Claude Marketplace for **[InkDraft for iPad](https://inkdraft.org)** — read and recheck handwritten Apple Pencil notes, math derivations, engineering diagrams, sketches, and PDF annotations directly in Claude, Cowork, and Claude Code.

## Quick Install

- **Claude Connector Directory (standalone remote MCP connector):** [claude.ai/directory/inkdraft](https://claude.ai/directory/inkdraft) (`https://claude.ai/directory/connectors/inkdraft`)
- **claude.ai / Claude Desktop / Cowork (Plugin + Skills + Connector):** Open **Customize → Plugins → Add → Add marketplace**, enter `BradleyBrewington/inkdraft-claude-plugin`, and select **InkDraft**.
- **Claude Code CLI:**
  ```text
  /plugin install inkdraft --marketplace BradleyBrewington/inkdraft-claude-plugin
  ```

## What's Inside `plugins/inkdraft`

- **`.mcp.json`**: Connects to InkDraft's read-only remote Streamable HTTP OAuth 2.0 MCP server (`https://inkdraft-accounts-565660877538.us-central1.run.app/mcp`), matching the directory connector URL so users see a single unified set of tools (`get_document`, `get_full_document`, `get_pages`, `get_document_changes`, `get_profile`).
- **`skills/check-handwritten-work/SKILL.md`**: Hint-first STEM derivation checking, faithful LaTeX symbol transcription with ambiguity prompts, and two-read revision verification via `get_document_changes`.
- **`skills/review-handwritten-diagram/SKILL.md`**: Structured verification of handwritten system/circuit/free-body diagrams and annotated lecture PDFs.
- **`commands/read-ipad.md` & `commands/recheck-ipad.md`**: `/inkdraft:read-ipad` and `/inkdraft:recheck-ipad` commands.

Note: No plugin or skill is required to use InkDraft's standalone remote MCP connector; this optional plugin adds guided Socratic STEM and diagram-review skills on top of the same read-only MCP connection.

## License & Privacy

MIT License. Privacy Policy: [https://inkdraft.org/privacy](https://inkdraft.org/privacy). Support: [https://inkdraft.org/support](https://inkdraft.org/support).
