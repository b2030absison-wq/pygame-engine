# 📊 WORKSHOP C-11 — THE HONEST CHART: DATA VISUALIZATION

*SG 21 — Data Visualization using Libraries · Chūnin Edition · companion to Learning
Resource (Understanding Data Visualization, Preparing Data and Creating Charts,
Reading the Chart and Performing Analysis)*

**Version C — 35 minutes, one mission, one class period.** (Versions A and B at the end
of this scroll.)

**Name:** ______________________ **Squad:** ____________ **Team:** ____________ **Date:** ____________

**Prerequisite:** `14_mission_c10_four_scrolls_one_truth.md` (SG 20 — Handling Data
Sources). You proved the canteen numbers four ways. Now you **show** them — and a
picture can mislead while every number in it stays true.

**Data source:** `14_mission_c10_canteen.csv` — the same file from C-10. Nothing new to
distribute.

**One install today:** Matplotlib is the single third-party tool of this unit:

```bash
python -m pip install matplotlib
```

**The shinobi truth of this mission:** a chart is an **argument**. Title, labels,
zero-baseline and the choice of measure are all part of the argument — and you are
responsible for every one of them.

No engine today, no repos, no game — one folder, one CSV, one PNG, one honest sentence.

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

- **One computer per shinobi:** everyone builds their own chart on their own machine.
  Roles decide who reads each expected result aloud and whose PNG the squad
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
6. **NEW — Name the measure before you plot.** "Most units" and "most money" are
   different questions with different winners. A chart whose measure you cannot state
   is decoration.

---

## ⏱ THE MISSION AT A GLANCE — 35 minutes

| Min | Phase | Outcome |
| --- | --- | --- |
| 2 | 0 · Briefing | two predictions written down |
| 6 | 1 · Prepare the Lab | `chart_lab/` open; CSV present; Matplotlib installed and verified |
| 6 | 2 · Load and Group | CSV read; quantities summed per item; sorted printout |
| 8 | 3 · Build the Chart | labeled bar chart, y-axis at 0, PNG saved |
| 6 | 4 · Check the Chart | two bars verified against the printout; second measure computed |
| 4 | 5 · Honest Finding | one finding + one limitation, both written |
| 3 | 6 · Evidence and Rank | evidence sheet complete; rank sign-off; exit ticket |

---

## PHASE 0 · BRIEFING (2 min)

A chart is not a picture of the data — it is a **claim** built out of the data. Four
things can make it wrong while every number stays true: a cut y-axis, a missing label,
a mixed measure, and unreadable ticks.

**PREDICT — write both in the evidence sheet before touching a keyboard:**

> **P1.** Charting **quantity per item**, which item gets the tallest bar? (Write the
> item name — you met these records in C-10.)
>
> **P2.** If we instead charted **money earned per item**, would the winner be the
> **same** item? Write **yes or no**, plus one sentence of reasoning.

## PHASE 1 · PREPARE THE LAB (6 min)

1. Open Git Bash (**Start menu → Git Bash**; the prompt must show `MINGW64 … $`).
2. Make the lab and step into it:

```bash
mkdir chart_lab
cd chart_lab
```

3. Copy **`14_mission_c10_canteen.csv`** into `chart_lab/` and prove it landed:

```bash
ls -1
```

**Expected result:** `14_mission_c10_canteen.csv` — exactly that name.

4. **Install check** (the one third-party tool of this unit):

```bash
python -m pip install matplotlib
python -m pip show matplotlib
```

**Expected result:** `Successfully installed matplotlib-…`, then `Name: matplotlib`,
a `Version:` line, and a `Location:` line. If the install fails or the location is
odd, that is **Rescue Card R1** — do not fight it for 90 seconds.

*Why `python -m pip` and not bare `pip`?* The `python -m` form guarantees pip belongs
to **the interpreter you are about to run with** — the tool and the lab can never
disagree. (Same rule as C-7; the habit transfers.)

**Law check — the CSV is READ-ONLY.** Your script reads it and writes **one PNG**.
It never opens the CSV in `"w"` mode.

## PHASE 2 · LOAD AND GROUP (6 min)

Create **`honest_chart.py`**:

```python
import csv

# --- Phase 2: read the CSV, then group quantity by item -------
with open("14_mission_c10_canteen.csv", "r", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

qty_by_item = {}                                  # dict accumulator (SG 19 skill)
for r in rows:
    item = r["item"]
    qty_by_item[item] = qty_by_item.get(item, 0) + int(r["quantity"])

items = sorted(qty_by_item, key=lambda k: qty_by_item[k])   # low -> high
quantities = [qty_by_item[i] for i in items]

print("distinct items:", len(items))
print("total units   :", sum(quantities))
for i in items:
    print(f"  {i}: {qty_by_item[i]}")
```

Run it:

```bash
python honest_chart.py
```

**Expected result:** `distinct items:` and `total units:` print, then one line per
item, **sorted from shortest to tallest**. **Copy the whole sorted list into the
evidence sheet** — this is the raw number you will check the chart against.

**Say out loud:** `int(r["quantity"])` at the door — Law 6 from C-10 still applies,
and `DictReader` still hands you text.

## PHASE 3 · BUILD THE CHART (8 min)

Add the chart block to the same script:

```python
# --- Phase 3: the chart ---------------------------------------
import matplotlib.pyplot as plt

plt.bar(items, quantities)
plt.title("Canteen Items Sold")
plt.xlabel("Product")
plt.ylabel("Quantity Sold")
plt.ylim(bottom=0)                 # the honesty line — never cut the base
plt.xticks(rotation=45, ha="right")  # 11 long item names — angle them so none collide
plt.tight_layout()                 # stop the labels colliding
plt.savefig("canteen_items_sold.png", dpi=150)   # save FIRST
plt.show()                                        # then display
```

Run it:

```bash
python honest_chart.py
```

**Expected result:** the terminal prints your sorted list with **no traceback**, a
graph window opens with 11 bars, and **`canteen_items_sold.png`** appears in the
Explorer (refresh the Explorer if you do not see it — that is the most common
"it didn't work" report that isn't an error).

**Read the chart like a skeptic:**
- Is the **title** describing what is shown? ("Canteen Items Sold" — say it out loud.)
- Does the **y label** name the unit? ("Quantity Sold" — counts, not pesos.)
- Is the **y axis starting at zero**? (`plt.ylim(bottom=0)` is why — slide it out and
  you have already seen what that does to a picture.)
- Can you **read every category**? If the x labels overlap, that is **R3**.

**Save before show:** `plt.show()` hands control to the window, and closing it can
clear the figure. The PNG is your evidence either way.

## PHASE 4 · CHECK THE CHART (6 min)

A chart cannot audit its own picture. **Hold the PNG next to the printout** and read
two bars back against the numbers:

```python
# --- Phase 4a: verify against the printout --------------------
print("tallest :", items[-1], quantities[-1])
print("shortest:", items[0], quantities[0])
print("sum check:", sum(quantities))

# --- Phase 4b: same records, a DIFFERENT measure (computed, not charted) ---
rev_by_item = {}
for r in rows:
    rev_by_item[r["item"]] = rev_by_item.get(r["item"], 0) + int(r["quantity"]) * int(r["price"])

rev_winner = max(rev_by_item, key=rev_by_item.get)
qty_winner = items[-1]

print("quantity winner:", qty_winner)
print("revenue winner :", rev_winner)
print("same winner?   ", qty_winner == rev_winner)
```

**Expected result:** `sum check:` equals the Phase 2 total, the tallest and shortest
bars match the top and bottom of your printout, and **`same winner?` prints `False`**.

**That `False` is the whole mission.** Two honest charts of the same file name two
different winners — because they answer two different questions. **P2 answered with
evidence, not with a guess.**

**Now write, in the evidence sheet:**
1. **One finding** the chart supports — which item, which measure, which numbers.
2. **One limitation** the chart hides — say the record count, say what is missing from
   the file, say what bars cannot explain.

## PHASE 5 · HONEST FINDING (4 min)

Write the two sentences properly. They travel together — never one without the other.

> **Finding:** *"Charting quantity per item, ______ had the highest at ______, with
> ______ units of the ______ total across ______ records."*
>
> **Limitation:** *"This chart shows ______ only. It is based on ______ records from
> one canteen on ______, it does not explain ______, and charting ______ instead would
> name a different winner."*

**Check the finding against the chart AND the printout** — if the number is in neither,
it does not belong in the sentence.

**If you charted the wrong measure:** that is not misconduct — say so, re-run with the
measure named, and note the correction in the evidence sheet. Correcting your own
visual is the same law as correcting your own prediction.

## PHASE 6 · EVIDENCE AND RANK (3 min)

Complete the evidence sheet below, then the exit ticket. Every blank cell that stays
empty is a missing piece of evidence — fill it or write *why not*.

**🎖 Rank earned:** ____________ **Sensei stamp:** ____________

---

## 📜 EVIDENCE SCROLL (record sheet — one per shinobi)

**Predictions**

| # | Question | My prediction before running | Actual | Match? |
| --- | --- | --- | --- | --- |
| P1 | Tallest bar when charting **quantity** | ______ | ______ | ☐ |
| P2 | Would **money earned** name the same winner? | ______ | ______ | ☐ |

**Phase 2 · Load and Group**

| Check | Value |
| --- | --- |
| Distinct items | ______ |
| Total units | ______ |
| Sorted printout (paste or summarize) | ______ |

**Phase 3 · Build the Chart**

| Obligation | Done? | Evidence |
| --- | --- | --- |
| Title states what is shown | ☐ | ______ |
| x label names the categories | ☐ | ______ |
| y label names the **unit** | ☐ | ______ |
| y axis starts at **0** | ☐ | ______ |
| PNG saved (`canteen_items_sold.png`) | ☐ | ______ |

**Phase 4 · Check**

| Check | Value | Agrees with printout? |
| --- | --- | --- |
| Tallest bar (item + value) | ______ | ☐ |
| Shortest bar (item + value) | ______ | ☐ |
| Sum of all bars = Phase 2 total | ______ | ☐ |
| Quantity winner | ______ | — |
| Revenue winner | ______ | — |
| Same winner? | ☐ True ☐ **False** | — |

**Phase 5 · The two sentences**

| Your finding (which item, which measure, which numbers) | Your limitation (sample size, what is missing, what bars cannot show) |
| --- | --- |
|  |  |

**Phase 6 · Exit ticket**

1. In one sentence: what makes a y-axis dishonest even when every bar value is
   correct? ______
2. You charted "most units" and a classmate charted "most money." You disagree — who
   is wrong? ______
3. Name one thing this chart **cannot** tell you, no matter how carefully it is
   built. ______

---

## 🩹 RESCUE CARDS

**R1 · `ModuleNotFoundError: No module named 'matplotlib'`.** Two causes, check in
order: (1) the install never ran or failed — re-run
`python -m pip install matplotlib`, then `python -m pip show matplotlib` and confirm
the `Location:` line; (2) the running Python is not the one that installed it — is the
terminal in `chart_lab/`, and are you invoking `python` (not a different `py`)? Same
rule as C-7: `python -m pip` ties the tool to the interpreter you will run with.

**R2 · The window never appears, or opens blank.** Check the terminal first — is there
a traceback? Fix that line. No traceback: the PNG may already be there — look for
`canteen_items_sold.png` in the Explorer (refresh). On a machine with no display, the
window cannot open at all: **`plt.savefig()` is the portable evidence**, and it runs
regardless. Confirm the save line comes **before** `plt.show()`.

**R3 · The x-axis labels overlap into mush.** 11 long item names are enough to
collide even with the lines the scroll ships. Fix in order:
`plt.xticks(rotation=45, ha="right")` **and** `plt.tight_layout()` — both are in the
Phase 3 block; confirm you ran them (a deleted line is the usual cause), then raise the
angle to `rotation=60` if labels still touch, then — as a last resort — chart fewer
categories. Do **not** delete labels to make them fit; an unlabeled axis is a different
bug, not this one.

**R4 · The bars look enormous and the differences look dramatic — but the numbers say
otherwise.** The y-axis is not starting at zero. Fix: `plt.ylim(bottom=0)`. Bar length
is supposed to encode value; cut the base and you have cut the meaning out of the
picture. If you already shared the PNG, say so and re-issue it — correcting your own
chart is the law, not an embarrassment.

**R5 · Bars in the wrong order, or heights that don't match the printout.** Classic
cause: the values were compared as **strings**, so `"10" < "9"` and your sort is
alphabetical, not numerical. Fix: convert with `int()` **before** you sort or compare
— `sorted(qty_by_item, key=lambda k: qty_by_item[k])` sorts on the numeric value
because the dict already holds ints. If a value is still text, the bug is upstream in
Phase 2's `int(r["quantity"])`.

---

## VERSION B — 20 MINUTES (accelerated)

**Prerequisites (teacher-prepared, non-negotiable):** `chart_lab/` exists with the CSV
inside; Matplotlib already installed; the template `honest_chart.py` posted on the LMS
**with Phase 2 (read + group + sorted printout) pre-filled and the chart block present
but with `title`, `xlabel`, `ylabel` and `ylim` removed.**

**Scope (20 min):** run Phase 2 and read the sorted list (4) → add the three labels and
`ylim(bottom=0)`, produce the PNG (7) → verify two bars + compute the revenue winner
and read the `False` (5) → write finding + limitation, sign off (4).

**Honest boundary:** Version B demonstrates **completing and checking** a chart whose
data preparation someone else wrote. It does **not** demonstrate reading a CSV or
grouping from scratch — those competencies are verified, not authored.

## VERSION A — 10 MINUTES (fallback)

**Prerequisites:** same prepared machines as Version B, **plus** the script fully
pre-filled **except `plt.ylim(bottom=0)` and the finding sentence.**

**Scope (10 min):** run and produce the PNG as shipped (4) → add `ylim(bottom=0)`,
re-run, and say out loud what changed in the picture (3) → write the finding line and
sign off (3).

**Honest boundary:** Version A is a **fallback experience**. It renders a supplied
chart and adds one line. It does **not** demonstrate reading, grouping, labeling, or
writing a finding. Treat A as "the squad has seen the workflow," not as evidence of
mastery — never stamp it as the full competency.

---

*Data disclosure: `14_mission_c10_canteen.csv` is the SG 20 sample canteen dataset,
reused unchanged from C-10 so this mission adds no new file. The items and prices are
the curriculum's teaching data; the chart, the check and the sentences are yours.*
