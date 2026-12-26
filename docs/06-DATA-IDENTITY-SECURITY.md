# 06 — Data, Identity, Security & Local-First

## 1. Proposed server data architecture

The following is a technology-neutral target model for LYCEUM, not a description of a deployed database. PostgreSQL and a typed data-access layer may be evaluated as candidates, but no schema, database instance, or migration is considered implemented until verified in a LYCEUM-owned repository. Shared records may include users, organizations, memberships, and append-oriented audit events. Module-owned records are expected to carry:
- `ownerType`: user, organization, or platform.
- `ownerId`: stable owner identifier.
- `moduleId`: authoritative owning module.

A module may mutate only records it owns. Missing/invalid ownership context is denied by default.

## 2. API contract baseline

- Base path: `/api/v1`.
- Success: `{ ok: true, data, meta: { requestId } }`.
- Failure: `{ ok: false, error: { code, message, details? }, meta: { requestId } }`.
- Non-cacheable by default.
- Bounded pagination; default limit 20, maximum 100.
- Do not expose stack traces, SQL, credentials, or internal provider errors.

## 3. Identity model

The current foundation is provider-neutral. It includes identity/session contracts and fail-closed RBAC + ABAC evaluation, but a live identity provider, login/session issuance, MFA enrollment, account recovery, and persistent policy store remain pending.

Security invariants:
1. No verified principal → deny.
2. No matching policy → deny.
3. Explicit deny overrides allow.
4. Server authorizes every protected operation.
5. Client-supplied role is never proof of identity.
6. Secrets/tokens are never committed or logged.
7. Agents cannot approve their own elevated-risk operations.

## 4. Android local-first target

Proposed Android stack:
- Kotlin + Jetpack Compose for UI.
- Room for structured local records.
- DataStore for small preferences/settings.
- WorkManager for deferrable background sync/jobs.
- Repository pattern to separate local and remote sources.

These are target choices, not proof of a completed LYCEUM Android client. Evidence must come from LYCEUM-owned source and tests; evidence from an independent software project is not transferable.

## 5. Sync and backup rules

- Local data remains usable when network is absent where feature semantics allow.
- Sync is explicit and observable.
- Use stable IDs, version metadata, timestamps, and conflict records.
- Never silently overwrite a newer or conflicting user edit.
- Provide restore preview and a recoverable backup format.
- Encrypt sensitive data at rest where supported and define key lifecycle before production use.
- Cloud backup targets (e.g. Drive/OneDrive) are optional adapters, not mandatory dependencies.

## 6. Deferred operational controls

Live provider, database provisioning, production migration, RLS activation, key management, backup topology, retention, RPO/RTO, hosting, TLS/HSTS, monitoring, alerting, and incident runbooks require separate design, verification, and environment authorization.
