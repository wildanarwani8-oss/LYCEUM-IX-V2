# 03 — Master System Architecture

## 1. Architecture baseline

This document defines a **PROPOSED conceptual architecture for LYCEUM**. No external project's stack, source code, tests, deployment, or repository is treated as LYCEUM implementation evidence. The preferred starting shape is a modular system with explicit contracts; concrete frameworks, runtime versions, database technology, and client platforms remain subject to independent evaluation and approval.

Android-first is a product-experience priority. Kotlin, Jetpack Compose, Room, DataStore, and WorkManager are candidate technologies only; their selection, implementation, integration, and test status remain **PROPOSED / NOT VERIFIED** until LYCEUM-owned source and evidence exist.

## 2. Context diagram

```mermaid
flowchart TB
  U[User / Learner / Creator] --> UX[LYCEUM Experience Layer]
  UX --> MOD[Domain Modules]
  MOD --> API[Application API & Contracts]
  API --> ID[Identity & Authorization]
  API --> DATA[Data Ownership & Repositories]
  MOD --> AINUN[AINUN Orchestration Core]
  AINUN --> AG[Approved Agent Runtime Adapter]
  AG --> TOOLS[Scoped Tools & External Adapters]
  DATA --> DB[(PostgreSQL)]
  UX -. local-first target .-> LOCAL[(Local Device Store)]
  MOD --> MEDIA[Media Pipeline]
  MEDIA --> ASSET[(Media Assets / Export)]
```

## 3. Logical layers

1. **Experience:** Android primary surface; Web companion/preview.
2. **Application:** navigation, view models/controllers, workflow state.
3. **Domain modules:** learning, creative workspace, studio, identity, content.
4. **Shared contracts:** API envelopes, domain events, module interfaces.
5. **Orchestration:** AINUN task/run lifecycle and scoped tool authorization.
6. **Data:** module-owned repositories, local stores, PostgreSQL server persistence.
7. **Adapters:** identity provider, AI model, TTS, media render, backup/sync.
8. **Operations:** CI, observability, backup/restore, release and incident controls.

## 4. Module boundaries

- Each module owns its domain records and invariants.
- Cross-module reads use contracts or API interfaces.
- A module must not directly mutate another module's data.
- Shared platform services provide identity, authorization, audit, and task orchestration.
- Provider-specific SDKs stay behind adapters so providers can be replaced.

## 5. Deployment shape

Initial development should keep the system simple: modular monolith, one primary application backend, explicit worker boundary for long-running jobs, and independently replaceable adapters. Split into services only when measured scaling, isolation, or deployment needs justify it.

## 6. Trust boundaries

- Device ↔ server network boundary.
- User principal ↔ server authorization boundary.
- AINUN/agent ↔ tool capability boundary.
- Application ↔ database ownership boundary.
- Internal workflow ↔ external provider boundary.
- Preview/test ↔ production environment boundary.

## 7. Quality attributes

Security, recoverability, low bandwidth, offline tolerance, accessibility, observability, portability, testability, and low operating cost are architectural requirements—not optional polish.
