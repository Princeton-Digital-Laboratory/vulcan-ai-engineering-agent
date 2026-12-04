# Change log — content model

The final element of every design record. Written by `evolve`, never by `design`
except for the creating entry.

## The table

| Date | Version | Change | Framework version | Triggered by |
|---|---|---|---|---|

Column order is part of the design record's conformance contract. Do not reorder it
and do not add columns before the fifth.

**Date** — the date of the change, not of the session that proposed it.

**Version** — the design record's version after the change. Use whatever scheme the
deployment uses; be consistent within one record.

**Change** — what changed, in one or two sentences, in the past tense. Name the
sections. "Section 2 gained a fourth skill, `scaffold`. Section 4 records why it
was not in iteration 1" is a change entry. "Various improvements" is not.

**Framework version** — the version of the architectural framework the
record was built against **after** this change. Repeat it on every row even when it
did not move; a reader scanning the column wants to see where it changed without
inferring it from blanks.

**Triggered by** — one of: change request, review finding, pattern propagation.
Where it is a review finding, cite the finding ID: `review finding F-03`. Where it
is propagation, cite the pattern version: `pattern propagation 2026-09-23`.

That last column is the one people leave vague and it is the one doing work. A
change the engineer wanted stays true. A change the architecture forced becomes
obsolete the next time the pattern moves, and a reader needs to know which kind
they are looking at before deciding whether to trust it.

## The creating entry

The first row, written by `design`:

| Date | Version | Change | Framework version | Triggered by |
|---|---|---|---|---|
| 2026-09-22 | 0.1 | Record created. Capability, skills and iteration 1 scope defined. | 2026-09-23 | change request |

## What a good entry does

**States what was not touched, when the change could look wider than it was.** One
clause: "Sections 1, 3 and 5 unchanged." It is what lets a reader trust the rest of
the document without re-reading it.

**Names a reversal as a reversal.** "Section 4 reverses the iteration-1 decision to
defer diagram generation; what changed is that the deployment now has a diagram
format settled." Not "diagram generation added".

**Cites its evidence.** A finding ID, a pattern version, a changelog date. An entry
that says "following review" without saying which review has made itself
uncheckable.

**Does not explain the design.** The change log says what changed. Why the design is
what it is belongs in section 4, and an entry that starts arguing the case has put
the reasoning where nobody will look for it.

## What never happens to this table

**No entry is ever rewritten.** Including a wrong one. A correction is a new row
saying what the previous entry got wrong.

**No entry is ever deleted.** Including for a change that was later reversed. The
reversal is a new row; both stay.

**The log is never compressed.** Not when it gets long, not when several entries
touched the same section. The sequence is the value — three entries revisiting one
decision in eight months is information that a single merged entry destroys.

The reason is the same one that keeps rejected alternatives in section 4. What a
design used to be, and how often it changed, is evidence about the design. A clean
log is a log that has had its evidence removed.

## Where this log is not the record

Two things that look like they belong here and do not.

**Session deltas** go to the pending deviation ledger, not here. The change log
records what changed in the specification; the ledger records what happened in a
working session, including sessions that changed nothing.

**Deferrals and approved deviations** go to section 6 and to the approved deviation
ledger. Where a propagation impact assessment ended in "defer" or "record a
deviation", the correct output of that evolve run is no change to the record — so
there is no change log row, and the decision is recorded in the one place that
holds it. A change log row for a change that was not made is the one entry worse
than a vague one.
