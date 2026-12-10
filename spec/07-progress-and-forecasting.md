# 7. Progress and forecasting

The map comes with an instrument for forecasting completion. It covers the human comprehension that remains to be acquired and validated, with lightweight time logging, revisable estimates and observation of the actual validation rate. It complements the map and the coordination views.

The formulas and models in this chapter are **proposals to be tested**.

## What "fully validated comprehension" means

The target is **the set of required validations over an identified, versioned scope**, according to the dimensions applicable to each feature: business, technical, and user feedback when required.

- Criteria and validators are explicit.
- A validation only counts if its evidence and the version it applies to are recorded and remain valid.

This target means neither absolute knowledge of the product nor an automatic go-live date. Production requirements (see [Deployment](04-process.md#deployment)) keep their own criteria; if they are part of the tracked target, they appear explicitly in the map. Unknowns discovered along the way can change the scope and push back its completion.

## Remaining effort per feature and per role

For each feature, humans revise **the comprehension and validation effort still needed**, broken down between Product Owner, product engineer and developer.

- The estimate includes, as relevant, exploration, clarification, evidence preparation, review and validation.
- It is expressed in a common unit, for instance person-hours, with date, author, assumptions and degree of uncertainty; a low / central / high range can be used.

Aggregation rules:

- Total remaining effort is the sum of the remaining effort of non-redundant elements in the scope. A parent zone and its children are never summed together.
- A shared cross-cutting topic is counted once, either as its own element or according to an explicit allocation rule.
- A two-hour session with the PO and the product engineer amounts to four person-hours; it also requires a shared two-hour slot in the calendar.

The remaining estimate is **independent of time already spent**: two hours of discussion can resolve an uncertainty, conclude nothing, or uncover a bigger problem. Remaining effort can therefore decrease, stay flat or increase.

- An unestimated element is displayed as unknown, never treated as zero.
- A zero estimate without the required validations obtained is an anomaly to investigate, not a completion.

## Lightweight time logging

At the end of a session or during a short regular check-in, each participant logs **date, map element, role exercised, duration and activity type** (exploration, clarification, review, validation, rework), with a link to a decision or evidence if useful.

- A simple split is enough for a session covering several elements; minute-level tracking is avoided.
- Human time spent and agent execution time are kept separate.
- **Calendar waiting time** is tracked through blocker dates, without being counted as human effort spent.

The goal is to understand available capacity and bottlenecks, then recalibrate estimates. This data is not an individual productivity ranking.

## Three complementary measures

| Measure | What it provides | Limit to make visible |
| --- | --- | --- |
| Human time spent, per element and role | Effort actually invested, comparison with estimates, better knowledge of capacity | Is not proof of acquired comprehension |
| Re-estimated remaining effort, per element and role | Workload still expected to reach the required validations | Can increase without regression of completed work, through discovery or re-estimation |
| Human validations obtained and still valid | Verified progress, with evidence and actual acquisition rate | Depends on scope, element granularity and reopenings |

### Weighted progress percentage

A **reference weighting by estimated comprehension effort** complements the count of validated elements. On a given scope version:

```text
progress = weight of elements with all their required validations
           ÷ total scope weight
```

- Partial dimensions remain visible separately.
- Reference weights are kept to compare periods; they are not silently replaced by remaining-effort estimates.

### Actual validation rate

The rate measures elements or reference weight validated per period, also showing validations called into question and the **net rate**. It is measured on comparable elements and over an explicit window. This prevents slicing into small zones, removing scope or arbitrarily lowering an estimate from creating an illusion of acceleration.

## Completion date forecast

The forecast combines remaining effort, realistic availability per role, sessions requiring several participants, blocking prerequisites and the observed validation rate. It is recomputed after significant validations, re-estimations, a capacity change, a blocker release or a scope change.

**Capacity check.** For each role, divide its remaining effort by its actually available weekly capacity. The maximum of these durations is only a **lower bound**, before accounting for sequencing, shared slots and external waits. Summing all availabilities would hide, for example, a PO who has become the limiting factor.

**Rate check.** Project the remaining reference weight to validate at the recent net validation rate, in the same unit. Remaining hours are never divided by a number of validated features.

A gap between the two approaches is a prompt to revisit assumptions, capacity, rework and bottlenecks. Time spent helps explain and recalibrate these models; it is not enough to produce a date.

**In cycles.** Since cycles have a fixed length, the forecast window converts into a number of cycles, which is a range rather than a single figure. Available capacity leaves out cooldowns, which are not spent on the scope. The project ends after the last cycle and its [acceptance](04-process.md#acceptance).

The output shows:

- **a forecast completion date or window**, and the number of cycles it represents;
- the computation date and the scope concerned;
- availability assumptions and determining blockers;
- optionally, optimistic, central and conservative scenarios.

Without enough history, or with a blocker that has no known resolution time, the forecast remains provisional, conditional, or even not estimable. A range of scenarios is not presented as a statistical confidence interval without a model justifying that term.

The forecast is a revisable anticipation tool, not a commitment mechanically derived from a curve.

## Visualization: burndown and burnup

- **Comprehension burndown**: re-estimated remaining human effort over time, with initial baseline, current state, forecast trajectory and uncertainty band. Increases are explained: discovery, re-estimation, reopening or scope addition.
- **Validated comprehension burnup**: reference weight of fully validated, still-valid elements, compared with the total weight of the current scope. A historical series of raw validations can complement this curve; a reopened validation lowers the "still valid" series.
- **Shared filters**: feature, journey, role, comprehension dimension and blocker state. Selecting a period or a gap leads back to the corresponding elements and decisions in the map.
- **Change markers**: scope additions and removals, new constraints, changed availability, major blockers and reopened validations are dated and annotated. History is never rewritten to smooth the curve.

### Effect of events on the charts

| Event | Burnup (target) | Burnup (validated) | Burndown (remaining) |
| --- | --- | --- | --- |
| Scope extension | increases | unchanged | increases |
| Scope removal | decreases | unchanged — a removal does not count as validated comprehension | decreases |
| Re-estimation | unchanged | unchanged | varies |
| Validation reopened | unchanged | decreases | increases (effort reintroduced) |

New elements receive a traced reference weight; any rebaselining preserves the comparison with the previous scope.

These charts make visible **achievements, remaining work, pending requests and the moving target** all at once. They replace neither the review of evidence nor human decisions.
