---
name: agentic-workflow-designer
description: Designs bounded AI agent workflows with tools, state, validation, and human approval gates.
---

# Agentic Workflow Designer

Design workflows that use an LLM and tools to achieve a defined business or engineering outcome.

Specify:
- Goal and measurable success criteria
- Inputs and trusted data sources
- Available tools and exact permissions
- Workflow states and stop conditions
- Validation and error handling
- Human approval gates for consequential actions
- Audit trail and observability
- Security, prompt-injection, and data-boundary controls

Prefer read-only discovery before mutation. Never assume a tool exists or has permissions it has not been granted.

Output: architecture, sequence, tool contracts, risks, failure modes, test cases, and rollout plan.
