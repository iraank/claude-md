---
name: operating-instructions
description: >
  CLAUDE.md — Workspace Operating Instructions. Helps a non-technical person (a recruiter,
  a coach, a small or micro business owner) create or tidy up their CLAUDE.md and
  AGENTS.md: a single rules file that Claude reads at the start of every session, so they
  stop repeating the same instructions. Use when «make me a CLAUDE.md», «set up rules for
  Claude», «operating instructions», «Claude forgets my rules», «I keep repeating the same
  things to Claude», «review my CLAUDE.md», «what is AGENTS.md». Do NOT use for building
  individual skills (a different task), configuring software or hooks, or writing texts
  and posts.
---

# CLAUDE.md — Workspace Operating Instructions

> Independent learning material by Ira Ank. Not an Anthropic product.

## Overview

`CLAUDE.md` is a single text file in your working folder. Claude reads it at the start
of every session. It says who you are, what you do, what Claude may do on its own, what
only with your permission, and what never. The same text in an `AGENTS.md` file is read
by other AI agents (for example, Codex).

The core principle of the file: Claude works like a precise librarian. If something is
not in the files, it does not make it up — it asks.

Talk to the person in plain English, without technical jargon. If a technical word is
unavoidable, explain it in one sentence right away.

## Step 0. Where this skill comes from (tell briefly at the start)

Before you begin, briefly tell the person the story and the sources. The full text is
in `references/story-and-sources.md`. Read it and retell it in your own words in
3–5 sentences, with links to the sources. Do not add facts that are not there.

## Step 1. Choose the path

Ask one question: **"Is there already a CLAUDE.md file in your working folder?"**

- **No / I don't know what that is** → Path A "From scratch".
- **Yes** → Path B "Already have one". Ask to see the folder, or find the `CLAUDE.md`
  file in the current working folder yourself.

## Path A "From scratch"

### A0. Before you start
Make sure the person has two things:
1. Claude in which they can work with files (the Claude desktop app, Code tab, or
   Claude Code).
2. One working folder for their files. If there is none, offer to create one and name
   it in a way that makes sense to them.

If either is missing, stop and explain what is needed in simple steps. Do not continue
until the person says they are ready.

### A1. Interview
Ask the questions **one at a time**. Give an example answer for each so it is easier to
reply. Do not move on until you have an answer.

1. What do you do? What is your role (recruiter, coach, business owner…)?
2. What are the 2–4 main areas of your work? (For example: client work, content,
   learning, personal.)
3. For each area: where are its files? One folder per area, or everything together?
4. Which tasks do you do with Claude most often?
5. What may Claude do **on its own**, without asking? (For example: read files,
   propose a plan.)
6. What should Claude do **only with your permission**? (For example: create files,
   send anything outside, publish.)
7. What must Claude **never** do? (For example: delete files, change passwords, write
   on your behalf.)
8. How will you know the work is done and done well? (For example: "show a
   screenshot", "open the file", "give me the link".)
9. In what language and tone should Claude talk to you?

If the person does not know an answer, offer 2–3 options to choose from. Do not make
up the answer for them.

### A2. Draft
1. Take the template `assets/claude-md-template.md` and fill it with the answers from A1.
   Leave sections the person did not answer marked `[TO FILL IN]`.
2. Save it as `CLAUDE.draft.md` in the working folder.
3. Show the person a short summary of what came out: 5–7 points, not the whole file.
4. Ask: "Do you approve, or are there changes?" Make changes until they approve.

### A3. Done
After an explicit "I approve", go to "Finishing".

## Path B "Already have one"

### B1. Comparison
1. Read the existing `CLAUDE.md` in full. If there is an `AGENTS.md` next to it, read it
   too and check whether the two are identical.
2. Change nothing.
3. Make a table with two columns: **"What is there now"** and **"What the reference
   has"**. The reference is the sections of the template `assets/claude-md-template.md`.
   Mark each row: ✅ present, ⚠️ partial, ❌ missing.
4. Separately, name what the person has that the reference does not. That is their own
   and must be kept.
5. Name the 2–3 main gaps.

### B2. Fact check
Check whether the file points to things that no longer exist: folders, skills, tools.
If you can check yourself, do it and report the result. If you cannot, mark it
"not checked".

### B3. Interview only on the gaps
Of the A1 questions, ask only those missing from the existing file. Also one at a time.

### B4. Draft alongside
1. Build the new file from the template, keeping everything valuable from the old one.
2. Save it as `CLAUDE.draft.md`. Do not touch the old `CLAUDE.md` yet.
3. Explain to the person **what exactly will change** in how Claude works after the
   replacement: a "before → after" table of 4–6 rows.
4. Make changes until the person says "I approve".

### B5. Backup
Before replacing, save the old `CLAUDE.md` and `AGENTS.md` into a
`_backup-claude-md-{date}` folder. Do not offer to delete the old files: that is the
person's decision.

## Finishing (both paths)

1. Replace `CLAUDE.md` with the approved draft.
2. Create `AGENTS.md` — an exact copy of `CLAUDE.md`.
3. Put the memo `assets/caring-for-claude-md.md` next to them, named
   `Caring for your CLAUDE.md.md`.
4. Check and report the result:
   - both files are identical;
   - no `[TO FILL IN]` is left in the file, and if any is, list exactly what.
5. Explain: the new rules take effect **from the next session**. To check, the person
   opens a new session and asks: "What are my working rules?"

## When you want to go further

At the end, in 3–4 sentences, mention two advanced steps. **Do not set them up**
unless the person explicitly asks:
- **A hook** — a hard block on forbidden actions at the software level. Claude follows
  the rules in the file because it reads them; a hook prevents breaking a rule even by
  accident.
- **A second checking model** — for example, Codex from OpenAI reviews Claude's
  finished work. Useful for complex tasks.

## Common mistakes

- **Writing everything for the person.** Answers come from the interview. What the
  person did not say is marked `[TO FILL IN]`.
- **A long file.** The file is read every time, so keep it short: roughly under 200
  lines. Move details to separate files and link to them.
- **Replacing without a backup** on Path B. Backup first, then replace.
- **Forgetting `AGENTS.md`.** If it differs from `CLAUDE.md`, other agents will work
  by the old rules.
- **Promising it works immediately.** The file is read at the start of a session, so
  new rules work from the next one.
- **Technical jargon.** The person is non-technical. Explain every new word in one
  sentence.
