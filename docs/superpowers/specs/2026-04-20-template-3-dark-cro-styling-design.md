# Template 3 Dark CRO Styling Design

Date: 2026-04-20
Scope: `template-3/styles.css` only
Status: Ready for implementation

## Goal

Apply a heavy visual-only CRO pass to `template-3` while retaining its dark-mode identity and strengthening trust, hierarchy, and conversion focus.

## Constraints

- No JavaScript changes.
- No new scripts.
- No functional changes.
- No HTML structure changes for `template-3/index.html`.
- Keep all existing classes and responsive behavior.

## Design Direction

- Dark clinical interface with clearer trust contrast and stronger visual separation.
- Amber/orange CTA treatment adapted for dark backgrounds.
- Emphasis on checkout completion and value certainty.

## Visual Architecture

1. `card` (left): form-first dark surface with stronger section and field clarity.
2. `summary` (right): higher-weight conversion panel with stronger totals and CTA pull.
3. Shared framing: cleaner contrast ladder so important actions stand out immediately.

## Component Styling Plan

### Core surfaces (`body`, `.card`, `.summary`, `.layout`)

- Increase depth and contrast hierarchy between background and cards.
- Improve perceived quality with subtle elevation and border tuning.
- Keep current dual-column/stack behavior unchanged.

### Heading and section hierarchy (`h1`, `.sub`, `.section`, `.section h2`)

- Increase type clarity for quick scan order.
- Strengthen section separation with improved line contrast and spacing rhythm.

### Form controls (`label`, `input`, `select`)

- Improve dark-mode readability and input affordance.
- Add stronger focus state rings visible on dark surfaces.
- Keep field sizing and positions unchanged.

### Summary and price stack (`.product-photo`, `.sum-row`, `.sum-total`)

- Increase total row prominence and value anchoring.
- Improve media framing and copy balance.

### Primary action (`.btn`, `.terms`)

- Shift button from blue to amber/orange for stronger conversion signal.
- Increase button weight/size while preserving existing behavior.
- Keep legal micro-copy low emphasis but readable.

### Responsive behavior (`@media (max-width: 860px)`)

- Preserve stacking and one-column form layout.
- Maintain CTA prominence after stack transition.

## Non-Goals

- No live urgency widgets.
- No bundle interactivity changes.
- No structural edits.

## Risks and Mitigations

- Risk: Dark palette plus aggressive highlights can hurt readability.
  - Mitigation: Use disciplined contrast tiers and restrained accent usage.
- Risk: CTA color shift feeling off-brand in dark mode.
  - Mitigation: Keep amber reserved for primary action only.

## Validation Checklist

- Desktop:
  - Form and summary hierarchy is clear in dark mode.
  - Total and CTA are dominant.
- Mobile:
  - Stack retains clarity and touch-friendly rhythm.
- Accessibility basics:
  - Contrast and focus visibility remain strong on dark surfaces.

## Deliverable

One stylesheet update to `template-3/styles.css` aligned with this dark CRO styling-only specification.
