# Notes for prompts that will run on another model

**Checked: 29 December 2026**, against OpenAI's guides for GPT-6.3 and for reasoning models
(developers.openai.com/api/docs) and Google's "Prompt design strategies" for Gemini
(ai.google.dev). This file is short on purpose: per-tool recipes go stale in weeks. For
exact model names, settings or limits, read the vendor's current guide; if you cannot,
say that the detail is unverified and leave it out of the prompt.

## What the vendors agree on

The templates already follow these, so most prompts need no change:

- state the goal, the constraints and the output format, and let the model choose the
  steps;
- define what counts as done and how to verify it;
- separate instructions from material with headings or tags, in one consistent style;
- don't ask for the reasoning to be written out.

## Where they differ

- **GPT (OpenAI):** start lean. Remove broad instructions on style, formatting and
  front-end design, one at a time, and keep only the ones the result depends on. Start
  without examples and add a few if a requirement is missed. For unattended work, say how
  to verify the result, and that a blocker on one part should not stop the rest.
- **Gemini (Google):** direct by default, so ask explicitly for a fuller or more
  conversational answer. Put the rules that matter most at the start or in the system
  instruction; with long material, the material comes first and the request last. A few
  examples help; too many get copied.
- **Small or local models:** no vendor guide was checked for these. As a working
  assumption, keep the prompt short and flat, ask for one thing at a time, show one example
  of the output, and test it on a real case before relying on it.

## Image, video and music generators

They take a description, not a spec with done criteria. Use the vendor's own prompt guide
or a skill made for that tool; this skill helps only with deciding what to ask for.
