# Compliance criteria

The structural criteria every agent is checked against. They derive from the seven
components and they are what `review` applies. `design` and `scaffold` use the
same list in the other direction: a design record that satisfies all nine is one
that will pass its own review.

Where the deployment's architectural framework states its own criteria, those
govern and these yield. Where the framework is unreachable, `review` runs on this
list and says so at the top of the findings.

## The nine

| # | Criterion | Source component |
|---|---|---|
| C1 | Every skill has a trigger, an output type and an out-of-scope boundary | 3 |
| C2 | The agent has a practice reference, or the gap is recorded as open | 2 |
| C3 | The practice reference describes the practice without reference to the agent | 2 |
| C4 | The agent has a name with a documented rationale and a persisting fact | 5 |
| C5 | The agent declares which shared memory artifacts it produces and consumes | 4 |
| C6 | The agent writes to a pending deviation ledger and reads an approved deviation ledger, both addressed from the project's configuration | 4 |
| C7 | A named approver exists for the capability | 4 |
| C8 | The README test is stated in the package README | 6 |
| C9 | No deliverable template, design system or brand asset is inside the package | 1, 6 |

Three of them are new relative to a first-generation agent and carry the
improvement loop: C6, C7, and the per-agent scope that lets the ledgers accumulate
across projects. An agent that fails C6 or C7 can still produce good documents; it
cannot improve, and it cannot answer what was permitted.

## Pass, fail, and the third thing

Each criterion resolves to one of three. The third is not a hedge — it is the
honest answer when the evidence is not in the artifact under review.

**Pass.** The evidence is present in the artifact.

**Fail.** The artifact contradicts the criterion, or the criterion applies and
nothing satisfies it.

**Unevidenced.** The criterion is about something outside the artifact under
review, and the artifact does not say. C7 against a package is the standard case:
whether an approver has been named is a fact about the deployment, and a package
cannot demonstrate it. Report it, name what would settle it, and do not convert it
into a fail.

The distinction matters because a review that reports everything it cannot see as
a failure is a review nobody reads twice.

## Severity

Findings carry a severity, and it is about consequence rather than effort.

| Severity | Means | Test |
|---|---|---|
| **Blocking** | The agent cannot be audited or cannot improve. Ship anyway and the defect compounds silently. | Does this break the chain from a document back to a named standard and a recorded permission? |
| **Material** | The agent works and something structural is wrong. It will cost more the later it is fixed. | Would a second deployment hit this, or a second agent copy it? |
| **Minor** | Real, local, cheap. | Is it fixed by editing one file and nothing else changes? |
| **Observation** | Not a defect. Worth the engineer knowing. | Would the engineer thank you for noticing, without being obliged to act? |

Default severities, to be overridden with a stated reason rather than by feel:

| Criterion | Default | Why |
|---|---|---|
| C1 — missing boundary | Material | A skill without a boundary expands into an adjacent capability, and nothing detects it |
| C1 — missing trigger or output | Material | The skill is unspecified, not merely undocumented |
| C2 | Material if open and recorded, Blocking if absent and unrecorded | A recorded gap is a decision; an unrecorded one is a thing nobody knows is missing |
| C3 | Material | The coupling it prevents is the one that defeats a hand-versus-agent comparison |
| C4 | Minor | Identity drift is real and slow |
| C5 | Material | An agent that does not declare its artifacts will quietly stop externalising one |
| C6 | Blocking | No improvement loop and no record of what was permitted |
| C7 | Blocking | The loop exists and nobody works it — worse than not having it, because it looks closed |
| C8 | Minor | The test is cheap to state and its absence predicts C9 failures |
| C9 | Blocking | A template inside a package means the organisation cannot change its own documents without a release |

## Two criteria that are commonly mis-scored

**C3 — the practice reference describes the practice without reference to the
agent.** The failure is not the word "agent" appearing. It is a section that
explains where the tool helps, or an instruction that only makes sense to
software. Test it by asking whether a practitioner with no tool could follow the
document to produce the deliverable. If the answer is yes, it passes, whatever
vocabulary it uses.

**C9 — no template, design system or brand asset inside the package.** A content
model is not a template. A statement of what a document must contain passes; a
rendered document with the organisation's section order, fonts or logo fails. When
it is genuinely unclear, the placement test settles it: would a different
organisation doing the same professional work want this unchanged?

## What these criteria do not measure

Whether the agent produces good work. Nothing on this list scores the content of a
single deliverable, and no instrument for that is currently operational in this
programme.

Say this in a review rather than letting a clean compliance result be read as a
quality verdict. An agent can satisfy all nine and produce weak documents, and the
criteria will not notice.
