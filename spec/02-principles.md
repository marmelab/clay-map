# 2. Product Atlas in a nutshell

> **TL;DR** — Agents draft the software; humans reshape it at their own pace, understand it and answer for it.
>
> - **Values:** comprehension, human pace and personal accountability come before the raw output of agents.
> - **Principles:** alignment with the client's goals is the aim, and comprehension is the means. Only humans validate, their attention goes where errors cost the most, and uncertainty stays visible.
> - **In practice:** [a product engineer and a developer](04-roles.md) work out of sync on [two maps](06-comprehension-map.md) computed from Git. Each [cycle](05-process.md) starts with a draft made by agents. The two of them work on it until they can vouch for it, and the client accepts the result one cycle later.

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
2. **Human slowness is not a bug: it's a feature.** Agents can generate an entire application in a day, so speed is no longer the bottleneck. But such vibe-coded apps hide quirks that only surface when someone spends time using and inspecting them. Human cognition needs long, uninterrupted stretches of time to let an idea mature and reach the right solution. We must deliberately slow down human judgment so that humans, not agents, set the pace of their work. In the end, the value of software comes from the human comprehension behind it, not from the number of tokens spent. Slowing down human judgment does not slow down the project. Agents take over the production time, people stop waiting for each other, and what was understood before delivery is less likely to be redone. This is how the method aims to deliver sooner and at lower cost.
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
