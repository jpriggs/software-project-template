# Software Project Template

A reusable foundation for building secure, maintainable, testable, and well-structured software.

This repository provides technology-independent engineering standards, project planning guidance, and AI-assisted development practices. It is designed to support projects ranging from small utilities to substantial commercial applications, across multiple programming languages and technology stacks.

## Engineering Philosophy

Software development should prioritize:

- **Correctness and security:** Build software that behaves as intended and minimizes vulnerabilities.
- **Maintainability:** Favor readable, modular, cohesive, and well-documented implementations.
- **Simplicity:** Avoid unnecessary complexity, abstractions, and dependencies.
- **Sound architecture:** Select technologies and architectural patterns based on requirements rather than trends.
- **Testability:** Design for verification and automate quality checks wherever practical.
- **Human oversight:** Keep consequential engineering decisions and acceptance of changes under human control.
- **Commercial flexibility:** Make informed licensing and dependency decisions that preserve intended distribution and monetization options.

## Technology Independence

The template establishes universal engineering standards without prescribing a particular programming language, framework, build system, or deployment platform.

Each project should select its technology stack based on its requirements, constraints, performance needs, security considerations, and long-term maintenance expectations.

Technology-specific conventions and tooling should extend the shared standards rather than unnecessarily duplicate or contradict them.

## AI-Assisted Development

AI coding agents are engineering assistants operating within defined project standards.

The development workflow emphasizes:

- Human review and acceptance of code changes.
- Explicit approval for consequential architectural, security, and dependency decisions.
- Clear explanations of assumptions, trade-offs, and verification results.
- Selective agent delegation and efficient use of tools and context.

AI-generated work must meet the same quality and security expectations as manually written code.

## Licensing and Commercial Use

Licensing is an intentional project decision.

Projects should evaluate their intended distribution and commercial objectives before selecting a license or adopting dependencies. Direct and transitive dependency licenses must be assessed for compatibility, redistribution obligations, attribution requirements, and potential source-disclosure obligations.

License compliance should be monitored throughout the project's lifecycle.

## Getting Started

1. Create a new repository using this GitHub template.
2. Review `PROJECT_SETUP.md` and establish the project's requirements and constraints.
3. Select the appropriate language, technologies, tooling, and licensing model.
4. Define the architecture and document significant decisions.
5. Configure testing, quality assurance, and security automation.
6. Adapt the project-specific instructions for your development tools and AI agents.

## Repository Documentation

| Document | Purpose |
|---|---|
| `GETTING_STARTED.md` | First-time onboarding and project setup guide |
| `PROMPTS.md` | Ready-to-copy prompts for AI agent workflows |
| `AGENTS.md` | Shared instructions and boundaries for AI coding agents |
| `PROJECT_SETUP.md` | Requirements discovery and project initialization |
| `ARCHITECTURE.md` | Architectural principles and decision-making |
| `TESTING.md` | Testing strategy and quality expectations |
| [LICENSE](LICENSE) | MIT License and reuse permissions |

## Guiding Principle

The goal is not to maximize automation, minimize every dependency, or follow a rigid development methodology.

The goal is to make deliberate engineering decisions that produce secure, reliable, understandable, and maintainable software while preserving flexibility for future development and distribution.
