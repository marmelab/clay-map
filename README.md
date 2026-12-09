# Comprehension-Driven Development

> In the age of coding agents, producing code becomes relatively cheap. The scarce resource is human comprehension of the product. A project moves at the pace of features that are **understood, discussed and validated**, not at the pace of generated lines of code.

*We don't steer the production of code; we steer the progress of verified comprehension, which code makes explorable.*

This repository is the living, collaborative specification of a digital project management method designed for agentic development. Its central artifacts are two **comprehension maps**, one functional and one technical, regenerated from the code and synchronized through Git.

The method is still being designed: it is not final yet.

## Contents

1. [Diagnosis](spec/01-diagnosis.md) — why a new method
2. [Ambition and principles](spec/02-principles.md) — ambition, founding ideas and working rules
3. [Roles and responsibilities](spec/03-roles.md) — Product Owner, product engineer, developer, agents, outside specialists, end users
4. [Process](spec/04-process.md) — from framing to consolidation, time-boxed cycles, block-by-block comprehension work with experiments and outside expertise, planned user testing, acceptance one cycle behind, deployment, steering loop
5. [Comprehension map](spec/05-comprehension-map.md) — the core of the method: two maps, one repository, and their visualization
6. [Coordination and blockers](spec/06-coordination.md) — input requests, per-role views, propagation
7. [Progress and forecasting](spec/07-progress-and-forecasting.md) — remaining effort, time spent, burndown/burnup, completion date
8. [Knowledge capital and safeguards](spec/08-knowledge-capital-and-safeguards.md) — durable artifacts, human controls and attention economics
9. [Comparison with classic methods](spec/09-comparison.md)
10. [Open questions](spec/10-open-questions.md) — what remains to be designed, and the next simulation

## Maturity levels

The spec distinguishes three levels, flagged in the text:

- **Principle**: a direction adopted by the method. It can be challenged, but it shapes everything else.
- **Proposal**: a concrete mechanism (schema, states, formula, visualization) to be tested on real cases before being settled.
- **Open question**: a topic identified but not designed yet, listed in [Open questions](spec/10-open-questions.md).

## Contributing

Git carries the history of decisions: the spec describes the current state of thinking, without a changelog.

- Changing a principle goes through an argued pull request.
- A proposal that has been tested is updated with what the trial taught.
- A new open question is added to [Open questions](spec/10-open-questions.md); once settled, it is removed from there and folded into the relevant chapter.
- Avoid speed vocabulary (fast, quickly, sprint, velocity) when describing human work (see [Comparison](spec/09-comparison.md)).
