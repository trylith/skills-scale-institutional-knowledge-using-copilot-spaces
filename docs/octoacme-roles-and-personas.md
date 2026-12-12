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

## QA Leads / Test Leads

### Role Summary
QA Leads / Test Leads own the test strategy and quality gates. They ensure that acceptance criteria are testable and that risk-based coverage is complete before release.

### Responsibilities
- Define test strategy, coverage, quality gates, and acceptance readiness
- Coordinate test planning, automation, manual QA, and defect triage
- Confirm that acceptance criteria are observable and measurable
- Identify quality risks and recommend mitigations
- Support release readiness reviews and post-release verification

### Goals
- Prevent defects from reaching production
- Provide clear, evidence-based quality decisions
- Improve testability and defect feedback loops

### Typical Communication
- Test plans and quality status updates
- Acceptance-criteria reviews with Product Managers
- Testability and defect discussions with Developers
- Release-readiness evidence with Release Managers and Project Managers

### Interactions with Existing Roles
- Product Managers define desired outcomes and acceptance criteria; QA Leads validate that the criteria are testable and report readiness risks.
- Developers implement features and tests; QA Leads partner on testability, automation, triage, and defect resolution.
- Project Managers include quality risks and gates in plans and escalation updates.

---

## Release Managers / Release Coordinators

### Role Summary
Release Managers / Release Coordinators coordinate deployment readiness, release execution, communications, and rollback decisions.

### Responsibilities
- Maintain the release plan, schedule, and deployment checklist
- Confirm that approvals, test evidence, security checks, release notes, and rollback plans are complete
- Coordinate deployment and post-deployment verification
- Communicate release status to stakeholders and operational teams
- Lead rollback or mitigation coordination when a release fails

### Goals
- Deliver releases predictably with minimal disruption
- Make go/no-go decisions based on documented evidence
- Ensure support and operations teams are prepared

### Typical Communication
- Release plans and go/no-go reviews
- Milestone coordination with Project Managers
- Deployment evidence and verification results with QA and Developers
- Release announcements and handoffs with Support / Operations and stakeholders

### Interactions with Existing Roles
- Project Managers align release windows and milestones with project plans and risk registers.
- Developers provide deployment artifacts and production verification support.
- QA Leads supply test evidence and quality gate status.
- Security and operational contacts contribute security approvals and support readiness.

---

## Customer / Support Representatives

### Role Summary
Customer / Support Representatives bring customer feedback and operational issue context into planning and delivery.

### Responsibilities
- Share customer needs, usage patterns, support trends, and reported defects
- Provide impact and urgency context for known issues
- Prepare customer-facing release communications and support materials
- Verify that fixes address the customer's problem
- Feed post-release outcomes back into the backlog

### Goals
- Improve customer outcomes and satisfaction
- Surface customer and support risks early
- Keep customer-facing communication accurate and timely

### Typical Communication
- Customer feedback summaries and issue trends
- Prioritization input with Product Managers
- Defect reproduction and validation with QA Leads and Developers
- Stakeholder updates and release announcements with Project Managers

### Interactions with Existing Roles
- Product Managers use customer context to refine problems, priorities, and success measures.
- QA Leads and Developers use support reports to reproduce and triage defects.
- Project Managers include high-impact customer risks and communications in status and release plans.

---

## Business Stakeholders / Sponsors

### Role Summary
Business Stakeholders / Sponsors provide business context, approvals, organizational support, and clear decision authority.

### Responsibilities
- Define business objectives and constraints
- Approve major scope, funding, timing, and trade-off decisions
- Remove organizational blockers and resolve cross-functional barriers
- Accept or escalate business-impacting risks
- Review outcomes against business goals

### Goals
- Ensure the project delivers meaningful business value
- Align priorities and funding with organizational strategy
- Resolve high-impact decisions promptly

### Typical Communication
- Steering updates and decision forums
- Sponsor briefings and milestone reviews
- Escalation decisions with Project Managers
- Value, priority, and trade-off discussions with Product Managers

### Interactions with Existing Roles
- Product Managers translate sponsor priorities into outcomes and backlog decisions.
- Project Managers surface scope, cost, schedule, and dependency risks and prepare decisions for sponsor review.
- Developers and Technical Leads provide feasibility and delivery trade-off information.

---

## Technical Leads / Architects

### Role Summary
Technical Leads / Architects establish technical direction and address integration, architecture, and cross-team dependencies.

### Responsibilities
- Define architecture and technical standards
- Identify integration points, scalability concerns, and cross-team dependencies
- Review significant design decisions and implementation approaches
- Assess technical feasibility and delivery trade-offs
- Drive technical risk mitigation and incident follow-up

### Goals
- Create maintainable, scalable, and reliable solutions
- Improve consistency across technical decisions
- Reduce integration surprises and architectural risk

### Typical Communication
- Technical design reviews and architecture decision records
- Feasibility and trade-off reviews with Product Managers
- Implementation guidance and code reviews with Developers
- Technical risk and sequencing updates with Project Managers

### Interactions with Existing Roles
- Developers implement the agreed approach and raise implementation constraints or defects.
- Product Managers provide desired outcomes and negotiate scope or timing against technical trade-offs.
- Project Managers track technical dependencies and escalate unresolved delivery risks.
- Security Leads collaborate on threat modeling and security-sensitive design.

---

## Security Leads / Security Representatives

### Role Summary
Security Leads / Security Representatives define security requirements, review risk, and ensure security findings are resolved before release and handled during incidents.

### Responsibilities
- Define applicable security requirements and risk criteria
- Lead threat modeling and security reviews
- Prioritize remediation and track exceptions
- Coordinate security validation and incident escalation
- Advise on release gates for unresolved risks

### Goals
- Reduce exploitable risk and security debt
- Make security decisions consistent and auditable
- Improve secure design and incident readiness

### Typical Communication
- Threat models and security risk reviews
- Secure design guidance with Technical Leads and Developers
- Security test results with QA Leads
- Risk, exception, and escalation updates with Project Managers and Sponsors

### Interactions with Existing Roles
- Technical Leads and Developers incorporate security requirements and remediation into designs and implementation.
- QA Leads include security validation and evidence in test planning and release checks.
- Project Managers track security risks and deadlines in the project risk register.
- Release Managers incorporate required security approvals and stop conditions into go/no-go decisions.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads define how success is measured, ensure telemetry quality, and analyze outcomes after delivery.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate data completeness, accuracy, and reporting methods
- Analyze experiments and post-release outcomes
- Identify measurement limitations and reporting risks
- Recommend metric or product adjustments based on evidence

### Goals
- Provide reliable evidence of customer and business outcomes
- Improve instrumentation and decision quality
- Close the loop between delivery and measurable impact

### Typical Communication
- Measurement plans and dashboards
- Metric and instrumentation reviews with Product Managers
- Event definitions and telemetry implementation with Developers
- Data validation and reporting checks with QA Leads

### Interactions with Existing Roles
- Product Managers define outcomes and select success metrics; Data / Analytics Leads translate them into measurable indicators.
- Developers implement telemetry and reporting changes; Data / Analytics Leads verify semantics and quality.
- QA Leads validate critical instrumentation and measurement behavior.
- Project Managers and Product Managers use analysis and retrospectives to adjust plans and priorities.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

