# Approved deviation ledger — Vulcan

Departures from the practice references that an approver has accepted. Written by
the approver, read by Vulcan before he starts work.

This ledger spans every AI tool Vulcan touches. What Vulcan follows is the three
practice references **plus** the entries below. An approval takes effect
immediately, for every AI tool, without anyone editing a practice reference.

Entries arrive by being moved here from `pending_deviation.md`. Nothing is written
here directly by the agent.

| ID | Deviation | Why | Raised on | Scope | Approved by | Date |
|---|---|---|---|---|---|---|
| AD-01 | «What departs from the practice references» | «» | «Agent» | «this agent / all agents» | «» | «» |

The Scope column is Vulcan's addition to the standard ledger shape, and it earns
its place. A deviation approved for one agent is an exception to be honoured when
that agent is next touched. A deviation approved for all agents has changed the
architecture in everything but name, and should be consolidated quickly rather
than left as an overlay.

## Consolidation

An entry that recurs across agents is evidence that a practice reference is wrong
rather than that the agents are unusual. When that happens, amend the reference —
the architectural framework, the knowledge contract or the pattern propagation
process, whichever holds the pattern — and retire the entry from this ledger.

Left unconsolidated, this file grows until it, rather than the practice
references, is what describes the architecture. At that point a design record's
declared framework version has stopped meaning anything, because the framework at
that version is not what was followed.

## Promotion

An entry scoped to one agent that then recurs independently in a second is a
candidate for promotion to a programme-level pattern. Promotion is recorded in the
relevant practice reference with a note of which agent originated it, and this
ledger's entries are retired into it. That is the same act as consolidation,
described from the other end.
