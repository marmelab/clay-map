# Product Atlas

> In the age of coding agents, producing code becomes relatively cheap. The scarce resource is human comprehension of the product. A project moves at the pace of features that are **understood, discussed and validated**, not at the pace of generated lines of code.

*We don't steer the production of code; we steer the progress of verified comprehension, which code makes explorable.*

This repository is the living, collaborative specification of a digital project management method designed for agentic development. Its central artifacts are two **comprehension maps**, one functional and one technical, regenerated from the code and synchronized through Git.

The method is still being designed: it is not final yet.

## Contents

1. [Diagnosis](spec/01-diagnosis.md) — why a new method
2. [Product Atlas in a nutshell](spec/02-principles.md) — ambition, values and principles
3. [A cycle, day by day](spec/03-example.md) — the story of a fictional team and its first cycle
4. [Roles and responsibilities](spec/04-roles.md) — Product Owner, product engineer, developer, agents, outside specialists, end users
5. [Process](spec/05-process.md) — time-boxed cycles from framing to cooldown, zone-by-zone alignment and validation, experiments and outside expertise, acceptance one cycle behind, planned user testing, deployment
6. [Comprehension map](spec/06-comprehension-map.md) — the core of the method: two maps, one repository, and their visualization
7. [Coordination](spec/07-coordination.md) — no reviews, input requests, who is waiting for whom, protecting attention
8. [Progress and forecasting](spec/08-progress-and-forecasting.md) — validated weight per map, sizing a cycle, how many cycles remain
9. [Knowledge capital](spec/09-knowledge-capital.md) — code as the main source of knowledge and what completes it, which source tells the truth, protected behavior tests, handing over a zone
10. [Comparison with other methods](spec/10-comparison.md) — classic methods (V-model, Scrum) and spec-driven methods (Spec Kit, BMad)
11. [Open questions](spec/11-open-questions.md) — what remains to be designed

## Contributing

Git carries the history of decisions: the spec describes the current state of thinking, without a changelog.

- Changing a principle goes through an argued pull request.
- A mechanism that has been tested on a real project is updated with what the trial taught.
- A new open question is added to [Open questions](spec/11-open-questions.md); once settled, it is removed from there and folded into the relevant chapter.
- Avoid speed vocabulary (fast, quickly, sprint, velocity) when describing human work (see [Comparison](spec/10-comparison.md)).
