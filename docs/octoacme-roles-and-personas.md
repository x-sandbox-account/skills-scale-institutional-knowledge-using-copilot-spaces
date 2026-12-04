# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A person may hold more than one role on a small team. When a specialist role is not staffed, the Project Manager and Product Manager should agree on an existing owner for its responsibilities and make that assignment visible to the team.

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

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator helps the delivery team work effectively, supports agreed delivery practices, and improves the flow of work. This role facilitates the team; it does not replace the Project Manager's overall delivery coordination or the Product Manager's prioritization decisions.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives as agreed with the team
- Help identify and remove team-level impediments, escalating cross-team blockers
- Make work-in-progress, delivery risks, and process bottlenecks visible
- Encourage continuous improvement and follow up on agreed team actions

### Interaction with Existing Roles
- Partners with the Project Manager on dependencies, escalations, and delivery status while preserving the PM's ownership of the project plan and stakeholder coordination
- Works with Developers to improve collaboration and flow without directing technical implementation
- Coordinates with QA/Testing on feedback loops and readiness practices
- Aligns with the Product Manager so team ceremonies support prioritized, well-understood backlog items

---

## Release Manager

### Role Summary
The Release Manager coordinates release readiness and deployment communications so approved changes can be shipped safely and verified.

### Responsibilities
- Maintain the release schedule, readiness checklist, and stakeholder notifications
- Coordinate go/no-go inputs, deployment sequencing, and rollback or mitigation plans
- Confirm that release notes, smoke tests, and post-deployment checks have owners
- Track deployment status and coordinate follow-up when verification identifies an issue

### Interaction with Existing Roles
- Works with the Project Manager on milestone timing, dependencies, risks, and release status
- Confirms with the Product Manager the scope, acceptance status, and stakeholder messaging for the release
- Coordinates with Developers and QA/Testing on build readiness, test results, smoke tests, and rollback feasibility
- Partners with Support/Customer Success on customer-facing notices, known issues, and support readiness
- The role coordinates readiness and execution; product scope and prioritization remain with the Product Manager, and technical implementation remains with Developers

---

## Security Lead

### Role Summary
The Security Lead helps teams identify and address security risks throughout planning, implementation, testing, and release.

### Responsibilities
- Advise on security requirements, threat modeling, and risk assessment
- Identify appropriate security controls and review relevant design or implementation choices
- Coordinate security testing and track findings through remediation or an explicit risk decision
- Advise on security incident readiness and the security escalation path

### Interaction with Existing Roles
- Works with Developers to integrate security into designs, code, and remediation plans
- Partners with QA/Testing to include relevant security checks in the test approach
- Coordinates with the Project Manager to record security risks, owners, mitigations, and escalations
- Advises the Product Manager and stakeholders about security trade-offs and residual risk; security incidents follow the security incident runbook and notify Security on-call

---

## UX / Design Lead

### Role Summary
The UX / Design Lead represents user needs in solution design and helps ensure experiences are usable, accessible, and consistent.

### Responsibilities
- Plan and synthesize user research or usability feedback
- Develop and maintain interaction designs, prototypes, and design guidance
- Validate proposed experiences against user needs and accessibility expectations
- Communicate design decisions and open questions to the delivery team

### Interaction with Existing Roles
- Partners with the Product Manager to connect user needs, product outcomes, and backlog priorities
- Works with Developers to assess feasibility and resolve implementation questions
- Collaborates with QA/Testing on usability-related acceptance criteria and validation
- Shares findings with the Project Manager to surface research dependencies or schedule risks and includes stakeholders in relevant reviews

---

## Business Analyst

### Role Summary
The Business Analyst translates stakeholder needs and business processes into clear, traceable requirements that the team can plan, implement, and validate.

### Responsibilities
- Elicit and document requirements, workflows, assumptions, and constraints
- Clarify and maintain acceptance criteria and links between needs and backlog items
- Identify process gaps, edge cases, and dependencies for team review
- Support scope clarification and requirements change discussions

### Interaction with Existing Roles
- Works with the Product Manager to refine requirements and keep them aligned with product outcomes and priorities
- Engages stakeholders to clarify needs, then records decisions for the team
- Partners with Developers and QA/Testing to resolve questions and ensure acceptance criteria are implementable and verifiable
- Coordinates with the Project Manager on requirements-related dependencies, decisions, and changes that may affect scope or timeline

---

## Support / Customer Success Lead

### Role Summary
The Support / Customer Success Lead prepares customer-facing teams for changes and brings customer impact and feedback into delivery decisions.

### Responsibilities
- Identify support readiness needs, training, and customer communication requirements
- Prepare support guidance, known-issue notes, and workarounds for releases
- Surface customer feedback and recurring issues to the delivery team
- Monitor support signals after release and coordinate escalation of customer-impacting issues

### Interaction with Existing Roles
- Works with the Product Manager to communicate customer needs, impact, and feedback that may inform prioritization
- Coordinates with the Release Manager, or Project Manager when no Release Manager is assigned, on rollout timing and release communications
- Partners with Developers and QA/Testing to understand defects, workarounds, and verification status
- Shares emerging customer risks with the Project Manager for tracking and escalation

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead helps teams define how outcomes will be measured and ensures the data needed to assess impact is available and interpreted responsibly.

### Responsibilities
- Translate success metrics into measurement plans, definitions, and reporting needs
- Identify required instrumentation and data-quality checks
- Validate dashboards or analyses and explain limitations in the data
- Review post-release results and communicate evidence relevant to product decisions

### Interaction with Existing Roles
- Partners with the Product Manager to define outcome measures and interpret results against product goals
- Works with Developers to plan and validate instrumentation and data collection
- Coordinates with the Project Manager on analytics dependencies, owners, and delivery milestones
- Collaborates with QA/Testing on measurement validation and with stakeholders on clear, appropriately qualified reporting

---

## Documentation Owner / Technical Writer

### Role Summary
The Documentation Owner or Technical Writer ensures that user, technical, and operational documentation is accurate, usable, and aligned with delivered changes.

### Responsibilities
- Identify documentation needs and plan updates alongside feature or release work
- Draft, review, and maintain user guidance, release notes, and operational documentation as assigned
- Verify terminology, instructions, and known limitations with subject matter experts
- Track documentation review and publication as part of delivery readiness

### Interaction with Existing Roles
- Works with the Product Manager to understand user needs, terminology, and feature intent
- Partners with Developers and QA/Testing to verify technical behavior, procedures, and edge cases
- Coordinates with the Release Manager, or Project Manager when no Release Manager is assigned, to include documentation in readiness checks and release notes
- Collaborates with Support/Customer Success to ensure help content addresses common customer questions and known issues

---

## Role Assignment and Collaboration

- The Project Manager coordinates the plan, dependencies, risks, and cross-team communication; the Product Manager owns product outcomes and backlog priorities. Specialist roles contribute advice and deliverables within those accountabilities rather than silently taking them over.
- At project kickoff or planning, identify which of these roles are needed, name the person accountable for each needed responsibility, and record any roles combined or covered by an existing team member.
- Make handoffs, decision owners, and escalation paths explicit in the project plan, backlog, risk register, or release checklist as appropriate.
- For a role that is not staffed, the Project Manager and Product Manager agree who covers its responsibilities and communicate that assignment to the team and stakeholders.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
