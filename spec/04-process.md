# 4. Process

## Phase A — Intake and light technical framing

- **Inputs:** requirements document, known business goals, initial constraints.
- **Work:** a developer proposes an architecture and identifies the main risks, without freezing every choice before seeing the product.
- **Output:** technical assumptions sufficient to start generation, with their uncertainties.

## Phase B — "Night shift" V0 generation

One or more agents broadly implement the requirements, producing:

- a first explorable application, not presumed production-ready;
- a **V0 of the comprehension map**, containing every known element, **initially marked as uncertain and unvalidated**;
- questions, assumptions and choices to challenge (business, data, architecture, interfaces, dependencies);
- a first set of tests whose expectations do not yet count as human validation.

The goal is to quickly get a **discussion surface** and a more concrete view of the project's difficulties.

## Phase C — Comprehension loops per feature or journey

The map guides the selection of next topics, **primarily by uncertainty, structural risk and dependencies**, not only by what is easy to code. For each coherent slice:

1. The product engineer and the Product Owner explore the V0 and confront its behavior with the real need.
2. They question implicit choices, edge cases, journeys, ergonomics, value and alternatives.
3. The agent modifies the V0, the relevant documentation, the proposed tests and the map data.
4. The developer and their agents examine the architecture, performance, security and maintainability implications.
5. Humans review a **comprehension diff**: changed assumptions, proposed decisions, affected tests, dependencies and impacted validations.
6. Explicit validations are recorded; a decision can also send an element back to "uncertain / to revisit".

These steps form a comprehension cycle, **not** a mandatory per-sprint delivery cycle.

### Coordination and forecasting in each loop

- **Sessions** take place in the participants' decision windows and cover one coherent topic, opened by a re-entry briefing (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)).
- **Before** choosing topics: check blockers and expected interventions to select work that is actually accessible, or an action that unblocks other elements.
- **After** the session: record decisions and evidence, update pending requests, log time spent and re-estimate remaining effort if needed.
- Then refresh indicators and the forecast, without imposing a sprint or an extra ceremony.

## Phase D — Experiments and user testing

- **Disposable technical prototypes** can be built in parallel, for instance in a fork of the V0, to test an architecture, performance or an integration.
- **User milestones** test sufficiently coherent journeys, uncover comprehension errors and revise the map, rules and tests.
- Lessons are kept even when experimental code is abandoned.

## Phase E — Consolidation, quality and possible rebuild

Once comprehension is stable enough, the team decides whether the V0 is a maintainable base or whether to **rebuild from scratch** with agents, from the validated specifications, the map, decisions and behavior tests.

Production requirements (security, performance, operations, compliance, coverage and reliability) still need explicit validation. The map is not automatic proof that these requirements are met.

## Overall flow

```text
Client requirements (assumptions, not truth)
                 +
         Architecture study
                 ↓
     Agents: broad V0 + questions
     + V0 map (everything uncertain)
                 ↓
     Versioned comprehension map
                 ↓
 Topic selection: risks + uncertainties
                 ↓
 Product Engineer ↔ Product Owner
       ↕                 ↕
  Coding agents      Business feedback
       ↕
 Developer ↔ technical review agents
                 ↓
 Docs + decisions + tests + map updated
                 ↓
         Human validations
                 ↓
     Enriched map, risks reassessed
            ↺ new loops
                 ↓
  User milestones + production quality
                 ↓
   Keep/improve the V0 OR rebuild
  from validated knowledge and tests
```

## Steering loop

```text
map
  → "I'm blocked" / "others are waiting on me" views
  → unblocking actions and explorations
  → human validations
  → time spent and revised remaining effort
  → burndown/burnup and completion window
  → new topic selection
```

Every scope or validation change goes back into this loop and stays recorded in history.
