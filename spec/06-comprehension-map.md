# 6. Comprehension map

> **TL;DR** — Two maps replace the backlog. They show what humans have understood and vouch for, zone by zone, not what agents have produced.
>
> - **Two maps:** the product engineer owns the functional map (journeys, features), the developer owns the technical map (the code tree). Each works on their own map without waiting for the other.
> - **Zones:** each tile is a zone with a status (*to validate*, *under review*, *validated*) and a review depth, which is the human effort it needs.
> - **Built from Git:** files carry their functional tag, statuses and review depth as comments. A script or an agent regenerates both maps from the repository in seconds.
> - **Updated by the agent:** nobody edits a map by hand. Participants tell their agent what happened; the agent checks the explain-back, updates the tags and commits.
> - **Drift:** each validated zone shows how much it changed since its validation, by whom and why, computed from the Git history.
> - **Limits:** the maps stop at validation. Readiness, acceptance and priorities are decided elsewhere.
>
> The maps hold no specification: they show how far comprehension has progressed over what the repository holds.

Within a [comprehension cycle](05-process.md#comprehension-cycles), actions to take are derived from the zones the map shows as *to validate*, drifted or blocked in the cycle's scope. Deciding what enters that scope is not the map's job.

## Two maps

The product engineer and the developer do different work, and the method wants them **out of sync**: neither should wait for the other, because waiting is where delays come from. Each works on what they choose, on their own map.

- **The functional map** belongs to the product engineer. Its hierarchy follows the product: journeys, features, business rules.
- **The technical map** belongs to the developer. Its hierarchy follows the code tree: modules, directories, files.

For example, here is a simplified view of the two maps of a leave management application, rendered as treemaps (see [Visualization](#visualization)). The functional map groups features by journey: request leave, approve leave, check balances, plan the team.

![Functional map of a leave management application](assets/functional-map.png)

The technical map of the same application groups components by directory: `src/ui`, `src/domain`, `src/infra`, `src/api`.

![Technical map of a leave management application](assets/technical-map.png)

Each tile in the pictures is a [zone](05-process.md#alignment-work-zone-by-zone), colored according to its status. The two maps do not progress together: the request form is already validated on the functional side, while the balance calculation is still under review on the technical side.

## What a zone carries

The map measures how far comprehension has progressed. Each zone has two dimensions:

- **status**: how far its owner understands and vouches for the zone (see [Statuses](#statuses)). The maps above show it as color.
- **review depth**: light, standard or deep, depending on the cost of an error (see [Review depth](05-process.md#review-depth)). The review depth is the zone's estimated comprehension effort, on a deliberately coarse scale: a deep zone takes more of its owner's time than a light one. The maps above show it as tile size.

Around them, the map adds the links between zones (dependencies, drift since validation), open input requests (see [Input requests](07-coordination.md#input-requests)), and the weight validated so far (see [Progress and forecasting](08-progress-and-forecasting.md)).

The map is not a specification. A zone holds none of what a user story usually holds: no persona, problem, solution, constraints or acceptance tests. Specs live in the repository, committed with the code they describe, in whatever format the team prefers, and tagged like any other file. A team can build an application with Product Atlas without ever writing a user story.

The same goes for the questions, assumptions and choices the V0 raised (see [V0 generation](05-process.md#v0-generation)): they are files like any other, tagged on their zone, and part of its review. A question still open on a zone is a gap at [validation](05-process.md#validating-a-zone). A user hypothesis stays open until a user test settles it.

### Statuses

Both maps use the same statuses:

- ***to validate***: nobody vouches for the zone. Every zone of the V0 starts there. A zone also returns there when its validation no longer holds: its owner sends it back after reading its drift, the Product Owner rejects the feature, a user test refutes a hypothesis, or its owner leaves and the new one [must explain it back](09-knowledge-capital.md#handing-over-a-zone). No separate status is needed for a second validation: the Git history already shows the zone was validated before.
- ***under review***: the owner is working on the zone. The status tells them, and the other role, what is in progress.
- ***validated***: the owner explained the zone back and vouches for it (see [Validating a zone](05-process.md#validating-a-zone)). An outside specialist can validate a zone in their field the same way. A validated zone shows its drift since the validation.

**The maps stop at validation by their owner.** Whether a feature is [ready](05-process.md#ready-state) depends on both maps at once, and whether it is [accepted](05-process.md#acceptance) is the client's call. Neither shows on the maps, deliberately: each map answers one question for one owner, and adding readiness and acceptance would make both harder to read. Readiness is computed from the statuses of the two maps; acceptance and deployment keep their own records (see [Deployment](05-process.md#deployment)).

## Built from the repository

Both maps are views of the same repository, and **Git is what synchronizes them**. Every intervention, by a human or by an agent acting for them, lands as a commit.

- **The technical map needs almost no tags**: its tree is the tree of directories and files. Only a file stored outside the directory of its zone needs a tag giving that directory, for instance `// @technicalMap src/domain/approval` for a question about the approval code kept in `docs/questions`.
- **Every file carries a functional tag**: which feature or journey it serves. Code, tests, docs, decisions, questions and assumptions are all tagged. The tag is a path in the functional tree, written as a comment in the file, for instance `// @functionalMap approveLeave.twoStepApproval`. Each segment is a level of the hierarchy, so the tags alone are enough to build the tree of zones.
- **Statuses are recorded the same way**, as a word after the tag: `underReview` or `validated`. A file without a status is *to validate*. The comment states neither who validated nor when: the commit that adds it already records the author and the date. The agent commits in the name of the person who validated, outside specialists included, so the author is always a human.
- **Review depths too**, with a dedicated tag giving the depth of the file's zone on each map, for instance `// @reviewDepth functional:standard technical:deep`. When the files of a zone disagree, the deepest wins, so a single critical file is enough to raise the whole zone.
- **Dependencies between zones are computed from the code**: if a zone relies on code that belongs to another zone, the map links the two. Some dependencies do not show in the code, for instance two features reading the same data. The agent spots them, or a participant points them out, and they are declared with a tag, for instance `// @dependsOn approveLeave.twoStepApproval`.
- **Input requests are tagged too**: a question waiting for someone's answer names that person, for instance `// @waitingFor Product Owner: Jane Doe` (see [Input requests](07-coordination.md#input-requests)).
- **A script or an agent regenerates both maps** from any state of the repository: the technical map from the file tree, the functional map from the tags, the statuses and review depths of both from the other tags, and the links between zones from the dependencies. It takes a few seconds.

For example, the header of a file in the two-step approval zone, after both its owners validated it:

```js
// in src/domain/approval/twoStepApproval.js
// @functionalMap approveLeave.twoStepApproval validated
// @technicalMap validated
// @reviewDepth functional:standard technical:deep
```

> **How dependencies are computed.** Static analysis tools extract the import graph of the code in seconds, for most languages. Grouped by directory, it gives the dependencies of the technical map: a file in `src/ui` importing a file in `src/domain` makes the UI zone depend on the domain zone. Grouped by functional tag, the same graph gives the dependencies of the functional map. Two features sharing a file are coupled too. The number of imports gives the strength of a link. `@dependsOn` tags add the dependencies the import graph cannot see.

## Updated by the agent

Nobody edits maps by hand. Participants tell their agent what happened, in plain words, and the agent updates the tags, commits and regenerates the maps. When it writes new code, the agent tags the new files too.

For example, the product engineer has finished reviewing the two-step approval:

> **Product engineer:** I'm done with two-step approval, you can mark it validated.
>
> **Agent:** It's a standard-depth zone, so I need a short account first. What does it do?
>
> **Product engineer:** A request goes to the manager, then to HR above five days. Either one can refuse, with a reason. If the manager is absent, it goes straight to HR.
>
> **Agent:** One gap: the code also skips the manager when the requester is the manager. You didn't mention it. Is that intended?
>
> **Product engineer:** Yes, the Product Owner said so during framing.
>
> **Agent:** Recorded as a decision. Two-step approval is validated: I updated the validation tags in the six files of the zone, committed, and regenerated the functional map.

The product engineer spent a minute explaining the zone (see [Validating a zone](05-process.md#validating-a-zone)) and none filling in a form. The same goes for any other change: "I'm starting on reminders", "the reminder rules are wrong, send reminders back to validate", "what changed in balance calculation since I validated it?". Each owner reads the commits their own agent makes to record their comprehension and validations; the agent does the rest. This is not a review by the other role, which the method does without (see [No Reviews, No Pull Requests](07-coordination.md#no-reviews-no-pull-requests)).

## Validation and drift

Working out of sync does not make the two roles independent: each one's work still affects the other's, so each needs to see what the other changed. **Each zone shows its drift since its validation**: how much of it changed since the participant validated it, by whom and why. 

For instance, the developer validated the approval workflow component; since then, the product engineer reworked the reasoned refusal and touched 3% of that component. The developer's map flags the approval workflow zone with that 3%, and the rest of the application stays quiet.

**The drift is computed from the history of the repository**: nobody has to record anything beyond the validation itself. A file added to a zone after its validation counts as unvalidated.

Functional drift looks only at the behavior tests and business rules tagged on the zone, since a functional validation holds as long as the behavior holds (see [Converging](05-process.md#converging)). A refactoring makes the technical map drift, not the functional one.

A file tagged with a feature links the two maps: changing it can call into question both the technical validation of its component and the functional validation of its feature.

**A change can also affect zones it does not touch**, through [dependencies](#built-from-the-repository). For instance, the balance calculation relies on the holiday calendar: if the calendar changes, the calculation can become wrong without any of its files changing. Its drift stays at zero, so the map flags the zone separately, with the change that may affect it. As with drift, the functional map reacts only to changes in behavior.

A drift or a flag never cancels a validation. The owner reads what changed, then keeps the validation or sends the zone back to *to validate*. Dependencies do not impose an order of work either: a zone can be validated before the zones it relies on.

> **How Git computes the drift.** The commit that added a validation comment marks the validated state; `git blame` or `git log -S` finds it. The drift of a zone is the diff between that commit and the current state, restricted to the files of the zone: the files carrying its tag on the functional map, the files of its directory, or tagged with it, on the technical map. The lines of the map tags themselves are ignored, so that changing a status on one map does not make the other drift. Changed lines over the size of the zone give the percentage; the authors and messages of the commits in between say who changed it and why. A file that joined the zone after its validation has no validation comment, which is how it shows as unvalidated.

## Visualization

The method does not impose the form of the maps, nor the tool that builds and hosts them. What it requires is the data behind them: tags, statuses, review depths, drift, dependencies, input requests. Any rendering that makes this data readable will do.

> **Proposal — interactive treemap.** One possible rendering, the one used in the pictures above.

- **One tile per zone**, nested along the hierarchy of the map: journeys and features on the functional map, directories on the technical map.
- **Tile area from the review depth**, which is the zone's estimated comprehension effort, not from lines of code or generation cost.
- **Color for the status**, and hatching for a zone with an open input request (see [Input requests](07-coordination.md#input-requests)).
- **Drift on validated tiles**: each one shows how much it changed since its validation, and on demand who changed it and why. A validated tile with no drift and no flag stays quiet.
- **Dependencies on selection**: selecting a tile highlights the zones it depends on and those that depend on it, which shows the blast radius of a change. Direct dependencies stand out, indirect ones fade with graph distance.
- **Projection on the other map**: from a tile, see the zones of the other map that share its files.
