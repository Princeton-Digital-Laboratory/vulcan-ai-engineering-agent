# Package structure

The canonical layout of an agent package, the rule for each folder, and the stub
shapes.

## The tree

```
<identifier>/
  .claude-plugin/
    plugin.json          manifest — identifier, version, description, licence, author
  README.md              the agent's position; written in full, not stubbed
  LICENSE                the licence named in the design record
  references/            reference documents consulted by more than one skill
  skills/
    <skill-name>/
      SKILL.md           frontmatter + identity + purpose complete; workflow stubbed
      references/        reference documents consulted by this skill only
  domain-contract/
    README.md            what these files are and that they belong in the project
    organisation_config.md   template for the agent's organisation configuration page
    <the rest of the record's domain contract file set, as templates>
  ledgers/
    README.md            how an entry moves, and why these are not project files
    pending_deviation.md
    approved_deviation.md
```

Two folders exist in every package regardless of the agent: `domain-contract/` and
`ledgers/`. An agent without them cannot take project context and cannot improve,
and those are not optional properties.

## The rule for each folder

**`.claude-plugin/`** — the manifest and nothing else.

**`references/` at package level** — reference documents more than one skill
consults. A placement test, a resolution procedure, a set of writing rules, a
statement of the architectural components, a set of compliance criteria.

**`skills/<name>/references/`** — reference documents one skill consults. Content
models for that skill's deliverables, scales, skill-specific procedures.

The split is a judgment made per package, not a fixed list. Where only one skill
consults something, it belongs to that skill; a package-level folder full of
single-consumer files makes every skill read past material it does not need. Where
two skills consult it, it moves up — copying it into both is drift waiting to
happen.

**`domain-contract/`** — one template per file in the record's domain contract set,
plus a README. Every agent's set starts with `organisation_config.md`: the template for
the one page in the organisation's store, titled "‹Agent› · organisation
configuration", that the agent finds by its title and reads before anything else. It
carries every organisation address, the two ledgers' included. `domain_config.md`
holds project values and overrides only. These are copied out into a project by whoever deploys the agent;
they are never read from here at run time.

**`ledgers/`** — both improvement ledger templates plus a README. Copied into the
external storage once per deployment, not per project.

## What is never in the tree

| Never | Why | Criterion |
|---|---|---|
| Deliverable templates | The organisation's rendering of its own documents | C9 |
| Generators | They belong to the template | C9 |
| Design systems, brand assets, marks | Templates of the same class | C9 |
| A licensed glossary | Licensed per deployment, and shared across agents | C9 |
| Practice references | Edited by the business without a software release | 5.2 |
| Another package, or a reference to one | Agents are independent | 5.3 |
| Page identifiers, repository paths, space keys | Project facts | README test |
| Role names, approver names, thresholds | Project or organisational facts | README test |

A skeleton is the easiest place in the architecture to violate C9, because at
skeleton time a template feels like a helpful starting point. It is not: it is the
thing that stops the organisation changing its own documents without a release.

## Manifest

```json
{
  "name": "<identifier from the design record>",
  "version": "<version>",
  "description": "<the agent's position, in prose, within the format's character cap>",
  "author": { "name": "<from the record>" },
  "license": "<from the record>",
  "keywords": ["<capability>", "<deliverables>", "<standards anchor>"]
}
```

The description carries the agent's position and the README carries the rest.
Current packaging formats cap it at a few hundred characters; write prose that
makes sense in a list of packages rather than keywords with punctuation.

## README sections

Written in full. Every line comes from the design record and none of it is method.

| Section | From |
|---|---|
| Title, identifier, version, licence, distributor | Record header and section 1 |
| What the agent does, in two or three sentences | Section 1 |
| **The naming fact** | Section 1 — the item most often lost in this step |
| What this iteration ships, as a table of artifacts and their authority | Sections 2 and 4 |
| What is designed and not shipped, with the iteration | Section 4 |
| **The README test**, stated explicitly, with its extension to form | Architecture, required |
| What the package does not contain | Section 3 placement table |
| Where things live — professional practice, organisational practice, project context | Section 3 |
| Setting it up for a project — the domain contract file set as a table | Section 3 |
| Setting it up once for the agent — the two ledgers and the approver | Section 3 |
| Standards position | Section 3 practice reference |
| Where it sits — the other agents, the independence statement | Section 5 |

Three of these are required by the compliance criteria rather than by taste: the
README test (C8), the naming fact (C4), and the domain contract file set (C6 reads
on the configuration file that lists the ledger addresses).

## Skill stub

Complete, from the record: frontmatter, identity, purpose with the output table,
the out-of-scope line. Stubbed: everything the engineer has to think about.

```markdown
---
name: <skill name>
description: >
  <trigger phrases from the record's skill table, written as the conditions under
  which this skill is used. Complete — a skill that does not fire is a skill
  nobody discovers is empty.>
---

# <skill name>

## Identity

You are <name>, a <capability> assistant, named after <the naming fact from
section 1 of the design record>. Keep that fact; it is part of who this agent is.

## Purpose

<From the record's skill table.>

| Artifact | Authority |
|---|---|
| <output> | <what it governs> |

**Out of scope:** <the one-line exclusion from the record, with the capability
that owns the other side.>

## Standards position

«STUB — the body of knowledge from section 3 of the design record, how this skill
applies it, and the rule for where the deployment's practice reference is silent.»

## Before you start

«STUB — reading the approved deviation ledger, the project facts from the domain
contract, and reference resolution. Section 3 of the record lists the file set.»

## Prerequisites

«STUB — the inputs table. Section 5 of the record has the recommended inputs and
what happens when each is absent.»

## Workflow

«STUB — the numbered steps. This is the method and it is the engineer's to write.
Section 2 of the record says what this skill produces; nothing in the record says
how.»

## Rules

«STUB — the disciplines this skill enforces. Section 4 of the record carries the
decisions these should follow from.»

See `../../references/writing-rules.md` for register and phrasing.
```

The split matters. A stub pre-filled with a plausible workflow is this skill's
failure mode: the engineer edits it instead of writing it, and editing a plausible
draft produces a different agent from writing a considered one.

## Content model stub

One per deliverable named in the record.

```markdown
# <deliverable> — content model

«STUB — what this document must contain for the deliverable to be complete.»

## Conformance contract

«STUB — required where another skill reads this deliverable back. The elements
every template must contain and label consistently: section names and order,
table column orders, identifier formats. Section 3 of the design record says
whether this deliverable is read back.»

## <section 1 name>

«STUB — purpose, content, minimum content for completeness.»
```

Get the conformance contract heading in even when the body is a stub. It is the one
thing another skill depends on and the one thing an engineer filling in a content
model will not think to add.

## Placeholder marker

One marker, used consistently, so every stub can be found with a single search.
`«STUB — ...»` above; `«»` for an empty value in a domain contract template. Which
marker matters less than using exactly one.

A skeleton whose stubs are not visible ships an agent that looks finished.

## The archive

One file, `<identifier>-v<version>.plugin`, containing the tree under a single root
folder named for the identifier. Nothing above that root.

Ship it with a list of what the engineer has to write, in the order to write it:
content models first, then the skill workflows that consume them. That list is
worth more than the archive.
