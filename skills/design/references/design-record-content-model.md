# Design record — content model

What a design record must contain for the agent to be specified. This is the
content, not the rendering: the deployment's template decides whether it is a wiki
page, a document or markdown in a repository, and that template is resolved from the organisation configuration.

## Conformance contract

`review` and `evolve` read this document back. Both find things by heading and by
column position, so any conforming template must satisfy the following, and a
template that does is substitutable without retuning either skill.

1. **Six numbered top-level sections, in this order, with these names.** A template
   may add sections after section 6; it may not reorder, rename or omit these.
2. **A header block** carrying the six metadata fields below, each labelled.
3. **The skill table in section 2** with columns in the order: Skill, Trigger,
   Output, Out of scope.
4. **The placement table in section 3** with columns in the order: Item,
   Container, Why.
5. **The shared memory table in section 3** with columns in the order: Artifact,
   Scope, Produced or consumed.
6. **A change log** as the final element, with columns in the order: Date,
   Version, Change, Framework version, Triggered by.

Everything else is the template's business.

## Header

| Field | Holds |
|---|---|
| Level | Project |
| Programme | The programme this agent belongs to |
| Capability | The one capability this agent serves |
| Status | drafted / designed / in build / published / superseded |
| Date | Date of the current version |
| Built against | The version of the architectural framework, the knowledge contract, the pattern propagation process and the design record template — declared, else the storage's own, else *not versioned* |

The last field is the one that is skipped and the one that matters most later. A
record that does not say which framework version it followed cannot be told apart
from one that followed the current framework and happens to disagree with it —
and telling those apart is the whole of a propagation impact assessment.

## 1. What this agent is

What the agent does, in a short paragraph that names the work rather than the
technology. Who the human capability is, and what that capability's practitioners
are accountable for.

Then, in this order:

**Naming.** The name, why it, and the biographical or historical fact about its
origin. State that the fact persists across all iterations.

**Human capability served.** The capability, and an explicit statement of what
stays with the human: their judgment, their career definition, the decisions the
agent does not make.

**Distribution.** How the agent is packaged, under what licence, by whom.

**Minimum content:** the capability is named and is one capability. A name with a
rationale and a persisting fact. A statement of what stays with the human.

## 2. Scope and skills

The lifecycle or body of work the agent covers, and the part of it the agent does
not do.

Where the agent's scope spans more than one iteration, a short list of capability
areas with the iteration each is introduced in.

Then the skill table. Every skill declares three things and the table has a column
for each:

| Skill | Trigger | Output | Out of scope |
|---|---|---|---|

- **Trigger** — the phrase or condition that activates it. Positive and specific.
- **Output** — a named document type or an explicit action. Never "a response".
- **Out of scope** — a one-line exclusion naming what the skill does not do and,
  where it applies, which capability owns that instead.

Close the section with the agent's overall out-of-scope statement — the things no
skill in this agent does, each attributed to the capability that owns it.

**Minimum content:** every skill has all three declarations. The agent-level
exclusions name their owning capability.

## 3. Placement, references and memory

Three things that together say what is inside the package and what the deployment
supplies.

**Practice reference.** Which body of knowledge the capability is anchored on, who
authors and owns the deployment's practice reference, and whether it exists yet. An
agent designed before its practice reference is written is valid; record the gap
rather than implying a document that does not exist.

**Placement table.** Every content model, scale, rule, threshold, template, name
and address the design session raised, with its container and one line of reasoning.

| Item | Container | Why |
|---|---|---|

The five containers are: package manifest and README, skill definition, skill
reference documents, external storage, project files.

**Shared memory table.** What this agent produces and what it consumes.

| Artifact | Scope | Produced or consumed |
|---|---|---|

**Domain contract.** The file set through which a project supplies this agent's
context. It always includes the organisation configuration page, one per agent in the
organisation's store, found by its title and read first; `domain_config.md` holds
project values and overrides only. State which of the standard files apply and which additional ones this
agent declares. An additional file must not duplicate content the standard set
already covers.

**Improvement ledgers and approver.** Where the two ledgers live and who the named
approver for this capability is. Where no approver has been named, say so — it is
an open item, not a blank.

**Minimum content:** a placement table with every item from the session. Both
directions of the shared memory table. The domain contract file set. A statement
about the approver, even if that statement is that there is not one.

## 4. Decisions

**The decisions are the design.** This section carries the trade-offs and the
rejected alternatives, not a restatement of sections 1–3.

Each decision gets: what was decided, what was rejected, and why. A decision with
no rejected alternative was not a decision — either drop it or find the
alternative that was actually in play.

Then the iteration scope: what ships first, and what is deferred with the iteration
it is deferred to.

Then the costs: which of the architecture's four structural costs bite for this
agent, and what holds each one off.

**Minimum content:** every decision carries its rejected alternative. Deferrals name
an iteration. At least the costs that apply are named.

## 5. Position in the programme

Where this agent sits relative to the others, and what it does not assume.

**Independence.** State explicitly that the agent assumes no other agent exists or
has run before it, and that the package declares no dependency on another package.
Where the agent needs a capability another agent introduced, say that it carries
its own copy of the shared specification and name which.

**Recommended inputs.** What improves this agent's output when it exists, and what
the agent does when it is absent. Every row needs the second half; a recommended
input with no absent-behaviour is a dependency that has not admitted it.

| Input | Source | When absent |
|---|---|---|

**Minimum content:** an independence statement. A recommended inputs table where
every row says what happens when the input is missing.

## 6. Open questions

What is not decided, with enough detail that someone else could close it. Each one
names what it blocks.

An open question is a decision identified and not yet taken. Write it that way. Do
not apologise for it and do not pad it into a paragraph.

**Minimum content:** each question names what it blocks. Anything that outlives
this session also goes to the deployment's `open_decisions.md`.

## Change log

Final element. Written by `evolve`, never by `design` except for the creating
entry.

| Date | Version | Change | Framework version | Triggered by |
|---|---|---|---|---|

**Triggered by** is one of: change request, pattern propagation, review finding.
That column is what lets a later reader tell a change the engineer wanted from a
change the architecture forced.

## What a complete record is not

It is not long. A record that restates the architectural framework has copied a
document that already exists and will go stale against it. Reference the framework
by version and say what is true of **this agent**.

It is not the method. No elicitation prose, no prompt text, no logic. The record
says a skill produces a named deliverable to a stated content model; the engineer
writes what makes that happen.
