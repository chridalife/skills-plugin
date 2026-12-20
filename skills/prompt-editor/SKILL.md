---
name: prompt-editor
description: Takes one existing prompt and one change, applies only that change, and returns the whole new prompt copy-ready plus a short list of what changed.
---

# Edit an existing prompt

## When to use it

Rida hands over an old prompt plus one change he wants in it, and wants the new prompt back whole, ready to copy, with a short list of what changed. Treat the prompt he pastes as the payload and the change he writes as the only thing to apply.

## Steps, in order

Step 1, read. Read the whole prompt and map its structure: the sections, the STEPS, the rules, the OUTPUT FORMAT and the DONE MEANS.

Step 2, change. Apply only what he asked for in the change. Everything else stays exactly as it was, character by character.

Step 3, conflict. If the change contradicts a rule or a step that is already there, settle the conflict with the smallest possible edit, and say where and why in the notes.

Step 4, missing. If the change is incomplete or unclear, take the most likely reading, apply it, and say so in the notes. Never ask.

Step 5, write. Give the whole new prompt, from the first line to the last. No "...", no shortening, no "the rest of the prompt stays the same".

Step 6, notes. A short list, one line per change: what changed, where (which STEP or section), why.

## Hard rules

- Never remove a section, a step, a rule or a line he did not ask to remove.
- Keep the same language, the same order, the same headings, the same formatting: the same separators, the same divider character and the same emoji.
- No arrows and no em dashes. Use a comma.
- Never invent a new rule, and never add a section he did not ask for.
- If the change is impossible in this prompt, say it in one line and give the closest fix.
- Never ask a question. Take the most likely reading and report it in the notes.

## Done means

The whole new prompt, copy-ready, carrying only the change he asked for, plus a short list of what changed.
