# 7. Progress and forecasting

> **TL;DR** — Progress is what humans vouch for. The forecast is a range of cycles, not a date.
>
> - **Measure:** each zone has a weight, derived from its review depth. It counts only once its owner has validated it. Each map has its own figure, computed from the repository.
> - **No time tracking:** nobody logs the time spent on a zone.
> - **During the cycle:** the end date is fixed, so the only question is whether the scope still fits. If it doesn't, it shrinks.
> - **At the checkpoint:** past cycles show how much each role can validate. The tightest role limits how much to take next.
> - **Not velocity:** the calculation is similar, but it counts what people understand, not what agents deliver. It is never a target.
> - **For the client:** the forecast gives the number of cycles left, and shows the distance between what is drafted and what the team vouches for. The method sets principles, not a formula.

A V0 looks finished on day two (see [Diagnosis](01-diagnosis.md#the-value-of-software-engineering-disappears)). The client sees screens that work, and asks why the project needs two more months. This chapter gives the team an answer based on facts.

## What counts as progress

**A zone counts when it is validated, and not before.** Time spent on it proves nothing: two hours of work can settle a question, or uncover a bigger one.

A login workflow takes more effort to understand than a page footer. The [review depth](04-process.md#review-depth) already expresses that difference, so it gives each zone its **weight**: for example, 1 for light, 3 for standard and 8 for deep. Each team picks its own scale, and keeps it so that cycles remain comparable. The numbers express proportions, not hours. Two zones of the same depth rarely take the same time, but the differences even out over a cycle. A zone far heavier than the others is usually several zones, and should be split.

Two figures describe the state of the project:

- **The validated weight of each map**, compared with the total weight of the scope. Each map keeps its own percentage. With 80% validated on the functional map and 20% on the technical one, an average of 50% would look healthy, while few features can be ready and the developer's work sets the end date.
- **The number of [ready](04-process.md#ready-state) features**, which combines both maps. It moves late, since a feature needs all its zones validated, but it is the figure the client understands.

Both are computed from the repository: the weights from the `@reviewDepth` tags, the validated weight at any date from the status tags and their Git history (see [Built from the repository](05-comprehension-map.md#built-from-the-repository)).

Two rules keep these figures honest:

- **Only validations count, in both directions.** A validation adds weight, and losing one removes it. Drift alone changes nothing until the owner decides.
- **A change of scope is not progress.** Dropping a feature brings the end closer without anyone understanding more. It is often the best decision available, but it must show as a change of scope.

## No time tracking

**Nobody logs the time spent on a zone.** This is a deliberate choice, for three reasons:

- **It would measure the wrong thing.** Comprehension takes time, but time spent does not prove comprehension. Only a validation does.
- **It would push people to hurry.** Speed is no longer the bottleneck, and the method slows people down [on purpose](02-principles.md#principles). A time log says the opposite: it turns every hour into a cost to reduce, and makes a day spent understanding a deep zone look like a waste.
- **The forecast does not need it.** If deep zones turn out heavier than their weight suggests, the team validates less weight per cycle, and the forecast already takes it into account.

## During the cycle: does the scope still fit?

**After the V0**, at the [capacity check](04-process.md#capacity-check), each role compares the weight of the scope on its map with what it usually validates in a cycle. In the first cycle, there is no history yet: each role looks at its zones and judges whether it can understand them all in the time it has. When in doubt, it takes less.

**Later in the cycle**, the agent compares the weight still to validate with the time left, and reports when the scope no longer fits. The scope then shrinks, in the order decided at framing.

The warning exists so that nobody hurries a validation. A zone left out of the cycle costs little. A zone validated without being understood costs much more, and looks like progress.

## At the checkpoint: how much to take next?

What a role validated in past cycles is the best estimate of what it can validate in the next one. Each team chooses how to derive it, for example from the average of the last three cycles on each map, corrected for known absences. Whatever the calculation, two rules apply:

- **Returning zones come first.** Unfinished zones that the team keeps, and zones sent back by acceptance, use the same capacity as new ones. Only what remains is available for new features.
- **The tightest role sets the limit.** If the developer's map is full, adding features to keep the product engineer busy only builds up work that cannot become ready. The role with time to spare uses it for deeper reviews, experiments or user testing.

The Product Owner has no map, but can be the tightest role too. The sign is a batch not fully accepted when the next one arrives. The next scope must then be smaller, whatever the two maps say.

## Isn't this velocity?

The calculation is the same, and deliberately so. Weights resemble story points, and Scrum teams also size a sprint from what they achieved in past ones. These tools are simple and proven. **What changes is what they measure.** Velocity counts work delivered, which agents can increase without limit. The **validation rate**, the weight a map gains from one checkpoint to the next, counts what a person has understood and vouches for, which remains the scarce resource. It differs in three other ways:

- **Nobody negotiates the weight of a zone.** It follows from the review depth, which is chosen for the cost of an error.
- **It can go down.** A validation that no longer holds is subtracted.
- **It is measured per role.** The tightest role sets the limit, where a team average would hide it.

It also inherits the weaknesses of velocity, so three limits apply:

- **Not a target.** A team asked to raise its validation rate will validate without understanding, or inflate its review depths.
- **Not a judgment on people.** Each map has a single owner, so its rate is close to an individual figure. It serves to size a scope, never to evaluate someone or to compare the product engineer with the developer.
- **Not a promise.** A forecast based on this rate reflects what the team has observed, not a statistical probability. It is computed again at each checkpoint, and it can grow.

## For the client: how many cycles remain?

The method does not impose a formula: the right one depends on the project, its history and what the client needs to decide. Any forecast should follow five principles:

- **Count what is not drafted yet.** Each V0 covers a single cycle, so the maps leave out the rest of the project. A rough comparison with features already drafted is enough to estimate it.
- **Count what comes back.** Acceptance runs one cycle behind, so some validations will be lost after the checkpoint. The validation rate must subtract them, and the last batch needs its own acceptance too.
- **Follow the slowest map.** The other one cannot finish the project alone.
- **Show the uncertainty.** The forecast is a range of cycles, and it says what makes it wide. With too little history to give one, the team says so.
- **Explain every change.** When the range moves, the client learns why: a feature added, a rejection, an absence, a better estimate.

The forecast comes with the state of each feature: not drafted, drafted, ready or accepted. The distance between *drafted* and *ready* is the one a demo hides.

## Example

Here is how one team applies these principles; another could calculate differently. It has been building the leave management application for three cycles of two weeks. Five features are not drafted yet, so the remaining weight is a range.

| | Functional map | Technical map |
| --- | --- | --- |
| Remaining weight, drafted or not | 50 to 70 | 60 to 80 |
| Validation rate, per cycle | 25 | 20 |
| **Cycles needed** | **2 to 3** | **3 to 4** |

The technical map is the slowest: three to four cycles, plus one for the last acceptance. The client reads:

> Of 16 features, 6 are accepted, 3 are ready for you to accept, 2 are drafted but not ready, and 5 are not drafted. We expect to finish in 4 to 5 cycles, or 8 to 10 weeks. The technical side sets the pace, and the payroll export is the main unknown.
