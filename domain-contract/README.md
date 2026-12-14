# Deployment file contract

Vulcan holds professional practice. These files hold the facts about one
deployment — which agents exist in it, which capabilities they serve, where its
external storage is and what lives there. They live in the deployment's project,
never in the plugin. None must exist before first use: ask once for what is
missing, offer to create the file from the answer, and never block.

The test: **if you find yourself editing the plugin to make it work for a new
deployment, that fact belongs in the deployment instead.**

Copy the files in this folder into the deployment's project and fill them in.

Four files. Vulcan's contract is shorter than the other agents' because his unit
of work is an agent rather than a project, and an agent has no calendar, no
stakeholder register and no risk appetite. What it has instead is a capability,
an approver and a place in a roster.

| File | Required | Holds |
|---|---|---|
| `terminology_glossary.md` | Required — shared across all agents | Programme and domain terms |
| `organisation_config.md` | Required, once per organisation | Template for the organisation configuration page in the store |
| `domain_config.md` | Optional | Project values and overrides only |
| `agent_roster.md` | Recommended | The agents in this deployment, their capability and their approver |
| `open_decisions.md` | Running log | Questions awaiting an answer |

## Shared across the programme

**`terminology_glossary.md`** — the correct-term authority. Shared with every
other agent in the deployment. Do not fork it, do not write a Vulcan-specific
copy. Terminology drift between capabilities is the failure this file exists to
prevent, and a per-agent copy reintroduces it.

Vulcan has one obligation to it the other agents do not: when a design session
settles a term that is new to the programme — a component name, a container name,
a skill prefix — that term goes into this file, not into the design record alone.

## Vulcan's own

**The organisation configuration page** (template: `organisation_config.md`), found in the store by its title and read first: the external storage and what lives in it: the address
— and, where the deployment versions them, the declared version — of the architectural framework, the knowledge contract and
the pattern propagation process; the address of the design record template and its
generator; the addresses of the two improvement ledgers; the named approver for AI
engineering; and the platform identifiers for publishing. This is what makes the
adapter concrete.

**`agent_roster.md`** — the agents available in this deployment, one line each on
what they produce, plus the capability each serves and the approver named for it.
No agent assumes another exists; this file is context, never a dependency. Vulcan
uses it for three things: to place a new agent's capability boundary against the
ones already taken, to find the design records of existing agents when a pattern
needs propagating, and to notice when a capability has an agent but no approver.

**`open_decisions.md`** — unresolved questions awaiting the engineer or the
approver. Add to it whenever an elicitation ends without an answer. This one is
Vulcan's own, not shared: each capability is staffed by different people, so their
open questions cannot be one shared set.

## What is not here

The two improvement ledgers. They are Vulcan's own, at agent scope, they live in
the external storage, and they accumulate across every AI tool he works on. Their
addresses go on the organisation configuration page. See `ledgers/`.

Nor the three practice references. Those are documents in the external storage,
authored and edited by people, addressed from the organisation configuration page. A practice
reference copied into a project file is a practice reference that has stopped
being shared.
