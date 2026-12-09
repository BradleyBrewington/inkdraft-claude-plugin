---
name: check-handwritten-work
description: Check handwritten iPad math, physics, proofs, equations, or homework steps in InkDraft. Use when the user asks to read their iPad notebook, find the first incorrect step in a handwritten derivation without spoiling the full solution, transcribe handwritten equations faithfully, or recheck a correction after editing on their iPad.
---

# Check Handwritten Work with InkDraft

Follow this workflow when checking handwritten equations, derivations, problem sets, or study notes synced from InkDraft on iPad:

1. **Fetch the current iPad pages accurately:**
   - For the first read in a conversation (or whenever the user asks for the entire notebook or switched documents), call `get_full_document` with no cursor, then repeat with each returned `nextCursor` until `complete` is `true` and `nextCursor` is `null`. Save the returned `documentId` and `revision` as your baseline.
   - When the user says they fixed or revised their work on their iPad and asks you to recheck, call `get_document_changes` using your saved `documentId` and `sinceRevision`. Follow `nextCursor` until `null`, update only the changed pages, and advance your baseline. If `status` is `resync_required`, call `get_full_document` from scratch.
   - If the document is empty or older than expected, check `get_profile` and tell the user the one step to take (open the document in InkDraft on their iPad, confirm **Synced**, and verify they signed in with the same sign-in method).
2. **Transcribe before evaluating:**
   - Quote or transcribe in LaTeX the exact handwritten lines you are checking, preserving the user's own variable names, subscripts, and notation.
   - Never guess ambiguous handwriting (for example, `z` vs `2`, `v` vs `\nu`, or `\sin x^2` vs `(\sin x)^2`). Flag any unclear stroke and ask the user to confirm before marking it wrong.
3. **Check step by step without spoiling:**
   - Identify only the **earliest** line with an unsupported leap, sign slip, missing derivative/integral factor, or unit mismatch.
   - If every written step is valid so far, state clearly that no error was found in the current steps. Do not invent mistakes.
   - Unless the user explicitly asks for the full worked solution, give a concise conceptual hint pointing to that line rather than writing out the final answer.
4. **Close the revision loop:**
   - Invite the user to revise that step in InkDraft on their iPad, wait for **Synced**, and ask for a recheck. Always read the updated page image with `get_document_changes` rather than relying on an earlier transcription.
