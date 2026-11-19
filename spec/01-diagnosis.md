# 1. Diagnosis

The problems described below apply both to new projects and to projects on an existing codebase (brownfield). On an existing product, they add to the weight of the legacy: undocumented rules, implicit behaviors and users who depend on what is already there.

## What has changed

### The limiting factor has moved

Scrum, Shape Up and Waterfall were designed in a world where turning an intention into software required a scarce, slow and expensive development capacity. Despite their differences, these frameworks organize the selection, slicing, hand-off and execution of work around that constraint. Production requires many clarifications, reviews and intermediate validations, because execution cannot absorb all the ambiguities of the need on its own.

What is meant here is an **execution capacity with little autonomy**, which needs explicit instructions and back-and-forth. With agents, the capacity to produce, modify and regenerate code becomes abundant, fast, and able to propose solutions from still-imperfect intentions.

### Code becomes virtually free

Code becomes virtually free to produce, **relative** to the human cost of understanding the problem, discussing the rules, trying out the usages and validating the consequences.

This statement is about the marginal cost of generating and modifying code. It assumes neither automatic quality nor the disappearance of compute, integration, verification or operating costs. It is a hypothesis to be tested on real projects (see [Open questions](10-open-questions.md#testing-the-founding-diagnosis)).

## The product

### Nobody can say no anymore

In Scrum, limited development capacity gave the Product Owner a strong argument to say no: every feature had to earn its place in the sprint. That constraint forced prioritization and kept the product focused.

When a new feature costs a prompt, that argument disappears. Every request looks free, so everything gets built. Applications grow beyond reason, accumulate features that serve no clear objective, and lose their coherence. Yet each feature added still has to be understood, validated, secured and maintained.

### Applications multiply their surfaces

Since producing an interface costs almost nothing, a simple web application now ships with a mobile app, a public API and an MCP server for agents. Each surface has its own usages, constraints and failure modes, and each business rule must behave consistently across all of them.

The cost of acceptance testing explodes. Every change must be checked on every surface, by people who do not master all of them. Validation, already the scarcest activity, now has to cover several products instead of one.

### The remaining work is invisible

With agents, a convincing first draft takes a few hours, and everyone, client included, feels the product is nearly done. Yet most of the work remains: undecided business rules, edge cases, real integrations, security, operations, user feedback, and the human comprehension needed to take responsibility for the result.

None of this shows on screen. Measured in features delivered, the project looks 80% done on day two, then stays there for months. Commitments made on the strength of a demo turn into disappointment when the remaining work surfaces. Nobody can say how far the project really is from the finish line.

## The code in production

### The team no longer understands its code

Agents produce more code than anyone can read, so teams review less, then not at all. The team soon operates code it no longer understands. This becomes a problem when fixing an incident at 3 a.m., auditing security or evolving the architecture.

XP addressed this risk with collective code ownership and pair programming: every line was written or read by at least two people. These practices assume that humans write the code. When agents write it, nobody owns it.

### Security cannot keep pace

Faster development means more changes reaching production, and more bugs with them. Each bug is a potential vulnerability, and each new surface adds entry points. The attack surface grows with the pace of delivery.

Security reviews, by contrast, still rely on scarce experts and on code that someone actually understands. Meanwhile, attackers use the same agents to find flaws faster than ever.

### The product changes too fast

Incremental delivery has turned into ultra-continuous delivery: the product in production changes virtually every minute. Yet some contexts need stable checkpoints, such as regulatory validations or audits. Users of a public product need clear releases to understand what has changed, and support needs to know which version they are running.

The software moves faster than its users, its validators and its regulators can follow, sometimes at the cost of stability.

## The people

### The Product Owner cannot keep up

Delivery already went too fast for the Product Owner before agents. A classic team of four or five developers needs at least two full-time equivalents to prepare and validate its work, a load usually carried by a single person. Continuous methods like Scrum offer no respite: each sprint brings its batch of stories to write, questions to answer and increments to accept.

Agents widen the gap. Delivery capacity grows, while the Product Owner's capacity to decide and validate stays the same. The Product Owner becomes the bottleneck of the project, and the first person to burn out.

### Work spends its time waiting

Everyone works faster with agents, but a task that needs several skills still goes through several people, and each of them is a queue. The time spent producing shrinks, while the time spent waiting for the next person stays the same. Most of a task's lead time is now spent waiting.

This is especially visible in siloed teams or teams with narrow roles, such as QA, UX, frontend or backend. Each hand-off adds a delay that agents cannot absorb.

### The team is exhausted

Beyond the Product Owner, agentic projects wear out everyone who works on them. The fatigue has several sources that add up:

- **Reading replaces writing.** Each person spends most of their day reviewing diffs, plans and answers they did not produce. Understanding someone else's work is more tiring than producing your own.
- **Constant vigilance.** Agent output is plausible by construction. Spotting the subtle error in a convincing result requires sustained attention, and that kind of attention wears off quickly.
- **No natural pause.** Agents never wait, never get tired and keep working at night. Their questions and validation requests arrive continuously, fragment the day and blur the boundary between work and rest.
- **Parallel supervision.** Steering several agents at once means juggling several contexts, and paying the cost of re-entry with every switch.
- **Intensification instead of relief.** Productivity gains are absorbed as more output rather than less effort. Since the code is ready, the pressure moves to the humans who must understand, arbitrate and validate it.
- **Loss of meaning.** Developers who chose their job for the craft become reviewers of other people's work.

The effects are serious. A tired person validates without understanding, and a validation given out of fatigue looks just like a real one. Comprehension becomes superficial, errors get through, people leave. Yet usual indicators look excellent: velocity, the number of merged changes and the number of features delivered keep rising while the team is wearing out.

### Continuous improvement is lost

Since agile methods no longer fit agentic development, teams try other approaches. In doing so, they often drop the heart of agility: the ability to adapt. The retrospective, which let the team regularly inspect and improve its own process, has no obvious place when work no longer follows a sprint rhythm and part of it is done by agents.

Without it, teams stop learning from their mistakes, and the way of working freezes at a time when tools and practices change every month.

## The economics

### The commercial framework no longer holds

Contracts for software projects are priced on development effort, whether fixed-price or time and materials. When a solution can be vibe coded from a specification in a few hours, the client legitimately wonders what they are paying for.

Yet the human team remains essential to guarantee quality, compliance, security, maintainability and fitness for the real need. That work leaves few visible traces and does not show in a demo. Neither the supplier nor the client knows how to measure it, price it or commit to it.

### Agent costs are no longer negligible

Code is virtually free compared with human time, but agents are not. Tokens, subscriptions and compute become a significant budget line, and it varies widely from one project, task or person to another. A V0 regenerated several times, agents running all night or parallel explorations can cost far more than expected.

These costs are rarely included in the initial estimate and rarely tracked during the project. Nobody knows what a feature really cost in agent time, nor whether the spending is worth it.

## Consequence

All these problems share a cause: code production has accelerated, while the human capacity to decide, understand, validate and absorb change has not. The scarce resource is no longer code, but human comprehension and the **attention and energy** that make it possible. A method that ignores them consumes them until they run out.

Existing methods no longer fit agentic development as they are. Organizing the whole project around a limited coding capacity risks optimizing a resource that is no longer the scarcest. A large amount of software can now exist before humans have really understood what needs to be built, and the risk becomes mistaking this abundance of code for a product that is right, under control and validated.

The method therefore shifts the steering: **make the product explorable very early, then organize the acquisition and validation of human comprehension, keep the remaining work visible, and proceed at a pace the team can sustain**. It keeps the useful contributions of previous approaches — closeness to the business, adaptation, experimentation, coordination and visibility — while replacing their center of gravity with a [comprehension map](05-comprehension-map.md).

This diagnosis motivates the proposal; it does not prove that every Scrum, Shape Up or Waterfall practice has become useless.
