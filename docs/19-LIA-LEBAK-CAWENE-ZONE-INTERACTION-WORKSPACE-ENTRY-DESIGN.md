# 19 — LIA Lebak Cawene · Zone Interaction & Workspace Entry Design

**Checkpoint:** CP-RUI-06  
**Date:** 2027-01-01  
**Status:** INTERACTION DESIGN — design approved for planning; implementation remains separate  
**Archive:** `wildanarwani8-oss/LYCEUM-IX-V2`  
**Depends on:** CP-RUI-03A, CP-RUI-03B, CP-RUI-04, CP-RUI-05

## 1. Purpose

Define what happens when the Founder selects a building or zone in the LIA Lebak Cawene world: what information appears, which action is offered, how workspace entry works, and how the user returns to the world.

The world remains a **navigation and orientation interface**, not a game and not a second copy of each workspace. Workspace content and records remain owned by their existing modules.

## 2. Standard zone interaction

Every zone follows one consistent interaction pattern:

1. **Discover** — building has a visible name and a text-navigation equivalent.
2. **Select** — click, tap, or keyboard activation selects the building and opens its detail surface.
3. **Understand** — detail surface explains the zone's purpose, current verified availability, and destination.
4. **Enter** — one clear primary action opens the verified workspace route, if one exists and is accessible.
5. **Return** — workspace breadcrumb returns to Gerbang Lebak Cawene; browser/system Back also works.

Selection is not the same as entering. Selecting a building must not unexpectedly navigate away.

### Detail surface content

- Zone name and short purpose.
- Availability label: Available, Preview, Unavailable, Restricted, or Unknown.
- One or two lines explaining what the workspace is for.
- Verified destination label, where available.
- Primary action: **Masuk Workspace** when an eligible destination exists; otherwise **Lihat Informasi** / **Belum Tersedia**.
- Secondary action: **Kembali ke Gerbang**.
- Optional verified summary only when a real module API provides it. Hide the summary region when no supported data source exists.

Do not display fictional activity, counts, status indicators, agent avatars, document previews, meeting participants, research results, or progress.

## 3. Zone-by-zone entry contract

| Zone | Detail panel purpose | Primary action | Destination / behaviour | Data allowed in first shell |
|---|---|---|---|---|
| Gerbang Lebak Cawene | Welcome and ecosystem orientation | **Buka Peta Dunia** / remain at Gerbang | `/` | Registered module links and verified capability labels only. |
| Bale Pangawasa | Explain Founder stewardship, decisions, and oversight | **Founder Desk belum terhubung** (informational, not an active entry) | No verified route; protected future workspace | No task, approval, audit, or agent data until trusted protected endpoints and Founder authorization exist. |
| Pawiyatan Akademi | Explain academic learning and education workspace | **Masuk Pawiyatan** | `/academic`; learning catalogue may use `/learn?module=academic` | Module catalogue and learning experiences; personal progress only from the authenticated progress API. |
| Faber Studio | Explain creative workspace and its relation to production | **Masuk Faber** | `/faber` | Registered module metadata and verified learning experiences. No invented project/render counts. |
| Perpustakaan | Explain knowledge, documents, and archive purpose | **Perpustakaan belum tersedia** | No verified route | No document list, recent files, storage totals, or search results. |
| Paseban | Explain meetings, collaboration, and handoffs | **Paseban belum tersedia** | No verified route | No meeting calendar, participant list, handoff queue, or activity feed. |
| Kebon Pangaweruh | Explain research, experiments, and prototypes | **Kebon Pangaweruh belum tersedia** | No verified route | No research cards, experiment progress, findings, or prototype counts. |

### Nested Studio destination

The existing `/studio` route remains a workspace destination associated with Faber Studio, not an eighth primary zone. It may be linked from the Faber workspace when the current module catalogue confirms it. Its detail copy must distinguish Faber's general space from Studio's registered preview destination; do not imply a functioning timeline, animation renderer, or export pipeline without evidence.

## 4. Desktop panel behaviour

- Selecting a building highlights it with a restrained gold ground marker / outline and opens a right-side detail panel.
- The panel must not cover the building's only identifying feature or block navigation to other zones.
- Selecting another building replaces the panel content; do not stack multiple panels.
- Clicking outside the panel closes it and clears transient selection only when this does not conflict with the active route.
- Entering a workspace navigates to its route and closes the map panel.
- The current zone is reflected in the navigation rail and page heading.
- Keep the map and persistent text navigation usable when the panel is open.

## 5. Mobile panel behaviour

- Tap a building to open a bottom sheet with the same content and action hierarchy as desktop.
- The sheet has a clear close control and supports swipe-down dismissal as an enhancement, not the only dismissal method.
- The map remains visible enough to preserve spatial context; the user can close the sheet and select another building.
- Primary and secondary actions use comfortable touch targets (minimum 44 × 44 CSS px).
- If the screen is too narrow or the map too dense, the zone list is the equivalent entry point and must provide the same details.
- Browser/system Back closes an open detail sheet before leaving the current route, where the platform navigation model permits.

## 6. Workspace entry and return

### Entry

- Only zones with verified destinations expose an active **Masuk Workspace** action.
- Use normal internal navigation to the destination; preserve direct-link and refresh behaviour.
- Do not require the user to pass through a simulated loading scene or animation.
- If the destination requires authentication, use the existing sign-in flow. Authentication does not establish Founder authority.
- If access is denied, show a clear access-denied state without leaking protected data.
- If route availability cannot be verified, disable entry and show Unknown / unavailable rather than silently opening a stale route.

### Return

- Workspace header includes a breadcrumb: `Gerbang Lebak Cawene / [Zone] / [Workspace]`.
- Selecting Gerbang returns to `/`.
- Browser/system Back follows normal navigation history.
- A safe internal `returnTo` may be used where necessary; reject external or malformed destinations.
- Returning from a workspace restores the map context and selected zone when feasible, but must not persist stale availability or sensitive panel content.

## 7. Data and authority rules

- The shared module catalogue is the source for registered module names, routes, descriptions, and preview availability where supported.
- Learning experiences are sourced from `/api/v1/learning/experiences`; personal progress is sourced from `/api/v1/learning/progress` only under its documented authentication/database constraints.
- System capability information comes from `/api/v1/health` and must not be presented as live agent activity or complete uptime.
- Session state comes from `/api/v1/session`; authenticated status alone never grants Founder Desk access.
- Founder-only information requires a trusted server-side Founder principal/claim and explicit authorization policy.
- AINUN is CEO / coordination authority within approved scope, not Founder.
- The UI cannot create, approve, or simulate a trusted approval record.
- Module-owned data remains in its owning workspace. The LIA shell reads only the contracts it is authorized to consume.

## 8. Empty, error, and restricted states

| Condition | Message direction | Available action |
|---|---|---|
| Preview | "Ruang ini masih dalam tahap persiapan." | Kembali ke Gerbang |
| Unavailable | "Workspace ini belum tersedia." | Kembali ke Gerbang |
| Unknown / stale | "Status workspace belum dapat diverifikasi." | Coba lagi / Kembali |
| Loading | Neutral loading state without assumed status | Wait; cancel/back if appropriate |
| No learning content | "Belum ada materi yang tersedia." | Return to zone |
| Session required | "Masuk diperlukan untuk membuka bagian ini." | Existing sign-in action |
| Access denied | "Akses ke ruang ini tidak tersedia untuk akun ini." | Return to Gerbang |
| Service error | "Workspace gagal dimuat. Coba lagi." | Retry / Return |

Messages must be factual and not reveal the existence or contents of protected records.

## 9. Visual and interaction consistency

- Use the approved Gerbang architectural reference as the visual family: warm pale stone, classical proportions, blue banners, restrained gold, and dignified academy character.
- Give each building a distinct functional silhouette; do not copy the gate facade onto every zone.
- Detail panels use the existing Midnight Blue / Imperial Gold design direction and readable ivory typography.
- Use icons as secondary cues only; zone names and actions remain explicit text.
- Avoid game-like quest markers, XP, floating rewards, or exaggerated glowing outlines.
- Respect reduced-motion settings; any selection transition is short and optional.

## 10. Acceptance criteria

- Selecting a building opens a useful detail surface without immediately navigating.
- Every primary zone has a clear purpose, honest availability, and safe action.
- Only verified routes offer active workspace entry.
- Faber Studio can link to the existing nested `/studio` destination without creating an eighth zone.
- Desktop and mobile provide equivalent information and actions.
- Workspace breadcrumbs, browser/system Back, and return-to-Gate behave predictably.
- No unsupported live metrics, activity, documents, meetings, research records, or agent presence are displayed.
- Founder access remains server-authorized; UI selection cannot grant authority.
- Existing module routes, ownership, and data stores remain authoritative.

## 11. Scope and evidence

This checkpoint defines interaction and workspace-entry behaviour from the route/data constraints in CP-RUI-04 and navigation architecture in CP-RUI-05. It does not claim that these panels or routes have been implemented. No RENAISSANCE source code, API, database, or deployment is changed by this design artifact.
