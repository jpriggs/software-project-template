# Testing Standards

## 1. Purpose

This document establishes the testing principles, practices, and quality expectations that apply across the project.

Testing should provide confidence that software behaves as intended, handles failures appropriately, and remains reliable as it evolves.

These standards are technology-independent. Individual projects may extend them with language-specific frameworks, tools, conventions, and procedures, provided they do not contradict the principles established here.

## 2. Testing Principles

- **Requirements and behavior first:** Tests should verify defined requirements and observable behavior rather than merely implementation details.
- **Early and continuous verification:** Test throughout development rather than postponing verification until implementation is complete.
- **Correctness over coverage:** Meaningful tests are more valuable than high coverage percentages without meaningful assertions.
- **Risk-based prioritization:** Focus testing effort on areas with the greatest potential impact, complexity, security exposure, or likelihood of failure.
- **Repeatability:** Tests should produce consistent results under controlled conditions.
- **Maintainability:** Tests should be readable, understandable, and straightforward to update as requirements evolve.
- **Appropriate isolation:** Isolate components where necessary to make tests reliable, while retaining integration tests that verify actual interactions.
- **Failure visibility:** Test failures must be visible, investigated, and understood rather than concealed or worked around.
- **Proportionality:** Testing effort should reflect project size, complexity, risk, and intended use.

### 2.1 Test Coverage and Quality

- Coverage metrics may help identify untested areas, but high coverage does not demonstrate correctness or meaningful test quality.
- Prioritize critical behavior, failure paths, security boundaries, and high-risk components over pursuing a particular coverage percentage.
- Tests should verify meaningful outcomes, including expected results and relevant side effects.
- Significant untested behavior and known testing limitations should be documented.
- Avoid adding tests solely to increase coverage without providing meaningful verification.

## 3. Testing Levels

Use testing levels appropriate to the project's architecture, requirements, and risk profile.

### 3.1 Unit Testing

Verify individual functions, methods, classes, or other isolated units of behavior.

- Focus on one logical behavior at a time.
- Cover normal operation, boundary conditions, invalid inputs, and relevant failure cases.
- Keep tests fast and independent where practical.
- Avoid unnecessary dependencies on external systems.

### 3.2 Integration Testing

Verify that components and external dependencies interact correctly.

Examples include:

- Component-to-component communication.
- Database access and persistence.
- External service integrations.
- Configuration and dependency integration.
- Data serialization and deserialization.

Integration tests should use real dependencies where practical, or controlled substitutes when isolation, cost, availability, or repeatability requires them.

### 3.3 System and End-to-End Testing

Verify complete workflows and externally observable application behavior.

- Test important user and system workflows.
- Verify that major components work together as intended.
- Cover critical business processes and operational scenarios.
- Avoid excessive duplication of lower-level tests.

### 3.4 Performance and Resource Testing

Evaluate performance and resource consumption when relevant to project requirements.

Consider:

- Response time and throughput.
- Memory and CPU consumption.
- Scalability and resource limits.
- Startup and shutdown behavior.
- Performance under expected and peak workloads.

### 3.5 Security Testing

Verify security-related requirements and controls appropriate to the project's threat model.

Consider:

- Input validation and handling of untrusted data.
- Authentication and authorization.
- Access control boundaries.
- Sensitive data handling.
- Error handling and information disclosure.
- Dependency and configuration security.

Security testing should complement, not replace, secure design and implementation practices.

## 4. Consistent Test Structure and Lifecycle

All tests must follow a consistent logical lifecycle:

**Setup → Execution → Verification → Breakdown**

Every test must account for each phase, even when a phase requires no explicit implementation.

### 4.1 Setup

Prepare the conditions required for the test.

- Establish inputs, initial state, and required dependencies.
- Create or initialize test data.
- Configure required environment conditions.
- Ensure the test begins from a known and controlled state.
- Avoid unnecessary setup unrelated to the behavior being tested.

### 4.2 Execution

Perform the action or operation being tested.

- Execute the behavior under test.
- Keep the action focused on the specific behavior or scenario.
- Avoid combining unrelated operations into a single test.

### 4.3 Verification

Confirm that the observed outcome matches the expected behavior.

- Use clear, meaningful assertions.
- Verify relevant outputs, state changes, and side effects.
- Check expected error handling and failure behavior where applicable.
- Ensure assertions are specific enough to identify what failed.

### 4.4 Breakdown and Cleanup

Restore the environment and release resources after the test.

- Remove temporary files and test data where appropriate.
- Reset modified state.
- Release connections, handles, and other resources.
- Restore environment settings when necessary.
- Ensure cleanup failures are visible rather than silently discarded.

Use the testing framework's setup and teardown mechanisms where appropriate.

### 4.5 Consistency Requirements

- All tests must follow the same logical lifecycle and project conventions.
- Use consistent naming, organization, and assertion practices.
- Each test should focus on one logical behavior or scenario.
- Shared fixtures and setup/teardown helpers may be used when they improve clarity and reduce duplication.
- Shared fixtures and helpers must not obscure the test lifecycle or make individual tests dependent on execution order.
- Each test must remain independently understandable and repeatable.
- Avoid complex abstractions that hide setup, execution, verification, or cleanup.
- Tests must not rely on state left behind by other tests.

## 5. Test Organization and Maintainability

Tests should be organized so that they are easy to locate, understand, execute, and maintain.

- Organize tests consistently with the project's structure and conventions.
- Use descriptive names that communicate the behavior or scenario being tested.
- Keep test logic readable and focused.
- Avoid unnecessary duplication while preserving test clarity.
- Prefer small, reusable helpers when they simplify tests without hiding important behavior.
- Keep test-specific configuration and data separate from production code where appropriate.
- Update or remove obsolete tests when behavior or requirements change.
- Avoid tests that are overly coupled to internal implementation details unless those details are themselves part of the required contract.

## 6. Test Data and Environment Management

Test data and environments must be controlled to support reliable and repeatable verification.

- Use representative data appropriate to the behavior being tested.
- Prefer synthetic or sanitized data over real personal, confidential, or production data.
- Avoid embedding secrets, credentials, or sensitive information in test data or source code.
- Keep test environments isolated from production systems and data.
- Ensure tests do not unintentionally modify production resources.
- Make environmental assumptions explicit.
- Provide deterministic test data where practical.
- Clean up resources and state created during testing.
- Document external services or infrastructure required to execute tests.

When external dependencies are unavailable or unsuitable for automated testing, use controlled substitutes where appropriate. Important integration behavior must still be verified through suitable tests.

## 7. Quality Automation

Automate repeatable quality checks wherever practical.

Depending on the project, automated checks may include:

- Test execution.
- Formatting and style checks.
- Static analysis and type checking.
- Linting.
- Dependency and vulnerability scanning.
- License and dependency compliance checks.
- Build and packaging verification.
- Performance or security checks.

Automation should be repeatable, understandable, and maintainable.

### 7.1 Continuous Integration

Where CI is used:

- Run appropriate tests and quality checks automatically.
- Make failures visible and attributable to the relevant change.
- Keep CI environments reproducible.
- Avoid unnecessary workflow complexity and redundant checks.
- Protect secrets and sensitive information in CI environments.
- Require appropriate verification before merging or releasing changes.

A successful CI run provides evidence of verification, not proof that software is free of defects.

## 8. Test-Driven Development

Use Test-Driven Development (TDD) when it provides value for the work being performed.

The typical TDD cycle is:

1. **Red:** Write a test that describes the expected behavior and confirm that it fails for the intended reason.
2. **Green:** Implement the minimum change necessary to make the test pass.
3. **Refactor:** Improve the implementation and test structure while preserving passing behavior.

TDD is particularly useful for well-defined behavior, complex logic, bug fixes, and areas where correctness is critical.

It is not a mandatory process for every task. Exploratory work, prototypes, infrastructure changes, and other situations may require different verification approaches.

Regardless of the development approach, meaningful automated tests should be added or updated for behavior that warrants them.

## 9. Regression and Compatibility Testing

Changes must be evaluated for unintended effects on existing behavior.

- Run relevant existing tests after making changes.
- Add regression tests for defects when practical.
- Verify affected interfaces, integrations, and dependent components.
- Consider compatibility with supported platforms, environments, data formats, and versions.
- Test migration and upgrade behavior when applicable.
- Identify and document intentional breaking changes.
- Avoid weakening or removing existing tests simply to accommodate an implementation change without understanding the consequences.

The scope of regression testing should reflect the impact and risk of the change.

## 10. Test Review and Acceptance

Tests are part of the software and must meet the same standards of readability, correctness, and maintainability as production code.

Review tests for:

- Correctness and relevance to requirements.
- Meaningful inputs, scenarios, and assertions.
- Coverage of important normal and failure paths.
- Consistent test lifecycle and project conventions.
- Independence and repeatability.
- Appropriate isolation and use of external dependencies.
- Readability and maintainability.
- Adequate cleanup and resource handling.
- Absence of hardcoded secrets or sensitive information.

Passing tests alone do not establish that a change is correct or ready for acceptance.

Reviewers should also consider whether the tests adequately verify the intended behavior and whether important risks remain unaddressed.

## 11. Reporting Verification Results

Development work must clearly communicate what was tested and what remains unverified.

When reporting verification results:

- Identify the tests and quality checks performed.
- Report whether each relevant check passed, failed, or was not run.
- Identify significant failures and their known causes.
- Distinguish between product defects, test defects, environmental failures, and infrastructure issues.
- Identify relevant limitations, assumptions, and untested areas.
- Do not claim verification that was not actually performed.

### 11.1 Handling Test Failures

- Investigate failed tests rather than ignoring or dismissing them.
- Do not weaken assertions, remove tests, or change expected behavior simply to achieve a passing result.
- Determine whether a failure indicates a product defect, a test defect, an environmental issue, or an infrastructure problem.
- Document unresolved failures and their impact.
- Any skipped, disabled, or quarantined tests must have a documented reason and an appropriate plan for resolution.
- Re-run tests when necessary to distinguish reproducible failures from intermittent issues.

Verification reports should provide an accurate picture of the software's current quality rather than simply reporting a passing test count.

## 12. Continuous Improvement

Testing practices should evolve alongside the project.

- Review testing effectiveness as the project grows.
- Identify recurring defects and gaps in test coverage.
- Improve test organization, automation, and execution efficiency where justified.
- Remove obsolete or redundant tests when appropriate.
- Reassess testing priorities as requirements, architecture, dependencies, and risks change.
- Document significant changes to testing strategy and conventions.

Testing should remain a practical engineering discipline that improves confidence in software quality without introducing unnecessary process or complexity.
