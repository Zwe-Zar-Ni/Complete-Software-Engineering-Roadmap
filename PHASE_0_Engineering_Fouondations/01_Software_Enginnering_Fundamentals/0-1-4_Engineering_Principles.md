# Engineering Principles

> Software engineering principles are general guidelines for making technical decisions under constraints. They exist because software development involves competing objectives.

**Engineering principles are not rigid rules**

A principle is different from a rule or implementation technique.

**Category : Example**
Principle : Minimize unnecessary complexity.
Practice : Separate responsibilities into modules.
Technique : Use dependency injection.
Tool : Laravel service container.

**The principle matters more than blindly following the practice.**

## Five foundational engineering principles

### 1. Simplicity — Minimize unnecessary complexity

Complexity is not inherently bad. Some problems genuinely require sophisticated solutions.
The objective is to avoid complexity that doesn't solve a meaningful problem.
The important distinction:

- Essential complexity: Complexity imposed by the actual problem.
- Accidental complexity: Complexity introduced by our implementation choices.

Good engineering minimizes accidental complexity without ignoring essential complexity.
**Trade-off: An excessively simplified design can also become inadequate when the problem grows.**

---

### 2. Separation of concerns — Give different responsibilities appropriate boundaries

A software system contains different responsibilities that change for different reasons.
Separation of concerns describes how we distinguish responsibilities.
For example, separating SMS delivery from a booking logic is separation of concerns.
**Trade-off: Too much separation creates unnecessary abstractions, indirection, and coordination overhead.**

---

### 3. Modularity — Manage complexity through well-defined components

Modularity is related to separation of concerns, but it focuses on how the system is divided into components.
Modularity describes how we organize the responsibilities into components with meaningful boundaries.
A good module should ideally have:

- High cohesion: Its responsibilities belong together.
- Low coupling: It has limited unnecessary dependencies on other modules.
- Clear interfaces: Other components know how to interact with it without knowing its internal implementation.

Other modules should interact with it through defined interfaces rather than directly manipulating its internal state.
This becomes particularly important as teams and codebases grow.
Putting notification delivery behind a well-defined notification module is modularity.
**Trade-off: Excessively small modules can make navigation and understanding more difficult. Modularity is about meaningful boundaries, not maximizing the number of files.**

---

### 4. Design for change — Expect requirements and environments to evolve

Software is rarely static.
A design that assumes today's requirements will never change can become expensive to maintain.
However, this doesn't mean predicting every possible future requirement.
Instead, identify areas likely to change and avoid unnecessary dependencies between them.
This is a fundamental distinction:
**Design for plausible change, not imaginary future requirements.**

---

### 5. Fail safely — Assume failures will happen

A production system operates in an imperfect environment.
Databases become unavailable. Network requests time out. External APIs fail. Users submit duplicate requests.
The objective isn't to prevent every possible failure.
It's to ensure failures don't produce unacceptable consequences and that the system can recover appropriately.
This principle will become particularly important when studying reliability and distributed systems.

---

## The important connection

These principles aren't independent.
For example:

- Modularity can improve maintainability.
- Simplicity can improve maintainability and reduce operational complexity.
- Designing for change can reduce future modification costs.
- Failing safely improves reliability.
- Separation of concerns can make testing easier.
  But applying any principle excessively can undermine another.

That's why engineering is fundamentally about judgment and trade-offs rather than mechanically following best practices.
Line count is a weak indicator. The real problem is whether responsibilities are mixed, dependencies are excessive, and changes have an unnecessarily large impact.

> Prioritize problems according to their consequences, not merely how unpleasant their implementation looks.

### Exercise 1 — Apply the principles

Scenario: CuraSync appointment booking
Imagine the current implementation has these characteristics:

1. The entire booking workflow is implemented in one Laravel controller containing approximately 800 lines.
2. Appointment availability is checked by querying MySQL before creating a booking, but there is no database-level protection against conflicting bookings.
3. SMS notifications are sent directly inside the booking controller.
4. The development team has introduced a microservice for notifications, even though it is currently used by only one application.
5. Every time the appointment cancellation rules change, developers need to modify several unrelated parts of the application.

Answer these four questions:

1. Identify the engineering problems.
   Which of the five engineering principles discussed above are being violated or inadequately applied? Explain why.

2. Prioritize improvements.
   You have only two development days available. Which problems would you address first, and why?

3. Explain the trade-offs.
   Would you immediately refactor the entire controller into multiple services and modules? Why or why not?

4. Think beyond the immediate implementation.
   What information would you investigate before deciding how to redesign the booking workflow?

### Exercise 2

Consider this situation:

A developer proposes introducing a generic notification framework with:

- A notification interface.
- Separate SMS, email, and push implementations.
- A notification factory.
- A notification dispatcher.
- A notification registry.
- A notification configuration manager.
  Currently, the application only sends SMS notifications, and there are no confirmed plans for additional channels.

Question:

Would you approve this design? Explain:

1. Which engineering principles support or oppose the proposal?
2. What would you implement instead?
3. Under what circumstances would the proposed abstraction become justified?
