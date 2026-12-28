# Technical Debt and Its Consequences

Technical debt is the future engineering cost created by decisions that make the current implementation more difficult, expensive, or risky to change or operate.

The key idea is that a decision can make today's work easier while making tomorrow's work harder.
A useful initial assessment:

- Impact: What happens if the debt remains?
- Exposure: How frequently does the affected code or infrastructure matter?
- Remediation cost: How difficult and risky is fixing it?
- Urgency: Is there a deadline, security concern, operational incident, or upcoming change that makes it more important now?

Technical debt is often explained using three financial concepts:
**Financial concept** : Technical debt equivalent
**Principal** : Effort required to fix or improve the implementation
**Interest** : Additional effort caused by leaving the debt unresolved
**Compounding** : Debt making subsequent changes increasingly difficult

## Categories of Technical Debt

Where technical debt can exist

1. Code debt
   Poor implementation structure, duplicated logic, excessive complexity, or unclear responsibilities.
   Example: Cancellation rules duplicated across Laravel controllers.

2. Design debt
   Poorly designed components, interfaces, data models, or responsibility boundaries.
   Example: Appointment status transitions are not modeled consistently.

3. Architectural debt
   System-level structural decisions that make evolution, scaling, or integration unnecessarily difficult.
   Example: Introducing a notification microservice that creates operational complexity without a meaningful architectural benefit.

4. Test debt
   Missing, unreliable, slow, or inadequate automated tests.
   Example: No integration tests verify concurrent appointment bookings.

5. Documentation debt
   Missing or outdated technical documentation that makes systems difficult to understand and operate.
   Example: No documented explanation of payment webhook processing or recovery procedures.

6. Infrastructure debt
   Outdated or inefficient infrastructure, deployment processes, environments, and operational configurations.
   Example: Manually deploying production releases without a reliable rollback process.

7. Dependency debt
   Outdated, unsupported, incompatible, or unnecessarily complex third-party dependencies.
   Example: Depending on an abandoned Laravel package that prevents upgrading the framework.

   Technical debt is not necessarily a problem with the software's current output.

It is a problem with the consequences of its implementation and engineering decisions.

This is why we must distinguish:

- **Correctness**: Does it do what it is supposed to do?
- **Maintainability**: How easily can engineers understand, modify, and extend it?
- **Reliability**: Does it continue behaving correctly under expected operating conditions and failures?
- **Scalability**: Can it accommodate increased workload within acceptable constraints?
  These qualities interact, but they are not interchangeable.

For example, a system can have no current functional bugs but still be unreliable under concurrent booking requests. It can also be reliable at its current workload but expensive to extend.

Technical debt doesn't mean every future change will be difficult. It means an existing decision creates an additional cost or risk relative to a more appropriate alternative.

Technical debt is acceptable when its expected benefits justify its future costs and risks, and those risks remain within acceptable limits.

## Managing and prioritizing debt

A common misconception is that the solution to technical debt is simply to allocate time for refactoring.
Refactoring is one possible solution, but first the team needs to understand which debt is worth addressing.

### 1. Make technical debt visible

Technical debt that nobody knows about is difficult to manage.

A simple technical debt register can help:
**Debt : Consequence : Priority**
Vulnerable payment dependency : Security exposure : High
Missing payment tests : Regression risk : High
Duplicated cancellation logic : Expensive future changes : Medium
Inconsistent date formats : Data interpretation problems : Medium
Undocumented deployment : Operational dependency on one engineer : High

The purpose isn't to document every imperfect piece of code. It's to make meaningful engineering risks visible.

### 2. Prioritize based on consequences

Not all debt deserves immediate attention.

Consider these factors:

- Impact: How much damage could this cause?
- Likelihood: How likely is the problem to materialize?
- Exposure: How frequently does the affected code or infrastructure get used?
- Remediation cost: How difficult is it to address?
- Urgency: Is the problem becoming more expensive or dangerous over time?

The objective is not to eliminate all technical debt. It is to keep the debt's consequences within acceptable limits.

### 3. Choose an appropriate repayment strategy

There are several ways to address debt.
**Strategy : When it makes sense**
Fix immediately : Serious security, reliability, or data integrity risks
Refactor alongside feature work : Existing debt directly affects a new requirement
Allocate dedicated engineering time : Significant debt requires coordinated remediation
Document and monitor : Debt is understood, acceptable, and not currently worth repaying
Leave it alone : Remediation costs exceed the expected consequences

### 4. Avoid treating technical debt as a code-cleanliness competition

Engineering priority should follow risk and consequences, not aesthetic preference.

### Exercise 1 — Recognizing technical debt

Consider these four situations:

1. A developer duplicates a small utility function in two places to meet a deadline. Both implementations are simple and unlikely to change.
2. A booking application stores appointment status as arbitrary strings throughout the codebase, with no consistent definition of valid states.
3. A developer introduces a database index that improves query performance but slightly increases write overhead.
4. A team uses an outdated third-party library because upgrading it would require substantial migration work.
   For each situation, answer:

- Is this necessarily technical debt? Why or why not?
- If it is debt, is it intentional or accidental?
- What future cost or risk could it create?
- Would you prioritize addressing it now, later, or not at all?

### Exercise 2 — Prioritization under constraints

Imagine you're maintaining CuraSync. You have only two engineering days available before the next release.

There are four known issues:
Issue Situation
A Duplicate appointment cancellation logic exists in two controllers. Both currently behave correctly.
B An outdated payment SDK has a known security vulnerability relevant to your integration.
C The admin dashboard has poorly structured React components, making UI changes slower.
D The database has several redundant indexes that increase storage and write overhead, but no noticeable performance problem.
Your task:

1. Rank these issues by priority.
2. Explain your reasoning and the consequences of delaying each one.
3. Explain which issues you would actually address within the two available days.
4. Identify what additional information you would investigate before committing to a fix.
   Don't assume the technically messiest issue deserves the highest priority.

### Exercise 3 — Classifying technical debt

Consider these situations:

1. A React application uses a global Zustand store for nearly every piece of state, including temporary modal visibility and individual form inputs.
2. A Laravel application has almost no automated tests. Every release requires extensive manual regression testing.
3. A team deploys directly to production using SSH and manual commands. Only one developer knows the complete deployment procedure.
4. A database stores appointment dates as strings in several different formats.
5. A system uses three different libraries to perform essentially the same HTTP-client functionality.
6. A developer fixes a production bug but doesn't update the outdated documentation describing the affected behavior.
   For each situation, identify:

- The primary category of debt.
- Any secondary categories that apply.
- The problem this debt creates.
- Whether you would prioritize remediation immediately, incrementally, or only when related changes become necessary.

# Refactoring

## Costs of refactoring

> Refactoring should have a reason, such as a change requirement, growing inconsistency, or increasing maintenance cost. Don't pay an abstraction cost today merely to avoid a hypothetical refactoring cost tomorrow. The priority depends on how widely the inconsistency affects the system and what failures it can cause.

- Time
- , Regression risk.
- Testing effort.
- Future maintenance savings.
- Deployment risk.
- Opportunity cost.

## Incremental refactoring

1. Identify the actual responsibilities and dependencies.
2. Identify the most problematic boundaries.
3. Refactor incrementally.
4. Preserve existing behavior through appropriate tests.
5. Avoid introducing abstractions without a clear benefit.

---
