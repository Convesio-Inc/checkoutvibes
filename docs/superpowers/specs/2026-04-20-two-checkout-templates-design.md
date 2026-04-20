# Two Checkout Templates Design

## Objective
Create two standalone checkout templates inspired by the provided references, with similar structure but clear stylistic variation:

1. Trust-focused + clinical template
2. Urgency + offer-focused template

Deliverable scope is HTML and CSS only, with no JavaScript and no external UI framework dependencies.

## Inputs and Inspiration
- Reference 1: ClickBank secure checkout layout and information hierarchy
- Reference 2: BioVerve checkout style and conversion framing

The templates should be similar in flow and checkout conventions, but not exact visual clones.

## Constraints
- Output files must be plain `.html` files.
- CSS must be embedded in each file (`<style>`), keeping files self-contained.
- No build tooling, components, templating system, or runtime dependencies.
- No JavaScript for interactions; all urgency cues are static text.
- Mobile responsive via simple CSS media queries.

## Deliverables
- `checkout-template-1.html`
- `checkout-template-2.html`

Each file contains complete semantic HTML and inline CSS.

## Template 1: Trust-Focused + Clinical

### Visual Direction
- Palette: white background, cool blues, neutral grays.
- Styling: subtle borders, generous spacing, clear section grouping.
- Tone: reassuring and professional.

### Layout
- Desktop: two-column layout.
  - Left column: checkout form.
  - Right column: order summary card.
- Mobile: single-column stack with summary flowing below form.

### Content Structure
1. Top trust strip
   - Secure checkout statement
   - Encryption reassurance
   - Support contact text
2. Customer Information section
   - Email field
3. Payment Information section
   - Card number
   - Expiration date
   - Security code
   - Cardholder name
4. Shipping Information section
   - Full name
   - Street address
   - Apt/suite/other (optional)
   - City
   - State/region
   - Zip/postal code
   - Country
5. Reassurance block beneath form
   - Guarantee language
   - Secure payment note
6. Order summary card
   - Product title
   - Pricing rows (subtotal, tax, total)
   - Optional add-on row
   - Primary `Pay Now` CTA
   - Terms acknowledgment text

## Template 2: Urgency + Offer-Focused

### Visual Direction
- Palette: high-contrast accent color for offer and CTA emphasis.
- Styling: stronger badges, prominent callouts, denser conversion messaging.
- Tone: action-oriented and promotional.

### Layout
- Uses the same high-level two-column pattern for familiarity.
- Desktop summary card uses sticky positioning to stay visible while scrolling.
- Mobile stacks to one column and removes sticky behavior naturally.

### Content Structure
1. Top urgency bar
   - Limited-time message
   - Static timer-like text (no script)
2. Offer highlight box
   - Normally price
   - Today price
   - Savings amount/percentage
3. Checkout form sections
   - Customer info
   - Payment info
   - Shipping info
4. Conversion support messaging
   - Concise guarantee/trust reminder
   - Terms acknowledgment near CTA
5. Summary card
   - Discount badge
   - Product and quantity line
   - Price breakdown
   - Strong contrasting `Pay Now` button

## Accessibility and Usability Requirements
- Every input has a visible text label.
- Clear heading hierarchy (`h1`, `h2` where appropriate).
- Sufficient color contrast for primary text and CTA buttons.
- Large tap targets for mobile usability.

## Out of Scope
- Payment processing integration
- Form validation logic
- Dynamic timers or inventory counters
- Multi-step checkout logic
- Analytics scripts and tracking tags

## Success Criteria
- Two templates are visually distinct while sharing checkout best-practice structure.
- Both templates are easy to edit by hand (copy, labels, product/pricing text).
- Both render cleanly on desktop and mobile without any dependency setup.
- Files remain simple and readable, with no system or framework complexity.

## Implementation Notes
- Use descriptive class names and minimal nesting.
- Keep CSS straightforward and colocated in each document.
- Avoid unnecessary abstractions to preserve clarity for direct editing.
