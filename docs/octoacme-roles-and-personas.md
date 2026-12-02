# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Roles may be combined or shared depending on project size, but each responsibility should have a clear owner.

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

## QA Engineer / Test Lead

### Role Summary
QA Engineers and Test Leads help the team validate that delivered work meets acceptance criteria and quality expectations. They guide test coverage and make quality risks visible; quality remains a shared responsibility across the team.

### Responsibilities
- Define a proportionate test strategy, including regression and integration coverage
- Coordinate exploratory, acceptance, and end-to-end testing where appropriate
- Triage defects and communicate their impact and release implications
- Identify gaps in testability and recommend improvements

### Interactions with Existing Roles
- Work with Developers early to make features testable, automate appropriate checks, and reproduce defects
- Align with Product Managers on acceptance criteria and expected behavior
- Coordinate with Project Managers on test dependencies, quality risks, and readiness reporting
- Partner with Release / Operations Leads on smoke-test plans and post-deployment checks

### Typical Communication
- Test plans, defect reports, and release-readiness updates
- Planning and review discussions with product and delivery teams

---

## UX Designer / User Researcher

### Role Summary
UX Designers and User Researchers help ensure solutions address user needs and are usable, accessible, and coherent.

### Responsibilities
- Plan or conduct user research and synthesize findings
- Create interaction flows, prototypes, and design guidance
- Identify usability and accessibility requirements
- Validate designs and implemented experiences with users or other appropriate methods

### Interactions with Existing Roles
- Partner with Product Managers to refine user problems, requirements, and product priorities
- Collaborate with Developers to assess feasibility and resolve implementation questions
- Work with QA Engineers / Test Leads to express usability and accessibility expectations as testable checks
- Share research findings and design decisions with Project Managers to inform dependencies and plans

### Typical Communication
- Research summaries, design reviews, prototypes, and accessibility notes
- Ongoing collaboration with product, engineering, and QA

---

## Engineering / Technical Lead

### Role Summary
Engineering or Technical Leads guide technical direction and help the development team make sound, maintainable implementation decisions. This role supports the team and does not replace the responsibilities of individual Developers or the Product Manager.

### Responsibilities
- Facilitate technical design and architecture decisions
- Help establish engineering standards and review significant changes
- Support technical estimation and identify technical dependencies
- Surface technical risks and propose practical mitigations

### Interactions with Existing Roles
- Guide and mentor Developers through design discussions, code review, and technical problem solving
- Explain technical options and trade-offs to Product Managers so product decisions are well informed
- Coordinate with Project Managers on dependencies, sequencing, capacity constraints, and technical risks
- Consult QA and Release / Operations Leads on testability, reliability, and operational needs

### Typical Communication
- Design proposals, technical reviews, and engineering planning
- Risk and dependency updates with project and product leads

---

## Release / Operations Lead

### Role Summary
Release / Operations Leads coordinate operational readiness and the safe deployment and support of changes. Depending on the team, these responsibilities may be held by an operations specialist, an on-call owner, or a delivery team member.

### Responsibilities
- Coordinate environments and deployment readiness
- Confirm monitoring, support ownership, and operational documentation are in place
- Prepare or review rollback and mitigation plans
- Coordinate release verification and operational handoff

### Interactions with Existing Roles
- Work with Developers and Engineering Leads on release artifacts, reliability, and supportability
- Coordinate with QA Engineers / Test Leads on smoke tests and verification criteria
- Align with Project Managers on release timing, dependencies, and stakeholder communications
- Consult Product Managers on user impact and release scope
- Coordinate with Security Representatives on required release controls or incident procedures

### Typical Communication
- Release checklists, deployment plans, operational handoffs, and incident updates

---

## Security Representative

### Role Summary
A Security Representative helps teams identify and address security requirements and risks throughout delivery. They may be a dedicated security partner or a designated contact for the project.

### Responsibilities
- Advise on security requirements, relevant controls, and threat considerations
- Review security-sensitive designs or changes and recommend mitigations
- Coordinate appropriate security testing and vulnerability follow-up
- Advise on security incident escalation and response expectations

### Interactions with Existing Roles
- Collaborate with Engineering Leads and Developers on secure design and implementation
- Coordinate with QA Engineers / Test Leads on security validation and tracking findings
- Inform Project Managers about security risks, owners, and escalation needs
- Work with Product Managers to clarify security-related requirements and trade-offs
- Partner with Release / Operations Leads on deployment controls and incident readiness

### Typical Communication
- Security reviews, tracked findings, risk updates, and incident-response coordination

---

## Business / Customer Stakeholder Representative

### Role Summary
A Business or Customer Stakeholder Representative brings relevant domain knowledge, customer feedback, and business context to project decisions. This persona represents stakeholder input; the Product Manager remains accountable for product prioritization unless the team explicitly agrees otherwise.

### Responsibilities
- Explain business context, user needs, and relevant constraints
- Provide timely feedback and decisions within their delegated authority
- Participate in milestone reviews, demos, or acceptance discussions as needed
- Raise changes in stakeholder needs or external dependencies

### Interactions with Existing Roles
- Work with Product Managers to share customer insights and validate outcomes and priorities
- Coordinate with Project Managers on communication needs, decision owners, and approval timelines
- Provide Developers, UX Designers, and QA Engineers with relevant domain context and feedback through agreed channels
- Help clarify acceptance or business readiness without bypassing the team's documented decision and change processes

### Typical Communication
- Discovery sessions, milestone reviews, demos, and documented decisions or feedback

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Adapt role assignments to the project; where one person holds multiple roles, make the responsibilities and decision ownership explicit.
