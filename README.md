# Multi-Agent Dev Team Skill

A sophisticated, role-based multi-agent coordination system designed for full-stack software delivery. This repository demonstrates advanced multi-agent orchestration patterns, specifically tailored for a monorepo environment.

##  Overview

The **Multi-Agent Dev Team** is a "skill" for the Gemini CLI that allows the AI to operate as a coordinated five-role team. It moves beyond simple prompting by implementing a structured workflow where roles interact, hand off tasks, and maintain consistent standards across a complex codebase.

##  Available Roles

The team consists of specialized agents, each with their own domain expertise:

*   **Product Manager**: Defines problem framing, scope, and acceptance criteria.
*   **Architect**: Design system boundaries, data flow, and implementation sequences.
*   **UX Designer**: Focuses on user journey, content hierarchy, and responsive behavior.
*   **Backend Engineer**: Manages schemas, routes, validation, and server-side logic.
*   **Frontend Engineer**: Handles templates (Handlebars), CSS, and client-side behavior.
*   **Google Search Expert**: Ensures SEO optimization and alignment with search policies.

##  Workflow & Coordination

The system follows a rigorous "Research -> Strategy -> Execution" lifecycle, enhanced by multi-agent coordination:

1.  **Context Building**: Agents inspect the relevant parts of the monorepo to build deep context before proposing changes.
2.  **Role Activation**: Only the necessary roles are activated for a given task (e.g., Backend + Architect for a database migration).
3.  **Explicit Handoffs**: Roles communicate through concrete handoffs including goals, constraints, and verification plans.
4.  **Vertical Slices**: Emphasis on shipping thin, end-to-end vertical slices rather than horizontal layer churn.
5.  **Verification**: Continuous reconciliation and verification against the delivery standards.

##  Optimized Tech Stack

While flexible, this team is specifically pre-configured for high performance in:

*   **Runtime**: Node.js
*   **Framework**: Express
*   **Templating**: Handlebars
*   **Styling**: Vanilla CSS / Bootstrap
*   **Databases**: SQLite, MySQL, MariaDB
*   **Architecture**: Monorepo with shared packages

##  Repository Structure

*   `SKILL.md`: The core definition and instructions for the Gemini CLI.
*   `agents/`: Configuration and system prompts for specific agent instances.
*   `references/`: Detailed domain knowledge and standards for each role (Architect, Backend, Frontend, etc.).

##  How to Use

This is intended to be used as a skill within the Gemini CLI environment.

```markdown
Use $multi-agent-dev-team to plan this feature with product and architect roles.
```

---

*This repository is a showcase of multi-agent engineering patterns.*
