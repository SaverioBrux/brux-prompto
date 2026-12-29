# brux-prompto

**Most prompts fail before the first word is written: they ask for the wrong size of thing.**

brux-prompto is an agent skill that writes prompts for AI models and agents. You describe
a task in your own words; it hands back one self-contained prompt you can paste into a
fresh chat or give to an agent. Before it writes, it decides how much the task deserves.

```bash
npx skills add SaverioBrux/brux-prompto
```

Using the Claude apps instead? Download the zip from the
[latest release](https://github.com/SaverioBrux/brux-prompto/releases/latest) and upload
it in the skill settings ([details](#install)).

## Why I built this

I kept making the same five mistakes, and no prompt guide fixed them, because none of
them is about wording.

1. **Wrong size.** A three-paragraph prompt for a tweet. A one-liner for a monthly report
   that ends up in a meeting.
2. **Asking too small.** I asked the model to fill in the report, when I could have asked
   it to tell me what changed and what to decide.
3. **Letting the model grade itself.** "Looks good to me" from the same model that wrote
   it is not a check.
4. **Building what already exists.** A whole run spent on something a library already did.
5. **Starting from zero every session.** A new chat that redid, or contradicted, last
   week's work.

So the skill does not start by writing. It starts by weighing.

## How it works

Two moves, in this order.

**1. What to ask for.** The task gets a weight, and the weight decides everything after it.

| Weight | Example | What you get |
| --- | --- | --- |
| Light | a tweet, a quick email | one line. Nothing else |
| Medium | a document, an analysis, a normal coding task | a short prompt, plus one offer to raise the bar |
| Heavy | recurring work that analyses or decides, agent runs, anything that feeds a decision | a map of more ambitious versions to choose from, then the full prompt |

**2. How to ask for it.** Objective, context, a definition of done you can test, and a
check that does not rest on the model's own opinion: a real result, a fresh session, or
you against a stated criterion.

No ambitious version is offered without that outside check. If there is no way to verify
it, the skill lowers the ambition and tells you why.

## What you can say to it

| You say | You get |
| --- | --- |
| "Write me a prompt for…" | A prompt sized to the task |
| "Improve this prompt" | The improved prompt and three lines on what changed and why |
| "Why did this prompt give a bad result?" | The failure named, and a patched prompt |
| "Write a brief so another chat can continue" | A handoff brief built only from what was decided |
| "Raise the bar on this" | An ambition map along three axes (Altitude, Depth, Range), or a stronger prompt for a small task |

It answers in the language you write in.

It hands back a prompt; it does not do the task. Ask it to write the email and it stays
out of the way: that is a job for the model, not for this skill.

## A small example

> **You:** Write me a prompt for a tweet announcing that our small bakery now delivers on
> Sundays.

A single line comes back (wrapped here to fit), adapted from a test run:

```text
Write a tweet announcing that [bakery name], a small bakery, now delivers on Sundays.
Output: one tweet, under 280 characters, warm and plain, like a neighbour sharing good
news. Constraints: say how to order ([phone, link or app]); use only the facts given
here, with no invented prices, hours or delivery areas.
```

The brackets are the two facts only you know. No framework, no ceremony.

> **You:** Every month I prepare the sales report for management. Help me do it better
> with AI.

Here it stops and shows you a map first. One rung up: explain what changed and why.
Two rungs up: prepare the decisions. Three: an at-risk-customer alert, tested on past
data and run beside the report for a month. You pick the version; it writes that prompt.

## Does it actually help?

Partly, and it is worth saying where. In November 2026 one model got the same messy data
twice: once with a plain request ("here are 40 reviews, tell me what to improve"; "prepare
the agenda, here are the emails"), once with the prompt brux-prompto wrote for it. The data
had planted traps and known answers, and a separate reviewer scored both by hand.

| Measure (November 2026) | Plain request | brux-prompto prompt |
| --- | --- | --- |
| Reviews: complaint counts matching the truth | 4/4 | 3/4 |
| Reviews: counts you can check (review numbers cited) | 0/4 | 4/4 |
| Reviews: traps handled | 6/7 | 7/7 |
| Reviews: quotes copied word for word | 20/23 | 16/16 |
| Agenda: critical points found, traps handled | 7/7, 5/5 | 7/7, 5/5 |
| Agenda: points that cite the email they come from | 0/4 | 4/4 |

In December 2026, on Claude Opus 5.6, the reviews were run again, twice per version, with a
third version added: the plain request plus one line, "number the reviews and cite the
numbers behind every count". The third column is the same prompt as in November, written by
version 1.0.0.

| Measure (December 2026, both runs) | Plain request | Plain plus one line | brux-prompto prompt |
| --- | --- | --- | --- |
| Complaint counts matching the truth | 4/4 | 4/4 | 4/4 |
| Counts you can check | 0/4 | 4/4 | 4/4 |
| Length of the answer, in words | 618, 692 | 1,516, 1,331 | 1,069, 1,087 |

The honest reading: a good model finds the same facts either way. What changes is whether
you can check them, and one well-chosen line can be enough for that. Knowing which line is
the useful part, so since version 1.1 the skill says so when your own request plus a line or
two would do. These are small tests on synthetic data, not a benchmark; the December runs
were scored by the model that maintains the skill, not by a separate reviewer.

A prompt written by version 1.1.0 was run once on the same reviews: same counts, all with
their review numbers, and the one complaint found only in old reviews was flagged as
possibly solved instead of being ranked.

## What it does along the way

- **Looks before it builds.** For anything that gets built, it checks what already
  exists and recommends reuse, extend or build, in that order.
- **Names the right executor.** It points the prompt at the skills and tools you already
  have, without absorbing them.
- **Scouts new skills carefully.** For projects it shortlists at most three, and each one
  you pick goes through a safety review before you are told how to install it. It never
  installs anything itself.
- **Gives agents a memory.** For work that spans sessions, the prompt makes the agent
  keep an instructions file and a status file on disk, and check them against reality at
  the start of every session.
- **Debugs prompts by symptom.** Fifteen common failures, each with its likely cause
  and its patch.

## How it got here

Version 1.0.0 was the eighth version I had written. The first seven were
private and built around my own tools. For the public one I took my personal stack out
and left a template in its place, moved everything to English, and wrote down what was
checked and what was not, in the [changelog](CHANGELOG.md). Before release it was run in
fresh sessions on one case per mode and judged by a separate reviewer, and three of the
prompts it wrote were run on test data with known answers. What that found is in the
changelog too.

## Install

On a coding agent, with the [skills CLI](https://skills.sh):

```bash
npx skills add SaverioBrux/brux-prompto
```

On Claude Code, as a plugin:

```text
/plugin install brux-prompto --marketplace SaverioBrux/brux-prompto
```

Pick one of the two: with both installed you get the skill twice.

In the Claude apps: download `brux-prompto-skill.zip` from the
[latest release](https://github.com/SaverioBrux/brux-prompto/releases/latest) and upload
it in the skill settings.

It works with any agent that supports the Agent Skills format. The prompts it writes are
for any model: `claude-notes.md` is read only when the prompt will run on Claude,
`other-models.md` when it will run elsewhere.

## Make it yours

`skills/brux-prompto/references/toolkits.md` is a template. Fill it with the libraries,
skills, quality criteria and checks you have already chosen for the domains you work in,
and the skill starts from your stack instead of searching every time. It ships with one
example section and a blank one to copy. The skill works without it.

## Layout

```
skills/brux-prompto/
  SKILL.md                  the path: mode, weight, ambition, spec, output format
  references/
    templates.md            prompt templates, reusable blocks, the Debug table
    handoff.md              rules and template for handoff briefs
    prior-art.md            what already exists: where to look, how to report it
    project-memory.md       memory on disk for agents that work over several sessions
    ambition.md             the moves for Altitude, Depth and Range; the map template
    executors.md            naming skills and tools; finding and reviewing new skills
    toolkits.md             your own stack by domain (template)
    claude-notes.md         behaviour notes for current Claude models (dated)
    other-models.md         the little that changes on other models (dated)
    examples.md             one worked example per mode and weight
evals/                      test cases for `claude plugin eval`
.claude-plugin/             plugin and marketplace manifests
MAINTAINING.md              how to change the skill without breaking it
CHANGELOG.md
```

## Credits

The ambition half of this skill stands on Felix Rieseberg's
[How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
(October 2026): the axes Altitude, Depth and Range, most of the moves on each, and the
idea of an outside judge come from there. Read it; it is better than any summary. What
this skill adds is the part around it: sizing the ambition to the stakes, requiring a
judge for every escalation, and turning the result into a prompt you can paste.
The notes on Claude models follow Anthropic's public prompting documentation.

## Licence

MIT. Created and maintained by Saverio ([@SaverioBrux](https://github.com/SaverioBrux)).
