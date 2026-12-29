# Notes for prompts that will run on Claude

**Checked: 29 December 2026**, against Anthropic's "Prompting best practices" and the
guides for Claude Opus 5.6, Sonnet 5.6 and Fable 5.2 (platform.claude.com/docs, Prompt
engineering section). Model behaviour changes with every release: if this date is more
than a few months old, or the user names a newer model, check the current docs first.

Use these for agentic or unattended prompts of any weight, and for Heavy ones. Add a line
only where the behaviour it fixes matters for the task: the guides themselves say to run
the existing prompt first and change only what you see going wrong.

## By model

| Model | What to know when writing the prompt |
|---|---|
| **Opus 5.6** | Give it the whole task with clear success criteria. It writes concisely, so for work that must be complete (a legal review, a full record) say that nothing found may be left out. It can go slightly over a word limit. At low or medium effort, a bare number can be miscalculated: ask it to work the calculation out first, in its thinking or with a tool. With search or document tools it may read more than needed. Visual work stays simple unless you ask for more polish. |
| **Sonnet 5.6** | It may ask more questions than you want, or make changes nobody asked for: say when to go on by itself, and ask for the smallest change that fully does the job. Its reports can leave out details: ask for every change made and anything that failed, was assumed or was not tested. It follows formatting rules very closely. For research, ask it to stop once each part has a good source. |
| **Fable 5.2** | It can stop before a long task is done, more often at low or medium effort: use the unattended Process block. It reads "never" as absolute and follows approval rules closely. It cares who owns the code (see below). |
| **Opus 5** | It checks its own work by default: leave the self-check line out, it causes over-verification. |

Lines to copy when they apply:

```text
[strict word limit] Aim for about 70% of the limit: replies come out longer than you estimate.
[research, not coding] Use narrow searches and read only the section you need. Widen only if the first look misses.
[complete record] Keep each point tight, but do not leave points out: the reader will not re-read the sources.
```

## Settings line (outside the prompt)

When the user controls the effort level, suggest one in a single line after the prompt:

- **Opus 5.6 and Sonnet 5.6:** start at **medium**, the default, for agentic work too.
  Raise it only where a gain shows.
- **Fable 5.2:** **medium** for everyday work and interactive coding, **high** (its API
  default) for hard analysis, research and long unattended runs.
- Above high only where a gain has been measured; it costs many more tokens.

The same level does not mean the same amount of thinking on two models: don't carry a
setting over from an older one. On Fable 5.2, "answer directly without deliberating"
doesn't reduce thinking at medium and above; lower the effort instead.

## Choosing the model, and switching

- **Strongest model for the plan, a cheaper one for the execution,** with a handoff brief
  in between. Which models and limits apply depends on the user's plan: ask or check.
- **Prefer a new chat with a brief over switching model mid-chat.** Each model has its own
  cache, so the conversation is recomputed, and the earlier model's thinking is often
  dropped, in either direction: Opus 5.6's thinking is read by no other model, Fable 5.2's
  only by Opus 5.6 among the cheaper ones. (Platform docs, "Preserved thinking".)
- Changing effort mid-session keeps the cache on recent models with an API key or a Claude
  subscription, not on every platform. Picking model and effort at the start avoids the
  question.
- In Claude Code the split can run in one session: main model as orchestrator, a cheaper
  model for subagents. Use the orchestrator block from the templates.

## Project memory on Claude Code and Cowork

From the Claude Code memory docs (code.claude.com/docs/en/memory):

- `CLAUDE.md` is read at the start of every session, from the working directory and the
  directories above it. It is context, not enforcement: critical limits belong in
  permissions or hooks.
- It can import other files with `@path` (for example a line `@STATUS.md`), written bare:
  inside backticks it is not imported. Every import costs context in every session.
- Aim for under 200 lines; longer files are followed less well.
- **Auto memory** (notes Claude writes for itself) stays on the local machine, outside the
  project. It does not replace a status file in the folder, which the user can read,
  version and carry elsewhere.
- Without a `CLAUDE.md`, recent versions read `AGENTS.md`; a `CLAUDE.md` can also import
  `@AGENTS.md` to share one file with other agents.

## Behaviours worth prompting for

- **Approvals:** a broad rule ("ask before sending messages to anyone") can freeze routine
  work. List the specific actions that need approval and the routine ones that don't.
  When approving mid-run, say exactly what is approved rather than "continue".
- **Caution piles up.** Old cautions in memory, notes and instruction files make agents
  over-careful. Suggest deleting the ones whose reason is gone.
- **Silence during long runs:** ask for the plan in a sentence or two before starting, a
  short update at each major step, and a closing recap that stands on its own.
- **Style rules are followed literally.** A hard limit ("max 20 words per sentence") makes
  prose choppy. Describe the reader and the purpose instead.
- **Code ownership (Fable 5.2):** saying the codebase is the model's own to maintain gets
  more consolidation, more changes and more tokens. For minimal changes, leave ownership
  out and state the scope.
- **Subagents:** they can dominate cost. Don't write standing "always delegate"
  instructions; say when it is worth it (independent, parallel work).
- **Self-check lines** ("before you finish, verify against the criteria") catch errors on
  most models. Keep the one line the Medium template has, except for Opus 5.
- **Examples:** three to five, varied, each wrapped in `<example>` tags.

## Things to keep out of the prompt

- **Requests to write out the reasoning:** current models can decline them. Ask for
  conclusions, evidence and assumptions.
- **Shouting** (CRITICAL, MUST, capitals): use plain wording with the reason.
- **Anti-laziness boilerplate** written for older models ("be thorough, use tools whenever
  in doubt"): it causes over-exploration.
- **Token budgets shown to the model:** they can raise spend without improving results.
