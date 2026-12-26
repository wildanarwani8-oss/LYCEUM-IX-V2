# 05 — AINUN, AI Engine & Agent Orchestration

## 1. AINUN's role

AINUN is the LYCEUM orchestration layer. It receives objectives, coordinates approved agents/tools, tracks run state, and returns results. It is not the CEO, does not own product data, and cannot grant itself additional privileges.

## 2. LYCEUM implementation status

The items in this document are **PROPOSED architecture and governance requirements**, not proof of a working runtime. No code, provider, agent worker, persistent approval/audit store, or production integration is VERIFIED here solely by reference to another project's repository. Any prior implementation evidence from RENAISSANCE belongs to that independent project and must not be attributed to LYCEUM.

LYCEUM acceptance evidence must come from LYCEUM-owned source, tests, configuration, and operational checks. Until such evidence is inspected, AINUN runtime capabilities remain **PROPOSED / NOT_VERIFIED**.

## 3. Proposed execution sequence

```mermaid
sequenceDiagram
  participant User
  participant App
  participant AINUN
  participant Policy as Capability Gate
  participant Agent
  participant Tool
  User->>App: Submit objective
  App->>AINUN: Create task/run
  AINUN->>Policy: Check scoped capability
  Policy-->>AINUN: Allow / deny / require approval
  AINUN->>Agent: Execute bounded task
  Agent->>Tool: Invoke permitted action
  Tool-->>Agent: Result
  Agent-->>AINUN: Structured output
  AINUN-->>App: State + result + trace
  App-->>User: Review and accept
```

## 4. Approval policy

Read-only actions may proceed with a matching valid grant. Write, external, destructive, financial, and production-risk actions require trusted CEO approval. Agents must not submit or manufacture their own approval records. Approval must be checked server-side and bound to the exact requested action.

## 5. AI provider abstraction

A provider adapter should normalize:
- Text generation and structured output.
- Tool/function calling.
- Context window and token usage.
- Model identity/version.
- Rate limits, timeouts, and retry hints.
- Cost/quota metadata where available.
- Safety refusals and partial results.

Provider selection must follow FREE-FIRST evaluation: local/open-source first when device/runtime capability allows, then free tiers with explicit quotas, then paid providers only after CEO approval.

## 6. Human control and observability

Every run should expose objective, plan, current step, tool calls, permission decision, duration, token/resource usage when available, output, and failure reason. Users can pause/cancel where safe. The CEO retains approval authority for consequential actions.
