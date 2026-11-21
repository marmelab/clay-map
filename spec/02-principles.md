# 2. Ambition and principles

## Target situation

Clients often arrive with a detailed requirements document, sometimes AI-generated and barely proofread. It is **good raw material**, but it contains useless details, ambiguities, unverified assumptions and sometimes wrong directions. Treating it as a fixed truth would reproduce some of the V-model's flaws.

## Ambition

The method shifts the steering: **make the product explorable very early, organize the acquisition and validation of human comprehension, keep the remaining work visible, and proceed at a pace the team can sustain**. Its center of gravity is a [comprehension map](05-comprehension-map.md) rather than a backlog.

Get **very quickly to a V0 application**, not to declare the product almost done, but to materialize the requirements, reveal their inconsistencies and speed up discussions.

The real capital accumulated during the project consists of **understood business rules, explained decisions, verified assumptions, behavior tests and technical knowledge**. This capital must make it possible, if needed, to **rebuild the application from scratch** with agents. The V0 can also be kept and gradually become the final product if its quality allows: rewriting is not mandatory.

The method combines fast AI-driven exploration with human validation and steering by uncertainty reduction, inspired by Lean Startup, without giving up what agile brings: closeness with the Product Owner, continuous adaptation, experimentation, coordination, visibility and user testing. Agents adapt to the human rhythm, not the other way around (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)).

## Founding ideas

These principles express the spirit of the method, in the manner of the agile principles. Their wording is open to challenge.

1. **Comprehension is the value, not speed.** A complete application generated in a day is within anyone's reach and understood by no one. Progress is measured by knowledge that is understood and validated, not by the amount of code produced or how fast it appears. Agents adapt to the human rhythm, not the other way around.
2. **Human slowness is a feature, not a bug.** Some problems only surface, and some solutions only take shape, through the slow work of human cognition: going back over a topic, letting an idea mature, noticing what feels off. The method does not try to bring humans up to machine speed; it looks for deliberate ways to slow down where it matters. It follows that the machine does not dictate the phases of human work: each person chooses the order and pace at which they tackle problems, because they are responsible for quality and know how to reach it.
3. **Explore on tangible software, validate explicitly.** An early V0 turns intentions into explorable situations; agents multiply proposals and experiments; humans own business and technical trade-offs.
4. **Make knowledge outlive the code.** Rules, decisions, evidence and behavior tests are the project's capital; the implementation can evolve or be rebuilt.
5. **Keep uncertainty visible.** An untested assumption remains an assumption, a validation can be called into question, and the forecast shows its own uncertainty.
6. **A two-person team, synchronized by Git.** A product engineer and a developer, assisted by agents, each steer their share of the product on their own map, without waiting for the other. Every intervention lands as a commit; the maps, their drift and the deployable features are computed from Git.

## Working rules

1. **V0 from day one, over the full announced scope.** From the requirements and architecture assumptions, one or more agents running a *night shift* implement a broad first version. Its low cost is a starting hypothesis to be tested, not a promise of quality or completeness. That one-day V0 has no value as a deliverable; its value lies in the questions it raises.
2. **The app is a living specification and an exploration medium.** It shows what the text really implies, prompts questions and tests decisions. It is modifiable and potentially disposable.
3. **Implicit decisions matter as much as code.** Agents surface the questions, choices, assumptions and alternatives they encounter during generation, especially those with business or technical consequences.
4. **A coded feature is not a finished feature, and a feature validated twice is deployable.** A feature progresses when it has been reworked, examined and validated by the people concerned. Once the product engineer has validated it functionally and the developer technically, it is ready to deploy, behind a feature flag; the method does not set the deployment pace (see [Deployment](04-process.md#deployment)).
5. **Knowledge outlives code.** Structured documentation, decisions, the map and functional or contract tests must be able to guide a reimplementation. Unit tests coupled to an implementation are more easily disposable.
6. **Validation is explicitly human.** Agents produce, critique, compare and prepare reviews; they cannot grant themselves a final business or technical validation.
7. **Tests are protected.** Any test change proposed by an agent requires explicit validation by the product engineer. If it changes a business rule or a previously approved behavior, the Product Owner must also decide.
8. **The comprehension maps are central and alive.** A functional map for the product engineer and the Product Owner, a technical map for the developer, both representing uncertainties, dependencies and validations. Within a cycle, they replace the backlog as the main steering source.
9. **The maps are *as code*.** Every file carries a functional tag and a technical tag; a script regenerates both maps from any state of the repository and shows, block by block, how much each block changed since it was last validated (see [Two maps, one repository](05-comprehension-map.md#two-maps-one-repository)).
10. **Validations are revisable.** A change to a dependent element can weaken an earlier achievement; the map flags it and may call the status into question.
11. **Blockers and pending requests are part of the map.** Each role sees what prevents them from moving forward and the interventions others expect from them, with owners, actions and resolution conditions (see [Coordination](06-coordination.md)).
12. **Progress and completion are forecast from validated comprehension.** Remaining effort per feature and role, human time spent, actual validation pace, capacities and dependencies feed charts and a revisable completion window. Reopenings, uncertainty and scope changes stay explicit (see [Progress and forecasting](07-progress-and-forecasting.md)).
13. **Priority is decided per cycle, not continuously.** Work runs in time-boxed comprehension cycles of a few weeks. The scope is chosen at the start of each cycle; inside it, nobody reopens the priority question and each participant freely chooses their topics, the order in which they tackle them and their pace (see [Comprehension cycles](04-process.md#comprehension-cycles)).
14. **Human attention is protected.** Agents batch their requests for the decision windows each person chooses, keep working on documented assumptions instead of waiting, and stop producing items to validate when a person's attention budget is reached. Only explicitly urgent matters interrupt (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)).

## Adopted functions and mechanisms to test

The following functions are part of the method: the two maps synchronized through Git, time-boxed cycles with priority decided between them, deployability derived from the double validation, the two coordination views per role, lightweight time logging, revisable estimation of remaining effort, forecasting with uncertainty, and the protection of human attention (decision windows, non-blocking agents, attention budgets).

However, the data schemas, precise states, aggregation formulas, forecasting models and attention settings described in chapters [5](05-comprehension-map.md), [6](06-coordination.md), [7](07-progress-and-forecasting.md) and [8](08-knowledge-capital-and-safeguards.md) are **proposals** to be tested, not settled specifications.
