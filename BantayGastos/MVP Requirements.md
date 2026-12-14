# MVP Requirements

## Screens

1. Login
2. Dashboard
3. Add expense
4. Camera capture
5. OCR review
6. Approval queue
7. Reports

## Functional requirements

- Staff can record cash, e-wallet, and bank expenses.
- Users can assign categories and compare spending with budgets.
- Receipt text is extracted on-device and confirmed before saving.
- Duplicate checks combine image pHash with reference number, amount, and date.
- Flagged claims enter an owner/admin approval queue.
- Audit events form a SHA-256 hash chain.
- Reports export verified, flagged, and rejected claims as PDF and CSV.

## Offline behavior

Receipt scanning, duplicate checks, and logging work without internet. Online access is used for backup and multi-device synchronization.
