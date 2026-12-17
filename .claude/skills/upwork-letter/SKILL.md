---
name: upwork-letter
description: Write an Upwork application from a job post and your own proof bank. Produces a custom cover letter that follows the template line for line, a glanceable Loom script (talking points, tabs to show, the post's attention test phrase), and screening answers. Pure writing, no submission. Use when the user says "/upwork-letter", "write my cover letter for this job", "write the Loom script for this job", or pastes an Upwork job post.
---

# /upwork-letter: cover letter, Loom script and screening answers

Pure writing. This skill never opens Upwork, never submits, never spends Connects and never calls any MCP or API. It reads files and writes files.

## Inputs

1. **The job post.** Pasted text in chat, or a path to a saved file (for example `jobs/<slug>/job.md`). If neither is given, ask for it in one line.
2. **The proof bank.** `proof-bank.md` in the project root (copied from `templates/proof-bank.example.md` and filled in). If it is missing or still has `{` placeholders in the Me section, stop and tell the user to fill it first. Every claim in every output comes from this file. Nothing else.
3. **The templates.** `templates/cover-letter-template.md` and `templates/loom-script-template.md`. If the user customized their fixed lines there, use theirs word for word.

## Output

Make a folder `jobs/<short-slug>/` (skip if the job file already lives in one) and write:

- `job.md` (the post, if it was pasted)
- `proposal.md` (cover letter, then a `## Screening answers` section)
- `loom-script.md`

Then show all three in chat.

## Step 1. Read the job

Pull out:
- Title, budget, what they want built, in their words.
- Client's first name ONLY if the post or a review states it. Never guess.
- Company name if stated. Never look it up.
- **Attention tests.** Read the WHOLE post for a hidden instruction: "start your proposal with the word X", "mention your favorite color", "answer this first". If found, it goes FIRST in the letter and in the Loom script. Say in the chat that you found and followed it. This is the single most common reason applications get ignored.
- Their asks, in the order they listed them.
- Every screening question, plus any question asked inside the post body.

## Step 2. Pick the proof

Match the job's keywords (tools, "dashboard", "chatbot", "automation") against the Service / keywords column in proof-bank.md. Pick the closest row as the MAIN proof; it drives the first line, the Loom proof tab and the first screening answer. Add up to two more rows for the body if they are real and relevant. The proof must be the same KIND of system as the ask. Never use a default row just because it is your best one.

No row matches: write honestly about the closest thing you have built, with no number.

## Step 3. Write the cover letter

Follow `templates/cover-letter-template.md` line for line. Fill only the placeholders. Do not reword the fixed lines.

Checks before you call it ready:
1. Attention test line first, if the post has one.
2. First line starts with "Hi", names THEIR build in their words, and the text before `{LOOM_LINK}` is 130 characters or less. Count it and print the count. Over 130: shorten {THEIR_THING} first, never the proof number.
3. Every number and claim traces to a proof-bank.md row. List the row ids used under the letter as `<!-- proof: P1, P3 -->`.
4. No "already started", "built this for you", "yours free" (the Loom-filmed step can add that only if the Loom actually shows a build for them).
5. Ends on the question. Nothing after it.
6. No em dashes or en dashes. No contact info (Upwork bans it before a contract).
7. Leave `{LOOM_LINK}` as the literal placeholder.

Voice: one idea per line, short words, money first then names, at most one word in CAPS, a low effort ask at the end.

## Step 4. Screening answers

For each question, in the order asked:
1. Line one is the direct answer (yes, no, the number, the timeline).
2. Then the real system and its result from the proof bank.
3. Then one short clause on how it maps to their job.

Rules:
- The FIRST answer opens with the outcome, then `{LOOM_LINK}`. Clients often read answers before the letter.
- "How would you" questions: answer the how first, add proof only if it shows the same step.
- Nothing in the bank fits: say so plainly ("Not in Airtable yet, so I won't claim it. Here's how I'd do it: ..."). Never invent.
- Time zone, hours and reply time come from the Me section of the proof bank.
- No "N years of experience" unless the bank says it.

## Step 5. Loom script

Fill `templates/loom-script-template.md`. Bullets to glance at, never a script to read out loud.
- {ASK_1..3}: EXACT short phrases copied from their post (3 to 8 words each), in their order, so the user can put the mouse on them.
- {PROOF_RESULT}: same row as the letter's first line, result first, tool name second.
- {SAVE_OR_MAKE}: numbers from THEIR post only. No number in the post: plain words.
- Attention test phrase: copy it exactly, or write "No attention test in this post".
- Tabs: list the actual links from the proof bank row's "Link to show" column.

## Step 6. Report in chat

Short:
- Attention test: found and followed (quote it) or none.
- Proof rows used.
- First line character count.
- Any placeholder you could not fill and why (for example no client name).
- Next step: "Film the Loom, then run /loom-filmed <link>".

## Never

- Submit, bid, boost, or touch Upwork or any account.
- Invent a client, number, tool, testimonial or year of experience.
- Put a phone number, email or outside calendar link in anything.
