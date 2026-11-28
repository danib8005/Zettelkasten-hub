---
name: promote-undertaking
description: Turn what an undertaking in a workbench taught you into general, anonymised draft notes in the notes bundle, during the work or as a closing review when it ends.
---

# Promote from an undertaking

Follow `AGENTS.md`, [`docs/workbench.md`](../../docs/workbench.md) and your agent file. Tool-neutral: without file access, the person pastes the undertaking's files or a pack; the confirmed drafts are the result.

The workbench is read only. This skill writes nothing into it, except one link from the undertaking to a saved note (rule 2: links run workbench → notes), and only after confirmation.

## When
- **During the work:** the person points to a document, or the section «May become a note» in the undertaking file has candidates.
- **Closing review:** the undertaking ends, reaches a milestone, or a hosted assistant project around it is about to be closed. Then go through steps 1–7 for the whole undertaking and add step 8.

## Procedure
1. **Collect candidates.** Read the undertaking file («May become a note», «Decisions», «Open points») and the documents the person names. List each candidate in one line: the idea, and where it comes from (undertaking path). Do not read material the person did not point to; `20_Material` only on request.
2. **Split the strands.** For each candidate, separate what exists only because of the undertaking (assignment, client, names, numbers, dates, status) from what holds without it. Test: *Would this still be true and useful in another organisation, next year?* If nothing general remains, the candidate stays in the workbench.
3. **Check the notes first** with [`find-existing`](../find-existing/SKILL.md). Already covered → propose a link or an extension of that note, not a new one. Related → candidate link with a reason.
4. **Choose the type per strand.**
   - A synthesis only if the sources it combines are already source notes in the bundle; otherwise a concept or a thought.
   - A method, checklist or format → tool ([`write-tool`](../write-tool/SKILL.md)).
   - Literature the owner knows but that has no source note: label it «prior knowledge», and propose a source note for Distill instead of quoting from memory.
   - Never quote literally unless the quote is in a source note; check it there.
5. **Show the triage before drafting.** A short table: candidate, verdict (new note / extend / link only / stays in the workbench), type, reason. Wait for the person to choose; draft only the chosen ones.
6. **Write anew, anonymised.** Follow the type's skill ([`write-concept`](../write-concept/SKILL.md), [`synthesize`](../synthesize/SKILL.md), [`write-tool`](../write-tool/SKILL.md)). Put the experience context at the top as the owner's own note, generalised: roles instead of names, «a large organisation» instead of its name, no figures, dates or project names that point back. Do not copy sentences from the undertaking; rewrite.
7. **Anonymisation check, then hand over to [`draft-first`](../draft-first/SKILL.md).** Before showing each draft, scan it for: person names and initials (except agreed abbreviations from `AGENTS.md`), organisation, client, product and project names, exact figures, dates, places, internal terms, and links into the workbench. Report the result outside the note: «Anonymisation: checked, nothing found» or the list of what you removed or are unsure about. After the person confirms and the note is saved, propose the one-way link from the undertaking (`../<notes-folder>/…`) and, if they agree, remove the item from «May become a note».
8. **Closing review only: write the closing digest** (5 to 10 lines) at the end of the undertaking file, after confirmation:
   - **Promoted:** the notes created or extended (links).
   - **Stays here:** lessons only for this topic or client, as a short look back for a similar undertaking.
   - **Sources:** what was read in the undertaking and is not yet a source note → candidates for Distill.
   - **Results:** where the outputs (slides, texts) are kept; whether instructions or prompts are worth reusing.

## Final check
- Nothing written into the notes without confirmation; nothing moved or copied from the workbench; nothing deleted.
- Every draft passed the anonymisation check, and the result was reported outside the note.
- No note links into a workbench; the only new workbench link points from the undertaking to a saved note.
- Quotes come from source notes; literature without one is labelled «prior knowledge».
- Personal reflections stayed out (rule 6).
