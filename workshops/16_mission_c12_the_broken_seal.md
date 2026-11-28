# 🔏 WORKSHOP C-12 — THE BROKEN SEAL: ETHICAL USE OF DATA

*SG 22 — Ethical Use of Data · Chūnin Edition · companion to Learning Resource
(Privacy and permission · Accuracy and fairness · Responsible sharing)*

**Version C — 35 minutes, one mission, one class period.** (Versions A and B at the end
of this scroll.)

**Name:** ______________________ **Squad:** ____________ **Team:** ____________ **Date:** ____________

**Prerequisite:** `15_mission_c11_the_honest_chart.md` (SG 21 — Data Visualization).
You learned to draw a chart that does not lie. Today you decide **what may be collected
at all** — before anyone draws anything.

**No code today.** No terminal, no files, no `python`. This is a discussion and group
case-analysis mission: paper, pens, and the four seals — privacy, permission, accuracy,
fairness.

**The shinobi truth of this mission:** a program can do anything it is allowed to do.
Capability was never the question. The question is whether it **should** — and that
question has to be asked *before* the first field is written down.

**Grounding:** Republic Act No. 10173, the **Data Privacy Act of 2012**, administered by
the **National Privacy Commission**. Its §11 sets three principles you will apply all
period: **transparency**, **legitimate purpose**, **proportionality**.

---

## THE SQUAD — roles that rotate (no keyboard today)

| Shinobi | Mission role | Duty |
| --- | --- | --- |
| **Operator** | **Holds the scroll and the pen** | owns the shared answer sheet; writes only what the squad has actually agreed on |
| **Navigator** | **Reads the case aloud** | reads each case line and each guide question verbatim; stops the squad when an answer drifts from the question asked |
| **Scout** | **Records the evidence** | captures each member's position **before** the discussion, then the final answer; fills the evidence sheet |

**The rotation law still applies.** There is no keyboard to pass, so what rotates is
**the pen** — at every phase the Operator seat changes hands, and every shinobi writes
at least one answer personally before the mission ends.

- **One sheet per shinobi:** everyone answers each guide question themselves first;
  the squad then agrees one shared version.
- **Shared squad sheet:** the pen passes per phase — Phase 2 Navigator → Phase 3
  Scout → Phase 4 Operator → Phase 5 anyone who has not yet written. The Scout still
  calls every position aloud before it is written down.

## VILLAGE LAWS (carried + one new)

1. **Predict before you run.** A wrong prediction is information, not failure.
2. **One change at a time.** Then run and observe.
3. **90 seconds stuck → raise your hand.** That's the rule, not defeat.
4. **Evidence is your rank.** Write it in the scroll; a number in your head is not evidence.
5. **"You decide. The engine acts."**
6. **NEW — Collect only what the mission needs, and say why.** Every field you keep
   must name its purpose out loud. No purpose, no field.
7. **NEW — Use only the fictional situation.** The SG says it verbatim: *"Do not
   collect real student information."* No real names, no real sections, no real grades
   — not even as an example, not even in jest.

---

## ⏱ THE MISSION AT A GLANCE — 35 minutes

| Min | Phase | Outcome |
| --- | --- | --- |
| 2 | 0 · Briefing | two written positions (P1, P2) |
| 5 | 1 · Can vs Should | one field named, one purpose named, one refusal justified |
| 6 | 2 · Sort the Data | 10 items sorted into personal / not personal; combination trap found |
| 7 | 3 · The Repo Seal | the public-repository rule stated in your own words |
| 10 | 4 · The Case | four guide questions answered, 2–4 sentences each |
| 3 | 5 · Plan + Action | four-component data plan + one recommended action with a reason |
| 2 | 6 · Evidence and Rank | evidence sheet complete; rank sign-off; exit ticket |

---

## PHASE 0 · BRIEFING (2 min)

Four seals. Break any one and the data is compromised even though every number in it
is still correct:

> **Privacy** — who can be identified? · **Permission** — may we collect this at all?
> **Accuracy** — is it true? · **Fairness** — does it treat people fairly?

**PREDICT — write both in the evidence sheet before the discussion starts:**

> **P1.** Name one field a school app **could** store but **should not** — and the
> purpose it would break.
>
> **P2.** A squadmate says: *"The class repository is private, so uploading the class
> list is fine."* Write **agree or disagree**, and one sentence of reasoning. You will
> return to this in Phase 3.

## PHASE 1 · CAN VS SHOULD (5 min)

The two columns on the board:

| The code can do | The mission needs |
| --- | --- |
| `open(..., "w")` a file with every student's name in it | Does the purpose require **names**, or only **counts**? |
| `print()` a grade list to the console | Who is standing behind you when it prints? |
| `git push` a CSV of responses to a public repo | Is this data's **home** a repository? |

**Work the squad through one row out loud:**

1. **Capability** — Python will do it. No error, no warning, no argument.
2. **Purpose** — name the declared purpose in one clause. *(SG: processing must be
   "compatible with a declared and specified purpose.")*
3. **Proportionality** — could you meet that purpose with **fewer** fields, or with a
   **summary** instead of a list? *(SG: "not excessive in relation to a declared and
   specified purpose.")*

**Write in the evidence sheet:** one field you refuse to collect, and the one-clause
purpose that justifies refusing it.

**The SG's own test, verbatim:** the canteen app records how many sandwiches sold each
day — *"It does not need each buyer's full name or student number."* Sales trends are
the purpose. Names are not the means.

## PHASE 2 · SORT THE DATA (6 min)

Sort each item into **PERSONAL** or **NOT PERSONAL** — then hunt for the combination
trap. Work one at a time; the Navigator reads, the Operator writes, the Scout records
the squad's call.

1. A student's full name
2. The number of sandwiches sold on Monday
3. A student number
4. "Section B, wrote: the vending machine broke"
5. The average score of Grade 9
6. A phone number
7. "Scored 98 · Section B · loves the cheese bun"
8. The price list of the canteen
9. A comment naming a teacher
10. Total units sold per item, per day

**Then answer these three, in writing:**

- Which single item above is **not** personal alone but becomes personal when it sits
  next to another one? Show the combination.
- The SG's warning, in your own words: *"Responses without names are not always truly
  anonymous."* Why?
- Of the four items you called NOT PERSONAL, could any of them still be **revealing**
  in a chart? (Hint: the SG says *"A chart showing total sales is generally less
  revealing than a list of individual purchases."*)

## PHASE 3 · THE REPO SEAL (7 min)

This is where this course actually breaks the rule. You are asked to publish code —
so this is where the habit has to live.

**The SG's rule, verbatim:**

> **"Do not upload class lists, grades, or private records to public code repositories."**

**Now return to P2.** Read your own answer aloud, then argue both sides for 90 seconds
— the squad must reach one position. Consider:

- "Private" still means **hosted by a third party**, and it can become public with
  one click by anyone who has access.
- **History keeps it.** Deleting a file from the latest version does not delete the
  commit that added it.
- **Permission is not purpose.** A private repository full of grades still fails
  proportionality — nobody declared a purpose for it.

**The habit that makes this automatic — write it on your sheet:**

> Before `git add`: **what personal data is in this folder?** If the answer is *any*,
> the data goes somewhere else. The **code** goes to the repository. The **data** does
> not.

**Why our fixtures are fictional:** the SG says it directly — *"For a school project,
use invented sample records when practicing programming. Never include another
student's personal details in an example without proper authorization."* Every file
you have used in C-9, C-10 and C-11 was invented for exactly this reason.

## PHASE 4 · THE CASE (10 min)

**Read the case aloud, twice** (Navigator first, then a different shinobi):

> *A group makes an app to record canteen feedback. The app asks students for their
> **names, sections, favorite food, and written comments**. The group wants to post
> the **full responses on a public website**.*

**Non-Graded Activity 22-1.** Work in groups of three. Answer the four guide
questions in **two to four sentences each** — written, not bulleted.

> **G1.** Which information is necessary to summarize food choices?
>
> **G2.** What risks may come from sharing names and comments?
>
> **G3.** How can the group present the results without revealing individual students?
>
> **G4.** What should the group check **before collecting** responses?

**Rules for the answers:**
- Every sentence must be a **claim you could defend** — no "be careful" answers.
- G3 must name a **technique**, not an attitude. ("Use totals" is a technique;
  "be respectful" is not.)
- G4 is asked **before** collection, on purpose. Most privacy failures are decided
  before the first record exists.

**The trap the SG hands you:** a feedback report with only **three responses** from
one small section, no names — and a comment detailed enough to identify its writer.
Say out loud what your squad would do about it.

## PHASE 5 · PLAN + ACTION (3 min)

Now the plan. Four components, one line each:

| # | Component | Your squad's answer |
| --- | --- | --- |
| 1 | **Data needed** — which fields, and why each one | ______ |
| 2 | **Access** — who may see the responses, and who may not | ______ |
| 3 | **Protection** — how it is stored, secured, and deleted | ______ |
| 4 | **Summary** — what may be shared, and at what level of detail | ______ |

**Then the hard part — one recommended action with a reason:**

> *Recommended action:* ________________________________
> *Why it matters:* ________________________________

A specific decision, defended — not "be careful." If two actions seem equally good,
pick one and say why you picked it over the other.

## PHASE 6 · EVIDENCE AND RANK (2 min)

Complete the evidence sheet below, then the exit ticket. Every blank cell that stays
empty is a missing piece of evidence — fill it or write *why not*.

**🎖 Rank earned:** ____________ **Sensei stamp:** ____________

---

## 📜 EVIDENCE SCROLL (record sheet — one per shinobi)

**Predictions**

| # | Question | My position before the discussion | Final squad position | Same? |
| --- | --- | --- | --- | --- |
| P1 | One field a school app could store but should not, and why | ______ | — | — |
| P2 | "The repo is private, so the class list is fine" | ______ | ______ | ☐ |

**Phase 1 · Can vs Should**

| Field I refuse to collect | The one-clause purpose that justifies refusing it |
| --- | --- |
|  |  |

**Phase 2 · Sort the data**

| Item # | Personal / Not personal | Item # | Personal / Not personal |
| --- | --- | --- | --- |
| 1 | ☐ P ☐ NP | 6 | ☐ P ☐ NP |
| 2 | ☐ P ☐ NP | 7 | ☐ P ☐ NP |
| 3 | ☐ P ☐ NP | 8 | ☐ P ☐ NP |
| 4 | ☐ P ☐ NP | 9 | ☐ P ☐ NP |
| 5 | ☐ P ☐ NP | 10 | ☐ P ☐ NP |

| Question | Your answer |
| --- | --- |
| The combination trap — which item becomes personal, and with what? | ______ |
| Why "no names" ≠ anonymous (your words) | ______ |
| Which NOT PERSONAL item could still be revealing in a chart? | ______ |

**Phase 3 · The repo seal**

| Question | Your answer |
| --- | --- |
| Final squad position on P2 (and what changed it) | ______ |
| The pre-`git add` question, in your own words | ______ |

**Phase 4 · Activity 22-1 — four guide questions (2–4 sentences each)**

| G1 — Which information is necessary to summarize food choices? |
| --- |
|  |

| G2 — What risks may come from sharing names and comments? |
| --- |
|  |

| G3 — How can the group present the results without revealing individual students? |
| --- |
|  |

| G4 — What should the group check before collecting responses? |
| --- |
|  |

**Phase 5 · The plan**

| Data needed | Access | Protection | Summary |
| --- | --- | --- | --- |
|  |  |  |  |

| Recommended action | Why it matters |
| --- | --- |
|  |  |

**Phase 6 · Exit ticket**

1. In one sentence: what is the difference between *can* and *should* in a program?
   ______
2. Name the three general data privacy principles of RA 10173. ______
3. Name one thing today's case did **not** settle — a question you would still want
   answered before shipping. ______

---

## 🩹 RESCUE CARDS

**R1 · Nobody speaks.** The squad has opinions but no first voice. Fix: **think
alone for 30 seconds, then pair for 60, then share** — the written P1/P2 positions
exist precisely so every shinobi already holds an answer before the discussion opens.
Cold-call the Scout's recorded position, not a blank face.

**R2 · "It's just a name."** The minimization dismissal. Fix: do not argue principle —
run Phase 2's **combination trap** on the spot. Take that one name, add the section,
add the comment, and ask who in the room it now identifies. The counter-example does
the work; the lecture does not.

**R3 · The squad blames an individual instead of a design.** "Whoever would upload
that is bad" dead-ends the case. Fix: redirect with the SG's frame — the question is
not *who would do it* but *what the app was **built** to collect and share*. Move the
discussion back to fields, purpose and proportionality.

**R4 · A real example leaks into the room.** A student starts describing an actual
classmate's grade, section or comment. This is Law 7. Fix: stop it immediately, name
why (the law, not the student), and restate the case with **invented** details. If a
real record has already been written on a sheet, remove that line and rewrite it as
fiction — then tell your sensei.

**R5 · The case is "solved" in two minutes.** "Don't post the names" is true and
incomplete. Fix: demand the four components of the plan in writing (Phase 5), then
ask the three follow-ups: *who may access it* · *how is it protected* · *when is it
deleted*. Depth here is what turns an opinion into a competency.

**R6 · "A private repo is safe enough."** Fix: work the three counters in Phase 3
out loud — third-party hosting, one-click publicity, history that keeps deleted
files, and the fact that **permission is not purpose**. If the squad still disagrees,
that is a legitimate position to record — but it must be defended against all three,
not against none.

---

## VERSION B — 20 MINUTES (accelerated)

**Prerequisites (teacher-prepared, non-negotiable):** the case printed or posted; P1
and P2 written by every shinobi **before** the period begins; Phase 2's ten-item sort
already completed on each sheet.

**Scope (20 min):** read the case and take both sides on P2 (4) → the four guide
questions, 2–4 sentences each (10) → the four-component plan + one recommended action
(4) → evidence sheet and sign-off (2).

**Honest boundary:** Version B demonstrates **applying** the principles to a supplied
case. It does **not** demonstrate identifying personal data unaided (Phase 2 was done
for you) or deriving the repo rule — those competencies are supplied, not practiced.

## VERSION A — 10 MINUTES (fallback)

**Prerequisites:** same prepared sheets as Version B, **plus** G1 and G2 already
answered on each sheet.

**Scope (10 min):** read the case aloud (2) → G3 and G4 written (4) → the four-component
plan filled with the squad, oral only (3) → sign off (1).

**Honest boundary:** Version A is a **fallback experience**. It completes half a case
and states a plan aloud. It does **not** demonstrate the privacy sort, the repository
rule, or written reasoning. Treat A as "the squad has seen the case," not as evidence
of mastery — never stamp it as the full competency.

---

*Data disclosure: this mission contains **no dataset at all**. The canteen feedback
situation is the study guide's fictional case; no real student information is
collected, discussed or recorded — which is itself the point of the mission.*
