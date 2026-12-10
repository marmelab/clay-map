# 10. Open questions

Topics identified but not designed yet. Once a question is settled, it is removed from this page and folded into the relevant chapter.

## Data missing from the repository

The maps are computed from tags (see [Built from the repository](05-comprehension-map.md#built-from-the-repository)), but three pieces of data have no defined form yet:

- **The scope of a cycle.** The maps, the [capacity check](04-process.md#capacity-check) and the forecast all depend on it. Where is it written, and how does it keep track of what was trimmed along the way?
- **User hypotheses.** The map must show how many are pending and on which journeys (see [User testing](04-process.md#user-testing)). What tells them apart from other questions, and how is their result recorded?
- **The link between a behavior test and its decision.** [Protecting behavior tests](08-knowledge-capital.md#protecting-behavior-tests) relies on it, but does not say how it is recorded.

## Attention management

Explaining a zone back reveals the behaviors its owner did not mention (see [Validating a zone](04-process.md#validating-a-zone)). But a light zone needs no account, and a structural decision can hide there. How to check that an agent has not omitted one?

Does the default [urgency criterion](06-coordination.md#urgency) hold on real projects?

## Deliberate slowing down

[Human slowness is a feature](02-principles.md#principles), and several mechanisms already protect it: the [review depth](04-process.md#review-depth), [decision windows](06-coordination.md#protecting-attention), the [cooldown](04-process.md#cooldown) and the absence of [time tracking](07-progress-and-forecasting.md#no-time-tracking). Are they enough to give problems time to surface and solutions time to mature?

Does the Product Owner take the cooldown too, when a batch is waiting for acceptance? How many variants can the V0 offer before they saturate the Product Owner's attention?

## Impact propagation

Dependencies are computed from the import graph of the code, plus `@dependsOn` tags for those it cannot see (see [Built from the repository](05-comprehension-map.md#built-from-the-repository)). Still open: the import graph is noisy, since a shared low-level utility makes every zone depend on every other. Which modules should be ignored, and who decides? How to notice that a hidden dependency (shared data, events, external APIs) was never declared? When a zone changes, does the map flag only the zones that depend on it directly, or the whole chain?

## Prioritization and planning without a backlog

Priority is set per [comprehension cycle](04-process.md#comprehension-cycles), outside the map tools. Still open: how to split a large requirements document into cycles, knowing that the split is already a prioritization?

The maps cover only what has been drafted, yet the [forecast](07-progress-and-forecasting.md#for-the-client-how-many-cycles-remain) counts the features that are not. Where are these features listed, along with the evolutions and non-urgent bugs waiting for a scope decision? How to keep that list from becoming a second backlog?

## File tagging

What vocabulary for functional tags, and who owns it? How to tag files that cannot hold a comment (JSON, images, binaries)? How to tag a file that serves several features, shared code, configuration and generated files? How to detect missing or stale tags? How fine-grained must tags be for the drift measure to be useful without becoming noise?

Validating a technical zone currently writes a validation comment in every file of its directory, which gets heavy for a large zone. How to record it more lightly, while still marking the validated state?

## Drift since validation

The method sets no numeric threshold, and drift never cancels a validation: the owner decides (see [Converging](04-process.md#converging)). Still open: what makes a good summary of a change for the developer? How to tell a change that requires attention from a cosmetic one, when drift counts changed lines?

A functional validation holds while behavior tests and business rules are unchanged. What if those tests do not cover a behavior that changed?

## Explain-back

[Validating a zone](04-process.md#validating-a-zone) rests on the owner's account and the agent's comparison. How to keep the agent from being lenient, or from coaching the owner toward the expected answer? Is a spoken account better than a written one? When an outside specialist validates a zone, who confirms that it is in their field?

## Acceptance delay

[Acceptance](04-process.md#acceptance) runs one cycle behind, which protects the team's focus but makes the correction loop long. A gap in the work of cycle 1 is found during cycle 2, fixed in cycle 3 and accepted during cycle 4. With two-week cycles, the corrected feature reaches production about eight weeks after the work started. Meanwhile, the next V0 builds on features the client has not accepted yet, and may reject.

This delay weighs on the [ambition](02-principles.md#ambition) to deliver sooner and at lower cost. How to shorten the loop without interrupting the team? Should a rejection that affects the current scope reach the team at its next [decision window](06-coordination.md#protecting-attention), instead of the checkpoint? Can the Product Owner accept the riskiest features before the end of the cycle? How to limit the rework when a rejected feature already has others built on it?

## After the first release

The process describes building a product. It does not yet say how it runs once users are in production. Non-urgent bugs and small evolutions wait for the next scope decision, like any other topic. But how does a hotfix go through acceptance, when acceptance runs one cycle behind? How does actual usage feed scope decisions, and what happens to features nobody uses?

## Reliability of the knowledge capital

When decisions, tests and code agree, they may still share the same mistake. The method answers with human validation and user hypotheses (see [Which source tells the truth](08-knowledge-capital.md#which-source-tells-the-truth)). What role should external evidence and usage observations play as well?

## Handing over

When the owner of a map changes, validations hold, except for deep zones and zones that change (see [Handing over a zone](08-knowledge-capital.md#handing-over-a-zone)). Still open: is that enough? How many zones without a current owner's understanding can a project tolerate? Who answers for a deep zone in production before its new owner has validated it?

## Rewriting code

Validated code is reworked from the existing code, and a zone that is mostly rewritten must be validated again on both maps (see [Ready state](04-process.md#ready-state)). Still open: how to judge that a V0 is not worth keeping? When is a deep rework of validated code worth the risk? How to compare the behavior of the old and the new code, and spot the implicit rules that were lost?

## Production and deployment

Define explicit criteria for security, performance, observability, accessibility, compliance, migrations and go-live responsibility.

How to deploy technical changes that sit behind no flag (refactoring, migrations, dependency upgrades)? When to remove a flag once the feature is stable? How to handle a feature that depends on another one not yet active?

## Agent-specific security

The method covers vulnerabilities in generated code through the developer's validation, deep review and the adversarial pass. It does not yet address the breaches agents open themselves ([diagnosis](01-diagnosis.md#security-cannot-keep-pace)). How to protect agents from instructions hidden in the pages, issues and documents they read? How to check that every dependency they add exists and is trustworthy? Which permissions should an agent hold, and which actions require a human? How to keep up with automated attackers when reviews remain human?

## Training junior developers

The method makes comprehension the core of the work, which limits the learning loss of developers who delegate. It does not say where juniors fit ([diagnosis](01-diagnosis.md#the-value-of-software-engineering-disappears)). Can a junior hold the developer or product engineer role, and under what supervision? How does someone learn a craft they no longer practice by writing code? Which practices from the method (explain-back, cooldown, experiments) could serve as training?

## User testing triggers

A session is justified when enough user hypotheses are waiting, on journeys mature enough to be tested (see [User testing](04-process.md#user-testing)). How many hypotheses are enough? Which journeys to pick, and how to tell that they are mature?

## Progress and forecasting

Progress is measured by the validated weight of each map, and the forecast is a range of cycles (see [Progress and forecasting](07-progress-and-forecasting.md)). Still open: does splitting a zone distort the measure, since two small zones can weigh more than a large one? How reliable is the comparison used for scope not drafted yet, especially on a first project?

## Testing the founding diagnosis

In which contexts does code actually become cheap and human comprehension the limiting factor? Which integration, quality or production constraints limit this hypothesis?
