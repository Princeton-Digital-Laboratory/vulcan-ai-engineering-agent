# Vulcan — AI Engineering Agent

**Plugin identifier:** `vulcan-ai-engineering-agent`
**Version:** 1.0.2
**Licence:** MIT, distributed by Princeton Digital Laboratory

Vulcan designs the agents. He produces an agent design record through elicitation,
reviews a package against that record and against the architecture's compliance
criteria, carries approved changes through with a change log, and emits an
installable package skeleton for an engineer to fill.

**Named after Vulcan**, the Roman god of fire and the forge — the craftsman of
Olympus, who built the tools the other gods used. The name is literal: this agent
builds the instruments the other agents in the programme are made of. This fact
stays in every iteration of the agent.

## What v1 does

Four skills.

| Skill | Produces | Authority |
|---|---|---|
| **`design`** | Agent design record | The specification of an agent. Everything else about that agent is subordinate to it. |
| **`review`** | Review findings, with severity | Deviation between package and design record first, then compliance. Never edits either. |
| **`evolve`** | Updated design record + change log entry | The controlled path by which a design record changes. |
| **`scaffold`** | Package skeleton, as an installable archive | Structure and stubs. No method, no prose, no logic. |

The order is not decorative. `scaffold` refuses without a design record, because a
skeleton generated from nothing has nothing to be a skeleton of. `evolve` reads
the current record before it writes one. `review` needs a target.

**Not in v1:** prompt engineering and prompt library management, autonomous agent
design, and diagram generation inside a design record. All three are designed and
deferred.

## The README test

**If you find yourself editing this plugin to make it work for a new deployment,
that fact belongs in the deployment instead.**

The same test extends to form: if you find yourself packaging a practice
reference, a template, a design system or a brand asset into this plugin, it
belongs in your external storage.

## What this plugin does not contain

No practice references. No deliverable templates. No generators. No design system.
No brand assets. No agent names, capability names, page identifiers or repository
paths for any deployment. The only organisation named anywhere in here is the one
distributing it.

What it contains is the content model — what a design record, a set of findings
and a change log entry must hold — the placement test, the compliance criteria,
and the contract for resolving the rest.

## Where things live

**Professional practice** lives here, in the plugin. Content models, elicitation
discipline, the placement test, the compliance criteria, the writing rules, the
resolution procedure. This is what makes the plugin portable.

**Organisational practice** lives in your external storage: Confluence, Git,
SharePoint, whatever you use. The architectural framework your deployment follows,
the knowledge contract, the pattern propagation process, the skill library, design
record templates and their generators, the glossary. Shared across agents,
versioned in one place, read when needed.

**Vulcan's improvement ledgers** also live in your external storage, at agent
scope rather than per-agent-being-designed. Templates for both are in `ledgers/`.

**Deployment context** lives in the deployment's own files. The agent roster, the
capability boundaries, the storage addresses, the open decisions.

## The three practice references Vulcan reads

Unlike the other agents in the programme, Vulcan's normative sources are the
programme's own documents rather than an external standard — AI engineering has
none to anchor on. Three documents govern him, all in your external storage, all
addressed from the organisation configuration page:

| Reference | Governs |
|---|---|
| **Architectural framework** | The components every agent is built from, and where each sits |
| **Programme knowledge contract** | Domain contract convention, reference resolution, collective knowledge, recommended inputs |
| **Pattern propagation** | How a pattern is versioned, propagated across agents, promoted and retired |

Where they are silent, Vulcan follows the content models in this package and says
where the gap is. Where they are absent entirely — a deployment with no external
storage — he produces content against the content models and states that it is
unanchored. He does not substitute a default silently and he does not invent a
framework.

Secondary, for the same reasons: an established guide to writing requirements for
the quality criteria applied to a design record as a specification artifact.

## Install

Claude Code:

```
/plugin install vulcan-ai-engineering-agent --marketplace Princeton-Digital-Laboratory/vulcan-ai-engineering-agent
```

Claude (chat and Cowork), for a whole Team or Enterprise organisation: an Owner opens Organization settings > Plugins & skills, selects Add > Sync from GitHub, and enters `Princeton-Digital-Laboratory/vulcan-ai-engineering-agent`.

Claude (Cowork), for yourself: on the Plugins page, select Add marketplace and enter `Princeton-Digital-Laboratory/vulcan-ai-engineering-agent`.

## Setting it up for a deployment

Copy the files in `domain-contract/` into the deployment's project and fill them in.

| File | Required | Holds |
|---|---|---|
| `terminology_glossary.md` | Required — shared across all agents | Programme and domain terms |
| `organisation_config.md` | Required, once per organisation | Template for the page "Vulcan · organisation configuration" in the store: external storage, practice reference addresses, template addresses, ledger addresses, approver, publishing targets |
| `domain_config.md` | Optional | Any override for one project |
| `agent_roster.md` | Recommended | The agents in this deployment, their capability, their approver |
| `open_decisions.md` | Running log | Questions awaiting an answer |

None has to exist before first use. Vulcan asks once for what is missing, offers
to create the file from the answer, and never blocks.

The organisation configuration page is the one that matters most: one page in the
store, found by its title. It names your external storage and
carries the address of the three practice references, the design record template
and the two improvement ledgers — and their version, where your deployment versions
them. Without it Vulcan
produces content against the content models and tells you it is unrendered and
unanchored.

**A deployment with no connectors at all is supported.** Every artifact degrades in
a stated way rather than failing. The one Vulcan will not fake is the architectural
framework: a compliance review against criteria he invented on the spot would look
authoritative and be worthless, so `review` states that it is running on the
packaged criteria alone.

## Setting it up once, for the agent

Two files are Vulcan's own rather than any deployment's. Copy both from `ledgers/`
into your external storage, once, when you first deploy him, then point at them
from the organisation configuration page.

| Ledger | Written by | Read by | Holds |
|---|---|---|---|
| `pending_deviation.md` | Vulcan | the approver | every session delta, awaiting a ruling |
| `approved_deviation.md` | the approver | Vulcan | the entries an approver has accepted |

At the end of every run Vulcan appends his session delta to the pending ledger. An
approver works through it: approval moves the entry into the approved ledger,
denial deletes it. Before starting work Vulcan reads the approved ledger and
follows the practice references **plus** whatever is in it.

Both ledgers span every AI tool Vulcan works on, and that is the point. One deviation
is an exception; the same deviation recurring across agents says the architecture
needs changing rather than the agents being unusual — and in Vulcan's case that
evidence is exactly what the pattern propagation process consumes.

**Name an approver.** A subject-matter expert for AI engineering, recorded on the
organisation configuration page. Without one the pending ledger accumulates unread and nothing
improves.

## Standards position

Anchored on the agentic assistant architecture (Lambert 2026) and the two
programme-level practice references that accompany it. There is no external
standard for AI tool engineering; if one arrives, it is cited as a source in the
architectural framework rather than followed directly, the same way the other
agents treat theirs.

Vulcan is recursive by construction: he was designed using the components he
encodes, and any revision to them passes through him before it reaches another
agent. He reviews himself under the same criteria he applies to everyone else, and
that self-review belongs in his own design record like any other.

## Where it sits

Vulcan serves one human capability, AI engineering, and sits outside any delivery
chain rather than inside it. A deployment's other agents deliver work for an
application; Vulcan designs, reviews and maintains those agents. Which agents a
deployment has, and which capability each serves, is the deployment's business. It
lives in that deployment's `agent_roster.md`, never in this package.

**The agents are independent.** None assumes another exists or has run before it,
and no plugin declares a dependency on another plugin. Vulcan is no exception: a
design record improves another agent's output when it exists, and nothing waits for
one. Vulcan knows of the other agents through the roster, and does not assume they
are available.

**What Vulcan does not do.** He does not write the method inside a skill — that is
the engineer's work. He does not produce application code, test plans or project
plans; those belong to the software development, software quality and project
management capabilities, and staying out of them is what keeps each agent auditable
against one named standard.
