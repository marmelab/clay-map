# 9. Knowledge capital

> **TL;DR** — The code holds most of what the team knows about the product. Everything else in the repository says what the code cannot.
>
> - **Code first:** it states the business rules more completely and precisely than any document. Validated code is kept and reworked, not regenerated from a specification.
> - **What completes it:** decisions, behavior tests, short documentation, validation accounts, results of experiments and tests, and the agentic harness.
> - **Which source wins:** decisions say what the product should do, behavior tests check it, code states exactly what it does. When they disagree, the owner of the zone settles it, not the agent.
> - **Small by design:** never repeat the code in a document, and replace outdated text instead of adding to it.
> - **Protected tests:** an agent never changes a behavior test to make it pass. A change of rule shows as drift, without an approval step.
> - **Handing over:** validations outlive their author, so a replacement does not start over. A new owner explains back only the deep zones and those that change.

Documentation drifts from the code, grows until nobody reads it, and nobody knows which source tells the truth (see [Diagnosis](01-diagnosis.md#nobody-understands-the-code)). Yet a team needs reliable knowledge to change a zone, fix an incident or welcome a new member. This chapter says where that knowledge lives, what to trust, and how someone else can take over.

## What the repository holds

**The code is the largest part of the knowledge capital.** It states the business rules completely, down to the edge cases, with a precision that no document reaches. Most rules are written nowhere else, and they do not need to be: a document as precise as the code would only duplicate it, then drift from it.

But the code does not say everything. It shows that a manager's own request skips the manager's approval, not whether anyone wanted that, nor why. The rest of the knowledge capital adds what the code leaves out:

| Source | What it adds to the code |
| --- | --- |
| **Decisions** | Why a rule exists, which alternatives were dismissed, and what follows from it. Answered [input requests](07-coordination.md#input-requests) are decisions too. |
| **Behavior tests** | Which behaviors are intended and must survive a change in the code. |
| **Documentation** | The need, the external constraints and the vocabulary. |
| **Validation accounts** | What a person understood and vouched for when [validating a zone](05-process.md#validating-a-zone), including what they knew and the repository did not. |
| **Results** | What experiments, user tests and acceptance taught, failures and gaps included. |
| **Agentic harness** | The context, rules, scripts and checks that keep agents from repeating past mistakes. |

All of it lives in the repository with the code, tagged on the zones it concerns (see [Built from the repository](06-comprehension-map.md#built-from-the-repository)). The Git history ties it together: it tells who decided or validated what, when, and on which state of the code. Maps, forecasts and briefings are computed from it, so nobody maintains them.

**Validated code is not disposable.** A V0 that nobody has validated can be thrown away, because it holds only the agent's assumptions. Once a zone is validated, its code holds rules that people have understood and settled, and that no document lists in full. Writing it again from the documentation would lose them. A zone that needs a deep technical overhaul is therefore reworked from its existing code (see [Ready state](05-process.md#ready-state)).

## Which source tells the truth

No single source does, because each one answers a different question:

- **Decisions** say what the product should do, and why. The most recent one wins.
- **Behavior tests** check that it does.
- **Code** states exactly what it does, in full detail.

Specifications and documentation help to read the other three. When they contradict a decision, the decision wins and the agent corrects the text.

A rule that appears only in the code needs no document of its own: most rules are in that case, and the owner meets them while reviewing the zone. The agent records a decision when someone changes a rule, or settles one that was in doubt.

**When decisions, tests and code disagree, the agent does not choose.** Suppose a decision says that a leave longer than five days goes to HR, while the code sends it there after three. The code may be wrong, or someone may have changed the rule without recording it. The agent flags the gap on the zone, and its owner settles it, with the Product Owner if no source gives the answer (see [Business decisions](05-process.md#alignment-work-zone-by-zone)).

When they all agree, it is not proof either: the same agents may have written all three from the same misunderstanding. This is why a zone is validated by a person who can explain it, and why some hypotheses are left to end users.

## Keeping it small

Agents can document everything, which is how documentation becomes unusable. Five rules limit it:

- **Never paraphrase the code.** To know exactly what a rule does, a person asks the agent, which reads the code and answers at the level of detail they need. The answer comes from the current code, and nobody has to maintain it.
- **Write down only what the code and the tests cannot say**: a reason, a constraint, a dismissed alternative. A decision names the rule in a sentence and explains it; the detail stays in the code. A choice that changes neither a rule nor a behavior, and that nobody would question later, needs no record.
- **Replace, do not add.** Documents describe the current state. When a decision is overturned, the agent rewrites it and gives the reason for the change. Git keeps the previous version.
- **Say each thing once.** Other documents link to it.
- **Clean up at validation.** When the agent compares the owner's account with the repository, it also flags the texts on that zone that have become wrong or useless. When a zone is removed, its documents go with it.

## Protecting behavior tests

Agents write both the code and the tests, so an agent facing a failing test can make it pass by changing the test. The rule it expressed disappears without anyone noticing.

The protection covers **behavior tests**: those linked to the decision they express. The agent makes that link when the zone is [validated](05-process.md#validating-a-zone). Before that, the zone is still *to validate*, and its tests are part of the review. The other tests belong to the developer, and agents can rewrite them freely.

- **An agent never changes a behavior test to make it pass.** If a technical change breaks one, the agent restores the behavior. If it cannot, it leaves the test as it is and reports the conflict as a question on the zone.
- **The expectation changes only with the rule.** A decision comes first, and the test follows. The agent can still adapt how a test runs, for instance after a button is renamed, as long as it checks the same thing.
- **Nobody approves the change beforehand.** It is pushed like any other, and shows as [drift](06-comprehension-map.md#validation-and-drift) on the functional map. The agent explains in plain words what the test expected before, what it expects now and which decision justifies it. The product engineer then keeps the validation or sends the zone back to *to validate*.

The Product Owner reviews the business decisions behind these changes at [acceptance](05-process.md#acceptance).

## Handing over a zone

Each map has a single owner, and that person may be absent or leave the project. A replacement keeps the project moving without starting over, because **a validation outlives its author**: it shows that someone understood the zone in a given state, and it holds until the zone changes.

**During an absence**, the replacement takes on the owner's work: they answer requests, read the drift and validate zones in their own name. These validations still count when the owner returns. The agent prepares a briefing on what was validated and decided in the meantime.

**When the owner changes for good**, existing validations hold too. But files can be passed on, and comprehension cannot. The new owner must explain a validated zone back in two cases:

- **The zone is deep.** Someone on the team must be able to answer for it during an incident. Deep zones go back to *to validate*, and the next scope decisions spread them over several cycles, the most critical first.
- **The zone changes.** It drifts, a dependency calls it into question, or the next scope will modify it. The new owner cannot judge a change to something they do not understand, so the zone goes back to *to validate* at that point.

The other zones stay validated, and the new owner discovers them when needed. The map flags those whose author has left, so that nobody mistakes them for zones the current team understands. Features already accepted stay active in production in every case.

The zones sent back use the same capacity as any [returning zone](08-progress-and-forecasting.md#at-the-checkpoint-how-much-to-take-next), so the forecast grows and the client is told why. If possible, the new owner explains these zones to the former one, who corrects: one conversation passes on more than the files alone.
