# Research file template

Save each research result as one file at `Research/<area>/<topic>.md`, using this layout. Research is tied to one situation on one date. Write both down.

```markdown
# [Topic]

Researched: YYYY-MM-DD
Situation assumed: [the facts about us this answer depends on, and where they are recorded]

## Summary
[Two or three sentences with the main finding.]

## Options

### Option 1: [Name]
- Pros:
- Cons:
- Cost:
- Source: [link and the date you read it]
- Certainty: confirmed | assumption | recommendation

### Option 2: [Name]
- Pros:
- Cons:
- Cost:
- Source: [link and the date you read it]
- Certainty: confirmed | assumption | recommendation

## Recommendation
[What to do next, and what would change the recommendation.]

## What is uncertain
[Anything not confirmed, anything that depends on a rule that may change, and who or what could confirm it.]

## Follow-ups
- [Fact to add to state/facts.yaml, deadline to add, decision to open, or task to create. These are proposals until session close.]
```

Notes for the assistant:
- Prefer official and primary sources. Say when a source is a forum post or a commercial site.
- Do not present a recommendation as a confirmed fact.
- Do not give legal, tax, or medical advice as settled. Name the professional or official body that can confirm.

## Field notes

**Source.** Every option and finding must name its source: the link, plus the date you read it. Rules and fees change, so an old source is a lead to recheck, not settled advice. If the source is a forum post or a commercial site rather than an official one, say so in the line.

**Certainty.** Mark each option or finding with one of three labels, matching the schema in `state/README.md`:
- `confirmed`: you verified it against an official or primary source on the date given.
- `assumption`: it rests on a fact not yet verified, such as a household detail that still needs checking.
- `recommendation`: it is your judgment about what to do, not a fact. Never present a recommendation as confirmed.
