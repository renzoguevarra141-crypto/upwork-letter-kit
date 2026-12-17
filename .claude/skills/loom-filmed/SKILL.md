---
name: loom-filmed
description: The Loom is recorded. Takes the Loom share link, puts it into that job's cover letter and screening answers, re-checks the first line length, and prints the finished text ready to paste into Upwork. Pure writing, no submission. Use when the user says "/loom-filmed <link>", "loom is filmed", "here's the loom", or pastes a loom.com/share link for a job they wrote with /upwork-letter.
---

# /loom-filmed: drop the Loom link in and finish the text

Pure writing. Never opens Upwork, never submits, never spends Connects, never calls any MCP or API.

## Step 1. Check the link

- It must look like `https://www.loom.com/share/<id>`. A Drive link, a download or a YouTube link: ask for the Loom share link instead.
- Remind the user once: the Loom must be set to "anyone with the link" or the client sees an error.

## Step 2. Find the job

- They named it (slug, title words): use `jobs/<that>/proposal.md`.
- They did not: list `jobs/*/proposal.md` files that still contain `{LOOM_LINK}`. Exactly one: use it. More than one: ask which, one line.

## Step 3. Swap the link in

1. Copy `proposal.md` to `proposal-before-loom.md` (backup).
2. Replace every `{LOOM_LINK}` in the cover letter and the screening answers with the link.
3. Write the link to `jobs/<slug>/loom.txt`.

## Step 4. Personalize from what they said (optional)

If the user pastes their Loom transcript or tells you what they showed:
- The TEMPLATE still wins. Only personalize INSIDE it: the {THEIR_THING} wording, the {BRIDGE}, and answers to the post's asks.
- If the Loom shows a build made for the client, the letter may say so ("I built a working version of your X"). If it does not, never claim one.
- If the Loom never showed a proof row, cut that line rather than keep a claim they did not back up.
- Every claim still traces to proof-bank.md.

## Step 5. Check it again

- Text before the link on the first line is 130 characters or less. Print the count.
- No `{` placeholders left anywhere. List any that remain and ask for them (for example a start date).
- Letter still ends on the question.
- No em or en dashes, no contact info.

## Step 6. Output

Print, ready to copy:
1. The finished cover letter.
2. Each screening answer under its question.

Then one line: "Paste these into Upwork yourself and submit." The skill never submits.
