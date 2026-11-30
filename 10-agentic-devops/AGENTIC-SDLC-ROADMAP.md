# Agentic SDLC — Learning Roadmap

> **Status: Planned, not yet taught or assessed.** This file records the curriculum scope requested for future study. It is not evidence that the concepts have been completed, implemented or validated.

## Purpose

Study how AI agents can participate in software delivery across the Software Development Life Cycle (SDLC), while keeping engineering accountability, security controls, quality gates and release authority explicit.

Agentic SDLC is not simply "use an LLM to write code." It examines bounded agents and agentic workflows that can interpret context, plan work, call approved tools, produce artifacts, evaluate results and request human decisions.

## Learning outcomes

By the end of this module, the learner should be able to:

1. Explain traditional SDLC, AI-assisted SDLC and Agentic SDLC, including where the boundaries differ.
2. Map agent responsibilities and safe tool usage to each of the seven commonly described SDLC stages.
3. Distinguish deterministic automation, AI assistance and autonomous or semi-autonomous agent execution.
4. Design human approval gates for high-impact decisions and actions.
5. Evaluate agent output for correctness, security, traceability, reliability and cost.
6. Explain how MCP, tool contracts, state, context, memory, orchestration and observability support agentic workflows.
7. Identify failure modes such as prompt injection, incorrect requirements, unsafe code changes, test gaps, secret leakage and unauthorized deployment.

## Planned lesson sequence

### 1. Foundations and terminology
- Traditional SDLC recap: planning, requirements, design, development, testing, deployment and maintenance.
- AI-assisted development vs agentic workflows.
- Agent, model, tool, context, state, memory, orchestration and human-in-the-loop.
- What "autonomy" means and why it must be bounded.

### 2. Agentic workflows across the seven SDLC stages

| SDLC stage | Potential agent support | Required engineering control |
|---|---|---|
| Planning | Summarise stakeholder inputs, identify risks, draft scope and work breakdown | Human validates business intent, scope, estimates and priorities |
| Requirements | Extract requirements, find ambiguity, draft acceptance criteria and traceability | Product owner/engineer approves requirements; source and assumptions remain visible |
| Design | Compare architecture options, draft diagrams and identify threat scenarios | Qualified engineers approve architecture, constraints and security decisions |
| Development | Explain code, draft bounded changes, create tests and prepare pull requests | Review diffs, enforce repository policy, run tests and scan dependencies |
| Testing | Generate test ideas, analyse failures, cluster defects and suggest missing coverage | Test evidence must come from actual execution; agents cannot fabricate passing results |
| Deployment | Prepare release notes, inspect deployment plans and recommend rollout/rollback options | Protected environments, approvals, least-privilege credentials and verified release gates |
| Maintenance | Summarise alerts/logs, correlate incidents, propose remediation and draft postmortems | Human incident command; high-impact remediation requires explicit authorization and post-action verification |

These are possible use cases for study, not a recommendation to grant agents unrestricted production access.

### 3. Agent architecture and workflow design
- Trigger, context retrieval, planning, tool selection, tool execution, result validation, state update and termination.
- Deterministic workflow steps vs model-driven decisions.
- Typed state, structured outputs, checkpoints, retries, timeouts and idempotency.
- Single-agent and multi-agent patterns; delegation and coordination risks.
- MCP hosts, clients, servers, tools, resources and prompts.

### 4. Human oversight and governance
- Human approval for requirement sign-off, architecture decisions, merges, production deployment, access changes and destructive operations.
- Read-only defaults, scoped credentials, allowlists and least privilege.
- Change plans, dry runs, blast-radius estimates, budgets, deadlines and kill switches.
- Audit trails, provenance, identity, retention and separation of trusted policy from untrusted tool output.

### 5. Evaluation and quality engineering
- Task success and requirement traceability.
- Test generation quality and execution evidence.
- Code review, static analysis, dependency scanning and security testing.
- Regression datasets, deterministic mocks, adversarial tests and replay.
- False positives, false negatives, confidence calibration and escalation.
- Latency, token usage, infrastructure cost and operational value.

### 6. Security and failure modes
- Prompt injection through tickets, documents, source code, logs and command output.
- Secret exposure, data exfiltration and cross-tenant leakage.
- Over-permissioned tools and unsafe shell or infrastructure actions.
- Hallucinated requirements, fabricated test results and unreviewed code.
- Supply-chain risks, dependency confusion and compromised agent tools.
- Human factors: automation bias, unclear ownership and approval fatigue.

### 7. Practical labs — to be designed after the theory lessons
- Requirements-analysis assistant that produces a traceable draft without approving it.
- Design-review assistant that flags risks and produces alternatives for engineer review.
- Coding agent limited to a disposable branch and test repository.
- Test-analysis agent that reads actual CI artifacts and cannot invent test outcomes.
- Release-readiness agent that inspects a deployment plan but cannot deploy.
- Read-only incident assistant that correlates logs and proposes, but does not execute, remediation.

Each lab must specify allowed tools, forbidden actions, input data, expected artifacts, evaluation cases, audit records and a human approval boundary.

## Relationship to the existing handbook

- [Traditional SDLC notes](../00-foundations/SDLC.md) provide the lifecycle foundation.
- [Agentic DevOps](README.md) covers agent architecture, tool calling, evaluation and operational safety.
- [Skill & Tool Matrix](../SKILL-MATRIX.md) tracks the competency requirements.
- [Progress tracker](../PROGRESS.md) is the evidence-backed status source.

## Completion standard

Do not mark Agentic SDLC as complete until the learner can:
- Explain the differences among traditional, AI-assisted and agentic delivery.
- Map safe agent roles and human decision points across all seven stages.
- Design one bounded workflow with explicit tool contracts and approval gates.
- Evaluate it against a defined test set and document failure modes.
- Demonstrate a practical lab with reproducible evidence.

