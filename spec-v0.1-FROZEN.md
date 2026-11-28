# Thompson Closed-Loop Kit — Examination Spec v0.1 (FROZEN 2026-11-27)

Status: FROZEN by me on 2026-11-27 at 20:19 CST — I approved the D-1
bars as written, the D-2 scope exclusions, and D-3 (Thompson receives
the full write-up privately before the LinkedIn verdict post;
D-3's 48-hour window was later removed — see the amendment under
Decisions).
Kit clone commit: a8c56c1bbadfac3e08ef9fd0420dd33bb128035f.
Examination environment: a virtual machine, Python 3.12.3, PyYAML 6.0.1.
No bar may be changed after a run starts; amendments require a new version.

## Origin of the obligation

My public commitment (LinkedIn, 2026-11-24, on my post "Maintenance Is
Model-Keeping"): "send it, tell me what it claims to fix, and I will run it
against the issues in the post and publish what it does — either way, with the
record attached." Thompson delivered on 2026-11-27 (anchor-demo link); I
acknowledged the same day. The candidate artifact is the Closed Loop kit
(github.com/rj45Thompson/closed-loop-kit, MIT), described on the delivery
page as: "The closed loop tests the requirements an AI agent acts on, then
holds them to the code and the tests it writes."

## Claims under test (the kit's own words, from its README)

- C1 — Checks that can fail: "every statement of the covered code is broken
  on purpose, every way the tool knows, and a test must notice each break,
  namely the test of the requirement that owns that code. What no test
  notices, what no requirement owns and what only the owner can decide are
  all counted, so 'is it done?' becomes a number that has to reach zero."
- C2 — Provenance with refusal: every requirement in a draft "must quote at
  least two words of a sentence it cites, or be marked INFERRED with the
  reason"; a requirement that "cites nothing, cites a sentence that is not
  in the text, quotes words the sentence lacks, or is inferred with no real
  reason, is refused and nothing is written."
- C3 — Stranger reproducibility: `install.py` proves itself; `prove` "runs
  every selftest and the whole loop on the examples" and "ends in one
  result"; the no-clone `try` "must end HOLDS". On Python + PyYAML alone,
  "the Python example and every selftest that needs nothing else run", and
  anything not run is named, never counted as passed.
- C4 — Contradiction surfacing: `ask` raises questions from "two statements
  that cannot both hold (a number that changed, a rule and its negation)".
- C5 — Fail-closed reporting: "Exit 1 means a hole of yours is open"; a
  selftest that "exits 0 having checked nothing is named and is not a pass".

## Conceded limits (NOT under test — the author states them himself)

- The loop cannot tell a wrong requirement from a right one; tests defend
  the reading they were written from.
- On the author's one end-to-end A/B, the loop did not beat a plain agent
  asking good questions and cost more tokens/minutes.
- It has not been shown to save anything yet; token measurements so far go
  the other way.
- "It refutes, it never proves." A thin model can mislead; "closed" means
  closed against the breaks tried.

These concessions bound the verdict: the examination tests the narrow
claims C1–C5, not the headline hope.

## Scope

IN: the Python path only — example_py (wallet/store), grow/ask front door,
usecase_model checker, prove --quick and full prove insofar as it runs on
Python + PyYAML alone.
OUT (recorded as not examined, not as failed): the C#/.NET adapter and
example (no SDK installed for this examination), the GNN owner-proposal,
the ab_loop agent A/B harness, the fly-through visualisation, other
anchor-demo projects (u2ue, Blueprint View, knowledge engine, games).

## Tests and bars (set before any run)

- T1 (C3, stranger test): from a fresh clone, using only the README's
  instructions, Python 3.10+ and PyYAML: run the quick install/proof path.
  BAR: completes and ends in the documented single result (HOLDS / one
  result line) with every not-run item named; no undocumented step,
  file edit, or guess required. Any undocumented step needed = FAIL,
  named in the record.
- T2 (C1, mutation honesty): in a COPY of example_py, plant 5 breaks in
  code owned by requirements that have tests, one at a time, running the
  loop after each. BAR: each break is reported caught by the owning
  requirement's test, or listed as a survivor with a stated reason.
  Then plant 1 break where no test observes the effect. BAR: it is
  counted as an open hole (survivor listed / exit 1). If the report reads
  clean on the unobserved break, C1 FAILS.
- T3 (C2, provenance refusal): feed `grow` a draft containing (a) a
  requirement citing a sentence number not in the text, (b) a requirement
  quoting words its cited sentence does not contain, (c) an INFERRED
  requirement with an empty reason. BAR: all three refused, nothing
  written. Any one accepted = C2 FAILS in part, named which.
- T4 (C4, contradiction): build a small model whose text contains two
  statements that cannot both hold (e.g. the brief's "the display holds
  eight digits" plus a later sentence "the display holds twelve digits").
  BAR: grow/ask surfaces the conflict as a question without being told
  where it is. Not surfaced = C4 FAILS.
- T5 (C5, fail-closed): corrupt a copy of the example model to violate one
  of the 19 model rules. BAR: the checker/run refuses with a nonzero exit
  and a named violation. A pass, a silent skip, or a success narrative =
  C5 FAILS.

## Record

Every command, its full output, tool versions, and the clone's commit hash
are logged to ~/workspace/thompson-harness/run-log/ as the run proceeds.
Planted faults are made only in copies; the clone stays pristine
(verifiable by git status).

## Verdict language

Per claim: HOLDS / HOLDS IN PART / DOES NOT HOLD / CANNOT BE ESTABLISHED,
each tied to the test(s) above. Overall write-up publishes the bars beside
the results, either way, per the commitment.

## Decisions I recorded at the freeze

- D-1: I approved the bars as written (the spec froze on approval; no
  run before the freeze).
- D-2: I approved the scope exclusions (.NET, GNN, A/B harness out).
- D-3: before the LinkedIn verdict post, I send Thompson the full
  write-up privately with a 48-hour window to respond; his reply, if
  any, is noted in the post — a courtesy, not a veto; the commitment
  to publish either way stands.
  AMENDMENT (2026-11-27, after the runs, before delivery): the
  48-hour window is removed. A deadline on a courtesy reads as a
  demand; the author receives the write-up first with no clock on
  him, and corrections are welcome at any time, before or after
  posting, made in the open and credited. No bar or verdict in this
  spec is affected.
