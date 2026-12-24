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
Release Managers coordinate release readiness, deployment activities, and rollback planning. They provide a clear handoff from delivery teams to production operations and stakeholder communications.

### Responsibilities
- Confirm that release scope, acceptance criteria, and deployment prerequisites are complete
- Coordinate deployment windows and release sequencing
- Ensure rollback and mitigation plans are documented and actionable
- Track release evidence, verification steps, and unresolved launch risks
- Coordinate release announcements with stakeholders and support teams

### Goals
- Reduce deployment risk and operational surprises
- Improve release predictability and traceability
- Ensure consistent verification and rollback readiness

### Interactions with Existing Roles
- With **Developers**: Reviews change readiness, dependencies, and technical rollback steps.
- With **Product Managers**: Confirms release scope and customer impact.
- With **Project Managers**: Aligns schedules, communications, and launch risks.
- With **QA/Testing**: Uses test and smoke-test evidence as release gates.
- With **Stakeholders**: Communicates release timing, changes, and known issues.

### Typical Communication
- Release readiness reviews
- Deployment and rollback checklists
- Release notes and stakeholder announcements

---

## Security Leads

### Role Summary
Security Leads define security expectations, oversee security reviews, and help teams address vulnerabilities and incident readiness.

### Responsibilities
- Define security requirements and threat-modeling expectations
- Coordinate security reviews and vulnerability remediation
- Support incident response and security escalation
- Advise teams on secure design and operational safeguards
- Track security risks and required mitigations

### Goals
- Reduce security exposure across the project lifecycle
- Make security risks visible and accountable
- Ensure teams are prepared to respond to security incidents

### Interactions with Existing Roles
- With **Developers**: Reviews secure implementation and remediation plans.
- With **Product Managers**: Advises on security trade-offs that affect product scope or timing.
- With **Project Managers**: Reports risks, owners, and escalation paths.
- With **QA/Testing**: Coordinates security test coverage and validation evidence.
- With **Stakeholders**: Provides required updates for high-impact security decisions.

### Typical Communication
- Security design reviews
- Vulnerability and risk updates
- Security incident and escalation coordination

---

## Business Analysts / Requirements Leads

### Role Summary
Business Analysts and Requirements Leads clarify business needs, capture detailed requirements, and resolve ambiguity between stakeholder expectations and delivery work.

### Responsibilities
- Gather and document business needs and constraints
- Analyze stakeholder workflows and process changes
- Translate approved outcomes into detailed, testable requirements
- Maintain requirement traceability and clarify changes
- Support impact analysis for scope decisions

### Goals
- Reduce interpretation gaps and rework
- Ensure requirements reflect the intended business outcome
- Improve traceability from need through acceptance criteria

### Interactions with Existing Roles
- With **Product Managers**: Refines problem statements and contributes to prioritization and feature specifications.
- With **Developers**: Clarifies implementation expectations and resolves requirement questions.
- With **Project Managers**: Reports scope changes, dependencies, and unresolved decisions.
- With **QA/Testing**: Helps define testable scenarios and acceptance evidence.
- With **Stakeholders**: Facilitates discovery, validation, and decision-making.

### Typical Communication
- Requirements and process documentation
- Stakeholder discovery sessions
- Requirement clarification and change reviews

---

## UX / Design Leads

### Role Summary
UX and Design Leads guide user experience research, interaction design, accessibility, and visual consistency.

### Responsibilities
- Lead research and usability validation with users
- Define interaction flows, prototypes, and design specifications
- Ensure accessibility and inclusive design considerations
- Resolve design trade-offs with delivery constraints
- Validate implemented experiences against approved designs

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce design rework through early validation
- Ensure consistent experiences across features

### Interactions with Existing Roles
- With **Product Managers**: Converts customer needs and product outcomes into design direction.
- With **Developers**: Reviews feasibility and implementation details.
- With **QA/Testing**: Defines usability and acceptance checks.
- With **Project Managers**: Identifies design dependencies and approval needs.
- With **Stakeholders**: Presents concepts and gathers feedback.

### Typical Communication
- Design reviews and prototypes
- Research findings and usability reports
- Interaction specifications and accessibility notes

---

## Support Leads

### Role Summary
Support Leads represent customer and operational readiness. They communicate known issues, prepare support teams, and provide production feedback to delivery teams.

### Responsibilities
- Assess support, documentation, training, and operational readiness
- Prepare support procedures and known-issue guidance
- Route customer-impacting defects and feedback to the appropriate owners
- Monitor recurring issues and recommend corrective action
- Support post-release communication and incident follow-up

### Goals
- Improve customer confidence and support effectiveness
- Reduce response time for production issues
- Feed real operational experience into product improvements

### Interactions with Existing Roles
- With **Product Managers**: Shares customer impact and prioritization evidence.
- With **Developers**: Provides reproduction details and confirms resolution status.
- With **Release Managers**: Confirms launch readiness and support coverage.
- With **Project Managers**: Raises support risks and cross-team dependencies.
- With **QA/Testing**: Reviews support scenarios and known limitations.

### Typical Communication
- Support readiness reviews
- Known-issue and incident updates
- Customer feedback summaries

---

## Data / Observability Owners

### Role Summary
Data and Observability Owners ensure that project outcomes, system health, and user behavior can be measured through reliable instrumentation and dashboards.

### Responsibilities
- Define success metrics and instrumentation requirements
- Identify required logs, traces, dashboards, alerts, and data quality checks
- Review telemetry coverage and reporting accuracy
- Support incident diagnosis and post-release measurement
- Coordinate action when metrics expose quality or adoption issues

### Goals
- Improve visibility into delivery and product outcomes
- Enable earlier detection of regressions and operational issues
- Ensure decisions are based on reliable evidence

### Interactions with Existing Roles
- With **Product Managers**: Defines and validates outcome and usage metrics.
- With **Developers**: Reviews implementation of telemetry and observability.
- With **QA/Testing**: Coordinates data-quality checks and monitoring validation.
- With **Project Managers**: Provides status signals, risks, and reporting needs.
- With **Release Managers**: Supports post-deployment verification and alert readiness.

### Typical Communication
- Metrics and instrumentation plans
- Dashboards and alert reviews
- Post-release measurement reports

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

