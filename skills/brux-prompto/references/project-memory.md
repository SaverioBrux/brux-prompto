# Project memory

Read this when the prompt will run on an agent connected to a project folder (Claude Code,
Cowork and similar) and the work will not finish in one session. It holds for any
project, not only code: a research dossier, a campaign, a book, a migration. Skip it for
one-shot tasks, where it is only overhead.

Every new session starts with an empty context, so the agent keeps its memory on disk, in
two files with different jobs. The split is the point:

- **The instructions file** (`CLAUDE.md` on Claude Code and Cowork, `AGENTS.md` on other
  agents): what stays true. Goal, rules and conventions, how to run and check things, the
  definition of done, the guardrails. Short, because it is loaded in every session and
  long files are followed less well.
- **The status file** (`STATUS.md`): what moves. Rewritten to the current state rather
  than appended to, with a date, following the handoff rules: exact names and numbers,
  final versions only.

Three details make it work:

1. The instructions file carries these memory rules and the spec itself (objective, done
   criteria, verification, limits), because the kickoff prompt is gone after the first
   session.
2. It points to the status file so it is read at the start of every session (on Claude
   Code, an import line on its own, without quotes or backticks).
3. At the start of a session the agent checks the status against the real files before
   trusting it: a stale status is worse than none.

If the decisions grow many, the old ones move to `DECISIONS.md`. The status is rewritten to
the present; the log is history, so a changed decision is a new dated entry that marks the
old one as superseded.

## The block

- For non-Claude agents use `AGENTS.md` instead of `CLAUDE.md`, and replace the @STATUS.md
  sentence with "read STATUS.md at the start of every session".
- If the project already has these files, the prompt says to read and update them and
  keeps only the rules they lack.
- For a scheduled prompt sent again at every run, drop the sentence about copying the
  rules from this message: the message comes back each time.

```text
Project memory (every session starts from zero: only what is written in these files
remains).
- CLAUDE.md, what stays true: what the project is and its goal, the rules, how to
  verify, the "done" criteria, what needs my confirmation, and these memory rules. Copy
  them there from this message in the first session: this message will not be there
  next time. Keep it short. If it already exists, update it without overwriting it. It must contain, on
  a line of its own and without quotes or backticks, the text @STATUS.md: that way the
  status is loaded automatically.
- STATUS.md, what changes: date · where we are · done · in progress · next steps (the
  first one doable without me) · decisions with their reason and rejected options with
  why · open questions · known problems. Rewrite it to the current state at every
  milestone and before ending the session, with exact names, numbers and paths. It must
  stay readable in one minute.
- At the start of a session, check that STATUS.md matches the real files. If it
  doesn't, correct it and tell me.
- If the decisions become many, move the old ones to DECISIONS.md with the date. A
  changed decision is a new entry that marks the old one as superseded.
```
