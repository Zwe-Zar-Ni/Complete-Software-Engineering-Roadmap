# Reliability

## Defination

> In software engineering, reliability is the ability of a system to perform its required functions correctly and consistently under specified conditions for a specified period.

Some problems aren't necessarily caused by incorrect business logic in the original implementation.
Some happen because components, networks, and external dependencies behave unpredictably.

**So, how do we ensure that software continues to behave correctly even when parts of its environment stop behaving as expected?**

### A. Perform its required functions

A system must fulfill its intended responsibilities.

For example, an appointment platform must correctly:

- Create appointments.
- Enforce appointment availability rules.
- Prevent conflicting bookings.
- Preserve appointment records.

Simply returning HTTP 200 doesn't demonstrate reliability. The operation must actually produce the correct outcome.

### B. Under specified conditions

Reliability isn't measured in isolation.
A system might behave correctly with 10 concurrent users but encounter problems with 1,000.
It might work perfectly when all dependencies are healthy but fail when an external API becomes unavailable.
Therefore, we need to consider the conditions under which the system is expected to operate.

### C. For a specified period

Reliability also has a time dimension.
A system that works correctly for five minutes but begins producing incorrect results after several hours isn't particularly reliable.
We care about sustained correct operation, not just successful execution during a demonstration.

### Reliability is not the same as availability

**Concept** : Primary concern
**Reliability** : Does the system continue performing its required functions correctly?
**Availability** : Is the system operational and accessible when needed?

They are related, but they aren't interchangeable.
A system can be highly available while producing incorrect results. Likewise, a system can experience temporary downtime while preserving data integrity and recovering correctly.
This is why simply measuring uptime isn't enough to evaluate software reliability.

### The central idea

> Reliable software isn't software that never experiences failures. It's software engineered to maintain correct behavior, protect its important guarantees, and recover appropriately when failures occur.

This changes how we approach software development.

Instead of asking only:

- Does the API work?
- Does the database respond?
- Does the application successfully complete the request?

We also ask:

- What happens if the database stops responding?
- What happens if a request succeeds but its response never reaches the client?
- What happens if an external dependency becomes unavailable?
- Can retries accidentally execute an operation twice?
- Can the system recover without corrupting its data?

These questions will lead us into fault tolerance, redundancy, resilience, graceful degradation, and other reliability engineering concepts

## How Software Fails

### Faults, errors, and failures

These three terms are closely related, but they describe different stages of a problem.

- Fault: The underlying cause of an incorrect condition.
- Error: An incorrect internal state produced by a fault.
- Failure: When the system's externally observable behavior deviates from its required behavior.

A patient books an appointment, but the application accidentally creates two bookings.
Here's a possible sequence:

1. Fault
   **Underlying cause of a problem**
   The booking endpoint doesn't handle retries correctly.
   The developer implemented a booking operation without protecting against duplicate requests.

2. Error
   **Incorrect internal state**
   The database ends up with two appointment records.
   The system's internal state is now incorrect relative to the intended operation.

3. Failure
   **Observable deviation from expected behavior**
   The patient sees two confirmed appointments.
   The externally observable behavior violates the booking requirements.

- Partial failure
  **Some system components fail while others continue operating**

- Ambiguous outcome
  **The caller cannot determine whether an operation succeeded**

The distinction matters because detecting an error and preventing a failure aren't necessarily the same thing.
For example, the backend might detect that an appointment record is duplicated and reject the second booking before returning a response. An internal error condition was encountered, but the system successfully prevented the incorrect result from reaching the user.

### Different categories of failures

#### 1. Hardware failures

Physical infrastructure can malfunction.
Examples:

- A server experiences a hardware failure.
- A storage device becomes unavailable.
- A machine unexpectedly loses power.
- A network interface stops functioning.

Even if your application code is perfectly implemented, hardware failures can affect its operation.

#### 2. Software failures

Software components can contain defects or encounter unexpected conditions.
Examples:

- A memory leak gradually exhausts available memory.
- An incorrect database query produces unexpected results.
- A background worker crashes because of an unhandled exception.
- A deployment introduces a regression.

These failures can occur even when the underlying infrastructure is healthy.

#### 3. Network failures

Distributed applications depend on communication between separate components.
Examples:

- A mobile application loses its internet connection.
- An API request times out.
- A connection is interrupted while transferring data.
- A request reaches the server, but the response never reaches the client.

Imagine this sequence:

1. The mobile application sends a booking request.
2. The backend successfully creates the appointment.
3. The response gets lost because of a network interruption.
4. The mobile application assumes the booking failed.

Did the booking actually fail?
No. The operation succeeded, but the client doesn't know that.
This is an example of an ambiguous outcome.
It becomes especially dangerous when clients automatically retry requests.

#### 4. Dependency failures

Modern applications rarely operate independently.
They rely on external services and internal dependencies.
For example, CuraSync might depend on:

- An SMS provider.
- An email delivery service.
- A payment gateway.
- A database.
- A cloud storage service.

If the SMS provider becomes unavailable, should patients still be able to book appointments?
That depends on the system's requirements and design.
The important point is that a dependency failure can affect your application even when your own application code and infrastructure remain healthy.

### Partial failures

In a simple application running on one machine, a failure might affect the entire process.
But in a distributed system, different components can fail independently.

The database works. The backend works. The SMS provider doesn't.
This is called a partial failure: some components of a distributed system continue functioning while others fail.
The application cannot always treat the entire system as either operational or unavailable.
It needs to understand which functionality is affected.
For example:

- Appointment booking might continue.
- Appointment records might remain accessible.
- SMS notifications might be temporarily unavailable.

A well-engineered system should ideally preserve essential functionality without allowing an optional dependency to unnecessarily bring down the entire application.

**A failure doesn't always mean a component is completely offline. Components can be operational but still behave incorrectly.**

**Component condition** : Example
**Crash failure** : Backend process stops responding.
**Omission failure** : A service fails to send an expected response.
**Timing failure** : An API responds too late.
**Incorrect response** : API returns incorrect appointment availability.
**Performance degradation** : Database becomes extremely slow under load.

### Failure Propagation and Cascading Failures

> What happens when the failure of one component causes other components to fail, eventually affecting the entire system? This is called failure propagation. When it develops into a chain of failures that overwhelms multiple components, we call it a cascading failure.

### Why does failure propagation happen?

1. Resource exhaustion
   Every software component operates with finite resources.
   - CPU capacity.
   - Memory.
   - Database connections.
   - Network connections.
   - Thread pools.

   When a component waits too long for another component, it may continue consuming resources while doing no useful work.
   Eventually, it cannot handle additional requests.

2. Dependency coupling
   A component might depend on another component's successful response before it can complete its own operation.

3. Retry amplification
   Retries are intended to improve reliability.
   However, poorly designed retries can make an existing failure worse.
   Imagine a service receiving 100 requests per second.If every failed request is retried three times, the service could receive substantially more traffic precisely when it has the least capacity to handle it.
   Retries can therefore amplify failures rather than resolve them.

4. Shared resource contention
   Two apparently independent features might share the same infrastructure.
   For example:
   - Booking requests.
   - Doctor profile requests.
   - Appointment history requests.

All three might use the same Laravel worker pool.
If booking requests occupy every worker while waiting for an external service, unrelated features become unavailable too.
This is an important architectural consideration: logical separation doesn't necessarily mean resource isolation.

### Failure propagation versus cascading failure

**Concept** : Meaning
**Failure propagation** : A failure in one component affects another component.
**Cascading failure** : Failure propagates through multiple components, potentially causing widespread system failure.

Not every propagated failure becomes a cascade.
The objective isn't necessarily to prevent every component from affecting another.
It's to prevent failures from spreading beyond acceptable boundaries.

### Limit the blast radius

In reliability engineering, the blast radius describes the extent of damage or disruption caused by a failure.

1. **Failures can spread.** A component doesn't need to fail directly to become affected by another component's failure.
2. **Dependencies create potential failure paths.** Especially when components synchronously wait for one another or share limited resources.
3. **Containment matters.** Good architecture limits how far a failure can propagate and protects critical functionality.

## Fault Tolerance

> Fault tolerance is the ability of a system to continue providing its required functionality despite failures in some of its components.

The important distinction is that fault tolerance doesn't necessarily mean preventing components from failing.
Instead, it means designing the system so that an individual component failure doesn't automatically become a system-wide failure.

### Four important fault-tolerance techniques

#### 1. Redundancy

Redundancy means having additional resources or components that can take over when the primary component fails.
Redundancy can exist at different levels:

- Application servers.
- Database replicas.
- Network connections.
- Storage systems.
- Availability zones.

However, redundancy has an important limitation.

Duplicating components doesn't automatically eliminate shared failure risks.
For example, two application servers running on the same physical machine still share a hardware failure domain.
Likewise, two database replicas in the same availability zone might both become inaccessible during a regional infrastructure incident.
This introduces the concept of failure domains: boundaries within which a single event can cause multiple components to fail together.

#### 2. Isolation

Isolation means preventing problems in one component from consuming resources or disrupting other components.

We can reduce this risk by separating responsibilities and resources.
This is closely related to the concept of a **bulkhead**. Bulkheads isolate resources so that one failing dependency or workload cannot consume everything.

#### 3. Timeouts

A timeout establishes the maximum amount of time a component should wait for another component to respond.

If the service doesn't respond within the configured limit, the request fails locally.
**A timeout doesn't necessarily mean the operation failed on the remote system.**
The payment provider might have successfully processed the payment even though its response arrived too late.
This is the same ambiguous-outcome problem.
Timeouts protect the resources, but they don't automatically guarantee that retrying an operation is safe.

#### 4. Circuit Breakers

A circuit breaker prevents an application from continuously calling a dependency that is already experiencing failures.

Rather than repeatedly attempting an operation that is unlikely to succeed, the application temporarily stops making those calls.
It has three states:

- CLOSED
  Normal Operation (Requests are allowed through to the dependency.)
- OPEN
  Requests blocked (Calls fail fast instead of repeatedly waiting for an unhealthy dependency.)
- HALF-OPEN
  Recovery testing (A limited number of requests are allowed to test whether the dependency has recovered.)

A timeout limits how long an individual request waits.
A circuit breaker limits repeated calls to an unhealthy dependency.

**Technique** : **Problem addressed**
**Redundancy** : Individual component failure
**Isolation** : Failure affecting unrelated components
**Timeout** : Indefinite waiting and resource consumption
**Circuit breaker** : Repeated calls to an unhealthy dependency

**Combining multiple techniques to protect different parts of the system.**

### Fault tolerance has costs

It is tempting to think that adding more redundancy, isolation, and protective mechanisms always makes a system better.
But every technique introduces additional complexity.
For example:

- Redundant servers increase infrastructure costs.
- Database replicas introduce replication lag and consistency considerations.
- Queues introduce asynchronous processing and eventual consistency.
- Circuit breakers require thresholds and recovery policies.
- Isolated resource pools require additional capacity planning.

Therefore, fault tolerance should be proportional to the importance of the functionality and the consequences of failure.
That's an engineering trade-off, not simply a technology choice.

### Summary

1. Fault tolerance is about continuing essential functionality despite component failures.
2. Redundancy provides alternative resources.
3. Isolation limits the spread of failures.
4. Timeouts prevent indefinite waiting.
5. Circuit breakers prevent repeated calls to unhealthy dependencies.
6. No single technique guarantees reliability. They work together.

## Resilience and Recovery

What happens when something actually goes wrong, and how does the system recover?
A system might successfully contain a failure, but that doesn't necessarily mean it can recover properly.

> Resilience is the ability of a system to withstand disruptions, adapt to adverse conditions, and recover while maintaining or restoring its required functionality.

Suppose the SMS provider of CuraSync becomes unavailable.
Our fault-tolerant architecture allows appointment bookings to continue while notification jobs accumulate in a queue.
We've prevented the SMS failure from disrupting appointment booking.
But what happens when the SMS provider comes back online?

- Are the pending notifications delivered?
- Does the system resume processing automatically?
- Can the notification worker handle the accumulated backlog?
- Will patients receive duplicate notifications?
- Could processing the backlog overwhelm the SMS provider again?
  These are resilience and recovery concerns.

**Fault tolerance focuses on surviving failures. Resilience additionally concerns how the system adapts and returns to normal operation.**

They overlap, but they emphasize different aspects of reliability.

### Recovery is not simply restarting a component

Consider a database connection failure. A simplistic recovery strategy might be to restart the application.
Sometimes restarting works. But it doesn't address the underlying problem.
For example:

- The database might still be unavailable.
- The database might be overloaded.
- Existing transactions might have partially completed.
- Retrying a request might create duplicate records.
- Restarting might interrupt unrelated operations.

A proper recovery strategy needs to understand the nature of the failure and the state of the system.

### Recovery mechanisms

#### 1. Retries

> A retry means attempting an operation again after it fails.

For example, CuraSync's notification worker attempts to send an SMS.
The provider temporarily returns an error.
Instead of immediately abandoning the notification, the worker tries again.
Retries are useful for transient failures: problems that occur temporarily and may disappear without intervention.
Examples:

- Temporary network interruptions.
- Short-lived service unavailability.
- Temporary rate limiting.
- Intermittent database connectivity.

However, retries aren't appropriate for every failure.

**Failure** : **Is retry useful?**
**Temporary network interruption** : Usually
**HTTP 429 rate limit** : Yes, after respecting retry guidance
**HTTP 400 invalid request** : Usually not
**Invalid authentication credentials** : Not until credentials are corrected
**Payment request with ambiguous outcome** : Only with appropriate duplicate protection

**Retrying an operation doesn't guarantee that the previous attempt failed. Retry strategies must consider idempotency and operation semantics**

#### 2. Exponential Backoff

Imagine thousands of notification workers retrying simultaneously.
They could overwhelm the provider even after it begins recovering.
Exponential backoff solves this by progressively increasing the delay between retry attempts.

The general formula is:
\[
d*n = \min(d*{\max}, d_0 \times 2^{n-1})
\]

Where:

- \(d_n\) = delay before retry \(n\).
- \(d_0\) = initial delay.
- \(d\_{\max}\) = maximum permitted delay.
- \(n\) = retry attempt number.
  This gives the failing dependency time to recover without receiving constant requests.

#### 3. Jitter

Exponential backoff has another potential problem.
Imagine 1,000 notification workers all experience the same failure at approximately the same time.
Their retry schedules become synchronized.
When the provider recovers, all 1,000 workers might send requests simultaneously.
This creates another traffic spike.

> Jitter introduces randomness into retry delays. Jitter is particularly useful in distributed systems where many independent clients or workers can retry simultaneously.

For example : Instead of every worker retrying after exactly four seconds, their delays might vary between two and four seconds.

#### 4. Dead Letter Queues (DLQ)

What happens if an SMS notification fails repeatedly?
Should the system retry forever?
Probably not.
An endlessly retrying job can:

- Consume resources.
- Accumulate unnecessary processing.
- Create excessive traffic.
- Prevent other jobs from progressing.

A common solution is a Dead Letter Queue.

> A DLQ stores messages that have exhausted their permitted retry attempts or otherwise cannot be processed.

A DLQ isn't simply a place where failed messages disappear.
It should support investigation and controlled recovery.
For example, if notifications fail because of invalid phone numbers, those messages should be investigated rather than blindly retried.
If the provider later recovers, eligible messages can be reprocessed.
Some queue systems provide native DLQ functionality, while others require application-level implementation.

### Recovery Point Objective (RPO)

> RPO defines how much data loss is acceptable following a disruptive event. RPO answers: How much recent data can we afford to lose?

Suppose CuraSync performs database backups every 24 hours.
The database experiences a catastrophic failure, and the latest usable backup is from yesterday.
Some recently created appointments might be lost.
For example:

- RPO = 24 hours: Up to 24 hours of data loss may be acceptable.
- RPO = 1 hour: At most one hour of data loss is acceptable.
- RPO = 0: No data loss is acceptable under the defined recovery scenario.

An RPO of zero is particularly demanding and requires an appropriate architecture; ordinary periodic backups cannot provide it.

### Recovery Time Objective (RTO)

> RTO defines the maximum acceptable time to restore a service following a disruption. RTO answers: How long can the system remain unavailable?

Suppose CuraSync experiences a database failure.
If the business requires appointment booking to resume within 30 minutes, the recovery strategy must be designed around that target.

**Objective** : **Question** : **Example**
**RPO** : How much data can we lose? : Maximum 1 hour
**RTO** : How long can recovery take? : Maximum 30 minutes

These objectives influence engineering decisions.
For example, a system with a very strict RTO might need automated failover instead of relying on engineers to manually restore a database from backups.
A strict RPO might require continuous replication or another mechanism to protect recent writes.
Neither target is universally correct. They depend on the consequences of downtime and data loss.

### Summary

**Mechanism** : **Primary purpose**
**Retry** : Attempt a failed operation again
**Exponential backoff** : Gradually increase retry intervals
**Jitter** : Prevent synchronized retry traffic
**Dead Letter Queue** : Isolate repeatedly failing messages
**RPO** : Define acceptable data loss
**RTO** : Define acceptable recovery time

Recovery needs to be deliberately engineered.
A system shouldn't simply restart and hope everything works again.
It needs appropriate retry policies, controlled failure handling, data protection, and recovery procedures.

**Concept** : **Main concern**
**Fault tolerance** : Continue operating despite component failures
**Resilience** : Withstand disruptions, adapt, and recover
**Recovery** : Restore functionality and an acceptable system state after disruption

These concepts overlap. They aren't mutually exclusive engineering disciplines.
For example, redundancy can provide fault tolerance through automatic failover, while the failover mechanism itself is also part of the system's recovery strategy.
