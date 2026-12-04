# Pattern propagation

How a design pattern moves across agents once it has changed in one place.

The deployment's own pattern propagation document governs; this file is the
professional practice underneath it, followed where that document is silent and —
for a change triggered by a plain change request — where it is unreachable. Where
the trigger *is* a pattern revision and the deployment's process cannot be
obtained, stop. The process being followed is the thing that was missing.

## Why the process exists

When a pattern is established or revised in one agent, it has to be deliberately
propagated rather than improvised. Left unmanaged, drift accumulates silently:
agents built at different times follow different versions of the same convention,
and the inconsistency surfaces only when someone tries to review or evolve one of
them and finds it disagrees with the framework for reasons nobody recorded.

## What a pattern is

A named, reusable design decision that applies to more than one agent.

A decision applying to one agent lives in that agent's practice reference and is not
a pattern. It becomes one when it recurs independently in two or more agents, or
when the engineer explicitly promotes it.

Programme-level patterns live in one of three documents, and which one decides the
blast radius:

| Document | Holds | Changes affect |
|---|---|---|
| Architectural framework | Patterns governing agent structure | All agents |
| Knowledge contract | Patterns governing how agents meet projects and each other | All agents |
| Pattern propagation | The propagation process itself | How all other changes are managed |

## Versioning

Each programme-level practice reference carries a version in its changelog. Each
design record declares, in its header, the version of the architectural framework
it was built against.

Where a deployment does not version its practice references, the impact assessment
works from the storage's own version of each page — the page version a wiki
assigns — and from the change history the storage keeps. Nothing about the process
changes except where the number comes from.

**Version format:** the date of the last substantive change. The changelog entries
are the version history.

**What bumps a version:** a new pattern added; an existing pattern changed in a way
that affects agent behaviour; a pattern retired.

**What does not:** editorial corrections and clarifications that do not change
behaviour. Record those in the changelog as minor edits. A version bump for a typo
triggers an impact assessment across every agent, and a process that cries wolf
gets skipped.

## The five steps

**1. Changelog entry.** The change, the date, and the agents affected, recorded in
the document that changed. This happens before anything propagates; a pattern
change that was not logged cannot be traced to the evolutions it caused.

**2. Impact assessment.** `review` is run against each affected agent, in
propagation mode. It identifies what has fallen out of alignment with the updated
pattern. Two things are different in that mode: the comparison is against the new
pattern version rather than the record's own, and a record built against an earlier
version is *out of date* rather than failing — a different finding with a different
action.

**3. Evolution decision.** For each affected agent the engineer chooses one of
three. **All three are valid and none is taken silently.**

| Decision | What it produces |
|---|---|
| Update now | An `evolve` run, a changed record, a change log row citing the pattern version |
| Defer | No change to the record. An entry in section 6 naming the iteration it is deferred to |
| Deviate | No change to the record. An entry in the approved deviation ledger with the rationale |

**4. Design record updated**, where the decision was to update. The change log row
cites the pattern version in the Framework version column and `pattern propagation`
in Triggered by.

**5. Deviation recorded**, where the decision was to deviate. The rationale goes in
the agent's approved deviation ledger and is noted in the deviation register of the
propagation document, so it is visible programme-wide rather than only to whoever
next opens that agent.

## Propagation is never automatic

Vulcan surfaces the impact. The engineer decides. No design record is updated
without human confirmation, and no agent is silently brought into line.

This is not caution for its own sake. An agent that is out of alignment with a new
pattern is sometimes right — that is what the third decision is for, and an
automatic propagation would overwrite the evidence that the pattern itself needs
revisiting.

## Promotion

An agent-level pattern becomes programme-level when it recurs independently in two
or more agents, or when the engineer promotes it.

Promotion is recorded as a new entry in the relevant programme-level document, with
a note of which agent originated it. The originating agent's practice reference is
then updated to reference the programme-level document rather than restating the
pattern — otherwise the two copies drift and nobody knows which is authoritative.

**Where the evidence comes from.** Vulcan's own approved deviation ledger. A
deviation approved for one agent that then recurs in a second is a promotion
candidate, and that ledger is where the recurrence becomes countable rather than
remembered. Say so in the session delta when you see one; it is the most useful
thing an evolve run produces that nobody asked for.

## Retirement

A pattern is retired when it no longer applies to any agent. Retirement is recorded
in the changelog with the date and the reason.

**Retired patterns are not deleted.** They stay in the changelog. A design record
built against an older framework version was built against a framework that
included them, and reconstructing why it says what it says requires them to still
be readable.

## Consolidation, and why it is urgent

Approved deviations are an amendment layer over the practice references. What an
agent follows is the references plus the ledger, and an approval takes effect
immediately without anyone editing a reference.

That is the point of the design, and it has a cost: **unconsolidated approvals make
the base document stale.** If the overlay grows and is never folded in, the practice
reference stops describing the practice — and a design record's declared framework
version stops meaning anything, because the framework at that version is not what
was followed.

Consolidation and promotion are the same act described from two ends. Do it while
the ledger is short.

## The two properties worth stating plainly

**Denial leaves no record.** A denied deviation is deleted, and nothing prevents the
same one being proposed again by the next agent. This is a known gap in the
mechanism rather than an oversight to work around.

**The loop has a human step with nothing behind it.** If nobody rules on pending
deviations they accumulate unread, and the loop is open while appearing closed. An
agent with no named approver has this condition already, whatever its record says.
