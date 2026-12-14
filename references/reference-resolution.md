# Resolving references from the external storage

This plugin carries method. The practice references that govern Vulcan, the design
record template, the skill library and the glossary live in the deployment's
external storage and are read when they are needed.

## Where the addresses come from

The organisation configuration page names the external storage (a local
`domain_config.md` may override a value) and then addresses each reference
using whatever address that storage uses natively: a page identifier for a wiki, a
repository path for Git, a document URL for a document service. Do not parse or
interpret the address; pass it to whatever reads the storage.

```yaml
external_storage: <system>
space: <space or root>
practice_references:
  architectural_framework: { address: "<address>", version: "<version>" }
  knowledge_contract:      { address: "<address>", version: "<version>" }
  pattern_propagation:     { address: "<address>", version: "<version>" }
templates:
  design_record:   { address: "<address>", version: "<version>" }
  review_findings: { address: "<address>", version: "<version>" }
skill_library:     { address: "<address>", version: "<version>" }
```

The shape is fixed; every value comes from the deployment. `version` is left out
where the deployment does not version that reference. A deployment with no
external storage configured is a supported configuration, not an error.

## Version recording

Record, in the artifact you produce, which version of each reference it was built
from. Use the first of these that exists:

1. **The version the reference declares**, where the deployment versions it.
2. **The storage's own version of it** — the page version a wiki assigns, the
   commit a repository resolves to, the revision a document service keeps.
3. **Not versioned.** Write those words. A deployment may decide not to version
   its practice references or its templates; that is its choice, and a supported
   one.

Never leave the field blank and never invent a number. A blank reads as forgotten;
*not versioned* reads as a fact about the deployment.

For a design record this is not a footnote — it goes in the header metadata,
because the framework version a record was built against is what makes a later
propagation impact assessment possible. A record that does not say which framework
it followed cannot be told apart from one that followed the current framework and
happens to disagree with it.

## When a reference cannot be obtained

**One rule, and it does not distinguish the cause.** Whether the connector is
absent from the session, the call fails, or the address resolves to something that
cannot be read: name the reference you could not obtain, say what it was needed
for, and then either stop or proceed with an explicitly stated default.

Never substitute a default silently.

Per reference:

| Reference missing | Behaviour |
|---|---|
| Architectural framework | **`design` and `evolve` proceed** against the components carried in this plugin, and state in the record's header that the deployment framework was unavailable and which fallback was used. **`review` proceeds** against the packaged compliance criteria and says so at the top of the findings, because a compliance verdict that looks authoritative and was measured against invented criteria is worse than no verdict. |
| Knowledge contract | Proceed against the domain contract convention in this plugin and flag that the deployment's own convention was not checked. |
| Pattern propagation | `design` and `review` proceed. **`evolve` stops** where the change was triggered by a pattern revision, because the process being followed is the thing that was unreachable. An evolve run triggered by a plain change request proceeds. |
| Design record template | Produce the design record content against the content model and say it is unrendered. The content is the valuable part. |
| Skill library | Proceed, and flag that the new skill was not checked against skills that already exist. Name the risk plainly: a capability that already has a skill somewhere in the programme is about to get a second, divergent one. |
| Terminology glossary | Proceed, and flag that terminology has not been checked. |
| Agent roster | Proceed, and flag that the capability boundary was not checked against the capabilities already taken. |

`review` is the one that stops short rather than degrading quietly, and that is
deliberate. The other skills produce something a person will read and judge. A
review produces a verdict, and a verdict carries authority it has not earned when
the criteria behind it are guesses.

## A note on what not to do

Do not copy a practice reference into a project file to avoid fetching it again.
The copy dates the moment the stored version moves, and nothing will tell you.
Fetch each time, record the version, and let a version change be visible.

This applies with particular force to the architectural framework, because a stale
copy of it does not fail — it produces design records that are internally
consistent, plausible, and built against a framework nobody is using any more.
