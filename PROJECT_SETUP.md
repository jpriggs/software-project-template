# Project Setup and Initialization

## 1. Purpose

This document defines the process for establishing a new software project using this template.

The objective is to make deliberate, evidence-based engineering decisions before committing to a technology stack, architecture, dependencies, or implementation.

The process should be proportional to the project's size and complexity. Small projects should not require unnecessary ceremony, while consequential decisions must receive appropriate attention.

The initialization process is technology-independent. Technology-specific practices are selected according to project requirements.

## 2. Project Discovery

Before implementation, establish a clear understanding of the project.

Document the following:

### Project Overview
- Project name and purpose.
- Problem being solved.
- Intended users and stakeholders.
- Primary use cases.
- Expected project lifetime and future direction.

### Requirements

Identify and distinguish:

- Functional requirements: What must the software do?
- Non-functional requirements: How well must it perform?
- Constraints: What limitations must be respected?
- Assumptions: What is currently believed but not yet verified?
- Out-of-scope items: What is explicitly not being addressed?

Prioritize requirements and identify measurable acceptance criteria where practical.

### Operational Considerations

Evaluate relevant requirements for:

- Performance and scalability.
- Reliability and availability.
- Security and privacy.
- Data storage, retention, and recovery.
- Deployment and distribution.
- Monitoring, logging, and diagnostics.
- Maintainability and operational costs.
- Accessibility and compatibility.

Not every project requires every consideration. Document applicability and rationale.

## 3. Distribution and Commercial Objectives

Establish the intended distribution model early.

Consider whether the project will be:

- Personal or experimental software.
- Public open-source software.
- Internal or organizational software.
- Commercial proprietary software.
- Commercial open-source software.
- A service or hosted application.
- A combination of these models.

Determine whether future commercial distribution or monetization is a possibility, even if it is not an immediate objective.

Document relevant requirements for:

- Ownership and licensing of project code.
- Dependency license compatibility.
- Source-disclosure obligations.
- Attribution and redistribution requirements.
- Third-party assets, fonts, media, and other licensed materials.
- Trademark and intellectual property considerations.

Do not select a project license or adopt dependencies until their implications have been evaluated against the intended distribution model.

Obtain human approval for the project's licensing approach.

## 4. Technology Evaluation

Select technologies based on demonstrated project requirements.

Evaluate relevant candidates against:

- Functional suitability.
- Performance and resource requirements.
- Security and maturity.
- Maintenance activity and community support.
- Ecosystem quality.
- Dependency footprint.
- Developer productivity.
- Portability and interoperability.
- Long-term maintenance and migration costs.
- Licensing and commercial suitability.

Consider native language and platform capabilities before introducing external dependencies.

Avoid selecting technologies solely because they are popular, familiar, or recommended by an AI agent.

Present meaningful alternatives and trade-offs before making consequential technology selections.

Obtain human approval for the proposed technology stack.

## 5. Architecture and Design

Define an architecture appropriate to the project's scale.

Consider:

- Application boundaries and responsibilities.
- Module and component organization.
- Data models and persistence.
- External interfaces and integrations.
- Authentication and authorization.
- Error handling and resilience.
- Concurrency and performance.
- Deployment and operational boundaries.

Prefer the simplest architecture that satisfies current requirements while allowing reasonable evolution.

Document significant architectural decisions and their rationale using Architecture Decision Records (ADRs), stored in `docs/decisions/`.

Obtain human approval for consequential architectural decisions.

## 6. Dependencies and Supply Chain

- Use the project's designated package manager and dependency tooling to generate and maintain lockfiles where supported and appropriate.
- Commit lockfiles when required for reproducible builds, deployment consistency, or supply-chain integrity.
- Avoid manually editing lockfiles; use the appropriate package manager or documented tooling.
- Establish a consistent dependency update and verification process.

Before introducing dependencies:

1. Determine whether the capability is already available through existing project or platform functionality.
2. Identify suitable alternatives.
3. Evaluate project health, maintenance, reputation, and security history.
4. Review direct and transitive dependencies.
5. Assess licenses and commercial distribution implications.
6. Evaluate installation, update, and maintenance costs.

Establish dependency management and update policies.

Maintain accurate dependency inventories and license information. Consider generating an SBOM when appropriate.

Require human approval before introducing dependencies or accepting material changes to their licensing or security posture.

## 7. Security Planning

Identify security requirements and relevant threats before implementation.

Consider:

- Assets requiring protection.
- Trust boundaries.
- Attack surfaces.
- Authentication and authorization.
- Input validation and data handling.
- Secret and credential management.
- Encryption requirements.
- Dependency and supply-chain risks.
- Security testing and vulnerability management.

Establish appropriate security controls based on project risk.

Avoid introducing unnecessary services, privileges, and network exposure.

## 8. Development Environment and Tooling

Define a reproducible development environment.

Select appropriate:

- Programming language and toolchain versions.
- Build and dependency management tools.
- Formatting and linting tools.
- Static analysis and security tools.
- Testing frameworks.
- Debugging and development tools.
- CI/CD automation.

Document environment setup and onboarding instructions.

AI coding assistants should use the project's established tools and conventions rather than introducing additional tooling without justification.

Keep developer-specific credentials and provider configuration outside version control.

## 9. Testing and Quality Strategy

Define the project's verification strategy before substantial implementation.

Identify appropriate levels of testing:

- Unit testing.
- Integration testing.
- System and end-to-end testing.
- Performance testing.
- Security testing.
- Compatibility testing.

Establish quality gates proportionate to project risk.

Automate repeatable checks wherever practical.

Refer to `TESTING.md` for shared testing principles.

## 10. Project Initialization

Once discovery and planning are complete:

1. Summarize requirements and constraints.
2. Present the proposed technology stack and alternatives.
3. Present the architecture and significant design decisions.
4. Document dependency and licensing evaluations.
5. Establish security and testing strategies.
6. Identify costs, risks, and ongoing maintenance obligations.
7. Obtain human approval for consequential decisions.
8. Initialize the project structure and development tooling.
9. Add project-specific instructions and documentation.
10. Verify the initialized environment and baseline quality checks.

Do not begin substantial implementation while fundamental requirements or consequential decisions remain unresolved.

## 11. Project Documentation

Each project should maintain documentation appropriate to its complexity.

At minimum, consider:

- Project overview and getting started instructions.
- Requirements and constraints.
- Architecture documentation and significant decision records.
- Development environment setup.
- Testing and quality procedures.
- Dependency and license information.
- Security and vulnerability reporting.
- Deployment and operational procedures, where applicable.

Avoid creating documentation that merely duplicates information already maintained elsewhere.

## 12. Completion Criteria

Project initialization is complete when:

- Requirements and acceptance criteria are understood.
- The intended distribution and licensing model are established.
- Technology and architecture decisions have been approved.
- Dependencies have been evaluated and approved.
- Security and testing approaches are established.
- The development environment is reproducible.
- Initial documentation and agent instructions are in place.
- Baseline verification succeeds or outstanding issues are documented.

Project initialization establishes the foundation for implementation. It does not imply that every future design decision has already been resolved.
