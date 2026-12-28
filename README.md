# BoloAgent v2 — Android 14/15+ Lightweight AI Agent (Hindi + English + CSV)

A low-storage, low-CPU, zero-GPU Android AI agent written in Kotlin, updated for **Android 14 (API 34) & Android 15 (API 35)** with **CSV call list import/export**.

## What's New in v2 (Android 14+ & CSV)
- **CSV Import & Export (No Storage Permission Needed):** Uses Android Storage Access Framework (`OpenDocument` / `CreateDocument`), fully compatible with Android 14/15 Scoped Storage. Deduplicates entries and supports quoted fields.
- **Sequential Queue (`Next ▶`):** Step through imported CSV contacts one by one to Call, SMS, WhatsApp, Video Call, or Email.
- **Android 14/15+ Compliance:** `compileSdk = 35`, `targetSdk = 35`, edge-to-edge UI (`enableEdgeToEdge()` + window insets), predictive back callback, non-deprecated `SmsManager` & `Locale.forLanguageTag()`, optional hardware features (`required="false"`), and OEM-safe speech recognizer fallback dialog.

## Low Resource Footprint
- **APK Size:** ~8–12 MB (release build with R8 minification & resource shrinking)
- **GPU:** None required (no bundled local LLM weights)
- **RAM / CPU:** <100 MB typical RAM; uses Android's built-in `SpeechRecognizer` & `TextToSpeech` + offline Hindi/English/Hinglish parser.
- **Optional Gemini Fallback:** Add your API key and editable model name in **Settings** for complex phrasing.

## CSV Format
```csv
name,phone,email
Rahul Sharma,+919876543210,rahul@example.com
Priya Verma,9811122233,priya@example.com
Mummy,+919900112233,
```

## Build & Install
1. Open `BoloAgent-Android` in **Android Studio** (Ladybug / Hedgehog or newer).
2. Let Gradle sync.
3. Click **Build → Build Bundle(s)/APK(s) → Build APK(s)** (or run directly on a USB-connected phone).
4. Grant Microphone, Contacts, Phone, and SMS permissions when prompted.
5. Open **Settings** to pick your default video-calling app and language (`en-IN` or `hi-IN`).
