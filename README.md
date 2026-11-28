# Write-up to R.J. Thompson — the Closed Loop examination

Delivered privately to the author first, on 2026-11-27, as a courtesy:
he sees the full account before anything is posted, and corrections
are welcome at any time — there is no deadline on them. This
repository is private until the verdict is posted publicly, then it
goes public with it. The record it contains — spec, results, and
both run logs — is in the files alongside this one.

R.J. —

The run is done, and this is the full account before anything is
posted. You're seeing it first because you should: if I've got
something wrong, say so — whenever you find it — and I'll correct the
record and note your reply. There's no deadline on that. The verdict
isn't up for negotiation — the bars were frozen before anything ran —
but accuracy always is, and you know your kit better than I do.

What I promised: run the harness against the issues in my post, publish
what it does either way, with the record attached. What I tested was the
Closed Loop kit (commit a8c56c1b), Python path only — the C# adapter,
the GNN proposer, the A/B harness and the fly-through were out of
scope, recorded as not examined rather than failed.

I tested five claims, all in your README's own words, against bars
written down before the first run:

1. Checks that can fail — every statement broken, the owning
requirement's test must notice, the unnoticed counted to zero.
Baseline: your example closes, HOLDS. Five mutations planted in
tested code — a wallet that rejects its own maximum, one that can't
pay its exact balance, a payment that adds money, a sold-out line
that sells, stock that never counts down. All five were caught by
their owning requirements' tests, and the loop refused to grade
further: "the tests do not pass on the code as it is — no break's
verdict would mean anything." Then the one that matters most: a
statement added to stock() whose effect no test observes. It came
back LOOP BROKEN, exit 1, the survivor named to the line —
"self.last_stocked = None (claimed by no requirement)". The report
did not read clean over an unobserved effect. HOLDS.

2. Provenance — every requirement carries its sentence or its reason,
and the ungrounded are refused. Your shipped draft was accepted as
the control. Then, one at a time: a citation to a sentence that
doesn't exist (refused, D2 BAD_CITE), a quote of words the sentence
doesn't contain (refused, D4 QUOTE_ABSENT), an inferred requirement
with its reason emptied (refused, D1 NO_GROUND — "where does it
come from?"). Nothing written in any of the three. HOLDS.

3. Stranger reproducibility — from a fresh clone, your README alone,
the quick proof ended in the one documented result: 4 passed, none
failed, and the missing optional pieces named as not run rather
than counted. HOLDS, against the quick path as specified; the full
prove over both examples wasn't run, and the record says so.

4. Contradiction — a brief stating the display holds eight digits
and, two lines later, twelve, both drafted as requirements. The
conflict came back as the first of 12 questions, both statements
quoted with their line numbers: "Which is right, or what is the
rule?" Nobody pointed it there. HOLDS.

5. Fail-closed — a model with one step citing a requirement that
doesn't exist: exit 1, the hole named ("EPIC-1: step 1 carries
'W-99', which is not a requirement"). HOLDS.

Five claims, five holds — against the narrow claims you said you
could back. Your conceded limits stand exactly as you wrote them,
untested and unrefuted here: the loop can't tell a wrong requirement
from a right one (my contradiction test is consistent with that —
it surfaces the conflict; the owner decides), it hasn't been shown
to save time or tokens, and "closed" means closed against the
breaks tried. Those will run in the public post at the same size as
the verdicts.

Three honest notes about the examination itself, because the record
should carry them. First, the runs: the first test ran on a
virtual machine; after that, my tooling refused to execute
cloned third-party code even with my go-ahead, so I ran the
remaining tests myself, on my own hardware, following the frozen
spec command by command, with every output recorded. The bars never changed; the hands and the machine did, and
that's in the record rather than smoothed over. Second, packaging:
the mutation verdicts arrive as a Python traceback, not a report —
the reason and the catching tests are stated in full, but it's
unpolished, and a stranger less patient than me might read it as a
crash rather than a verdict. Third, a small one: on refused grow
runs, the sentence-numbering artifacts are still written before the
refusal; the model never is, which is what the claim promises, but
"nothing was written" is true of the model, not the folder.

The full record — spec, bars, every command and output, and these
verdicts — is attached. When I post the verdict on LinkedIn and reply
in the original thread, the record goes public with it. If you
answer, your answer gets noted; if you find an error — before or
after posting — it gets corrected in the open and the correction
credited to you.

You kept every failed experiment in a boneyard and published your
own negative result in your README. That's why this was worth
running. The kit did what its narrow claims say it does, on the
record, either way — and this time the record says it held.

— Tony
