# Agent roster — «Deployment name»

The agents available in this deployment. Context, never a dependency: no agent
assumes another exists or has run before it, and no package declares a dependency
on another package.

Vulcan reads this for three things. To place a new agent's capability boundary
against the ones already taken. To find the design records of existing agents when
a pattern has to be propagated. And to notice a capability that has an agent but
no named approver, which means its improvement loop is open while appearing
closed.

| Agent | Capability | Produces | Package identifier | Design record | Approver |
|---|---|---|---|---|---|
| «» | «» | «» | «» | «address» | «» |

## Capabilities with no agent

A capability that is staffed but has no agent is a candidate, not a gap. Record it
so a design session starts from what the deployment actually looks like.

| Capability | Staffed by | Why no agent yet |
|---|---|---|
| «» | «» | «» |

## The rule this file exists to hold

**One agent, one capability.** A capability is a distinct body of practice with
its own practitioners, its own criteria for good work and its own tools. A
capability becomes two only when it has become two bodies of practice; a change in
job titles is not that.

Two agents claiming the same capability is a finding. One agent spanning two is a
larger one, because it has no single standard to be audited against.
