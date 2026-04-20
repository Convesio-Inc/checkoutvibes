# Template 2 Clinical CRO Styling Design

Date: 2026-04-20
Scope: `template-2/styles.css` only
Status: Ready for implementation

## Goal

Apply a heavy visual-only CRO styling pass to `template-2` using the same trust-first, medical-leaning conversion direction while preserving all existing structure and behavior.

## Constraints

- No JavaScript changes.
- No new scripts.
- No functional changes.
- No HTML structure changes for `template-2/index.html`.
- Keep all existing classes and responsive behavior.

## Design Direction

- Deep green trust palette with clean white surfaces.
- Amber/orange reserved for primary purchase actions.
- Aggressive hierarchy around pricing, bundle value, and checkout commitment.

## Visual Architecture

1. `hero`: reframed as authority and urgency framing strip.
2. `panel`: cleaner, highly legible order form with stronger section segmentation.
3. `summary`: conversion-dominant sidebar with stronger deal, total, and CTA weighting.

## Component Styling Plan

### Hero and branding (`.hero`, `.brand`, `.hero h1`, `.hero p`)

- Increase contrast and authority tone.
- Strengthen headline hierarchy and support copy readability.
- Keep approachable medical/scientific feel with cleaner, calmer surfaces.

### Form surface (`.panel`, `.section`, `h2`, `h3`, `.grid`, `.field`)

- Increase visual structure for fast scan completion.
- Improve section boundaries and rhythm.
- Preserve field order and current layout behavior.

### Field controls (`label`, `input`, `select`)

- Improve affordance and contrast.
- Add stronger focus states aligned with trust palette.
- Keep touch-friendly spacing.

### Deal and product stack (`.deal`, `.offer-row`, `.product-list`, `.product-item`, `.save`)

- Increase emphasis on discounted pricing and savings markers.
- Improve product row legibility and visual balance.
- Make value anchoring more immediate.

### Upsells and adverts (`.upsell`, `.offer-ad`, `.offer-ad-alt`, `.offer-ad-copy`, `.offer-ad-btn`)

- Clarify role as optional value add-ons without overtaking checkout CTA.
- Unify spacing, borders, and copy hierarchy for less friction.
- Keep variant card distinction for scannability.

### Summary and CTA (`.sum-row`, `.sum-total`, `.cta`, `.terms`, `.promise`)

- Increase total and CTA prominence as final action path.
- Shift `.cta` to amber/orange conversion color.
- Keep reassurance content readable and clearly secondary.

### Responsive behavior (`@media (max-width: 940px)`)

- Preserve current column stacking.
- Ensure summary and CTA remain visually prominent on mobile.

## Non-Goals

- No dynamic counters or countdown mechanics.
- No subscription price logic.
- No new interactivity or backend behavior.

## Risks and Mitigations

- Risk: Over-styling advert sections may reduce checkout clarity.
  - Mitigation: Reserve strongest contrast and size for main CTA and totals.
- Risk: Selector changes impacting existing responsive behavior.
  - Mitigation: Keep selectors mapped to current class structure only.

## Validation Checklist

- Desktop:
  - Offer hierarchy and discount framing are clear.
  - Form remains easy to scan and complete.
  - Main CTA remains the strongest visual action.
- Mobile:
  - Stacked layout still reads in conversion order.
  - Cards and buttons maintain spacing and legibility.
- Accessibility basics:
  - Sufficient contrast for text and controls.
  - Visible focus states on fields and buttons.

## Deliverable

One stylesheet update to `template-2/styles.css` aligned with this styling-only CRO spec.
