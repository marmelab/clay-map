# 8. Knowledge capital and safeguards

## Durable artifacts

1. **Comprehension map**: states, links, decisions, evidence and uncertainties.
2. **Concise specifications and documentation**: business and technical knowledge needed for a rebuild, without a proliferation of Markdown.
3. **Explicit decisions and rationale**: why a choice was made, which alternatives and consequences; questions left open.
4. **Behavior and contract tests**: executable memory, as independent of the implementation as possible. Unit tests tightly coupled to the code are replaceable.
5. **Experiment results and user feedback**: what was tried, observed and learned, including failures.

## Human controls

- **No test change without explicit validation by the product engineer.** If the business meaning changes, the Product Owner decides.
- The **developer validates** architectural decisions and important technical guarantees.
- **Regular checks** and **ad-hoc alerts** coexist; no agent should be able to silently pass off a significant change as a simple adjustment.
- Adversarial agents can reduce the review load without eliminating it.
- The map flags when a change **calls a previous validation into question** through a dependency.

## Attention economics

The main operational risk is moving the bottleneck from writing code to **reading and validating**.

Humans see decision-oriented summaries first:

- what changed in our comprehension?
- why?
- what is the impact?
- who needs to decide?

Granularity, alert triage and escalation thresholds remain to be defined (see [Open questions — Attention management](10-open-questions.md#attention-management)).
