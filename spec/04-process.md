# 4. Process

## Comprehension cycles

Work runs in **comprehension cycles** of two or three weeks (the team picks one length at the start of the project and keeps it). This rhythm sets how often the team agrees on a new draft, holds a retrospective and meets as a whole. It fixes the ratio between meetings and production. It also allows continuous improvement just like in Agile methodologies, as each cycle ends with a retrospective. 

A small project may need a single cycle. A large requirements document must first be split into several cycles, and that split is already a prioritization (see [Open questions](10-open-questions.md#prioritization-and-planning-without-a-backlog)).

Each cycle starts with a V0 of its scope, which the team then refines block by block until it is understood and validated. 

- **Priority is decided before the cycle.** At the start of each cycle, the Product Owner and the product engineer, with the developer, choose the scope: which features, journeys and technical topics the cycle will cover. That is where business value, deadlines, budget and dependencies are weighed, along with the acceptance the Product Owner will run during the cycle. The cycle's limited human capacity gives back the argument to say "no" that cheap code took away.
- **Every cycle begins with a framing and a v0.** The framing clarifies the initial understanding and assumptions, while the v0 is the first draft of the cycle's scope, generated based on that understanding.
- **The progress is monitored via a functional and a technical map.** Two maps of the scope are generated at the start of the cycle and continuously updated as understanding progresses.
- **During the cycle, all tasks share the same priority.** Priorities decide what goes into the next cycle and what doesn't. It does not mandate the order in which features are implemented within the cycle. Participants pick their topics freely inside it.
- **An urgent matter that cannot wait for the next cycle is taken immediately**.
- **The end of the cycle is a meeting point.** It brings a review of what was understood and validated, the results of the previous cycle's [acceptance](#acceptance), a retrospective on the way of working, and the next scope decision.
- **A cooldown period after each cycle.** Its length is chosen by the team: one day in a two-week cycle, for instance. With agents, everything moves too fast, and the cooldown gives people room to breathe. Each person explores related topics of their choice. For example, a developer who lacks the background to decide on real-time features may take a day to explore those technologies. Agents hold their requests and do not generate the next draft before the scope decision. What the cooldown teaches feeds that decision. The cooldown is not the right moment to fix bugs. 

## Framing

Clients often arrive with a detailed requirements document, sometimes AI-generated and barely proofread. It is **good raw material**, but it contains useless details, ambiguities, unverified assumptions and sometimes wrong directions. Treating it as a fixed truth would reproduce some of the waterfall's flaws. Others arrive with a vague brief that says little about the solution.

Before starting a project, it is important to clarify the initial understanding and assumptions with the client and the team. This ensures that everyone is aligned on the goals, constraints, and open choices that will guide the first V0 generation.

- **Inputs:** requirements document or brief, known business goals, initial constraints.
- **Work:** the product engineer and the developer each hold a conversation with an agent, whoever leads it, to understand the project and sketch its main directions: actors, main rules, ambiguities and the **solution choices the brief leaves open** on the business side; architecture and main risks on the technical side. Nothing is frozen before seeing the product. They compare their conclusions, and optionally ask the Product Owner to fix any major conflicts or uncertainties.
- **Output:** functional and technical assumptions sufficient to start generation, with their uncertainties, and the open choices the V0 must not settle alone.

This phase routinely takes half a day and ends with a 1-hour meeting between the product engineer, the developer, and the Product Owner. 

This phase does not aim to get a precise description of all requirements or the final solution. Just like Lean Startup, the Product Atlas postpones decisions until there is enough evidence and understanding to make them reliably. So the initial requirements or brief are considered good enough to start the project, even if they are incomplete or partially incorrect.

## V0 generation

At the start of each cycle, one or more agents broadly implement its scope based on the framing. This work probably takes a long time but needs no human presence, so it can run overnight. It produces:

- A first explorable application, not presumed production-ready;
- A first set of tests whose expectations do not yet count as human validation.
- A list of questions, assumptions and choices to challenge (business, data, architecture, interfaces, dependencies);
- Both comprehension maps for that scope: every file tagged functionally and technically, every known element initially marked as uncertain and unvalidated;
- Ideally, several variants where the brief leaves the solution open, so that the V0 does not anchor the discussion on the agent's first choice;

The goal is to get a **discussion surface** early and a more concrete view of the project's difficulties.

V0 shouldn't be high-fidelity or polished; its purpose is to provide a concrete basis for discussion and exploration rather than a finished product. Yet, it should cover the entire scope of the cycle sufficiently to allow meaningful comprehension and feedback.

## Comprehension work, block by block

Within the cycle's scope, each participant works on their own map, one block at a time. The product engineer and the developer do not wait for each other.

**Choosing a block.** Each participant picks their next block primarily by uncertainty, structural risk and dependencies. They should also look at the blocks that drifted since their validation (see [Two maps, one repository](05-comprehension-map.md#two-maps-one-repository)), then at blockers and expected interventions (see [Coordination](06-coordination.md)), to pick work that is actually accessible, or an action that unblocks others.

**Working on a block of the functional map** (a feature or a journey):

1. The product engineer explores the block thoroughly and confronts its behavior with the real need.
2. For important or uncertain blocks, they invite the Product Owner to "pair-review" with them.
3. They test and question implicit choices, edge cases, journeys, ergonomics, value and alternatives. They can use agents to assist them (e.g. simulate user scenario on a browser). 
4. When they detect alignment problems:
   - For quick fixes, they ask the agent to implement them immediately.
   - For more complex issues, they document the problem and plan a more thorough resolution in a written report.
6. They pass the report to the agent to let them modify the application, the relevant documentation, the proposed tests and the functional map. 
7. Once the agent has implemented the changes, the product engineer reviews them to ensure they align with the report and the intended behavior of the block.

**Working on a block of the technical map** (a module or a component):

1. The developer and their agents examine the architecture, performance, security and maintainability of the block.
2. When they detect an alignment problem or a deviation from the intended architecture or quality standards:
   - For quick fixes, they ask the agent to implement them immediately.
   - For more complex issues, they document the problem and plan a more thorough resolution in a written report.
3. They pass the report to the agent to let them modify the code, the technical documentation, the tests and the technical map.
4. Once the agent has implemented the changes, the developer reviews them to ensure they align with the report and the intended architecture and quality standards.

**Closing a block**, on either map:

- Once humans are confident with a block, they record the alignment of the block with the requirements and constraints.
- Time spent is logged and remaining effort re-estimated if needed (see [Progress and forecasting](07-progress-and-forecasting.md)).
- This status change is recorded in the code repository.
- The maps, indicators and forecast are regenerated from the repository, without any ceremony.
- A decision can also send it back to "uncertain / to revisit".

A block is never done once and for all: the other role's work can make it drift, and the drift brings it back to its owner's attention. The cycle ends on what was understood and validated, not on a promised increment.

A section of the software is considered ready when both roles have reviewed and validated it.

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

## Acceptance

**Acceptance runs one cycle behind.** At the end of each cycle, the features validated twice form a batch, frozen by a Git tag. During the next cycle, the client accepts that batch on the frozen state, at its own rhythm, while the team works on the new scope. The Product Owner leads the acceptance and involves whoever it requires: internal testers, stakeholders, management.

```text
Team:        [ cycle 1 ][ cycle 2 ][ cycle 3 ]
Acceptance:             [ batch 1  ][ batch 2  ]
```

**Its results arrive in one batch, at the end.** Accepted features are ready for production. Each **comprehension gap** sends the blocks concerned back to "uncertain / to revisit", with the gap explained, and enters the next scope decision like any other topic. Nothing reaches the team during its cycle.

**Validation and acceptance are distinct.** The product engineer and the developer validate during the cycle; the client accepts after it. During the cycle, the Product Owner accepts nothing: they work on comprehension with the product engineer, which is where most gaps surface early.

When the context requires it, for contractual or regulatory reasons, acceptance can cover several cycles at once, as a release acceptance, with the same offset.

## Deployment

**An accepted feature is ready for production**, provided its validations still hold: a drift that later calls one of them into question makes the feature wait for a new validation.

**Production requirements** (security, performance, observability, compliance, reliability) are part of the developer's validation criteria. Cross-cutting ones are technical blocks of their own: a feature that depends on a production block not yet validated is not deployable.

**The method does not set how accepted features reach production.** The team chooses what suits the project: continuous deployment, a release per cycle or a release after a multi-cycle acceptance.

**Suggestion: feature flags.** If every feature ships behind a flag, code can reach production continuously while only accepted features are active. The flag state can then be derived from the map, which becomes the list of active features. Flags also allow activating a feature for a few users only, for instance during a [user test](#user-testing).

## Consolidation and possible rebuild

Once comprehension is stable enough, the team decides whether the V0 is a maintainable base or whether to **rebuild from scratch** with agents, from the validated specifications, the map, decisions and behavior tests. A rebuilt block must be validated again before its feature is deployed.

## Steering loop

```text
framing (once)
  → cycle scope
  → V0 of the scope and its maps
  → regenerated maps + drift of each block since its validation
  → "I'm blocked" / "others are waiting on me" views
  → block work: explore, or plan before building; unblocking actions
  → human validations
  → features validated twice: tagged for acceptance during the next cycle
  → time spent and revised remaining effort
  → burndown/burnup and completion window
  → new topic selection
  → end of cycle: cooldown, review, previous cycle's acceptance results, retrospective, next scope
```

Every scope or validation change goes back into this loop and stays recorded in history.
