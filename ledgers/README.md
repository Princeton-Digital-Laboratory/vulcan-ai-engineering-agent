# Improvement ledgers

These two files do not belong to any one agent Vulcan designs. They belong to
**Vulcan**, and they accumulate across every AI tool he designs, reviews, evolves
and scaffolds. They live in the deployment's external storage, not in a project
folder and not in this package, and their addresses are declared on the
organisation configuration page.

Copy both into the external storage once, when the agent is first deployed.

| Ledger | Written by | Read by | Holds |
|---|---|---|---|
| `pending_deviation.md` | Vulcan | the approver | every session delta, as an entry awaiting a ruling |
| `approved_deviation.md` | the approver | Vulcan | the entries an approver has accepted |

## How an entry moves

1. At the end of every run, Vulcan appends the session delta to
   **`pending_deviation.md`**.
2. The approver works through the pending entries. Approval **moves** the entry
   into `approved_deviation.md`. Denial **deletes** it.
3. Before starting work, Vulcan reads `approved_deviation.md` and treats it as an
   amendment layer over the three practice references. What he follows is the
   practice references plus the approved deviations.

Vulcan never reads `pending_deviation.md`. It exists for the approver.

## Why Vulcan's ledgers are worth more than anyone else's

Every agent's ledgers make the same argument: one deviation is an exception, the
same deviation recurring is evidence that the practice is wrong rather than that
the work is unusual. Vulcan's carry that argument one level up.

A deviation recurring across the agents Vulcan designs is evidence about the
**architecture**, not about any one agent. That is exactly the input the pattern
propagation process consumes — a pattern is promoted when it recurs independently
in two or more agents, and this ledger is where the recurrence becomes countable
rather than remembered.

So an approver working this ledger is doing two jobs. Ruling on what Vulcan was
permitted to do, and deciding when an architectural component needs changing.

## The approver

One named subject-matter expert for AI engineering. In an organisation with an AI
engineering ladder that is a senior practitioner on it. Where one person holds the
whole capability, the approver and the author of the entries are the same person:
the review is thinner and the record still holds, because what was permitted is
written down either way.

Without a named approver the pending ledger accumulates unread and the loop is
open while appearing closed.

## The recursion, stated once

Vulcan is subject to his own architecture. His design record is a design record
like any other, his package is reviewable under the same criteria, and his
deviations go through the same two files. There is no exemption for the agent that
writes the rules, and the day there is one, the rules have stopped being checkable.
