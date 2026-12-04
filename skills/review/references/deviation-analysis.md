# Deviation analysis — package against design record

The first pass of a review. It answers one question: **are these two the same
agent?**

It comes first because the answer changes what a compliance failure means. Same
symptom, different repair — a package failing a criterion its record satisfies is
drift and the fix is in the package; a package failing a criterion its record also
fails is a design defect and fixing the package leaves it to recur.

## What you are comparing

Work these in order. Each one is cheap to check and the early ones explain the
later ones.

### 1. Identity

| Record says | Package says |
|---|---|
| Section 1 — name, rationale, persisting fact | README, manifest |

A renamed agent is rare and severe. A missing persisting fact in the package is the
common case: the record has it, the README dropped it, and the next iteration will
not know it was ever there.

### 2. Capability

| Record says | Package says |
|---|---|
| Header, section 1 | README position table, manifest description |

A package claiming a wider capability than its record is the most consequential
difference on this list. It means the agent has grown into territory nobody
designed, and there is no single standard to audit it against any more.

### 3. Package identifier and version

| Record says | Package says |
|---|---|
| Section 1, distribution | `plugin.json` name and version, README |

A mismatch here is usually harmless and always worth stating, because every other
reference to this agent uses one of the two.

### 4. Skills

The biggest source of real drift, and the one to spend time on.

| Record says | Package says |
|---|---|
| Section 2 skill table | One directory per skill, each `SKILL.md` frontmatter and body |

Check four things per skill, and check them in both directions:

- **Present in both.** A skill in the package and not the record is undesigned. A
  skill in the record and not the package is unbuilt — which may be a deferral, so
  check section 4's iteration scope before calling it a finding.
- **Trigger.** Does the package's `description` frontmatter actually cover the
  record's trigger? This is where silent drift lives: triggers get widened during
  implementation because something failed to fire, and nobody updates the record.
- **Output.** Does the skill produce the named deliverable the record specifies?
- **Boundary.** Does the package state the out-of-scope exclusion at all? An
  exclusion that exists in the record and not in the skill is not documentation
  drift. It is the boundary being absent where it has to operate.

### 5. Deliverables and content models

| Record says | Package says |
|---|---|
| Section 3, practice reference and placement | `references/` content model files |

Check that every deliverable named in the record has a content model in the
package, and that every content model in the package corresponds to a named
deliverable. A content model with no deliverable is usually a merge artifact; a
deliverable with no content model means the skill is improvising the shape of its
own output.

Where the record specifies a conformance contract, check the content model states
it. A contract in the record and not in the package is a contract nobody is holding.

### 6. Placement

| Record says | Package says |
|---|---|
| Section 3 placement table | The actual file tree |

Walk the package and check nothing is in it that the placement table put elsewhere.
This is where C9 failures are found: a template, a design system, a brand asset or
a licensed glossary that made it into the package because it felt like part of the
tool.

Then the reverse: something the table put in the package that is not there. Usually
it was never written.

### 7. Domain contract and ledgers

| Record says | Package says |
|---|---|
| Section 3, domain contract and ledgers | `domain-contract/` and `ledgers/` file sets |

Check the file sets match, and that the configuration file carries addresses for
both ledgers. An agent whose configuration has no ledger addresses cannot improve,
whatever its record says it does.

### 8. Deferrals

| Record says | Package says |
|---|---|
| Section 4, iteration scope | What is absent |

The last check, and it reclassifies findings from every earlier one. Something
absent from the package that the record deferred to a later iteration is not a
finding. It is the plan working.

## Classifying a difference

Four classes. Assign one to every difference; an unclassified difference is an
observation, not a finding.

| Class | Test | Repair |
|---|---|---|
| **Drift** | The package moved and the record did not | Update the record, or revert the package |
| **Stale record** | The record moved and the package did not, and it is not a recorded deferral | Build it, or defer it explicitly |
| **Approved** | It is in the approved deviation ledger | None. Cite the entry |
| **Unexplained** | Neither artifact accounts for it | Ask the engineer |

**Read the approved ledger before you classify anything.** An approved deviation
reported as drift is the fastest way to make a review worth ignoring.

**Do not resolve an unexplained difference by deciding which side is right.** An
engineer who edited a package for a reason they never wrote down still had the
reason. A review that invents a different one gets dismissed along with everything
else in it. Ask, and if there is no answer available, report it as unexplained and
say what question would settle it.

## Drift has a direction, and it is worth saying which

Package ahead of record: the tool learned something the specification does not
know. Common, usually benign, and the record is the thing to fix. It becomes
serious when the thing learned is a widened capability.

Record ahead of package: the design moved and nothing was built. Either a deferral
nobody recorded, or a decision that was made and forgotten. Check section 4 before
assuming the second.

Both moved, differently: the agent has been maintained from two ends by people who
were not talking. Say so directly. It is the finding most likely to recur, and the
repair is a process one rather than a file one.

## When there is no design record

The pass becomes a reconstruction. State what the package implies about each of the
eight items above, and mark every statement as inferred.

This is the most useful thing a review of an undocumented agent produces, and it is
worth doing carefully rather than quickly: it is the draft the `design` skill
starts from, and an inference written loosely here becomes a decision nobody
actually took.

Two rules for it.

**Infer what the package does, never why.** A package shows what was built. The
decisions and the rejected alternatives are exactly what it does not record, and
they are section 4 of the record that does not exist yet. Leave them empty and say
they have to be elicited.

**Report the absent record as a finding in its own right**, at Material, with the
action being a `design` session. Do not let a good reconstruction make the missing
record look handled.
