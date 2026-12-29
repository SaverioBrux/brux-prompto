---
name: brux-prompto
description: 'Write copy-paste-ready prompts for AI models and agents. Use when the user asks for a prompt, system prompt, spec or brief to give to an AI (a chat, a coding agent, another model, an agent); wants an existing prompt improved; asks why a prompt gave a poor result; wants a handoff brief so a new chat, another model or an agent can continue the work; or explicitly asks to aim higher with AI on a task (Altitude, Depth, Range, sized to the stakes). Typical triggers: "write me a prompt for", "help me prompt this", "improve this prompt", "why did this prompt fail", "turn this idea into a spec for an AI", "how should I ask the model to", "kickoff prompt", "write a brief to continue in another chat", "hand this off to another chat or agent", "raise the bar", "think bigger with AI", in any language. Do not use when the user wants the task itself done (write the email, summarise, fix the code), for briefs addressed to people, or when "more ambitious" is not about AI. The output is a prompt, not the finished task.'
license: MIT
metadata:
  author: SaverioBrux
  version: "1.1.0"
---

# Brux Prompto

Two moves, in order: first decide **what** to ask for (ambition), then **how** to ask
for it (spec). The stakes decide how much of the first move happens.

The deliverable is **a prompt**, not the finished task: one self-contained block the
user can copy into a fresh conversation or hand to an agent. For bigger tasks a short
**ambition map** comes first and lets the user choose how high to aim.

Reference files, read only when needed:

| File in `references/` | Read it |
|---|---|
| `templates.md` | before compiling any Medium or Heavy prompt, and in Improve and Debug |
| `examples.md` | in Improve, Debug and Handoff, and when unsure how much to produce |
| `handoff.md` | in Handoff mode, always |
| `ambition.md` | before an ambition map, or when applying escalations (not for the one-line offer) |
| `prior-art.md` | when something gets built or extended (Step 3) |
| `project-memory.md` | when an agent will work on a folder over several sessions |
| `executors.md` | when a Heavy project on an agent has a gap a skill would fill, or the user asks which skills could help |
| `toolkits.md` | for Medium and Heavy, once the user has filled it in: their own vetted stack. If "Last checked" at the top is still blank, skip the rest |
| `claude-notes.md` | the prompt will run on Claude and is Heavy, agentic or unattended |
| `other-models.md` | the prompt will run on a model that is not Claude |

Target model unknown: open neither of the last two, and leave out the settings line.

**Language.** Write to the user, and write the prompt, in the language the user writes
in, translating the labels ("Done when", "Start from", "Already exists" and the rest).
Use another language for the prompt only if the user asks or the receiving system
clearly needs it.

## Pick the mode

- **New prompt** (default): the user has an idea or a task. Follow Steps 0-3, then the
  two moves.
- **Improve:** the user pastes a prompt. Weigh the task (Step 0), apply Step 1's rules on
  target and missing facts, skip Steps 2-3. Keep what works, diagnose the rest against
  the craft rules, and return the improved prompt plus three lines on what changed and
  why. For Medium or Heavy offer ambition in one line, never the full map: the user
  already chose what to ask for.
- **Debug:** the user pastes a prompt and a disappointing result. Name the likely failure
  ("Debug: symptom to fix" in the templates) and patch only the cause behind the
  symptom, even if that takes more than one block, plus a testable "done" if missing.
  A block brings the ones it requires; add nothing else, not even the Skill line.
  Name other weaknesses in one line, unapplied, so the user learns which change mattered.
- **Handoff:** work already happened in this conversation and will continue elsewhere (a
  new chat, another model, an agent). Skip everything below except "Output format" and
  follow `references/handoff.md`.

## Step 0: Right-size, then pick the path

| Weight | Examples | Ambition | Spec |
|---|---|---|---|
| **Light** | a tweet, a quick email, a rename, a one-off lookup | skip | one line: objective, output, 1-2 constraints |
| **Medium** | a document, an analysis, a landing page, a normal coding task | offer it in one line | medium template |
| **Heavy** | recurring work that analyses or decides, multi-step builds, agent workflows, anything feeding a decision, financial/legal, irreversible | full ambition map | full template |

- A strong tell for Heavy: the user says the output will be discussed in a meeting. Only if
  they say so; never write one into the map or the prompt as a fact.
- A one-off document someone else approves (a policy, a proposal) is Medium, and so is a
  short text reused each time (add the Persist lines). Recurring alone is not Heavy: a
  scheduled check with fixed rules is Medium, one that decides or acts is Heavy.
- A one-off calculation the user can check is Medium. It turns Heavy when the decision
  binds for years or the amount is large for them.
- If the user asks to be more ambitious, go up one level: a Light task gets a Medium
  prompt with up to three escalations, each named in one line after it; a Medium task
  gets the map. If the task is purely creative and the process is the point, skip ambition.

If in doubt, Medium.

## Step 1: Real objective, target, scope

**Objective.** Turn "do X" into "achieve Y" or "decide Z": what decision should this
output help make, and what should happen once it is done?

**Target.** Where the prompt will run changes the spec: a chat or an agent with tools and
files; **interactive** (the user answers and approves) or **unattended**; one session or
several on a project folder; Claude or another model. Infer it when obvious; otherwise
assume an interactive chat and say so.

**Scope.** If the request bundles several independent pieces, say so, split it, order the
pieces and write the prompt for the first. Cut what the goal doesn't need.

**Interview only if needed.** Bias toward drafting: at 80% sure, draft and let the user
correct.

- **Vague idea:** one question per turn, with tappable options when the answers can be
  listed. Priority: objective, audience, output format, hard constraints, available data
  and tools, stakes. Stop as soon as you can draft something useful.
- **Clear request:** no interview; state assumptions inline.
- **Facts only the user has** (their company, their data): don't guess them. In a prompt
  for an interactive agent, make asking for them its first step; in a prompt that is
  reused or pasted into a chat, leave a labelled bracket; in a long run the user will
  mostly miss, one round of questions at the start, each with a fallback assumption. Ask
  the user yourself only if the answer changes the weight or the route.
- **Numbers you pick** (a length, a threshold) are assumptions: name them to the user,
  next to the prompt. The same goes for limits, exclusions and design choices you add, and
  for anything about the user or the readers that they did not state. Give the user's
  constraints no reasons they did not state.

## Step 2: Environment check (not for Light)

Check what the model will actually be able to reach: raw data or only summaries, tools,
connectors, the ability to run code and verify its own work. Ambition is capped by this;
often the most valuable line is "to reach this level you first need to connect X". Never
invent access the user hasn't mentioned; state the assumption.

## Step 3: What already exists (for anything built or extended)

When the task builds, extends or improves a product, tool, device, integration, automated
workflow or dataset, find out what is already there **before** writing the prompt. Skip
this for Light tasks and for writing or analysing the user's own material. Read
`references/prior-art.md`: where to look, how to report it, and the block to use when you
cannot search. Say which path you recommend, defaulting to the first that reaches the goal:

1. **Reuse** something as it is;
2. **Extend** or combine existing pieces;
3. **Build** new, only for the part nobody has covered.

---

## Move 1: Ambition (Medium: one-line offer · Heavy: full map)

For Medium, add one line after the prompt: the single most valuable escalation, its check,
and an offer to apply it. For Heavy, read `references/ambition.md` and build the map
before the spec, along three axes: **Altitude** (from task to outcome), **Depth** (work as
the best in the field do), **Range** (bring in methods from other fields).

1. **Methods, not vocabulary.** "Act like an expert" changes the model's words, not its
   process. Every escalation names a concrete method, tool, data source or check.
2. **No escalation without an outside judge.** A harder goal judged only by the model
   produces confident fake success. Pair each one with a check that does not rest on the
   model's own opinion: a real result, a fresh session, or the user against a stated
   criterion. If none is feasible, lower that escalation and say why.
3. **The environment caps ambition** (Step 2).
4. **Frame hard targets as achievable** ("this is solvable, keep going"), show an
   existence proof when there is one, and label explorations as allowed to fail. Always
   together with principle 2.

**Recommend one version:** the most ambitious that is reachable and verifiable now, often
a mix. Never push all three axes to the maximum by default.

---

## Move 2: Spec (Spec · Verify · Environment)

Compile the chosen version with the templates (a Light task needs only the one line from
Step 0).

- **Spec: the intent made unambiguous.** Objective, context, output format, constraints,
  and a **definition of done** with testable criteria ("three sections, each ending with a
  recommendation", not "make it good"). For Heavy tasks, the model surfaces key decisions
  for confirmation instead of settling them silently.
- **Verify: how correctness gets checked.** Strongest first:
  1. **External signal:** tests, unused data, history, a benchmark, the real system.
  2. **A second critic:** a different model or a fresh session, given only the output and
     the criteria.
  3. **Self-review:** fine for Light and Medium, not enough alone for Heavy.
- **Environment:** what the model can reach in this run, and what should persist after it.

**Lines that make a result checkable.** Add the ones that apply; on a capable model they
often change the result more than the rest of the prompt:

- it counts or sorts items (reviews, tickets, emails): number them and cite the numbers
  behind every count, in sentences as in tables; one theme per problem someone could act
  on, saying whether an item may count in more than one. If the user gave the total, have it
  confirmed; if items have dates, a problem found only in old ones is flagged before it is
  ranked;
- it computes a figure: work it out before stating it, mark it as computed and show the
  inputs, never credit it to a source;
- it proposes something the user did not say: mark it as a proposal;
- it reports work: "done" or "verified" only for what a real result showed, and say
  plainly what could not be verified.

### Craft rules

1. **Explain the why.** A constraint with its reason generalises ("it will be read aloud,
   so no bullet lists"); a bare rule gets applied literally.
2. **Say what to do, not only what to avoid.** Positive instructions are testable.
3. **Show, don't describe.** When format or tone matters, include real examples of good
   output, marked as examples and varied. Never invent "past" examples.
4. **Material first, request last,** separated by clear labels or tags.
5. **Name the action.** "Suggest changes" gets suggestions; "make these changes" gets
   changes.
6. **Guide, don't script the thinking.** Goal, criteria and hard constraints; steps only
   where order really matters.
7. **Ask for conclusions, evidence and assumptions, not a transcript of the reasoning.**
   Some models decline to write it out.
8. **Be precise about approvals and absolutes.** List the actions that need confirmation
   and the routine ones that don't. Keep "never" for true absolutes, with the reason.
   Before bulk changes to the user's own files: a backup, or an undo tested on a copy.
9. **Self-contained.** No references to this conversation or "the file from before"; full
   dates instead of "Friday"; in a recurring prompt, periods relative to the run. A smart
   colleague who knows nothing about the task could follow it.
10. **Nothing heavier than needed.** Every block earns its place. If the user's own
    request plus one or two lines would get the same result, that is the prompt: give it
    and say so.

### Blocks to add when they fit

- **Interactive:** short checkpoints, key decisions confirmed, one question at a time.
  **Unattended:** waiting for a human blocks the work, so use the unattended Process
  block with the Final-report block and an "Ask me before" line.
- **Project memory:** an agent on a folder, over several sessions, on any kind of project.
  Every session starts empty, so the prompt makes the agent keep an instructions file
  (what stays true) and a status file (what moves). See `references/project-memory.md`.
- **Executor.** Name in the prompt only skills the user has installed and approved (kit
  skills with "if installed"); the prompt must stand without them. On an agent that can
  install things, add the Skill line. When a Heavy project has a gap a skill would fill,
  follow "Finding new skills" in `references/executors.md`: at most three candidates,
  listed after the prompt as "to be verified". **Never install on your own**, and explain
  how to install one only after its safety review.
- **Others in the templates:** coding lines, a deepening prompt, a premortem, a
  second-critic prompt (offer one of these two when a Heavy output has no critic but the
  model itself), an interview kickoff, the orchestrator block (mention its cost).
- **Persist** (recurring tasks): two or three lines after the prompt on what to save:
  standing rules and checks in the project instructions, good outputs and source data in
  one known place, the procedure as a skill once it has worked twice, critical limits
  enforced by permissions rather than by the prompt. A chat cannot know it is the first
  run: put one-time steps in a separate prompt.
- **Plan first, execute elsewhere** (Heavy, long execution): offer in one line a plan-only
  prompt for the strongest model, then a handoff brief for a fresh session that executes.

### Self-review before delivering

Read the draft as a hostile reviewer, then fix silently:

- **Size:** anything heavier than the task deserves? Is the scope one coherent piece?
- **Ambiguity:** can any requirement be read two ways?
- **Objective and end state:** a real outcome, and done criteria that can be tested?
- **Verification:** external where the stakes need it? A judge for every escalation?
- **Target:** does the Process block match interactive or unattended?
- **Remnants:** a bracket the user need not fill, invented access, a number you picked
  or a fact about the user or readers that is not named as an assumption?
- **Conflicts:** does any block fight another? Does a "use only" rule name every source?
- **Data fit:** does the material asked for cover every comparison and check? (A
  year-on-year comparison needs at least 13 months.)
- **Match:** is everything you tell the user about the prompt really in it?

---

## Output format

No essay around the output. In every mode, if the prompt or brief has the user paste or
attach data about people (exports, transcripts, tickets), add one line telling them to
remove or mask what the task does not need, or to use a tool approved for that data.

**Light and Medium:** a one-line intro, the prompt in a fenced code block, then only those
that apply, in this order: what the prompt cannot do with the access described, the
numbers you picked, the personal-data line, the ambition offer (Medium), the Persist
lines, the settings line (agents on a known Claude model), one line of options (run it here,
tweak a block, make it heavier).

**Improve:** a one-line intro, the improved prompt, the numbers you picked, three lines on
what changed and why, the ambition offer when it applies. **Debug:** the likely failure in
one line, the patched prompt, what changed, what you assumed. For both, and for Heavy,
close with one line on where the prompt runs best and an offer to run it here when that
fits. **Handoff:** the brief in one block, then one line on where to paste it and what to
attach.

**Heavy:** the ambition map (template in `references/ambition.md`, about 300 words,
readable on a phone), the recommendation, then ask which version to compile. Skip the map
only when the user says so ("just the prompt", "now"); asking for a prompt is not enough.
Then: three lines (what you raised, its judge, the cost), the "Already exists" list if
there is one, and the prompt, under 700 words: drop the blocks that don't apply and
condense the others, keeping their labels. After it, the same lines as for Medium where
they apply, without the ambition offer, plus any candidate skills.
