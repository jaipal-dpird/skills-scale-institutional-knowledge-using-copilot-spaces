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

## Business Analyst

### Role Summary
The Business Analyst elicits and documents business needs, maps current and future processes, and ensures proposed deliverables address validated problems and outcomes.

### Responsibilities
- Facilitate requirements discovery with business stakeholders and subject-matter experts
- Document requirements, process flows, dependencies, assumptions, and business rules
- Clarify scope and acceptance criteria with the Product Owner and delivery team
- Validate requirements and solutions during reviews, testing, and handoffs
- Trace requirements to approved scope and delivery outcomes

### Decision Boundaries
- Advises and clarifies business requirements; does not independently change priority or committed scope
- Recommends trade-offs to the Sponsor or Product Owner, who remain accountable for business decisions
- Escalates conflicting or unresolved requirements through the Project Manager

### Expected Deliverables
- Requirements and process documentation
- Use cases, business rules, user stories, and acceptance criteria inputs
- Traceability and validation records

### Lifecycle Involvement
- Initiation: helps define the problem, stakeholders, and success context
- Planning and execution: maintains requirements clarity and resolves questions
- Testing and release: validates that deliverables address business needs
- Retrospective: captures requirements and process improvement findings

### Interactions and Handoffs
- Partners with the Project Manager on scope, stakeholders, planning, and change impacts
- Works with the Product Owner to clarify priorities, value, and acceptance criteria
- Hands validated needs and requirements to Developers and the QA Lead
- Consults the Change Manager and Security and Privacy Lead when requirements affect adoption or controls

---

## Change Manager

### Role Summary
The Change Manager prepares people and organizations to adopt project outcomes by planning stakeholder engagement, communications, training, and readiness activities.

### Responsibilities
- Assess affected stakeholder groups and adoption risks
- Plan communications, training, support, and engagement activities
- Coordinate readiness reviews and adoption measures
- Track and escalate resistance, readiness gaps, and unsupported changes

### Decision Boundaries
- Owns change and adoption plans, but does not change delivery scope or solution design
- Recommends go-live and adoption actions to the Sponsor and Project Manager
- Escalates unresolved organizational or resource readiness issues through the Project Manager

### Expected Deliverables
- Stakeholder and impact assessments
- Communications, training, and adoption plans
- Readiness, feedback, and adoption reports

### Lifecycle Involvement
- Initiation and planning: identifies affected groups and change impacts
- Execution: prepares and delivers communications and training
- Release: coordinates readiness and supports cutover
- Retrospective: measures adoption outcomes and lessons learned

### Interactions and Handoffs
- Coordinates milestones and risks with the Project Manager
- Works with business owners and team leads to confirm impact and local readiness
- Provides the Business Analyst with feedback on process and stakeholder implications
- Aligns delivery content and timing with the Product Owner and delivery team

---

## Quality Assurance (QA) Lead

### Role Summary
The QA Lead defines the quality strategy, coordinates verification activities, and communicates defects, coverage, and release readiness.

### Responsibilities
- Define test strategy, quality practices, entry and exit criteria, and traceability
- Coordinate test planning and execution across product and technical areas
- Track defects, quality metrics, test coverage, and unresolved release risks
- Support reviews and readiness decisions without replacing delivery-team testing

### Decision Boundaries
- Owns quality processes and test execution coordination
- Provides evidence-based recommendations; the Sponsor or Product Owner decides whether to accept product risk
- Escalates quality threats and likely release impacts to the Project Manager

### Expected Deliverables
- Quality strategy and test plans
- Test evidence, defect status, and quality metrics
- Release-readiness and residual-risk reports

### Lifecycle Involvement
- Planning: establishes quality criteria and testing estimates
- Execution: coordinates verification and defect triage
- Release: reports readiness and residual risk
- Retrospective: identifies recurring quality issues and improvements

### Interactions and Handoffs
- Works with the delivery team throughout execution on testability, fixes, and retesting
- Receives requirements and acceptance criteria from the Business Analyst and Product Owner
- Reports quality status and release risks to the Project Manager and Product Owner
- Coordinates specialist reviews with the Security and Privacy Lead

---

## Resource Manager

### Role Summary
The Resource Manager coordinates capacity, skills, availability, and assignments across teams so work is staffed consistently with project priorities.

### Responsibilities
- Maintain resource availability, skills, and capacity information
- Coordinate staffing assignments and allocations with functional leads
- Identify conflicts, capacity constraints, and specialist skill gaps
- Support project planning with realistic resource assumptions

### Decision Boundaries
- Determines staffing availability and negotiates allocations within organizational authority
- Does not set project scope, priorities, or technical decisions
- Escalates unresolved constraints and competing priorities through the Project Manager and Sponsor

### Expected Deliverables
- Capacity and skills views
- Staffing plans and assignments
- Constraint, utilization, and forecast reports

### Lifecycle Involvement
- Initiation and planning: validates capacity and skills
- Execution: manages assignments and responds to changing constraints
- Release: confirms required operational and specialist support
- Retrospective: reviews capacity lessons and forecasting accuracy

### Interactions and Handoffs
- Works with the Project Manager to incorporate resource constraints into plans
- Negotiates assignments with functional and team leads
- Confirms available delivery and specialist coverage with Developers and role leads
- Raises priority conflicts to the Project Manager and Sponsor for decisions

---

## Security and Privacy Lead

### Role Summary
The Security and Privacy Lead identifies applicable security and privacy obligations, advises on controls, and supports reviews to reduce technology and information risks.

### Responsibilities
- Identify security and privacy requirements, threats, obligations, and risks
- Advise on controls, secure design, data handling, and evidence requirements
- Participate in risk assessments and required security or privacy reviews
- Coordinate remediation and communicate unresolved risks

### Decision Boundaries
- Defines mandatory control and review requirements within their specialist authority
- Recommends risk acceptance or remediation; formal risk acceptance remains with authorized business leadership or the Sponsor
- Can stop or escalate work when required controls are not met, subject to organizational policy

### Expected Deliverables
- Security and privacy requirements and risk assessments
- Control guidance and review findings
- Remediation actions and residual-risk reports

### Lifecycle Involvement
- Initiation and planning: identifies obligations and required reviews
- Execution: advises on design and implementation, validates controls
- Release: supports readiness reviews and confirms residual risks
- Retrospective: records control failures and improvements

### Interactions and Handoffs
- Partners with the Business Analyst to capture formal requirements and process impacts
- Advises Developers and team leads on implementing controls
- Coordinates with the QA Lead on security and privacy verification
- Reports risks and decision points to the Project Manager and Sponsor; aligns accepted risk with the Product Owner

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Use the decision boundaries and handoffs to clarify who owns a decision and who contributes to it, while avoiding duplicate ownership.

