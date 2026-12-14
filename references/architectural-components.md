# The seven components

Every agentic assistant is built from the same seven components. This file states
each as a requirement and says where it sits. `design` elicits against it,
`review` checks against it, `scaffold` gives each one a place in the skeleton.

## Why this is in the package and the framework is not

The deployment's architectural framework is its own adaptation: which components
it emphasises, what it adds, what it has decided to do differently, and the
changelog that records when each of those changed. That is organisational practice
and it lives in the external storage, edited by people without a software release.

What follows is the professional practice underneath it — the components
themselves, true of anyone doing this work rather than of one organisation. It is
carried here for the same reason a project-management agent carries content models
derived from a body of knowledge rather than shipping the body of knowledge.

**Where the deployment's framework speaks, it governs and this file yields.** Where
it is silent, follow this. Where it is unreachable, follow this and say so.

Two of the seven, naming and packaging, are conventions rather than necessities.
An organisation could choose differently without breaking anything. They are
marked.

---

## 1. Deliverable templates

*Content model in the package; rendered template in the external storage.*

Each agent produces named, structured documents. A deliverable splits in two.

**The content model lives in the package**: the sections, their purpose, the
minimum content required for the deliverable to be complete, and the discipline
the agent applies while eliciting and authoring it. This is what makes a package
portable.

**The rendered template lives in the external storage**, addressed from the
project's configuration. A template carries whatever generator renders it, and
brand assets travel with the template. Design systems for presentation
deliverables are templates of this class.

**The conformance contract.** A deliverable read back by another skill constrains
its own templates. The package states one contract — the elements every template
must contain and label consistently — so any conforming template can be
substituted without reconfiguring the reader. Templates comply with the contract;
readers are never retuned per template.

A template is not a form to fill in. It is a structuring discipline applied during
elicitation and authoring.

**What to elicit:** what each deliverable is called, what it must contain, which
of them are read back by another skill, and what the conformance contract is for
those.

## 2. Practice references

*In the external storage.*

Each agent has a practice reference: a human-authored document defining how a
standard, methodology or body of knowledge is applied in this deployment. It may
draw on external sources; it is not a transcript of them. The practice reference
is what the agent follows. The external source is cited for traceability, not for
authority.

Three properties make it work.

**It is written for a practitioner, not for the agent.** A person could follow it
with no agent involved. A practice reference with a section on where the agent
helps has made the agent part of the practice, which is the coupling it exists to
prevent. Tooling commentary belongs in the package README and the design record.

**It is edited by the business.** Behaviour changes by editing a document, not by
modifying a package.

**Where it is silent, the agent uses the practice it carries and flags the gap.**
It does not fall back to the source standard without human confirmation, because
the point of the practice reference is that the source has been adapted.

**What to elicit:** which body of knowledge the capability is anchored on, who
will author and own the practice reference, and whether it exists yet. An agent
designed without one is valid; the gap is recorded as open rather than hidden.

## 3. Skill library

*Each skill in the package; the library itself in the external storage.*

A skill is a reusable, named unit of agent behaviour. Every skill declares three
things.

- **Trigger.** The phrase or condition that activates it. Positive and specific. A
  skill does not activate on ambiguous intent; the agent asks.
- **Output.** What it produces and in what form. Named document types or explicit
  actions, never "a response".
- **Out-of-scope boundary.** What it explicitly does not do, as a one-line
  exclusion.

The third is most often omitted and does the most work, because it is what stops
an agent quietly expanding into an adjacent capability's territory.

**Programme-level skills.** Some skills are not specific to the agent that
introduces them. These carry a naming prefix so the catalogue stays unambiguous.

**Agents are independent.** No agent assumes another exists, and no package
declares a dependency on another package. An agent needing a programme-level skill
carries its own copy of the shared specification. This trades duplication against
coupling, deliberately: duplication is visible and repairable, a dependency
between two independently released packages is neither.

**What to elicit:** the named units of behaviour, and for each one the three
declarations. Push hardest on the boundary.

## 4. Shared memory model

*In the external storage.*

An agent's working surface — the session, the platform's project context, local
files — is scoped to one person and one session. It is not the agent's memory.
Knowledge that exists only there is lost when the session closes and invisible to
everyone else while it is open.

The memory mechanism is deliberate externalisation to an external storage
accessible across sessions, people and projects. The storage is a deployment
decision. What the architecture fixes is the set of artifacts that must live in it.

| Artifact | Scope | Purpose |
|---|---|---|
| Terminology glossary | Programme | Shared vocabulary; eliminates drift across agents and sessions |
| Practice reference | Per agent | The operating rules the agent follows |
| Design record | Per agent | The specification of the agent: how it works, what it decides, what it defers |
| `pending_deviation` ledger | Per agent | Every session delta, awaiting an approver's ruling |
| `approved_deviation` ledger | Per agent | The accepted entries, read by the agent at run time |
| Deliverable templates and generators | Per deployment | The rendered form each deliverable takes, and the code producing it |
| Design systems | Per deployment | Tokens, geometry, components and marks for presentation deliverables |
| Deliverables | Per agent, per project | The primary outputs; persistent, linkable, commentable |
| Open decisions log | Per agent, per project | Questions deferred, so nothing is silently dropped |

**Each agent declares which of these it produces and which it consumes.** That
declaration is part of its specification. An agent that does not externalise its
outputs produces knowledge that dies with the session — a design defect, not a
usage pattern.

**Artifacts are read from the storage when needed**, never copied into a package
at build time.

**The domain contract** is the defined file set through which a project supplies
its context. Three rules. None of the files must exist before first use: the agent
asks once for what is missing, offers to create the file from the answer, and
never blocks. The configuration matters most, because it carries the addresses
that make everything reachable; it is one organisation configuration page per agent
in the storage, found by its title and read first, and a project's configuration
file holds only project values and overrides. And the two ledgers are not project
files — they are addressed from the configuration and belong to the agent.

**What to elicit:** which artifacts this agent produces and consumes, what its
domain contract file set is, and where the two ledgers will live.

## 5. Naming and identity convention

*In the package. Convention rather than necessity.*

Every agent has a human first name, an explicit naming rationale, and a
biographical or historical fact about the name's origin. The fact is stated in the
design record and persists unchanged across all iterations.

The name is an identifier for the people who use the tool, and the persisting fact
can inform how they use it. It serves a second purpose: an agent redesigned
several times accumulates drift in what it is for, and a fixed identity gives each
iteration something to be consistent with.

**What to elicit:** the name, why it, and the fact. Do not accept a name without a
rationale — an unmotivated name is a label, and it will be changed by the next
person who does not like it.

## 6. Packaging and licensing

*In the package. Convention rather than necessity.*

An agent is distributed as a package containing a manifest, its skills and their
reference documents, its domain-contract file templates, a README and a licence.
It contains no deliverable templates, no generators, no design system, no brand
assets and no licensed glossary.

The conventions used here are an identifier of the form `name-capability-agent`,
an open licence, and a README stating the README test, the domain contract file
set and the identifier. **The absence rule is architectural; the identifier
pattern and the choice of licence are not.**

One mechanical constraint, worth knowing before writing a manifest: current
packaging formats cap the manifest description at a few hundred characters. The
README carries the rest.

**What to elicit:** the identifier, the licence, the distributor.

## 7. Evaluation methodology

*In the external storage, at programme level.*

How an agent is assessed: the compliance criteria, meaning what to check, and the
measurement instruments, meaning how to score.

The compliance criteria are structural and derive from the six components above.
They are in `references/compliance-criteria.md` and they are what `review` applies.

Measurement instruments are a different matter. Candidate sources exist for
scoring the content of what an agent produces. Where a model is used as a judge,
chance-corrected agreement against human raters, order swapping and multi-judge
voting with reported inter-judge agreement are required, because percentage
agreement alone is not interpretable. Scaffolding must be fixed or explicitly
declared, because harness and topology move results by margins that dwarf model
differences.

**No instrument is currently operational.** The compliance criteria are checked;
content quality is not scored. Say so in a design record rather than implying an
evaluation that does not exist.

**What to elicit:** whether the deployment has any scoring instrument, and if not,
record it as the open gap it is.

---

## The costs, stated so a design record can name them

Four, and the first three are structural rather than transitional.

**Drift between content model and template.** The package carries what a document
must contain; the storage carries the rendering. Nothing detects automatically
when a template stops satisfying its content model. The conformance contract is
the mitigation and a person checks it.

**Indirection.** A practitioner asking why a document came out a particular way
has five containers to look in rather than one. Version recording is what keeps
that tractable.

**An external storage that must exist and be maintained.** Someone owns the
practice references and keeps them current.

**An approver who must work the pending ledger.** The improvement loop has a human
step with no mechanism behind it. Unworked, entries accumulate and the loop is
open while appearing closed.

A design record that names none of these is optimistic rather than complete.
