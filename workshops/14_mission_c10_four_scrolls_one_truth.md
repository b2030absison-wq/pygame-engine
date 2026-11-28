# 🗃 WORKSHOP C-10 — FOUR SCROLLS, ONE TRUTH: HANDLING DATA SOURCES

*SG 20 — Handling Data Sources · Chūnin Edition · companion to Learning Resource
(Data files and their uses, Working with CSV / JSON / TXT / XML files)*

**Version C — 35 minutes, one mission, one class period.** (Versions A and B at the end
of this scroll.)

**Name:** ______________________ **Squad:** ____________ **Team:** ____________ **Date:** ____________

**Prerequisite:** `13_mission_c9_the_shinobis_tally_scroll.md` (SG 19 — Basic Data
Analysis). You measured one JSON ledger. Today the same ledger arrives four times, in
four different hands.

The village records office keeps the canteen's sales log — and, for reasons older than
your squad, it exists as **four files**: one CSV, one TXT, one JSON, one XML. Their
request is simple: *"Read all four. Prove they agree. Tell us the totals."*

**The shinobi truth of this mission:** the format decides how your program **finds**
each field. It never decides what the field **says**. If four readers disagree, one of
your readers is lying — not the data.

No engine today, no repos, no game — one folder, four scrolls, one script, one proof.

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

- **One computer per shinobi:** everyone reads all four files on their own machine.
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
6. **NEW — A field is not a value until you say its type.** A file hands you
   **characters**. `int()` / `float()` / `strip()` are your declarations, and they
   happen **at the door**, not three lines later.

---

## ⏱ THE MISSION AT A GLANCE — 35 minutes

| Min | Phase | Outcome |
| --- | --- | --- |
| 2 | 0 · Briefing | two predictions written down |
| 4 | 1 · Prepare the Lab | `canteen_lab/` open; four files present and named exactly |
| 6 | 2 · Read the CSV | records, total units, mean, total revenue printed |
| 7 | 3 · Read TXT + JSON | both read; totals printed and compared to CSV |
| 6 | 4 · Read XML | ElementTree reader written; totals printed |
| 7 | 5 · Prove One Truth | all four counts equal; all unit totals equal; asymmetry named |
| 3 | 6 · Evidence and Rank | evidence sheet complete; rank sign-off; exit ticket |

---

## PHASE 0 · BRIEFING (2 min)

Four files, one log. Nothing about the **data** changes when the **container** changes
— but a lot changes about what your **code** has to do to reach it.

**PREDICT — write both in the evidence sheet before touching a keyboard:**

> **P1.** All four files hold the same canteen log. What is the **record count** you
> expect in each of them? (Write one number — it must be the same four times.)
>
> **P2.** The TXT file is the plainest of the four. Will its **total quantity** equal
> the CSV's? Write **yes or no**, plus one sentence of reasoning.

## PHASE 1 · PREPARE THE LAB (4 min)

1. Open Git Bash (**Start menu → Git Bash**; the prompt must show `MINGW64 … $`).
2. Make the lab and step into it:

```bash
mkdir canteen_lab
cd canteen_lab
```

3. Your sensei distributes the **four** files (they ship inside the class zip, or by
   LMS download). Copy them **into `canteen_lab/`** and prove all four landed:

```bash
ls -1
```

**Expected result:** exactly these four, spelled exactly like this:

```
14_mission_c10_canteen.csv
14_mission_c10_canteen.json
14_mission_c10_canteen.txt
14_mission_c10_canteen.xml
```

4. Prove the tools:

```bash
python --version
```

**Expected result:** a version number (`Python 3.x.y`). This mission needs **no
install at all** — `csv`, `json` and `xml.etree` ship with Python. If someone reaches
for `pip install`, that is a C-7 reflex: say so and put the pip down.

**Law check — the four scrolls are READ-ONLY.** You will never open any of them in
`"w"` mode. Your script reads; it writes nothing back. Restore from the LMS pristine
copy if a squadmate's experiment changed one.

## PHASE 2 · READ THE CSV (6 min)

Create **`four_scrolls.py`** and start with the comma scroll:

```python
import csv

# --- Phase 2: the CSV scroll ----------------------------------
with open("14_mission_c10_canteen.csv", "r", newline="", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))          # keys come from the header row

qty = [int(r["quantity"]) for r in rows]            # convert AT THE DOOR (Law 6)
rev = [int(r["quantity"]) * int(r["price"]) for r in rows]

print("CSV records:", len(rows))
print("CSV total units:", sum(qty))
print("CSV mean per record:", round(sum(qty) / len(qty), 2) if qty else 0)
print("CSV total revenue:", sum(rev))
```

Run it:

```bash
python four_scrolls.py
```

**Expected result:** four numbers print with no traceback. **Write all four in the
evidence sheet** — these are the reference values every other scroll must match.

**Say out loud what just happened:** `DictReader` read the **header row** and turned
each line into a dict, so you asked for `r["quantity"]` by **name** instead of by
column position. That is why CSV needs a header and TXT does not.

## PHASE 3 · READ TXT + JSON (7 min)

Add both readers to the same script — one change at a time, run after each.

**The TXT scroll** (no header, no names, one value per line):

```python
# --- Phase 3a: the TXT scroll ---------------------------------
with open("14_mission_c10_canteen.txt", "r") as f:
    txt_qty = [int(line.strip()) for line in f if line.strip()]

print("TXT records:", len(txt_qty))
print("TXT total units:", sum(txt_qty))
```

**Expected result:** `TXT records:` and `TXT total units:` — **compare them to Phase 2
right now.** This is P2's answer.

**The JSON scroll** (types already correct — this is the one that is kind to you):

```python
# --- Phase 3b: the JSON scroll --------------------------------
import json

with open("14_mission_c10_canteen.json", "r") as f:
    data = json.load(f)

json_qty = [r["quantity"] for r in data]        # already int — no conversion needed
json_rev = [r["quantity"] * r["price"] for r in data]

print("JSON records:", len(json_qty))
print("JSON total units:", sum(json_qty))
print("JSON total revenue:", sum(json_rev))
```

**Expected result:** the JSON unit total **equals the TXT and CSV totals**. Note the
difference: no `int()` here. **JSON preserved the types; CSV and TXT did not.**

## PHASE 4 · READ XML (6 min)

```python
# --- Phase 4: the XML scroll ----------------------------------
import xml.etree.ElementTree as ET

root = ET.parse("14_mission_c10_canteen.xml").getroot()
records = root.findall("canteen_item")          # one element per record

xml_qty = [int(e.findtext("quantity")) for e in records]   # text -> int (Law 6 again)
xml_rev = [int(e.findtext("quantity")) * int(e.findtext("price")) for e in records]

print("XML records:", len(xml_qty))
print("XML total units:", sum(xml_qty))
print("XML total revenue:", sum(xml_rev))
```

**Expected result:** the same record count and unit total again.

**Two things to notice:**
- `findtext()` returns **text**, so `int()` is mandatory — XML is on the same side of
  the divide as CSV and TXT, not JSON's side.
- `findtext()` returns **`None`** if the tag is missing or misspelled. `int(None)` is
  a TypeError that lands far from the real cause — check your tag spelling first
  (**Rescue Card R4**).

## PHASE 5 · PROVE ONE TRUTH (7 min)

Now the actual mission: make the four readers argue with each other.

```python
# --- Phase 5: the equality proof ------------------------------
counts = [len(rows), len(txt_qty), len(json_qty), len(xml_qty)]
totals = [sum(qty), sum(txt_qty), sum(json_qty), sum(xml_qty)]
money  = [sum(rev), sum(json_rev), sum(xml_rev)]   # TXT carries no prices

print("record counts :", counts)
print("unit totals   :", totals)
print("revenue totals:", money, "(TXT has no price column)")

counts_agree = len(set(counts)) == 1
totals_agree = len(set(totals)) == 1
money_agree  = len(set(money)) == 1

print("counts agree:", counts_agree)
print("totals agree:", totals_agree)
print("money agree :", money_agree)
```

**Expected result:** the three `agree` prints are all `True`. **If any is `False`,
do not "fix" the number — find the file that disagrees** and say which one in the
evidence sheet. That is the whole skill.

**Now answer P1 and P2 with evidence, then write these two lines:**

1. **The asymmetry:** TXT carries **one column only**. Which figures could you
   **not** compute from it, and why is that a property of the file rather than a bug?
2. **The claim:** write exactly what "all four agree" proves — and one thing it does
   **not** prove about any other file you will ever be handed.

## PHASE 6 · EVIDENCE AND RANK (3 min)

Complete the evidence sheet below, then the exit ticket. Every blank cell that stays
empty is a missing piece of evidence — fill it or write *why not*.

**🎖 Rank earned:** ____________ **Sensei stamp:** ____________

---

## 📜 EVIDENCE SCROLL (record sheet — one per shinobi)

**Predictions**

| # | Question | My prediction before running | Actual | Match? |
| --- | --- | --- | --- | --- |
| P1 | Record count in **each** of the four files | ______ | ______ | ☐ |
| P2 | Will TXT's total quantity equal CSV's? Why? | ______ | ______ | ☐ |

**Phase 2 · CSV**

| records | total units | mean per record | total revenue |
| --- | --- | --- | --- |
| ______ | ______ | ______ | ______ |

**Phase 3 · TXT and JSON**

| Format | records | total units | total revenue |
| --- | --- | --- | --- |
| TXT | ______ | ______ | n/a — no price column |
| JSON | ______ | ______ | ______ |

**Phase 4 · XML**

| records | total units | total revenue |
| --- | --- | --- |
| ______ | ______ | ______ |

**Phase 5 · The proof**

| Check | Values printed | All equal? |
| --- | --- | --- |
| Record counts (4 files) | ______ | ☐ Yes ☐ No |
| Unit totals (4 files) | ______ | ☐ Yes ☐ No |
| Revenue (CSV / JSON / XML) | ______ | ☐ Yes ☐ ☐ |
| If any disagree: which file? | ______ | — |

| Question | Your answer |
| --- | --- |
| Why can TXT not produce a revenue total? | ______ |
| Which reader needed `int()`, and which did not? | ______ |
| One thing "all four agree" does **not** prove | ______ |

**Phase 6 · Exit ticket**

1. Name one thing a CSV gives you that a TXT file does not. ______
2. Why do you call `int()` on a CSV field but never on a JSON number? ______
3. Your XML reader prints `records: 0` while CSV prints 20. Name the **first** thing
   you would check, and why that rather than the arithmetic. ______

---

## 🩹 RESCUE CARDS

**R1 · `FileNotFoundError: ... 14_mission_c10_canteen.csv`.** The script cannot see
the file. Check in order: (1) `pwd` — must end in `canteen_lab`; (2) `ls -1` — is the
file listed *here*, with the full `14_mission_c10_` prefix? (3) is the name typed
exactly, including the extension? Most "it doesn't work" reports in this phase are a
wrong working directory, not a broken file.

**R2 · `TypeError: can't multiply sequence by non-int of type 'str'` (or the
concatenate equivalent).** You did arithmetic on **text**. `row["price"]` from CSV is
`"40"`, not `40`. Fix: convert **at the door** — `int(...)` / `float(...)` inside the
list comprehension, before any math. This is Law 6, and it is the single most common
error of this mission.

**R3 · `ValueError: invalid literal for int() with base 10: '4\n'` (or `' 4 '`).**
The TXT line carried a hidden newline or space. Fix: `line.strip()` **before**
`int()`. The same class of bug appears in CSV as a stray space after a comma — strip
the field, then convert. Never delete the `int()` to silence the error; that just
moves the failure into your sum.

**R4 · `TypeError: int() argument must be a string, not 'NoneType'`, or a record
count of 0 from XML.** `findtext("quantity")` returned `None`: the tag is missing,
misspelled, or nested one level deeper than you searched. Fix: print the tag names
once — `print([child.tag for child in records[0]])` — and compare them
character-for-character with what you typed. A typo in a tag name is **silent** in XML.

**R5 · `json.JSONDecodeError` or an XML parse error.** The file was edited, truncated,
or gained a trailing comma / unclosed tag. JSON and XML are both stricter than Python.
Fix: **restore the pristine copy from the LMS** rather than repairing by hand, then
re-run Phase 2 — the reference numbers must come back identical.

---

## VERSION B — 20 MINUTES (accelerated)

**Prerequisites (teacher-prepared, non-negotiable):** `canteen_lab/` already exists
with all four files inside; the template `four_scrolls.py` posted on the LMS **with
the CSV reader (Phase 2) and the TXT reader (Phase 3a) pre-filled**.

**Scope (20 min):** run CSV + TXT, read both, reconcile against P1 and P2 (4) → write
the JSON reader, confirm types need no conversion (4) → write the XML reader, tag
check included (5) → run the equality proof, three `agree` prints, one asymmetry
sentence (5) → evidence sheet and sign-off (2).

**Honest boundary:** Version B demonstrates **running and comparing** readers someone
else scaffolded. It does **not** demonstrate writing the CSV and TXT readers from
scratch — the reading competency is shown as verification, not authorship.

## VERSION A — 10 MINUTES (fallback)

**Prerequisites:** same prepared machines as Version B, **plus** all four readers
pre-filled with the **equality-proof block absent** (the script ends after the four
`print` groups).

**Scope (10 min):** run the script, read the four record counts (4) → type the
equality-proof block and get three `True` prints (3) → answer the asymmetry question,
sign off (3).

**Honest boundary:** Version A is a **fallback experience**. It runs supplied readers
and compares numbers. It does **not** demonstrate writing a reader for any format.
Treat A as "the squad has seen the workflow," not as evidence of mastery — never stamp
it as the full competency.

---

*Data disclosure: the four `14_mission_c10_canteen.*` files are the SG 20 sample
canteen dataset, extracted verbatim from this study guide's own inline examples so the
mission runs with zero downloads. The canteen, the items and the prices are the
curriculum's teaching data; the analysis is real.*
