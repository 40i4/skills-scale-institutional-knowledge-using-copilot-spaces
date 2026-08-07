# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## Delivery Lead

### Role Summary
The Delivery Lead focuses on sprint-level execution and day-to-day coordination of the delivery team to ensure backlog items flow predictably through the delivery pipeline.

### Responsibilities
- Coordinate sprint planning, standups, and delivery cadence
- Maintain the project board and ensure work items meet the Definition of Done before handoff
- Track cross-team dependencies and coordinate mitigations
- Ensure work is decomposed into shippable increments
- Monitor sprint health (scope, capacity, blockers)

### Typical Interactions
- Works closely with Project Manager on schedules and risk escalation
- Partners with Developers and Engineering Manager on task breakdown and capacity
- Aligns with Product Manager on prioritization and acceptance criteria
- Coordinates with QA on test readiness and with Support for release readiness

### Example Scenarios
- Primary contact for daily blockers that affect sprint delivery
- Coordinates cutover activities for incremental releases that require cross-team coordination

---

## Engineering Manager

### Role Summary
The Engineering Manager owns team capacity, technical staffing, and people-related concerns that impact delivery and long-term technical health.

### Responsibilities
- Capacity planning and allocation across teams
- People management, coaching, and career development
- Identify and mitigate technical risks and debt
- Drive engineering practices, code quality, and observability improvements
- Support hiring and upskilling efforts

### Typical Interactions
- Works with Project Manager and Delivery Lead on resourcing and timeline trade-offs
- Partners with Product Manager on scope versus capacity discussions
- Supports Developers with technical direction and unblockings

### Example Scenarios
- Recommends adding headcount or contractors to meet a delivery milestone
- Coordinates technical spikes to de-risk complex stories

---

## UX Researcher / Designer

### Role Summary
The UX Researcher / Designer ensures the product is usable and meets user needs by running research, prototyping, and validating design decisions.

### Responsibilities
- Plan and execute user research and usability studies
- Produce wireframes, prototypes, and annotated designs
- Define UX acceptance criteria and collaborate on accessibility
- Validate solutions with users and provide feedback into backlog

### Typical Interactions
- Partners with Product Manager to define user outcomes and acceptance criteria
- Works with Developers to review implementation constraints and provide design assets
- Coordinates with QA to define UX-focused tests and acceptance checks

### Example Scenarios
- Primary contact for usability questions during sprint reviews
- Runs a rapid usability validation before a feature is merged to reduce rework

---

## Data Analyst / Analytics Owner

### Role Summary
The Data Analyst owns the definition and measurement of success metrics, instrumentation, and dashboarding to ensure feature impact is measurable and trustworthy.

### Responsibilities
- Define success metrics and event semantics for features
- Own instrumentation requirements and validate data quality
- Build and maintain dashboards and experiment analyses
- Provide data-driven insights to Product and Engineering

### Typical Interactions
- Works with Product Manager to align on metric definitions and targets
- Collaborates with Developers to implement instrumentation and debug data issues
- Shares reports with Project Manager for status and retrospective insights

### Example Scenarios
- Validates metric instrumentation prior to feature release
- Produces a dashboard used in weekly stakeholder updates to show progress against success metrics

---

## Product Operations / Release Manager

### Role Summary
Product Operations or Release Manager coordinates release logistics, documentation, and communications to ensure releases are predictable and safe.

### Responsibilities
- Coordinate release schedules and deployment windows
- Maintain release notes, runbooks, and rollback plans
- Validate pre-release checklists and post-deploy verifications
- Manage cross-team communication for releases (support, SRE, stakeholders)

### Typical Interactions
- Works with Project Manager and Delivery Lead to schedule releases
- Coordinates with SRE/Ops and Developers for deployment readiness
- Notifies Support and Stakeholders about releases and any migration steps

### Example Scenarios
- Primary contact for packaging release notes and orchestrating the go/no-go decision
- Runs the post-deploy verification checklist with SRE and QA

---

## Support Lead / Customer Success Liaison

### Role Summary
The Support Lead acts as the bridge between customers and the delivery team, triaging reported issues and providing customer context for prioritization.

### Responsibilities
- Triage incoming customer issues and assess severity
- Provide reproducible steps and customer impact context to the team
- Communicate incident updates and workarounds to customers and stakeholders
- Feed customer insights back into the product backlog

### Typical Interactions
- Escalates critical issues to Project Manager and SRE
- Works with Developers and QA to reproduce and prioritize fixes
- Collaborates with Product Manager on customer-driven prioritization decisions

### Example Scenarios
- Primary contact during an incident for customer-facing communication
- Curates examples and logs that are used to reproduce and prioritize a bug fix

---

## Security Engineer

### Role Summary
The Security Engineer provides security guidance across the lifecycle, performs reviews, and helps ensure the product meets security standards and threat models.

### Responsibilities
- Conduct threat modeling and security reviews for features
- Validate CI security scan findings and guide remediation
- Advise on secure design patterns and access controls
- Support incident response for security-related incidents

### Typical Interactions
- Works with Developers to remediate vulnerabilities
- Advises Project Manager and Product Manager on residual risk and mitigations
- Coordinates with SRE for operational controls and monitoring

### Example Scenarios
- Required reviewer for high-risk features or infrastructure changes
- Leads post-incident security analysis and recommended mitigations

---

## Site Reliability Engineer (SRE) / Ops Lead

### Role Summary
The SRE / Ops Lead owns production reliability, observability, and operational readiness to ensure services remain available and performant.

### Responsibilities
- Define and maintain SLAs/SLOs and monitoring
- Create and maintain runbooks and incident response playbooks
- Support deployment pipelines and post-deploy verifications
- Work on performance improvements and capacity planning

### Typical Interactions
- Collaborates with Developers on deployability and observability
- Works with Product Operations on release readiness and rollback plans
- Engages with Support during incidents to restore service and communicate impact

### Example Scenarios
- Primary contact for on-call rotations and incident triage
- Executes load testing and advises on scaling strategies

---

## How to extend this document
When adding new personas, follow this format:

- Persona name
- Role summary
- Responsibilities (bulleted)
- Typical interactions / handoffs with existing roles
- Example scenarios where this persona is the primary contact

Consider reviewing proposed persona updates with PM, PdM, Engineering Managers, Security, and Support to ensure accuracy and clear handoffs.
