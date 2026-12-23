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

## Release Managers

### Role Summary
Release Managers coordinate release planning and execution so changes move safely from preparation through production. They focus on deployment readiness, rollback planning, and operational communication.

### Responsibilities
- Coordinate release windows, approvals, and deployment activities
- Maintain rollback and mitigation plans
- Confirm that CI, security checks, acceptance criteria, and smoke tests are complete
- Prepare release notes and stakeholder communications
- Coordinate post-deployment verification and incident escalation

### Goals
- Reduce release risk and unplanned downtime
- Provide consistent and observable release handoffs
- Keep teams and stakeholders informed about release status

### Typical Communication
- Release planning with Project Managers, Developers, QA, and Security
- Readiness reviews with Support and Operations
- Release announcements and post-deployment verification updates

The Release Manager owns deployment coordination and release readiness. Project Managers own the delivery schedule and cross-team dependencies, while Developers own the implementation and QA owns validation. These roles collaborate, but ownership remains explicit.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators protect team flow, facilitate delivery ceremonies, and remove impediments. This role is a responsibility that may be assigned to a Project Manager or another delivery team member.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Surface blockers and facilitate timely resolution
- Improve team practices and working agreements
- Coach teams on backlog readiness and incremental delivery
- Escalate dependencies that cannot be resolved within the team

### Goals
- Improve predictability and team flow
- Reduce recurring process and coordination blockers
- Create psychological safety for feedback and improvement

### Typical Communication
- Daily facilitation and retrospective sessions
- Dependency and impediment discussions with Project Managers
- Backlog readiness discussions with Product Managers
- Flow and process feedback with Developers and QA

The facilitator owns team process health, while the Project Manager owns delivery schedules, risks, and escalations; the Product Manager owns backlog priority. When no dedicated facilitator exists, the Project Manager or another agreed team member may assign these responsibilities explicitly.

---

## Business Analysts

### Role Summary
Business Analysts translate business needs into clear requirements and testable outcomes. They connect stakeholder intent with delivery specifications.

### Responsibilities
- Gather and validate business and process requirements
- Clarify acceptance criteria and process workflows
- Trace requirements to backlog items and outcomes
- Identify gaps, assumptions, and conflicting stakeholder needs
- Support requirements review and solution validation

### Goals
- Improve requirement clarity and traceability
- Reduce rework caused by ambiguous or incomplete needs
- Align delivered solutions with stakeholder processes

### Typical Communication
- Stakeholder interviews and requirements workshops
- Problem and acceptance-criteria sessions with Product Managers
- Implementation clarification with Developers
- Test scenario review with QA

The Business Analyst owns requirements clarity and analysis, while the Product Manager owns outcome and priority decisions. Developers and QA validate feasibility and test coverage, and Stakeholders confirm whether the solution meets their needs.

---

## UX Researchers and Designers

### Role Summary
UX Researchers and Designers ensure that customer needs, usability, and interaction quality inform project decisions. One person or both disciplines may be assigned to a project.

### Responsibilities
- Conduct customer and usability research
- Define personas, journeys, information architecture, and interaction designs
- Create and validate prototypes
- Translate insights into accessible, usable requirements
- Review implemented experiences for design and usability quality

### Goals
- Improve product usability and customer value
- Identify usability risks before release
- Ensure accessibility and consistent experience

### Typical Communication
- Research findings and concept validation with Product Managers and Stakeholders
- Design collaboration and feasibility reviews with Developers
- Usability acceptance criteria and test support with QA
- Product and release reviews with Project Managers

The UX role owns customer research and experience design. The Product Manager retains responsibility for prioritizing customer outcomes, while Developers own implementation fidelity and QA owns usability validation within agreed acceptance criteria.

---

## Security Leads

### Role Summary
Security Leads define and coordinate security requirements and risk reduction throughout delivery. They may be a dedicated security engineer or a team member assigned security responsibilities.

### Responsibilities
- Define security requirements and threat-modeling needs
- Review architecture, dependencies, and implementation risks
- Coordinate vulnerability remediation and security exceptions
- Define security validation and release gates
- Support incident triage and post-incident improvements

### Goals
- Prevent and reduce security risk
- Maintain compliance and secure delivery practices
- Improve teams' ability to address security issues early

### Typical Communication
- Threat modeling and architecture reviews with Developers
- Security testing plans with QA
- Risk escalation and release-readiness reviews with Project Managers and Release Managers
- Security guidance and incident updates with Stakeholders

The Security Lead owns security requirements and risk assessment. Developers own secure implementation and remediation, QA validates agreed controls, and Project or Release Managers own operational scheduling and escalations.

---

## Support, Operations, and Customer Success

### Role Summary
Support, Operations, and Customer Success represent operational readiness and the customer's production experience. The disciplines may be separate roles or responsibilities shared by the project team.

### Responsibilities
- Communicate customer and operational feedback
- Validate support documentation and escalation procedures
- Triage issues and route incidents or defects
- Prepare teams and customers for transitions and releases
- Identify recurring problems and improvement opportunities

### Goals
- Improve customer readiness and response
- Reduce unsupported changes and avoidable incidents
- Create a fast feedback loop from production to product and engineering

### Typical Communication
- Readiness reviews with Release Managers and QA
- Customer feedback and prioritization discussions with Product Managers
- Incident and defect coordination with Developers
- Release impact, timelines, and known issues with Stakeholders

Support and Operations own operational readiness and customer issue handling. Customer Success represents customer adoption and feedback, while the Product Manager owns prioritization and the Developer team owns defect remediation.

---

## Data and Analytics Owners

### Role Summary
Data and Analytics Owners define measurement strategies and ensure project success metrics are measurable and trustworthy. This role may be dedicated or assigned to a Product Manager, analyst, or engineer.

### Responsibilities
- Define metrics, events, and success baselines
- Review instrumentation and data quality requirements
- Analyze outcomes and experiment results
- Explain findings and limitations to stakeholders
- Recommend metric or measurement adjustments

### Goals
- Improve the accuracy of project outcome measurement
- Enable evidence-based prioritization and iteration
- Detect unexpected impact and data-quality issues

### Typical Communication
- Metric definitions and success baselines with Product Managers
- Telemetry implementation and validation with Developers
- Data-quality test planning with QA
- Outcome reviews and stakeholder reports with Project Managers

The Data or Analytics Owner owns measurement validity and analysis. The Product Manager owns the success metrics and prioritization decision, Developers implement telemetry, and QA validates relevant data-quality scenarios.

---

## Role Assignment and Interaction

The personas above may be dedicated roles or responsibilities assigned to existing roles. The team should document one accountable owner for each activity, with consulting and informed roles clearly identified.

| Area | Primary owner | Key collaborators |
|---|---|---|
| Outcome and prioritization | Product Manager | Business Analyst, UX, Data/Analytics, Stakeholders |
| Delivery schedule and risk | Project Manager | Delivery Facilitator, Developers, Release Manager |
| Implementation | Developers | UX, Business Analyst, Security Lead, QA |
| Quality and acceptance | QA / Testing | Developers, Business Analyst, UX, Security Lead |
| Release and deployment | Release Manager | Project Manager, Developers, QA, Security, Support/Operations |
| Operational readiness and customer feedback | Support/Operations/Customer Success | Release Manager, QA, Product Manager, Developers |
| Measurement and learning | Data/Analytics Owner | Product Manager, Developers, QA, Project Manager |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

