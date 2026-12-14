# BantayGastos Android

Offline-first Android expense monitoring with receipt verification and fraud detection for individuals, student organizations, and Philippine MSMEs.

## MVP

- Unified ledger for cash, e-wallet, and bank transactions
- On-device receipt OCR with Google ML Kit
- Duplicate receipt detection using image hash, reference number, amount, and date
- Staff-to-owner approval workflow for flagged expenses
- SHA-256 hash-chained audit trail with Firestore sync
- PDF and CSV reports for verified, flagged, and rejected claims

## Stack

Kotlin, Jetpack Compose, Material 3, Room/SQLCipher, CameraX, Google ML Kit, WorkManager, Firebase Authentication, Cloud Firestore, Vico, and BiometricPrompt.

## Project status

Project setup initialized. Implementation follows the build order documented in the Obsidian vault under `BantayGastos/`.

## Team

| Name | Role |
| --- | --- |
| Mark Dwayne P. Dela Cruz | Front End Developer |
| Joseph Gabriel Lontoc | Back End Developer |
| Elijah Sapla | Contributor |
