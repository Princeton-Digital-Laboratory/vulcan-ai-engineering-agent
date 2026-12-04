# Elicitation

How to get a design out of an engineer who has a tool in their head and no
specification for it. The failure mode is not that they refuse to answer; it is
that they answer the question you asked instead of the one that decides the design.

## The order is load-bearing

Capability, then identity, then components, then placement, then iteration. Each
one constrains the next, and taking them out of order produces a record that has to
be rewritten.

The commonest mistake is starting from the skills. Someone arrives with "it should
be able to do X, Y and Z", and a session that begins there will produce a
three-skill agent spanning two capabilities, because nothing asked whether X and Z
are done by the same people.

## Ask first, propose second

Ask every question bare, with no answer attached. A question that arrives with a
proposal gets the proposal accepted, and then the record holds your design rather
than theirs.

Propose an answer only when one of three things is happening:

- **Indecisive.** The options are in view and the engineer will not choose. Lay out
  the two or three actually in play, with what each one costs, and propose one.
- **Confused.** The engineer is answering a different question from the one asked.
  Say what the question decides, give a worked example from an agent that already
  exists, and propose an answer in that shape.
- **Hasty.** The engineer wants the record done and is waving points through.
  Propose, so the point is not skipped, and say plainly that each proposal still
  needs a ruling.

Every proposal goes into the record marked **ASSUMED** and stays marked until the
engineer confirms it, changes it or rejects it. A record is not complete while an
ASSUMED mark remains. That is the whole difference between helping finish a record
and drafting one for them.

Some things are never proposed, whatever state the engineer is in. They are listed
at the end.

## Finding the capability

Three questions, and the third is the one that works:

1. Who does this work today?
2. What else do those same people do?
3. **If this person got promoted, what would they be promoted into?**

The third question finds the capability boundary faster than any amount of
describing the work, because a career ladder is a capability seen over time. Where
the answer is "a more senior version of the same thing", one capability. Where the
answer is "something else entirely", the boundary is where the change happens.

Two more tests when the answer is unclear:

**The criteria test.** Is there one set of criteria for good work here, or two? Two
bodies of practice have two definitions of a job well done, and one agent cannot be
audited against both.

**The approver test.** Who would rule on whether a departure from the practice was
acceptable? If two different people would have to agree, you have two capabilities.

## Pushing on the out-of-scope boundary

Engineers describe what a tool does readily and what it does not do almost never.
The boundary is the declaration that stops an agent expanding into an adjacent
capability, and it will not arrive unasked.

What works: name the adjacent capability and ask about the edge.

- "This produces a technical design. Does it produce the code?"
- "It plans the work. Does it say how the work is going, once it starts?"
- "It reviews a package. Does it fix what it finds?"

Each answer is a boundary line. Write it down as the exclusion, with the capability
that owns the other side.

What does not work: "what is out of scope?" It produces either silence or a list of
things nobody was going to build.

## Pushing on acceptance

For every deliverable, ask what has to be in it for the thing to be complete —
then ask how a second person would tell. A content model built from the first
answer alone describes what the engineer pictures. A content model that survives
the second question describes something checkable.

Where a deliverable is read back by another skill, ask which elements the reader
depends on. That list is the conformance contract, and an engineer who has not
thought about it will discover it later by breaking it.

## When the engineer has already built something

Read it first. Do not theorise about how the agent should be structured when the
actual package is available.

Then treat it as evidence of intent rather than as the design. What was built shows
what they meant; it does not show what they decided, because the decisions and the
rejected alternatives are exactly what a package does not record. Ask about those
directly: "you carried your own diagram skill rather than depending on the other
agent's — was that deliberate?" A yes is a decision for section 4. A no is a
finding.

Where the package and the emerging design disagree, say so plainly and let the
engineer decide which is right. Do not quietly write the record to match the code,
and do not quietly write it to match the architecture.

## When to stop asking

Two signals.

**The engineer starts deciding in the room.** Once they are choosing between
alternatives out loud rather than reporting what they already knew, the design
session is doing its job and the remaining questions are cheap.

**You are asking about the method rather than the tool.** "What should the
elicitation prose say" is past the boundary. The record specifies that a skill
produces a named deliverable to a content model; writing that prose is the
engineer's work and asking about it wastes a design session.

## What is never invented, and never proposed

An approver. A capability name the deployment does not use. A version number. A
threshold. A rejected alternative that was not actually in play.

Where something is missing, mark it missing. A record with four honest open
questions is worth more than one with four plausible answers, because the open
questions get closed and the plausible answers get believed.

A proposal marked ASSUMED is not an invention: it is visible, it is waiting for a
ruling, and nobody can believe it by accident. An unmarked plausible answer is the
thing this section forbids.
