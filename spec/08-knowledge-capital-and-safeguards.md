# 8. Knowledge capital and safeguards

## Durable artifacts

1. **Comprehension map**: states, links, decisions, evidence and uncertainties.
2. **Concise specifications and documentation**: business and technical knowledge needed for a rebuild, without a proliferation of Markdown.
3. **Explicit decisions and rationale**: why a choice was made, which alternatives and consequences; questions left open.
4. **Behavior and contract tests**: executable memory, as independent of the implementation as possible. Unit tests tightly coupled to the code are replaceable.
5. **Experiment results and user feedback**: what was tried, observed and learned, including failures.

## Human controls

- **No test change without explicit validation by the product engineer.** If the business meaning changes, the product engineer records the decision, and the Product Owner reviews it at [acceptance](04-process.md#acceptance) (see [Business decisions](04-process.md#alignment-work-zone-by-zone)).
- The **developer validates** architectural decisions and important technical guarantees.
- **Regular checks** and **ad-hoc alerts** coexist; no agent should be able to silently pass off a significant change as a simple adjustment.
- Adversarial agents can reduce the review load without eliminating it.
- The map flags when a change **calls a previous validation into question** through a dependency.

## Attention economics

The main operational risk is moving the bottleneck from writing code to **reading and validating**. The risk is not only volume: agents work around the clock at an unbounded pace, and each of them produces questions, diffs and validation requests. Without a rule, everyone in the team, Product Owner included, ends up interrupted all day and constantly switching context. Judging, arbitrating and validating are the activities that suffer most from fragmentation, and a validation given out of fatigue looks just like a real one.

Hence the principle: **agents adapt to the human rhythm, not the other way around.** Waiting a few hours for a human answer is acceptable; a hasty decision is not.

### Decision-oriented summaries

Humans see decision-oriented summaries first:

- what changed in our comprehension?
- why?
- what is the impact?
- who needs to decide?

### Mechanisms

> **Proposal to be tested** for the settings (cadence, thresholds, budgets); the mechanisms themselves are adopted.

- **Decision windows.** Each person chooses fixed time slots to process what is waiting for them. Agents accumulate their requests and deliver them in batches for the next window.
- **Explicit urgency.** Outside decision windows, only a request meeting an explicit urgency criterion, agreed by the team, interrupts someone. Urgency should remain rare; its use is tracked.
- **Non-blocking agents.** An agent waiting for a human does not chase them. It continues on a documented assumption, flagged as such in the map, or moves on to another topic. The assumption is reviewed in the next window.
- **Grouping by topic.** Agents group requests by area of the map, not by order of arrival. A human session covers one coherent topic.
- **Re-entry briefings.** When a person comes back to a topic, an agent prepares a short briefing: where we were, what changed since, what is expected from them. Agents bear the cost of restoring context.
- **Attention budgets.** Each person has a cap on topics in progress and on requests per window. Once it is reached, agents stop producing items to validate for that person and work elsewhere, or the excess becomes visible as a bottleneck in the [forecast](07-progress-and-forecasting.md).
- **Protected focus blocks.** People can block uninterrupted time. These blocks appear as unavailability in the map and are respected by agents and humans alike.
- **Pull-based coordination views.** The "what others expect from me" view is consulted during decision windows; it does not push continuous notifications (see [Input requests](06-coordination.md#input-requests)).
- **Measuring fragmentation.** Requests received, topic switches, urgent interruptions and overflowing windows are recorded alongside the [lightweight time logging](07-progress-and-forecasting.md#lightweight-time-logging). They are a team health indicator, never an individual productivity measure.

Remaining questions: see [Open questions — Attention management](10-open-questions.md#attention-management).
