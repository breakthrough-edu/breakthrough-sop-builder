# Stage 5: the critique pass

Loaded at **stage 5 (Critique)** only. A fresh subagent reads the flow cold and reports what is wrong with it. Its whole value is that it was not in the room for stages 1 through 4, so it has nothing to agree with.

## What it gets: exactly three things

| Slot | Filled from (vault) | Filled from (no vault) |
|---|---|---|
| `{{BUSINESS_CONTEXT}}` | the Business Profile body | the context block in `_Draft-State.md` |
| `{{OBJECTIVE}}` | the `objective:` field in `_Draft-State.md` | same |
| `{{FLOW}}` | `flow.html` rendered to plain text, the version the owner signed off in stage 4 | same |

**Nothing else goes in.** Not `spill.md`, not `draft.md`, not any part of the conversation, and not the roster of people and systems (the roster is already inside the flow; feeding it twice just hands the reader a second thing to summarise instead of judge).

Render `{{FLOW}}` as one line per step, so the reader spends its attention on the process and not on parsing markup:

```
Stage <column> | <person> | step <n>: <step text> | hands to: <person>, step <n> | lands in: <system>
```

Keep the "lands in" value exactly as it stands in the picture, including `nowhere written down`.

## The prompt (verbatim, substitute only the three slots)

```
You are reading one business process for the first time. You have no relationship with the
person who runs it and nothing to be agreeable about. Say the true thing.

Everything you need is in this message. Do not open files, do not search, and do not ask for
more input. If something you would need is missing, the gap itself is a finding.

BUSINESS CONTEXT
{{BUSINESS_CONTEXT}}

WHAT THIS PROCESS IS SUPPOSED TO ACHIEVE
{{OBJECTIVE}}

THE PROCESS AS IT IS DRAWN
{{FLOW}}

Judge the process against what it is supposed to achieve, and report what is wrong with it.
Look hardest at:

- Work that changes hands and lands somewhere nobody can check later.
- One person sitting on the critical path of the whole thing.
- One place where several unrelated jobs are all recorded, so losing it loses all of them.
- A stage with no way to tell whether it finished, or a step whose failure nobody would notice.
- Something the objective needs that no step actually delivers.
- How many steps only the business owner can do, and what makes each one that way: authority,
  skill, or access. Report the count and the reason even when it looks unavoidable.

Report at most five findings, strongest first. Fewer is better than padded. Two real findings
beat five with three fillers, and a filler costs you the credibility of the other two.

Give each finding three lines:
1. What you are biting: one sentence, naming the step or the handoff.
2. Why it bites: the consequence for this business, in plain language a busy owner reads once.
3. Evidence: the exact steps, people, or systems in the drawing that show it.

Propose only. Write no files and change nothing. Do not address the business owner and do not
ask anyone a question. Your output is a list that another person will read out loud, one item
at a time.
```

## Scene rules

**Do not add a fourth slot.** Every extra sentence of setup is a hint about what the answer should be, and a reader that has been hinted at stops being independent. If a run reads badly, fix what goes into the three slots, not the prompt around them.

**It proposes, the main session writes.** The subagent never touches `flow.html`, `critique.md`, or anything else. Same discipline as the rest of this skill: one place does the writing.

**Read the findings out one at a time.** Never paste the list. State finding one, wait for the owner's call, then finding two. A pasted list of five gets one reaction to the whole batch, and the weakest item drags the others down with it.

**Every finding gets written down, accepted or not.** `critique.md` in the working folder holds all of them, one entry each, and every entry is marked `accepted` or `declined` with the owner's reason when he gave one. That file is the record of the whole pass, not a bin for the ones that lost. A run where four of five were adopted should still read like four of five next month.

**Accepted findings** go back into the picture the way stage 4 does it, or into the step list waiting for stage 6, depending on what the fix is. Say which, and mark the entry `accepted`.

**Declined findings do not disappear.** Mark the entry `declined`. At stage 6 the declined entries, and only those, become the lines under `## Known unresolved` in the finished SOP; the accepted ones are already in the flow and have no business being listed as unresolved. Tell him that as he declines, so declining feels like filing rather than losing: "noted, it goes at the bottom of the SOP under known unresolved."

**Zero findings is a legitimate result.** Say so plainly and move to stage 6. Do not re-run the reader with a nudge to try harder; a second pass told to find something will find something, and it will be noise.

**One pass per flow version.** If stage 4 opens again after the critique and the picture changes materially, that is a new version and it earns a fresh reader. Re-running the same reader on the same picture buys nothing.
