# 🧮 WORKSHOP C-9 — THE SHINOBI'S TALLY SCROLL: BASIC DATA ANALYSIS

*SG 19 — Basic Data Analysis · Chūnin Edition · companion to Learning Resource 1
(Fundamentals of Data Analysis) and Activity 1*

**Version C — 35 minutes, one mission, one class period.** (Versions A and B at the end
of this scroll.)

**Name:** ______________________ **Squad:** ____________ **Team:** ____________ **Date:** ____________

**Prerequisite:** `12_mission_c8_the_shinobi_data_ledger.md` (SG 18 — Data Handling).
You cleaned a ledger. Today you question one.

The village mission office has handed your squad a tally of completed missions: squad,
rank, type, ryo paid, minutes spent, and whether the mission succeeded. Their request:
*"Tell us which ranks are worth taking, and be honest about what your numbers can and
cannot prove."*

**The shinobi truth of this mission:** a number is not a decision. You will filter,
summarize, and group — then say out loud what the data does **not** cover.

No engine today, no repos, no game — one folder, one JSON scroll, one script, one
evidence sheet.

**Shell law:** every command is **Git Bash** — your prompt must show `MINGW64 … $`.

---

## THE SQUAD — roles that rotate with the keyboard

| Shinobi | Mission role | Duty |
| --- | --- | --- |
| **Operator** | **Only hands on the keyboard** | types exactly what the scroll says, one change at a time, then runs it |
| **Navigator** | **Reads the scroll aloud** | reads each step and each expected result verbatim; stops the squad at any step that drifts |
| **Scout** | **Predicts and records** | writes the prediction **before** every run, calls out expected-vs-actual, fills the evidence sheet |

**The rotation law — read this twice.** The roles are *seats, not cells*: the keyboard
rotates **at every phase**, and every shinobi personally types at least one phase's
commands before the mission ends.

- **One computer per shinobi:** everyone runs the whole analysis on their own machine.
  Roles decide who reads each expected result aloud and whose screen the squad
  double-checks first.
- **Shared squad computer:** the keyboard passes per phase — Phase 2 Operator →
  Phase 3 Navigator → Phase 4 Scout → Phase 5 anyone who has not yet typed. The Scout
  still calls every prediction and every check aloud.

## VILLAGE LAWS (carried + one new)

1. **Predict before you run.** A wrong prediction is information, not failure.
2. **One change at a time.** Then run and observe.
3. **90 seconds stuck → raise your hand.** That's the rule, not defeat.
4. **Evidence is your rank.** Write it in the scroll; a number in your head is not evidence.
5. **"You decide. The engine acts."**
6. **NEW — A number without its N is a rumor.** Never report a mean, a median, or a
   total without saying **how many records** it was computed from.

---

## ⏱ THE MISSION AT A GLANCE — 35 minutes

| Min | Phase | Outcome |
| --- | --- | --- |
| 2 | 0 · Briefing | two predictions written down |
| 4 | 1 · Prepare the Lab | `tally_lab/` open in VS Code; JSON present; Git Bash proven |
| 5 | 2 · Load and Count | `tally_analyzer.py` loads the file; record count printed |
| 6 | 3 · Filter | three subsets built; counts printed and compared to predictions |
| 8 | 4 · Summarize | count, sum, mean, median, min, max — mean and median both reported |
| 7 | 5 · Group and Aggregate | buckets by rank, then by squad; per-bucket summary |
| 3 | 6 · Evidence and Rank | evidence sheet complete; rank sign-off; exit ticket |

---

## PHASE 0 · BRIEFING (2 min)

Same muscles as C-8, new question. You already **read** a JSON file, **cleaned** it, and
**decided** from it. Now you will **measure** it.

**PREDICT — write both in the evidence sheet before touching a keyboard:**

> **P1.** The tally holds missions from several squads and several ranks. If you split the
> records by `squad`, how many **buckets** do you expect? (Write a number.)
>
> **P2.** When you print the **mean** and the **median** of all rewards, which will be
> the larger — and roughly how much larger? (Write your guess; you will check it in
> Phase 4.)

## PHASE 1 · PREPARE THE LAB (4 min)

1. Open Git Bash (**Start menu → Git Bash**; the prompt must show `MINGW64 … $`).
2. Make the lab and step into it:

```bash
mkdir tally_lab
cd tally_lab
```

3. Your sensei distributes **`13_mission_c9_mission_tally.json`** (LMS download or
   shared folder). Put it **inside `tally_lab/`** and prove it landed:

```bash
ls -1
```

**Expected result:** `13_mission_c9_mission_tally.json` is listed, and nothing else.

**Law check — the raw tally is READ-ONLY.** You will never open it in `"w"` mode. Your
script reads it; your script writes **nothing** back to it. If a squadmate's experiment
changed the file, restore it from the LMS pristine copy — the count must come back the
same, every single time.

4. Prove the tools:

```bash
python --version
```

**Expected result:** a version number (`Python 3.x.y`). `'python' is not recognized`
→ raise your hand (this is a machine problem, not a command problem).

## PHASE 2 · LOAD AND COUNT (5 min)

Create **`tally_analyzer.py`** in `tally_lab/` and type this — the typing is where the
reading happens:

```python
import json

# --- Phase 2: get the records INTO Python -------------------
with open("13_mission_c9_mission_tally.json", "r") as f:
    data = json.load(f)

missions = data["tally"]          # the list of record dicts
print("records loaded:", len(missions))
print("first record:  ", missions[0])
print("fields:        ", list(missions[0].keys()))
```

Run it:

```bash
python tally_analyzer.py
```

**Expected result:** `records loaded:` prints the record count, one full record prints,
and the field list includes `mission_id`, `squad`, `rank`, `mission_type`,
`ryo_reward`, `minutes`, `success`.

**Write the count in the evidence sheet, then compare it to P1's sibling prediction:**
the bucket count in P1 is about to be checked against a **file** count, not a guess.

## PHASE 3 · FILTER (6 min)

A filter keeps only the records that match a condition. The SG names two spellings —
**conditional statements inside loops** or **list comprehensions**. Build all three
subsets, one change at a time:

```python
# --- Phase 3: subsets ------------------------------------------
cleared = [m for m in missions if m["success"] is True]
failed  = [m for m in missions if m["success"] is False]
rank_b  = [m for m in missions if m["rank"] == "B"]

print("cleared:", len(cleared))
print("failed: ", len(failed))
print("rank B: ", len(rank_b))
```

**Before you run:** the Scout writes the three expected counts in the evidence sheet.
**After you run:** compare. Note any mismatch in the evidence sheet — that is the
law working, not the squad failing.

**Now write the same filter the other way** (the loop form) and prove it agrees:

```python
cleared_loop = []
for m in missions:
    if m["success"]:
        cleared_loop.append(m)

print("same subset?", len(cleared_loop) == len(cleared))
```

**Expected result:** `same subset? True`. Two spellings, one answer — the SG teaches
both on purpose.

**Two habits to say out loud:**
- A filter returns a **new list**; `missions` itself is untouched.
- An empty result is a **legitimate answer**. If a filter returns `[]`, you print
  `0 records matched` — you do not crash. (Phase 4 makes this concrete.)

## PHASE 4 · SUMMARIZE (8 min)

Six numbers describe a whole set: **count, sum, mean, median, min, max.** Add them:

```python
import statistics

# --- Phase 4: descriptive summary statistics ------------------
rewards = [m["ryo_reward"] for m in missions]

count_val  = len(rewards)
total_val  = sum(rewards)
mean_val   = total_val / count_val if count_val > 0 else 0   # the SG's own guard
median_val = statistics.median(rewards)
min_val    = min(rewards) if rewards else 0
max_val    = max(rewards) if rewards else 0

print("count:  ", count_val)
print("sum:    ", total_val)
print("mean:   ", round(mean_val, 2))
print("median: ", median_val)
print("min/max:", min_val, "/", max_val)
```

**P2 check:** write the printed mean and median side by side in the evidence sheet.
Which one did you predict, and how wrong were you? (Being wrong here is the point —
you just learned what an outlier does.)

**Now compute the median by hand once**, so the rule is yours and not the library's:

```python
ordered = sorted(rewards)            # sort FIRST
n = len(ordered)
print("n =", n, "->", "ODD (one middle)" if n % 2 else "EVEN (average two middles)")
if n % 2:
    print("manual median:", ordered[n // 2])
else:
    print("manual median:", (ordered[n // 2 - 1] + ordered[n // 2]) / 2)
```

**Expected result:** the manual median **equals** `statistics.median(rewards)`. If it
does not, you skipped the sort — **Rescue Card R3**.

**Say this to your squad before moving on:** `mean` answers *"what would each record
get if the total were shared evenly?"* — `median` answers *"what is typical?"* They
disagree whenever one value is far from the rest, and **both numbers are true.**

## PHASE 5 · GROUP AND AGGREGATE (7 min)

Grouping buckets the records by a category; aggregation computes a summary **per
bucket**. Follow the SG's six steps exactly:

```python
# --- Phase 5: group, then aggregate each bucket ---------------
by_rank = {}                          # 1. start empty
for m in missions:                    # 2. walk every record
    key = m["rank"]                   # 3. the category key
    val = m["ryo_reward"]             #    the number
    if key not in by_rank:            # 4. first time? make the bucket
        by_rank[key] = []
    by_rank[key].append(val)          # 5. drop the value in

print("buckets:", len(by_rank))       # <-- how many? write it before you run
for key in sorted(by_rank):           # 6. aggregate each bucket
    vals = by_rank[key]
    bucket_mean = sum(vals) / len(vals) if vals else 0
    print(f"{key}: n={len(vals)}  sum={sum(vals)}  mean={round(bucket_mean, 2)}")
```

**Expected result:** one line prints per rank with its own `n`, `sum`, and `mean` —
and `buckets:` tells you how many ranks the file actually uses.

**Second grouping — by squad (this is P1):**

```python
by_squad = {}
for m in missions:
    by_squad.setdefault(m["squad"], []).append(m["ryo_reward"])

print("buckets:", len(by_squad))      # <-- P1, checked against the file
for squad in sorted(by_squad):
    vals = by_squad[squad]
    print(f"{squad}: n={len(vals)}  sum={sum(vals)}")
```

**Expected result:** `buckets:` **equals your P1 prediction**, with one line per squad.

**Write in the evidence sheet:**
1. Which **rank** has the highest sum? Which has the highest **mean per mission**? Do
   they disagree?
2. One bucket holds a **single** record. What does its mean tell you — and what does it
   **not** tell you? (Law 6 applies: say the `n`.)

## PHASE 6 · EVIDENCE AND RANK (3 min)

Complete the evidence sheet below, then the exit ticket. Every blank cell that stays
empty is a missing piece of evidence — fill it or write *why not*.

**🎖 Rank earned:** ____________ **Sensei stamp:** ____________

---

## 📜 EVIDENCE SCROLL (record sheet — one per shinobi)

**Predictions**

| # | Question | My prediction before running | Actual | Match? |
| --- | --- | --- | --- | --- |
| P1 | Buckets if grouped by `squad` | ______ | ______ | ☐ |
| P2 | Which is larger, mean or median — and by how much? | ______ | ______ | ☐ |

**Phase 2 · Load**

| Check | Value |
| --- | --- |
| Records loaded | ______ |
| Fields present | ______ |

**Phase 3 · Filter**

| Subset | Count | Prediction | Match? |
| --- | --- | --- | --- |
| `success is True` | ______ | ______ | ☐ |
| `success is False` | ______ | ______ | ☐ |
| `rank == "B"` | ______ | ______ | ☐ |
| Loop form == comprehension form? | ☐ True ☐ False | — | |

**Phase 4 · Summarize (ALL records)**

| count | sum | mean | median | min | max |
| --- | --- | --- | --- | --- | --- |
| ______ | ______ | ______ | ______ | ______ | ______ |

| Check | Value |
| --- | --- |
| Manual median == `statistics.median`? | ☐ True ☐ False |
| n is odd or even? | ☐ odd ☐ even |
| Which reward is the outlier, and how do you know? | ______ |

**Phase 5 · Group**

| Bucket key | n | sum | mean |
| --- | --- | --- | --- |
| ______ | ______ | ______ | ______ |
| ______ | ______ | ______ | ______ |
| ______ | ______ | ______ | ______ |

| Question | Your answer |
| --- | --- |
| Highest **sum** by rank | ______ |
| Highest **mean per mission** by rank | ______ |
| Do they disagree? Why might they? | ______ |
| The single-record bucket: what does its mean prove? | ______ |

**Phase 6 · Exit ticket**

1. In one sentence: what is the difference between the **mean** and the **median**?
   ______
2. You filtered a subset and got `[]`. What do you print, and why is that not a crash?
   ______
3. Name one question this tally **cannot** answer, even with perfect code.
   ______

---

## 🩹 RESCUE CARDS

**R1 · `FileNotFoundError: ... 13_mission_c9_mission_tally.json`.** The script cannot
see the file. Check in order: (1) are you in `tally_lab/`? — `pwd` must end in
`tally_lab`; (2) `ls -1` — is the JSON listed *here*? (3) is the filename typed
**exactly**, including `13_mission_c9_`? Most "it doesn't work" reports in this phase
are a wrong working directory, not a broken file. Run from the folder that holds the
JSON, or pass the full path.

**R2 · `ZeroDivisionError: division by zero`.** Your filter returned `[]` and you
divided by its length. **This is data, not a defect** — it means zero records matched.
Fix: `mean = total / count if count > 0 else 0`, then print `0 records matched` so the
absence is visible. Never delete the guard to make the error disappear.

**R3 · The median "doesn't match."** Symptom: your hand-computed median disagrees with
`statistics.median`. Cause: you took a middle **position** from a list you never
sorted. Fix: `ordered = sorted(values)` **first**, then index. A median from an
unsorted list is middle by position, not middle by value — plausible, confident, wrong.

**R4 · `KeyError: 'rank'` (or whichever field you asked for).** Either a record is
missing that field, or the key is spelled differently in the file. Fix: print
`list(missions[0].keys())` and compare character-for-character with what you typed.
Then decide: `.get("rank", "unknown")` degrades honestly and keeps the loop alive —
but it also **hides** a malformed record, so say in your evidence sheet if you used it.

**R5 · `json.JSONDecodeError: Expecting value ...`.** The scroll file was edited, cut
short, or gained a trailing comma. JSON is stricter than Python — single quotes,
comments, and trailing commas are all invalid. Fix: **restore the pristine copy from
the LMS** rather than repairing it by hand; the count in Phase 2 must return to the
same number.

---

## VERSION B — 20 MINUTES (accelerated)

**Prerequisites (teacher-prepared, non-negotiable):** `tally_lab/` already exists with
the JSON inside; the template `tally_analyzer.py` posted on the LMS **with Phase 2
(load + count) and Phase 3's three filters pre-filled**.

**Scope (20 min):** run and read the counts, reconcile against the two predictions (4)
→ compute the six statistics, mean and median both reported, P2 checked (7) → group by
rank, one per-bucket summary line, one disagreement sentence (6) → evidence sheet and
sign-off (3).

**Honest boundary:** Version B demonstrates **running and interpreting** an analysis
someone else scaffolded. It does **not** demonstrate writing filters from scratch —
the filter competency is shown as verification, not authorship.

## VERSION A — 10 MINUTES (fallback)

**Prerequisites:** same prepared machines as Version B, **plus** the script pre-filled
through Phase 4 with the **mean line left blank** and the Phase 5 grouping block
entirely absent.

**Scope (10 min):** run and confirm the record count (3) → fill the mean line, compare
it to the printed median (3) → one grouping run, one evidence-sheet line, sign-off (4).

**Honest boundary:** Version A is a **fallback experience**. It runs supplied analysis
and reads two numbers. It does **not** demonstrate filtering, grouping, or writing
statistics code. Treat A as "the squad has seen the workflow," not as evidence of
mastery — never stamp it as the full competency.

---

*Data disclosure: `13_mission_c9_mission_tally.json` is teaching data — fictional
Hidden Leaf mission records with numbers chosen to make one reward sit far above the
rest. The squads, the ryo, and the missions are invented; the analysis is real.*
