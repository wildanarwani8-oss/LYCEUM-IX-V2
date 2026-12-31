# 17 — LIA Lebak Cawene · Route & Data Contract Mapping

**Checkpoint:** CP-RUI-04  
**Date:** 2027-01-01  
**Status:** READ-ONLY REPOSITORY MAPPING — no implementation approval implied  
**Target repository inspected:** `wildanarwani8-oss/RENAISSANCE`  
**Inspected ref:** `feature/founder-dashboard-preview`  
**Archive:** `LYCEUM-IX-V2`

## 1. Executive finding

RENAISSANCE already has a useful application shell, three registered spaces, learning catalog/progress APIs, a health endpoint, and a Supabase session endpoint. It does **not** yet expose a seven-zone Lebak Cawene world, Founder-only command data, a real agent activity feed, task/approval APIs, or a library/meeting/research workspace API.

Therefore LIA should initially treat the seven-zone map as a **navigation layer over existing workspaces**, not as evidence that all seven operational spaces already exist. Any zone without a verified destination or data source must show a clear Preview / Not available state, not invented metrics or activity.

## 2. Seven-zone mapping

| LIA zone | Existing RENAISSANCE destination | Current evidence | Mapping decision |
|---|---|---|---|
| Gerbang Lebak Cawene | `/` | `src/app/page.tsx` renders `Dashboard` | Candidate ecosystem entrance. Existing dashboard is a general preview shell, not yet a dedicated isometric world. |
| Bale Pangawasa | No dedicated route | Dashboard shell exists; AINUN contracts and authorization guard exist, but no task/approval/activity API was found | Proposed Founder Command Center. Keep non-operational until trusted Founder/CEO/task/approval data contracts exist. |
| Pawiyatan Akademi | `/academic`; learning content at `/learn?module=academic` | Space catalog plus learning experience API | Map to Academic space and filtered learning catalog. Do not imply full classroom/teacher operations. |
| Faber Studio | `/faber`; learning content at `/learn?module=faber` | Space catalog plus learning experience API | Map to Faber Ludens preview and filtered experiences. No general project workspace API found. |
| Studio | `/studio`; learning content at `/learn?module=studio` | Space catalog plus learning experience API | Map to Studio preview and filtered learning experiences. No production timeline/export API found in inspected routes. |
| Perpustakaan | No dedicated route/API found | No library/document/archive route in inspected app API tree | Mark Preview / Not available; do not display fabricated document counts or recent files. |
| Paseban | No dedicated route/API found | No meeting/collaboration/handoff route in inspected app API tree | Mark Preview / Not available; do not show invented meetings or participants. |
| Kebon Pangaweruh | No dedicated route/API found | No research/experiment/prototype route in inspected app API tree | Mark Preview / Not available; do not show invented experiments or findings. |

Note: `/academic`, `/faber`, and `/studio` are generated from the module catalog in `src/app/[space]/page.tsx`. Their pages explicitly describe staged activation; they are registered preview destinations, not proof of complete operational modules.

## 3. Existing API contract inventory

| Endpoint | Method | Verified purpose | LIA usage |
|---|---|---|---|
| `/api/v1/health` | GET | Returns application, identity, data, and AINUN capability indicators | System capability panel only; not a task/activity feed or a complete uptime monitor. |
| `/api/v1/modules` | GET | Returns registered module spaces from the shared catalog | Build zone links and module availability labels from this response where practical. |
| `/api/v1/session` | GET | Verifies current session and may refresh session cookies | Determine authenticated/unauthenticated state; never infer Founder role from login alone. |
| `/api/v1/session` | POST | Supabase password sign-in; redirects on result | Existing sign-in flow; provider configuration and role authorization remain separate checks. |
| `/api/v1/session` | DELETE | Revokes token when possible and clears local session cookies | Sign-out. |
| `/api/v1/learning/experiences` | GET | Filters static learning experiences by module and query | Populate learning cards for Academic, Faber, and Studio. |
| `/api/v1/learning/progress` | GET | Lists progress for authenticated user | Personal learning progress only, subject to configured database and valid session. |
| `/api/v1/learning/progress` | PUT | Saves authenticated user's current step/completion | Personal learning progress only; requires database migration and authenticated user. |

All inspected API handlers use the shared versioned success/failure response envelope. The progress handlers fail closed when the session verifier is unavailable or the principal ID is not a UUID.

## 4. Trust and authority boundaries

- **Founder authority:** Founder remains the highest authority. A valid login session does not by itself prove Founder identity or grant Founder Desk access.
- **AINUN:** current AINUN source contains provider-neutral task/run/tool contracts and a fail-closed tool authorization guard. The health endpoint reports `contracts_only`. No live agent run, task queue, or approval repository/API was found in this inspected tree.
- **CEO approval:** the AINUN guard expects a trusted server-side approval record and checks CEO role, invocation match, and expiry. The browser must never manufacture or submit an approval record as proof.
- **Module ownership:** `src/data/ownership.ts` defines user, organization, and platform ownership checks. Module-owned records must remain within their owning module; cross-module access should use contracts.
- **Authorization:** the RBAC/ABAC policy evaluator denies by default and supports explicit deny precedence. A future Founder Desk endpoint must use a verified server-side principal and explicit policy; hiding a button is not authorization.
- **Identity provider:** session code is Supabase-backed. `/api/v1/health` can report provider configuration, but configuration is not equivalent to successful user sign-in or a verified Founder role.

## 5. Data available for the first LIA shell

**Can be sourced now:**
- Registered space identifiers, names, descriptions, links, and preview availability from the shared module catalog / `/api/v1/modules`.
- Learning experience title, summary, type, level, duration, objectives, and steps from `/api/v1/learning/experiences`.
- The signed-in user's learning progress from `/api/v1/learning/progress`, if identity and database are configured.
- System capability labels from `/api/v1/health`.
- Session authentication state from `/api/v1/session`.

**Not currently evidenced by an API in the inspected tree:**
- Founder identity/authority claims and Founder-specific permissions.
- AINUN agent presence, agent roster activity, real task queue, run history, and live execution state.
- CEO review queue, pending approvals, decision history, and audit timeline for the Founder Desk.
- Library document counts/recent documents, meetings/participants, research projects/experiment status.
- Studio project state, media render progress, timeline, export jobs, and published outputs.

Until these sources exist, display `Belum tersedia`, `Belum terhubung`, or `Tidak diketahui` as appropriate. Do not use static sample numbers that look live.

## 6. Suggested UI data binding

| UI region | Source | Empty / error behaviour |
|---|---|---|
| Zone cards | `/api/v1/modules` | Fall back to known static route labels only if clearly marked as preview; show unavailable if request fails. |
| Academic/Faber/Studio content | `/api/v1/learning/experiences?module=...` | Empty state: no learning experience available. Error state: content could not be loaded. |
| Personal learning status | `/api/v1/learning/progress` | Unauthenticated: invite user to sign in; 503: progress storage unavailable. |
| System capability strip | `/api/v1/health` | API error: status unknown; never retain a green/healthy state from stale data. |
| Founder Desk | Future protected endpoint required | Until implemented and authorized, show preview shell without live decision/task counts. |
| Agent / collaboration signals | Future trusted event/task API required | Show unavailable/unknown; do not infer from static agent roster. |

## 7. Integration gaps before implementation

1. Define a namespaced LIA experience route without colliding with existing `RouteOwner.LIA` ownership.
2. Decide whether the world shell is a new route inside RENAISSANCE or a replacement presentation for the current home; do not duplicate the underlying module systems.
3. Define the Founder principal/role claim and server-side policy for Founder Desk access. Keep Founder distinct from AINUN/CEO.
4. Define read-only task, approval, agent-run, and audit contracts backed by trusted server-side records before rendering operational activity.
5. Define source contracts for Library, Paseban, and Kebon Pangaweruh, or explicitly leave them preview-only until their workspaces exist.
6. Confirm module ownership and cross-module read permissions for each data source.
7. Define loading, stale, unavailable, unauthorized, and empty states for every panel.

## 8. Recommended implementation order

**Phase A — navigation shell:** world map and seven zone hit areas; map the four known destinations (Gerbang, Pawiyatan, Faber, Studio); mark the other three unavailable/preview. Keep text navigation accessible.

**Phase B — verified learning/system panels:** bind module catalog, learning catalog, current user's progress, and health capability indicators. Preserve API error semantics.

**Phase C — Founder Desk security and data:** only after Founder identity/role and policy are specified and server-side endpoints are available. Add tasks, approvals, audit, and agent run records from trusted sources.

**Phase D — remaining workspaces:** integrate Perpustakaan, Paseban, and Kebon Pangaweruh when their real route/data contracts are ready.

## 9. Acceptance criteria

- Every zone has an explicit route/state mapping; no invented operational status.
- Founder-only data is protected server-side, not merely hidden in the UI.
- AINUN is represented as CEO/coordination authority, never as Founder.
- Agent/task/approval activity is backed by trusted persisted records or clearly shown as unavailable.
- Learning content and progress are sourced from the existing APIs with correct auth/error states.
- The visual map is a navigation layer and does not create duplicate module data stores.
- Existing RENAISSANCE routes and APIs remain intact unless a separately approved implementation changes them.

## 10. Scope note

This checkpoint is repository inspection and data-contract mapping only. No source code, route, database schema, API, branch, or deployment in RENAISSANCE was modified. No merge or PR was created.