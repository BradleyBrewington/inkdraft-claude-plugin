---
description: Read every page of the currently open synced InkDraft iPad notebook
---

To read the entire currently synced document, call `get_full_document({})`, retain all returned images and page metadata, then follow every `nextCursor` with `get_full_document({cursor: returnedCursor})` until `complete: true` and `nextCursor: null`. Save the document ID and revision only after the full read completes. If the read fails with `revision_conflict`, discard partial results and start again without a cursor. Summarize each page, flag ambiguous handwriting, and answer the user's question or ask how they want to work through the pages.
