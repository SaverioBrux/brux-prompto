# Maintaining brux-prompto

Where to put your hands. SKILL.md does not name this file, so the model does not load it.

| File | What it holds | When you edit it |
| --- | --- | --- |
| SKILL.md | The path: modes, weight, ambition, spec, craft rules, output format | To change how the skill decides or how much it produces. Aim: under 300 lines and 5,000 tokens |
| references/templates.md | The prompt templates, reusable blocks and the Debug table (symptom to fix) | To change the text that ends up in prompts |
| references/handoff.md, prior-art.md, project-memory.md | Rules plus the block that goes in the prompt, one topic each | To change that topic |
| references/ambition.md | The moves on the three axes (Altitude, Depth, Range) and the ambition map template | Rarely |
| references/executors.md | How to name skills and tools; finding new skills and the safety review | When the way to search or review changes. Dated |
| references/toolkits.md | The user's kits by domain (template + one example) | Only to change the format; the content belongs to each user |
| references/claude-notes.md | How current Claude models behave | At every new model. Dated |
| references/other-models.md | What changes on models that are not Claude. Kept short on purpose: no per-tool recipes | When a vendor guide changes. Dated |
| evals/ | Cases for `claude plugin eval`: seven that should use the skill, three that should not | When a behaviour is added or changed |
| .claude-plugin/ | Plugin and marketplace manifests. The `name` never changes after publication | The version, at every release |
| references/examples.md | One example per mode and weight | When the output format changes |
| CHANGELOG.md | The version log | At every version |

## Three rules for changing it without breaking it

1. Every concept is defined in one file; the others refer to it by name. Where things live:
   - weight and how much to produce: SKILL.md, "Step 0" and "Output format";
   - the outside judge: SKILL.md, "Move 1" and "Move 2";
   - when to look at what already exists: SKILL.md, "Step 3"; how: prior-art.md;
   - language: SKILL.md, "Language" (templates only point to it);
   - project memory, handoff: one file each in references/, rules and block together;
   - how kits are used: toolkits.md, "How to use".
2. Before adding a line to SKILL.md, look for one to remove. After every change check:
   lines in SKILL.md (300 at most), characters in the description (1024 at most), the
   version number in the frontmatter and in `.claude-plugin/plugin.json`, a line in the
   changelog.
3. After a change, rerun at least one case per weight: a tweet (light), follow-up emails
   after a demo (medium), a multi-session research project on a coding agent (heavy).
   Run one of them in a language other than English. With Claude Code signed in, also run
   `claude plugin eval .` (it uses your plan) and `claude plugin validate .`.

## Labels are an interface

The English labels in the templates ("Done when", "Verification", "Ask me before",
"Start from", "Already exists", "Decided", "to be verified") are referred to by name in
SKILL.md and across the reference files. Rename one everywhere or nowhere.

## Dated files

`claude-notes.md`, `other-models.md` and `executors.md` carry a "Checked" date. When you re-check them,
update the date and say in the changelog what was compared with what, and what was not.
