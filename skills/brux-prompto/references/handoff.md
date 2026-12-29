# Handoff brief

Read this in Handoff mode. The receiver sees none of this conversation: the brief is
everything it will know, so the rules are stricter than for a normal prompt.

## Rules

- **Copy, don't paraphrase,** the exact names, numbers, dates, links and file names.
  Write relative days ("Thursday", "today") as full dates.
- **Only the final version** of anything that changed along the way; no history of the
  discussion.
- **Add nothing that wasn't said or decided:** no new ideas, no new questions in the
  brief. If something essential is missing (above all how to tell the work succeeded),
  ask the user before writing it. If only part is missing (the success check stops short
  of the final state, a detail is undecided), write the brief, put the gap under "Open"
  and ask the one question after it.
- **Decisions carry their reason,** and every option dropped along the way is listed with
  why, so the receiver doesn't reopen it. Never reconstruct a reason nobody stated: write
  "reason not stated" only where the receiver might otherwise reopen the decision, and
  leave it out on minor ones.
- **What is already done** is stated, so it isn't redone.
- **The first step is one the receiver can take without the user,** taken from what was
  already planned. If nothing planned qualifies: for an agent with file access, checking
  the facts in the brief; for a chat, preparing what the first planned step needs (a
  checklist, a draft) so the user only has to approve it.
- **As short as it can be while complete,** in one block to copy.

A risk you notice that nobody discussed stays out of the brief: tell the user in one line
after it.

Before delivering, check the brief against the conversation line by line for anything
invented, outdated or missing. Then tell the user in one line where to paste it and what
to attach.

## Template

Delete the parts that are empty. The closing lines are for the receiver: keep them for an
agent that works alone; for a chat where the user reads each reply, drop the second and
third bullets of section 8.

```text
HANDOFF BRIEF: [name of the work]
The reader has not seen the previous conversation: everything needed is here.

1. Objective
[one sentence]
Done when: [the checks I will use to say it worked]

2. Decided
- [final decision]; why: [reason in a few words]
Rejected: [option]; why: [reason]

3. Facts
[exact names, numbers, dates, links and file names the work depends on]

4. Already done
[what has been completed, so it isn't redone]

5. Ask me before
[action]; why: [reason]

6. Open
[only what is truly still undecided]

7. Step list
[ ] [first step, doable without me]
[ ] [step]

8. How to work
- If you have access to files or connected apps, before acting open the ones that may
  matter, even if this brief doesn't name them.
- Follow the list and tick each step. Don't close by announcing the next step: do it.
  Don't offer to continue: continue.
- Stop only for what is under "Ask me before" or for a decision only I can make.
- Don't reopen what is under "Decided". If you find something that contradicts it, tell me.
- Close with a short recap: what you did, what you verified, what comes next.
```
