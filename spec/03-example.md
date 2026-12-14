# 3. A cycle, day by day

> **TL;DR** — A fictional team builds a leave management application with agents. This chapter follows its first two-week cycle, before the next chapters explain the rules.
>
> - **Day 2:** the application looks finished, and nobody can vouch for any of it.
> - **Days 3 to 8:** two people explore it, reshape it, and learn to explain it. One rule resists.
> - **Day 9:** the team says what is ready, and what is not.
> - **Afterwards:** the client has the last word, and gets an application it can trust.

## The brief

The application has a calendar, charts and a dark mode. A coding agent built it over a weekend, from a sixty-page requirements document. It is impressive, until Jane asks how it counts a half day. Nobody knows.

Jane works in human resources, in a company of 400 people that tracks its leaves in a spreadsheet. Replacing it is less simple than it sounds: three sites with their own public holidays, part-time contracts, two collective agreements, and an approval chain that depends on the length of the leave. The full list comes to 45 features. Last year, a supplier quoted ten months to build them without agents, and the project was shelved.

The weekend application goes to the bin, but it has given everyone ideas. This time, an agency proposes a team of two, and asks for one person from the company, about half of the time:

- **Jane** is the [Product Owner](04-roles.md#product-owner--client-side). Jane knows the rules, and the people who bend them.
- **Sam** is the [product engineer](04-roles.md#product-engineer--provider-side). Sam answers for what the application does, without reading the code.
- **Alex** is the [developer](04-roles.md#developer--provider-side). Alex answers for how it is built.

Jane brings the sixty pages along. An AI wrote most of them, and Jane has read about half.

## Day 1: framing

The project starts after lunch. Jane, Sam and Alex give themselves three hours for the [framing](05-process.md#framing). They do not review the sixty pages. They look for what the document leaves open, and agree on a first scope of 18 features, which covers the whole path of a request: filling it in, sending it through the approval chain, refusing or cancelling it, and deducting it from the balance. The cycle lasts two weeks, whatever happens: only the scope can shrink. If 18 features are too much, reminders, supporting documents and the calendar export are dropped first.

One question takes half an hour: does the company count leaves in days or in hours? The document says both. Jane settles it, since business rules are the Product Owner's call: in half days.

At the end of the session, an agent proposes a plan for the data model and the architecture, since everything else will rest on them. The plan stores whole days. Alex, the developer, corrects it, then approves it. Found now, the mistake costs one sentence. Found in a month, it would have meant migrating every request in the database.

Before leaving, Sam, the product engineer, gives the agents the scope, the decisions of the day, the approved plan and the sixty pages, and asks them to build all 18 features. They are to list every question they meet, rather than settle it silently. Then everyone goes home, and the agents work through the night.

## Day 2: it looks finished

In the morning, the application is there, filled with fake employees. This first draft is the [V0](05-process.md#v0-generation). Jane, the Product Owner, clicks through a request, an approval and a refusal. "It's done, then. Can we open it on Monday?"

Sam, the product engineer, answers by opening two [maps](06-comprehension-map.md). The agents generated them overnight, along with the application, to show how much of it the team understands. One map lists the features, the other the components of the code. Each feature or component is a **zone**, with an owner: Sam for the features, Alex for the components. A zone is colored once its owner can explain it and vouch for it. Today, both maps are entirely grey: everything is built, and nobody can vouch for any of it.

The agents also left a list of 70 questions and assumptions they met along the way. What happens when the manager is absent? Can an employee cancel a leave that is already approved? The V0 answers each of them, but nobody in the team chose those answers. Some follow from the document or from yesterday's decisions, and Sam will settle them alone. The others will go to Jane, as Product Owner.

Sam and Alex judge the draft good enough to build on. They then set a [review depth](05-process.md#review-depth) for each zone. The wording of the emails is *light*. The request form is *standard*. Authentication and the current balance are *deep*, because an error there would expose personal data or cost money.

Added up, it is more than they can understand in the days they have. The three features agreed on are dropped, which leaves fifteen. Their code exists and seems to work, but a feature nobody has checked is not a gift.

## Days 3 and 4: two people, two maps

Alex, the developer, starts with the foundations: the database, then authentication, then approvals. Reading the approval code, Alex notices that it checks who is logged in, but not whose request is being approved. An agent tries to exploit the flaw, and succeeds: an employee can approve their own leave by changing one number in a web address. No demo would have shown it. Alex has the agent fix it right away and add a test that replays the attack, then reads the change and checks that the attack now fails.

Other parts work, but Alex would not build on them. The agents have written the calculation of public holidays three times, in three places, each with its own exceptions. Alex decides that there will be a single calendar, with a list of holidays for each site, sketches it, and has the agents rebuild the three parts around it. The next rule will have only one place to go.

Sam, the product engineer, works on the functional side, without waiting for Alex. Jane, the Product Owner, joins for an afternoon, and plays the people who bend the rules: one who only wants a Friday afternoon off, one who picks a holiday that exists at a single site, one who gives up halfway through a request. Three things are wrong. Half days can only be mornings, the holiday applies to all three sites, and the abandoned request still reaches the manager. Sam dictates them in a few lines to a [punch list](05-process.md#alignment-work-zone-by-zone), and an agent works through it overnight. The next morning, Sam checks each fix against the list.

Nothing is broken in the request form, and yet Sam does not like it. The agents followed the document to the letter, and it takes four screens to book one day. Sam has them merged into one, tries it, moves the remaining balance next to the dates, and tries again. By the evening, little is left of the form Jane saw on day 2.

Not every zone needs that much. Most take an hour or two: Sam explores, changes what does not fit, and can explain the result. By the end of day 4, five features are validated. This leaves time for the ones that resist.

Neither the product engineer nor the developer asks the other for approval. Alex reads the agents' code, Sam tries the result, and both add their changes straight to the shared version, [without pull requests](07-coordination.md#no-reviews-no-pull-requests). The maps will show each of them what the other has touched.

## Day 5: waiting without being blocked

Sam, the product engineer, reaches request cancellation, and the question the agents had raised: can an employee cancel a leave that is already approved? The document does not say. It is a business rule, so it is the Product Owner's call. Sam asks an agent to send the question to Jane, and moves on to reasoned refusal.

Jane's phone does not ring. The question joins the other [input requests](07-coordination.md#input-requests) addressed to the Product Owner, which Jane reads at the end of each morning. The answer arrives the next day: yes, they can. The agent records it as a decision.

The answer raises another question: must the manager agree to the cancellation? Jane wants to ask the managers first, and they are away until next week. Sam works on something else.

## Day 6: confident is not enough

Sam, the product engineer, has spent a day on the current balance, and feels ready to validate it. There is no form to fill in and no box to tick. Sam must describe the zone to an agent, from memory: what it does, its rules, its limits. This is the [explain-back](05-process.md#validating-a-zone). For a deep zone, it has to cover everything.

Sam talks for ten minutes, through both collective agreements and the part-time contracts, and sums up:

> **Sam:** So, every employee earns two days a month, less if they work part-time. Approved leaves are deducted in half days, pending ones are shown separately, and the balance can't go below zero.
>
> **Agent:** This matches the code and the tests. One thing is missing from your account: the leave year ends on May 31. What happens to a leave that starts on May 28 and ends on June 4?
>
> **Sam:** It's deducted from... I don't know.

Sam had used that screen all day without thinking of it. The code does have an answer: it deducts everything from the new year. An agent made that choice, and employees with days left from the old year would lose them.

The zone is not validated. Sam sends the question to Jane, the Product Owner, who needs to check with payroll.

## Day 7: each other's changes

Alex, the developer, validated the approval code on day 4. Since then, Sam, the product engineer, has had the refusal screen changed, and the change reached that code. Alex's map shows it: 3% of the zone has changed since the validation. This is its [drift](06-comprehension-map.md#validation-and-drift). Alex reads the agent's summary, sees that only the reason for the refusal is affected, and keeps the validation.

The same day, Alex has an agent simplify the approval code. A test fails: leaves longer than five days no longer go to human resources. The agent could make the test pass by changing it. It is [not allowed to](09-knowledge-capital.md#protecting-behavior-tests), because the test protects a rule Sam has vouched for. It restores the behavior instead. Sam has nothing to review, since nothing changed for the user.

## Day 8: not rushing

The agent compares what is left with the time available: the balance will not be validated by tomorrow, and neither will the two features that rest on it, the projected balance and manual adjustments. Payroll has not answered, and Alex is still reviewing the calculation.

Sam, the product engineer, could guess the rule, and leave it to the Product Owner to check later. But Jane does not know the answer either: only payroll does. The screen would look right, the zone would be colored on the map, and employees would discover the mistake in June, on their own leaves. The balance stays as it is.

The cancellation question is also unanswered, but there, a wrong guess is easy to correct, and Jane will soon have the managers' opinion. Sam [decides provisionally](05-process.md#alignment-work-zone-by-zone) that a cancellation takes effect immediately and that the manager is only informed. The agent flags the decision, so that Jane sees it during acceptance. Sam can now explain the zone back, and validates it.

## Day 9: checkpoint

At the [checkpoint](05-process.md#checkpoint), twelve features out of fifteen are [ready](05-process.md#ready-state), from the request form to cancellation. A feature is *ready* when it is validated on both maps: Sam vouches for what it does, and Alex for the code it rests on. One without the other is not enough.

The twelve features form a batch, frozen with a Git tag, which Jane will try during the next cycle. The other three are not carried over automatically. At the next framing, the team will decide whether to finish them, rethink them or drop them.

Then comes the retrospective. Two questions stayed open for days, because the person who had the answer was not around. The team books half an hour with payroll to settle the leave year, and decides to go through the open questions with Jane once a week.

Jane's director saw the application on day 2, and asks why it is not finished. As Product Owner, Jane has an [answer](08-progress-and-forecasting.md#for-the-client-how-many-cycles-remain):

> Of 45 features, 12 are ready for us to accept, 6 are drafted but not ready, and 27 are not drafted. After a single cycle, it is too early to say how many more we need. The balance is drafted, but nobody can yet promise that it is right.

## Day 10: cooldown

Nobody fixes bugs today. The agents keep their questions to themselves. On the technical side, Alex reads about payroll file formats, a new subject that will matter in a few weeks. On the functional side, Sam spends the day with the assistant who maintains the spreadsheet, and learns that some people have kept an unofficial balance on paper for years. The [cooldown](05-process.md#cooldown) is for what the rest of the cycle leaves no time for.

## The next cycle: acceptance

On Monday, the team starts a new cycle. The balance comes first. Payroll settles the question in ten minutes: each day of leave counts in the year in which it falls. An agent corrects the calculation, and Alex, the developer, reviews it. On Wednesday, Sam, the product engineer, explains the balance again, from memory, May 31 included.

> **Agent:** I have no gap to report. Do you vouch for this zone?
>
> **Sam:** Yes.

On the map, the balance is no longer grey.

Meanwhile, Jane, the Product Owner, [accepts](05-process.md#acceptance) the first batch with two managers, on the frozen version. An agent has prepared a short guide: what changed, what Sam decided alone, and where an error would cost the most.

The managers try the cancellation, and object. They arrange replacements. If someone cancels two days before leaving, they need a say. Jane overturns the provisional decision of the product engineer: in the last week before a leave, the manager must agree.

The other eleven features are accepted, and [switched on](05-process.md#deployment) for one department, which still reads its balances in the spreadsheet. Cancellation stays off.

Sam and Alex learn about it at the next checkpoint, and cancellation enters the scope of cycle 3.

## Eight weeks later

At the second checkpoint, Jane's director finally got a forecast: two to three more cycles, final acceptance included. It took two. Eight weeks after the framing, Jane accepts the last features. The supplier had asked for ten months. The spreadsheet is closed, and the whole company uses the application.

Each cycle went further than the one before: 12 features became ready in the first, 15 in the second and 19 in the third, including the new version of cancellation. The foundations were validated once and held. Jane's answers settled more and more cases in advance. And each time an agent repeated a mistake, Alex added a rule to prevent it.

In June, an employee disputes a balance. Jane, the Product Owner, explains it on the phone, without calling the product engineer: the leave crossed May 31, so it was split between two years. The repository tells who decided that, and why. Nobody keeps a balance on paper anymore.

Between them, Sam, the product engineer, and Alex, the developer, can explain every part of the application. When payroll changes its file format, Alex knows which zone to open and what depends on it. They are not worn out either: the agents worked at night, and they did not.

Jane's director wants to replace the expense reports next, with the same team. Sam and Alex say yes. This time, nobody asks if it can open on Monday.

## What the story shows

The agents wrote the draft in one night. The rest of the cycle went into finding out what they had written, deciding what was right, and changing the rest.

- **Explaining reveals what using does not.** The product engineer felt confident, until it was time to describe the zone from memory.
- **Saying "not yet" is a result.** The balance was left out, and everybody knows why.
- **The client had the last word.** The product engineer's guess was reasonable and wrong, and it never reached an employee.
- **Understanding paid off.** The client got the application in less than a fifth of the time first quoted, and a team that can answer for it and wants to continue.

The next chapters explain how it works, starting with who does what.
