# BantayGastos handoff for T3 Code

## Start here

BantayGastos, also called GastosShield AI, is an offline-first Android expense monitoring app for individuals, student organizations, and Philippine MSMEs.

The first implementation target is a working Android MVP with five main destinations:

1. Dashboard
2. Expenses
3. Fraud Detection
4. Analytics
5. Profile

The first engineering pass should establish the app shell, navigation, local persistence, manual expense entry, and the camera-first Fraud Detection flow.

## Links

- GitHub repository: https://github.com/cwossant/bantaygastos-appdev
- Editable Figma file: https://www.figma.com/design/K67ZqbdJ7AxqdQEMrTljqh/BantayGastos
- Clickable Figma prototype: https://www.figma.com/proto/K67ZqbdJ7AxqdQEMrTljqh/BantayGastos?node-id=2-6&starting-point-node-id=2%3A6
- Obsidian vault folder: `/home/dwayne/Documents/ChatGPT/app dev/BantayGastos`
- Design source of truth: [[DESIGN]]
- Design skill index: [[Design Skills/README]]
- Flow checklist: [[Design Skills/BantayGastos Mobile Flow Checklist]]
- Anti-slop review: [[Design Skills/Anti-AI-Slop Mobile UI Review]]
- External design integrations: [[Design Skills/External Design Skill Integration]]

## Product behavior

### Dashboard

Show spending for the selected period, budget remaining, recent expenses, flagged expense count, and offline or sync status. Provide quick actions for manual expense entry and Fraud Detection.

### Expenses

Show the local expense ledger with search, filters, status, merchant, amount, category, payment method, date, and sync state. Manual entry starts here through `Add expense`.

### Fraud Detection

Fraud Detection opens directly into camera vision. The camera supports two modes:

- Receipt mode for receipt framing, capture, OCR, image hashing, reference matching, amount matching, and date matching.
- QR mode for reading QR data and comparing merchant, amount, date, and reference information.

The scan result must explain matching evidence in readable rows. Use labels such as `Possible duplicate`, `Needs attention`, `No local match`, or `Amount unreadable`. Never present an automated result as proof of fraud.

After a scan, pre-fill the expense form with extracted merchant, amount, date, payment method when available, reference number, receipt image, QR data when available, and the verification result.

### Analytics

Show a spending trend, category breakdown, payment method breakdown, verified versus flagged totals, date filters, and PDF or CSV export. Keep charts readable and tied to a user decision.

### Profile

Provide account details, organization information, budgets, categories, security, biometric unlock, sync and storage, privacy, help, and sign out.

## Core flows to implement

### Manual expense entry

`Dashboard or Expenses → Add expense → Amount → Merchant → Date → Payment method → Category → Review → Save locally → Expenses`

Validate required fields beside the field. Save the expense locally before attempting cloud sync.

### Receipt scan

`Fraud Detection → Camera opens immediately → Capture receipt → OCR and local checks → Scan result → Review expense → Save as verified or flagged → Expenses`

Include retake and gallery fallback. Let the user edit OCR values before saving.

### Possible duplicate

`Scan result → Possible duplicate → Compare current scan with saved entry → View saved expense, review flagged expense, or retake → Save flagged expense or return to scan`

Show the matching fields, such as amount, reference number, date, and image similarity result.

### Unclear receipt

`Scan result → Amount unreadable or incomplete → Retake receipt or enter details → Recheck → Review expense`

### QR scan

`Fraud Detection → Switch to QR → Read QR → No local match or possible match → Review expense → Save locally`

### Camera permission recovery

`Fraud Detection → Camera permission → Allow camera → Camera`

If denied, offer `Choose from gallery`, `Review permission`, and return to the main app.

## Technical requirements

- Kotlin
- Android Studio
- Jetpack Compose
- Material 3
- Android minimum API 26
- CameraX
- Google ML Kit text recognition
- Kotlin pHash or equivalent image hash implementation
- Room over SQLite
- SQLCipher with AES-256
- WorkManager
- Firebase Authentication
- Cloud Firestore
- Vico charts
- BiometricPrompt with PIN fallback
- `FLAG_SECURE` on sensitive screens

The app must work offline for manual entry, receipt scanning, duplicate checks, OCR review, and local logging. Network access is for backup and multi-device synchronization.

## Suggested implementation order

1. Create the Compose app shell and five-destination navigation.
2. Add the theme, semantic tokens, typography, icons, status components, and spacing from [[DESIGN]].
3. Add Room and SQLCipher local models for expenses, receipts, scan results, sync queue items, and audit events.
4. Build manual expense entry and expense list states.
5. Build CameraX receipt and QR capture.
6. Add ML Kit OCR review with editable extracted fields.
7. Add pHash, reference, amount, and date duplicate checks.
8. Add scan result states and pre-filled expense review.
9. Add WorkManager sync and visible offline states.
10. Add Firebase Authentication and Firestore backup.
11. Add Analytics and export.
12. Test on physical devices, including one near the minimum specification.

## UI implementation rules

- Use one primary filled action per screen.
- Keep Fraud Detection camera-first.
- Use one icon family and consistent stroke weights.
- Use semantic color tokens instead of raw component colors.
- Use accessible labels and at least 48 dp touch targets.
- Pair status color with a label or icon.
- Support loading, empty, error, offline, success, and flagged states.
- Keep content within safe areas and check narrow Android widths.
- Use illustrative data only when marked as sample data.
- Remove decorative gradients, glass effects, excessive cards, filler badges, invented metrics, and repeated headings.
- Treat the Figma file as the flow reference during the low-fidelity phase. Build behavior from the product requirements and this handoff.

## Prototype coverage

The Figma prototype contains 39 editable low-fidelity screens and 97 verified interactions. It includes Dashboard, Expenses, Analytics, Profile, manual entry, receipt scanning, QR scanning, duplicate matching, unclear receipt recovery, camera permission recovery, offline save states, settings states, and export previews.

Figma entry points are:

- Dashboard
- Camera permission
- Unlock sample account

The prototype uses simulated sample data and simulated scan, OCR, sync, and export states. These need real Android implementations.

## Decisions to preserve

- Approvals are removed from the main navigation and MVP flow.
- Analytics is the name used instead of Reports.
- Receipt capture belongs inside Fraud Detection.
- Fraud Detection opens the camera immediately.
- The main navigation has exactly five destinations.
- A flag means a possible issue and requires human review or correction.
- Unsynced records remain usable locally and display their sync state.

## Known documentation cleanup

`Build Plan.md` still contains the older phrase `approval workflow`. The approved product direction uses Fraud Detection review and flagged expense resolution. Update that note when the implementation plan is revised.

## Team

| Name | Role |
| --- | --- |
| Mark Dwayne P. Dela Cruz | Front End Developer |
| Joseph Gabriel Lontoc | Back End Developer |
| Elijah Sapla | Contributor |

## Completion criteria for the first code pass

- The app launches into the approved navigation shell.
- A user can create an expense without internet access.
- A user can open Fraud Detection and reach the camera immediately.
- A user can scan a receipt or QR code through a testable implementation path.
- OCR fields can be reviewed and edited.
- Duplicate checks produce an explainable possible-duplicate state.
- A scan result can pre-fill an expense and save it locally.
- Expenses display verified, flagged, and pending-sync states.
- The app does not implement an approval queue.
- The implementation is checked against the Figma flow and the Obsidian design rules.
