# 16 — LIA Lebak Cawene World · Visual Reference Board

**Checkpoint:** CP-RUI-03B  
**Date:** 2027-01-01  
**Status:** VISUAL DIRECTION APPROVED — reference architecture established; implementation still separate  
**Applies to:** LYCEUM | IX FABER LUDENS (LEBAK CAWENE WORLD), experience ID LIA  
**Design source:** IX V2 visual system + RENAISSANCE Founder Dashboard Preview (02H / BUILD-34R)

## 1. Visual north star

A **living Renaissance academy courtyard**: calm, dignified, warm, and intelligent. It should feel like entering an institutional world with history and purpose—not a fantasy game, not a sci-fi cockpit, and not a generic admin dashboard.

**Blend:** Roman civic order + Pajajaran/Sundanese architectural character + restrained cosmic intelligence.
- Roman influence: axial planning, monumental gateways, arcades, colonnades, courtyards, stone stairs, and balanced proportions.
- Pajajaran/Sundanese influence: layered roof silhouettes, warm timber, carved wood/stone details, open pendopo-like spaces, garden integration, and local landscape cues.
- Cosmic intelligence: deep midnight-blue atmosphere, subtle star-like highlights used sparingly, fine gold linework, and clear information hierarchy.

These are contemporary visual inspirations, not claims of exact historical reconstruction.

## 2. Palette reference

The values below are sampled from the existing RENAISSANCE preview's 02H visual restoration and current CSS. They are **existing implementation references**, not a new palette approval. Keep semantic states distinct and always pair them with text/icons.

| Token | Reference value | Use |
|---|---|---|
| Deep canvas | #081426 | Main world background |
| Panel / night stone | #0D1C32 | Side panels and navigation |
| Raised surface | #142744 | Selected zone and detail surfaces |
| Deep blue stone | #1A3558 | Depth, selected map structures |
| Warm ivory | #F7F2E8 | Primary text and light stone |
| Muted text | #B6C0CF | Secondary labels |
| Imperial gold | #D9B66F | Active zone, borders, key focus |
| Gold highlight | #F1DCAE | Small high-contrast accent |
| Success | #8EC5A1 | Success only, paired with label |
| Fine border | rgba(218,184,116,.25) | Quiet separation |

**Usage ratio (guideline):** mostly deep blue and neutral surfaces; gold is a focused accent, not a full-screen fill. Ivory carries readable text. Avoid excessive glow, metallic gradients, and tiny decorative details.

## 3. Architecture and material board

### Main gate — Gerbang Lebak Cawene
- Monumental but welcoming gateway; strong central opening and clear passage.
- Roman arch / stone pier proportions combined with a layered local roof profile.
- Warm pale stone, dark blue inset shadows, restrained gold crest detail.
- The gate must read clearly at small mobile scale; avoid overly intricate carvings.

### Bale Pangawasa
- The most authoritative building, but not a palace that overwhelms the whole world.
- Pendopo-like open front, symmetrical stone base, timber columns, layered roof.
- Gold is reserved for the entrance trim and selected Founder-status details.
- Visual metaphor: stewardship, deliberation, and accountability.

### Pawiyatan Akademi
- Academic hall with a readable portico, shaded veranda, and a small garden forecourt.
- Repeated columns establish institutional rhythm; local roof silhouette softens the mass.
- Learning identity comes from books, study tables, and calm light—not floating game icons.

### Faber Studio
- Workshop / creative atelier with a broad roof, visible side annex, and warm interior light.
- Architectural details can suggest making and production, but do not use gears everywhere.
- Show actual project state only when backed by source records.

### Perpustakaan
- Quiet, slightly more enclosed building with shelves visible through an opening or veranda.
- Use stone + timber, warm interior light, and a modest reading garden.
- No piles of decorative books that imply a real archive count.

### Paseban and Kebon Pangaweruh
- Paseban: open pavilion, gathering terrace, shaded seating, and a clear meeting-place identity.
- Kebon Pangaweruh: botanical garden, research beds, water feature, and small observation shelter.
- Garden paths should connect zones and make the map feel like one coherent campus.

## 4. World composition

**Recommended camera:** fixed 2D isometric, three-quarter overview, consistent scale and light direction. Keep the scene legible as a navigation map before adding decorative detail.

```text
                 [ PAWIYATAN ]       [ PERPUSTAKAAN ]

       [ KEBON ]       CENTRAL COURTYARD       [ FABER STUDIO ]

                 [ BALE PANGAWASA ]       [ PASEBAN ]

                       [ GERBANG ]
                    primary entrance
```

This is a relationship sketch, not a final geographic/site plan. Final placement should preserve seven distinct, tappable destinations and enough open courtyard to visually connect them.

**Layer order:**
1. Background sky / distant tree canopy.
2. Far garden and distant structures.
3. Main buildings and courtyard.
4. Paths, stairs, garden beds, water, and low walls.
5. Navigation hit areas, selected-state outline, and small status markers.
6. UI overlay: Founder priorities, selected-zone details, alerts.

Do not put essential status information only inside the artwork. The map must have a parallel text navigation list.

## 5. Lighting, atmosphere, and detail
- Time-of-day mood: late afternoon moving toward early evening; warm building interiors against a cool blue environment.
- One consistent light direction; soft shadows to clarify building volume.
- Gold highlights are architectural trim and interface focus—not glowing outlines around every object.
- Add small environmental details only where they improve orientation: trees, water, steps, paving, garden beds, banners, lamps.
- Keep negative space around each building so touch targets remain distinct.
- Ambient animation is optional and subtle; respect reduced-motion and provide a static fallback.

## 6. UI chrome around the world
- Desktop: compact top bar, slim zone navigation, large world canvas, and a Founder Desk panel for verified priorities.
- Mobile: top identity strip, compact map, bottom-sheet detail, and a text-based zone list.
- Use the same gold/blue language as the RENAISSANCE preview; do not introduce a second unrelated design system.
- Typography direction: retain the current serif display character for titles and a highly readable sans-serif for data/UI. Exact font loading must not depend on a third-party network at runtime; bundle or provide a safe system fallback.
- Selected building: gold edge/ground marker + explicit selected label. Do not rely on glow alone.

## 7. Identity and asset guardrails
- Use only the **official LYCEUM logo asset** once its source file is verified. Do not replace it with a generated crest, monogram, eagle approximation, or decorative seal.
- Existing RENAISSANCE preview crest/brand-mark is a placeholder treatment, not proof of the official logo asset.
- Do not invent character portraits, roster presence, agent activity, or physical positions in the world.
- Use approved identity assets and keep their proportions, colors, and clear-space rules intact.
- Record the source, owner, license/permission, and intended usage for every imported visual asset.

## 8. What the first visual prototype must prove
1. The world reads immediately as a calm institutional academy courtyard.
2. Roman + Pajajaran/Sundanese influences are balanced; neither becomes a pasted-on ornament.
3. All seven zones can be identified and selected on desktop and mobile.
4. The Founder Desk remains readable and visually separate from map art.
5. Gold focus states are visible without turning the scene into a glowing game map.
6. The layout remains clear with reduced motion and at narrow mobile widths.
7. Dynamic status and roster elements are either source-backed or visibly marked as unavailable/unknown.

## 9. Approved architectural reference — Gerbang Lebak Cawene

**Founder decision — 2027-01-01:** the user-approved reference image supplied in the conversation is the primary architectural reference for Gerbang Lebak Cawene.

Preserve these defining features when translating the reference into the 2D isometric world:
- Monumental, symmetrical Renaissance / Roman-inspired institutional facade.
- Broad central staircase and clearly legible central entrance.
- Strong central pediment, classical columns, arcades, and balanced side wings.
- Twin domed side structures as part of the gate's recognizable silhouette.
- Official LYCEUM identity as a central architectural emblem, using the verified official asset rather than a generated substitute.
- Midnight-blue banners, restrained imperial-gold details, warm pale stone, and a subtle cosmic night-sky atmosphere.
- The reference's dignified academy character and welcoming approach.

The image is a **style and architectural-language reference**, not a requirement to copy every detail literally. Adapt the composition for the 2D isometric camera, mobile legibility, navigation hit areas, and the wider campus layout.

### Shared language for the other zones

All other zone buildings must feel as though they belong to the same LYCEUM campus. Reuse the reference's material palette, classical proportions, stonework, column/arcade vocabulary, blue-and-gold identity accents, and level of craftsmanship. Give each building a distinct silhouette and functional character; do not clone the main gate across the campus.

The approved gate reference establishes the visual family, while each zone's architecture remains purpose-specific:
- Bale Pangawasa: authoritative, deliberative, and stewardship-oriented.
- Pawiyatan Akademi: scholarly, welcoming, and learning-oriented.
- Faber Studio: creative atelier / production workshop.
- Perpustakaan: quiet knowledge and archive building.
- Paseban: open collaborative pavilion.
- Kebon Pangaweruh: garden-based research and experimentation environment.

### Asset provenance

The reference is a user-supplied image in the CP-RUI conversation dated 2027-01-01. The image itself has not been committed as a binary asset in this repository; this section records the approved design decision and its visual characteristics. Preserve the original source separately if it is later added to the asset library.

### Official LYCEUM logo — dashboard identity decision

**Founder decision — 2027-01-01:** the newly supplied LYCEUM emblem image is designated as the official logo reference for the LIA / RENAISSANCE dashboard identity. The dashboard brand area must display the **logo artwork itself**, not a plain-text replacement reading “LYCEUM | IX” or a newly typeset imitation.

Usage rules:
- Use the supplied emblem as an image asset, preserving its original artwork, aspect ratio, and proportions. Do not redraw, crop off the eagle, ring, lettering, or banner, or apply effects that alter the identity.
- On desktop, place the logo in the primary dashboard identity area / navigation header at a size that remains legible without overpowering navigation.
- On mobile, use a proportionally scaled compact version; do not replace it with text merely because the viewport is narrower.
- Provide accessible alternative text such as “LYCEUM | IX FABER LUDENS official emblem”. Visible duplicate brand text is not required beside the logo.
- Do not use a generated crest, generic eagle icon, text-only wordmark, or the earlier preview placeholder as a substitute.
- The supplied image is the approved visual reference. Before production integration, add the original image file to the controlled brand-asset location and verify the actual file, transparency/background treatment, resolution, and any responsive variants. Do not fabricate a different source file or claim the binary has already been committed.

This logo decision applies to dashboard identity and brand presentation. It does not require the full emblem to be repeated on every building or every screen; use it at the primary identity point and keep other brand marks restrained.

## 10. Approval boundary and next step

The architectural direction for Gerbang Lebak Cawene and the shared campus visual language is approved. This does **not** by itself approve implementation, final production assets, logo substitution, new characters, or changes to RENAISSANCE source code.

**Next checkpoint (CP-RUI-06):** define interaction and workspace entry behaviour for each zone, using the approved architectural reference and the route/data constraints recorded in CP-RUI-04 and CP-RUI-05. Keep unsupported status in an explicit unknown/unavailable state.