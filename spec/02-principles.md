# 2. Ambition and principles

## Ambition

The method steers the progress of verified comprehension rather than the production of code: **make the product explorable very early, organize the acquisition and validation of human comprehension, keep the remaining work visible, and proceed at a pace the team can sustain**. Its center of gravity is a pair of [comprehension maps](05-comprehension-map.md) rather than a backlog.

## Founding ideas

They express the spirit of the method, in the manner of the agile principles.

1. **Comprehension is the value, not speed.** A complete application generated in a day is within anyone's reach and understood by no one. Progress is measured by knowledge that is understood and validated, not by the amount of code produced or how fast it appears.
2. **Human slowness is a feature, not a bug.** Some problems only surface, and some solutions only take shape, through the slow work of human cognition: going back over a topic, letting an idea mature, noticing what feels off. The method does not try to bring humans up to machine speed; it looks for deliberate ways to slow down where it matters. It follows that the machine does not dictate the phases of human work: each person chooses the order and pace at which they tackle problems, because they are responsible for quality and know how to reach it.
3. **Make knowledge outlive the code.** Understood rules, explained decisions, verified assumptions and behavior tests are the project's capital, and must be enough to rebuild the application from scratch. The code can evolve, be kept or be rebuilt.
4. **Keep uncertainty visible.** An untested assumption remains an assumption, a validation can be called into question, and the forecast shows its own uncertainty.
5. **Artifacts support conversations; they do not replace them.** Maps, decisions and summaries stay short. The method adds no communication tool between stakeholders: the map shows what awaits whom, and people talk to each other.

## Working rules

They derive from the founding ideas; the following chapters detail them.

1. **Start each cycle on tangible software.** From the requirements and architecture assumptions, agents implement a first version of the cycle's scope. That V0 has no value as a deliverable; its value lies in the questions it raises. It is a living specification, modifiable and disposable, though it can become the final product if its quality allows (see [Process](04-process.md#v0-generation)).
2. **Build first what can be thrown away, plan first what must last.** For throwaway work, such as the V0 or an experiment, agents build right away and humans react to the result: a wrong turn costs little. For work meant to be kept, or that other work will rely on, the agent first proposes a plan, and a human approves it before the agent carries it out.
3. **Agents surface implicit decisions.** The questions, choices, assumptions and alternatives they meet during generation matter as much as the code.
4. **Validation is explicitly human, and tests are protected.** Agents produce, critique and prepare reviews, but cannot validate. Any test change proposed by an agent requires explicit human validation (see [Human controls](08-knowledge-capital-and-safeguards.md#human-controls)).
5. **A two-person team, out of sync.** A product engineer and a developer, assisted by agents, each steer their share of the product without waiting for the other (see [Roles](03-roles.md)).
6. **Two comprehension maps, computed from Git.** A functional map and a technical map replace the backlog. Every intervention lands as a commit; the maps and the drift of each block since its last validation are computed from the repository (see [Two maps, one repository](05-comprehension-map.md#two-maps-one-repository)).
7. **Priority is decided per cycle, not continuously.** The scope is chosen at the start of each cycle of two or three weeks, which ends with a cooldown; inside it, nobody reopens the priority question (see [Comprehension cycles](04-process.md#comprehension-cycles)).
8. **Acceptance runs one cycle behind.** The client accepts each cycle's validated features during the next cycle, on a frozen state, with whoever it requires. Its comprehension gaps feed the following scope decision and never interrupt the team (see [Acceptance](04-process.md#acceptance)).
9. **Blockers are visible.** Each role sees what blocks them and what others expect from them (see [Coordination](06-coordination.md)).
10. **Completion is forecast from validated comprehension**, not from the code produced (see [Progress and forecasting](07-progress-and-forecasting.md)).
11. **Human attention is protected.** Agents batch their requests, keep working on documented assumptions instead of waiting, and interrupt only for explicit urgencies (see [Attention economics](08-knowledge-capital-and-safeguards.md#attention-economics)).
