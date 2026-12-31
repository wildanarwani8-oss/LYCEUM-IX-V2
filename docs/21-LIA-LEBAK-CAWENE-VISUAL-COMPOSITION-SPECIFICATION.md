# 21 — LIA Lebak Cawene · Visual Composition Specification

**Checkpoint:** CP-RUI-08  
**Date:** 2027-01-01  
**Status:** COMPOSITION SPECIFICATION — ready for visual prototype planning; no implementation  
**Archive:** `wildanarwani8-oss/LYCEUM-IX-V2`  
**Depends on:** CP-RUI-03A, CP-RUI-03B, CP-RUI-04, CP-RUI-05, CP-RUI-06, CP-RUI-07

## 1. Purpose

Translate the approved seven-zone campus layout into a repeatable visual composition specification for desktop and Android. This defines artboard proportions, camera framing, relative building scale, map bounds, focal hierarchy, UI safe areas, and responsive behaviour.

This is a navigation dashboard composition, not a game scene. The campus artwork must remain readable, selectable, and subordinate to real workspace information.

## 2. Composition principles

1. **Recognizable arrival:** Gerbang Lebak Cawene is the foreground landmark and visual welcome.
2. **Clear institutional axis:** the eye can follow Gerbang → Alun-alun Tengah / central courtyard → Bale Pangawasa.
3. **Seven distinct destinations:** each zone has its own silhouette, label, and selectable area.
4. **One coherent campus:** shared stone, blue, gold, Roman and Pajajaran/Sundanese language.
5. **UI-safe artwork:** dashboard chrome and detail panels never cover essential building features.
6. **Responsive, not merely shrunk:** mobile uses a purpose-framed map and equivalent text navigation.
7. **Truthful state:** visual emphasis must not imply operational availability or live activity without source data.

## 3. Artboard targets

These are design targets for the first visual prototype, not fixed production breakpoints.

| Context | Reference artboard | Composition target |
|---|---:|---|
| Desktop | 1440 × 900 px | Full campus overview with persistent navigation and optional right detail panel. |
| Compact desktop | 1280 × 800 px | Full campus overview; reduce decoration before reducing labels or hit areas. |
| Tablet landscape | 1024 × 768 px | Campus overview with compact navigation; detail panel may overlay a reserved edge area. |
| Android portrait | 390 × 844 px | Framed map viewport, logo identity strip, bottom-sheet details, and seven-zone text list. |
| Narrow Android | 360 × 800 px | Same hierarchy; text list remains a complete alternative if map labels become crowded. |

Use responsive CSS sizing and safe-area insets rather than treating these sample dimensions as the only supported devices.

## 4. Camera and projection

- Use a fixed 2D isometric / three-quarter overview with a stable ground plane and consistent light direction.
- Keep the camera elevated enough to show building roofs and courtyards while preserving recognizable front entrances.
- Use a consistent isometric projection family; a 2:1 diamond ground-grid may guide placement, but must not force buildings into a rigid tile-game appearance.
- Avoid perspective convergence that makes rear buildings too small or obscures their entrances.
- Do not add free camera rotation or gameplay camera controls in the first prototype.
- Desktop initial framing shows the entire campus with the main arrival axis legible.
- Mobile initial framing prioritizes the Gerbang, Alun-alun Tengah, central courtyard, and Bale direction; the user can access other zones through map selection or the text list.
- Camera framing must not depend on motion to communicate spatial relationships.

## 5. Map bounds and spatial composition

Use the CP-RUI-07 site plan as the placement authority:

- South / foreground: Gerbang Lebak Cawene, centered.
- Immediately north of the gate: Alun-alun Tengah / arrival plaza.
- Main northward axis: central courtyard leading to Bale Pangawasa.
- North-west: Pawiyatan Akademi.
- North-east: Perpustakaan.
- East: Faber Studio.
- West: Kebon Pangaweruh.
- South-west edge of the central courtyard: Paseban.

The full campus map should fit inside a single coherent world canvas with a modest outer landscape margin. Keep the central axis unobstructed. Secondary paths form a readable loop around the courtyard and connect all seven zones.

### Relative placement guide

For the first artboard, treat the map canvas as normalized coordinates (0–100% width and height), with origin at top-left. These are approximate building-centre targets for composition only; visual prototype iteration may adjust them while preserving the CP-RUI-07 relationships.

| Zone / landmark | X centre | Y centre | Placement note |
|---|---:|---:|---|
| Pawiyatan Akademi | 29% | 24% | Rear / north-west academic wing. |
| Perpustakaan | 70% | 24% | Rear / north-east knowledge wing. |
| Kebon Pangaweruh | 15% | 48% | West garden precinct; may occupy a broader organic footprint. |
| Faber Studio | 84% | 48% | East atelier precinct; allow side annex. |
| Bale Pangawasa | 50% | 39% | Central institutional anchor on the main axis. |
| Paseban | 23% | 70% | South-west courtyard edge; low open pavilion. |
| Gerbang Lebak Cawene | 50% | 84% | Foreground / southern arrival landmark. |
| Alun-alun Tengah | 50% | 66% | Shared plaza between gate and campus; not a zone. |

These coordinates describe visual centres, not exact footprints. Buildings and hit areas must be offset/deconflicted during the prototype so that labels, paths, and selection areas do not overlap.

## 6. Relative building scale

Use the Gerbang as the visual scale reference (1.00). Suggested apparent-size multipliers are starting ratios, not real-world architectural measurements.

| Structure | Relative visual scale | Visual hierarchy |
|---|---:|---|
| Gerbang Lebak Cawene | 1.25 | Primary landmark; monumental facade and twin domes. |
| Bale Pangawasa | 1.12 | Strong institutional anchor, slightly less dominant than the gate. |
| Pawiyatan Akademi | 1.00 | Full academic hall, readable veranda and portico. |
| Perpustakaan | 0.92 | Compact, quiet building with balanced wings. |
| Faber Studio | 1.02 | Broad workshop mass with side annex and tall windows. |
| Paseban | 0.68 | Low, open pavilion; must not block the central axis. |
| Kebon Pangaweruh | 0.85 | Broad landscape precinct with small research shelter, not one oversized building. |

Keep all seven destinations visually distinguishable. Do not shrink a zone below practical label and touch-target legibility; use the text list when needed.

## 7. Focal hierarchy

The composition should guide the eye in this order:

1. **Official LYCEUM emblem in dashboard chrome** — primary brand identity; use the supplied official image asset, not text-only branding or a generated substitute.
2. **Gerbang Lebak Cawene** — primary world landmark and entry.
3. **Main ceremonial axis and Alun-alun Tengah** — explain the campus structure.
4. **Bale Pangawasa** — institutional destination and Founder authority.
5. **Other five zones** — equally discoverable functional destinations, with no false status ranking.
6. **Landscape details** — support orientation and atmosphere without competing with navigation.

The logo should not be repeated at full size across buildings. The gate may retain its approved architectural emblem treatment, while dashboard chrome uses the supplied logo artwork.

## 8. Desktop safe areas and layout

Reference artboard: 1440 × 900 px.

Suggested composition zones:
- Top identity/header band: 72–88 px high.
- Left navigation rail: 220–248 px wide.
- Main world canvas: remaining central width, with a minimum practical width target around 760 px on the reference artboard.
- Right detail panel: 320–360 px wide when open; overlay only if the canvas cannot retain its minimum width.
- Outer padding: 24–32 px.
- Keep a visual safe margin around the world canvas so outermost trees, roofs, and labels are not clipped.

### Desktop states

- **Overview:** all seven zones and the arrival axis are visible; no detail panel.
- **Zone selected:** selected building receives restrained gold ground/edge focus; right panel opens.
- **Panel constrained:** on compact widths, panel overlays a reserved edge area and can be dismissed; map labels and selected building remain visible.
- **Workspace entered:** world canvas is replaced by the actual workspace route; breadcrumb provides return to Gerbang.

Do not place a persistent dashboard widget over the gate emblem, Bale entrance, or central courtyard.

## 9. Android safe areas and layout

Reference artboard: 390 × 844 px.

Suggested vertical structure:
- Top identity strip: approximately 64–76 px, respecting the device status bar and safe-area inset.
- Map viewport: approximately 42–50% of available content height in the initial view.
- Compact zone navigation list: remaining scrollable content below or accessible as a clear tab/section.
- Zone detail: CP-RUI-06 bottom sheet, with a clear close control and touch-friendly actions.
- Bottom controls: respect gesture/navigation safe-area inset.

Mobile rules:
- Keep the official logo as the image asset, proportionally scaled; do not replace it with a text-only wordmark.
- Show the Gerbang and central arrival space in the default crop.
- Do not squeeze all seven building names into tiny labels.
- Use the seven-zone list as an equal, fully functional navigation alternative.
- No essential action requires hover, precise tapping on small decorative details, or pinch-to-zoom.
- Minimum touch target: 44 × 44 CSS px.
- Keep text readable at 360 px width; allow vertical scrolling rather than shrinking type.
- Avoid a persistent overlay that hides the map's selected destination.

## 10. Lighting, palette, and rendering detail

- Use one consistent soft light direction, warm architectural interior light, and cool ambient environment.
- Base materials: warm pale stone, muted timber, midnight-blue details, and restrained imperial gold.
- Gold is reserved for official identity accents, selected navigation, and a few architectural details; avoid continuous glow around every building.
- Keep star/cosmic detail subtle and behind the campus, never behind dense text.
- Preserve clear contrast between buildings, paths, and selectable grounds.
- Reduce small carvings and foliage detail at mobile sizes before reducing building silhouette clarity.
- Provide a static fallback and respect reduced-motion preferences.

## 11. Logo and visual asset handling

- The supplied LYCEUM emblem is the approved dashboard identity artwork.
- Preserve its full artwork and aspect ratio; do not crop the eagle, circular frame, lettering, or ribbon.
- Production integration requires the exact original image file to be stored in a controlled brand-asset location and verified for resolution, background/alpha treatment, and responsive rendering.
- The approved Gerbang reference image is an architectural style reference. It has not been verified as a committed binary repository asset.
- Do not create placeholder logo assets or claim that the supplied image has already been integrated into the application.
- Record source, owner, permission/license, and usage scope for all production assets.

## 12. Visual prototype review checklist

The first prototype should be reviewed at desktop 1440 × 900 and Android 390 × 844 / 360 × 800.

Check:
- Can a first-time user identify the gate and follow the main axis?
- Are all seven zones distinct and discoverable?
- Does Bale read as an institutional anchor without overpowering the campus?
- Are the five other zones recognizable by their own silhouettes?
- Are all labels and hit areas non-overlapping?
- Does the selected-state panel avoid obscuring the selected building?
- Does the mobile crop retain spatial context while keeping all zones accessible?
- Is the official logo legible without dominating the header?
- Are unavailable/preview states explicit and truthful?
- Does the scene remain understandable with reduced motion and simplified decoration?

## 13. Acceptance criteria

- Desktop and Android artboard targets are specified.
- Fixed 2D isometric / three-quarter camera direction is specified.
- CP-RUI-07 placement relationships are preserved.
- Relative building scales and focal hierarchy are defined.
- Desktop and mobile UI safe areas are defined.
- Official logo usage is specified as image-first and asset-verification-dependent.
- Mobile navigation does not depend on tiny map labels or precision gestures.
- The map remains a navigation interface, not a game.
- No invented live activity, agent presence, metrics, or workspace capabilities appear.
- No RENAISSANCE code, routes, APIs, database, or deployment are changed by this checkpoint.

## 14. Next checkpoint

**CP-RUI-09 — Visual Prototype Plan & Implementation Surface Mapping**

Define the smallest useful first visual prototype, required image/brand assets, component breakdown, responsive states, and a verified implementation surface. Respect the current Notion operating guide's instruction to treat the Google AI Studio application as the starting point for the new Renaissance build; do not assume an old repository preview is the implementation foundation. No code change or asset import is authorized by this design specification alone.
