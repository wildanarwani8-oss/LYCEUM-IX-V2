# 02 — Visual Design System

> Visual baseline based on the established project direction. Exact logo artwork, font files, and final component measurements remain design deliverables unless an asset is separately verified in the repository.

## 1. Art direction

**Primary theme:** Cosmic Renaissance Intelligence — ekspresi visual dari identitas RENAISSANCE sebagai sintesis dan semangat pemersatu seluruh ekosistem LYCEUM; bukan sekadar nama tema dekoratif.

**Core palette:**
- Midnight Blue — primary dark canvas and navigation surfaces.
- Imperial Gold — key emphasis, active state, premium highlight.
- Cosmic neutrals — layered panels, muted text, borders, and depth.
- Semantic colors — success, warning, danger, and information; never rely on color alone.

**Related visual modes:**
1. Imperial Command Center — operational dashboard, task status, orchestration.
2. Cosmic Renaissance Intelligence — default visual atmosphere and general experience.
3. Neo-Classical Learning — knowledge, research, and intellectual-civilization surfaces, dengan inspirasi historis Córdoba/Al-Andalus.

These are visual modes within one design system, not separate products.

## 2. Token proposal

| Token | Proposed role | Guidance |
|---|---|---|
| `color.canvas` | Midnight Blue base | Main page background |
| `color.surface` | Raised cosmic panel | Cards and sheets |
| `color.surface.elevated` | Highest layer | Dialogs and active workspace |
| `color.brand.gold` | Imperial Gold | Primary accent, active navigation |
| `color.text.primary` | Main readable text | High contrast |
| `color.text.muted` | Secondary information | Never use for essential actions |
| `color.border` | Panel separation | Subtle but visible |
| `color.success/warning/danger` | Semantic feedback | Pair with label/icon |
| `radius.card` | Rounded card corners | Consistent across spaces |
| `space.*` | Spacing scale | Use a small consistent scale |
| `motion.*` | Transition timing | Respect reduced-motion |

Exact HEX values, typography, spacing units, and responsive breakpoints are **PROPOSED** and must be confirmed against approved visual references before implementation.

## 3. Component language

- **Navigation:** compact top bar plus mobile-friendly bottom/side navigation as context requires.
- **Cards:** clear title, one-line purpose, state, and primary action.
- **Buttons:** one dominant primary action per region; secondary and destructive actions visually distinct.
- **Status chips:** Preview, Verified, Pending, Failed, Offline, and Needs approval.
- **Progress:** show completed/total and a textual state.
- **Dialogs:** explain consequence, data affected, and cancellation path.
- **Editor surfaces:** prioritize content area; keep tool controls grouped and predictable.

## 4. Low-fidelity screen wireframes

### Home / Command Center (mobile)

```text
┌────────────────────────────────┐
│ LYCEUM IX              [Profile]│
│ Cosmic Renaissance Intelligence│
├────────────────────────────────┤
│ Continue                        │
│ [ Current project / lesson ]    │
├────────────────────────────────┤
│ YOUR SPACES                     │
│ [ Learning                   > ] │
│ [ Faber Ludens              > ] │
│ [ Studio                    > ] │
├────────────────────────────────┤
│ AINUN WORKFLOW                  │
│ 2 tasks · 1 needs review        │
├────────────────────────────────┤
│ Home   Learning   Create   Studio│
└────────────────────────────────┘
```

### Studio workflow

```text
┌────────────────────────────────┐
│ Studio / Project                │
├────────────────────────────────┤
│ 1 Brief → 2 Script → 3 Voice    │
│ 4 Subtitle → 5 Compose → 6 Export│
├────────────────────────────────┤
│ SCRIPT / SCENE EDITOR           │
│ [Scene 01] [Scene 02] [+]       │
│ Narration text...               │
├────────────────────────────────┤
│ Preview                         │
│ [Visual] [Audio] [Captions]     │
│ [Virtual Classroom feature]     │
├────────────────────────────────┤
│ [Save draft]      [Review next] │
└────────────────────────────────┘
```

These are structural wireframes, not final pixel-perfect screens.

## 5. Visual acceptance criteria

- Consistent palette, type scale, spacing, radii, and icon style.
- Responsive Android-first layout.
- Visible focus, pressed, disabled, loading, and error states.
- WCAG-informed contrast and semantic labels.
- Reduced motion and no decorative animation that blocks task completion.
- No invented logo, font, or color values represented as approved assets.

## 6. Required design artifacts

- Approved logo and usage variants.
- Token sheet with exact color values and typography.
- Component inventory with states.
- Home / Command Center, Learning, Faber Ludens, Studio, and AINUN screens.
- Responsive variants for Android and Web.
- Exportable design reference and asset license/source register.
