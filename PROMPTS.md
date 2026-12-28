# Ready-to-Copy Prompts

This collection of prompts helps you collaborate effectively with AI agents while respecting the human approval boundaries defined in [`AGENTS.md`](AGENTS.md).

---

### 1. Start Project Discovery & Initialization

**Agent:** Planner
**Purpose:** Engage the Planner agent in requirements discovery and project initialization without making file modifications or unapproved decisions.

```text
Please help me start project discovery and initialization based on PROJECT_SETUP.md. Ask me one question at a time to gather project requirements, constraints, and objectives. Do not modify any files or make unapproved decisions.
```

---

### 2. Plan a Proposed Change

**Agent:** Planner
**Purpose:** Investigate a requested change, evaluate alternatives, and produce an actionable implementation plan (read-only).

```text
Please investigate the following requirement and propose a detailed implementation plan following ARCHITECTURE.md and TESTING.md:

[Describe your feature, bug fix, or change here]

Remember: this is a read-only planning task. Do not modify any files. Present trade-offs, risks, and verification steps for my approval before any implementation begins.
```

---

### 3. Implement an Approved Plan

**Agent:** Developer
**Purpose:** Execute an already-approved implementation plan, write code and tests, verify behavior, and report changes.

```text
Please implement the previously approved plan for:

[Reference the approved task or plan here]

Follow the engineering standards in AGENTS.md and TESTING.md. Write necessary tests, verify your implementation, and provide a complete summary of changes without making unapproved architectural or dependency decisions.
```

---

### 4. Review Changes

**Agent:** Reviewer
**Purpose:** Conduct an independent, read-only review of recent changes, checking correctness, security, and quality standards.

```text
Please conduct an independent, read-only review of the recent changes in the working tree or commit range:

[Specify commit range or state, e.g., HEAD~1..HEAD or working tree]

Do not modify any files, write tests, or alter the implementation. Evaluate correctness, security, maintainability, and adherence to AGENTS.md and TESTING.md, and report your findings, defects, risks, and improvement recommendations.
```

---

## Human Approval Boundaries Reminder

As specified in [`AGENTS.md`](AGENTS.md), AI agents are engineering assistants. You retain ultimate authority over consequential decisions, including:
- Architectural or technology stack changes.
- Adding, removing, or upgrading dependencies.
- Security and authentication control modifications.
- Destructive operations or workflow changes.

Always review and explicitly approve plans before implementation begins.
