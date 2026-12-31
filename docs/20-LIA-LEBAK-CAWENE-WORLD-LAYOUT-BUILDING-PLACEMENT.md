# 20 — LIA Lebak Cawene · World Layout & Building Placement

**Checkpoint:** CP-RUI-07  
**Date:** 2027-01-01  
**Status:** SPATIAL DESIGN — layout proposal ready for Founder review; no implementation  
**Archive:** `wildanarwani8-oss/LYCEUM-IX-V2`  
**Depends on:** CP-RUI-03A, CP-RUI-03B, CP-RUI-04, CP-RUI-05, CP-RUI-06

## 1. Purpose and spatial decision

Define a coherent seven-zone campus plan that can be translated into a responsive 2D isometric navigation scene.

The campus is organized around a **single ceremonial arrival axis**:
**Gerbang Lebak Cawene → central courtyard / Alun-alun Tengah → Bale Pangawasa**.

The gate is the southern/front entrance. The central courtyard is the shared orientation space. Bale Pangawasa sits at the far end of the main axis as the institutional anchor, while the five other functional buildings occupy distinct side positions around the courtyard.

The Alun-alun Tengah is a shared open space, **not an eighth zone or workspace**.

## 2. Recommended site plan

Use a north-up planning convention for the diagram only. The final isometric camera may rotate the composition for visual balance, but the relative relationships and main arrival axis must remain clear.

```text
                              NORTH
                                ↑

       [ PAWIYATAN AKADEMI ]       [ PERPUSTAKAAN ]
          learning hall              knowledge house
                  \                    /
                   \                  /
       [ KEBON PANGAWERUH ] — CENTRAL — [ FABER STUDIO ]
          research garden     COURTYARD    creative atelier
                                |
                         [ BALE PANGAWASA ]
                          Founder / governance
                                |
                         ALUN-ALUN TENGAH
                       shared arrival plaza
                                |
                      [ GERBANG LEBAK CAWENE ]
                         monumental entrance
                                ↓
                              SOUTH
```

**Paseban placement:** place the open Paseban pavilion on the south-west side of the central courtyard, between the arrival plaza and Kebon/Pawiyatan path. It should be visually accessible from the main courtyard without obstructing the gate-to-Bale axis.

This arrangement keeps the seven primary zones distinct:
1. Gerbang Lebak Cawene — south/front.
2. Bale Pangawasa — central/north end of the ceremonial axis.
3. Pawiyatan Akademi — north-west.
4. Perpustakaan — north-east.
5. Faber Studio — east.
6. Paseban — south-west / courtyard edge.
7. Kebon Pangaweruh — west.

## 3. Placement rationale

| Zone | Relative placement | Reason |
|---|---|---|
| Gerbang Lebak Cawene | South / foreground, centered | Main arrival, first visual landmark, clear entry point. |
| Bale Pangawasa | North of the central plaza, on the main axis | Institutional anchor; easy to find without making it visually overpowering. |
| Pawiyatan Akademi | North-west | Calm learning precinct; close to the garden and library. |
| Perpustakaan | North-east | Quiet knowledge precinct; paired spatially with Pawiyatan but remains its own building. |
| Faber Studio | East | Creative production zone with room for side annexes and service access. |
| Paseban | South-west edge of central courtyard | Public collaboration pavilion, accessible from the gate and all zones. |
| Kebon Pangaweruh | West | Research garden, botanical beds, water and outdoor experiment areas. |

## 4. Main axis and circulation

### Ceremonial axis

- A broad, readable paved route connects the gate to the central courtyard and Bale Pangawasa.
- The axis must remain visually open; do not place trees, banners, statues, or interface overlays over its central line.
- The gate's broad staircase is an architectural arrival feature. In the isometric world, translate it into a clear navigable threshold rather than a long corridor that consumes the map.
- The axis terminates in a small forecourt before Bale Pangawasa, allowing the building to read as an institutional destination.

### Secondary paths

- A continuous loop path connects Pawiyatan, Perpustakaan, Faber Studio, Paseban, and Kebon Pangaweruh around the central courtyard.
- Short radial paths connect each building to the courtyard.
- Use paving changes, low walls, planted borders, and lamps to indicate paths without adding maze-like complexity.
- All seven zones must be reachable without crossing through a building or relying on hidden passages.
- Provide at least two clear route options from the central courtyard so the map does not feel like a single narrow corridor.

### Arrival plaza and courtyard

- The Alun-alun Tengah is a shared orientation plaza between the gate and the main campus.
- The central courtyard is the spatial heart, with a restrained focal feature such as a low fountain, patterned paving, or a modest garden medallion.
- Do not place the official LYCEUM emblem on every building. The official logo belongs at the primary dashboard identity point; architectural use should be limited to the approved gate emblem treatment.

## 5. Architectural hierarchy

The campus must feel like one institution, with different building functions expressed through massing and details.

| Building | Silhouette / massing | Signature details |
|---|---|---|
| Gerbang Lebak Cawene | Monumental symmetrical facade, twin domes, central pediment | Broad stairs, central official emblem, blue banners, pale stone and gold trim. |
| Bale Pangawasa | Formal central hall with pendopo-inspired front and layered roof | Strong central portico, timber columns, controlled gold accents, deliberative forecourt. |
| Pawiyatan Akademi | Long academic hall with readable portico and veranda | Repeated columns, shaded learning terrace, small study garden. |
| Perpustakaan | More enclosed, quiet building with balanced wings | Warm window light, book/archive motifs used subtly, reading garden. |
| Faber Studio | Broad workshop / atelier with side annex | Taller studio windows, covered work yard, warm interior light. |
| Paseban | Open pavilion, lighter and lower than other buildings | Open columns, shaded seating, meeting terrace. |
| Kebon Pangaweruh | Garden precinct rather than one dominant building | Research beds, botanical paths, water feature, small observation shelter. |

The supplied Gerbang reference defines the shared material and visual language: warm pale stone, classical proportions, arches and columns, midnight-blue banners, restrained imperial gold, and a subtle cosmic atmosphere. Other buildings must belong to this family without becoming copies of the gate.

## 6. Isometric composition and depth

- Use a fixed 2D isometric / three-quarter overview, with consistent scale, light direction, and ground plane.
- Keep the gate in the lower foreground and Bale Pangawasa near the upper end of the main axis, creating readable depth.
- Place the two northern academic buildings at similar depth; use their different silhouettes to avoid visual merging.
- Keep Faber Studio and Kebon Pangaweruh offset laterally so the east/west campus wings remain balanced.
- Paseban should be low and open, so it does not obscure the central plaza or the buildings behind it.
- Use foreground trees and low walls sparingly; never cover building labels or interactive hit areas.
- Avoid excessive perspective distortion: building fronts must remain identifiable and tappable.

## 7. Navigation hit areas and label placement

- Each of the seven zones has one generous, non-overlapping semantic hit area.
- Hit areas may include the building footprint and a small clear forecourt, but must not include paths that lead to another building.
- Labels sit above or beside the corresponding building, not over intricate facade details.
- On desktop, labels may appear on hover/focus and persist for the selected zone.
- On mobile, show compact labels or numbered-independent text tags; never rely on hover.
- The text navigation list remains a complete alternative to map selection.
- Alun-alun Tengah is a non-interactive shared landmark unless a future approved feature gives it a real destination.

## 8. Responsive layout

### Desktop / tablet

- Show the full campus map where viewport size allows.
- Reserve a stable area for dashboard header and contextual detail panel; map content must not be hidden beneath them.
- If the detail panel opens, preserve access to the selected building and the rest of the map.
- At medium widths, reduce decorative detail before reducing hit-area size or label readability.

### Mobile

- Do not shrink the entire desktop map into a tiny image.
- Use a carefully framed map viewport with the gate and central courtyard visible by default.
- Provide a persistent seven-zone text list / compact navigation as an equivalent path to every building.
- A selected zone opens the CP-RUI-06 bottom sheet.
- Allow simple pan only if required; do not require zooming or precision gestures to access zones.
- The dashboard logo remains an image asset and scales proportionally; it must not be replaced with a text-only brand label.

## 9. Map layers and asset preparation

Recommended scene layers:
1. Sky / distant backdrop and far tree line.
2. Terrain, campus ground plane, and distant garden masses.
3. Rear buildings: Pawiyatan and Perpustakaan.
4. Mid-campus buildings: Bale, Faber Studio, and the Kebon research structures.
5. Foreground structures: Paseban and Gerbang.
6. Paths, plazas, garden beds, water, stairs, lamps, and low walls.
7. Zone hit areas, labels, selection outlines, and verified availability indicators.
8. Dashboard chrome: official logo, navigation, detail panel, and any source-backed Founder information.

The logo file and architectural image references must be stored as controlled assets before production integration. Do not claim a reference image is committed as a binary asset unless the repository contains and verifies that exact file.

## 10. Spatial constraints and usability checks

- Maintain clear separation between the seven building silhouettes.
- Preserve a readable central arrival axis from the gate to Bale Pangawasa.
- Keep enough open courtyard around each building for labels and touch targets.
- Avoid path intersections directly on top of building hit areas.
- Do not let large decorative trees, banners, or foreground objects occlude the gate emblem or building entrances.
- Check the composition at the intended desktop viewport and a narrow Android viewport.
- Use a text navigation alternative if the map is too dense or the device is low-performance.
- Ensure visual availability states do not imply operational status that is not backed by the route/data contracts.

## 11. Acceptance criteria

- Exactly seven primary zones are represented.
- Alun-alun Tengah is a shared courtyard/plaza, not an eighth zone.
- Gerbang is the southern/front arrival landmark.
- Bale Pangawasa anchors the north end of the central ceremonial axis.
- The other five zones have distinct positions and functional silhouettes.
- A continuous, legible path network connects all seven zones.
- No building blocks the main axis or another zone's hit area.
- The layout is understandable in the 2D isometric overview and remains navigable on Android.
- Every zone has an equivalent text navigation entry.
- The approved gate reference and official logo usage rules remain intact.
- No RENAISSANCE route, API, database, or application code is changed by this design checkpoint.

## 12. Scope and next step

This is a spatial layout proposal for Founder review and later visual prototyping. It does not assert that a finished map asset or implemented world scene exists.

**Next checkpoint (CP-RUI-08):** translate this site plan into a visual composition specification: camera framing, relative building scale, map bounds, focal hierarchy, UI safe areas, and desktop/mobile artboard proportions. After that, prepare the first visual prototype plan and identify the exact RENAISSANCE implementation surface. Any code implementation remains a separately scoped action.
