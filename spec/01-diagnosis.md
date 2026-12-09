# 1. Diagnosis

> **TL;DR** — Agents make code cheap; human comprehension stays scarce.
>
> - **Method:** velocity and written output rise while uncertainty piles up unmeasured; explaining the work takes longer than doing it; work waits for the Product Owner and QA, releases blur, and retrospectives vanish with the cadence.
> - **People:** reviewing, constant vigilance and no natural pause wear teams out; tired people validate without understanding.
> - **Users:** everything gets built, applications lose coherence and reliability, and AI-powered attackers raise the stakes.
> - **Engineering:** a convincing demo hides most of the remaining work, junior roles shrink, and developers who delegate learn less.
> - **Code:** nobody can review what agents produce; quality degrades, documentation drifts, and nobody knows which source tells the truth.
> - **Security:** generated code repeats known vulnerabilities, agents open new breaches, and reviews cannot keep up with automated attackers.
>
> Speed is now within everyone's reach, so it sets no one apart. What stays scarce is the human comprehension, attention and energy that let a team take responsibility for the result. We need a new approach to project management that prioritizes these human capacities.

## Methods built for another era

Scrum, Shape Up and Waterfall were designed for a world where development capacity was scarce, slow and expensive. Despite their differences, they organize the selection, slicing, hand-off and execution of work around that constraint: an **execution capacity with little autonomy**, which needs explicit instructions, clarifications, reviews and intermediate validations.

With agents, the artifacts and metrics of traditional project management lose their value. Writing specs, user stories, acceptance tests or code becomes virtually free **relative** to the human cost of understanding the problem, discussing the rules, trying out the usages and validating the consequences. The hand-off itself now outlasts the work: explaining the context, the solution and the business rules to developers can take longer than having agents implement them. **Most teams take the shortcut and skip the understanding.** The trade-off does not show on the project dashboard: velocity goes up, and so does the volume of written material. Old success metrics, like the old "definition of done", fail to capture the uncertainty that piles up as more agent work ships without supervision.

**Agents reveal bottlenecks.** As delivery capacity grows, the Product Owner's capacity to decide and validate does not. The Product Owner becomes the first bottleneck, and the first to burn out. QA comes next, and can only keep up by delegating quality to agents. Acceptance shrinks to "does it work?" instead of "does it solve the problem well, without friction?" Soon, every role spends its day moving a dozen user stories from one queue to the next. Waiting makes up most of a task's lead time. This was already the case before agentic development (Reinertsen, *The Principles of Product Development Flow*, 2009), but as agents shrink production time, waiting takes an even larger share, especially in teams with narrow roles (QA, UX, frontend, backend).

The product in production can change many times a day, with no clear release. Yet audits and regulatory validations need stable checkpoints, users need to know what changed, and support needs to know which version they run. When software moves faster than its users and regulators can follow, **stability suffers**: DORA associates AI adoption with [lower delivery stability](https://dora.dev/research/2024/dora-report/) (−7.2% per 25% adoption increase, 2024), a finding [confirmed in 2025](https://dora.dev/research/2025/dora-report/).

Some teams that move to agentic development drop their former method, and with it **the heart of agility: the ability to adapt**. The retrospective was triggered by a cadence (sprint, iteration, release). When work flows continuously, that cadence disappears and nobody calls the retrospective anymore. The way of working freezes just as tools change every month.

## The team is exhausted

Agentic projects can wear out everyone, for reasons that add up:

- **Reading replaces writing.** People spend their day reviewing diffs, plans and answers they did not produce, which is more tiring than producing their own.
- **Constant vigilance.** Agent output is plausible by construction, and [66% of developers](https://survey.stackoverflow.co/2025/ai) face answers that are "almost right, but not quite" (Stack Overflow, 2025). Monitoring is [hard, stressful work](https://doi.org/10.1518/001872008X312152) (Warm et al., 2008), and attention to a source that rarely fails [fades within half an hour](https://doi.org/10.1016/0005-1098(83)90046-8) (Bainbridge, 1983).
- **No natural pause.** Agents take over the easy tasks, which used to give the brain a chance to rest. People now chain hard problems one after another. Agents work day and night; their requests fragment the day and blur the line between work and rest. People absorb interruptions by working faster, [at the cost of more stress](https://doi.org/10.1145/1357054.1357072) (Mark et al., 2008).
- **Parallel supervision.** Steering several agents means juggling contexts and paying the [cost of each switch](https://doi.org/10.1037/0096-1523.27.4.763) (Rubinstein et al., 2001).
- **Intensification instead of relief.** Gains are absorbed as more output, not less effort: in an eight-month field study, AI [intensified work rather than reducing it](https://hbr.org/2026/02/ai-doesnt-reduce-work-it-intensifies-it), with wider scopes, fewer breaks and more review (Ranganathan & Ye, 2026).
- **Loss of meaning.** Developers who chose the job for the craft become reviewers of other people's work.

**A tired person validates without understanding, and that validation looks just like a real one.** This is [automation bias](https://doi.org/10.1177/0018720810376055) (Parasuraman & Manzey, 2010): [the more people trust the tool, the less they think critically](https://doi.org/10.1145/3706598.3713778) (Lee et al., CHI 2025). Errors get through, people leave, yet velocity and merged changes keep rising.

Those who stay wear out faster than before (a phenomenon dubbed "[brain fry](https://hbr.org/2026/03/when-using-ai-leads-to-brain-fry)"), and the human cost keeps rising.

## The user experience degrades

When a feature costs no more than a prompt, everything gets built. Applications grow beyond reason and lose their coherence. End users find themselves lost in an ocean of overly complex, ever-changing applications. Even before coding agents, most features missed their target: [about 80% are rarely or never used](https://www.pendo.io/resources/the-2019-feature-adoption-report/) (Pendo, 615 products, 2019), and at Microsoft, [only about a third of ideas improved the metric they targeted](https://experimentguide.com/) (Kohavi, Tang & Xu, 2020). **Cheaper development does not improve these odds; it multiplies the bets.**

Every new feature has to work with every other feature. As features pile up, the number of combinations grows until even AI agents can no longer keep up. Bugs creep in, **software becomes less reliable**, and users feel the difference.

**Attackers also use AI agents** to craft sophisticated attacks, chaining low-severity vulnerabilities to steal user data, deface websites or take them offline. Once again, end users suffer most from this escalation.

This degradation suggests that our decision-making frameworks, designed for an era of lower complexity, scarce developers and human attackers, are no longer fit for purpose.

## The value of software engineering disappears

A convincing first draft takes a few hours, and everyone, client included, feels the product is nearly done. Its polish steers feedback toward colors and spacing rather than flows and rules, and the more effort it took, the harder it is to throw away. Yet **most of the work remains** (undecided business rules, edge cases, integrations, security, operations, user feedback, and the comprehension needed to take responsibility for the result), and because it is invisible, it is hard to justify.

The problem is that **a project can look 80% done on day two and stay there for months** ([the 70% problem](https://newsletter.pragmaticengineer.com/p/how-ai-will-change-software-engineering), Addy Osmani). Even developers misjudge it: in a [controlled study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), they felt 20% faster with AI while measured 19% slower. A finished-looking demo feeds the well-known [planning fallacy](https://doi.org/10.1037/0022-3514.67.3.366) (Buehler et al., 1994), and commitments made on its strength turn into disappointment.

[Early-career employment declines in AI-exposed jobs](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/) (Brynjolfsson et al., Stanford, 2025), because many believe agents code better than junior developers. In truth, given the same tools and context, agents also code better than senior developers. But when a customer complains that something does not work, **a real person still has to answer, and that person needs to understand how the software works**.

**Developers who delegate to agents also learn less**, which creates a vicious circle. In a [randomized study](https://www.anthropic.com/research/AI-assistance-coding-skills), those who coded with AI scored 50% on a comprehension quiz versus 67% for those who coded by hand, with the largest gap on debugging. People retain what they produce better than what they read (the [generation effect](https://doi.org/10.1037/0278-7393.4.6.592), Slamecka & Graf, 1978), and automation deprives operators of [the practice their skills need](https://doi.org/10.1016/0005-1098(83)90046-8) (Bainbridge, 1983). The effect is measured outside software too: endoscopists used to AI [detected fewer lesions without it](https://doi.org/10.1016/S2468-1253(25)00133-5), from 28.4% to 22.4% (Budzyń et al., *Lancet*, 2025).

## Nobody understands the code

**Agents produce more code than anyone can read.** Review becomes the bottleneck, then gives way: changes grow, reviews get shallower, and more code is merged with little or no review.

**Comprehension was already the biggest part of the job**, [about 58% of developers' time](https://doi.org/10.1109/TSE.2017.2734091) (Xia et al., 2018), and review effectiveness drops beyond [200 to 400 lines](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) (SmartBear, Cisco study). Agents push well past that: on teams with high AI adoption, [pull requests are 154% larger and review time is up 91%](https://www.faros.ai/blog/ai-productivity-paradox-report-2025) (Faros AI, 10,000+ developers, vendor data, 2025).

XP answered this risk with collective ownership and pair programming, so that every line was read by at least two people. These practices assume humans write the code. When agents write it, **someone remains accountable, but nobody really knows the code**, which hurts when fixing an incident at 3 a.m., auditing security or evolving the architecture.

**Code quality degrades too.** Agents add code rather than restructure it. Measurements show [more duplication, more short-lived code and less refactoring](https://www.gitclear.com/ai_assistant_code_quality_2025_research) since AI assistants spread, and projects adopting Cursor saw [a short-lived velocity gain, then lasting increases in warnings and complexity](https://arxiv.org/abs/2511.04427) that slowed them down (He et al., Carnegie Mellon, 2025). The debt grows unseen, since nobody reads the code closely anymore.

Agents are not deterministic: repeating the same request yields [programs with different behaviors for half to three quarters of tasks](https://doi.org/10.1145/3697010), even at temperature zero (Ouyang et al., 2024). **Specifications, decision records and context files diverge from the code** as it evolves, nothing guarantees an agent loaded the [context](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html) it should have, and even then [reliability drops as the context grows](https://research.trychroma.com/context-rot) (Chroma, 2025). When asked to keep code and documentation in sync, agents record every decision, until the documentation grows too large to be usable.

Documentation becomes unreliable, and regenerating a component from it does not give back what was there. **Nobody knows which source tells the truth**: the specification, the context or the code.

## Security cannot keep pace

More changes reaching production means more bugs, and **generated code often reproduces known vulnerabilities**: [about 40% of Copilot programs](https://arxiv.org/abs/2108.09293) in security-relevant scenarios (Pearce et al., 2022), [45% of tasks](https://www.veracode.com/blog/genai-code-security-report/) across 100+ models (Veracode, 2025). Developers with an AI assistant even [write less secure code while believing it more secure](https://arxiv.org/abs/2211.03622) (Perry et al., 2023). Each new surface adds entry points.

**Agents open new breaches.** They can follow malicious instructions hidden in a page, an issue or a document, with the developer's permissions ([prompt injection](https://arxiv.org/abs/2302.12173), Greshake et al., 2023). They suggest packages that do not exist, which an attacker only has to publish: one study collected [205,474 distinct hallucinated package names](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen) (Spracklen et al., 2025). And the team depends on model providers whose behavior, price or availability can change without notice.

Security reviews still rely on scarce experts and on code someone understands. Meanwhile **attackers automate**: in one espionage campaign, [an agent carried out 80 to 90% of the operations](https://www.anthropic.com/news/disrupting-AI-espionage) (Anthropic, 2025). Bogus AI-generated reports flood triage queues, to the point that curl [ended its bug bounty](https://www.theregister.com/2026/01/21/curl_ends_bug_bounty/) in January 2026.

## Consequence

All these problems share a cause: code production has accelerated, while the human capacity to decide, understand, validate and absorb change has not. **The scarce resource is no longer code, but human comprehension and the attention and energy that make it possible.** A method that ignores them consumes them until they run out.

Organizing a project around a limited coding capacity now optimizes a resource that is no longer the scarcest. Software can exist before humans have understood what needs to be built, and the risk is **mistaking this abundance of code for a product that is right, under control and validated**.

Speed itself loses its value. Anyone, the client included, can now have agents generate a whole application from a specification in a day. That result is worth little. Anyone can produce it, so it sets no one apart. Nobody understands it, so it carries maximum risk: rules never decided, behaviors never checked, code no one can fix. When unlimited speed is within everyone's reach, it is no longer an advantage. **What stays scarce, and therefore valuable, is the comprehension that lets a team take responsibility for the result.**

This diagnosis motivates the proposal in the next chapters.
