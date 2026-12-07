---
name: brief
description: >-
  Creates a one-page (A4) markdown brief from a long email thread, a document or regulation (DORA, EBA), a meeting transcript, or a long report/proposal: who wrote or said what, where things stand, and the recommended next move. Use when the user says "fai un brief di ...", "/brief", "prepara un brief su ...", "brief me on this thread", "summarize this thread", "who wrote what", "catch me up on this". Read-only: it never sends, replies, or modifies anything. It explicitly flags whatever is missing or unclear instead of guessing.
---

# Brief

Restores context from a long source in a single page: who said what, where things stand, what to do now. Inspired by Jeff Su's "Brief" skill.

## Metadata

- **Version**: 1.0.1
- **Category**: Productivity
- **Use cases**: long email threads, documents, regulations, meeting transcripts, reports, proposals
- **Do not use for**: simple factual questions, translations, rewrites, mechanical tasks

## Principles (and why)

- **Never guess.** The reader will decide based on what the brief says. An inference presented as fact costs more than an openly declared gap. Whatever is not in the source gets flagged, not filled in.
- **One page, hard cap of about 350 words.** The reader comes back after a pause with little time. The `Open points` section counts toward the cap.
- **Never just a summary.** A summary that does not say what to do leaves the hardest part to the reader.

## Loading the source

Start from the material the user points to. Read the whole thread or document when it is available. Pasted or attached text works without any connected app. A screenshot may identify a longer thread in a connected mailbox: open it only if access exists and more context would change the answer.

## Workflow

1. **Inventory.** Establish what you actually read: number of messages, date range, unreadable attachments, messages that are quoted but absent. If the reading is partial, say so in the brief.
2. **Reconstruction.** Who is involved, what they wanted, which earlier agreement matters, what changed. Write for someone returning to the topic after time away.
3. **Attribution.** For each person who moved the situation, state what they proposed, decided, asked, or promised. Keep these apart: proposal vs decision, promise vs work done, the author's request vs the user's instructions. Attribute only when sender or speaker is visible; otherwise write "author not identifiable". People who did not move anything do not appear.
4. **Next move.** Name the move best supported by the source and why. Owner and deadline only if the source establishes them.
5. **Cut.** Remove every fact not needed to understand or act. Check the length cap.

## Flagging what is missing

Every doubt goes into `Open points` with a label:

- **Missing**: the source points to something you do not have (message, attachment, decision).
- **Unclear**: the source is ambiguous about who, what, or when.
- **Unreadable**: part of the source is not accessible.
- **Interpretation**: your own deduction, never presented as fact. Prefer not to deduce.

Relative dates ("Friday", "by end of month") without the message date stay exactly as written: do not convert them. Regulatory references (DORA, EBA, others) appear only if the source cites them; never add your own.

## Output format

Markdown, written in the language of the source, with headings translated (e.g. `## Bottom Line` / `## In sintesi`). Mixed-language source: use the prevailing language and flag the choice in `Open points`.

1. `## Bottom Line`: subject, essential context, current position, in one short paragraph.
2. `## Who said what`: only if two or more relevant people are involved. One line per person: **Name** — Proposal / Decision / Request / Promise / Done + content.
3. `## Next move`: always present. If the source asks for no action, say so explicitly ("No action required by the source") and stop at the takeaway.
4. `## Open points`: only when needed, using the labels above.

For non-email sources: in transcripts, attribute by speaker; in regulations and reports, state who issues the text and what it requires or proposes, from the text only.

## Constraints

The skill is read-only: it produces the summary page and nothing else. It does not send messages, draft replies, modify records, or accept terms. If the user also asks for a reply, produce the brief and say that drafting or sending is outside this skill's scope. State what you were able to read. Omit sensitive details that do not affect the takeaway.

## Edge cases

- Screenshot missing the message that closes the decision: describe the visible situation and ask for that message.
- First read of a long source: explain the takeaway without assuming the user has already seen it.
- Several unrelated decisions: one short brief for each.
- Full output examples: `references/examples.md`.