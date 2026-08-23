# Stage 6: Finalize

Loaded at stage 6 only. Open the stage with the positioning line in the user's language, for example `Step 6 of 6 · Finalize`.

Five things happen here, in this order:

1. Run the vagueness gate on the approved flow.
2. Convert the flow into the RACI table.
3. Fill the SOP note.
4. Show the whole note and get the owner's yes.
5. File it (five actions, in order).

**The gate runs before the sign off, not after.** People say OK because they want to stop, so "the owner approved it" is not evidence that a new employee could follow this. The gate is the part that does not want to stop.

---

## 1 · The vagueness gate

Four checks. Run all four against every step of the approved flow before writing anything to disk. A check that fails does not get waved through and does not get fixed by you: it becomes one question back to the user (see the recovery protocol below).

### Check 1: every step is a verb plus something you could see afterwards

If the step finished and nothing anywhere changed, it is not a step, it is a feeling.

- **FAIL**: `Follow up with the customer.`
- **PASS**: `Call them, then write the outcome into the History section of their client note.`

Another pair, same check:

- **FAIL**: `Do the accounts.`
- **PASS**: `Check the notebook against the bank deposits, and tick the notebook line once they match.`

### Check 2: the R of every step is one specific person or one specific role

A role is fine when it resolves to exactly one person on any given day. "The team" resolves to nobody, which is why nobody does it.

- **FAIL**: `R: the team` (also fails: `R: everyone`, `R: whoever is free`, `R: us`)
- **PASS**: `R: Ah Ming (delivery rider)` or `R: whoever is on counter duty that morning`

### Check 3: the process has a start event and a finish test

The start is an event that happens in the world, not a time of day and not an intention. The finish is something you can check and get a yes or no from.

- **FAIL**: `Starts when we get an order, ends when it is done.`
- **PASS**: `Starts when a message with a quantity lands in the shop WhatsApp. Finished when the delivery photo is in the order folder and the payment shows in the bank.`

### Check 4: the only-the-owner question was asked

This check is about the asking, not about the answer. It passes when the question was put to the user and the answer was recorded. **It does not require the section to contain anything.**

- **FAIL**: writing `Step 4, bank approval (authority)` into the section because that step looked owner shaped, when the user was never actually asked.
- **PASS**: `None. Asked: the supervisor holds the bank token and can approve payments too.`

⛔ **Never force at least one step into this section.** Forcing it manufactures a bottleneck that does not exist, and a fake bottleneck is worse than no section at all.

⭐ And say this out loud when the section comes back empty: **a process where no step depends on one particular person is the most valuable finding in the whole session.** That process can be handed over whole, today. Most cannot. Do not let it read like a blank the user forgot to fill.

### Recovery protocol

When a check fails:

- **One question at a time.** Not a list of five failures. Fix one step, then re run the checks, then ask the next.
- ⛔ **Do not pass it through** with a note saying it is a bit vague. The whole point of the gate is that it does not have a "close enough" setting.
- ⛔ **Do not write the better version yourself and ask them to confirm it.** They will confirm anything at this hour. Ask the question that makes them say the specific thing, then use their words.

The question shape that works: ask what they would actually see, or actually touch, at that moment.

> "You said reconcile the accounts. If I stood next to you while you did it, what would I see you holding, and how would you know you were finished?"
> Answer: "I check the notebook against the bank, and I tick it."
> The step becomes: `Check the notebook against the bank deposits, tick the notebook line once they match.`

Keep going until all four checks pass. Say why once, and only once: a vague SOP reads fine to the person who already knows the process, and is useless to the person it was written for.

### One more question, once the gate has passed

`owner:` is a required key on the note and it is the A of every row in the table, but nothing in the six stems ever collects it. Ask it here, plainly, in the user's language:

> "When this process goes wrong, who is the person who has to answer for it?"

One name. Not a department, not two names sharing it. That name goes into `owner:` and becomes the A of every row unless the user already named someone else for a particular step.

---

## 2 · Converting the flow into the RACI table

The swimlane already holds three axes. The table is the same information, read row by row instead of at a glance.

- Every node in the flow becomes one numbered row, **in flow order**. Numbering is the flow, so do not reorder to make the table tidy.
- **R** comes from the lane the node sits in (the lanes are people, that is what they were for).
- **A** is the process owner from the frontmatter, for every row, unless the user named someone else as the one who answers for a particular step.
- **C** is anyone the user said gets asked before that step can proceed. If nobody, write a dash.
- **I** is anyone who gets told after. The arrow's target lane is usually the answer.
- **Done looks like** comes from the system label on the outgoing arrow plus the artifact from check 1. This column is the one that makes the SOP followable, so it is never blank.

Three things do not become rows:

- **The first node is usually the trigger, not step 1.** "Customer enquiry comes in" is something the world does, not something a person does, so it goes on the `Trigger` line and the table starts at the first human action. Check 3 catches this if you miss it here.
- **Branches that are exceptions** go to `## Special cases`, not into the numbered flow. They were kept out of the drawing in stage 4 for the same reason.
- **Findings the user declined in stage 5** go to `## Known unresolved`, one line each, with what the critique said. `critique.md` in the working folder carries every proposal from that pass, each marked `accepted` or `declined`: read the declined ones only. The accepted ones are already standing in the flow, so listing them here would say the opposite of what happened. Declined does not mean deleted, which is the whole reason that section exists.

`## Only the owner can do` is filled from the check 4 answer, one line per step, each tagged with the reason: **authority** (only they are allowed), **skill** (only they know how), or **access** (only they can get in). Those three tags matter because each has a different fix.

---

## 3 · The SOP note

Fill this template. ⛔ Do not add frontmatter keys, do not invent a new type.

```markdown
---
type: sop
lane:
owner:
last_verified:
playbook:
tags: []
---

# <What this process achieves>

## When this runs

**Trigger**: <the event that starts it>
**Finished when**: <the test that says it is done>

| # | Step | R | A | C | I | Done looks like |
|---|---|---|---|---|---|---|
| 1 |  |  |  |  |  |  |
| 2 |  |  |  |  |  |  |

## Only the owner can do

(one line per step, tagged authority / skill / access. Empty is a finding, not a gap.)

## Special cases

(branches that are real but do not belong in the main line)

## Known unresolved

(raised, not settled. Kept on purpose so the next reader sees it too.)

## Attachments

(the swimlane and any blank forms live in the folder next to this note)

<!--
How to fill this in (only what §8 of the structure doctrine does not already say)

Filename is the process name, plain, flat in the SOP folder this note sits in (with a vault that
is the wing's SOP floor; the doctrine's floor map, not this comment, says where that is). The
swimlane HTML lives in `<Process-Name>/` next to it: this note is the address, that folder is its
closet.

lane: multi-value, from the closed list deliver / grow / run / build. A process that serves a
  named customer is deliver; if it would still exist with zero growth, it is run. Leave empty
  only when this vault has no lane model.
owner: the one person who answers for the whole process. This is the A of every row unless a
  row says otherwise, which is why the table does not repeat it.
last_verified: the date someone actually walked the process and confirmed the steps still match
  reality. Not the date this file was edited. A stale date is information; a date bumped by an
  edit is a lie. The day this note is first written IS a real first verification, because the
  owner just walked the whole process out loud in the session that produced it, so put that
  date in rather than leaving the key empty.
playbook: optional. Link it when a step needs a judgment call rather than an instruction.

Every step needs a verb and something visible in the Done column. If a row's Done column is
empty, that row is not a step yet.
Only the owner can do: an empty section means every step has a backup. That is the good outcome,
so write "None" rather than leaving it blank, or the next reader will think it was skipped.
-->
```

---

## 4 · Filing: five actions, in order

1. **Write the note** to `<sop_home>/<Process-Name>.md`, flat, using the template above. `sop_home:` in `_Draft-State.md` carries the destination that stage 0 resolved from the doctrine's floor map (or the folder the owner chose, without a vault); use it as it stands, do not re-derive it here.
2. **Put the final swimlane** in `<sop_home>/<Process-Name>/`. Before copying it, flip its status line to `Final · the canonical SOP is the md next door: <Process-Name>.md`. The status line is the element with `id="flow-status"` in `flow.html`, and it is the only thing you touch: `id="flow-version"` next to it is the version line, which keeps whatever round number stage 4 left it on. That folder holds the final drawing only.
3. **Append one line to `filing-log.md`**, which lives on the doctrine's own floor (the folder detection found the doctrine in): date, what, where, which rule decided it.
4. **Update `_SOP-Menu.md`**: move this process out of `## Happening but not written` and into `## Written`, as `- [[<Process-Name>]] · lane: <value>`. If it was never in the gap section, just add the line. See `sop-menu.md` for the file itself.
5. **Rename the working folder to `<Process-Name>-sop-draft` if it is still carrying the name it was given at stage 0, then ask one question about it**: delete it, or move the whole folder to the archive (the floor §1 of the doctrine marks as the archive, in a vault; without one there is no such folder, so ask the user to name the one they want). Do not decide this for them, and do not leave it sitting in the Inbox unanswered.

Then close by telling them where the note is and what the next person would do with it.

---

## 5 · When there is no vault

Same five actions with three differences:

- **No filing log.** That is the vault's law, not this skill's. Skip action 3 silently, do not explain it.
- **`lane:` stays empty.** The four lanes belong to a model this user has not installed. Do not fill it with something that looks close.
- **The menu is created in place.** On the first finalize, write `_SOP-Menu.md` into the SOP folder the user chose at stage 0, same template and same admission test as the vault version.

Everything else is identical: the note is the canonical copy, the swimlane sits in a folder next to it with its status line flipped, and the working folder gets the same one question.
