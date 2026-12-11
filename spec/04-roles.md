# 4. Roles and responsibilities

> **TL;DR** — A two-person team, working with a Product Owner on the client side, shapes the application with agents, understands it and answers for it.
>
> - **Product Owner (client side):** carries the business and the users' voice, decides scope and priorities, leads acceptance.
> - **Product engineer (provider side):** reshapes what the application does, without reading the code, and vouches for it on the functional map.
> - **Developer (provider side):** reshapes how the application is built, vouches for it on the technical map, and owns the agentic harness.
> - **AI agents:** build the application, update the maps, surface assumptions and challenge the work.
> - **Outside specialists and end users:** called on when needed, to validate a precise zone or test user hypotheses.
>
> An agent's approval never replaces a human validation.

## Product Owner — client side

Holds business knowledge, needs, constraints and functional dependencies, and carries the voice of end users. Highly available throughout the project (order of magnitude: half-time, to be adjusted per project), working almost as product pair programming with the product engineer.

**Responsibilities:**

- Talk to end users to gather feedback and understand their needs.
- Decide on expected behavior, trade-offs and priorities.
- Decide the scope of each [cycle](05-process.md#comprehension-cycles) with the product engineer.
- Answer the business questions the product engineer cannot settle alone.
- Lead the [acceptance](05-process.md#acceptance) of each cycle's features, and of the business decisions made without them, during the next cycle, with internal testers, stakeholders or management as needed. Report comprehension gaps and overturn decisions when needed.

## Product engineer — provider side

Owns the functional side of the software and drives agents to build and transform it from a functional standpoint, without looking at the code. Works regularly with the Product Owner and the developer.

**Responsibilities:**

- Oversee the build of the initial software draft (V0), then reshape it day after day with agents: rethink journeys, merge or remove screens, change rules, until the application answers the need.
- Uncover the real need, rather than executing the requirements literally.
- Explore journeys, ergonomics, design, edge cases, accessibility, compliance, missing or useless features, and turn what they find into changes.
- Propose each cycle's scope based on risks and uncertainties, and confront it with business dependencies and priorities alongside the Product Owner.
- Validate that features and documentation match the cycle scope.
- Settle business questions when the answer follows from a source (brief, framing, earlier decision, user test); ask the Product Owner otherwise, without blocking the build (see [Business decisions](05-process.md#alignment-work-zone-by-zone)).
- Maintain the [functional map](06-comprehension-map.md) without waiting for the developer. When a decision or a [behavior test](09-knowledge-capital.md#protecting-behavior-tests) changes on a validated zone, decide whether the validation still holds.
- Prepare human decisions so they don't require reading tons of Markdown.

## Developer — provider side

Owns the technical side of the software and drives agents to restructure, simplify and strengthen the code. Ensures the code is production-ready, without working on production environments directly. Works regularly with the product engineer and other stakeholders to stay aligned with functional changes.

**Responsibilities:**

- Carry out the initial technical study and propose the target architecture.
- Reshape the code of the draft day after day, with agents or by hand: restructure modules, remove duplication, replace fragile parts, until the team can build on it.
- Ensure the software is technically solid: layer choices (frontend, backend, database), performance, number of queries, security, technical debt, maintainability, quality and production operability.
- Review and validate technical choices, non-functional constraints, and the alignment of code and architecture with functional and technical requirements.
- Detect cross-cutting risks and their impact on features, together with agents.
- Set up and improve the agentic harness: context, tools, guardrails, scripts, checks and verification loops.
- Maintain the [technical map](06-comprehension-map.md), organized along the code tree, without waiting for the product engineer.

## AI agents

Instrumented collaborators that prepare updates and computations; humans remain responsible for the review depths and validations that commit them.

**Responsibilities:**

- Generate the first draft, evolve the application and maintain the associated artifacts.
- Update the maps according to changes in the code.
- Surface assumptions and decisions; propose targeted experiments, tests and map updates.
- For some, play an adversarial role: hunt for inconsistencies, reasoning gaps, regressions and hidden impacts. Their agreement is not proof: they may share the same biases.
- Prepare short summaries of changes and [re-entry briefings](07-coordination.md#protecting-attention) for humans.
- Adapt to the human rhythm: publish questions without notifying anyone, and interrupt only for [urgent matters](07-coordination.md#urgency).
- When nobody is there to answer a question, weigh the cost of a wrong guess. If it is easy to correct, such as the date of a reminder, guess, write the assumption down on the zone and continue. If other zones or existing data depend on it, such as counting leave in days or in hours, write the question down and continue with the rest.

## Outside specialists

UX designers, security experts, lead developers, architects or other specialists are not part of the project team. They are called on occasionally on a precise zone (see [Experiments and outside expertise](05-process.md#experiments-and-outside-expertise)) when the product engineer or the developer requires their expertise.

**Responsibilities:**

- Answer a briefing and a precise question with decisions, evidence or tests committed to the repository.
- Validate a zone in their field of expertise when asked; that validation is recorded like the others.

## End users

The only ones who can confirm or refute a user hypothesis. They cannot be involved continuously, nor be expected to judge very unfinished screens.

**Responsibilities:**

- Take part in user tests, when enough user hypotheses are waiting on journeys mature enough to be tested (see [User testing](05-process.md#user-testing)).
- Provide feedback that feeds decisions, tests and validation states.
