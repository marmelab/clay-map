# 1. Diagnosis and ambition

## The limiting factor has moved

Scrum, Shape Up and the V-model were designed in a world where turning an intention into software required a scarce, slow and expensive development capacity. Despite their differences, these frameworks organize the selection, slicing, hand-off and execution of work around that constraint. Production requires many clarifications, reviews and intermediate validations, because execution cannot absorb all the ambiguities of the need on its own.

What is meant here is an **execution capacity with little autonomy**, which needs explicit instructions and back-and-forth; the phrase says nothing about developers' intelligence. With agents, the capacity to produce, modify and regenerate code becomes abundant, fast, and able to propose solutions from still-imperfect intentions.

## Starting hypothesis: code becomes virtually free

Code becomes virtually free to produce, **relative** to the human cost of understanding the problem, discussing the rules, trying out the usages and validating the consequences.

This statement is about the marginal cost of generating and modifying code. It assumes neither automatic quality nor the disappearance of compute, integration, verification or operating costs. It is a hypothesis to be tested on real projects (see [Open questions](10-open-questions.md#testing-the-founding-diagnosis)).

## Consequence

Existing methods no longer fit agentic development as they are. Organizing the whole project around a limited coding capacity risks optimizing a resource that is no longer the scarcest.

A large amount of software can now exist before humans have really understood what needs to be built. The risk becomes mistaking this abundance of code for a product that is right, under control and validated.

The method therefore shifts the steering: **make the product explorable very early, then organize the acquisition and validation of human comprehension**. It keeps the useful contributions of previous approaches — closeness to the business, adaptation, experimentation, coordination and visibility — while replacing their center of gravity with a [comprehension map](05-comprehension-map.md).

This diagnosis motivates the proposal; it does not prove that every Scrum, Shape Up or V-model practice has become useless.

## Target situation

Clients often arrive with a detailed requirements document, sometimes AI-generated and barely proofread. It is **good raw material**, but it contains useless details, ambiguities, unverified assumptions and sometimes wrong directions. Treating it as a fixed truth would reproduce some of the V-model's flaws.

## Ambition

Get **very quickly to a V0 application**, not to declare the product almost done, but to materialize the requirements, reveal their inconsistencies and speed up discussions.

The real capital accumulated during the project consists of **understood business rules, explained decisions, verified assumptions, behavior tests and technical knowledge**. This capital must make it possible, if needed, to **rebuild the application from scratch** with agents. The V0 can also be kept and gradually become the final product if its quality allows: rewriting is not mandatory.

The method combines fast AI-driven exploration with human validation and steering by uncertainty reduction, inspired by Lean Startup, without giving up what agile brings: closeness with the Product Owner, continuous adaptation and user testing.
