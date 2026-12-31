# 15 — LYCEUM | IX FABER LUDENS (LEBAK CAWENE WORLD)

**Experience ID:** `LIA`  
**Artifact:** Founder Home / Living Ecosystem UI-UX Blueprint  
**Status:** WORKING DESIGN PROPOSAL — not implementation approval  
**Repository:** `wildanarwani8-oss/LYCEUM-IX-V2`  
**Engineering repository:** `wildanarwani8-oss/RENAISSANCE`  
**Baseline inspected:** RENAISSANCE `rebuild/personal-edition-baseline`, Founder Dashboard Preview commit `178fefcb4bc5d0aefa3659de6101dbb298365d73`; LYCEUM-IX-V2 `main` commit `930ddc8bb3edb32e9a30a696a5f9387dadabde14`.

## 1. Purpose and identity

**LYCEUM | IX FABER LUDENS (LEBAK CAWENE WORLD)** is the living visual home experience for the Founder dashboard. Its experience ID is `LIA`.

It presents the LYCEUM ecosystem as an illustrated, navigable 2D isometric world. It is an organizational command experience, **not a game**. Buildings and areas are visual entry points to real workspaces, records, status, and decisions.

The name/experience ID `LIA` must be namespaced separately from the existing LIA experience pillar/route owner (Learning, Interaction & Interface). Do not overwrite or conflate the two identifiers.

## 2. Product boundaries

- The Lebak Cawene World is the Founder home experience inside RENAISSANCE, not a new standalone game or replacement application.
- RENAISSANCE remains the engineering/source-code repository.
- LYCEUM-IX-V2 remains the product, visual, architecture, decision, and roadmap blueprint/archive repository.
- Existing RENAISSANCE workspaces and capabilities remain accessible; the world is a visual navigation and status layer over them.
- ISTUD remains a separate project. Its Lebak Cawene visual language may inform this experience, but its game mechanics and implementation are not imported.
- No joystick, quest, XP, combat, player progression, or gameplay loop.
- No fake roster, fabricated activity, invented progress, or simulated live status presented as real.
- Founder retains highest authority. AINUN is CEO/coordination authority within approved scope and does not inherit Founder approval rights.

## 3. Experience principles

1. **Living but truthful:** roster presence, work states, progress, and alerts are derived from recorded system data. Unknown or stale information is explicitly marked.
2. **World as navigation:** buildings and zones open existing workspaces or detail panels; they do not duplicate domain data.
3. **Founder-first:** show what needs attention, what is moving, what is blocked, and what requires a Founder decision.
4. **Progressive disclosure:** overview first; details appear when a building, roster member, project, or alert is selected.
5. **Responsive:** desktop/tablet can show the full world; mobile uses a simplified navigable map and compact detail sheets.
6. **Accessible:** keyboard and screen-reader alternatives, textual labels, adequate contrast, reduced-motion support, and non-color-only status.
7. **Free-first and privacy-aware:** no paid services or silent external uploads are assumed by this design.

## 4. World map and workspace mapping

| World zone | Purpose on Founder Home | Primary detail on selection | Related capability |
|---|---|---|---|
| Gerbang Lebak Cawene | Ecosystem overview and entry | Ecosystem health, latest updates, alerts | Home / overview |
| Bale Pangawasa | Governance and command | Founder decisions, approvals, CEO coordination, audit trail | Command Center / AINUN |
| Pawiyatan Akademi | Learning and education | Learning projects, curriculum, lesson progress, education roster | Academic & Learning / LIA pillar |
| Faber Studio | Creative production | Creative projects, assets, scripts, animation, video and image jobs | Studio / VIA |
| Perpustakaan | Institutional knowledge | Blueprint, research, documents, sources, archive | Knowledge / MIA support |
| Paseban | Collaboration | Meetings, discussions, cross-team projects, handoffs | Collaboration |
| Kebon Pangaweruh | Research and experimentation | Research tracks, experiments, prototypes, findings | Faber Ludens / research |

Zone labels and mapping are a working design proposal. Before implementation, reconcile exact module names and routes with the current RENAISSANCE source and approved IX V2 blueprint.

## 5. Desktop wireframe (low fidelity)

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ LYCEUM | IX   LEBAK CAWENE WORLD · LIA       Search       Alerts   Founder  │
├───────────────┬──────────────────────────────────────────────┬───────────────┤
│ WORLD NAV     │                                              │ FOUNDER DESK  │
│               │            LIVING ISOMETRIC MAP              │               │
│ ◈ Overview    │                                              │ Needs decision│
│ ⌂ Gerbang     │       [Pawiyatan]       [Perpustakaan]       │ • Approval A  │
│ ♜ Pangawasa   │                                              │ • Review B    │
│ ▦ Pawiyatan   │ [Kebon]     [Alun / Plaza]   [Faber Studio]  │               │
│ ▤ Library     │                                              │ Ecosystem     │
│ ◉ Paseban     │             [Gerbang]       [Paseban]        │ status        │
│ ✧ Kebon       │                                              │ • Work state  │
│               │   Roster figures appear only when supported  │ • Blockers    │
│               │   by current activity / presence records.    │ • Latest      │
├───────────────┴──────────────────────────────────────────────┴───────────────┤
│ ACTIVITY STRIP: Recent verified events · Active work · Blockers · Reviews    │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Desktop layout behaviour

- **Top bar:** LYCEUM identity, current world name, global search, alerts, and Founder profile.
- **World navigation:** persistent zone list; selecting an item focuses the corresponding map region and opens its workspace/detail.
- **World canvas:** central isometric scene with clear building hit areas and a visible selected state.
- **Founder Desk:** contextual panel. Default state prioritizes pending decisions, blocked work, and high-level ecosystem health.
- **Activity strip:** chronological verified events; each event links to its source task, project, or record.

## 6. Mobile wireframe (low fidelity)

```text
┌──────────────────────────────┐
│ LYCEUM IX        Alerts  Me  │
│ LEBAK CAWENE WORLD · LIA     │
├──────────────────────────────┤
│ FOUNDER PRIORITIES           │
│ [2 approvals] [1 blocker]    │
├──────────────────────────────┤
│                              │
│       COMPACT WORLD MAP      │
│                              │
│ [Pawiyatan] [Perpustakaan]   │
│                              │
│ [Kebon] [Gerbang] [Studio]   │
│                              │
│        [Paseban]             │
│                              │
├──────────────────────────────┤
│ SELECTED AREA                │
│ Bale Pangawasa               │
│ 2 approvals · 1 review       │
│ [Open Command Center]        │
├──────────────────────────────┤
│ World   Activity   Work   Me │
└──────────────────────────────┘
```

### Mobile layout behaviour

- Keep a compact map with large touch targets; avoid making the user pan/zoom to discover core areas.
- Selecting a zone opens a bottom sheet with status, summary, and one primary workspace action.
- Founder priorities remain above or immediately accessible from the map.
- Provide a text-list alternative to the world map for accessibility and low-performance devices.

## 7. Roster and activity model

Characters/avatars represent actual roster members or agents only when their identity and assignment are available from trusted records. A character's displayed activity must map to a task, project, run, or verified presence record.

Suggested display states (labels are provisional):
- `Working`: an active task/run is recorded.
- `Review`: an output awaits review.
- `Waiting`: a dependency or external response is pending.
- `Blocked`: a recorded blocker exists.
- `Idle`: no active assignment is recorded.
- `Unknown / stale`: source data is unavailable or too old; do not infer activity.

Each roster detail should expose identity, current assignment, source record, last update time, state, progress (only if measured), and next safe action. Do not infer a human's physical location or presence from a task state.

## 8. Interaction and detail panels

| Selected object | Detail panel content | Primary action |
|---|---|---|
| Building / zone | Purpose, current status, linked projects, recent events | Open workspace |
| Roster member / agent | Role, assigned work, status, latest verified update | Open task or profile |
| Project / work marker | Objective, owner, progress evidence, blockers, artifacts | Open project |
| Alert / decision marker | Requester, exact action, context, risk, evidence | Review / approve / reject as authorized |
| Activity event | Actor, event type, timestamp, source record | Open source |

Approval actions must use the existing authorization and audit contracts. A visual click must never itself imply approval or grant permissions.

## 9. Visual direction

Use the existing **Renaissance Cosmic Intelligence** system:
- Midnight Blue as the primary canvas and navigation foundation.
- Imperial Gold for focus, active selection, and key emphasis.
- Cosmic neutrals for panels, surfaces, borders, and readable secondary text.
- Semantic colors for success, warning, danger, and information, always paired with labels/icons.

World art direction: 2D isometric, Roman + Pajajaran architectural language, layered gardens/courtyards, warm institutional atmosphere, restrained motion. The world map is an interface illustration, not a playable simulation.

Exact HEX values, typography, logo placement, building geometry, and final art assets remain subject to approved references and visual QA. Do not invent or replace official identity assets.

## 10. Data and system integration requirements

The UI should consume read-only projections from authoritative module APIs/contracts:
- roster identity and role registry;
- task/run lifecycle and assignment;
- project and artifact records;
- approval queue and audit history;
- notification/event feed;
- timestamp and data freshness metadata.

Every visible dynamic element should have a source field and freshness rule. Show loading, empty, unavailable, stale, offline, and permission-denied states explicitly. The world visualization must not become a second source of truth.

## 11. Accessibility, performance, and responsive acceptance

- All buildings and map objects have keyboard-focusable semantic equivalents.
- Provide a text navigation/list view independent of map imagery.
- Maintain readable contrast and visible focus/selected states.
- Respect reduced-motion preferences; no mandatory ambient animation.
- Lazy-load decorative art and keep a low-bandwidth fallback.
- Mobile touch targets must be comfortably usable.
- Map selection and detail panels must remain usable without hover.
- Do not make color or character animation the only indicator of status.

## 12. Delivery sequence

1. **RUI-03A — Wireframe review:** Founder confirms zone labels, layout hierarchy, and mobile behaviour.
2. **RUI-03B — Visual reference board:** gather/confirm approved architecture, logo, palette, and map-art references.
3. **RUI-04 — Data contract mapping:** map each status/roster marker to verified RENAISSANCE API/domain sources.
4. **RUI-05 — Prototype specification:** define component states, navigation, responsive breakpoints, and acceptance tests.
5. **RUI-06 — Implementation proposal:** identify exact RENAISSANCE files/branch and migration approach. Requires explicit implementation scope approval.
6. **Visual QA:** inspect rendered desktop and mobile screenshots; structural code review alone is not visual QA.

## 13. Evidence and limitations

- RENAISSANCE `src/app/dashboard.tsx` contains a sidebar, welcome banner, three space cards, foundation status, and live health API read.
- RENAISSANCE `preview/founder-dashboard/index.html` contains a Founder-oriented preview with five workspace cards, theme/mode/language controls, and local preference persistence. Workspace navigation currently swaps preview panels; it is not proof of fully implemented workspaces or live ecosystem activity.
- RENAISSANCE branches inspected are divergent. Do not merge their contents blindly.
- No rendered screenshot audit was completed as part of this blueprint.
- No RENAISSANCE source code, branch, or runtime was modified by this design artifact.

## 14. Decision register

| Decision | Status |
|---|---|
| Experience name: LYCEUM | IX FABER LUDENS (LEBAK CAWENE WORLD) | AGREED |
| Experience ID: `LIA` (namespaced to avoid collision with LIA pillar) | AGREED |
| Founder Home is a living organizational dashboard, not a game | AGREED |
| RENAISSANCE is engineering source; IX V2 is blueprint/archive source | AGREED |
| 2D isometric Roman + Pajajaran direction | WORKING PROPOSAL |
| Seven mapped zones and labels | WORKING PROPOSAL |
| Desktop/mobile layout | WORKING PROPOSAL |
| Roster animation and live data wiring | PROPOSED / NOT VERIFIED |
| Exact visual tokens and final map artwork | NOT VERIFIED |
| Implementation in RENAISSANCE | NOT STARTED / requires scoped approval |

## 15. Change log

- 2027-01-01 — Initial working blueprint prepared from repository inspection and the Founder-approved product direction. No application code changed.
