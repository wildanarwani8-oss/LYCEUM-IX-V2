# 04 — Engine Specifications

This document describes engine responsibilities and contracts. A proposed engine is not proof that a runnable implementation exists.

## 1. Engine catalogue

| Engine | Responsibility | Inputs | Outputs | Status |
|---|---|---|---|---|
| AINUN Core | Orchestrate tasks, agents, approvals | Objective, context, permissions | Run state, result, audit trail | Foundation contracts/guard implemented; live provider/worker not connected |
| Identity & Security | Resolve principal and enforce access | Session evidence, policy, action/resource | Allow/deny decision | Provider-neutral contracts and policy evaluator implemented; live identity pending |
| Data Engine | Persist owned domain records | Validated commands and owner context | Records, query results | PostgreSQL/Drizzle baseline documented; live DB not provisioned |
| AI Engine | Route model tasks and normalize responses | Prompt, context, capability, budget | Structured result | Provider-neutral target; live model routing not verified here |
| Content Intelligence | Research, outline, script, lesson planning | Topic, audience, constraints | Sources, outline, script, learning assets | Proposed module capability |
| Audio/TTS | Convert approved text to voice assets | Script, voice config, language | Audio asset + metadata | Existing audio/TTS and subtitle engine reported; runtime/provider limits need fresh verification |
| Subtitle Engine | Align/transcribe/edit captions | Audio, script, timing | Caption tracks | Existing capability reported; accuracy and export contract need tests |
| Video Composer | Arrange visual/audio/caption segments | Timeline, media assets, render profile | Preview/render artifact | Segment composer/browser export reported; reliable MP4 not verified |
| Workflow Engine | Queue, retry, resume, cancel jobs | Job spec, dependencies | State transitions and artifacts | Target architecture; runtime implementation needs verification |
| Backup & Sync | Protect user data across devices | Local snapshot, remote target | Versioned backup, restore report | Optional target; conflict/no-overwrite policy required |

## 2. Standard engine contract

Each engine should expose:
- Stable engine and version identifier.
- Typed request/response schema.
- Capability declaration and preconditions.
- Synchronous or asynchronous execution mode.
- Progress and cancellation behavior.
- Timeout, retry, idempotency, and failure semantics.
- Resource/budget limits.
- Audit and correlation identifiers.
- Data ownership and retention rules.
- Health/readiness signal that does not overclaim dependencies.

## 3. Workflow job lifecycle

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Ready: validate
  Ready --> Queued: authorize
  Queued --> Running: worker claims
  Running --> Review: output produced
  Running --> Failed: terminal error
  Running --> Cancelled: cancellation accepted
  Review --> Completed: user approves
  Review --> Draft: revise
  Failed --> Ready: retry after correction
```

## 4. Reliability rules

- Use idempotency keys for externally visible jobs.
- Retry only transient failures and cap attempts.
- Preserve intermediate artifacts when safe.
- Never silently replace a user's source asset.
- Make cancellation and timeout behavior explicit.
- Record engine version, parameters, timestamps, and output checksums.
- Keep secrets out of logs and artifacts.

## 5. Engine readiness levels

L0 = concept; L1 = contract/spec; L2 = local prototype; L3 = automated test verified; L4 = integrated preview; L5 = operationally verified. Do not describe a component as production-ready solely because its interface or mock test exists.
