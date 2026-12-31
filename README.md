# agents in production

**A correction you have to give an agent twice is a defect in the system, not in the model.**

This is a working log of failures from AI agents that run unattended against a real commercial
workflow: web research, writing records into a CRM, and outbound email that actually sends.
Each entry takes one real failure, states the structural cause, and where possible ships a check
that makes the failure impossible instead of unlikely.

Most writing about agent reliability comes from people building agent frameworks. This is from the
other side of it. These agents spend money, write to customers, and have been wrong in ways that
cost something.

## First finding

I classified all 54 standing corrections currently in the agents' rules file by one question: could a
deterministic check have enforced this, instead of a sentence asking the model to remember it?

**24 of 54, or 44%, could. Nine, or 17%, genuinely could not.** The enforceable ones are about form,
membership, ordering and thresholds. The unenforceable ones are about rhetoric, priority and stance.

The part I did not expect: four of the enforceable rules are pure ordering, do A before B, and those
are the ones with known cost behind them. An ordering rule reads like a discipline problem, so it
gets written down more firmly instead of asserted, even though asserting it is the cheapest check in
the table.

The second finding came out of verifying the first. One rule adjusts a numeric scoring weight, and
the file it lives in currently states three incompatible versions of that weight at once, because
each revision was appended rather than applied. Prose does not support deletion, so a rules file
grows strata and the model resolves the conflict at read time, on every run.

[Read the study](studies/01-corrections-that-should-be-code/README.md)
[The 54 rules, generalized and classified](studies/01-corrections-that-should-be-code/data.md)

## Why checks instead of rules

Adding a line to a rules file asks the model to remember. A check does not ask. It fails the run.

The distinction matters because the failures that hurt are not the ones where the agent produces
obvious nonsense. They are the ones where a guard silently stops guarding: a deduplication pass
keyed on a field that turns out to be empty on older records, a type-mismatched comparison that
returns false instead of raising, an API call that quietly creates a new category value rather than
rejecting a typo. In all three the run completes, the logs look clean, and nothing surfaces until
something has already been sent.

So the question this repo asks of every failure is not "what should the agent have known" but
"what assertion would have stopped this".

## Layout

| | |
|---|---|
| `patterns/` | One file per failure pattern. The curated output of this repo. |
| `checks/` | Runnable guards. Where a pattern has a code answer, it lives here. |
| `log/` | Dated working notes. Cheap input, not all of it graduates. |
| `studies/` | Counted findings across many failures, rather than one at a time. |

## Entry format

Every pattern answers four questions, in this order:

1. **What failed.** The observable behaviour, specifically.
2. **Why it failed.** The structural cause. Not "the model got confused".
3. **What stops it.** The check, as code where code is possible.
4. **Did it hold.** What the check has caught since it shipped, or that it has not been tested yet.

The fourth question is the point. An untested check is a hypothesis.

## What is deliberately not here

No employer, client, colleague or vendor names. No database identifiers, credentials, endpoints or
schema coordinates. No commercial figures: no revenue, pipeline counts, conversion rates or send
volumes.

Every failure is written as a pattern, not as an incident. "A deduplication gap nearly sent a cold
email to an existing customer" is in scope. Which customer is not.

This is a constraint on the writing, not a disclaimer. A failure described at the level of the
pattern is more useful to a reader than the same failure described as an anecdote, because the
pattern is the part that transfers.

## Status

Started 2026-12-31. Entries are added in short sessions rather than in bursts, so commit frequency
is the honest signal here, not entry length.

## License

MIT, see [LICENSE](LICENSE).
