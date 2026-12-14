# Vulcan · organisation configuration

A template for one page in the organisation's store, titled "Vulcan · organisation configuration", beside the other agents' configuration pages. Set once for the organisation and read by Vulcan before anything else, in every project. A project's `domain_config.md` holds only project values and overrides. Vulcan creates the page from this template on first use and fills it in by asking.

## External storage

```yaml
external_storage: «confluence | git | sharepoint | drive | none»
space: «space key, repo, or site»
```

A deployment with no external storage is supported. Vulcan then produces content
against the content models and says that it is unrendered and unanchored.

## Practice references

The three documents that govern Vulcan. Human-authored, human-maintained, in the
external storage. Address each the way the storage addresses things natively.
Declare a version if your deployment versions its practice references, and leave
it out if it does not. Vulcan records the declared version, else the storage's own,
else *not versioned*, in every design record's header.

```yaml
practice_references:
  architectural_framework: { address: "«»", version: "«»" }
  knowledge_contract:      { address: "«»", version: "«»" }
  pattern_propagation:     { address: "«»", version: "«»" }
```

Where a deployment has only one of these, say so here rather than leaving a blank
address — a blank reads as "not yet filled in" and an absent one is a decision.

## Templates

```yaml
templates:
  design_record:    { address: "«»", version: "«»" }
  review_findings:  { address: "«»", version: "«»" }
```

`review_findings` is optional. Where it is absent, findings are published against
the content model in the plugin.

## Skill library

The programme's catalogue of what skills exist and where. Vulcan reads it before
designing a skill, so a capability that already has one is carried by copy rather
than invented again.

```yaml
skill_library: { address: "«»", version: "«»" }
```

## Improvement ledgers

Vulcan's own, not any one agent's. They live in the external storage and
accumulate across every AI tool he works on. Copy the templates in `ledgers/` into
the storage once, then point at them here.

```yaml
ledgers:
  pending_deviation:  { address: "«»" }
  approved_deviation: { address: "«»" }
approver: «named subject-matter expert for AI engineering»
```

Vulcan appends every session delta to `pending_deviation` and reads
`approved_deviation` before starting work. He never reads the pending ledger.

## Publishing targets

| What | Platform | Format | Address |
|---|---|---|---|
| Design records | «» | «page / .docx / .md» | «» |
| Review findings | «» | «» | «» |
| Scaffolded packages | «» | «archive / repository» | «» |

The Format column is what decides the adapter.

## Identifiers

| System | Identifier |
|---|---|
| Programme page or root | «» |
| Jira project key | «» |
| Git remote | «» |
| Package registry or distribution point | «» |
