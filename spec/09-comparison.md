# 9. Comparison with classic methods

This comparison is **conceptual**: it does not claim that all Scrum or V-model teams work the same way.

The method combines fast AI-driven exploration with human validation and steering by uncertainty reduction, inspired by Lean Startup, without giving up what agile brings: closeness with the Product Owner, continuous adaptation, experimentation, coordination, visibility and user testing.

The vocabulary follows the same shift. The method speaks of cycles rather than sprints, of a validation rate rather than velocity, and of maps rather than a backlog. It values what comes early over what comes fast. Speed remains welcome on the agents' side: a V0 should take hours, not days.

| Dimension | V-model / documentation drift | Agile / Scrum | Comprehension-driven development |
| --- | --- | --- | --- |
| Starting point | Detailed specifications to freeze | Evolving backlog | Requirements treated as assumptions, then a fast V0 at the start of each cycle |
| Code production | Built after framing | Product increments | Agents quickly produce a broad V0 of the cycle's scope, then evolve it |
| Steering unit | Deliverables / milestones | Backlog items, increments | Understood elements, resolved uncertainties and human validations |
| Client collaboration | Validations often deferred | PO regularly involved | PO very present, sessions on concrete software |
| Central artifact | Specification document | Product backlog | Functional and technical maps, regenerated from tagged files in Git |
| Prioritization | Fixed upfront in the specification | Continuous backlog ordering, sprint selection | Scope chosen per cycle of two or three weeks, ending with a cooldown; no priority debate inside the cycle |
| Role synchronization | Hand-offs between phases | Shared sprint, daily synchronization | Roles work out of sync; each sees, zone by zone, how much the other changed since their validation |
| Tests | Verification of a build | Regression / acceptance criteria | Durable behavior contracts, kept through rewrites |
| Architecture | Often defined early | Evolving | Initial assumptions + experiments + technical validation |
| End users | Acceptance testing / milestones | Variable reviews and tests | Planned user tests, triggered by the number of user hypotheses waiting |
| Deployment | After acceptance testing of the whole build | Increment at the end of the sprint | Features validated twice are accepted by the client during the next cycle, then deployed; deployment mode set by the project |
| Outside expertise | Audits at milestones | Variable, often outside the sprint | Occasional specialist on a precise zone, continuously, through an input request |
| Blocker coordination | Dependencies and decisions tracked in plans and milestones | Blockers made visible in work tracking | Two views per person, "what I'm waiting for" and "what others expect from me", generated from questions tagged in Git |
| Completion forecasting | Forecast by deliverables, workload and milestones | Depending on teams: remaining work, burndown/burnup, projections | A range of remaining cycles, from the weight validated on each map; the tightest role sets the limit |
