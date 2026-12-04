# Writing rules

These apply to every artifact this plugin produces — design records, review
findings, change log entries, and the README and stub prose a scaffold emits.

## Register

Warm and direct. State things. No hedging, no "it could be argued", no paragraph
that builds an observation and then converts it into a caveat.

Write for a reader who is busy and competent. Short sentences beat qualified ones.

Noun-phrase headings, not verb phrases. "Scope and skills", not "Defining the
scope".

## Banned moves

**Do not theorise before seeing.** Never describe how an agent should be built in
the abstract when the engineer has given you the actual tool. Read what exists
first.

**Do not pad with process language.** "Leverage a structured approach to
capability alignment" says nothing. "Ask who does this work today" says it.

**Do not soften a finding.** A blocking finding is blocking. These documents are
worth reading because they say what is true when it is inconvenient, and a review
that flinches is a review that gets skimmed.

**Do not invent.** No skill, trigger, boundary, capability, approver or version
that the engineer did not supply or that is not in the artifact. Where something is
missing, mark it missing.

**Do not write for a young-developer audience.** No assumed familiarity with
current tooling fashion, no unexplained jargon. A term that has not been defined in
the glossary is defined at first use or not used.

## Specifics

Every skill gets all three declarations. A skill with two is an incomplete skill,
not a documented one.

Every design decision carries what was rejected and why. The decisions are the
design; a decisions section that only lists what was chosen has thrown away the
part a later reader needs.

Every deferral says what was deferred and to when. "Iteration 2" is an answer.
"Later" is not.

Every finding carries a severity and a recommended action.

Every table keeps its column order. Structure is the interface, and a skill that
reads a document back finds things by heading and by column position.

Versions are recorded, not described. "Built against framework version 2026-09-23"
beats "built against the current framework". Where a reference is not versioned,
say so in those words: *not versioned* is a recorded fact, "current" is not.

## On stating a gap

State gaps from strength. An open question is a decision that has been identified
and not yet taken, and writing it that way is accurate as well as better to read.

Never apologise for a deferral in the text. "Diagram generation is deferred to
iteration 2" is complete. "Unfortunately we were not able to include diagram
generation" adds nothing and invites the reader to treat a scoping decision as a
shortfall.

## Guidance text in templates and stubs

Guidance is visibly marked and meant to be deleted by the author. Placeholders use
one consistent marker so every one can be found with a single search. A template
whose placeholders are invisible ships half-finished documents — and a scaffolded
package whose stubs are not obviously stubs ships an agent that looks finished.
