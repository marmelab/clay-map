# 4. Process

## Intake and light technical framing

Clients often arrive with a detailed requirements document, sometimes AI-generated and barely proofread. It is **good raw material**, but it contains useless details, ambiguities, unverified assumptions and sometimes wrong directions. Treating it as a fixed truth would reproduce some of the V-model's flaws.

- **Inputs:** requirements document, known business goals, initial constraints.
- **Work:** a developer proposes an architecture and identifies the main risks, without freezing every choice before seeing the product.
- **Output:** technical assumptions sufficient to start generation, with their uncertainties.

## "Night shift" V0 generation

One or more agents broadly implement the requirements, producing:

- a first explorable application, not presumed production-ready;
- a **V0 of both comprehension maps**: every file tagged functionally and technically, every known element **initially marked as uncertain and unvalidated**;
- questions, assumptions and choices to challenge (business, data, architecture, interfaces, dependencies);
- a first set of tests whose expectations do not yet count as human validation.

The goal is to quickly get a **discussion surface** and a more concrete view of the project's difficulties.

## Comprehension cycles

> **Proposal to be tested** for the duration; the time-box itself is adopted.

Once the V0 exists, work runs in **comprehension cycles** of fixed length, in the order of two to three weeks, a bit like a sprint.

- **Priority is decided before the cycle, not during it.** At the start of each cycle, the Product Owner and the product engineer, with the developer, choose the scope: which features, journeys and technical topics the cycle will cover. That is where business value, deadlines, budget and dependencies are weighed, and where a [user testing](#user-testing) session is planned when enough user hypotheses are waiting. The cycle's limited human capacity gives back the argument to say no that cheap code took away (see [Nobody can say no anymore](01-diagnosis.md#nobody-can-say-no-anymore)).
- **During the cycle, nobody reopens the priority question.** The maps are restricted to the cycle's scope, and participants pick their topics freely inside it. The map tools are not prioritization tools.
- **The end of the cycle is a meeting point.** It brings a review of what was understood and validated, a retrospective on the way of working, and the next scope decision. The cadence gives the retrospective back its trigger (see [Continuous improvement is lost](01-diagnosis.md#continuous-improvement-is-lost)).
- An urgent matter that cannot wait for the next cycle goes through the same arbitration, explicitly, and its effect on the scope stays visible in the forecast.

## Comprehension work, block by block

Within the cycle's scope, each participant works on their own map, one block at a time. The product engineer and the developer do not wait for each other.

**Choosing a block.** Each participant picks their next block **primarily by uncertainty, structural risk and dependencies**, not only by what is easy to code. They first look at the blocks that drifted since their validation (see [Two maps, one repository](05-comprehension-map.md#two-maps-one-repository)), then at blockers and expected interventions (see [Coordination](06-coordination.md)), to pick work that is actually accessible, or an action that unblocks others.

**Working on a block of the functional map** (a feature or a journey):

1. The product engineer and the Product Owner explore the V0 and confront its behavior with the real need, in sessions held during their decision windows and opened by a re-entry briefing (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)).
2. They question implicit choices, edge cases, journeys, ergonomics, value and alternatives.
3. The agent modifies the application, the relevant documentation, the proposed tests and the tags.

**Working on a block of the technical map** (a module or a component):

1. The developer and their agents examine the architecture, performance, security and maintainability of the block.
2. The agent modifies the code, the technical documentation, the tests and the tags.

**Closing a block**, on either map:

- Humans review a **comprehension diff**: changed assumptions, proposed decisions, affected tests, dependencies and impacted validations, including blocks of the other map.
- Explicit validations of the block are recorded; a decision can also send it back to "uncertain / to revisit".
- Decisions, evidence and tags are committed; pending requests are updated; time spent is logged and remaining effort re-estimated if needed (see [Progress and forecasting](07-progress-and-forecasting.md)).
- The maps, indicators and forecast are regenerated from the repository, without any ceremony.

A block is never done once and for all: the other role's work can make it drift, and the drift brings it back to its owner's attention. The cycle ends on what was understood and validated, not on a promised increment.

### Experiments and outside expertise

Both happen **continuously**, on either map: any participant can start one when a block needs it, without waiting for the end of the cycle.

- **Disposable prototypes** test an architecture, a performance hypothesis, an integration or an interaction, for instance in a fork of the V0. Lessons are kept even when the experimental code is abandoned.
- **Outside specialists** (UX designer, security expert, architect, accessibility or legal expert) are called on occasionally, on a precise block, although they are not part of the project team. The request goes through the usual [input request](06-coordination.md#input-request-record) with a named person; agents prepare a briefing so that the specialist's time goes to judgment, not to discovering the project.
- Their conclusions land in the repository like any other work: decisions, evidence, tests and tags. A specialist can validate a block in their field; that validation is recorded on the block and can drift like the others.

## User testing

User testing is **planned, not continuous**. End users' time is scarce, and a session is only worth it when there is enough to learn from it.

- **The map tracks user hypotheses**: assumptions about usage, value or ergonomics that only end users can confirm. Neither the Product Owner nor the team can validate them in their place.
- **A session is justified when enough user hypotheses are waiting**, on journeys coherent and mature enough to be tested. The map shows how many are pending and on which journeys, so that the decision rests on evidence rather than habit.
- **The session is decided with a cycle's scope**, like any other priority (see [Comprehension cycles](#comprehension-cycles)). Its preparation (recruiting users, writing scenarios, stabilizing the tested journeys) is part of the cycle.
- **Its results update the map**: hypotheses confirmed or refuted, blocks marked user-tested or sent back to "uncertain / to revisit", rules and tests revised.

## Deployment

**A feature validated twice is ready to deploy.** As soon as the product engineer has validated it on the functional map, and the developer has validated the technical blocks it relies on with no drift since, it can go to production. No extra acceptance step is needed inside the method.

> **Proposal to be tested:** couple the double validation with **feature flags**.

- Every feature ships behind a flag. Code reaches production continuously; only features validated twice are active.
- The flag state is derived from the maps: **the map is also the list of features activated at the next deployment**.
- A drift that calls a validation into question takes the feature out of the next deployment until it is validated again. A feature already in production stays as it is until the next deployment.
- Flags also allow activating a feature for a few users only, for instance during a [user test](#user-testing).

**Production requirements** (security, performance, observability, compliance, reliability) are part of the developer's validation criteria. Cross-cutting ones are technical blocks of their own: a feature that depends on a production block not yet validated is not deployable.

**The method does not set the deployment pace.** It depends on the project: continuous deployment, a deployment per cycle, or a release after a **formal acceptance**, for instance for legal or contractual reasons. In that case, the map provides the list of features to accept, and the acceptance result is recorded as a validation on each of them.

## Consolidation and possible rebuild

Once comprehension is stable enough, the team decides whether the V0 is a maintainable base or whether to **rebuild from scratch** with agents, from the validated specifications, the map, decisions and behavior tests. A rebuilt block must be validated again before its feature is deployed.

A rebuild is expensive, but if it's successful, it shows that the validated knowledge and tests are sufficient to reconstruct the system correctly, providing confidence in the stability and completeness of the comprehension achieved.

## Overall flow

```text
Client requirements (assumptions, not truth)
                 +
         Architecture study
                 ↓
     Agents: broad V0 + questions
   + V0 maps (everything uncertain)
                 ↓
  Cycle scope (priority decided here)
                 ↓
  Functional map  ←  Git  →  Technical map
                 ↓
   Functional block      Technical block
   (risk, uncertainty,   (risk, uncertainty,
    drift)                drift)
         ↓                      ↓
 Product Engineer ↔ PO   Developer ↔ review
   ↕ coding agents         agents ↕ coding
         ↓                      ↓
   Docs + decisions + tests + tags committed
         ↓                      ↓
  Validation of the      Validation of the
  block                  block
         ↓                      ↓
     Drift shown on the other map
            ↺ next block
                 ↓
 Validated twice → flag on at next deployment
                 ↓
         Planned user tests
                 ↓
   Keep/improve the V0 OR rebuild
  from validated knowledge and tests
```

## Steering loop

```text
cycle scope
  → regenerated maps + drift of each block since its validation
  → "I'm blocked" / "others are waiting on me" views
  → unblocking actions and explorations
  → human validations
  → features validated twice: flag on at next deployment
  → time spent and revised remaining effort
  → burndown/burnup and completion window
  → new topic selection
  → end of cycle: review, retrospective, next scope
```

Every scope or validation change goes back into this loop and stays recorded in history.
