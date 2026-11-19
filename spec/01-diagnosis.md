# 1. Diagnosis

Scrum, Shape Up and Waterfall were designed in a world where turning an intention into software required a scarce, slow and expensive development capacity. Despite their differences, these frameworks organize the selection, slicing, hand-off and execution of work around that constraint: an **execution capacity with little autonomy**, which needs explicit instructions, clarifications, reviews and intermediate validations.

With agents, the capacity to produce, modify and regenerate code becomes abundant, fast, and able to propose solutions from still-imperfect intentions. Code becomes virtually free to produce, **relative** to the human cost of understanding the problem, discussing the rules, trying out the usages and validating the consequences. This statement is about the marginal cost of generating and modifying code; it assumes neither automatic quality nor the disappearance of compute, integration, verification or operating costs, and remains a hypothesis to be tested on real projects (see [Open questions](10-open-questions.md#testing-the-founding-diagnosis)).

This shift creates new problems, described below by area. They apply both to new projects and to projects on an existing codebase (brownfield). On an existing product, they add to the weight of the legacy: undocumented rules, implicit behaviors and users who depend on what is already there.

## The product

### Nobody can say no anymore

In Scrum, limited development capacity gave the Product Owner a strong argument to say no: every feature had to earn its place in the sprint. That constraint forced prioritization and kept the product focused.

When a new feature costs a prompt, that argument disappears. Requests multiply too: clients, users and stakeholders draft them with AI, in volume and in detail, and every request looks free, so everything gets built. Applications grow beyond reason, accumulate features that serve no clear objective, and lose their coherence. Yet each feature added still has to be understood, validated, secured and maintained.

Most features already missed their target before agents. In Pendo's usage data across 615 products, [about 80% of features were rarely or never used](https://www.pendo.io/resources/the-2019-feature-adoption-report/), and controlled experiments at Microsoft showed that [only about a third of ideas improve the metric they were designed to improve](https://experimentguide.com/) (Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments*, 2020). Cheaper construction does not improve these odds; it multiplies the bets.

### Applications multiply their surfaces

Since producing an interface costs almost nothing, it becomes tempting to ship a simple web application with a mobile app, a public API and an MCP server for agents. Each surface has its own usages, constraints and failure modes, and each business rule must behave consistently across all of them.

The cost of acceptance testing explodes. Every change must be checked on every surface, by people who do not master all of them. What used to be one product to accept becomes several.

### Applications become disposable

Users increasingly start from their own agent rather than from an application. The agent fetches the tools and data it needs, and builds a temporary interface in the conversation when required. The [MCP Apps extension](https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp), co-authored by Anthropic and OpenAI, standardizes such interfaces, and Google Research reports that a frontier model can [generate a custom interface for nearly any prompt](https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt/), preferred by users over plain text answers. The application's screens may never be seen.

What the product really delivers becomes its business rules, its data and the tools it exposes, combined by an agent that the team neither controls nor can predict. Yet teams still design, demonstrate and accept the product through its screens.

### The remaining work is invisible

With agents, a convincing first draft takes a few hours, and everyone, client included, feels the product is nearly done. Yet most of the work remains: undecided business rules, edge cases, real integrations, security, operations, user feedback, and the human comprehension needed to take responsibility for the result.

None of this shows on screen. Measured in features delivered, the project can look 80% done on day two, then stay there for months, which Addy Osmani calls [the 70% problem](https://newsletter.pragmaticengineer.com/p/how-ai-will-change-software-engineering). Even the people doing the work misjudge it: in a [controlled study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), experienced developers felt 20% faster with AI while they were measured 19% slower. This is the [planning fallacy](https://doi.org/10.1037/0022-3514.67.3.366) (Buehler, Griffin & Ross, 1994), the well-documented tendency to underestimate completion times, made worse by a demo that looks finished. Commitments made on the strength of a demo turn into disappointment when the remaining work surfaces. Nobody can say how far the project really is from the finish line.

## The code in production

### The team no longer understands its code

Agents produce more code than anyone can read. Review first becomes the bottleneck, then gives way: changes grow larger, reviews get shallower, and a growing share of code is merged with little or no review. The team soon operates code it no longer understands.

Comprehension was already the largest part of the job: in a field study of 78 professionals, developers spent [about 58% of their time understanding code](https://doi.org/10.1109/TSE.2017.2734091) (Xia et al., IEEE TSE, 2018). Review effectiveness falls sharply beyond [200 to 400 lines per review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) (SmartBear's study of 2,500 reviews at Cisco). Agents push changes well past that limit: in [telemetry from over 10,000 developers](https://www.faros.ai/blog/ai-productivity-paradox-report-2025), teams with high AI adoption merged 98% more pull requests, 154% larger on average, while review time rose 91% (Faros AI, 2025, vendor data). This becomes a problem when fixing an incident at 3 a.m., auditing security or evolving the architecture.

XP addressed this risk with collective code ownership, so that anyone could work on any part of the code, and pair programming, so that every line was read by at least two people. These practices assume that humans write the code. When agents write it, someone remains accountable, but nobody really knows the code.

### Code quality degrades

Agents tend to add code rather than restructure it. Early measurements point to [more duplication, more short-lived code and less refactoring](https://www.gitclear.com/ai_assistant_code_quality_2025_research) since AI assistants became widespread. A [difference-in-differences study](https://arxiv.org/abs/2511.04427) of open-source projects adopting Cursor (He et al., Carnegie Mellon, 2025) found a short-lived velocity gain, followed by a lasting rise in static analysis warnings and code complexity, which in turn slowed later development. Technical debt builds up faster, and nobody sees it, since nobody reads the code closely anymore.

### Specifications drift from the code

Agents are not deterministic: the same prompt does not produce the same code twice. On standard benchmarks, repeating the same request to ChatGPT produced programs with differing test outputs for [about half to three quarters of the tasks](https://doi.org/10.1145/3697010), and setting the temperature to zero did not remove the variation (Ouyang et al., ACM TOSEM, 2024). Specifications, decision records and context files given to agents diverge from the code as it evolves, and nothing guarantees that an agent has loaded the context it was supposed to use (see [Context engineering for coding agents](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html)). Even when it has, models use long contexts unevenly, and [their reliability drops as the input grows](https://research.trychroma.com/context-rot) (Chroma, evaluation of 18 models, 2025).

The documentation meant to describe the system becomes unreliable, and regenerating a component from it does not give back what was there before. Nobody knows anymore which source tells the truth: the specification, the context or the code.

### Security cannot keep pace

Faster development means more changes reaching production, and more bugs with them. Generated code frequently reproduces known vulnerability patterns: about 40% of the programs Copilot produced in security-relevant scenarios [contained exploitable weaknesses](https://arxiv.org/abs/2108.09293) (Pearce et al., IEEE S&P, 2022), and in Veracode's tests of more than 100 models, [generated code introduced a vulnerability in 45% of tasks](https://www.veracode.com/blog/genai-code-security-report/). In a user study, developers with an AI assistant [wrote less secure code while believing it more secure](https://arxiv.org/abs/2211.03622) (Perry et al., ACM CCS, 2023). Each new surface adds entry points. The attack surface grows with the pace of delivery.

The agents themselves open new breaches. An agent that reads a web page, an issue or a document can follow the malicious instructions hidden in it, with the developer's permissions ([indirect prompt injection](https://arxiv.org/abs/2302.12173), Greshake et al., ACM AISec, 2023). An agent can suggest a package that does not exist, which an attacker then only has to publish under that name: across 576,000 code samples from 16 models, researchers collected [205,474 distinct hallucinated package names](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen) (Spracklen et al., USENIX Security, 2025). And the team depends on model providers whose behavior, price or availability can change without notice.

Security reviews, by contrast, still rely on scarce experts and on code that someone actually understands. Meanwhile, attackers are starting to automate the discovery and exploitation of flaws with agents: Anthropic reported a state-sponsored espionage campaign in which [an agent carried out 80 to 90% of the operations](https://www.anthropic.com/news/disrupting-AI-espionage), with humans intervening at only a few decision points. Generated vulnerability reports flood the triage queues: in January 2026, the curl project [ended its bug bounty](https://www.theregister.com/2026/01/21/curl_ends_bug_bounty/), overwhelmed by bogus AI-generated reports.

### The product changes too fast

Incremental delivery tends toward ultra-continuous delivery: the product in production can change many times a day, with no clear release in sight. Yet some contexts need stable checkpoints, such as regulatory validations or audits. Users of a public product need clear releases to understand what has changed, and support needs to know which version they are running.

The software moves faster than its users, its validators and its regulators can follow, and stability suffers. In the [DORA 2024 report](https://dora.dev/research/2024/dora-report/), a 25% increase in AI adoption was associated with an estimated 7.2% drop in delivery stability, which the authors relate to larger change sizes. The [DORA 2025 report](https://dora.dev/research/2025/dora-report/) no longer finds a throughput penalty, but still associates AI adoption with higher delivery instability.

## The people

### The Product Owner cannot keep up

Delivery already went too fast for the Product Owner before agents. In our experience, a team of four or five developers needs about two full-time equivalents to prepare and validate its work, a load usually carried by a single person. Continuous methods like Scrum offer no respite: each sprint brings its batch of stories to write, questions to answer and increments to accept.

Agents widen the gap. Delivery capacity grows, while the Product Owner's capacity to decide and validate stays the same. The Product Owner becomes the bottleneck of the project, and the first person to burn out.

### Work spends its time waiting

Waiting already made up most of a task's lead time before agents. Queues are the main hidden cost of product development, invisible because they are made of information rather than physical inventory (Donald Reinertsen, *The Principles of Product Development Flow*, 2009). Agents make it worse: everyone works faster, but a task that needs several skills still goes through several people, and each of them is a queue. The time spent producing shrinks, while the time spent waiting for the next person stays the same, so waiting takes an even larger share.

This is especially visible in siloed teams or teams with narrow roles, such as QA, UX, frontend or backend. Each hand-off adds a delay that agents cannot absorb. Agents never wait; the work, on the other hand, waits for humans.

### The team is exhausted

Beyond the Product Owner, agentic projects can wear out everyone who works on them. The fatigue has several sources that add up:

- **Reading replaces writing.** Each person spends most of their day reviewing diffs, plans and answers they did not produce. Understanding someone else's work is more tiring than producing your own.
- **Constant vigilance.** Agent output is plausible by construction: 66% of developers report AI answers that are ["almost right, but not quite"](https://survey.stackoverflow.co/2025/ai) (Stack Overflow survey, 2025). Spotting the subtle error in a convincing result requires sustained attention, and that kind of attention wears off quickly: vigilance research shows that monitoring is [hard mental work and stressful](https://doi.org/10.1518/001872008X312152) (Warm, Parasuraman & Matthews, 2008), and that attention to a source where little goes wrong [degrades within about half an hour](https://doi.org/10.1016/0005-1098(83)90046-8) (Bainbridge, *Ironies of automation*, 1983).
- **No natural pause.** Agents never wait, never get tired and keep working at night. Their questions and validation requests arrive continuously, fragment the day and blur the boundary between work and rest. People compensate for interruptions by working faster, [at the price of more stress](https://doi.org/10.1145/1357054.1357072) (Mark, Gudith & Klocke, CHI 2008).
- **Parallel supervision.** Steering several agents at once means juggling several contexts, and paying the [cost of re-entry](https://doi.org/10.1037/0096-1523.27.4.763) with every switch (Rubinstein, Meyer & Evans, 2001).
- **Intensification instead of relief.** Productivity gains are absorbed as more output rather than less effort. In an eight-month field study of about 200 employees, AI tools [intensified work rather than reducing it](https://hbr.org/2026/02/ai-doesnt-reduce-work-it-intensifies-it): people widened their scope, took fewer breaks and spent more time reviewing their colleagues' AI-assisted work (Ranganathan & Ye, *Harvard Business Review*, 2026). Since the code is ready, the pressure moves to the humans who must understand, arbitrate and validate it.
- **Loss of meaning.** Developers who chose their job for the craft become reviewers of other people's work.

The effects are serious. A tired person validates without understanding, and a validation given out of fatigue looks just like a real one. Human factors research calls this [automation bias](https://doi.org/10.1177/0018720810376055): operators over-trust automated output and stop checking it (Parasuraman & Manzey, 2010). Knowledge workers report the same pattern with generative AI: [the more they trust the tool, the less critical thinking they apply](https://doi.org/10.1145/3706598.3713778) (Lee et al., Microsoft Research, CHI 2025). Comprehension becomes superficial, errors get through, people leave. Yet usual indicators look excellent: velocity, the number of merged changes and the number of features delivered keep rising while the team is wearing out.

### Skills erode

Developers who delegate their work to agents learn less from it. In a [randomized study](https://www.anthropic.com/research/AI-assistance-coding-skills) of 52 developers learning a new library, those who coded with AI assistance scored 50% on a comprehension quiz, against 67% for those who coded by hand, with the largest gap on debugging. This is consistent with the [generation effect](https://doi.org/10.1037/0278-7393.4.6.592), one of the most robust findings in memory research: people retain what they produce far better than what they merely read (Slamecka & Graf, 1978). Bainbridge already noted in 1983 that automation leaves operators [without the practice their skills need](https://doi.org/10.1016/0005-1098(83)90046-8), and the effect is now measured outside software: after a few months of routine AI assistance, experienced endoscopists [detected fewer adenomas when working without it](https://doi.org/10.1016/S2468-1253(25)00133-5) (28.4% before, 22.4% after; Budzyń et al., *Lancet Gastroenterology & Hepatology*, 2025).

Juniors are the most exposed: they ship features without building the understanding that used to come with writing code. They also get fewer chances to start: since late 2022, employment of 22-to-25-year-olds in the occupations most exposed to AI, software development included, [has declined relative to their more experienced colleagues](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/) (Brynjolfsson, Chandar & Chen, Stanford Digital Economy Lab, 2025). Newcomers join a codebase that nobody can explain to them. The method relies on humans able to judge what agents produce, yet the conditions that trained those humans are disappearing.

### Continuous improvement is lost

Teams that move to agentic development often leave their former method behind, and with it the heart of agility: the ability to adapt. The retrospective, which let the team regularly inspect and improve its own process, was triggered by a cadence such as a sprint, an iteration or a release. When work flows continuously and part of it is done by agents, that cadence disappears, and nobody calls the retrospective anymore.

Without it, teams stop learning from their mistakes, and the way of working freezes at a time when tools and practices change every month.

## The economics

### The commercial framework no longer holds

Contracts for software projects are priced on development effort, whether fixed-price or time and materials. Effort was already a poor proxy for value; agents break the link entirely. When a solution can be vibe coded from a specification in a few hours, the client legitimately wonders what they are paying for.

Yet the human team remains essential to guarantee quality, compliance, security, maintainability and fitness for the real need. That work leaves few visible traces and does not show in a demo. Neither the supplier nor the client knows how to measure it, price it or commit to it.

### Agent costs are no longer negligible

Code is virtually free compared with human time, but agents are not. Tokens, subscriptions and compute become a significant budget line, and it varies widely from one project, task or person to another. Anthropic's own documentation puts the average Claude Code spend at [about $13 per developer per active day](https://code.claude.com/docs/en/costs), up from $6 in earlier versions of the same page, and with 10% of users above $30. A V0 regenerated several times, agents running all night or parallel explorations can cost far more than expected.

These costs are rarely included in the initial estimate and rarely tracked during the project. Nobody knows what a feature really cost in agent time, nor whether the spending is worth it.

## Consequence

All these problems share a cause: code production has accelerated, while the human capacity to decide, understand, validate and absorb change has not. The scarce resource is no longer code, but human comprehension and the **attention and energy** that make it possible. A method that ignores them consumes them until they run out.

Existing methods no longer fit agentic development as they are. Organizing the whole project around a limited coding capacity risks optimizing a resource that is no longer the scarcest. A large amount of software can now exist before humans have really understood what needs to be built, and the risk becomes mistaking this abundance of code for a product that is right, under control and validated.

This diagnosis motivates the proposal described in the next chapters; it does not prove that every Scrum, Shape Up or Waterfall practice has become useless.
