# Template 4 Mobile CRO Styling Design

Date: 2026-04-20
Scope: `template-4/styles.css` only
Status: Ready for implementation

## Goal

Apply a heavy visual-only CRO styling pass to `template-4` with a mobile-first emphasis while preserving all existing structure, sticky pay behavior, and layout logic.

## Constraints

- No JavaScript changes.
- No new scripts.
- No functional changes.
- No HTML structure changes for `template-4/index.html`.
- Preserve existing sticky bar behavior and responsive breakpoints.

## Design Direction

- Trust-oriented clinical look adapted for mobile.
- Stronger visual path from hero -> form -> order summary -> sticky pay action.
- Amber/orange used for primary conversion actions, with trust greens as support.

## Visual Architecture

1. Main content cards (`.section-card`) become cleaner and more separated for mobile scan flow.
2. Sidebar summary (`.sidebar-card`) gets stronger conversion framing on desktop and stacked views.
3. Sticky checkout bar (`.sticky-pay`) remains the persistent action anchor on small screens.

## Component Styling Plan

### Hero and trust chips (`.hero`, `.hero-photo`, `h1`, `.sub`, `.chips`, `.chip`)

- Increase trust and authority tone without losing approachability.
- Improve hierarchy around product naming and reassurance chips.
- Keep chips compact, readable, and supportive.

### Form sections (`.section-card`, `h2`, `.grid`, `.split`, `label`, `input`, `select`)

- Increase section separation and visual rhythm.
- Improve field contrast and focus styling for mobile completion.
- Preserve existing field layout and split behavior.

### Offers list (`.left-offers`, `.left-offer-card`, `.left-offer-photo`, `.left-offer-btn`)

- Improve scan speed and consistency across offer cards.
- Ensure offer CTAs are clearly secondary to final checkout actions.
- Preserve current responsive behavior for offer cards.

### Order summary (`.summary-line`, `.summary-total`, `.offer`, `.side-pay-btn`)

- Increase total and pay button prominence.
- Keep promotional offer callout visible but controlled.
- Shift primary checkout action color to amber/orange.

### Sticky payment bar (`.sticky-pay`, `.sticky-inner`, `.pay-text`, `.pay-btn`)

- Preserve sticky interaction while increasing action contrast.
- Make `Pay Now` button the strongest element in the sticky row.
- Maintain desktop hide behavior exactly as currently defined.

### Responsive behavior (`@media` blocks)

- Preserve all existing breakpoints and stacking.
- Ensure CTA priority survives every viewport change.

## Non-Goals

- No new urgency timers or social counters.
- No subscription logic.
- No changes to sticky bar functionality.

## Risks and Mitigations

- Risk: Too many prominent buttons (offer buttons + pay buttons) can compete.
  - Mitigation: Reserve strongest contrast for `.side-pay-btn` and `.pay-btn`.
- Risk: Mobile card density becoming visually heavy.
  - Mitigation: Enforce spacing rhythm and restrained border/shadow use.

## Validation Checklist

- Mobile:
  - Sticky pay area remains clear and dominant.
  - Main flow from hero to payment remains low-friction.
- Desktop:
  - Summary card and pay action remain conversion-priority.
  - Offer cards support, not overshadow, checkout actions.
- Accessibility basics:
  - Contrast and focus states are clear on forms and buttons.

## Deliverable

One stylesheet update to `template-4/styles.css` aligned with this mobile-first CRO styling-only specification.
