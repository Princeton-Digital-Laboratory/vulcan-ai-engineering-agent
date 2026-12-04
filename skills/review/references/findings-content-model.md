# Review findings — content model

What a set of findings must contain. The deployment's template decides the
rendering; this is the content.

## Conformance contract

`evolve` reads findings back when a change is triggered by a review. It finds
things by heading and by column position.

1. **Five sections, in this order, with these names.**
2. **A header block** carrying the five metadata fields below.
3. **The findings table** with columns in the order: ID, Finding, Class, Criterion,
   Severity, Where, Recommended action, Owner.
4. **Finding IDs of the form `F-nn`**, stable within one review, cited by `evolve`
   in the change log's Triggered by column.

## Header

| Field | Holds |
|---|---|
| Agent reviewed | Name and package identifier |
| Artifacts reviewed | Package at version, design record at version — or which one was absent |
| Case | Both / package only / record only |
| Measured against | The version of the architectural framework and compliance criteria used — declared, else the storage's own, else *not versioned* — and whether they came from the deployment or from the package fallback |
| Date | |

**Case** and **Measured against** are the two fields a reader skips and should not.
A review run on packaged criteria because the framework was unreachable is a
different document from one run against the deployment's own, and the reader has
no way to tell unless it says.

## 1. Summary

Three or four sentences. What was reviewed, what case it was, and the finding
counts by severity.

Then the one sentence that decides whether the rest gets read: **the single most
consequential thing found.** Not a list. The one.

## 2. Deviation analysis

The result of the first pass: are the package and the design record the same agent.

| Item | Record | Package | Class |
|---|---|---|---|

One row per difference, across the eight items in
`references/deviation-analysis.md`. Class is drift, stale record, approved or
unexplained.

Where the classes cluster — most differences being drift in one direction — say so
in a line. Eight instances of the package running ahead of the record is one
problem, not eight.

**Where there is no design record**, this section is the reconstruction instead:
what the package implies about capability, identity, skills, deliverables,
placement, memory and domain contract, every statement marked as inferred, and the
decisions left explicitly empty.

## 3. Compliance

All nine criteria, all of them listed, including the ones that passed. A reader has
to be able to see that C6 was checked and passed, not infer it from silence.

| Criterion | Result | Evidence |
|---|---|---|

Result is pass, fail or unevidenced. Evidence is where you looked — a file, a
section, a table. "Not found" is evidence; "appears to be missing" is not.

Where both artifacts were reviewed, say which failed where. C1 passing in the
record and failing in the package is drift; C1 failing in both is a design defect.

## 4. Findings

| ID | Finding | Class | Criterion | Severity | Where | Recommended action | Owner |
|---|---|---|---|---|---|---|---|

- **Finding** — one sentence stating what is wrong. Not what should be done.
- **Class** — deviation class, or "compliance" where it came from the second pass.
- **Criterion** — C1–C9, or "—" for a finding outside the nine.
- **Severity** — blocking, material, minor, observation.
- **Where** — package path, or design record section.
- **Recommended action** — what to do, in one line.
- **Owner** — the engineer, the approver, or the practice reference owner. A
  finding with no owner is an observation dressed as a finding.

Order by severity, then by ID.

**Repeat findings.** Where prior findings for this agent are available and an item
is still open, say how long it has been open, in the Finding column. That number is
the most persuasive thing in the document and it costs one clause.

## 5. What was not measured

Every time, in full, and not softened.

The nine criteria are structural. None of them scores whether the agent produces
good work, and no instrument for that is currently operational in this programme.
A clean compliance result is not a quality verdict, and it will be read as one
unless this section says otherwise.

Also name anything specific this review could not check: a reference that could not
be obtained, an artifact that was absent, a criterion that came back unevidenced.

## Severity, one more time

It is about consequence, not effort. A one-line fix can be blocking and a week of
work can be minor. The scale and the per-criterion defaults are in
`../../references/compliance-criteria.md`; override one with a stated reason rather
than by feel.

## What findings are not

**Not a fix.** This skill does not edit what it reviewed. Findings are advisory,
`evolve` carries the accepted ones through, and the separation is what makes a
finding countable.

**Not a ranking of the engineer.** Write about the artifact. "The boundary is
absent from three skills" is a finding; anything about the person who wrote them
is not.

**Not exhaustive by default.** Say what you checked and what you did not. A review
presented as complete when it sampled is worse than one that says it sampled.
