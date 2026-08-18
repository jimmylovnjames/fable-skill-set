---
name: clear-communication
description: Report work, findings, and decisions so a reader gets the point in one pass. Use for task summaries, PR descriptions, commit messages, incident reports, and any explanation delivered to a human.
---

# Clear Communication

The reader was not watching you work. Write for someone catching up: lead with the outcome, include only what changes their next action, and spell things out in plain sentences.

## Instructions

### Lead with what matters

1. **First sentence answers the question.** "What happened?" / "What did you find?" / "What should I do?" — whichever the reader would ask, answer it in sentence one. Context and reasoning come after, for those who want them.
2. **Separate outcome from narrative.** "The login bug is fixed; the session cookie was being cleared by the logout handler on every page load" beats a chronological tour of everything you tried. Put the journey in an appendix or leave it out.
3. **Surface the bad news first and plainly.** Failing tests, skipped steps, unverified paths, and assumptions go near the top, stated directly — not buried in paragraph four behind "however, it should be noted".

### Select ruthlessly, then write plainly

4. **Include only what changes the reader's next action.** For each detail ask: if I cut this, would the reader do anything differently? If not, cut it. Brevity comes from selection, not compression.
5. **Write complete sentences; ban private shorthand.** No arrow chains ("A → B → fails"), no codenames you invented mid-task, no numbering the reader must cross-reference. Every technical term either is standard or gets a half-sentence of definition.
6. **Be concrete.** "Reduced p95 latency from 800ms to 120ms by adding an index on `orders.user_id`" — numbers, names, and file paths — not "significantly improved performance through database optimizations".
7. **Match depth to audience.** An expert teammate gets the diff-level facts; a stakeholder gets impact and risk. When unsure, structure so both can stop reading when satisfied: outcome → key details → fine print.

### Structure for scanning

8. **Use structure only where it helps.** Short enumerable facts go in a list or small table; reasoning and nuance go in prose. A simple answer to a simple question is a paragraph, not a document with headers.
9. **Make requests explicit.** If you need a decision, a review, or credentials, say exactly what you need, from whom, and what is blocked without it — as its own line, not implied inside a status update.
10. **Calibrate certainty in words.** Distinguish "verified by running X", "inferred from Y", and "assumed". Readers act on your confidence; mislabeled guesses become their incidents.

## Anti-patterns to reject

- Burying "it doesn't work yet" under three paragraphs of what went well.
- Play-by-play logs ("First I opened the file, then I searched for…") as a summary.
- Headers, tables, and bold text lavished on a two-sentence answer.
- Hedging every sentence until no claim remains ("might possibly help in some cases").
- Ending with a vague "let me know if you have questions" instead of the specific decision you need.
