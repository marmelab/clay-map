# 3. Roles and responsibilities

## Product Owner — client side

The name is borrowed from Scrum. Here, the Product Owner sits on the client side and owns business decisions.

- Highly available throughout the project (order of magnitude: **half-time**, to be adjusted per project).
- Holds business knowledge, needs, constraints and functional dependencies; decides on expected behavior.
- Works regularly, almost as *product pair programming*, with the product engineer on the V0: "is this what you wanted?", "which edge cases are missing?", "why this rule?".
- Contributes to the order of explorations with the product engineer; arranges access to end users.
- Validates behavior changes and tests that express business rules.

## Product engineer — delivery side

- Drives the agents to build and then transform the V0.
- Facilitates **understanding of the real need**, rather than literal execution of the requirements.
- Explores journeys, ergonomics, edge cases, missing or useless features; proposes improvements.
- Proposes prioritization based on risks and uncertainties; confronts it with business dependencies and priorities alongside the Product Owner.
- Oversees updates to the map, decisions and tests; explicitly validates every change to tests.
- Prepares human decisions without having to read tons of Markdown.

## Developer — delivery side

- Carries out the initial study and proposes **target architecture assumptions**.
- Steers technical soundness: layer choices (frontend, backend, database), performance, number of queries, security, technical debt, quality and production operability.
- Sets up and improves the **agentic harness**: context, tools, guardrails, scripts, checks and verification loops.
- Has technical choices, test coverage and non-functional constraints reviewed; humanly validates important technical conclusions.
- Detects cross-cutting risks and their impact on features, together with agents.

## Shared coordination and forecasting responsibilities

Each human participant:

- checks their two waiting views (see [Coordination](06-coordination.md)) during their decision windows, takes on the requests assigned to them and makes their availability visible;
- chooses their decision windows, attention budget and focus blocks (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics));
- contributes lightweight time logging and re-estimation of their remaining effort; the product engineer facilitates consolidation (see [Progress and forecasting](07-progress-and-forecasting.md));
- explicitly redirects a request that belongs to someone else, without it disappearing from the map.

Agents prepare updates and computations; humans remain responsible for the estimates and validations that commit them.

## AI agents — instrumented collaborators, not validation authorities

- Generate the V0, evolve the application and maintain the associated artifacts.
- Surface assumptions and decisions; propose targeted experiments, tests and map updates.
- Some can play an **adversarial role**: hunting for inconsistencies, reasoning gaps, regressions and hidden impacts. Their agreement is not proof: they may share the same biases.
- Prepare concise **comprehension diffs** for humans.
- Adapt to the human rhythm: deliver requests in batches for decision windows, grouped by topic; keep working on documented assumptions rather than waiting; respect attention budgets and focus blocks; prepare re-entry briefings.

## End users

- Take part in **occasional UX and business trial milestones**, once coherent journeys are mature enough. They cannot be involved continuously, nor be expected to judge very unfinished screens.
- Their feedback feeds decisions, tests and validation states.
