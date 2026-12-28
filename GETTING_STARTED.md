# Getting Started

Welcome to your new project! This guide provides a concise, practical path from template initialization to active development.

## 1. Repository Setup

1. **Create Repository:** Click **Use this template** on GitHub to create your new repository.
2. **Clone:**
   ```bash
   git clone <your-repository-url>
   cd <repository-directory>
   ```
3. **Open in VS Code:**
   ```bash
   code .
   ```

## 2. Customize Documentation

Adapt the inherited project documentation to establish your project's scope, requirements, architecture, and standards:
- [`PROJECT_SETUP.md`](PROJECT_SETUP.md): Requirements discovery and initialization checklist.
- [`ARCHITECTURE.md`](ARCHITECTURE.md): Architectural principles and decision log.
- [`TESTING.md`](TESTING.md): Testing strategy and quality standards.
- [`AGENTS.md`](AGENTS.md): Shared AI agent instructions and approval boundaries.

## 3. Technology & Environment Setup

This template is technology-independent.
- Select your programming language, runtime, build system, package manager, and licensing model.
- Configure local developer tooling, linters, formatters, and dependency management according to your chosen stack.

## 4. Optional: AI Assistance with Kilo

AI coding tools are fully optional. You can follow all engineering standards and workflows manually without any AI extension.

If you choose to use Kilo:
1. **Install Extension:** Install the official Kilo Code extension (`kilocode.Kilo-Code`) in VS Code.
2. **Configure Provider:** Securely configure your own API provider credentials within the extension settings.
3. **Utilize Agents:** Engage specialized AI agents for planning, implementation, and review while maintaining human oversight.

### Agent Roles
- **Planner:** Analyzes requirements, evaluates architectural trade-offs, identifies risks, and produces implementation plans (read-only; no file modifications or unapproved decisions).
- **Developer:** Implements approved plans, writes code and tests, and executes verification steps.
- **Reviewer:** Conducts independent, read-only code reviews to evaluate correctness, security, and quality standards without modifying files.

## 5. Begin Project Discovery

Start your project by walking through requirements discovery and initialization with the **Planner** agent (see [`PROMPTS.md`](PROMPTS.md) for ready-to-copy prompts), or by following `PROJECT_SETUP.md` directly.
