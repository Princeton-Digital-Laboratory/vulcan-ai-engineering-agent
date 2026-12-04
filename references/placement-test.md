# The placement test

One boundary matters more than any other in an agentic assistant: what ships
inside the package, and what the deployment supplies. Every skill in this plugin
applies this test — `design` when deciding where something a user described
belongs, `review` when judging whether an existing package got it right,
`scaffold` when deciding what a skeleton may contain.

## Three questions, asked in order

**1. Would this be true for a different organisation doing the same professional
work?**

Then it is professional practice and belongs in the package. That a deliverable
register needs acceptance criteria two people would agree on is true of project
management, not of one company.

**2. Would this be the same across every project inside one organisation?**

Then it is organisational practice and belongs in the external storage. That an
organisation renders its governing documents as wiki pages in a particular section
order is true of the organisation and false of the profession.

**3. Otherwise it belongs to the project.**

## The two corollaries

**The README test.** If you find yourself editing the agent to make it work for a
new application, that fact belongs in the application's project.

**Its extension.** If you find yourself packaging a template, a design system or a
brand asset into the agent, it belongs in the external storage.

The second is easy to violate without noticing, because a template feels like part
of the tool. It is the organisation's rendering of the tool's output, and an
organisation that cannot change it without a software release does not own its own
documents.

## Five containers

The test says which side of the boundary something falls on. Five containers hold
the result.

| Container | Holds | Test |
|---|---|---|
| Package manifest and README | What is true of the agent across every skill it has or will have: its capability, its standards position, its identity | Would a second skill need this too? |
| Skill definition | One named unit of behaviour: its trigger, its output, its out-of-scope boundary, its workflow | Is this true only while this skill runs? |
| Skill reference documents | Practice the skill consults rather than executes: content models, scales, writing rules, the resolution procedure | Would putting this in the skill body bury the workflow? |
| External storage | Organisational practice, the deliverables, the glossary, the two improvement ledgers | Is this owned by the organisation or accumulated through use? |
| Project files | The context one project supplies | Is this true of one project only? |

## Applying it in a design session

Most of the work is question 1 versus question 2, and the failure is almost always
in the same direction: something that feels like method turns out to be one
organisation's method.

Three tells that you are looking at organisational practice wearing professional
clothes:

- **It names a tool, a platform or a format.** "The design record is a wiki page"
  is a rendering decision. "A design record states what the agent decides and what
  it defers" is practice.
- **It carries a number the profession does not fix.** A threshold, a cadence, a
  band. If a different organisation would reasonably choose a different number,
  the number belongs outside and the requirement to have one belongs inside.
- **It would embarrass you in someone else's deployment.** An organisation's
  approval chain, its role titles, its space keys.

And one tell in the other direction, because over-externalising is a failure too:

- **A deployment that omitted it would produce a worse artifact rather than a
  differently-shaped one.** That is professional practice and it belongs in the
  package. Discipline that a deployment can quietly drop is discipline the tool no
  longer has.

## What the test does not decide

Where an agent's practice reference sits is already settled — the external
storage, always, because the point of it is that the business edits it without a
software release. Do not re-derive that per agent. The test decides the contents
of a package, not the architecture's fixed positions.
