---
name: charter
description: >
  Set up a project CLAUDE.md, or review and trim an existing one, so it holds only what the project is and what
  counts as good: purpose, the bar, pillars and a few hard rules. Use when a repo has no CLAUDE.md, when one has grown
  long, when the user asks to set up, review, update or trim CLAUDE.md, or invokes /charter.
---

# Project CLAUDE.md

The global `~/.claude/CLAUDE.md` says how to work. A project `CLAUDE.md` says what this project is and what good
looks like here. It stays short.

## Admission test

A line stays only if all three hold:

1. It is about what this project is or needs, not about how to write code.
2. It cannot be learned from the code, config, `package.json`, scripts or tests.
3. Without it, Claude would make a costly mistake.

A line that fails goes elsewhere:

- How-to-work rules that apply to any project: the global `CLAUDE.md`.
- Procedures: a project skill.
- Facts the code, config or tests already hold: deleted.
- Repeats of the global file: deleted.

Never write commands, a tech stack, a directory or module tour, lint or format conventions, or architecture that the
code shows.

## Shape

```md
# <name>

<1-3 sentences: what it is, who uses it, what it replaces or beats, API stability>

## The bar

- <when work is done, and how "better" is measured>

## Pillars

- <Pillar>: <what it means in this project, as a checkable statement>
- Stop and ask before trading one pillar for another.

## Rules

- Never <action> ...
- Always <action> ...
```

- Every line stands alone. It carries its own imperative (Never, Always, Only, Stop and ask) and never relies on its
  heading for meaning.
- The bar: 2 to 4 lines. Pillars: 2 to 4. Rules: at most 6, only things that cause damage when missed and that the
  code does not show (vendored files, production access, compatibility policy, private files).
- Target under 30 lines. Over 40 means something failed the admission test.
- A section with nothing real in it is left out. Never invent a pillar or a bar for a config package.
- Writing follows the global rules: plain ASCII, one claim per sentence, no filler.

## Setting up

1. Read the global `~/.claude/CLAUDE.md`, the README, `package.json` or `pyproject.toml`, and any `docs/` or roadmap
   notes for context.
2. Draft the intro from what you read.
3. Ask the user for the bar, the pillars and the rules. Offer a guess for each to react to.
4. Show the full file. Write it after approval.

## Reviewing

1. Read the project `CLAUDE.md` and the global `~/.claude/CLAUDE.md`.
2. Ask the user what went wrong in this project: mistakes Claude repeated, rules it ignored, things it had to be told
   twice. Offer options inferred from recent actions in the session, such as a correction the user made, a rejected
   edit or a rule they restated.
3. Turn each answer into a line for the file, a line for the global file, or a skill.
4. Run every existing line through the admission test and give it one verdict: keep, rewrite, move to global, move to
   a skill, delete (in code), delete (repeats global).
5. Show the proposed file, then a list of every line that leaves it with its verdict and destination.
6. Apply the project file after approval. Edit the global file only after a separate explicit approval for those
   lines. Create skills only when asked.
7. Never drop a project fact without listing it. A fact with no home is asked about, not deleted.
