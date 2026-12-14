# Technical Architecture

## Client

- Kotlin and Jetpack Compose with Material 3
- CameraX for receipt capture
- Google ML Kit text recognition for OCR
- Kotlin pHash implementation for image similarity
- Vico for charts
- BiometricPrompt with PIN fallback
- FLAG_SECURE for sensitive screens

## Persistence and sync

- Room over SQLite, protected with SQLCipher AES-256
- WorkManager for background synchronization
- Firebase Authentication for identity and roles
- Cloud Firestore for backup, shared state, and the latest audit-chain hash

## Minimum device

Android 8.0/API 26, 64-bit quad-core 2.0 GHz, 3 GB RAM, 150 MB free storage, and an 8 MP autofocus camera. Microphone is only needed for future voice logging.
