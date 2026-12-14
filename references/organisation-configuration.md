# Organisation configuration

Every skill in this package starts here, before reading any other page.

## The page

One page in the organisation's store, titled "Vulcan · organisation configuration",
beside the other agents' configuration pages. It carries every organisation value
Vulcan needs: the store, the practice reference, the templates, the glossary, the two
improvement ledgers, the practice open decisions page, the approver, and any
organisation-wide default. Set once for the organisation; nobody in a project has to
configure anything.

## Finding it

1. Where a connector to the store exists, search it for the page by its title and
   read every value from it. Record the version you read, or *not versioned*.
2. A project's `domain_config.md`, where one exists, holds only project values (a
   repository, a project space, a publishing destination) and any organisation value
   this project overrides. Its value wins for that project only.
3. If the title is not found, use the address in `organisation_configuration` in
   `domain_config.md`, then ask.

## When it does not exist

Create it from `../domain-contract/organisation_config.md`, at the root of the
organisation's space, then fill it in: search the store for each page it addresses
and ask the practitioner to confirm what you found, then ask for the rest, one or two
at a time. Write each value on the page as you get it, and tell the practitioner.

Without a connector to the store, keep the same values in a local `domain_config.md`
for this session and show the practitioner the page to create.

## Where a value stays empty

Fall back as each skill's resolution rules say, and name the fallback in what you
produce. A missing page never blocks.
