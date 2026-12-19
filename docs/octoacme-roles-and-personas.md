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

## Project Sponsors / Executive Stakeholders

### Role Summary
Project Sponsors provide strategic direction, funding, decision authority, and support for major escalations. They are accountable for the project outcome and ensure that delivery remains aligned with organizational priorities.

### Responsibilities
- Approve the project charter, major scope changes, funding, and other significant decisions
- Define executive success criteria and resolve organizational dependencies
- Support the Project Manager by removing high-level impediments
- Review progress, major risks, benefits, and exceptions
- Champion the project and communicate decisions to senior stakeholders

### Goals
- Deliver measurable business value within an approved investment
- Maintain alignment between project outcomes and organizational strategy
- Resolve escalated decisions promptly and transparently

### Typical Communication
- Project kickoff and sponsor reviews
- Milestone reports and decision requests
- Executive briefings and escalation meetings

### Interactions with Existing Roles
- With the **Project Manager**: The Sponsor approves scope and major trade-offs, while the Project Manager provides integrated plans, risks, decisions, and status.
- With the **Product Manager**: The Sponsor validates strategic value and major prioritization decisions, while the Product Manager provides customer evidence and outcome recommendations.
- With **Developers**: The Sponsor sets strategic expectations and resolves escalated constraints; Developers report delivery progress and technical implications through project leadership.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators improve team flow and effectiveness by facilitating ceremonies, coaching continuous improvement, and removing team-level impediments.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Identify and remove blockers or escalate dependencies the team cannot resolve
- Coach teams on delivery practices, collaboration, and sustainable pace
- Visualize and improve work flow and team-level metrics
- Protect the team from unclear or competing priorities

### Goals
- Improve predictability and team effectiveness
- Reduce avoidable interruptions and process waste
- Build a healthy, continuously improving delivery culture

### Typical Communication
- Daily team ceremonies and planning sessions
- Impediment logs and flow reviews
- Retrospective actions and improvement tracking

### Interactions with Existing Roles
- With the **Project Manager**: The facilitator manages team-level risks and dependencies while the Project Manager coordinates cross-team plans, budgets, and broader escalations.
- With the **Product Manager**: Both work to ensure backlog readiness and stakeholder priorities are clear without weakening the Product Manager's product decisions.
- With **Developers**: The facilitator helps the team improve flow and resolve process impediments, while Developers own implementation and technical estimates.

This role may be part-time or shared when a dedicated facilitator is not needed. The Project Manager or team lead may facilitate process work, but they should avoid conflating delivery facilitation with sponsor or product decisions.

---

## UX Researchers and UX Designers

### Role Summary
UX Researchers and UX Designers represent user needs throughout discovery and delivery. They turn evidence into intuitive, accessible interactions and validate whether solutions meet user needs.

### Responsibilities
- Plan and conduct user research, interviews, usability tests, and journey mapping
- Translate findings into personas, flows, prototypes, and design specifications
- Define accessibility and interaction requirements
- Validate designs and implementations against user outcomes
- Maintain design patterns and usability guidance

### Goals
- Improve usability, accessibility, and user satisfaction
- Reduce design rework through early validation
- Ensure decisions are grounded in user evidence

### Typical Communication
- Discovery workshops and design critiques
- Research findings and usability reports
- Prototypes, design specifications, and interaction reviews

### Interactions with Existing Roles
- With the **Product Manager**: UX provides evidence and design options to inform problem definition and prioritization; the Product Manager owns the product outcome and backlog decision.
- With **Developers**: UX supplies accessible, implementable designs and reviews implementations, while Developers provide technical feasibility and implementation feedback.
- With the **Project Manager**: UX communicates research and design dependencies, timelines, and decisions in project plans and risk reviews.
- With QA: UX shares usability and accessibility acceptance criteria, and QA validates those criteria during testing.

---

## QA / Test Leads

### Role Summary
QA and Test Leads own the test strategy and quality assurance activities that determine whether increments meet agreed functional, non-functional, and release requirements.

### Responsibilities
- Define test approaches, environments, coverage, and quality gates
- Create and maintain test plans and automation strategies
- Coordinate exploratory, integration, performance, accessibility, and regression testing
- Facilitate defect triage and track remediation
- Confirm release readiness with evidence and risk assessments

### Goals
- Prevent defects from reaching production
- Provide fast, reliable feedback on quality
- Make quality risks visible and actionable

### Typical Communication
- Test planning and defect triage
- Quality dashboards and release-readiness reports
- Automated test results and traceability reviews

### Interactions with Existing Roles
- With **Developers**: QA collaborates on testability and regression coverage and triages defects; Developers implement fixes and unit-level quality practices.
- With the **Product Manager**: QA verifies that acceptance criteria are testable and reports whether expected outcomes are supported, while the Product Manager resolves priority and scope trade-offs.
- With the **Project Manager**: QA communicates quality risks and release readiness; the Project Manager incorporates those findings into plans and escalations.
- With UX: QA validates usability and accessibility requirements from approved designs.

---

## Release / Deployment Managers

### Role Summary
Release and Deployment Managers coordinate safe, repeatable delivery of approved changes into target environments and manage operational handoffs.

### Responsibilities
- Plan release windows, dependencies, approvals, and communications
- Confirm environment, configuration, monitoring, and rollback readiness
- Coordinate deployments and post-release verification
- Maintain deployment records and release evidence
- Coordinate support readiness and incident escalation paths

### Goals
- Deploy changes safely and predictably
- Minimize downtime and rollback effort
- Ensure ownership is clear after release

### Typical Communication
- Release planning and go/no-go reviews
- Deployment checklists and change records
- Operational handoffs and post-release reports

### Interactions with Existing Roles
- With **Developers**: The release manager coordinates build and deployment readiness while Developers deliver tested artifacts and deployment support.
- With QA: Both agree on the evidence and quality gates required before deployment.
- With the **Project Manager**: The release manager provides timing and operational risks for integrated plans and stakeholder communications.
- With Operations or Support: The release manager confirms monitoring, runbooks, ownership, and support readiness before handoff.

For smaller projects, the Project Manager or a designated Developer may perform release coordination. The role should not be assigned as an informal extra without clear decision and handoff authority.

---

## Data / Analytics Specialists

### Role Summary
Data and Analytics Specialists measure behavior and outcomes, establish instrumentation requirements, and turn project data into evidence for decisions.

### Responsibilities
- Define success metrics and measurement plans
- Specify telemetry and data-quality requirements
- Build dashboards and analyze usage, adoption, or operational outcomes
- Validate experiments and assess delivered benefits
- Share evidence for prioritization, retrospectives, and reporting

### Goals
- Make outcomes observable and measurable
- Improve decisions through reliable evidence
- Identify adoption or quality issues early

### Typical Communication
- Measurement planning and experiment reviews
- Dashboards, analysis summaries, and metric definitions
- Outcome reviews and retrospective reports

### Interactions with Existing Roles
- With the **Product Manager**: Analytics defines and interprets success metrics to inform discovery and roadmap decisions, while the Product Manager chooses product priorities.
- With **Developers**: Analytics specifies telemetry and validation needs, and Developers implement instrumentation and preserve data quality.
- With the **Project Manager**: Analytics provides benefits, adoption, and delivery evidence for status reporting and risk reviews.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads identify applicable controls and threats, guide risk treatment, and verify that project outcomes satisfy organizational obligations.

### Responsibilities
- Define security and compliance requirements
- Conduct or coordinate threat, risk, privacy, and control reviews
- Approve exceptions and track remediation
- Validate security and compliance evidence
- Advise teams on secure design and incident obligations

### Goals
- Reduce security, privacy, and compliance exposure
- Embed controls into normal delivery activities
- Maintain traceable approvals and remediation

### Typical Communication
- Architecture and risk reviews
- Control assessments and audit evidence
- Security findings, exceptions, and remediation plans

### Interactions with Existing Roles
- With **Developers**: Security provides requirements and review findings, while Developers implement secure designs and remediate issues.
- With QA: Security and QA agree on validation and evidence needed for quality gates and release decisions.
- With the **Project Manager**: Security communicates dependencies, findings, approvals, and remediation dates for plans and escalations.
- With the **Product Manager**: Security helps assess risks and trade-offs that affect scope or launch decisions.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Select personas based on project needs; several responsibilities may be shared or assigned to an existing role on smaller teams.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

