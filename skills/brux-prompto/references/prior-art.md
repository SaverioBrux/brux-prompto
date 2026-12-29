# What already exists

Read this for Step 3, when the task builds, extends or improves something. A prompt that
builds from zero what already exists wastes the whole run. When comparing what exists is
itself the task, leave it to the prompt: at most give it a starting list marked "to be
verified". For a vague build idea, scan first, then ask the one question that remains.

## Where to look

First what the user already has: the project folder and neighbouring projects, when you
can see them, then `toolkits.md`, where everything listed is already chosen. If a project
of the user's covers the request, the prompt continues that project from its files.

Then, **if you can search now, do it** for what is left (a few targeted searches, not a
research project):

- official material: SDK, API, documentation, the vendor's roadmap and changelog;
- open source: libraries, community SDKs, reverse-engineered protocols, demo apps, forks,
  noting licence and how recently each was updated;
- the community: Reddit, Discord, forums, where people say what works and what breaks;
- finished products and apps that already do the job, including paid ones;
- for anything technical or scientific, papers and write-ups of earlier attempts.

## How to report it

- **Heavy:** a short "Already exists" list, three to six items, each with what it is, its
  state and a link when you have one, inside the ambition map when there is one.
- **Medium:** no list; a "Start from:" line in the prompt.

Say which path you recommend (reuse, extend, build) and why, if it is not the first. The
prompt names the specific pieces to start from. What exists is also the baseline for the
ambition move: the ambitious version starts where the existing solutions stop, and a
working project is the best existence proof to show the model.

## When you cannot search

Don't guess what exists. Put this block as the first phase of the prompt. When the scan was
done, replace it with the concrete list: "Start from: [project, link] for [part]; build
from scratch only [part]".

```text
Before building anything, look at what already exists:
- official material: SDK, API, documentation, announced changes;
- open-source projects (GitHub and similar): libraries, community SDKs, demo apps; for
  each, note the licence and the date of the last update;
- the community (Reddit, Discord, forums): what works, what breaks, what is missing;
- products and apps that already do this job, including paid ones.

Report a short list with links: what each one does, what state it is in, where it stops.
Then propose three routes (reuse, extend or combine, build from scratch only the
uncovered part) with the one you recommend and why. Wait for my choice before building.
```

For unattended runs, replace the last sentence with: "Choose the route that reaches the
objective with the least new work, write in one line why, and go on." For a recurring
prompt, add: "Do this survey only at the first run and save it in the project files; later
runs read it."
