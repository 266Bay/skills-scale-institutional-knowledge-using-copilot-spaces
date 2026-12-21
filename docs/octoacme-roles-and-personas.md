# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Assign roles according to the needs of each project; one person may fill multiple roles, but ownership and decision-making should remain explicit.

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
- Weekly alignment with the Project Manager and engineering leads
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

## QA / Test Leads

### Role Summary
QA / Test Leads define how a product or change will be validated and coordinate quality assurance across the delivery lifecycle. They advise on release quality based on agreed criteria; the project team retains its documented release decision authority.

### Responsibilities
- Define test strategy, coverage, and acceptance-validation approach
- Coordinate manual, automated, integration, and end-to-end testing as appropriate
- Track defects, communicate quality risks, and confirm test evidence against acceptance criteria
- Prepare or coordinate smoke and regression tests for releases

### Goals
- Find important defects early and provide clear evidence of product quality
- Ensure testing is proportionate to project risk and user impact
- Make quality status and unresolved risks visible before release

### Typical Communication
- Test plans, defect reports, and QA status in the project board
- Test-readiness and release-readiness discussions with delivery roles
- Acceptance-criteria reviews with Product Managers and Developers

### Interactions with Existing Roles
- Partners with Product Managers to make acceptance criteria testable and clarify expected behavior
- Works with Developers on testability, test automation, defect triage, and fixes
- Coordinates test timing and communicates quality risks to Project Managers
- Shares test evidence and known limitations with Release / Deployment Managers and Support / Customer Success

---

## Release / Deployment Managers

### Role Summary
Release / Deployment Managers coordinate the preparation and execution of releases, ensuring that required approvals, operational checks, and communications are planned.

### Responsibilities
- Maintain the release schedule, readiness checklist, and deployment coordination plan
- Confirm that release notes, smoke tests, rollback or mitigation plans, and approvals are prepared
- Coordinate deployment communications and record release outcomes
- Escalate readiness gaps to the accountable project and technical leads

### Goals
- Make releases predictable, traceable, and appropriately risk-managed
- Ensure stakeholders understand deployment timing, impact, and outcomes
- Reduce avoidable deployment disruption through preparation and clear handoffs

### Typical Communication
- Release plans, readiness reviews, and deployment status updates
- Coordination with engineering and QA during deployment windows
- Release announcements and post-deployment verification updates

### Interactions with Existing Roles
- Aligns the release date and scope with Project Managers and Product Managers
- Confirms technical readiness, deployment steps, and rollback plans with Developers and DevOps / SRE
- Uses QA / Test Lead results and smoke-test plans as release inputs
- Coordinates customer-facing notices and support handoffs with Support / Customer Success

---

## DevOps / Site Reliability Engineers (SRE)

### Role Summary
DevOps / SRE practitioners enable reliable operation of services through infrastructure automation, observability, and operational readiness practices.

### Responsibilities
- Build and maintain deployment automation and infrastructure practices
- Define and monitor service health indicators, alerts, and operational dashboards
- Advise on reliability, capacity, resilience, and recovery requirements
- Participate in incident response, mitigation, and blameless follow-up for systems they support

### Goals
- Keep services reliable, observable, secure, and recoverable
- Reduce operational toil and deployment risk through automation
- Make operational ownership and service health visible to delivery teams

### Typical Communication
- Operational readiness reviews, dashboards, and incident channels
- Infrastructure and deployment documentation
- Reliability risks and follow-up actions in project tracking tools

### Interactions with Existing Roles
- Works with Developers on service architecture, deployment automation, observability, and operational ownership
- Coordinates resilience checks and production smoke tests with QA / Test Leads
- Advises Project Managers and Release / Deployment Managers on operational risks, dependencies, and readiness
- Works with Security Leads on secure operations and with Support / Customer Success during service incidents

---

## UX / Product Designers

### Role Summary
UX / Product Designers research user needs and shape accessible, usable product experiences through design exploration and validation.

### Responsibilities
- Conduct or synthesize user research and map user needs and journeys
- Create interaction designs, prototypes, and design specifications
- Validate usability and accessibility with users or appropriate evaluation methods
- Maintain design rationale and communicate changes to the delivery team

### Goals
- Deliver coherent, accessible experiences that address user needs
- Identify usability issues before they become costly implementation changes
- Help teams make informed product trade-offs using user evidence

### Typical Communication
- Research findings, prototypes, design reviews, and design-system artifacts
- Backlog refinement and acceptance-criteria discussions
- Usability feedback shared with product, engineering, and QA

### Interactions with Existing Roles
- Partners with Product Managers to frame user problems, explore options, and validate priorities
- Works with Developers to assess feasibility and ensure designs are implemented as intended
- Collaborates with QA / Test Leads on usability and accessibility acceptance checks
- Shares user research and design decisions with Project Managers to inform scope, sequencing, and risks

---

## Business / Data Analysts

### Role Summary
Business / Data Analysts clarify business processes and requirements, and help teams define and interpret evidence about project and product outcomes.

### Responsibilities
- Elicit, document, and validate business requirements, assumptions, and process impacts
- Translate needs into clear rules, scenarios, and data requirements
- Define measurement plans and analyze relevant baseline and outcome data
- Document findings, data limitations, and decisions for stakeholders

### Goals
- Reduce ambiguity between business needs and delivery requirements
- Enable decisions based on reliable, relevant evidence
- Help teams assess whether changes achieved the intended outcomes

### Typical Communication
- Requirements, process maps, decision logs, and metric definitions
- Backlog refinement and stakeholder workshops
- Outcome analysis and dashboards shared with project and product leads

### Interactions with Existing Roles
- Works with Product Managers to refine problem statements, success metrics, and backlog items
- Collaborates with stakeholders to validate needs and with Developers on data and system requirements
- Coordinates dependencies, assumptions, and analysis timing with Project Managers
- Partners with QA / Test Leads to align validation data and acceptance evidence with defined requirements

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters / Delivery Leads help a team use its agreed delivery practices effectively, facilitate team ceremonies, and surface impediments. This role supports delivery flow and does not replace the Project Manager's overall project coordination or the Product Manager's product decisions.

### Responsibilities
- Facilitate planning, daily coordination, reviews, and retrospectives as agreed by the team
- Help the team identify and remove impediments or escalate those it cannot resolve
- Support backlog readiness and make delivery flow and capacity constraints visible
- Encourage continuous improvement and follow through on team-level action items

### Goals
- Help teams deliver small, valuable increments sustainably
- Reduce delays caused by unresolved impediments or unclear working agreements
- Strengthen team collaboration and continuous learning

### Typical Communication
- Team ceremonies, impediment tracking, and delivery-flow reviews
- Coordination with Project Managers on blockers and cross-team dependencies
- Backlog-readiness discussions with Product Managers

### Interactions with Existing Roles
- Coordinates with Project Managers on milestones, dependencies, risks, and escalations while keeping responsibilities distinct
- Works with Product Managers to ensure priorities and backlog items are understood by the team
- Helps Developers and QA / Test Leads surface blockers and improve collaboration without taking over their technical or quality decisions
- Brings retrospective actions to the relevant owners and tracks progress with the team

---

## Security Leads

### Role Summary
Security Leads provide security expertise throughout planning and delivery, helping teams identify and address risks in proportion to the sensitivity and exposure of the product.

### Responsibilities
- Identify applicable security requirements, risks, and review needs
- Advise on threat modeling, secure design, and security testing
- Coordinate security findings, remediation priorities, and required escalations
- Support security incident response in coordination with the established security runbook

### Goals
- Integrate security into delivery rather than defer it to release time
- Make security risks, mitigations, and residual risk decisions explicit
- Help teams protect users, data, and services while meeting project goals

### Typical Communication
- Security requirements and review findings in project documentation
- Design and threat-model reviews with technical teams
- Risk escalations and remediation status with project and security stakeholders

### Interactions with Existing Roles
- Works with Developers and DevOps / SRE on secure design, implementation, infrastructure, and remediation
- Partners with QA / Test Leads on security-test coverage and validation of fixes
- Advises Product Managers on security implications of scope and Project Managers on risk tracking and escalation
- Coordinates security incidents through the established incident process, including relevant support and stakeholder communication

---

## Support / Customer Success

### Role Summary
Support / Customer Success represents customer-facing operational needs before and after release, helping users adopt product changes and ensuring feedback or issues reach the right owners.

### Responsibilities
- Gather and communicate recurring customer needs, feedback, and support trends
- Prepare support materials and customer guidance for relevant changes
- Triage reported issues and route them to the appropriate product, engineering, or operations owner
- Share known issues, workarounds, and incident updates through agreed channels

### Goals
- Support successful customer adoption and a consistent user experience
- Shorten the path from customer feedback or incident report to accountable action
- Ensure customer-facing teams have accurate, timely release and support information

### Typical Communication
- Customer feedback summaries, support documentation, and escalation channels
- Release briefings and known-issue updates
- Incident communication coordinated with technical and project leads

### Interactions with Existing Roles
- Shares customer evidence with Product Managers to inform priorities and outcome evaluation
- Coordinates known issues and user impact with QA / Test Leads and Developers
- Works with Release / Deployment Managers on support readiness, customer notices, and release timing
- Partners with DevOps / SRE during incidents and with Project Managers on stakeholder updates and escalations

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
