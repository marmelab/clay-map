# 5. Comprehension map

The comprehension map is the core of the method.

## What it represents

A **single map**, with several viewpoints, brings together:

- features, journeys, business rules and needs;
- technical elements, architecture, constraints and cross-cutting risks;
- dependency links and impacts;
- assumptions, decisions, associated tests and validation evidence;
- uncertainties and comprehension states, which may change;
- blockers and input requests (see [Coordination](06-coordination.md));
- estimated, remaining and spent comprehension effort (see [Progress and forecasting](07-progress-and-forecasting.md)).

It **replaces the backlog** as the main representation of progress. Actions to take are derived from what is uncertain, blocked, invalidated or prioritized.

> **Open question:** how to represent purely technical and operational work without secretly recreating a second backlog?

## Source of truth and maintenance

- The map is described by **structured files committed with the code**, not by a manually maintained image.
- Agents propose and apply its updates after discussions with the Product Owner, the product engineer and the developer; humans review changes that commit comprehension and validations.
- It **references** specs, tests, decisions and components rather than copying their content.

## Comprehension dimensions

At minimum, the map distinguishes:

- **functional maturity**: do we understand the need and its exceptions?
- **technical maturity**: do we understand and master the implementation and its constraints?
- **validation status**: Product Owner, developer, end users, depending on the kind of evidence.

These dimensions do not collapse into a single "done". A feature can be clear on the business side yet technically fragile. A technical decision can be validated while usage remains poorly understood.

> **Proposal — statuses:** generated in V0 / to explore / under review / functionally validated / technically validated / user-tested / called into question. Validation is not necessarily monotonic.

## Visualization

> **Proposal — interactive treemap.**

- **One tile per feature or coherent group**, grouped hierarchically.
- **Tile area proportional to the estimated human effort of comprehension and validation**, not to lines of code or generation cost.
- **Color or hatching** to represent the active dimension: business uncertainty, technical uncertainty, validation, element called into question, etc.
- **Filters and reading modes**: Product Owner, product engineer, developer; business or technical focus.
- **Hovering or selecting a tile**: highlights the tile and its dependencies, possibly with drawn links.
- **Highlighting that fades with graph distance**: direct dependencies stand out more, indirect ones are progressively dimmed.
- The treemap hierarchy and the **dependency graph** are complementary: the latter is displayed dynamically when needed.
- Both dependency directions are distinguished: the elements **a tile depends on** and those **that depend on it**, to visualize the blast radius of a change.

> **Open question:** size tiles by reference effort (stable map) or by remaining effort (shows work still needed, but the geometry keeps changing)? The legend will have to state the chosen convention.
