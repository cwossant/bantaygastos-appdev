# MVP Requirements

## Main navigation

Dashboard opens first, followed by Expenses, Fraud Detection (Scan), Analytics and Profile. Unlock, entry, review and export are supporting flows.

## Functional requirements

- Require only an item and a positive amount for manual entry.
- Place Filter and Sort above item and amount rows.
- Open the camera from the raised center button. Place Receipt and QR controls below the preview.

- Staff can record cash, e-wallet, and bank expenses.
- Users can assign categories and compare spending with budgets.
- Receipt text is extracted on-device and confirmed before saving.
- Duplicate checks combine image pHash with reference number, amount, and date.
- Flagged expenses are saved for human review and correction; they do not enter an approval queue.
- Audit events form a SHA-256 hash chain.
- Reports export verified, flagged, and rejected claims as PDF and CSV.

## Offline behavior

Receipt scanning, duplicate checks, and logging work without internet. Online access is used for backup and multi-device synchronization.
