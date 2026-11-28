# ✍️ WORKSHOP C-13 — THE SCRIBE'S MARK: CODE DOCUMENTATION

*SG 23 — Code Documentation · Chūnin Edition · companion to Learning Resource 1
(Code Documentation) and Annex A (Team Code Conventions and Documentation Standards)*

**Version C — 35 minutes, one mission, one class period.** (Versions A and B at the end
of this scroll.)

**Name:** ______________________ **Squad:** ____________ **Team:** ____________ **Date:** ____________

**Prerequisite:** `16_mission_c12_the_broken_seal.md` (SG 22 — Ethical Use of Data).
You decided what a program may **collect**. Today you decide what it **leaves behind**.

**This mission edits your two student files:**

| File | What you own |
| --- | --- |
| `rogue_edu/student_starter/classes.py` | class blueprints — stats and behavior |
| `rogue_edu/student_starter/game_config.py` | composition — where everything starts |

**No new files.** You are documenting what already exists — docstrings and comments,
nothing else. Behavior must not change: the chakra check has to still report the same
result at the end as it did at the start.

**The shinobi truth of this mission:** the code already says **what** it does. Your
job is to write down what the code **cannot** say — the purpose, the contract, and the
surprise waiting for the next reader.

**Shell law:** every command is **Git Bash** — your prompt must show `MINGW64 … $`.
Run the checker from the `rogue_edu/` folder.

---

## THE SQUAD — roles that rotate with the keyboard

| Shinobi | Mission role | Duty |
| --- | --- | --- |
| **Operator** | **Only hands on the keyboard** | types exactly what the scroll says, one change at a time, then runs it |
| **Navigator** | **Reads the scroll aloud** | reads each step and each expected result verbatim; stops the squad at any step that drifts |
| **Scout** | **Predicts and records** | writes the prediction **before** every run, captures the chakra output verbatim, fills the evidence sheet |

**The rotation law — read this twice.** The roles are *seats, not cells*: the keyboard
rotates **at every phase**, and every shinobi personally writes at least one docstring
before the mission ends.

- **One machine per shinobi:** everyone documents their own copy of both files.
  Roles decide who reads each expected result aloud and whose screen the squad
  double-checks first.
- **Shared squad computer:** the keyboard passes per phase — Phase 2 Operator →
  Phase 3 Navigator → Phase 4 Scout → Phase 5 anyone who has not yet typed. The Scout
  still calls every check aloud.

## VILLAGE LAWS (carried + one new)

1. **Predict before you run.** A wrong prediction is information, not failure.
2. **One change at a time.** Then run and observe.
3. **90 seconds stuck → raise your hand.** That's the rule, not defeat.
4. **Evidence is your rank.** Write it in the scroll; a number in your head is not evidence.
5. **"You decide. The engine acts."**
6. **NEW — Document the why, not the what.** If your line could be read back out of
   the code, it is not documentation — delete it and write the decision instead.

---

## ⏱ THE MISSION AT A GLANCE — 35 minutes

| Min | Phase | Outcome |
| --- | --- | --- |
| 2 | 0 · Briefing | one place you had to guess, written down |
| 5 | 1 · Read Cold | both files read end to end; gaps listed |
| 8 | 2 · Method Docstrings | every public method carries a docstring |
| 7 | 3 · Why Comments | two how-comments upgraded to why-comments |
| 6 | 4 · Composition Notes | `game_config.py` decisions explained |
| 4 | 5 · Chakra Check + Peer Review | checker output captured; a squadmate reads your work |
| 3 | 6 · Evidence and Rank | evidence sheet complete; rank sign-off; exit ticket |

---

## PHASE 0 · BRIEFING (2 min)

Documentation is judged by a **human reading it cold** — never by the machine. The
chakra check only proves the code still works; it cannot tell whether your comment
helped anyone.

**PREDICT — write this in the evidence sheet before you open a file:**

> **P1.** Name **one place** in your own `classes.py` or `game_config.py` where you
> had to guess what the code meant the first time you read it. (The deck asked the
> same question — this is your honest answer, not the squad's.)

## PHASE 1 · READ COLD (5 min)

Open Git Bash, step into the engine folder, and prove the tools:

```bash
cd rogue_edu
python check_my_class.py
```

**Expected result:** the three `[PASS]` lines and

```
Summary: 3 passed, 0 warnings, 0 failures.
```

**Write that Summary line in the evidence sheet — it is your before-value.** At the
end of Phase 5 you must be able to write the **same** line again. Documenting must
never change behavior.

**Now read both files end to end**, top to bottom, no typing. As you read, tick which
of these already exist and which are missing:

| Documentation | `classes.py` | `game_config.py` |
| --- | --- | --- |
| Module docstring (the file's purpose) | ☐ | ☐ |
| Class docstring (what this class is for) | ☐ | ☐ |
| Method docstring (what/why for each `def`) | ☐ | ☐ |
| Why-comments (the decisions, not the syntax) | ☐ | ☐ |

**Write down the count of methods with NO docstring.** That number is your Phase 2
target.

## PHASE 2 · METHOD DOCSTRINGS (8 min)

A docstring is a string literal that is the **first statement** of a module, class or
function. It is not a comment — Python keeps it as `__doc__`, and `help()` can print
it. A comment (`#`) is thrown away by the parser.

**The form — a neutral template, not your answer:**

```python
def example(self, view):
    """<What this does, in one line.>

    <The contract: what it receives and what it must return.>
    <Any surprise the next reader must know — a cap, a clamp, a side effect.>
    """
    ...
```

**Write a docstring for every method that has none** — `__init__`, `symbol`, `act`,
`interact`, across all three classes. One change at a time: write one, run the
checker, read the result aloud.

**Each docstring must carry at least two of these three:**

1. **Purpose** — why this method exists, not what line 1 does
2. **Contract** — what goes in, what comes out (and of what type)
3. **Surprise** — the thing a reader would get wrong without you

**The test, out loud:** delete your docstring. If the code still says everything it
said, your docstring was decoration — rewrite it.

**Law 6 applies:** `# increment the counter` under `counter += 1` is not documentation.

## PHASE 3 · WHY COMMENTS (7 min)

Two how-comments exist in this codebase's style of writing. Find two places where a
comment either **states the obvious** or **is missing a reason**, and fix them.

**Before / after, the pattern you are aiming for:**

```python
# BEFORE — the code already said this
game.add_villain(Slime(x=7, y=7))

# AFTER — the decision the code cannot express
game.add_villain(Slime(x=7, y=7))   # far corner: the hero starts top-left,
                                    # so the first encounter is earned, not instant
```

**Rules for a why-comment:**
- It must be **true of the code as written** — if the code changes, your comment must
  be wrong-able, which means it was saying something real
- It must name a **constraint, history, or trap** — never a translation of syntax
- If you cannot write a true why-comment, **do not write a comment at all**. Silence
  beats rot.

**Record both upgrades in the evidence sheet:** the line, the old comment, the new one.

## PHASE 4 · COMPOSITION NOTES (6 min)

`game_config.py` already has a module docstring and a `create_game()` docstring. Its
gaps are the **decisions** — the reasons a reader would otherwise reverse-engineer.

Document at least **three** of these, as comments beside the code they explain:

1. **Registration order** — the file's own note says enemies register in turn order.
   Say *why* that order is the one you chose (or why you left it alone).
2. **The wall layout** — what the arrangement is for (cover? a choke point? a puzzle?),
   or explicitly that it is a placeholder you did not tune.
3. **The win condition** — `defeat_all` was chosen over `reach_goal` and
   `clear_and_reach_goal`. One sentence: why this one.
4. **Your hero's stats** — the `hp` and `attack_power` you picked and what they make
   possible (a glass cannon? a tank?).
5. **What you deliberately did NOT change** — naming the untouched decision is itself
   documentation.

**Keep the file's rule intact:** composition only. You are adding **words**, not
moving a single `(name, x, y)`.

## PHASE 5 · CHAKRA CHECK + PEER REVIEW (4 min)

**Run the checker again:**

```bash
python check_my_class.py
```

**Expected result:** identical to Phase 1 —

```
Summary: 3 passed, 0 warnings, 0 failures.
```

**If it changed, stop and fix it before going further** — you edited behavior, not
documentation. **Rescue Card R1** is the most common cause.

**Then swap screens with your partner and read their work cold:**

- Does each docstring say something the **code does not**?
- Find one comment that **restates the code** and one place where a **why** is missing.
- Write in the evidence sheet: **the one line you understood better because of their
  documentation**, and **the one you would rewrite**.

A docstring you cannot evaluate is a docstring nobody has tested.

## PHASE 6 · EVIDENCE AND RANK (3 min)

Complete the evidence sheet below, then the exit ticket. Every blank cell that stays
empty is a missing piece of evidence — fill it or write *why not*.

**🎖 Rank earned:** ____________ **Sensei stamp:** ____________

---

## 📜 EVIDENCE SCROLL (record sheet — one per shinobi)

**Prediction**

| # | Question | My answer |
| --- | --- | --- |
| P1 | One place I had to guess what the code meant | ______ |

**Phase 1 · Read Cold**

| Check | Value |
| --- | --- |
| Chakra summary BEFORE (verbatim) | `Summary: ______` |
| Methods with NO docstring (count) | ______ |
| Module docstring present in both files? | ☐ classes ☐ game_config |

**Phase 2 · Method Docstrings**

| Class · method | Now has a docstring? | Which element(s) it carries |
| --- | --- | --- |
| ______ · `__init__` | ☐ | ☐ purpose ☐ contract ☐ surprise |
| ______ · `symbol` | ☐ | ☐ purpose ☐ contract ☐ surprise |
| ______ · `act` | ☐ | ☐ purpose ☐ contract ☐ surprise |
| ______ · `interact` | ☐ | ☐ purpose ☐ contract ☐ surprise |
| ______ · (another) | ☐ | ☐ purpose ☐ contract ☐ surprise |

| The deletion test — read your docstring, delete it mentally: did the code still say everything? | ☐ Yes → rewrite it ☐ No → keep it |
| --- | --- |

**Phase 3 · Why Comments (two upgrades)**

| File · line | Old comment (what) | New comment (why) |
| --- | --- | --- |
|  |  |  |
|  |  |  |

**Phase 4 · Composition Notes**

| Decision documented in `game_config.py` | One sentence you wrote |
| --- | --- |
| 1. |  |
| 2. |  |
| 3. |  |

**Phase 5 · Check + Peer Review**

| Check | Value |
| --- | --- |
| Chakra summary AFTER (verbatim) | `Summary: ______` |
| BEFORE == AFTER? | ☐ Yes ☐ No → explain: ______ |
| Peer reviewer | ______ |
| Line I understood better because of their documentation | ______ |
| Line I would rewrite for them | ______ |

**Phase 6 · Exit ticket**

1. What is the difference between a docstring and a comment — and why does it matter
   in Python? ______
2. Why does a comment that restates the code eventually **rot**? ______
3. Name one thing documentation still cannot tell a reader. ______

---

## 🩹 RESCUE CARDS

**R1 · The chakra check changed after your edit.** Most likely: while documenting an
`__init__` you touched, deleted or re-indented the `super().__init__(...)` call. The
checker says it plainly:

> `Instance missing required engine state (…). Did you forget to call super().__init__(...) in your constructor?`

Fix: restore the constructor line exactly as it was
(`super().__init__('Name', x, y, hp=10, attack_power=3)` — NPCs:
`super().__init__('Name', x, y)`), keep your docstring **above** it, and re-run. If you
cannot restore it by hand, `git checkout -- rogue_edu/student_starter/classes.py`
undoes your edits to that file — then start Phase 2 again.

**R2 · `SyntaxError` or `IndentError` right where you added the docstring.** The
docstring must be the **first statement** of the body and indented to the same column
as the code under it. Fix: three quotes on their own line, text, three quotes — then
one tab/indent level in. If the file no longer parses, the checker cannot even import
it; restore with `git checkout --` and redo that one method.

**R3 · You wrote a comment where a docstring was required.** `# what this does` above
a `def` is a comment — `__doc__` stays empty and `help()` prints nothing. Fix: use
triple quotes **inside** the function, as its first statement. Quick proof:
`python -c "import student_starter.classes as m; print(m.Slime.act.__doc__)"` — if it
prints `None`, you wrote a comment.

**R4 · `python: can't open file …` or the checker reports on files you never touched.**
Wrong directory. The checker reads `student_starter/classes.py` relative to where you
run it — `pwd` must end in `rogue_edu`. Fix: `cd rogue_edu`, then run
`python check_my_class.py`.

**R5 · Your documentation describes the wrong file, or a file you do not own.** This
mission edits exactly two files. If you find yourself editing an arena's
`game_config.py`, an engine file, or a copy you made — stop: only
`student_starter/classes.py` and `student_starter/game_config.py` are yours, and
engine files are frozen. Undo with `git checkout -- <path>`.

**R6 · The peer reviewer says "this just says what the code says."** Correct, and that
is the point of the review. Fix: delete the line and write the **constraint, history
or trap** it was hiding. If no true why exists, leave no comment — an honest silence
beats a comment that will be wrong in a week.

---

## VERSION B — 20 MINUTES (accelerated)

**Prerequisites (teacher-prepared, non-negotiable):** Phase 1's baseline run already
recorded on each sheet; the docstring template posted on the LMS; both student files
restored to their shipped state.

**Scope (20 min):** read cold and count the undocumented methods (3) → write
docstrings for **`act()` and `interact()` only** — the two with real contracts (7) →
three composition notes in `game_config.py` (5) → chakra check + peer review, before
== after (3) → evidence sheet and sign-off (2).

**Honest boundary:** Version B demonstrates documenting the two methods where a
contract genuinely exists, plus composition notes. It does **not** demonstrate
documenting the full surface of both files — coverage is partial by design.

## VERSION A — 10 MINUTES (fallback)

**Prerequisites:** same prepared machines as Version B, **plus** `game_config.py`
composition notes already written.

**Scope (10 min):** run the checker and record the before-value (2) → write **one**
method docstring that carries purpose + contract (4) → peer review of that one
docstring, one line of feedback (2) → sign off (2).

**Honest boundary:** Version A is a **fallback experience**. It documents one method
and reads one peer's work. It does **not** demonstrate full-file coverage, why-comments
or composition notes. Treat A as "the squad has seen the workflow," not as evidence of
mastery — never stamp it as the full competency.

---

*Data disclosure: this mission ships no dataset. It edits the two starter files you
already own, and its only verification is that the chakra check reports the same
Summary line before and after — documenting code must never change what the code does.*
