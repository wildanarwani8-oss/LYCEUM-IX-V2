# 18 — LIA Lebak Cawene · World Navigation Architecture

**Checkpoint:** CP-RUI-05  
**Date:** 2027-01-01  
**Status:** DESIGN / ARCHITECTURE — implementation not authorized by this artifact  
**Source repository:** `RENAISSANCE`, inspected ref `feature/founder-dashboard-preview`  
**Archive repository:** `LYCEUM-IX-V2`  
**Depends on:** CP-RUI-03A, CP-RUI-03B, CP-RUI-04

## 1. Decision

The Lebak Cawene world is the **visual navigation shell** for the RENAISSANCE ecosystem. It must route users into existing workspaces rather than reproduce their data, task systems, or module logic.

The world contains **seven primary zones**. The existing `/studio` destination is treated as a workspace destination within the Faber Studio zone, not as an eighth world zone. This preserves the seven-zone map while retaining the existing route.

The experience identifier `LIA` must be namespaced (for example, `experienceId: "LIA"`) and must not reuse or overwrite the existing `RouteOwner.LIA` enum/value.

## 2. Navigation model

Use three coordinated navigation surfaces:

1. **World map:** primary spatial navigation. Each zone is a semantic, keyboard-accessible destination.
2. **Persistent navigation rail / menu:** conventional route list for fast access, screen readers, and users who do not use the map.
3. **Workspace header and breadcrumbs:** identify current zone, workspace, and return path after entering a destination.

The world map is not a game scene. No joystick, movement simulation, quests, XP, combat, or gameplay state.

### Navigation hierarchy

```text
LIA World
├── Gerbang Lebak Cawene        /
├── Bale Pangawasa              proposed; protected Founder area
├── Pawiyatan Akademi           /academic
├── Faber Studio                /faber
│   └── Studio workspace        /studio
├── Perpustakaan                preview / route not available
├── Paseban                     preview / route not available
└── Kebon Pangaweruh            preview / route not available
```

## 3. Zone route and state contract

| Zone | Destination | Initial state | Navigation behaviour |
|---|---|---|---|
| Gerbang Lebak Cawene | `/` | Existing dashboard route | Default world entrance; selecting it returns to the map/home. |
| Bale Pangawasa | No verified route | Protected preview | Show an explanation that Founder Command Center is not yet connected. Do not expose task, approval, audit, or agent counts. |
| Pawiyatan Akademi | `/academic` | Registered preview destination | Open the existing Academic space. Learning content may continue through `/learn?module=academic`. |
| Faber Studio | `/faber` | Registered preview destination | Open the existing Faber space. |
| Studio workspace | `/studio` | Registered preview destination under Faber Studio | Open existing Studio space; label it as a workspace destination, not a separate world zone. Learning experiences may use `/learn?module=studio`. |
| Perpustakaan | No verified route | Unavailable preview | Explain that the library workspace is not connected; do not show fake files or document totals. |
| Paseban | No verified route | Unavailable preview | Explain that meetings and collaboration are not connected; do not show fake meetings or participants. |
| Kebon Pangaweruh | No verified route | Unavailable preview | Explain that research and experiments are not connected; do not show fake projects or findings. |

The zone list is seven primary zones; the Studio row above documents a nested destination under Faber Studio for route compatibility.

### Route registry shape (proposal)

```ts
type ZoneAvailability = "available" | "preview" | "unavailable" | "restricted";

type WorldZone = {
  id: string;
  label: string;
  parentId?: string;
  href?: string;
  availability: ZoneAvailability;
  requiredCapability?: string;
};

type LIAWorldNavigation = {
  experienceId: "LIA";
  zones: WorldZone[];
};
```

The registry is presentation/navigation metadata only. It is not a substitute for server-side authorization or each module's own source of truth. Route destinations should be drawn from the existing module catalog where available; do not hard-code an operational status that contradicts the API.

## 4. Desktop interaction

- Display the isometric courtyard as the main canvas, with all seven primary zones visually discoverable.
- Hover or keyboard focus reveals a short zone name and availability label. Hover must not be the only way to discover a destination.
- Click/Enter on an available zone navigates to its verified route.
- Selecting a preview/unavailable zone opens a compact information panel with: zone name, current availability, what is not connected, and a return-to-world action. It must not imitate a functioning workspace.
- The selected zone is reflected in the navigation rail and page title.
- Persistent rail entries remain available when the world canvas is hidden or reduced.
- The Bale Pangawasa entry may show a restricted label, but access must be enforced by a protected server route/API, not by UI visibility.

## 5. Mobile interaction

- Keep the same zone hierarchy and route destinations, but use a responsive map crop / scrollable map viewport rather than shrinking the full desktop scene until labels become unreadable.
- Provide a persistent, conventional zone list or bottom navigation as an alternative to map hit targets.
- Tap a zone to open a bottom sheet or detail panel; tap the primary action to navigate.
- Ensure hit targets are at least 44 × 44 CSS px, with sufficient spacing and readable labels.
- Preserve browser/system back behaviour. Do not trap users inside the map or detail panel.
- Avoid requiring precision gestures, drag-to-move, or joystick controls.

## 6. Navigation state and history

Recommended client state:

- `selectedZoneId`: currently highlighted zone in the map.
- `activeRoute`: current URL / route-derived workspace.
- `detailPanelOpen`: whether a zone detail panel is open.
- `returnTo`: safe internal route used for breadcrumbs/back navigation.

Rules:

1. The URL is the source of truth for the active workspace. Derive selected zone from the route on initial load and browser history changes.
2. Selecting an available zone updates the URL through normal navigation; it must support direct links, refresh, and browser back/forward.
3. Opening a preview detail panel does not change the URL unless a dedicated preview route is later introduced.
4. A workspace breadcrumb returns to the world entrance `/` or the previous valid internal route.
5. Only allow internal return destinations; never trust an arbitrary external `returnTo` value.
6. Unknown routes show a standard not-found state with a return-to-world action.
7. If a destination becomes unavailable after the page loads, show the latest unavailable/error state and provide a safe return path.

## 7. Access, identity, and trust

- A successful session means authenticated, not automatically Founder.
- Founder identity and Founder Desk access must be verified server-side with an explicit trusted principal/claim and policy.
- Founder remains the highest authority. AINUN is CEO/coordination authority within approved scope and must never be represented as Founder.
- If the user is unauthenticated, show the existing sign-in path where the destination requires it.
- If authenticated but unauthorized, show an access-denied state without leaking protected task or approval metadata.
- If the role/capability cannot be verified, fail closed and show access status as unknown/restricted.
- Do not place approval tokens, authority decisions, or trusted policy proofs in client-controlled navigation state.

## 8. Loading, error, and availability states

Every zone and workspace must support these distinct states:

| State | UI treatment |
|---|---|
| Loading | Neutral skeleton/placeholder; do not show stale green status as current. |
| Available | Enable route action and show only verified capability labels. |
| Preview | Label clearly as preview; explain the destination is staged or incomplete. |
| Unavailable | Disable navigation action or open an explanatory panel; show no fabricated data. |
| Restricted | Explain that access is restricted without revealing protected data. |
| Unknown / stale | State that availability could not be verified; do not infer from cached state. |
| Error | Provide retry where appropriate and a safe route back to Gerbang. |

For system health, use the existing health endpoint only for its documented capability indicators. It is not a real-time agent presence or task feed.

## 9. Accessibility and visual behaviour

- Each zone must have an accessible text label and semantic link/button equivalent.
- Keyboard order must follow a predictable spatial/zone order; visible focus indication is required.
- Provide text alternatives for the isometric map and do not encode availability by colour alone.
- Respect reduced-motion preferences. Avoid parallax or animated camera travel that can disorient.
- Maintain sufficient contrast for Midnight Blue / Imperial Gold text and controls; test actual rendered combinations before sign-off.
- Keep labels legible at mobile sizes. If the map is visually dense, move secondary labels to the detail panel rather than shrinking text.
- Decorative architecture must not intercept pointer or keyboard events intended for zone controls.

## 10. Deep links and route ownership

| Concern | Contract |
|---|---|
| Experience identity | `LIA` is an experience ID, namespaced separately from `RouteOwner.LIA`. |
| Existing route ownership | Preserve existing route-owner semantics and module ownership. |
| Deep links | `/`, `/academic`, `/faber`, and `/studio` remain directly addressable. |
| Learning links | Keep current `/learn?module=...` query semantics. |
| Future zones | Add dedicated routes only after route and data contracts are approved and implemented. |
| Cross-workspace links | Use internal links and explicit module contracts; do not duplicate module records in the world shell. |

## 11. Implementation sequence

**N-1 — Shell and route resolver:** implement the world shell, zone registry, route-to-zone selection, persistent text navigation, and responsive map presentation.

**N-2 — Existing destinations:** connect Gerbang, Academic, Faber, and Studio to their verified routes. Bind availability from the module catalog where supported.

**N-3 — Honest preview states:** add clear explanatory panels for Bale Pangawasa, Perpustakaan, Paseban, and Kebon Pangaweruh until their routes and trusted data contracts exist.

**N-4 — Founder access gate:** only after Founder identity, authorization policy, and protected server endpoints are verified. Do not simulate live Founder Desk functionality.

**N-5 — QA:** test direct links, refresh, back/forward, keyboard-only navigation, screen reader labels, mobile viewport, unavailable/error states, and authorization boundaries.

## 12. Acceptance criteria

- The map contains seven primary zones and does not turn Studio into an eighth zone.
- Each zone has a clear route or honest preview/unavailable state.
- The four existing destinations remain reachable by direct URL.
- World navigation does not duplicate module data or business logic.
- The active route, selected zone, breadcrumbs, and browser history stay consistent.
- Mobile users can navigate without joystick, precision gestures, or unreadable miniature map labels.
- Every zone is operable by keyboard and has an accessible text equivalent.
- Founder-only data remains protected server-side; UI state cannot grant access.
- No fake agent presence, task totals, approvals, files, meetings, research progress, or health claims appear.
- Existing route-owner semantics remain intact and the LIA experience ID is separately namespaced.

## 13. Scope and evidence

This is a navigation architecture proposal based on CP-RUI-04 repository inspection. It does not assert that the world map, new routes, protected Founder Desk, or the three unavailable workspaces are implemented. No RENAISSANCE source code, API, database, route, or deployment is changed by this checkpoint.
