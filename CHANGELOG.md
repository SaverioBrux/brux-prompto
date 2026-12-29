# Changelog

This file is for maintainers. SKILL.md does not name it, so the model does not load it.

## 1.1.0 - 29 December 2026

A shorter skill, current model notes, and a plugin.

Changed:

- SKILL.md went from 496 lines and about 4,900 words to 276 lines and about 2,950 words,
  closer to the size the Agent Skills specification recommends (under 5,000 tokens). The handoff rules, the
  survey of what already exists and the project-memory rules moved to files of their own,
  each next to its block (`handoff.md`, `prior-art.md`, `project-memory.md`).
- New group of lines that make a result checkable: numbered items cited behind every count,
  computed figures worked out and marked, proposals marked, "verified" only for what a
  real result showed. New row for it in the Debug table (fifteen symptoms now).
- If the user's own request plus one or two lines gets the same result, that is the prompt.
- `claude-notes.md` rewritten for Claude Opus 5.6, Sonnet 5.6 and Fable 5.2: a table by
  model, effort levels (medium as the starting point on the 5.6 models), which model
  switches drop the earlier thinking. The old claim that only moving down a tier drops it
  no longer holds.
- New `other-models.md`: what OpenAI's and Google's guides agree on and where they differ.
  No per-tool recipes, on purpose.
- The unattended Process block no longer says both "stop" and "skip" when nobody can answer,
  and the done criteria allow for skipped items.
- New self-review checks: the material covers every comparison asked for; what the user is
  told about the prompt is really in it. Limits, exclusions and design choices the skill
  adds are named to the user, like the numbers it picks. A backup or a tested undo before
  bulk changes to the user's files.
- Handoff: "reason not stated" only where the receiver might reopen the decision; a risk
  nobody discussed is told to the user, outside the brief.
- `toolkits.md` is skipped until the user has filled it in.

Added:

- `.claude-plugin/` (plugin and marketplace manifests) and `evals/`, ten cases for
  `claude plugin eval`: seven that should use the skill, three that should not.
- README: the side-by-side test run again on Claude Opus 5.6, with a third version (plain
  request plus one line) that does as well on checkable counts.

Checks done for this release:

- `claude-notes.md` and `other-models.md` compared on 29 December 2026 with Anthropic's
  guides for Opus 5.6, Sonnet 5.6 and Fable 5.2, its effort and preserved-thinking pages,
  the Claude Code memory and prompt-caching docs, OpenAI's GPT-6.3 and reasoning guides, and
  Google's prompt design strategies.
- `claude plugin validate --profile directory` passes, with one warning: no icon yet.
  `npx skills add <folder> --list` finds the skill.
- Twenty-three answers written by fresh agents that read the skill from disk, in English and
  Italian, across every mode and weight; twenty of them judged by a separate reviewer in
  two passes. All eleven answers with a written criterion passed. The first pass found
  eight defects, the second five inconsistencies, one of them a 1.0.0 rule lost in the cut;
  all were fixed.
- After the last fixes, the monthly report and the restaurant reviews were rerun. The
  review prompt was then run on the test data with known answers: the four complaint counts
  match, each with its review numbers, and the complaint that was only in old reviews was
  flagged before the ranking. The maintainer's model read these two, not the reviewer.
- Triggering, measured by hand on Claude Opus 5.6: the ten requests in `evals/`, one run
  each, sent as they are to fresh agents with the skill installed. It loaded on the seven
  that should use it and stayed out of the three that should not. The installed copy was
  1.0.0, whose description is identical to this one.

Not checked for this release:

- `claude plugin eval` itself: the cases were not run with the tool, so there are no three
  runs per case and no baseline. The agents that measured triggering could also see the
  author's project notes, which mention the skill.
- Installing as a plugin from the marketplace file, and the 1.1.0 zip in the Claude apps.
- Several test requests are close to the examples the skill ships, so they prove less; the
  shared-car rules and the lease-or-buy decision are the ones furthest from them.
- `executors.md` was not re-checked: its date is still November 2026.

## 1.0.0 - 22 November 2026

First public release. It follows seven private versions; the behaviour is that of the
last private one, with these changes for a general audience:

- Everything is in English: templates, labels, examples and trigger phrases. The skill
  writes to the user, and writes the prompt, in the language the user writes in.
- `references/toolkits.md` is now a template the user fills in, with one example section
  and a blank one. The author's personal stack is not included.
- Third-party skills are no longer named as examples of executors; the skill scout and
  the safety review cover them.
- The source of the ambition framework is credited with its link: the axes, most of the
  moves and the idea of an outside judge come from Felix Rieseberg's article. Passages
  that followed it closely were reworded.
- Craft rule on examples aligned with Anthropic's guidance (three to five when
  available); Claude notes updated on self-check lines (Claude Opus 5 exception), on
  example tags and on emphatic wording.
- Skill scout: mentions `npx skills add <owner/repo> --list`; run-without-installing
  shortcuts are not to be used before the safety review.

Checks done for this release:

- Frontmatter validated with skill-creator's `quick_validate.py`; SKILL.md under 500
  lines; description under 1024 characters.
- `npx skills` 1.9.0: `find`, `add`, `add --list` and `use` behave as described in
  `executors.md`; `vercel-labs/skills` still ships `find-skills`.
- `claude-notes.md` compared on 22 November 2026 with Anthropic's "Prompting best
  practices", "Prompting Claude Fable 5.2" and "Prompting Claude Opus 5" pages and with
  the Claude Code memory and prompt-caching docs. One correction: changing effort
  mid-session restarts the cache only on cloud platforms and gateways.
- The ambition files compared with the source article.
- Internal consistency audit across all files: no broken cross-references; the
  contradictions it found were fixed (Handoff recipients, template size with a kit, which
  skills a prompt may name, where the Skill line goes).
- Six fresh-session runs, one per mode and weight, three of them in a language other than English, judged by a
  separate reviewer. Fixes that came out of them: one rule for facts only the user has
  and for numbers the skill picks; an output format for Improve, Debug and Handoff;
  Step 3 starts from what the user already has; stricter Handoff rules (full dates,
  dropped options, unstated reasons); the spec is saved to disk in multi-session work;
  the ambition map template moved to `ambition.md`.
- The changed cases were rerun twice after the fixes (Improve, Debug, Handoff, Medium,
  two Heavy cases, a build with search, Light). The Heavy map is now skipped only when
  the user says so; asking for a prompt is not enough.
- Two more rounds after the punctuation pass (no em or en dashes anywhere), each judged
  by a separate reviewer: no regression from the punctuation. Fixes from them: a one-off
  document someone else approves is Medium, not Heavy; Improve offers ambition in one
  line and never opens the full map unasked; the Handoff first step comes from what was
  already planned; the Medium self-check line stays when the target model is unknown;
  a warning about personal data in anything the user pastes or attaches, in every mode;
  the Debug table moved to `templates.md`, with a new row for "answered the wrong
  question". Improve, Debug, Handoff and Heavy were rerun after these fixes.
- A last round on new cases unlike the shipped examples (photo renaming, restaurant
  reviews, a weekly unattended log check, a bills app with real web searches, a meeting
  agenda debug, a software-choice handoff), judged by a separate reviewer. Fixes: full
  dates in every prompt, and periods relative to the run in recurring ones; the ambition
  map kept to about 250 words; a Handoff fallback for the first step; in recurring
  prompts the prior-art survey runs once; in unattended runs, actions that need approval
  are skipped and listed in the final report.
- Three prompts the skill wrote (a review analysis, a meeting agenda, a handoff brief)
  were filled in and run in fresh sessions that knew nothing of the skill, on test data
  with known answers. All theme counts and review numbers matched, all seven planted
  points of the agenda were found with nothing invented, and the brief was followed
  without reopening decisions. Fixes from it: the self-check lines sit after the output
  and outside any length limit; computed numbers are marked as computed. Also: Debug
  patches only the cause of the symptom; a fixed order for the lines after a Medium
  prompt; Heavy prompts aimed under 700 words; recurring alone no longer makes a task
  Heavy; the map target set to about 300 words, where it lands in practice.
- The review and agenda prompts were then regenerated with the final skill and run on
  harder data (sarcasm, English reviews, a duplicate, an off-topic review, a withdrawn
  offer, a moved deadline, irrelevant mail, a phone number in a signature). First run:
  main counts right and all traps caught, but counts could not be checked and the
  executor invented concessions. Fixes: items are numbered and the numbers cited behind
  each count; positions the user did not give are marked as proposals; a one-off
  calculation the user can check is Medium. Second run: every count checkable, all
  traps caught, no invented positions; one wrong figure in a sentence, now covered.

Not checked for this release:

- Measured triggering of the English description.
- End-to-end runs beyond those above: the other prompts were read and judged, not
  executed. Each executed prompt ran once; the data were synthetic, real data will be
  messier still.
- That `npx skills find` prints install counts and links as described (read in the CLI's
  docs, not run).
