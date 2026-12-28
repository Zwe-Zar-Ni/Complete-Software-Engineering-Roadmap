# Maintainability

> A system can work correctly today while being difficult and expensive to change tomorrow.

Maintainability describes how easily and safely software can be understood, corrected, modified, and extended.
Maintainability isn't a single property. It emerges from several characteristics working together.

1. Understandability
   An engineer should be able to understand what a component does, why it exists, and how it interacts with the rest of the system.
   For example, consider a Laravel controller that handles appointment booking, payment processing, SMS notifications, and cancellation policies.
   Even if it works, understanding its behavior requires navigating several unrelated responsibilities.

2. Modifiability
   Changes should be possible without unnecessarily affecting unrelated functionality.
   Suppose CuraSync changes its SMS provider. Ideally, this should require modifying the notification integration, not the appointment booking rules.
   This is where separation of concerns and modularity become relevant.

3. Testability
   Engineers should be able to verify behavior without excessive effort.
   For example, if changing a cancellation rule requires manually testing the entire application because the booking workflow has no automated tests, the system is less maintainable.

4. Diagnosability
   When something goes wrong, engineers should be able to identify the cause efficiently.
   Meaningful logs, clear error messages, and understandable execution paths contribute to this.

**Maintainability is not the same as clean code**
Clean code can contribute to maintainability, but they aren't interchangeable.
The real question is not whether the code looks clean. It's whether engineers can safely understand and change the system at a reasonable cost.

## How do we evaluate maintainability?

There is no single measurement that tells us whether software is maintainable.

Useful indicators include:
**Indicator** : What it tells us
**Change lead time** : How long changes take to implement and deliver
**Regression frequency** : How often changes introduce unexpected problems
**Defect resolution time** : How difficult it is to investigate and fix defects
**Change impact** : How many unrelated components must be modified
**Test execution and coverage** : How much confidence automated verification provides
These are indicators, not definitive measurements. For example, high test coverage does not automatically mean tests are meaningful or that the architecture is maintainable.

Maintainability is a software quality attribute, but it is also an economic concern.
A maintainable system generally requires less effort and carries less risk when engineers need to modify it.
That connects directly to technical debt: accumulated debt often reduces maintainability and increases the cost of future changes.
