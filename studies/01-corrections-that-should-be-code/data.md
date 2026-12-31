# Data: 54 standing corrections, generalized and classified

Every rule below is a standing correction given to a production agent system and kept in a persistent rules file. Each has been generalized to remove business content. The generalization preserves the shape of the rule, which is all the classification depends on: nothing in the analysis requires knowing what the forbidden character is, or which category is out of scope.

Two rules are withheld entirely rather than generalized, because even their shape is disclosive. They are counted in the totals. One is classified CODE, one PARTIAL.

Classes are defined in the [study](README.md).

| # | Generalized rule | Class | Mechanism |
|---|---|---|---|
| 01 | Every reply must begin with a fixed prefix string | CODE | string |
| 02 | An internal report must contain no calls to action and must not assert positions on the reader's behalf | PARTIAL | string + judgment |
| 03 | A summary must state its conclusion in the title and opening, not build to it | INSTRUCTION | rhetoric |
| 04 | A recurring report leads with a fixed number of highlighted items, each covering four named fields | PARTIAL | structure + judgment |
| 05 | Data returned by a downstream agent is checked for internal consistency before use | PARTIAL | consistency + judgment |
| 06 | A specific tool must not be used for a specific purpose | CODE | action gate |
| 07 | Status updates to one reader must be very short, lead with figures, report outcomes not process | PARTIAL | structure + judgment |
| 08 | Outward email stays in a formal register; several named conversational phrasings are banned | PARTIAL | string + judgment |
| 09 | Preparation for a live call is points and facts, never a script to read from | PARTIAL | structure + judgment |
| 10 | Change only what the request named; do not generalize to untouched parts; archive superseded versions | PARTIAL | scope + judgment |
| 11 | Before any outreach draft, a duplicate check runs across five named tables | CODE | ordering |
| 12 | Outward drafts state the request only; reasoning goes to the internal reader | PARTIAL | length + judgment |
| 13 | Drafts use one paragraph per line, no hard wrapping | CODE | format |
| 14 | Two named categories are out of scope and excluded from all lists | CODE | field filter |
| 15 | A named category is out of scope and excluded from all lists | CODE | field filter |
| 16 | Multi-step work proceeds one step at a time without jumping between steps | INSTRUCTION | process judgment |
| 17 | List building passes five gates in cheapest-first order; no candidate reaches gate N without clearing N-1 | CODE | ordering |
| 18 | Any figure given to the reader states whether it was measured or generated, its source, and where it is weak | PARTIAL | required field + judgment |
| 19 | A nudge follow-up uses a four-part structure; fabricated deadlines are forbidden | INSTRUCTION | rhetoric |
| 20 | A follow-up recaps the counterparty's own work in at most one sentence, never enumerated | PARTIAL | length + judgment |
| 21 | A follow-up asks at most one question, answerable in one sentence | PARTIAL | count + judgment |
| 22 | Contact discovery uses four named channels in cost order; which applies is set by a property of the target, not preference | CODE | ordering |
| 23 | The paid step always runs last; anything a free field can eliminate is eliminated before spending | CODE | ordering |
| 24 | Style rules for writing long-form fiction | INSTRUCTION | rhetoric |
| 25 | One outreach line uses a fixed framing, benchmarked against one specific previously-sent message | PARTIAL | template + judgment |
| 26 | One named criterion is always the first screen applied; other factors are inputs, not substitutes | INSTRUCTION | priority |
| 27 | Candidates at a later maturity stage are contacted before earlier-stage ones | CODE | sort order |
| 28 | Candidate selection applies five hard field-level gates plus bonus factors; failures are deferred, not eliminated | CODE | field threshold |
| 29 | When proposing meeting times, leave one hour clear before and after every existing calendar entry | CODE | arithmetic |
| 30 | Once a meeting is booked, a report covering six named sections is owed before it | CODE | trigger assertion |
| 31 | Never send email. Create drafts only. Two explicitly gated exceptions | CODE | action gate |
| 32 | Never use em-dashes or en-dashes | CODE | string |
| 33 | A research output covers one subject thoroughly rather than several shallowly | PARTIAL | count + judgment |
| 34 | A named attribute no longer carries a scoring penalty; supersedes all prior rules that penalized it | CODE | score function |
| 35 | Deliver results in the conversation, not as files | CODE | action gate |
| 36 | A default dialogue posture plus several on-demand modes selected by trigger words | PARTIAL | trigger + judgment |
| 37 | On receiving a meeting transcript, update two named documents | CODE | trigger assertion |
| 38 | Offer video-call slots; do not volunteer a phone number | CODE | string |
| 39 | *(withheld)* | CODE | sort order + field filter |
| 40 | Every question drafted for the user to ask upward carries their current practice, never a bare open question | INSTRUCTION | rhetoric |
| 41 | When referring an opportunity onward, phrase it so replies return to the user, not as a promise already made | PARTIAL | string + judgment |
| 42 | Working replies in one language; outward deliverables in another | PARTIAL | detection + threshold |
| 43 | Restate the request before beginning work on it | PARTIAL | structure + judgment |
| 44 | Review every candidate; do not pre-filter by category, even a category the user dislikes | CODE | field filter |
| 45 | Nothing is delivered without evidence behind it and a self-review first | PARTIAL | required artifact + judgment |
| 46 | Give a genuine view and probing questions rather than agreement | INSTRUCTION | stance |
| 47 | Slides: one point each, low density, direct wording, every slide must contribute to the decision | PARTIAL | structure + judgment |
| 48 | Only one named candidate type is in scope by default; another is researched only when explicitly named | CODE | field filter |
| 49 | *(withheld)* | PARTIAL | field denylist + judgment |
| 50 | Before sending to any stored address, verify the address is actually published by the organization | CODE | action gate |
| 51 | Before adding or sending to a target, verify it is operating, at a real location, with a live site | CODE | action gate |
| 52 | Preferred templates and tone rules for five outreach segments | PARTIAL | template + judgment |
| 53 | Public positioning for one audience | INSTRUCTION | stance |
| 54 | Public positioning for a different audience | INSTRUCTION | stance |

## Totals

| Class | Count | Share |
|---|---|---|
| CODE | 24 | 44% |
| PARTIAL | 21 | 39% |
| INSTRUCTION | 9 | 17% |

## CODE, by mechanism

| Mechanism | Count | Rules |
|---|---|---|
| field filter / denylist | 6 | 14, 15, 28, 39, 44, 48 |
| ordering | 4 | 11, 17, 22, 23 |
| action gate | 5 | 06, 31, 35, 50, 51 |
| string / format | 4 | 01, 13, 32, 38 |
| trigger assertion | 2 | 30, 37 |
| sort order / score | 2 | 27, 34 |
| arithmetic | 1 | 29 |

Each rule is counted once, under its primary mechanism. Rule 39 also has a sort-order component and rule 28 a gating component; both are filed under the mechanism that does the most work. The column sums to 24.
