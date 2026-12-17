# BantayGastos Mobile Design System

This document is the visual source of truth for BantayGastos mobile UI and Figma work.

## Product and audience

BantayGastos helps individuals, student organizations, and Philippine MSMEs record spending, verify receipt evidence, detect possible duplicates, and understand financial activity offline.

The main mobile mode is operational. Users need to record an expense, scan a receipt or QR code, understand a possible match, and review spending quickly.

## Grayscale prototype

Open on Dashboard. Use one raised camera button labeled Scan between Expenses and Analytics. Keep Receipt and QR controls below the viewfinder. Present possible duplicates with a warning and side-by-side evidence. Use item and amount as the only required manual fields. Place Filter and Sort above the ledger. Use grayscale until the visual design phase.

## Visual direction

Use a calm, trustworthy fintech interface with spacious light surfaces, deep teal actions, clear financial numbers, and restrained depth. Let receipt evidence and transaction content carry the visual weight.

Use subtle warmth in the background and category accents in small functional moments. Keep the interface tactile through spacing, grouping, and purposeful motion.

## Semantic tokens

| Token | Value | Use |
| --- | --- | --- |
| `surface.page` | `#F7F9F8` | Main background |
| `surface.panel` | `#FFFFFF` | Grouped content |
| `surface.raised` | `#FFFFFF` | Floating controls and major cards |
| `brand.accent` | `#00695C` | Primary actions and active scan control |
| `brand.accent-container` | `#B2DFDB` | Selected and supporting surfaces |
| `text.primary` | `#263238` | Main content and amounts |
| `text.secondary` | `#607D7B` | Metadata and helper text |
| `status.verified` | `#2E7D32` | Verified state |
| `status.flagged` | `#EF8C00` | Possible issue state |
| `status.rejected` | `#C62828` | Rejected and destructive state |
| `status.info` | `#1565C0` | Sync and information state |

## Typography

Use Inter or the Android system sans-serif fallback. Use a consistent scale with a 24–28 px screen title, 18–20 px section title, 28–36 px primary amount, 15–16 px body text, and 13–14 px supporting text.

Use tabular numerals for amounts and analytics values where supported. Keep labels in sentence case. Check long merchant names and Philippine peso values at narrow widths.

## Component rules

- Use one primary filled action per view.
- Use outline icons by default and filled icons for selected navigation states.
- Use one icon family per surface and match icon stroke to adjacent text weight.
- Keep visible controls at least 48 dp tall or wide.
- Use 8 dp spacing for small controls, 12–16 dp for fields and rows, and 20–24 dp for major panels.
- Use restrained shadows for elevation and borders for structure or selected states.
- Apply concentric radii to nested surfaces.

## Screen rules

- Dashboard prioritizes spending, budget, recent expenses, and sync state.
- Expenses prioritizes search, filters, transaction rows, and manual entry.
- Fraud Detection opens directly to camera vision with Receipt and QR modes.
- Scan results show evidence rows, editable extracted fields, and a clear next action.
- Analytics shows readable spending comparisons and export controls.
- Profile uses grouped settings rows and sync information.

## Anti-slop floor

- No decorative gradients, glass effects, glows, or floating shapes without a product purpose.
- No invented metrics, testimonials, claims, or verification results.
- No repeated cards, eyebrows, tracked-capital labels, decorative dots, or emoji icons.
- No mixed icon families or inconsistent stroke weights.
- No color-only status communication.
- No clipped content, unreachable controls, missing focus states, or motion without reduced-motion behavior.
- No generated receipt image should visually compete with the verification result.

## Review record

Every approved screen should record its purpose, primary action, content source, required states, mobile width checked, and any intentional design exception.
