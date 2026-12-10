# 4. Process

> **TL;DR** — Agents draft the whole scope at once; humans spend the cycle understanding and validating it.
>
> - **Cycle:** work runs in fixed cycles of two or three weeks. Time is fixed, and the scope is sized to human capacity: it can shrink, never grow.
> - **Framing and V0:** a short framing sets assumptions and open choices, then agents generate a first draft of the whole scope, with a functional map and a technical map.
> - **Alignment:** for the rest of the cycle, which is most of its duration, the product engineer and the developer each refine the V0 zone by zone on their own map, without waiting for each other, at a review depth proportional to the cost of an error.
> - **Validation:** a zone is validated on evidence (reviewed tests, recorded decisions, adversarial pass), not on confidence. A feature is ready when it is validated on both maps.
> - **Acceptance:** the client accepts each cycle's ready features, and the business decisions made without them, as a batch during the next cycle. The Product Owner never blocks the build. Gaps return to the next scope decision.
> - **Users and production:** user testing happens when enough hypotheses are waiting, and deployment is not continuous.
>
> A cycle ends on what was understood and validated, not on a promised increment.

## Comprehension cycles

Work runs in **comprehension cycles** of two or three weeks. The team picks one length at the start of the project and keeps it. The cycle sets the rhythm of drafts, alignment, retrospectives and team meetings, and so fixes the ratio between meetings and production. As in Agile methods, each cycle ends with a retrospective, which allows continuous improvement.

A small project may need a single cycle. A large requirements document must first be split into several cycles, and that split is already a prioritization (see [Open questions](10-open-questions.md#prioritization-and-planning-without-a-backlog)).

Every cycle follows the same steps. The first four take a day or two at most; alignment work (step 5) takes up most of the cycle.

1. **Scope decision.** The Product Owner and the product engineer, with the developer, choose the features, journeys and technical topics the cycle will cover. They weigh business value, deadlines, budget and dependencies, along with the acceptance the Product Owner will run during the cycle. They also state what goes first if the scope must shrink.
2. **[Framing](#framing).** The team clarifies its understanding, its assumptions and the choices left open.
3. **[V0 generation](#v0-generation).** Agents produce a first draft of the whole scope, together with a functional map and a technical map of that scope. Both maps are updated continuously as understanding progresses.
4. **Capacity check.** Each role estimates the comprehension effort of each zone at its [review depth](#review-depth) and compares the total with its available capacity in the cycle (see [Progress and forecasting](07-progress-and-forecasting.md)). If it does not fit, the Product Owner and the product engineer trim the scope in the order decided beforehand.
5. **[Alignment work](#alignment-work-zone-by-zone).** This is the bulk of the cycle. Each role refines the V0 zone by zone, until each zone is understood and [validated](#validating-a-zone).
6. **[Stabilization](#converging).** The last days of the cycle are reserved for closing zones.
7. **[Checkpoint](#checkpoint).** At the end of the cycle, the team meets to review what was understood and validated, look at the results of the previous cycle's [acceptance](#acceptance), and hold a retrospective on the way of working.
8. **Cooldown.** The team chooses its length, for instance one day in a two-week cycle. With agents, everything moves too fast, and the cooldown gives people room to breathe. Each person explores related topics of their choice: a developer who lacks the background to decide on real-time features may take a day to explore those technologies. Agents hold their requests. The cooldown is not the right moment to fix bugs.

Three rules hold throughout the cycle:

- **Time is fixed, scope is variable.** The scope fits human capacity, not agent capacity. It can shrink during the cycle, never grow. The cycle's limited human capacity gives back the argument to say "no" that cheap code took away.
- **All topics share the same priority.** Priorities decide what goes into the next cycle and what doesn't. They do not set the order of work within the cycle: participants pick their topics freely.
- **An urgent matter that cannot wait for the next cycle is taken immediately.** It must meet the urgency criterion agreed by the team (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)), and its use is tracked.

Drift, acceptance gaps and user testing results send zones back to "uncertain / to revisit", and they re-enter this loop. Every scope or validation change stays recorded in history.

## Framing

Some clients arrive with a detailed requirements document, sometimes AI-generated and barely proofread. It is **good raw material**, but it contains useless details, ambiguities, unverified assumptions and sometimes wrong directions. Treating it as a fixed truth would reproduce some of the waterfall's flaws. Other clients arrive with a vague brief that says little about the solution.

Framing aligns the client and the team on the goals, constraints and open choices that will guide the V0 generation.

- **Inputs:** requirements document or brief, known business goals, initial constraints.
- **Work:** the Product Owner, the product engineer and the developer meet to understand the project and sketch its main directions. On the business side: actors, main rules, ambiguities and the **solution choices the brief leaves open**. On the technical side: architecture and main risks. The Product Owner clarifies the context and makes an initial decision on any major uncertainty.
- **Output:** functional and technical assumptions sufficient to start the V0 generation, with their uncertainties, and the open choices the V0 must not settle alone.

Framing usually takes two to four hours. The Product Owner may skip the meeting when the inputs are clear enough, but their presence is recommended.

Framing does not aim at a precise description of all requirements or of the final solution. Like Lean Startup, Product Atlas postpones decisions until there is enough evidence and understanding to make them reliably. The initial requirements or brief are good enough to start, even if they are incomplete or partially incorrect.

In later cycles, framing is shorter and follows the scope decision in the same session. It starts from what the project has learned rather than from the brief: the state of the maps, acceptance gaps, user testing results and open questions. Besides assumptions and open choices, it lists the ready zones the new scope will touch. The V0 may modify only those; it builds on the others without changing them.

## V0 generation

One or more agents broadly implement the cycle's scope based on the framing. This work takes a long time but needs no human presence, so it can run overnight. It produces:

- an explorable application, complete but not presumed production-ready;
- a first set of automated tests, whose expectations do not yet count as human validation;
- a list of questions, assumptions and choices to challenge (business, data, architecture, interfaces, dependencies), each tagged on the zone it concerns, or on the one with the most dependents when it spans several;
- both comprehension maps for that scope, with every known element marked as uncertain and unvalidated;
- a proposed review depth for each zone, which the map owner confirms or corrects;
- ideally, several variants where the brief leaves the solution open, so that the V0 does not anchor the discussion on the agent's first choice.

The V0 is a concrete basis for discussion, not a finished product. It gives an early view of the project's difficulties. It does not need to be polished, but it must cover the whole scope of the cycle well enough to allow meaningful exploration and feedback. It is usually populated with fake data to simulate real scenarios.

## Review depth

Nobody can read everything agents produce, so human attention goes where an error costs the most. Each zone carries a **review depth**, recorded on the map:

- **Light:** the zone has little consequence (styling, wording, internal tooling). The map owner reads an agent-prepared summary and the zone's behavior tests, checks the findings of an adversarial agent, and samples the result.
- **Standard:** the map owner walks through every behavior of the zone (through the UI or through the code) and reviews its tests and decisions.
- **Deep:** the zone touches data, money, permissions, security, infrastructure, an irreversible action or a large number of dependents. The map owner reviews it exhaustively, possibly with an outside specialist.

Agents propose a depth at V0 generation, from the zone's criticality and the number of zones that depend on it. The map owner decides. A depth can be raised at any time, and lowered only with a recorded reason. The depth sets both the effort estimate and the evidence required to validate the zone.

## Alignment work, zone by zone

Within the cycle's scope, each role works on its own map, one zone at a time. The product engineer and the developer do not wait for each other.

**Choosing a zone.** Each role picks its next zone primarily by uncertainty, structural risk and dependencies. It also looks at the zones that drifted since their validation (see [Two maps, one repository](05-comprehension-map.md#two-maps-one-repository)), then at blockers and expected interventions (see [Coordination](06-coordination.md)), to pick work that is actually accessible, or an action that unblocks others.

**Working on a zone.** Both roles follow the same steps:

1. **Explore** the zone at its review depth, including the questions, assumptions and variants the V0 tagged on it.
2. **Challenge** what the agent produced, with the help of agents if needed.
3. **Fix** alignment problems. A quick fix is asked of the agent immediately; if it changes a behavior or a rule, the agent records it as a decision. A more complex issue is documented in a written **alignment report**, which the agent uses to modify the application, the documentation, the tests and the map. When the same agent error keeps coming back, the lasting fix is often a rule in the agent harness.
4. **Review** the agent's changes against the report and the intended result.

What differs is the entry point and the questions asked:

| | Product engineer | Developer |
| --- | --- | --- |
| **Zone** | A feature or a journey of the functional map | A module or a component of the technical map |
| **Explores** | The user interface, like a real user, comparing each behavior with the actual need | The code: its structure, dependencies and behavior |
| **Challenges** | Implicit choices, edge cases, journeys, ergonomics, value, compliance, alternatives, generated documentation | Architecture, performance, security, maintainability, test coverage, complexity, technical debt |
| **Agents can help by** | Simulating a user scenario in a browser | Exploiting a spotted vulnerability |

**Business decisions.** The product engineer settles a business question alone when the answer follows from a source: the brief, the framing, an earlier decision or a user test. Otherwise, they ask the Product Owner and move on to other zones while waiting. The Product Owner never blocks the build: if the answer has not come by [stabilization](#converging), the product engineer decides provisionally and flags the decision for [acceptance](#acceptance).

## Validating a zone

Feeling confident is not enough: a tired person validates without understanding, and that validation looks just like a real one. Validating a zone requires evidence, in proportion to its review depth:

- **Tests:** the map owner reviews the zone's behavior tests and confirms they check the right expectations. Tests that express a business rule are linked to the decision behind that rule (see [Human controls](08-knowledge-capital-and-safeguards.md#human-controls)).
- **Decisions:** the choices made in the zone are recorded, and every question tagged on it is settled or explicitly left open.
- **Adversarial pass:** an adversarial agent has hunted for inconsistencies, regressions and hidden impacts. Each finding is fixed or explicitly accepted.
- **Takeover:** what the map owner learned about the zone is in the repository (code, tests, documentation, decisions or agent harness), so that another person or an agent could take it over.

Once this evidence is gathered:

- The map owner records the alignment of the zone with the requirements and constraints, with a reference to its evidence. A decision can also send the zone back to "uncertain / to revisit".
- Time spent is logged, and the remaining effort is re-estimated if needed (see [Progress and forecasting](07-progress-and-forecasting.md)).
- The status change is recorded in the code repository. The maps, indicators and forecast are regenerated from it, without any ceremony.

A zone is never validated once and for all: the other role's work can make it drift, and the drift brings it back to its owner's attention. The cycle ends on what was understood and validated, not on a promised increment.

> **Suggestion — explain-back.** Before validating a standard or deep zone, the map owner states, in their own words and without looking, what the zone does, its rules, its limits and its risks. An agent compares that account with the code, the tests and the decisions, and flags the gaps. A gap reopens the review on that point.

## Converging

Working out of sync has a risk: each fix on one map drifts zones on the other, and the cycle never settles. Two rules make the work converge.

- **Drift tolerance.** A validated zone keeps its validation when its drift stays below a threshold and touches none of its behavior tests, business rules or deep-review files. Its owner acknowledges the change from an agent-prepared summary in their next decision window (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)). Above the threshold, the zone goes back to "uncertain / to revisit".
- **Stabilization.** The last days of the cycle (for instance the last two days of a two-week cycle) are reserved for closing zones. Changes that would drift a zone validated by the other role are limited to fixing defects. Anything else is recorded and enters the next scope decision.

## Ready state

A feature is **ready** when it is validated on the functional map and the technical zones it rests on are validated too, each at its review depth and with the required evidence, and no validation has drifted beyond tolerance since. It is the "definition of done" of Product Atlas.

Features become ready in no particular order, as a result of the functional and technical work combined. A zone can be validated without any change from the V0 if the agent's work was properly aligned. It can also be rebuilt from scratch, from the validated specifications, the map, the decisions and the behavior tests, if the code quality is insufficient or the architecture needs improvement. Agents do not regenerate the same behavior twice, so a rebuilt zone loses its validations and must be validated again on both maps.

The goal of a cycle is that its entire scope is ready, leaving no zone uncertain or incomplete.

## Checkpoint

The checkpoint closes the cycle. The team looks at three things.

**What is ready.** Ready features form the [acceptance](#acceptance) batch. The other zones are not carried over automatically: they stay out of the batch, keep their state and evidence, and return to the next scope decision with their remaining effort. The team then decides whether to finish, rethink or drop them. This is the **circuit breaker**.

**The previous batch.** The team reads the acceptance results: accepted features, comprehension gaps and overturned decisions.

**The way of working.** The retrospective relies on what the method records, not only on impressions:

| Signal | What it suggests |
| --- | --- |
| Zones often not ready at the checkpoint | The scope exceeds human capacity |
| Acceptance gaps on lightly reviewed zones | Review depths are misjudged |
| Business decisions overturned at acceptance | The product engineer decides too much alone |
| Many provisional decisions | The Product Owner is not available enough |
| Frequent urgent interruptions or topic switches | Attention is fragmented (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)) |

## Experiments and outside expertise

Any participant can start an experiment or call in outside expertise when a zone needs it, without waiting for the end of the cycle.

- **Disposable prototypes** test an architecture, a performance hypothesis, an integration or an interaction, for instance in a fork of the V0. Lessons are kept even when the experimental code is abandoned.
- **Outside specialists** (UX designer, security expert, architect, accessibility or legal expert) are not part of the team. They are called on occasionally, on a precise issue. The request goes through the usual [input request](06-coordination.md#input-request-record) with a named person. Agents prepare a briefing so that the specialist's time goes to judgment, not to discovering the project.

Their conclusions land in the repository like any other work: decisions, evidence, tests and tags. A specialist can validate a zone in their field. That validation is recorded on the zone and can drift like the others.

## Acceptance

Acceptance is not continuous as in Scrum. It is **delayed and batched**: at the end of each cycle, the ready features form a batch, frozen by a Git tag. During the next cycle, the client accepts that batch on the frozen state, at its own rhythm, while the team works on the new scope.

```text
Team:     [ cycle 1 ][ cycle 2 ][ cycle 3 ]
Acceptance:          [ batch 1 ][ batch 2 ][ batch 3 ]
```

The Product Owner leads the acceptance and involves whoever it requires: internal testers, stakeholders, management.

The batch also lists the business decisions the product engineer made without the Product Owner, provisional ones first. The Product Owner reviews them along with the features and can overturn any of them.

Accepted features are marked ready for production. Rejected features and overturned decisions are marked with a **comprehension gap**: the zones concerned go back to "uncertain / to revisit", with the gap explained, and enter the next scope decision like any other topic.

The product engineer and the developer see the acceptance results arrive at the end of the batch. Nothing reaches them during their cycle. The offset has a cost: a gap found during acceptance is handled in the following scope decision, one to two cycles after the work was done.

**Validation and acceptance are distinct.** The product engineer and the developer *validate* during the cycle. The client *accepts* after it.

When the context requires it, for contractual or regulatory reasons, acceptance can cover several cycles at once, as a release acceptance, with the same offset.

## User testing

End users' time is scarce, so user testing is not continuous. A session is only worth it when there is enough to learn from it.

- The map tracks **user hypotheses**: assumptions about usage, value or ergonomics that only end users can confirm. Neither the Product Owner nor the team can validate them in their place.
- A session is justified when enough user hypotheses are waiting, on journeys coherent and mature enough to be tested. The map shows how many are pending and on which journeys, so that the decision rests on evidence rather than habit.
- A session is decided with a cycle's scope, like any other priority (see [Comprehension cycles](#comprehension-cycles)). Its preparation (recruiting users, writing scenarios, stabilizing the tested journeys) is part of the cycle, and the responsibility of the whole team.
- The results update the map: hypotheses confirmed or refuted, zones marked user-tested or sent back to "uncertain / to revisit", rules and tests revised.

## Deployment

Product Atlas does not mandate a release strategy, but it discourages continuous deployment, for three reasons:

- An agent-assisted team is so productive that the software would change many times a day, which harms end users.
- Continuous deployment means continuous acceptance, which contradicts acceptance in batches.
- Regressions in production interrupt the team's flow.

Whatever the strategy, what reaches production must be what was accepted: a feature whose zones drifted beyond tolerance since its acceptance goes back through acceptance. Deploying the accepted tag, using feature flags or any other means is the team's choice.

Production requirements (security, performance, observability, compliance, reliability) are part of the developer's validation criteria. Cross-cutting ones are technical zones of their own: a feature that depends on a production zone not yet validated is not deployable.

> **Suggestion — feature flags.** If every feature ships behind a flag, code can reach production continuously while only accepted features are active. The flag state can then be derived from the map, which becomes the list of active features. Flags also allow activating a feature for a few users only, for instance during a [user test](#user-testing).
