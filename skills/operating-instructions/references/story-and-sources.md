# Story and sources

## Where the need came from (in Ira Ank's words)

I optimise my own work with AI, and I decided that someone else might need this too.

I went to see how experienced masters work, the people who build large language
models. And I realised that a rules file like this is essentially the foundation, and
that many people need it.

After an AI course I already had a base of other people's skills, and I knew how to
build my own. But I still had no system. Most importantly, my rules were not written
down. They were scattered, and there was no single file that Claude would read every
time. So I kept having to repeat the same things.

## Before and after

| Before | After |
|---|---|
| The old rules file came from a course and mostly described someone else's skill library | The file describes my work: who I am, my areas and folders |
| Some skills the file pointed to were already switched off | A table of working skills only |
| My rules lived in ~15 separate Claude memory notes and worked only if Claude remembered them | The rules are gathered in one block: "Do on your own / Ask first / Never" |
| Claude could start doing things without asking | The first step of every new task is an interview: what is actually needed |
| "Done" meant "I think so" | "Done" only with proof: a screenshot, an opened file, a live link |
| `AGENTS.md` was an outdated copy | `AGENTS.md` = an exact copy of `CLAUDE.md` |

## Chain of sources

1. **Andrej Karpathy** — author of the ideas.
   - Gist "LLM Wiki" (4 April 2026): https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
     He calls the `CLAUDE.md` (for Claude Code) / `AGENTS.md` (for Codex) file
     "the schema": the document that tells the model how everything is organised and
     which conventions to follow.
   - Talk "From Vibe Coding to Agentic Engineering" at Sequoia AI Ascent 2026, in
     conversation with Stephanie Zhan: https://www.youtube.com/watch?v=96jN2OCOfLs
     Ideas: the human owns the spec (what exactly needs to be done), and the result
     should be checked by a verifier (something that honestly says "yes, correct" or "no").

2. **Austin Marchese** — broke down Karpathy's ideas in the video "Stop Prompting
   Claude. Use Karpathy's Method Instead.": https://www.youtube.com/watch?v=7zZy1QTvokM
   This is where the "three layers" structure (spec, verifier, environment) and the
   working prompts for Claude come from, for example:
   - "Interview me to identify the goal of this project."
   - "Bias towards smaller and more compartmentalized specs."
   - "Make me verify key decisions explicitly."

3. **Ira Ank** — adaptation for non-technical people:
   - two paths: "from scratch" and "already have one";
   - an interview at the start of every task;
   - proof instead of "I think so";
   - a backup before replacing;
   - the memo "Caring for your CLAUDE.md";
   - her own story.

**How to credit correctly:** "based on Andrej Karpathy's ideas, as broken down by Austin
Marchese, adapted by Ira Ank". Not "Karpathy's method": Karpathy himself did not call
his approach that.
