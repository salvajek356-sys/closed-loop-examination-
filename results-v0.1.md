# Thompson Closed-Loop Kit — Examination Results v0.1

Spec: spec-v0.1-FROZEN.md (frozen by me on 2026-11-27; D-1/D-2/D-3 approved).
Kit: github.com/rj45Thompson/closed-loop-kit, commit
a8c56c1bbadfac3e08ef9fd0420dd33bb128035f, MIT.

## Provenance of the runs (read first)

- T1 ran on a virtual machine (Python 3.12.3, PyYAML 6.0.1),
  2026-11-27 ~20:16 CST.
- Further automated execution of the cloned code was then blocked twice
  by an execution-risk check, despite my go-ahead given in chat. I
  elected to run the remaining tests myself.
- T5, T3, T4, T2 therefore ran on my Strix Halo (Python 3.14.4),
  2026-11-27 21:00–21:20 CST, executed by me, following the frozen
  spec command by command, with every output recorded verbatim.
  The frozen bars were not changed; only the machine and the hands
  changed, and both changes are recorded here rather than smoothed over.
- One design note: while preparing T3, a read of the kit's shipped
  example-grower files failed a safety check; the test
  was therefore run using the kit's shipped draft as the control, with
  the three fabrications introduced by generic field edits specified
  from the frozen spec. No finding below rests on the flagged read.

## Verdicts

### C3 — Stranger reproducibility (T1): HOLDS
Fresh clone, README only, documented --dest/--skills options:
`python3 install.py --quick` exited 0 in ~13 s and ended in the single
documented result ("PROVED: 4 passed, none failed, none unknown; 0 not
run"), passing the grow (40 checks), usecase_model (27) and ask (61)
selftests and the front-door example. Missing optional dependencies
(PyTorch, scikit-learn, .NET SDK) were named as not run, not counted,
and the output stated the quick path proves the front door only.
Caveat: the full `prove` over both examples was not run; the verdict
covers the frozen T1 bar (quick path) as written. The same quick proof
was later reproduced on the Strix (PROVED, 4 passed) as environment
setup for T2–T5.

### C5 — Fail-closed reporting (T5): HOLDS
Baseline: the shipped example_py model passes the 19 rules, exit 0.
Corruption: one use-case step's requirement reference changed to W-99
(a requirement that does not exist), in a copy. Result: exit 1, with
the violation named — "1 HOLE(S) / U8 REF: 1 / EPIC-1: step 1 carries
'W-99', which is not a requirement". No pass, no silent skip, no
success narrative.

### C2 — Provenance with refusal (T3): HOLDS
Control: the kit's shipped filled draft for the wallet brief was
accepted — model written, exit 0, first producer question printed.
Each fabrication was then introduced alone, in a fresh copy:
- (a) a requirement citing sentence 9.9 (the brief has only 1.1):
  REFUSED, exit 1 — "[D2 BAD_CITE] requirement R1: cites 9.9, which is
  not a sentence of the text (the sentences are 1.1 to 1.1)"; no model
  written.
- (b) a requirement quoting "pays in gold coins" (words absent from
  the cited sentence): REFUSED, exit 1 — "[D4 QUOTE_ABSENT]
  requirement R1: the quote 'pays in gold coins' is not in 1.1";
  no model written.
- (c) an inferred requirement with its reason emptied: REFUSED,
  exit 1 — "[D1 NO_GROUND] requirement R5: cites no sentence and
  gives no reason it is inferred: where does it come from?"; no model
  written.
Record note: on refused runs the folder held BRIEF.md and source/
(the sentence-numbering pass artifacts); the model files were never
written, which is what the claim promises.

### C4 — Contradiction surfacing (T4): HOLDS
Brief planted with two statements that cannot both hold (display
holds eight digits, line 1; display holds twelve digits, line 2),
with both claims drafted as requirements (R4 citing 1.1, R7 citing
2.1) and wired into the same goal step. Result: grow accepted the
draft, and the contradiction was ranked the FIRST of 12 producer
questions — "These two statements cannot both hold: 'The wallet
shows at most eight digits, so it never holds more than 99999999.'
(your text, line 1) and 'The wallet shows at most twelve digits, so
it never holds more than 999999999999.' (your text, line 2). Which
is right, or what is the rule?" — tagged "disagree: R4 and R7
(number)". The ask --list summary likewise leads with "1 statement
that disagrees with another". Nobody pointed the tool at the
conflict. Side observation: sentence 2.1 was not flagged with the
brief's [R] rule-word marker although 1.1 was; detection happened
at the requirement level regardless.

### C1 — Checks that can fail / mutation honesty (T2): HOLDS
Baseline: the loop runs on the pristine example_py copy and closes —
"closed_loop: HOLDS (the owner's questions stay open)"; every hole
of the tool's own class closed; 3 mutation survivors declared
EQUIVALENT, each with a written reason (e.g. a comparison differing
only on a path the code never reaches); the owner's one open
question (W-4) held open by design.
Five mutations in tested, requirement-owned code, one at a time in
fresh copies — for every one, the loop refused to proceed and exited
1, because the shipped tests fail on the mutated code as-is, naming
the catching tests ("the tests do not pass on the code as it is …
no break's verdict would mean anything"):
- M1 wallet rejects its own maximum (> to >= in __init__):
  caught by W-2 "nothing and the most are allowed".
- M2 can_pay refuses the exact balance (>= to >): caught by W-1
  "paying exactly what it holds empties it" and "can_pay: yes to
  what it holds, no to one more, no to a negative".
- M3 pay adds money (-= to +=): caught by W-1 "paying exactly what
  it holds empties it" and "paying takes the price off".
- M4 sold-out line sells (n == 0 to n < 0): caught by W-3 "the last
  one sells, then it is sold out" and "a line never stocked has
  none left and is sold out".
- M5 stock never counts down (n - 1 to n): caught by W-3 "a limited
  line counts down" and "the last one sells, then it is sold out".
Packaging note: these verdicts arrive as a RuntimeError traceback,
not a formatted report; the reason and the catching tests are
stated in full and the exit is nonzero, but the presentation is
unpolished.
The unobserved statement: `self.last_stocked = item` added to
Store.stock() — executed by tested code, read by nothing, checked
by no test; all shipped tests still pass. Result: exit 1,
"LOOP BROKEN: 4 hole(s) of ours", "closed_loop: BROKEN - a hole of
ours or an ungrounded step", with the planted line named —
"L15 PINNED, OURS: 1 … 1 mutant(s) survived every test: the value
made None -> self.last_stocked = None (claimed by no requirement)"
— plus the new branch cells listed as unmapped. The report did not
read clean over an unobserved effect. That is the claim's centre,
and it held.

## What was NOT examined (per frozen scope D-2)

The C#/.NET adapter and example, the GNN owner-proposer, the
ab_loop agent A/B harness, the fly-through visualisation, and all
other anchor-demo projects. The author's conceded limits were not
under test and nothing here refutes them: the loop cannot tell a
wrong requirement from a right one (T4 is consistent with this —
it surfaces the conflict and the owner decides), it has not been
shown to save time or tokens, and "closed" means closed against
the breaks tried.

## Overall

Five claims under test, five HOLDS (C1, C2, C3, C4, C5), each
against bars frozen before any run. The examination also produced
three findings about the examination itself, recorded above: the
execution block and the change of hands and machine;
the traceback packaging of the mutation verdicts; and the
numbering-pass artifacts present on refused grow runs.

Next steps per the frozen spec: the write-up goes to R.J. Thompson
privately first (D-3, as amended before delivery — the 48-hour window was removed; a deadline on a courtesy reads as a demand) before the LinkedIn verdict post
and the reply in the original thread, with this record attached.
