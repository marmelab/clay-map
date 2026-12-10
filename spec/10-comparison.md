# 10. Comparison with classic methods

> **TL;DR** — Classic methods organize work around scarce coding capacity. Product Atlas organizes it around scarce human comprehension.
>
> - **What it keeps:** closeness with the Product Owner, short cycles and retrospectives from agile; fixed time and variable scope from Shape Up; assumptions to test from Lean Startup.
> - **Planning:** agents draft the whole scope of a cycle first, and progress counts what humans have validated, not what was delivered.
> - **Working together:** two people work out of sync, without daily meeting or pull requests, and the repository shows who is waiting for whom.
> - **Trusting the result:** a feature is done when people can explain it and vouch for it. The client accepts it one cycle later, and only then is it active in production.

This comparison is **conceptual**: it does not claim that all Scrum or V-model teams work the same way.

## What the method keeps

Product Atlas does not start from scratch. It borrows practices that still hold when agents write the code:

- **From agile:** close work with the Product Owner, short cycles that each end with a retrospective, and a scope sized from what past cycles achieved.
- **From Shape Up:** fixed time and variable scope, no backlog, a cooldown between cycles, and a circuit breaker, so that unfinished work is never carried over automatically.
- **From Lean Startup:** requirements are assumptions, decisions wait for evidence, and only end users can confirm a user hypothesis.
- **From trunk-based development:** everyone integrates their changes directly into the main branch.

## What changes

The vocabulary reflects the shift. The method speaks of cycles rather than sprints, of a validation rate rather than velocity, of maps rather than a backlog, and of *ready* features rather than *done* ones. Speed remains welcome on the agents' side: a V0 should take hours, not days. Humans set their own pace.

### Planning the work

| Dimension | V-model | Agile / Scrum | Product Atlas |
| --- | --- | --- | --- |
| Starting point | Detailed specifications, frozen before the build | Evolving backlog | Requirements treated as assumptions, then a [V0](05-process.md#v0-generation) of the whole scope at the start of each cycle |
| Architecture | Often defined early | Evolving | What must last is planned and approved before the V0, then challenged through experiments and technical validation |
| Prioritization | Fixed upfront in the specification | Continuous backlog ordering, sprint selection | Scope chosen per [cycle](05-process.md#comprehension-cycles) of two or three weeks; no priority debate inside the cycle |
| When the scope does not fit | Change request or delay | Renegotiated during the sprint; unfinished items return to the backlog | The scope shrinks in the order decided at framing; unfinished zones return to the next scope decision, to be finished, rethought or dropped |
| Central artifact | Specification document | Product backlog | [Functional and technical maps](06-comprehension-map.md), computed from tagged files in Git |
| Measure of progress | Deliverables and milestones | Completed backlog items, often velocity | [Validated weight](08-progress-and-forecasting.md#what-counts-as-progress) of each map; a validation that no longer holds is subtracted |
| Completion forecasting | From deliverables, workload and milestones | Depending on teams: remaining work, burndown/burnup, projections | A range of remaining cycles; the tightest role sets the limit |

### Working together

| Dimension | V-model | Agile / Scrum | Product Atlas |
| --- | --- | --- | --- |
| Team | Specialists, phase by phase | One cross-functional team | A [product engineer and a developer](04-roles.md), assisted by agents; outside specialists called on for a precise zone |
| Code production | By developers, after the specification | By developers, in increments | By agents, as a broad draft that humans then align zone by zone |
| Role synchronization | Hand-offs between phases | Shared sprint, daily synchronization | Roles work out of sync; each sees, zone by zone, how much changed [since their validation](06-comprehension-map.md#validation-and-drift) |
| Client collaboration | Validations often deferred | Product Owner regularly involved | Product Owner available about half-time, free to explore the work at any time, but never blocking the build |
| Questions and blockers | Tracked in plans and milestones | Raised at the daily meeting and in work tracking | [Input requests](07-coordination.md#input-requests) tagged in Git, which give each person two views: "what I'm waiting for" and "what others expect from me" |
| Interruptions | Not addressed | Left to each team | People answer during [decision windows](07-coordination.md#protecting-attention); only an urgent matter interrupts |

### Trusting the result

| Dimension | V-model | Agile / Scrum | Product Atlas |
| --- | --- | --- | --- |
| Source of truth | The specification | Depending on teams: backlog items, acceptance criteria, code | [Decisions, behavior tests and code](09-knowledge-capital.md#which-source-tells-the-truth), each for a different question; the owner of the zone settles contradictions |
| Code review | Formal reviews | Often pull requests or pair programming | [No approval between roles](07-coordination.md#no-reviews-no-pull-requests); the developer reviews the agents' code at a depth set by the cost of an error |
| Definition of done | Conformity to the specification | A quality checklist shared by the team | Each owner [explains their zones back](05-process.md#validating-a-zone) and vouches for them; a feature is [ready](05-process.md#ready-state) when both maps are validated |
| Tests | Verification of the build against the specification | Regression and acceptance criteria | [Behavior tests](09-knowledge-capital.md#protecting-behavior-tests) linked to decisions, which an agent never changes just to make them pass |
| Acceptance | Once, at the end of the build | During the sprint or at its review | In batches, [one cycle behind](05-process.md#acceptance), on a frozen state; the team stays focused, but a gap is handled one to two cycles after the work |
| End users | Acceptance testing, milestones | Variable reviews and tests | [User tests](05-process.md#user-testing) planned with a cycle's scope, when enough user hypotheses are waiting |
| Deployment | After acceptance of the whole build | At least one usable increment per sprint | [Only accepted features are active](05-process.md#deployment), by default through feature flags |
