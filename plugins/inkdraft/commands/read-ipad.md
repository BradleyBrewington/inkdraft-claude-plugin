---
description: Read every page of the currently open synced InkDraft iPad notebook
---

Call `get_full_document` on the InkDraft connector (following every `nextCursor` until `complete` is `true`), save the `documentId` and `revision` baseline, summarize what is on each page, flag any ambiguous handwriting, and respond to the user's question or ask how they want to work through the pages.
