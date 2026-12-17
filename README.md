# BantayGastos Android

Offline-first Android expense monitoring with receipt verification and fraud detection for individuals, student organizations, and Philippine MSMEs.

## MVP

- Unified ledger for cash, e-wallet, and bank transactions
- On-device receipt OCR with Google ML Kit
- Duplicate receipt detection using image hash, reference number, amount, and date
- Human review of flagged expenses; no approval queue in the MVP
- SHA-256 hash-chained audit trail with Firestore sync
- PDF and CSV reports for verified, flagged, and rejected claims

## Implementation language

The Android application source must be written strictly in Java. Kotlin source files are not permitted in the app module.

## Stack

Java, Android Views and XML layouts, Material 3, Room/SQLCipher, CameraX, Google ML Kit, WorkManager, Firebase Authentication, Cloud Firestore, Vico, and BiometricPrompt.

## Project status

[Try the Dashboard prototype](https://www.figma.com/proto/K67ZqbdJ7AxqdQEMrTljqh/BantayGastos?node-id=19-3&starting-point-node-id=19%3A3) or [review all 12 flows in Figma](https://www.figma.com/design/K67ZqbdJ7AxqdQEMrTljqh/BantayGastos?node-id=19-2). The grayscale prototype has 66 screens and 299 interactions. It uses sample transactions and simulates scanning, saving, sync and exports. The Java Android MVP still needs implementation and device testing.

Dashboard opens first. Add expense requires only an item and amount. The raised Scan button opens Fraud Detection with Receipt and QR controls below the preview. Expenses puts Filter and Sort above the ledger. Analytics compares daily and weekly spending. Profile groups budget, payment, security, privacy and storage settings.

## Team

| Name | Role |
| --- | --- |
| Mark Dwayne P. Dela Cruz | Front End Developer |
| Joseph Gabriel Lontoc | Back End Developer |
| Elijah Sapla | Contributor |
