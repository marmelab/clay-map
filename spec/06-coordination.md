# 6. Coordination

> **TL;DR** — The repository coordinates the team: everyone pushes directly, and open questions show who is waiting for whom.
>
> - **No reviews, no pull requests:** the product engineer and the developer push to the main branch without each other's approval.
> - **Input requests:** a question is a file in the repository, tagged with its zone and the person who should answer.
> - **Alone or together:** people answer when they have time or in a meeting, not through chat all day.
> - **No idle waiting:** a request holds back the validation of a zone, not a person.
> - **Protected attention:** agents publish as they go, and people read when they choose. Only an urgent matter interrupts someone.

The map takes over the backlog's coordination function. It shows what each person needs from the others through input requests. The code repository serves as the central source of truth for the project's state and progress.

## No Reviews, No Pull Requests

Although the core coordination channel is the code itself, the Product Engineer and the developer do not seek approval of the other party for their changes. They push their changes directly once they're confident that it improves the alignment of the zone they're working on.

They may require a second opinion on complex or uncertain changes, or decisions that have significant impact on the project. In this case, they can call outside specialists to assist them.

So the git workflow is more akin to trunk-based development, where changes are integrated directly into the main branch, than to a traditional pull request-based workflow.

## Input requests

The maps show each owner the state of their own zones. They do not show what one person needs from another: a business rule, an access, a specialist's opinion. **Input requests** do.

An input request is a question file, tagged on its zone like any other, with one more tag naming the person expected to answer. For example, the product engineer reviews leave cancellation and cannot tell whether an employee may cancel a leave that is already approved. The brief does not say, so they tell their agent to ask the Product Owner. The agent writes this file and pushes it right away, so that everyone can see it:

```md
<!-- in docs/questions/cancel-approved-leave.md -->
<!-- @functionalMap requestLeave.cancellation -->
<!-- @waitingFor Product Owner: Jane Doe -->

Can an employee cancel a leave that is already approved?
The brief doesn't say. The V0 allows it until the first day of the leave.
```

The product engineer moves on to another zone. The Product Owner finds the question at their next [decision window](#protecting-attention) and answers it. The agent adds the answer to the file and removes the `@waitingFor` tag: the request is closed, and the file stays in the repository as the record of the decision. The product engineer can now validate the zone.

### Who is waiting for whom

Nobody maintains a list of requests. It is generated from the `@waitingFor` tags, like the maps, and gives each person two views:

- **What I'm waiting for**: my open requests, who should answer each one, and which zones I can't validate until then.
- **What others expect from me**: the open requests addressed to me, who is waiting, which zones can't be validated until I answer, and which features can't be [ready](04-process.md#ready-state) as a result.

The method does not impose the form of these views. Nobody has to open the repository to use them, the Product Owner in particular: they read the questions on a page or through their agent, which commits their answers.

### Alone or together

Requests are settled in one of two ways, and each person is free to choose:

- **Alone, without a meeting.** Each person goes through the questions waiting for them when they have time, during a decision window, and answers them one by one. This protects deep work, and suits questions with a short answer.
- **Together, in a meeting.** Anyone can book a meeting with another person to go through all the questions pending between them, in both directions. Talking is more productive than writing as soon as a question needs context, examples or a debate, and one conversation often settles several questions at once.

A meeting needs little preparation: the agent lists the pending questions, grouped by topic. It then records the answers in the question files, as it does for written ones. A question left unsettled stays open.

Neither way is the default: a team that only writes to each other loses the benefit of direct collaboration, and a team that only meets loses its time for deep work. What the method avoids is the in-between: chat messages sent throughout the day, which interrupt like a meeting and are as slow as writing.

### Rules

- **A request holds back the validation of a zone, not a person.** Its author works on other zones while waiting. If the Product Owner has not answered by the end of the cycle, the product engineer decides provisionally (see [Business decisions](04-process.md#alignment-work-zone-by-zone)).
- **A request names one person.** If nobody is identified yet, it shows as *to be assigned*. When the answer must come from outside the team, such as a supplier or an end user, the request names the team member who relays it.
- **The answer comes from a human.** An agent can prepare it, not give it in place of the person named. If the answer is not enough, the author asks again.
- **A request still unanswered comes up at the [checkpoint](04-process.md#checkpoint).** The team reassigns it, books a meeting, decides provisionally, or leaves the zone out of the next scope. Some requests cannot be decided provisionally, such as an access or a specialist's opinion on a deep zone: until they are answered, the zone stays out of the [acceptance](04-process.md#acceptance) batch.
- **The agent points out circular waits.** For instance, the product engineer waits for a rule from the Product Owner, who waits for a cost estimate from the developer, who needs the rule to make it. Each person only sees their own requests, so the agent spots the loop and suggests a meeting between the three.
- **The views do not notify anyone.** People read them during their decision windows or go through them in a meeting, booked outside [focus blocks](#protecting-attention). Only [urgent matters](#urgency) interrupt.

## Protecting attention

Agents work around the clock; people do not. If every question, change and finished batch called for attention as soon as it arrived, everyone would be interrupted all day, the Product Owner included. Judging and deciding suffer most from that. So agents publish as they go, and people read when they choose.

The team decides its attention rules, and adjusts them during retrospectives. A good starting point is the set of practices described below.

- **Decision windows.** Each person sets fixed times to handle what is waiting for them: open requests, and changes to the zones they validated. It can be half an hour at the end of each morning.
- **Focus blocks.** People reserve uninterrupted time in their calendar, for instance to review a deep zone. Colleagues and agents respect it.
- **Few zones at once.** Each person keeps as few zones *under review* as possible, ideally one. A zone waiting for an answer does not count.
- **Re-entry briefings.** When a person comes back to a zone, the agent reminds them where they were, what changed since and what is still open. The briefing helps them find their way. It does not replace a review at the zone's [depth](04-process.md#review-depth).

Three signs, all visible in the repository, tell the team at the [checkpoint](04-process.md#checkpoint) that attention is too fragmented:

- the urgent interruptions, which agents record,
- the age of open requests, and
- the number of zones *under review* at once.

They serve to improve the way of working, never to judge a person.

### Urgency

Only an urgent matter interrupts someone outside their decision windows. Each team agrees on its criterion. The default is: **waiting for the next window would cause damage that cannot be undone**, such as a production incident, a security breach, a loss of data or a missed legal deadline. A blocked agent, an unanswered question or a late zone is not urgent.

Interrupting someone does not mean adding work to the cycle. The person first looks for a way to contain the problem until the next scope decision, for instance by turning off a [feature flag](04-process.md#deployment). The work enters the current cycle only if that is not enough.
