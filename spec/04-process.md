# 4. Process

## Intake and light framing

Clients often arrive with a detailed requirements document, sometimes AI-generated and barely proofread. It is **good raw material**, but it contains useless details, ambiguities, unverified assumptions and sometimes wrong directions. Treating it as a fixed truth would reproduce some of the V-model's flaws. Others arrive with a vague brief that says little about the solution.

- **Inputs:** requirements document or brief, known business goals, initial constraints.
- **Work:** the product engineer and the developer each hold a conversation with an agent, whoever leads it, to quickly understand the project and sketch its main directions: actors, main rules, ambiguities and the **solution choices the brief leaves open** on the business side; architecture and main risks on the technical side. Nothing is frozen before seeing the product.
- **Output:** functional and technical assumptions sufficient to start generation, with their uncertainties, the open choices the V0 must not settle alone and, for a large project, a first split into cycles.

## Comprehension cycles

Work runs in **comprehension cycles** of two or three weeks; the team picks one length at the start of the project and keeps it. The method imposes this rhythm because it sets how often the team starts from a new V0, holds a retrospective and meets as a whole: it fixes the ratio between meetings and production. Each cycle starts with a V0 of its scope, which the team then refines block by block until it is understood and validated, and ends with a cooldown. A small project may need a single cycle. A large requirements document must first be split into several cycles, and that split is already a prioritization (see [Open questions](10-open-questions.md#prioritization-and-planning-without-a-backlog)).

- **Priority is decided before the cycle, not during it.** At the start of each cycle, the Product Owner and the product engineer, with the developer, choose the scope: which features, journeys and technical topics the cycle will cover. That is where business value, deadlines, budget and dependencies are weighed, and where a [user testing](#user-testing) session is planned when enough user hypotheses are waiting. The cycle's limited human capacity gives back the argument to say no that cheap code took away (see [Nobody can say no anymore](01-diagnosis.md#nobody-can-say-no-anymore)).
- **During the cycle, nobody reopens the priority question.** The maps are restricted to the cycle's scope, and participants pick their topics freely inside it. The map tools are not prioritization tools.
- **The cycle ends with a cooldown**, whose length the team chooses, for instance one day in a two-week cycle. With agents, everything moves too fast, and the cooldown gives people room to breathe. Nobody starts a new block. Each person explores related topics of their choice: for instance, a developer who lacks the background to decide on real-time features takes a day to explore those technologies. Agents hold their requests and do not generate the next V0 before the scope decision. What the cooldown teaches feeds that decision.
- **The end of the cycle is a meeting point.** It brings a review of what was understood and validated, a retrospective on the way of working, and the next scope decision. The cadence gives the retrospective back its trigger (see [Continuous improvement is lost](01-diagnosis.md#continuous-improvement-is-lost)).
- An urgent matter that cannot wait for the next cycle goes through the same arbitration, explicitly, and its effect on the scope stays visible in the forecast.

## V0 generation

At the start of each cycle, one or more agents broadly implement its scope. This work probably takes a long time but needs no human presence, so it can run overnight. It produces:

- a first explorable application, not presumed production-ready;
- **several variants** where the brief leaves the solution open, so that the V0 does not anchor the discussion on the agent's first choice;
- a **V0 of both comprehension maps** for that scope: every file tagged functionally and technically, every known element **initially marked as uncertain and unvalidated**;
- questions, assumptions and choices to challenge (business, data, architecture, interfaces, dependencies);
- a first set of tests whose expectations do not yet count as human validation.

The goal is to quickly get a **discussion surface** and a more concrete view of the project's difficulties.

## Comprehension work, block by block

Within the cycle's scope, each participant works on their own map, one block at a time. The product engineer and the developer do not wait for each other.

**Choosing a block.** Each participant picks their next block **primarily by uncertainty, structural risk and dependencies**, not only by what is easy to code. They first look at the blocks that drifted since their validation (see [Two maps, one repository](05-comprehension-map.md#two-maps-one-repository)), then at blockers and expected interventions (see [Coordination](06-coordination.md)), to pick work that is actually accessible, or an action that unblocks others.

**Explore or plan.** While a block is still exploratory, the agent changes it and humans look afterwards. Once the block is meant to last, the agent first submits a plan (decisions, assumptions, impacted blocks), reviewed in a decision window; the comprehension diff is then checked against it.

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

**A feature validated twice goes to the client.** Once the product engineer has validated it on the functional map, and the developer has validated the technical blocks it relies on with no drift since, the functional map shows the Product Owner that it awaits their validation, which is the client's validation. The Product Owner tries it, then either validates it, which makes it ready for production, or declares a **comprehension gap**, which sends the block back to "uncertain / to revisit" with the gap explained. A drift that later calls one of these validations into question makes the feature wait for a new one.

**Production requirements** (security, performance, observability, compliance, reliability) are part of the developer's validation criteria. Cross-cutting ones are technical blocks of their own: a feature that depends on a production block not yet validated is not deployable.

**The method does not set how features reach the client and production.** The team chooses what suits the project: a staging environment, continuous deployment, a release per cycle, or a **formal acceptance** for legal or contractual reasons. In that last case, the map provides the list of features to accept, and the acceptance result counts as the Product Owner's validation on each of them.

**Suggestion: feature flags.** If every feature ships behind a flag, code can reach production continuously while only the features validated by the Product Owner are active. The flag state can then be derived from the map, which becomes the list of active features. Flags also allow activating a feature for a few users only, for instance during a [user test](#user-testing).

## Consolidation and possible rebuild

Once comprehension is stable enough, the team decides whether the V0 is a maintainable base or whether to **rebuild from scratch** with agents, from the validated specifications, the map, decisions and behavior tests. A rebuilt block must be validated again before its feature is deployed.

A rebuild is expensive, but if it's successful, it shows that the validated knowledge and tests are sufficient to reconstruct the system correctly, providing confidence in the stability and completeness of the comprehension achieved.

## Overall flow

```text
Client requirements (assumptions, not truth)
                 +
         Architecture study
                 ↓
  Cycle scope (priority decided here)
                 ↓
 Agents: broad V0 of the scope + questions
   + V0 maps (everything uncertain)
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
 Validated twice → tried by the PO
                 ↓
 PO validates → production  OR  comprehension gap
                 ↓
         Planned user tests
                 ↓
   Keep/improve the V0 OR rebuild
  from validated knowledge and tests
```

## Steering loop

```text
cycle scope
  → V0 of the scope and its maps
  → regenerated maps + drift of each block since its validation
  → "I'm blocked" / "others are waiting on me" views
  → unblocking actions and explorations
  → human validations
  → features validated twice: tried by the PO
  → PO validation: ready for production, or comprehension gap
  → time spent and revised remaining effort
  → burndown/burnup and completion window
  → new topic selection
  → end of cycle: cooldown, review, retrospective, next scope
```

Every scope or validation change goes back into this loop and stays recorded in history.
