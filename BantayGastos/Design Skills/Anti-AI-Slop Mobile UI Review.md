# Anti-AI-Slop Mobile UI Review

This review adapts GeoFlora's visual refinement and interface review practices to prevent generic generated UI from entering BantayGastos.

## Before accepting a screen

- Can the screen's primary task be named in one sentence?
- Is there exactly one dominant action?
- Does every card, chip, icon, chart, and divider support a user decision?
- Are repeated rows genuinely useful, or are they filling space?
- Are spacing values consistent with the established scale?
- Do nested surfaces have intentional radius relationships?
- Do icons belong to the same family and match adjacent text weight?
- Does typography distinguish amount, merchant, metadata, and status?
- Are status colors semantic and paired with words or icons?
- Do the empty, loading, error, offline, and success states use the same visual language?
- Does the layout fit narrow screens without cramped text or clipped actions?
- Does the camera screen put the receipt and capture action first?

## Generated UI warning signs

- Random gradients used to create visual interest.
- Too many floating cards, badges, or decorative blobs.
- Excessive glassmorphism, blur, or glow.
- Large rounded containers with no meaningful grouping.
- Inconsistent corner radii across adjacent surfaces.
- Mixed icon libraries or inconsistent stroke weights.
- Generic charts with unlabeled or invented insights.
- Decorative headings that repeat the screen title.
- Buttons that use different visual weight for the same action.
- Placeholder copy that sounds like marketing text inside a product flow.
- Dense screens that require scrolling to reach the main action.
- AI-generated receipt imagery that looks more prominent than the verification result.

## Review order

1. Verify the user task and primary action.
2. Check navigation, return paths, and screen state.
3. Check hierarchy, spacing, and responsive fit.
4. Check typography and number formatting.
5. Check icon family, weight, size, and selected states.
6. Check surfaces, radii, shadows, and borders.
7. Check semantic colors and contrast.
8. Remove every element that does not help the task.

## BantayGastos-specific checks

- Fraud Detection opens directly to camera vision.
- Receipt and QR modes are easy to distinguish.
- Scan results explain matching signals in evidence rows.
- The interface says “Possible duplicate” or “Needs attention” when appropriate.
- Expense data survives the transition from scan result to expense form.
- Offline status is visible without disrupting expense entry.
- Analytics presents readable comparisons instead of decorative dashboard content.
