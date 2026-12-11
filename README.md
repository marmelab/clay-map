# Clay Map

Clay Map is a project management method for teams that build software with coding agents, designed by [Marmelab](https://marmelab.com).

Agents make code cheap. What they cannot guarantee is alignment: software that fits the client's goals, and that a team can answer for. Alignment takes human comprehension, which stays scarce. So the method paces a project on what humans have understood and validated, not on what agents have generated.

- **Clay:** each cycle, agents draft the whole scope overnight. That draft is clay, not a finished piece: two people reshape it, zone by zone, until it is aligned with the need and they can vouch for it.
- **Map:** two comprehension maps, one functional and one technical, show what the team understands and what it does not yet. They are regenerated from the code and synchronized through Git.

This repository is the living specification of the method.

## Contents

1. [Diagnosis](spec/01-diagnosis.md) — why a new method
2. [Clay Map in a nutshell](spec/02-principles.md) — ambition, values and principles
3. [A cycle, day by day](spec/03-example.md) — the story of a fictional team and its first cycle
4. [Roles and responsibilities](spec/04-roles.md) — Product Owner, product engineer, developer, agents, outside specialists, end users
5. [Process](spec/05-process.md) — time-boxed cycles from framing to cooldown, zone-by-zone alignment and validation, experiments and outside expertise, acceptance one cycle behind, planned user testing, deployment
6. [Comprehension map](spec/06-comprehension-map.md) — the core of the method: two maps, one repository, and their visualization
7. [Coordination](spec/07-coordination.md) — no reviews, input requests, who is waiting for whom, protecting attention
8. [Progress and forecasting](spec/08-progress-and-forecasting.md) — validated weight per map, sizing a cycle, how many cycles remain
9. [Knowledge capital](spec/09-knowledge-capital.md) — code as the main source of knowledge and what completes it, which source tells the truth, protected behavior tests, handing over a zone
10. [Comparison with other methods](spec/10-comparison.md) — classic methods (waterfall, Scrum) and spec-driven methods (Spec Kit, BMad)
11. [Open questions](spec/11-open-questions.md) — what remains to be designed

## Why "Clay Map"

**Clay** — Ward Cunningham, whose ideas inspired much of Extreme Programming, [compared working on a program to working clay](https://www.artima.com/articles/working-the-program). An artist handles the lump before sculpting it, and the more it is worked, the more it yields. Code behaves the same way: a new piece is stiff, and each change makes the next one easier. The draft that agents deliver is such a lump. It becomes the product only once humans have worked it, and working it is how they come to understand it. Hence the motto of the method: **work the clay**.

**Map** — The [oldest known map of the world](https://en.wikipedia.org/wiki/Babylonian_Map_of_the_World), a Babylonian tablet more than 2,500 years old, was drawn in clay. It shows what its makers knew, and marks the regions beyond the ocean as remote and unknown. The maps of the method do the same for a product. With agents, the territory is there on day two: the code exists before anyone understands it. The maps show how much of it the team has explored and vouches for, and they leave the rest visibly blank.

## Contributing

The method is still being designed and tested on real projects: it is not final yet. Contributions are welcome, whether a critique, a question or the report of a trial.

## License

Clay Map is released under the [MIT License](LICENSE).
