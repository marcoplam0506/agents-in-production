# Which corrections should have been code

I run a small set of agents in a commercial outbound function. They research companies, write records into a CRM, and send cold email on a daily schedule with no human reading each message before it goes. Over about eight months of that, I accumulated 54 standing corrections: rules I gave the agents, that stuck, and that now live in a persistent rules file the agents load every session.

I classified all 54 by a single question. **Could a deterministic check have enforced this, instead of a sentence asking the model to remember it?**

**24 of 54, or 44%, could. Nine, or 17%, genuinely could not.**

The [data is here](data.md): every rule generalized to remove business content, with its class and mechanism, so you can disagree with specific calls rather than with the summary.

## The classes

For each rule I asked whether I could write an assertion that fails, and whether two people writing that assertion independently would produce the same behavior.

- **CODE**: yes. The check passes or fails with no judgment in between.
- **PARTIAL**: a check can block some violations, or enforce a necessary precondition, but not the whole rule. Usually the rule has a form half and a judgment half.
- **INSTRUCTION**: no. Enforcing it means judging tone, proportion, priority, or emphasis.

## Where the line actually falls

I expected the split to be "form versus judgment." That turned out to be too coarse to be useful. The sharper version, read off the mechanism column:

| | |
|---|---|
| **Checkable** | form, membership, ordering, thresholds |
| **Not checkable** | rhetoric, priority, stance |

The test holds in both directions. Nothing in the INSTRUCTION bucket is about data, sequence, or format. All nine are about how to say something, what to rank first, or what posture to take. And nothing in the CODE bucket is about any of those three.

That is a more useful boundary than it sounds, because it is decidable in about five seconds per rule, without writing any code, by asking what category of thing the rule constrains.

## The part I did not expect

Four of the 24 enforceable rules are pure ordering: do A before B. They look like this:

- run the duplicate check across all five tables before writing any draft
- clear the cheap gates before the expensive ones
- the paid lookup runs last, after every free field has had its chance to eliminate the record

Two of those four exist because something already went wrong. The duplicate-check rule was written after an outreach draft was nearly sent to a company that was already a signed client. The spend-ordering rule was written after paid API credits went to records that a free field would have eliminated for nothing.

Here is what I think is interesting about that. **An ordering rule does not read like an engineering problem. It reads like a discipline problem.** "Remember to check for duplicates first" sounds like something you tell a careless junior, so the natural response is to write it down more firmly. That is exactly what I did, four times.

But ordering is the cheapest class of constraint in the entire table. You record that step A completed, and you assert that record exists before step B runs. There is no language model in the loop, no ambiguity, no threshold to tune. It is the kind of check you would write without thinking about it if the problem had arrived labeled as an engineering problem instead of as a lapse in attention.

So the failures that cost me the most were not judgment failures. They were ordering failures, which are mechanically trivial to prevent, and they were sitting in a file written in prose, asking a model to be careful.

One more detail in the same direction. One of the 54 rules adjusts a scoring system: it removes a penalty that a certain attribute used to carry. **That penalty was written as a number, minus 35 points, inside a prose document.** A numeric scoring term, living in English, being re-read and re-applied by a language model on every run. It had already been revised twice by the time I classified it. It is the most literal possible example of a rule that was always code and was never written as code.

## What this does not show

Three limits, in order of how much they should bother you.

**1. Survivorship. The denominator is unknown.** These 54 are the corrections that stuck, got written down, and survived. Corrections I gave once that never became a rule, and rules that were later deleted, are not in the sample. I cannot tell you what fraction of all corrections ever given are represented here, and that fraction is probably not flattering to the file.

The full population does exist, in the session transcripts. Mining those is the honest version of this study and I have not done it.

**2. PARTIAL is 39% of the sample, and it is where my judgment is doing the most work.** I classified my own rules, having written all of them, which means I know what I meant and also that I am the worst available auditor of what I meant. Someone else classifying the same 54 would move the PARTIAL boundary. The CODE count should be read as a floor: when a call was genuinely ambiguous I pushed it down, not up. Three rules I initially called CODE are in PARTIAL for exactly that reason.

**3. Expressible is not implemented.** This study asks only whether a deterministic check could express the rule. It does not ask whether the check exists, or whether it is any good.

## The next question

That third limit is the real one, and it is the obvious follow-up: **of the 24 rules that could be deterministic checks, how many actually are today?**

I know the answer is small. The send gate is real code and it does stop mail. The published-address check is real code. Most of the other 22 are still prose. I have not counted precisely, and I am not going to publish a number I have not measured.

The claim I will make now is narrower and I think it survives the limits above: **a form-shaped, membership-shaped, or order-shaped rule sitting in a rules file is a defect waiting to surface.** Not because the model is unreliable, but because that rule had a cheaper enforcement mechanism available and did not get it. The model was asked to remember something a machine could have refused to let it forget.
