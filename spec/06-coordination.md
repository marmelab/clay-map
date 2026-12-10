# 6. Coordination and blockers

The map takes over the backlog's coordination function. It makes blockers, blocking dependencies and input requests between participants visible. The code repository serves as the central source of truth for the project's state and progress.

## No Reviews, No Pull Requests

Although the core coordination channel is the code itself, the Product Engineer and the developer do not seek approval of the other party for their changes. They push their changes directly once they're confident that it improves the alignment of the zone they're working on. 

They may require a second opinion on complex or uncertain changes, or decisions that have significant impact on the project. In this case, they can call outside specialists to assist them.

So the git workflow is more akin to trunk-based development, where changes are integrated directly into the main branch, than to a traditional pull request-based workflow.

## Two views per role

Each participant identifies themselves as a person with an active role — Product Owner, product engineer or developer — and has two complementary views over the same data:

- **"I'm blocked by others"**: elements they want to move forward on but where a specific action is prevented; the cause, the expected counterpart, the required intervention and the condition to resume are visible.
- **"Others are waiting on me"**: questions, decisions, reviews, accesses or validations they are responsible for, with the people and features waiting, and the direct or indirect impact of their intervention.

Assignment rules:

- A role routes a request; an **identified person** owns it.
- If the owner is not known yet, the request remains visible as "to be assigned".
- A request addressed to a silo, a supplier, an outside specialist or end users includes a contact or an internal relay.
- A person holding several roles can check each of them or a consolidated view, without duplicating requests.
- The views are **pull-based**: people consult them during their decision windows. Only explicitly urgent requests interrupt (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)).

The views show what awaits whom; they are not a messaging channel. The method adds no communication tool: people settle requests by talking to each other.

## Examples of expected interventions

These examples illustrate the responsibilities described in [Roles](03-roles.md); they do not make every role mandatory on every topic.

| Active role | "I'm blocked by others" | "Others are waiting on me" |
| --- | --- | --- |
| Product Owner | Waiting for a demo from the product engineer, a feasibility study from the developer, or user feedback in order to decide | Run the acceptance of the previous cycle, clarify a business rule, settle an edge case, grant access to users, review the business decisions made without them |
| Product engineer | Waiting for a business decision from the PO, a technical conclusion from the developer, or evidence needed for a review | Prepare an explorable journey and a comprehension diff, phrase a decidable question, coordinate a review, explicitly validate a test change |
| Developer | Waiting for a rule to be clarified, a reference scenario from the product engineer, an access or an external decision | Review an architecture, resolve a technical uncertainty, provide an experiment or evidence, validate an important technical conclusion |

## Input request record

> **Proposal to be tested.**

Each request is attached to the map, with a stable identifier and:

- **the element and the prevented action**, the dimension involved (functional, technical, validation, access, etc.) and the concrete reason;
- **the requester and the blocked participants**, the role solicited, the person responsible for the answer and any contributors;
- **the expected intervention**, phrased as a verifiable action, with links to the question, decision, test or evidence;
- **the release condition**, and the person entitled to confirm it is met;
- **the state**, the opening date, the last update and, if useful, a desired or announced date with its reliability;
- **the dependencies involved and their impacts**: direct blocker, indirect chain, elements still accessible despite the blocker;
- **the history** of answers, owner changes, resolutions, cancellations and reopenings.

A single request shared by several features remains one request linked to several elements. The map derives intervention lists from these relations: it does not create a second, independent backlog to maintain.

## Coordination states

> **Proposal to be tested**, distinct from comprehension states.

```text
open / to be assigned
  → assigned, awaiting input
  → in progress
  → answer provided, to be reviewed
  → released
```

A request can also become **obsolete** (with an explicit reason, e.g. the need was withdrawn) or be **reopened** if its condition is no longer met.

- "Answer provided" is not enough to release a blocker: the requester or the entitled validator checks the resume condition.
- An agent can prepare the answer and propose an update; it does not grant human validation in place of the PO, the product engineer or the developer.
- A released request does not automatically make the feature validated.

**A blocker is a coordination state layered on top of the comprehension dimensions.** A feature can be business-validated, still technically uncertain, and awaiting a technical review. The map states precisely what is prevented; it avoids making the whole feature unavailable when another exploration can continue.

## Dependencies and propagation

- A dependency is not always blocking. Each relation states **which prerequisite is needed for which action or validation**.
- If A depends on B, the interface shows both directions: "A waits for B" and "B holds A back". It shows the root cause and indirect chains with the fading highlight of the [map](05-comprehension-map.md#visualization), plus a readable list of impacts.
- A resolution triggers a recomputation of induced blockers; a change can conversely reopen a request or flag a validated zone, whose owner then keeps the validation or sends the zone back to *to validate*.
- Propagation flags potentially affected elements, without blindly invalidating every neighbor in the graph. Final validation remains human.
- Waiting cycles and requests without an owner are visible so they can be arbitrated.

Still to be designed: see [Open questions — Blocker workflow](10-open-questions.md#blocker-workflow).
