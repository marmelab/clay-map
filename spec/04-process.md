# 4. Process

> **TL;DR** — Agents draft the whole scope at once; humans spend the cycle understanding and validating it.
>
> - **Cycle:** work runs in fixed cycles of two or three weeks, in three moments (framing, alignment, checkpoint) followed by a cooldown. Time is fixed, and the scope is sized to human capacity: it can shrink, never grow.
> - **Framing:** a short session sets the scope, assumptions and open choices, then agents generate a first draft of the whole scope, with a functional map and a technical map.
> - **Alignment:** for most of the cycle, the product engineer and the developer each refine the V0 zone by zone on their own map, without waiting for each other, at a review depth proportional to the cost of an error.
> - **Validation:** a zone is validated when its owner can explain it and vouches for it. The agent checks the account against the repository and records everything else.
> - **Acceptance:** the Product Owner can look at the work at any time, but commits only at acceptance, as a batch, during the next cycle. The Product Owner never blocks the build. Gaps return to the next scope decision.
> - **Users and production:** user testing happens when enough hypotheses are waiting, and only accepted features are active in production.
>
> The method asks three things of humans: understand, decide and vouch. Agents take care of everything else, including the records. A cycle ends on what was understood and validated, not on a promised increment.

## Comprehension cycles

Work runs in **comprehension cycles** of two or three weeks. The team picks one length at the start of the project and keeps it. The cycle sets the rhythm of drafts, alignment, retrospectives and team meetings, and so fixes the ratio between meetings and production. As in Agile methods, each cycle ends with a retrospective, which allows continuous improvement.

A small project may need a single cycle. A large requirements document must first be split into several cycles, and that split is already a prioritization.

Every cycle goes through the same moments:

```text
[ framing ][ alignment                              ][ checkpoint ][ cooldown ]
  1-2 days   most of the cycle
```

Three rules hold throughout the cycle:

- **Time is fixed, scope is variable.** The scope fits human capacity, not agent capacity. It can shrink during the cycle, never grow. The cycle's limited human capacity gives back the argument to say "no" that cheap code took away.
- **All topics share the same priority.** Priorities decide what goes into the next cycle and what doesn't. They do not set the order of work within the cycle: participants pick their topics freely.
- **An urgent matter that cannot wait for the next cycle is taken immediately.** It must meet the urgency criterion agreed by the team (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)), and its use is tracked.

Changes by the other role, acceptance gaps and user testing results can send zones back to *to validate*, and they re-enter this loop. Every scope or validation change stays recorded in history.

## Framing

Some clients arrive with a detailed requirements document, sometimes AI-generated and barely proofread. It is **good raw material**, but it contains useless details, ambiguities, unverified assumptions and sometimes wrong directions. Treating it as a fixed truth would reproduce some of the waterfall's flaws. Other clients arrive with a vague brief that says little about the solution.

Framing opens the cycle. It starts with a session that aligns the client and the team on the scope, goals, constraints and open choices that will guide the V0 generation.

- **Inputs:** requirements document or brief, known business goals, initial constraints.
- **Scope decision:** the Product Owner and the product engineer, with the developer, choose the features, journeys and technical topics the cycle will cover. They weigh business value, deadlines, budget and dependencies, along with the acceptance the Product Owner will run during the cycle. They also state what goes first if the scope must shrink.
- **Assumptions:** the three of them sketch the main directions of that scope. On the business side: actors, main rules, ambiguities and the **solution choices the brief leaves open**. On the technical side: architecture and main risks. The Product Owner clarifies the context and makes an initial decision on any major uncertainty.
- **Output:** a scope, functional and technical assumptions sufficient to start the V0 generation, with their uncertainties, and the open choices the V0 must not settle alone.

The session usually takes two to four hours. The Product Owner takes part at least in the scope decision; their presence for the rest is recommended, unless the inputs are clear enough.

Framing does not aim at a precise description of all requirements or of the final solution. Like Lean Startup, Product Atlas postpones decisions until there is enough evidence and understanding to make them reliably. The initial requirements or brief are good enough to start, even if they are incomplete or partially incorrect.

One exception: **what must last is planned before it is built**. From the framing, an agent proposes a plan for the parts the rest will rely on, typically the data model and the architecture. The developer approves it before the generation starts.

In later cycles, the session is shorter. It starts from what the project has learned rather than from the brief: the state of the maps, acceptance gaps, user testing results and open questions. Besides assumptions and open choices, it lists the ready zones the new scope will touch. The V0 may modify only those; it builds on the others without changing them.

## V0 generation

One or more agents broadly implement the cycle's scope based on the framing. This work takes a long time but needs no human presence, so it can run overnight. It produces:

- an explorable application, complete but not presumed production-ready;
- a first set of automated tests, whose expectations do not yet count as human validation;
- a list of questions, assumptions and choices to challenge (business, data, architecture, interfaces, dependencies), each tagged on the zone it concerns, or on the one with the most dependents when it spans several;
- both comprehension maps for that scope, with every known element marked *to validate*;
- a proposed review depth for each zone, which the map owner confirms or corrects;
- ideally, several variants where the brief leaves the solution open, so that the V0 does not anchor the discussion on the agent's first choice.

The V0 is a concrete basis for discussion, not a finished product. It gives an early view of the project's difficulties. It does not need to be polished, but it must cover the whole scope of the cycle well enough to allow meaningful exploration and feedback. It is usually populated with fake data to simulate real scenarios.

**Keep, discard or split.** The product engineer and the developer take a first look at the V0 and judge whether it is a workable basis. If it is not, they discard it and have it regenerated from a corrected framing, or split the scope into smaller units.

The Product Owner can explore the V0, and the work in progress after it, whenever they want, ideally with the product engineer. It is shown as a list of doubts to settle, not as a demo. **Looking does not commit**: only [acceptance](#acceptance) does.

## Review depth

Nobody can read everything agents produce, so human attention goes where an error costs the most. Each zone carries a **review depth**, recorded on the map:

- **Light:** the zone has little consequence (styling, wording, internal tooling). The map owner reads an agent-prepared summary and samples the result.
- **Standard:** the map owner walks through every behavior of the zone, through the UI or through the code.
- **Deep:** the zone touches data, money, permissions, security, infrastructure, an irreversible action or a large number of dependents. The map owner reviews it exhaustively, possibly with an outside specialist.

Agents propose a depth at V0 generation, from the zone's criticality and the number of zones that depend on it. The map owner decides. A depth can be raised at any time, and lowered only with a stated reason. The depth sets both the effort estimate and how much the owner must be able to explain to [validate the zone](#validating-a-zone).

## Capacity check

Framing ends with a capacity check, once the V0 exists. Agents propose an order of magnitude of comprehension effort for each zone, from its review depth. Each role corrects it and compares the total with its available capacity in the cycle (see [Progress and forecasting](07-progress-and-forecasting.md)). If it does not fit, the Product Owner and the product engineer trim the scope in the order decided beforehand. What is trimmed stays inactive, unvalidated V0 material until a later scope takes it up.

## Alignment work, zone by zone

Within the cycle's scope, each role works on its own map, one zone at a time. The product engineer and the developer do not wait for each other.

**Choosing a zone.** Each role picks its next zone freely, guided by uncertainty, structural risk and dependencies. Starting with the foundations (data, authentication, infrastructure) usually pays off, since everything else rests on them. Each role also looks at the zones the other role changed since their validation (see [Validation and drift](05-comprehension-map.md#validation-and-drift)), then at open [input requests](06-coordination.md#input-requests), to pick a zone that isn't waiting for an answer, or to answer a request that others are waiting for.

**Working on a zone.** Both roles follow the same steps:

1. **Explore** the zone at its review depth, including the questions, assumptions and variants the V0 tagged on it.
2. **Challenge** what the agent produced, with the help of agents if needed.
3. **Fix** alignment problems, in one of two ways. A small fix is made live with the agent. A larger one would keep its owner waiting on the agent and answering its questions, so it goes on a **punch list** instead: a few lines, typed or dictated, saying what is wrong and what is expected. The agent works through the list in a batch, outside working hours, and modifies the application, the documentation, the tests and the map. In both cases, if a fix changes a behavior or a rule, the agent records it as a decision. When the same agent error keeps coming back, the lasting fix is often a rule in the agent harness.
4. **Review** the agent's changes against the intended result, and against the punch list when they come from a batch.

What differs is the entry point and the questions asked:

| | Product engineer | Developer |
| --- | --- | --- |
| **Zone** | A feature or a journey of the functional map | A module or a component of the technical map |
| **Explores** | The user interface, like a real user, comparing each behavior with the actual need | The code: its structure, dependencies and behavior |
| **Challenges** | Implicit choices, edge cases, journeys, ergonomics, value, compliance, alternatives, generated documentation | Architecture, performance, security, maintainability, test coverage, complexity, technical debt |
| **Agents can help by** | Simulating a user scenario in a browser | Exploiting a spotted vulnerability |

**Business decisions.** The product engineer settles a business question alone when the answer follows from a source: the brief, the framing, an earlier decision or a user test. Otherwise, they ask the Product Owner and move on to other zones while waiting. The Product Owner never blocks the build: if the answer has not come by the end of the cycle, the product engineer decides provisionally and the agent flags the decision for [acceptance](#acceptance).

## Validating a zone

Feeling confident is not enough: a tired person validates without understanding, and that validation looks just like a real one. A checklist does not help, since it can be ticked without understanding. So validating a zone takes a single human act, the **explain-back**.

The map owner tells the agent, in their own words and without looking, what the zone does, its rules, its limits and its risks. The agent does the rest:

- it compares the account with the code, the tests and the decisions, and flags the gaps: a behavior the owner did not mention, a test that checks something else, a question tagged on the zone and still open;
- it runs an adversarial pass, hunting for inconsistencies, regressions and hidden impacts;
- it records the decisions the account reveals, links the tests that express a business rule to the decision behind it (see [Human controls](08-knowledge-capital-and-safeguards.md#human-controls)), and writes down what the owner knows and the repository does not, so that another person or an agent could take the zone over.

Each gap reopens the review on that point: the owner goes back to the zone, fixes it, or explicitly accepts the gap. **The zone is validated when no gap remains and its owner vouches for it.** The agent records the validation with the account and the repository state it applies to, logs the time spent and proposes a new estimate of the remaining effort (see [Progress and forecasting](07-progress-and-forecasting.md)). The maps, indicators and forecast are regenerated from the repository, without any ceremony.

The account grows with the review depth. A light zone needs none: the owner vouches from the summary and the sample. A standard zone needs a short one. A deep zone needs a detailed one, covering every rule and every way the zone can fail.

This rests on the honesty of the account and on personal accountability, not on control. It is a deliberate choice: the method prefers one act that cannot be performed without understanding to several proofs that can.

A zone is never validated once and for all: the other role's work can change it and bring it back to its owner's attention. The cycle ends on what was understood and validated, not on a promised increment.

## Converging

Working out of sync has a risk: each fix on one map touches zones on the other, and the cycle never settles. The method sets no numeric drift threshold. Two rules, applied by the agent, are enough.

- **A functional validation holds as long as the behavior holds.** If the behavior tests and business rules of a feature are unchanged and the tests pass, the product engineer's validation stands, however much the code moved underneath. Refactoring costs the product engineer nothing.
- **A technical validation is the developer's call.** When a validated technical zone changes, the agent summarizes what changed and why. The developer reads the summary in their next decision window (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)) and either keeps the validation or sends the zone back to *to validate*.

Many teams will also want a **stabilization** habit: in the last days of the cycle, changes that would reopen a zone validated by the other role are limited to fixing defects, and anything else waits for the next scope decision.

## Ready state

A feature is **ready** when it is validated on the functional map, the technical zones it rests on are validated too, each at its review depth, and every one of these validations still holds. It is the "definition of done" of Product Atlas.

Features become ready in no particular order, as a result of the functional and technical work combined. A zone can be validated without any change from the V0 if the agent's work was properly aligned. It can also be rebuilt from scratch, from the validated specifications, the map, the decisions and the behavior tests, if the code quality is insufficient or the architecture needs improvement. Agents do not regenerate the same behavior twice, so a rebuilt zone loses its validations and must be validated again on both maps.

The goal of a cycle is that its entire scope is ready, leaving no zone uncertain or incomplete.

## Checkpoint

The checkpoint closes the cycle. The team looks at three things.

**What is ready.** Ready features form the [acceptance](#acceptance) batch. Before the batch is frozen, an adversarial agent goes over it as a whole, hunting for what zone-by-zone work cannot see: interactions between features and inconsistencies across journeys. The other zones are not carried over automatically: they stay out of the batch, keep their state, and return to the next scope decision with their remaining effort. The team then decides whether to finish, rethink or drop them. This is the **circuit breaker**. The team also settles what to do with the [requests still unanswered](06-coordination.md#rules).

**The previous batch.** The team reads the acceptance results: accepted features, minor fixes made along the way, comprehension gaps and overturned decisions.

**The way of working.** The retrospective relies on what the agents recorded, not only on impressions:

| Signal | What it suggests |
| --- | --- |
| Zones often not ready at the checkpoint | The scope exceeds human capacity |
| Validations often reopened by the other role's work | Out-of-sync work costs more than it saves; settle the foundations first |
| Acceptance gaps on lightly reviewed zones | Review depths are misjudged |
| Business decisions overturned at acceptance | The product engineer decides too much alone |
| Many provisional decisions | The Product Owner is not available enough |
| Frequent urgent interruptions or topic switches | Attention is fragmented (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)) |

## Cooldown

The cooldown follows the checkpoint, and is not optional. The team only chooses its length, for instance one day in a two-week cycle. 

With agents, everything moves too fast, and the cooldown gives people room to breathe. Each person explores related topics of their choice: a developer who lacks the background to decide on real-time features may take a day to explore those technologies. Agents hold their requests. 

The cooldown is not the right moment to fix bugs.

## Experiments and outside expertise

Any participant can start an experiment or call in outside expertise when a zone needs it, without waiting for the end of the cycle.

- **Disposable prototypes** test an architecture, a performance hypothesis, an integration or an interaction, for instance in a fork of the V0. Lessons are kept even when the experimental code is abandoned.
- **Outside specialists** (UX designer, security expert, architect, accessibility or legal expert) are not part of the team. They are called on occasionally, on a precise issue. The request goes through the usual [input request](06-coordination.md#input-requests) with a named person. Agents prepare a briefing so that the specialist's time goes to judgment, not to discovering the project.

Their conclusions land in the repository like any other work: decisions, evidence, tests and tags. A specialist can validate a zone in their field. That validation is recorded on the zone and can be reopened like the others.

## Acceptance

Acceptance is not continuous as in Scrum. It is **delayed and batched**: at the end of each cycle, the ready features form a batch, frozen by a Git tag. During the next cycle, the client accepts that batch on the frozen state, at its own rhythm, while the team works on the new scope.

```text
Team:     [ cycle 1 ][ cycle 2 ][ cycle 3 ]
Acceptance:          [ batch 1 ][ batch 2 ][ batch 3 ]
```

The Product Owner leads the acceptance and involves whoever it requires: internal testers, stakeholders, management.

So that acceptance does not shrink to "does it work?", an agent prepares a short **acceptance guide** for the batch: what changed, the business decisions the product engineer made without the Product Owner (provisional ones first), and the few places where an error would cost the most and that deserve a real try. The Product Owner can overturn any decision. Accepting a feature means vouching for it, as validating does for the team.

Each piece of feedback takes one of two paths, the same as during alignment:

- **Minor fix.** If the fix changes neither a rule nor a behavior, the Product Owner asks the agent, which fixes it right away and lists it for the team's next checkpoint.
- **Comprehension gap.** Otherwise, the feature is rejected or the decision overturned: the zones concerned go back to *to validate*, with the gap explained, and enter the next scope decision like any other topic.

Accepted features are marked ready for production.

Acceptance results reach the product engineer and the developer at the checkpoint, not during their cycle. This protects the team's focus; it does not restrict what the Product Owner can see or ask. The offset has a cost: a gap found during acceptance is handled in the following scope decision, one to two cycles after the work was done.

The Product Owner hands over the results as a **test report**, in whatever form suits them. At the checkpoint, the product engineer or the developer gives it to an agent, which applies it to the repository. An accepted feature changes nothing there, since the maps stop at validation (see [Statuses](05-comprehension-map.md#statuses)). A rejected feature or an overturned decision sends the files of the zones concerned back to *to validate*, and the agent writes the gap down in a file tagged on the zone. When the report leaves it unclear whether a feature is rejected, the agent asks the Product Owner instead of deciding: rejecting is their call.

**Validation and acceptance are distinct.** The product engineer and the developer *validate* during the cycle. The client *accepts* after it.

When the context requires it, for contractual or regulatory reasons, acceptance can cover several cycles at once, as a release acceptance, with the same offset.

## User testing

End users' time is scarce, so user testing is not continuous. A session is only worth it when there is enough to learn from it.

- The map tracks **user hypotheses**: assumptions about usage, value or ergonomics that only end users can confirm. Neither the Product Owner nor the team can validate them in their place.
- A session is justified when enough user hypotheses are waiting, on journeys coherent and mature enough to be tested. The map shows how many are pending and on which journeys, so that the decision rests on evidence rather than habit.
- A session is decided with a cycle's scope, like any other priority (see [Comprehension cycles](#comprehension-cycles)). Its preparation (recruiting users, writing scenarios, stabilizing the tested journeys) is part of the cycle, and the responsibility of the whole team.
- The results update the map: hypotheses confirmed or refuted, zones sent back to *to validate* when a hypothesis is refuted, rules and tests revised.

## Deployment

Product Atlas sets one rule for production: **only accepted features are active**. A feature whose behavior changed since its acceptance goes back through acceptance before the change is active.

The default way to hold that rule is **feature flags**. Code reaches production with the trunk, and each feature stays inactive until it is accepted. The flag state follows acceptance, not the maps: the list of accepted features is the list of active ones. A rejected feature in a batch then blocks nothing: it simply stays off. Flags also allow activating a feature for a few users only, for instance during a [user test](#user-testing). A team may choose another means, such as deploying the accepted tag.

What the method discourages is continuous release, for three reasons:

- An agent-assisted team is so productive that the software would change many times a day, which harms end users.
- Continuous release means continuous acceptance, which contradicts acceptance in batches.
- Regressions in production interrupt the team's flow.

Production requirements (security, performance, observability, compliance, reliability) are part of the developer's validation criteria. Cross-cutting ones are technical zones of their own: a feature that depends on a production zone not yet validated cannot be activated.
