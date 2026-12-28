# Software Lifecycle Models

> A software lifecycle model describes how software development activities are structured, sequenced, coordinated, and repeated throughout the development lifecycle.

It helps determine:

- When requirements are gathered and validated.
- When architectural decisions are made.
- How implementation work is organized.
- When testing occurs.
- How feedback influences subsequent work.
- How changes are incorporated.

**Different models make different assumptions about uncertainty, requirements, risk, feedback, and delivery.**
**The appropriate lifecycle model depends partly on how much you know, how much is likely to change, and how expensive it is to discover mistakes late.**

**Model : Central idea**
Waterfall : Sequential development stages
Iterative : Repeated refinement through cycles
Incremental : Delivering the system in functional portions
Agile : An adaptive philosophy emphasizing feedback and incremental value

1. Different projects vary in requirement stability, uncertainty, and stakeholder involvement.

- Wrong fit for uncertainty and change : Model like waterfall struggles for hospital system when requirements evolve or aren't clear upfront, forcing expensive rework later. And heavy iterative or adaptive setups can feel chaotic or over-engineered on small, well-defined work with fixed specs for Government integration.
- Misaligned feedback and delivery timing : Hospital system needs early prototypes or frequent user validation get bottlenecked if testing and review only happen near the end. Meanwhile, Government system with strict upfront compliance or infrastructure dependencies can suffer scope churn if cycles stay too open-ended.

2. When requirements are unclear, stakeholders disagree, and workflows are poorly documented, trying to lock down a complete specification upfront almost always leads to building the wrong system. Frequent working software demonstrations and user feedback solve these exact problems in several key ways. Missing steps are caught early during hands-on reviews. Working prototypes settle debates through real testing. Change is expected and built into every development cycle.

3. Iterative teams start with high-level goals and rough requirements, then clarify details as they learn. Even when building a minimal prototype to test assumptions, the team needs enough initial framing so feedback is useful rather than aimless. Each cycle typically pairs building and testing with stakeholder reviews that reshape what gets built or refined next.

### Types of uncertainty

1. Requirements uncertainty
   We don't know exactly how appointment cancellation should work.
2. Technical uncertainty
   We don't know whether the external API can handle our integration requirements.
3. Operational uncertainty
   We don't know how the system will behave under production traffic.
