# ARCHIVED REFERENCE — COLLAB-03: Independent RENAISSANCE Engineering Audit

**Status:** ARCHIVED REFERENCE — read-only historical audit  
**Scope:** Independent RENAISSANCE software project only.  
**Repository inspected:** `wildanarwani8-oss/RENAISSANCE`  
**Storage location:** retained here solely as a historical external-project reference.  
**Date:** 2026-12-25

> **Identity boundary:** This report is not part of LYCEUM architecture, implementation, security verification, roadmap, or delivery evidence. Its findings must not be attributed to LYCEUM or used to claim LYCEUM capabilities. RENAISSANCE is an independent software project.

## 1. Executive decision

Preserve the existing Pak Guru Aidan Android prototype. Do not rebuild it from scratch, replace its branch, or blindly merge it with AINUN Core work. The intended integration is:

- **AINUN Core:** identity, authorization, task/run lifecycle, approvals, persistence and orchestration.
- **Android Pak Guru Aidan:** user-facing studio interface, consent and task monitoring.
- **Content Studio:** the creative production workflow and its stages.
- **GPU Worker:** isolated compute execution through adapters.
- **Artifact Storage:** private input/output storage, integrity metadata and provenance.

**Architecture: ACCEPT.**  
**Current end-to-end production readiness: REVIEW / NOT VERIFIED.**  
**Production activation: REJECT at this stage.**

## 2. Evidence from the repositories

### 2.1 AINUN Core — PARTIALLY VERIFIED

Relevant work was found across separate branches:

- `feature/core-01-2-task-persistence`: contracts, actor resolver, task repository/persistence work and migration `0007_ainun_task_run_persistence.sql`.
- `anabel/core-01-2-development`: task API/core, API routes, Supabase actor and request-security scaffolding.

These branches are divergent. Do not assume one contains all work; do not merge blindly. The migration was treated as a repository artifact, not as proof that a database migration has been applied.

### 2.2 Android Pak Guru Aidan — PARTIALLY VERIFIED

Branch: `feature/android-stage-2-core-app`.

Substantive Kotlin/Jetpack Compose components include:

- `PakGuruAidanRig.kt`, `PakGuruAidanAssetPack.kt`
- `AidanAnimationTimeline.kt`, `AidanAndroidCanvasRenderer.kt`
- `AidanAndroidMp4Encoder.kt`, `AidanAnimationMp4Exporter.kt`
- `ProductionPipeline.kt`, `ProductionRunCoordinator.kt`
- `GpuWorkerManager.kt`, `GpuWorkerJobProtocol.kt`

The workflow describes 12 stages: Brief, Research, Script, Character Asset, Rigging, Animation, Voice, Lip Sync, Subtitle, Composition, Quality Check and Export.

The pipeline/coordinator is an orchestration structure; it is not proof that every stage has a concrete executor wired and operational. The coordinator accepts a `ProductionStageExecutor` dependency. Existing screens are primarily navigation/preview, not proof of a complete production UI.

A GitHub Actions run succeeded for the Foundation/application and Android debug APK jobs:
https://github.com/wildanarwani8-oss/RENAISSANCE/actions/runs/51291000055

This proves CI and APK assembly for that run, not physical-device end-to-end production.

### 2.3 Character assets — REVIEW

The asset contract describes 24 transparent layers on a 900×1200 canvas, layer ordering, eight pivots/joints, pivot measurement attestation, source hashes and QC evidence. The audit did not find the complete set of 24 PNG layer files in the inspected branch tree. The contract is present; delivery of the full asset pack and its acceptance evidence is NOT VERIFIED.

Hidden anatomy reconstruction, pivot acceptance/QC evidence and a device-exported MP4 were not established by the audit.

### 2.4 GPU Worker — POLICY VERIFIED, EXECUTION NOT IMPLEMENTED

The Android code contains worker-selection policy and job protocol concepts for Kaggle, Colab, Hugging Face ZeroGPU and local execution. Tests cover cloud-transfer consent, unapproved transfer rejection, unknown/paid pricing or quota, insufficient VRAM/quota, stale workers, eligibility selection and local-worker handling.

However, `GpuWorkerAdapter` is an interface. Concrete provider adapters and actual discovery, submission, polling, cancellation, artifact transfer and production-result verification were not found.

Therefore:
- Worker policy/contracts: PARTIALLY VERIFIED.
- Provider execution: NOT IMPLEMENTED / NOT VERIFIED.

### 2.5 Android ↔ AINUN integration — NOT CONNECTED

The Android app currently saves local drafts through `AinunDraftRepository`. The inspected `RenaissanceApiClient` only performs a health GET; it does not demonstrate authenticated task creation, upload or mutation against AINUN task endpoints. Mobile identity is disabled/scaffolded. No integration with AINUN `/api/v1/ainun/tasks` was established.

Web session cookies and CSRF protections must not be reused as a substitute for native mobile authentication. Design a separate mobile identity/token contract.

## 3. Global open-source technology review

| Technology | Decision | Intended use / limitation |
|---|---|---|
| OpenSSF Scorecard — https://github.com/ossf/scorecard | ACCEPT | Repository security posture assessment; not a malware-free guarantee. |
| OSV-Scanner — https://github.com/google/osv-scanner | ACCEPT | Known vulnerability scanning for dependencies; not general malware detection. |
| Sigstore Cosign — https://github.com/sigstore/cosign | REVIEW | Signature/provenance verification; a valid signature alone does not prove an artifact is safe. |
| Android WorkManager — https://developer.android.com/develop/background-work/background-tasks/persistent | ACCEPT as candidate | Persistent Android background work; not confirmed as an existing project dependency. |
| See-through — https://github.com/shitagaki-lab/see-through | REVIEW | Segmentation candidate; repository license, model weights, datasets and dependencies need separate review. Documented output up to 23 layers does not match the 24-layer Aidan contract. |
| 2DAutoRigger | REVIEW | Plugin/model-weight licensing and compatibility require further verification. |
| AnimeSeg ONNX | REJECT for 24-part body segmentation | Not suitable for the required 24-layer body-part contract. |

No foreign code was executed and no dependency was installed as part of this audit. This was a repository/documentation/metadata review, not a dynamic malware scan or a guarantee that any project is safe.

## 4. Security & supply-chain gate

Use four controlled zones:

1. **Global Research Zone — read-only:** inspect public repository source, docs, releases, licenses and metadata.
2. **Security Screening:** review license compatibility, dependency vulnerabilities (OSV-Scanner), repository practices (Scorecard), secrets exposure, provenance and dependency changes.
3. **Isolated Sandbox — proposed, not activated:** separate disposable environment; no LYCEUM credentials, no Production access, restricted network and resource limits. Do not run unknown code on the primary workstation or project environment.
4. **CEO Acceptance Gate:** approve a specific component, version, license, purpose, risks and integration scope before it enters a project branch.

Baseline rules: no secrets in source/APK/logs; no unreviewed install scripts; pin reviewed versions; verify hashes/signatures where available; preserve backups; use least privilege; cloud transfer requires explicit, server-verifiable consent.

## 5. Integration contract — proposed

### AINUN Core ↔ Android

- Define a dedicated native-mobile identity and token lifecycle; do not trust client-supplied `ownerId`.
- Server resolves the actor and authorizes every task operation.
- Android creates/reads task records through a versioned authenticated task API.
- Include idempotency keys, task/run IDs, lifecycle status and safe retry semantics.
- Cloud-transfer approval must be validated server-side; a client-provided approval ID alone is insufficient.

### AINUN Core ↔ Content Studio

- Register Content Studio as a module with a stable module ID.
- Map each production run and stage to AINUN task/run lifecycle records.
- Define stage input/output schemas, failure states, cancellation and retry boundaries.
- Keep orchestration and authorization in AINUN; keep creative-stage execution in the Studio module.

### Content Studio ↔ GPU Worker

- Use a versioned job protocol with job ID, model/version/license, input hash, resource requirements, transfer policy, output expectations and status.
- Start with local execution. Enable cloud workers only after explicit consent, pricing/quota checks and policy validation.
- Implement provider adapters separately; never treat a provider name in a selection policy as proof of a working integration.

### GPU Worker ↔ Artifact Storage

- Store artifacts privately.
- Use short-lived, scoped upload/download URLs.
- Recompute SHA-256 over the received bytes; do not trust client-supplied hashes without verification.
- Record artifact ID, size, MIME type, hash, source task/job, model/version and provenance.
- Do not put permanent storage credentials in the Android app or worker image.

## 6. Recommended integration order

1. Stabilize AINUN Core contracts and select the authoritative branch; reconcile divergent branches deliberately.
2. Specify and test native-mobile identity and authenticated task API.
3. Connect Content Studio stages to AINUN task/run lifecycle.
4. Define private Artifact Storage, metadata and byte-level hash verification.
5. Implement a local GPU adapter first; add cloud adapters only after the consent/security gate.
6. Complete Android end-to-end integration and device testing.
7. Run security, integration, retry/idempotency and artifact-integrity acceptance tests before any production decision.

## 7. Minimum acceptance tests

- Actor/tenant isolation and server-side authorization.
- Idempotent task creation and safe retry.
- Valid task/run/stage lifecycle, failure and cancellation.
- Server-verified cloud-transfer consent.
- Artifact byte hash matches recorded SHA-256.
- Model/version/license and input provenance recorded.
- Authenticated mobile API; no secrets in APK, logs or client configuration.
- Provider adapter tests with mocked boundaries, followed by isolated real-provider tests only after approval.
- CI plus physical-device end-to-end export evidence.

## 8. Status and next collaboration request

**Preserve the friend's prototype.** Continue improving it; do not freeze it, rebuild it or overwrite it with AINUN Core work.

Ask the prototype author to provide:
1. Global GitHub repositories used as inspiration, with exact URLs.
2. The component or technique taken from each repository.
3. License and model/dataset/weight license where applicable.
4. Current working stages versus UI/mock/scaffold stages.
5. Any real device export or GPU execution evidence.

These inputs will be reviewed against the security gate and integration contract before selecting components.

## 9. Scope and limitations

This checkpoint was read-only. No foreign code was run, no dependencies installed, and no repository branch, database, credential or Production environment was changed by the audit. The recommendations above are architecture and readiness decisions, not approval to implement, merge or deploy.

**Final recommendation:** ACCEPT the architecture and preservation strategy; REVIEW the incomplete integration and assets; REJECT Production activation until the acceptance evidence is complete.
