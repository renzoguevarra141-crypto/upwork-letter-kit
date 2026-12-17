# upwork-letter-kit

Two Claude Code skills that write Upwork applications the Loom-first way:

- **/upwork-letter**: give it a job post and your proof bank. It writes a custom cover letter (template line for line), a glanceable Loom script (tabs to show, talking points, the post's attention test phrase) and screening answers.
- **/loom-filmed**: paste your Loom link after you record. It drops the link into the letter and answers, re-checks them and prints the final text to paste.

Pure writing. Nothing here touches Upwork, spends Connects, or calls any API. You paste and submit yourself.

## Install

```bash
git clone <this repo url> upwork-letter-kit
cd upwork-letter-kit
```

Then pick one:

- **Use it in this folder (simplest):** open Claude Code inside `upwork-letter-kit/`. The skills in `.claude/skills/` load automatically.
- **Use it in your own project:** copy `.claude/skills/upwork-letter` and `.claude/skills/loom-filmed` into your project's `.claude/skills/`, plus the `templates/` folder.
- **Use it everywhere:** copy both skill folders into `~/.claude/skills/`, and keep `templates/` and `proof-bank.md` in whichever folder you run Claude Code from.

## Set up (10 minutes, once)

1. `cp templates/proof-bank.example.md proof-bank.md`
2. Fill in `proof-bank.md` with YOUR real results: name, what you do, one credibility line, hours, and one row per real result. The skills only claim what is in this file, so the more real rows, the better the match per job.
3. Open `templates/cover-letter-template.md` and rewrite the fixed lines (the body and the close) in your own voice once. After that only the placeholders change per job. (Other people in the group are using this kit too, so make your fixed lines your own.)

`proof-bank.md` and `jobs/` are in `.gitignore` so your private results never get pushed if you fork this.

## Use

Paste a job:

```
/upwork-letter
<paste the whole job post here>
```

Or save it first and point at it:

```
/upwork-letter jobs/airtable-intake/job.md
```

You get `jobs/<slug>/proposal.md` (letter plus screening answers) and `jobs/<slug>/loom-script.md`. Try it on `examples/job.example.md`; it has a hidden "pineapple" attention test to see if the skill catches it.

Record your Loom from the script, then:

```
/loom-filmed https://www.loom.com/share/abc123
```

It fills the link in, checks the first line is still 130 characters or less before the link, and prints the final letter and answers. Paste them into Upwork and submit.

## The rules baked in

- Attention tests in the post ("start with the word X") always go first.
- First line: "Hi", names their build in their words, link starts within 130 characters.
- Every claim comes from your proof bank. No invented numbers, clients or years.
- Never "already started" or "built this for you" unless your Loom shows it.
- Ends on a question asking for a message. No calendar links before a contract.
- Loom script is bullets to glance at, not a script to read. Mouse on their words.
