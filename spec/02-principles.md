# 2. The Product Atlas In a Nutshell

## Ambition

Enable teams to deliver better software sooner and at lower cost by using AI throughout project management, without compromising robustness or exhausting project teams with a pace and volume of work set by agents.

## Values

In the manner of the agile manifesto, we ground our approach in a set of values that prioritize human comprehension, attention and responsibility over the raw output of agents.

- **Comprehension** over generation
- **Human pace** over agent throughput
- **Personal accountability** over apparent completion
- **Visible uncertainty** over displayed progress
- **Validated knowledge** over working software
- **Conversations** over artifacts

## Principles

These founding ideas reflect the core beliefs that guide our approach to agentic software development.

1. **Alignment is the goal; comprehension is the means.** Agents may do 80% of software engineering work better than humans, but that work is worthless if the product they build doesn't fit the market or puts the customer at risk. Team members must steer the agents to align their work with the client's goals. To do so, they must understand the need, the choices made and the resulting behavior, and change the software when it doesn't match.
2. **Human slowness is not a bug: it's a feature.** Agents can generate an entire application in a day, so speed is no longer the bottleneck. But such vibe-coded apps hide quirks that only surface when someone spends time using and inspecting them. Human cognition needs long, uninterrupted stretches of time to let an idea mature and reach the right solution. We must deliberately slow down our process so that humans, not agents, set the pace of their work. In the end, the value of software is proportional to the time humans put into it, not to the number of tokens spent.
3. **Perfect doesn't mean done.** A feature 100% crafted by agents isn't finished. Customers expect project team members to be accountable for what they deliver. The people in charge of the project, not the agents, bear true responsibility for quality. The definition of done becomes closer to: "I'm ready to personally vouch that this software addresses the user needs, respects the constraints and poses no risk."
4. **Uncertainty should be visible.** Former progress metrics, based on the number of tests, the level of polish, or the amount of documentation or code comments, are no longer valid. To counter the false sense of completion that agents create, the customer must acknowledge the distance between the current state of the software and a version that is fully aligned and understood. Completion is forecast from validated comprehension, not from the code produced.
5. **Better decisions require fewer interruptions.** Humans must set the pace of communication with agents, not the other way around. Agents interrupt only for explicit urgencies.
6. **Validated learning must be available to agents.** Software engineering extracts knowledge, formalizes it and validates it as code, data, tests, documentation and a harness. Beyond a working application, it aims to make any human or agent working on the project autonomous. That knowledge consists of understood rules, explained decisions, verified assumptions and behavior tests.
7. **Artifacts support conversations; they do not replace them.** Scrum, Agile@Scale and other bureaucratic methods mistook the presence of standardized artifacts for quality. Communication between stakeholders is what makes the difference, and it can take any form. The method doesn't impose any template.
8. **Build first what can be thrown away, plan first what must last.** For throwaway work, such as a first draft or an experiment, agents build right away and humans react to the result: a wrong turn costs little. For work meant to be kept, or that other work will rely on, the agent first proposes a plan, and a human approves it before the agent carries it out.
9. **Agents surface implicit decisions.** The questions, choices, assumptions and alternatives they meet during generation matter as much as the code.
10. **Decompose into smaller units only if agents fail to build the whole.** Instead of spending time splitting large epics into small tasks, delegate large, complex tasks to agents and let them discover the specifics by doing. If the result is good enough, build from there. Otherwise, throw it away and split the work into smaller units.
11. **Allocate human attention according to criticality.** Duplication in CSS files has fewer consequences than a hand-rolled login workflow. Expert review matters most close to the data and the infrastructure. When review capacity is limited, start with the lower layers.
12. **Validation is explicitly human.** Agents prepare reviews; only humans validate behavior against explicit goals and constraints, with evidence.
13. **Requests are visible.** Each person sees what they are waiting for and what others expect from them.

## Practices

These practices operationalize the principles outlined above.

1. **A two-person team, out of sync.** A product engineer and a developer, assisted by agents, each steer their share of the product without waiting for the other (see [Roles](03-roles.md)).
2. **Two maps, computed from Git.** A functional map and a technical map replace the backlog, and zones become the units of work. Every intervention lands as a commit; the maps and the drift of each zone since its last validation are computed from the repository (see [Built from the repository](05-comprehension-map.md#built-from-the-repository)).
3. **Priority is decided per cycle, not continuously.** The scope is chosen at the start of each cycle of two or three weeks, which ends with a cooldown; inside it, nobody reopens the priority question (see [Comprehension cycles](04-process.md#comprehension-cycles)).
4. **Start each cycle on tangible software.** From the requirements and architecture assumptions, agents implement a first version of the cycle's scope. That V0's value lies in exposing gaps between intentions and behavior. It is a living specification, modifiable and disposable, though it can become the final product if its quality allows (see [Process](04-process.md#v0-generation)).
5. **Acceptance runs one cycle behind.** The client accepts each cycle's validated features during the next cycle, on a frozen state, with whoever it requires. Gaps between expectations and results feed the following scope decision without interrupting the team (see [Acceptance](04-process.md#acceptance)).
6. **Behavior tests are protected.** An agent never changes a test that expresses a business rule just to make it pass. When the rule itself changes, the product engineer sees it as drift and decides whether their validation still holds (see [Protecting behavior tests](08-knowledge-capital.md#protecting-behavior-tests)).
7. **Agents work in batches.** They take on larger workloads autonomously, preferably outside working hours. They publish their questions without notifying anyone (see [Protecting attention](06-coordination.md#protecting-attention)), and continue on documented assumptions when a wrong guess is easy to correct (see [AI agents](03-roles.md#ai-agents)).
