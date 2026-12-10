# 5. Comprehension map

The comprehension map is the core of the method.

## What it represents

The comprehension map brings together:

- features, journeys, business rules and needs;
- technical elements, architecture, constraints and cross-cutting risks;
- dependency links and impacts;
- assumptions, decisions, associated tests and validation evidence;
- uncertainties and comprehension states, which may change;
- blockers and input requests (see [Coordination](06-coordination.md));
- estimated, remaining and spent comprehension effort (see [Progress and forecasting](07-progress-and-forecasting.md)).

It **replaces the backlog** as the main representation of progress within a [comprehension cycle](04-process.md#comprehension-cycles). Actions to take are derived from what is uncertain, blocked or invalidated in the cycle's scope. Deciding what enters that scope is not the map's job.

> **Open question:** how to represent purely technical and operational work without secretly recreating a second backlog?

## Two maps, one repository

> **Proposal to be tested.**

The product engineer and the developer do different work, and the method wants them **out of sync**: neither should wait for the other, because waiting is where delays come from (see [Work spends its time waiting](01-diagnosis.md#work-spends-its-time-waiting)). Each works on what they choose, on their own map. Their work still affects the other's, so each needs to see what the other changed.

- **The functional map** belongs to the product engineer and the Product Owner. Its hierarchy follows the product: journeys, features, business rules.
- **The technical map** belongs to the developer. Its hierarchy follows the **code tree**: modules, layers, components.

Both maps are views of the same repository, and **Git is what synchronizes them**. Every intervention, by a human or by an agent acting for them, lands as a commit.

- **Every file carries two tags**: its functional classification (which feature or journey it serves) and its technical classification (which component or layer it belongs to). Code, tests, docs and decisions are all tagged.
- **A script regenerates both maps** from any state of the repository. A map is never edited by hand: it is computed.
- **Validation is per zone, not per repository.** A zone is one tile of a map, at any level of its hierarchy: a feature or a group of features, a module or a component. A participant validates one zone of their map at a time, never the whole application at a given date. Each validation records the zone and the repository state it applied to.
- **Each zone shows its drift since its validation**: how much of it changed since the participant validated it, by whom and why. For instance, the developer validated the authentication component; since then, the product engineer reworked the login journey and touched 3% of that component. The developer's map flags the authentication tile with that 3%, and the rest of the application stays quiet.

The two maps share the dependency graph and the validation states. A file tagged with a feature links the two: changing it can call into question both the technical validation of its component and the functional validation of its feature (see [Dependencies and propagation](06-coordination.md#dependencies-and-propagation)).

## Source of truth and maintenance

- The maps are computed from **structured files and tags committed with the code**, not maintained as images.
- Agents propose and apply tag and data updates after discussions with the Product Owner, the product engineer and the developer; humans review changes that commit comprehension and validations.
- The map data **references** specs, tests, decisions and components rather than copying their content.
- Each validation records the zone, the participant and the repository state it applied to, so that the drift of each zone can be computed.

## Comprehension dimensions

At minimum, the map distinguishes:

- **functional maturity**: do we understand the need and its exceptions?
- **technical maturity**: do we understand and master the implementation and its constraints?
- **validation status**: Product Owner, developer, outside specialists, end users, depending on the kind of evidence. User hypotheses stay pending until a user test settles them.

These dimensions do not collapse into a single "done". A feature can be clear on the business side yet technically fragile. A technical decision can be validated while usage remains poorly understood. Only their conjunction makes a feature ready for [acceptance](04-process.md#acceptance): validated on the functional map, and resting on technical zones whose validations still hold (see [Converging](04-process.md#converging)).

> **Proposal — statuses:** generated in V0 / to explore / under review / functionally validated / technically validated / accepted / user-tested / called into question. Validation is not necessarily monotonic.

## Visualization

> **Proposal — interactive treemap.**

- **One tile per feature or coherent group** on the functional map, **one tile per module or component** on the technical map, grouped hierarchically.
- **Tile area proportional to the estimated human effort of comprehension and validation**, not to lines of code or generation cost.
- **Color or hatching** to represent the active dimension: business uncertainty, technical uncertainty, validation, element called into question, etc.
- **Filters and reading modes**: Product Owner, product engineer, developer; switch to the other map to see how a tile projects there.
- **Deployment view**: the features that will be active at the next deployment, those that will not, and why (missing validation, drift, production zone not validated).
- **Drift highlighting**: each tile shows how much it changed since it was last validated, with who changed it and why; a validated tile with no drift stays quiet.
- **Hovering or selecting a tile**: highlights the tile and its dependencies, possibly with drawn links.
- **Highlighting that fades with graph distance**: direct dependencies stand out more, indirect ones are progressively dimmed.
- The treemap hierarchy and the **dependency graph** are complementary: the latter is displayed dynamically when needed.
- Both dependency directions are distinguished: the elements **a tile depends on** and those **that depend on it**, to visualize the blast radius of a change.

> **Open question:** size tiles by reference effort (stable map) or by remaining effort (shows work still needed, but the geometry keeps changing)? The legend will have to state the chosen convention.
