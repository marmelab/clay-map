# 10. Open questions

Topics identified but not designed yet. Once a question is settled, it is removed from this page and folded into the relevant chapter.

## Map data model

Node types, relations, maturity dimensions, evidence level, traceability to tests, code and decisions; invalidation and recomputation rules.

## Attention management

How to check that an agent has not omitted a structural decision?

Settings of the [attention mechanisms](06-coordination.md#protecting-attention): which default cadence for decision windows, how many zones under review at once? Does the default urgency criterion hold on real projects? How does an agent tell a guess that is easy to correct from one that is not? How to keep the added latency from stalling sessions that need several participants?

## Deliberate slowing down

[Human slowness is a feature](02-principles.md#principles), but the method does not yet say how to build useful slowness in. Approving a plan for [what must last](04-process.md#framing) before it is built and the [cooldown](04-process.md#cooldown) that ends each cycle are first answers. How long should the cooldown last? Does the Product Owner take it too, and can an urgent matter interrupt it? Which mechanisms give problems time to surface and solutions time to mature: a delay between discovering a topic and deciding on it, going back over a validation before granting it, working without agent summaries on some topics? Where is slowing down worth it, and where is it mere waiting? How to keep it from reading as a bottleneck in the [forecast](07-progress-and-forecasting.md), and how to keep agents from pushing humans back toward their own pace? How to tell when a zone has been explored enough to be [validated](04-process.md#validating-a-zone)? How many variants can the V0 offer before they saturate the Product Owner's attention?

## Test validation

Behavior tests are protected by a rule given to agents and by the drift of the zone (see [Protecting behavior tests](08-knowledge-capital.md#protecting-behavior-tests)). Still open: how to tell a simple selector or UI change apart from a change in business expectation? How to catch a test weakened without any decision behind it?

## Comprehension effort

Tile area comes from the review depth, the zone's estimated effort on a coarse scale, so the geometry of the map stays stable (see [What a zone carries](05-comprehension-map.md#what-a-zone-carries)). Still open: are three levels enough to size a cycle and forecast its end? How to show the remaining effort of a zone without changing the geometry?

## Impact propagation

Dependencies are computed from the import graph of the code, plus `@dependsOn` tags for those it cannot see (see [Built from the repository](05-comprehension-map.md#built-from-the-repository)). Still open: the import graph is noisy, since a shared low-level utility makes every zone depend on every other. Which modules should be ignored, and who decides? How to make sure hidden dependencies (shared data, events, external APIs) get declared? How to represent invalidated validations and side effects along a chain?

## Prioritization and planning without a backlog

Priority is set per [comprehension cycle](04-process.md#comprehension-cycles), outside the map tools. Still open: how to split a large requirements document into cycles, knowing that the split is already a prioritization? What material feeds the scope decision, how to handle incidents and urgent matters within a cycle, and how to integrate cross-cutting work, purely technical or operational work, regulatory constraints, budget, deadlines and releases — without recreating a second backlog?

## File tagging

What vocabulary for functional tags, and who owns it? How to tag files that cannot hold a comment (JSON, images, binaries)? How to tag a file that serves several features, shared code, configuration and generated files? How to detect missing or stale tags, and should a commit without tags be refused? How fine-grained must tags be for the drift measure to be useful without becoming noise?

Validating a technical zone currently writes a validation comment in every file of its directory, which gets heavy for a large zone. Would one validation file per directory be lighter, with the commit that changes it as the marker of the validated state?

## Drift since validation

The method sets no numeric threshold: a functional validation holds while behavior tests and business rules are unchanged, and the developer decides on technical validations from an agent summary (see [Converging](04-process.md#converging)). Git computes the drift as the lines changed since the validation commit (see [Validation and drift](05-comprehension-map.md#validation-and-drift)). Still open: are changed lines a good enough measure, or should an agent's assessment weigh them? What makes a good summary of a change for the developer? How to tell a change that requires attention from a cosmetic one? What if behavior tests do not cover a behavior that changed?

## Explain-back

[Validating a zone](04-process.md#validating-a-zone) rests on the owner's account and the agent's comparison. How detailed must the account be at each review depth? How to keep the agent from being lenient, or from coaching the owner toward the expected answer? Is a spoken account better than a written one?

## After the first release

The process describes building a product. It does not yet say how it runs once users are in production. Where do non-urgent production bugs and small evolutions go, when the scope of a cycle cannot grow? How does a hotfix go through acceptance? How does actual usage feed scope decisions, and what happens to features nobody uses?

## Reliability of the knowledge capital

When decisions, tests and code agree, they may still share the same mistake (see [Which source tells the truth](08-knowledge-capital.md#which-source-tells-the-truth)). How to prevent artifacts generated by the same agents from reinforcing each other in an error? What role for external evidence and usage observations?

## Handing over

When the owner of a map changes, validations hold, except for deep zones and zones that change (see [Handing over a zone](08-knowledge-capital.md#handing-over-a-zone)). Still open: is that enough, or should a new owner also explain back a sample of the other zones? How many zones without a current owner's understanding can a project tolerate? How to size a cycle while a new owner discovers a large project? Who answers for a deep zone in production before its new owner has validated it?

## Rewriting code

An unvalidated V0 can be thrown away, but validated code holds rules written nowhere else (see [What the repository holds](08-knowledge-capital.md#what-the-repository-holds)). Still open: how to judge that a V0 is not worth keeping? When is a deep rework of validated code worth the risk? How to compare the behavior of the old and the new code, and spot the implicit rules that were lost?

## Production and deployment

Define explicit criteria for security, performance, observability, accessibility, compliance, migrations and go-live responsibility.

How to deploy technical changes that sit behind no flag (refactoring, migrations, dependency upgrades)? When to remove a flag once the feature is stable? How to handle a feature that depends on another one not yet active? How to size acceptance so that it fits in one cycle, and what to do when it does not?

## Agent-specific security

The method covers vulnerabilities in generated code through the developer's validation, deep review and the adversarial pass. It does not yet address the breaches agents open themselves ([diagnosis](01-diagnosis.md#security-cannot-keep-pace)). How to protect agents from instructions hidden in the pages, issues and documents they read? How to check that every dependency they add exists and is trustworthy? Which permissions should an agent hold, and which actions require a human? How to keep up with automated attackers when reviews remain human?

## Training junior developers

The method makes comprehension the core of the work, which limits the learning loss of developers who delegate. It does not say where juniors fit ([diagnosis](01-diagnosis.md#the-value-of-software-engineering-disappears)). Can a junior hold the developer or product engineer role, and under what supervision? How does someone learn a craft they no longer practice by writing code? Which practices from the method (explain-back, cooldown, experiments) could serve as training?

## User testing triggers and format

How many user hypotheses, on which journeys, justify a session? How to tell a user hypothesis from a question the Product Owner can settle? Which journeys to pick, at what maturity? How to turn feedback into validated decisions and tests?

Should the functional map show that a zone was tested with end users, for instance with a *user-tested* status? It would tell which validations rest on user evidence, but it comes after the owner's validation, and the maps deliberately stop there (see [Statuses](05-comprehension-map.md#statuses)). Is the count of confirmed and pending user hypotheses per journey enough?

## Outside specialists

How to brief a specialist who does not know the project, within a short time budget? How much weight does their validation carry, and who confirms it is in their field? How to keep their contribution from becoming an unplanned bottleneck?

## Unanswered requests

An [input request](06-coordination.md#rules) still unanswered at the end of the cycle comes up at the checkpoint. Is that soon enough, or do some requests need to be escalated during the cycle, for instance an access that holds back several zones? Who can reassign a request when the person named is absent?

## Progress and forecasting

Progress is measured by the validated weight of each map, and the forecast is a range of cycles (see [Progress and forecasting](07-progress-and-forecasting.md)). Still open: how should a team choose its scale of weights, and does the rate stay reliable when the mix of light and deep zones changes from one cycle to the next? Does splitting a zone distort the measure, since two small zones can weigh more than a large one? How many cycles of history does a team need, and what to tell the client of a project too short to have any? How reliable is the comparison used for scope not drafted yet, especially on a first project? Under what conditions could the forecast announce a probability? Can a validation rate stay a sizing tool when each map has a single owner?

## Testing the founding diagnosis

In which contexts does code actually become cheap and human comprehension the limiting factor? Which integration, quality or production constraints limit this hypothesis? Which practices from existing methods should be kept or adapted?

---

# Next step: design simulation

Goal: check at once the usefulness of the map, the human workload and whether it can really replace the backlog, without reopening the principles.

## Minimal model to define

- **Map element**: identifier, type, functional and technical classification, dependencies, uncertainties, validations and validation criteria, review depth on each map, links to documentation and tests.
- **Participants and roles.**
- **Input request**: question, zone, author, person expected to answer.
- **Scope version**, per cycle.
- **Validation record**: zone, participant, repository state it applied to.

## Events to simulate

Every event takes place inside a cycle whose scope the PO and the product engineer chose at its start; both maps are restricted to that scope.

1. **V0 map creation**: automatic tagging of every file of the cycle's V0 and generation of both maps, with every zone *to validate*.
2. **Validation after a session**: business and technical validation of a feature after a session with the PO.
3. **Cross-cutting rule change**: several validations called into question, with a summary of what changed.
4. **Circular wait**: the product engineer waits for a rule from the PO, who waits for a cost estimate from the developer, who needs the rule to make it. Check that each request shows in both views, that the agent spots the loop and suggests a meeting, and that the three can keep working on other zones in the meantime.
5. **Request with a wide impact**: a technical zone that several features rest on waits for a specialist's opinion. Check that the specialist's view shows which features can't be ready until they answer, and that work continues on the other zones.
6. **Time invested without validation**: a session ends on a new uncertainty instead of a validation. Check that the validated weight does not move, and that the total scope can increase.
7. **Reopened achievement**: a cross-cutting rule changes. Check the review of affected validations, the reintroduced work and the explained change in the forecast.
8. **Scope and capacity changes**: add a feature, remove a need and reduce the PO's availability. Check that the charts distinguish these effects from validations and that the new completion window reflects the bottleneck.
9. **Out-of-sync work**: the developer refactors a component while the product engineer reworks a feature that uses it. Check that each one's map shows the drift of the affected zones since their validation, and only those, and which validations are called into question.

## Expected deliverables

- A minimal model of the maps, of file tags and of input requests.
- A prototype of the script that regenerates both maps and the drift of each zone from a Git state.
- A mockup of the two views per person.
- A worked numerical example of progress and forecasting.
