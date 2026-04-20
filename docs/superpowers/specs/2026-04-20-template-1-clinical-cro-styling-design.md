# Template 1 Clinical CRO Styling Design

Date: 2026-04-20
Scope: `template-1/styles.css` only
Status: Approved for planning

## Goal

Apply a heavy visual-only CRO pass to `template-1` based on the provided checkout funnel prompt while preserving all existing HTML structure and behavior.

## Constraints

- No JavaScript changes.
- No new scripts.
- No functional changes.
- No HTML structure changes for `template-1/index.html`.
- Keep existing classes and responsive behavior intact.

## Design Direction

The design should read as trustworthy, clinical, and conversion-focused:

- Deep green trust tones and clean white surfaces.
- High-contrast amber/orange reserved for primary CTA emphasis.
- Clear hierarchy that makes secure checkout and order completion the dominant flow.

## Visual Architecture

The existing layout is reframed into three conversion zones:

1. `top-bar`: trust and urgency strip with stronger contrast and scannability.
2. `panel`: clinical form surface with strong section separation and form clarity.
3. `summary`: dominant conversion card with stronger value anchoring and CTA emphasis.

## Component Styling Plan

### Top trust strip (`.top-bar`)

- Shift to a dark trust background with light text for authority.
- Increase weight on the first trust message.
- Add subtle separators/pill-like treatment to improve scan speed.

### Form container (`.panel`, `h1`, `.sub`, `.section`, `h2`)

- Use cleaner white surface, stronger border definition, and mild elevation.
- Increase headline clarity and tighten support copy hierarchy.
- Improve section segmentation to reduce perceived effort.

### Inputs and labels (`label`, `input`, `select`)

- Increase legibility and border contrast.
- Introduce stronger focus affordance consistent with trust/accent palette.
- Preserve current field order and spacing rhythm.

### Summary card (`.summary`, `.product`, `.rows`, `.row`, `.total`)

- Increase visual prominence of summary column as conversion anchor.
- Strengthen total row contrast and emphasis for price anchoring.
- Improve product block legibility and hierarchy.

### Offer and reassurance (`.addon`, `.guarantee`, `.terms`, `.reviews`)

- Treat `.addon` as urgency/value callout.
- Treat `.guarantee` as risk-reversal reassurance block.
- Keep micro-copy readable but visually secondary.

### Primary CTA (`.btn`)

- Use saturated amber/orange as primary conversion signal.
- Increase size/weight/shadow for stronger action affordance.
- Keep hover/active state darker for clear interaction feedback.

### Responsive behavior (`@media (max-width: 760px)`)

- Preserve existing stack behavior.
- Keep CTA and summary visually primary on smaller screens.
- Maintain accessible spacing and readable text sizes.

## Non-Goals

- No implementation of dynamic social proof ticker.
- No implementation of countdown timer.
- No implementation of subscription toggle logic.
- No additional form fields or payment logic.

## Risks and Mitigations

- Risk: Overly aggressive styles reducing readability.
  - Mitigation: Maintain strict contrast and type scale checks.
- Risk: Selector overreach affecting unrelated elements.
  - Mitigation: Scope to existing template classes only.
- Risk: Mobile regression from heavier styling.
  - Mitigation: Validate desktop/mobile rhythm against current breakpoints.

## Validation Checklist

- Desktop:
  - Trust strip readability and hierarchy is clear.
  - Form vs summary priority aligns with conversion flow.
  - CTA is visually dominant and obvious.
- Mobile:
  - Stacked flow remains clear and low-friction.
  - Summary and CTA stay prominent.
- Accessibility basics:
  - Adequate contrast on text and controls.
  - Inputs and buttons preserve visible focus states.
  - Body copy remains readable.

## Deliverable

One stylesheet update to `template-1/styles.css` implementing the approved Clinical CRO visual direction under the constraints listed above.
