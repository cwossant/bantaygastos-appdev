# Mobile Icon Rules

Adapted from the GeoFlora `better-ui` icon rules.

## Icon system

- Use one icon library or one custom icon family across a surface.
- Use outline icons for default states.
- Use filled icons for selected or active navigation states.
- Use `currentColor` so state colors come from semantic tokens.
- Use vector icons at every size. Do not use raster icons.
- Test every icon at its actual render size, especially 16 dp list and status icons.

## Stroke and sizing

| Adjacent text | Rendered stroke |
| --- | --- |
| Regular text | 1.5 px |
| Medium or semibold text | 2 px |
| Bold text or standalone action icon | 2.5 px |

- Inline icons should be approximately 1–1.25 times the adjacent text size.
- Use 24 dp as the standard control icon grid.
- Keep a minimum 48 dp touch target even when the visible icon is smaller.
- Match the visual weight of icons to the text beside them.

## BantayGastos mapping

- Dashboard uses a home outline and filled active state.
- Expenses uses a receipt or list icon.
- Fraud Detection uses a camera or scan frame icon and receives the strongest navigation emphasis.
- Analytics uses a chart icon.
- Profile uses a person outline and filled active state.
- Verified uses a check icon with a green label.
- Flagged uses an alert triangle with an amber label.
- Offline and sync states use explicit cloud or device icons with text.

Avoid mixing unrelated icon styles, using filled icons everywhere, or using icon-only controls without accessible labels.
