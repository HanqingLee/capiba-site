# Capiba — Privacy Policy

**Effective Date:** December 31, 2026  
**Application:** Capiba (iOS, Bundle ID `com.hanqing.ledger`)  
**Maintainer:** Hanqing Li (Apache-2.0 Open-Source Project)

> **Plain-English Summary:** Capiba is an open-source, self-hosted (**Bring Your Own Server — BYOS**) iOS companion app. The developer does **not** operate a central cloud account system, does **not** include advertising, tracking, or third-party analytics SDKs, and does **not** collect, sell, or share your personal data. All data leaves your iPhone solely to the self-hosted server URL you explicitly configure (and to Apple system frameworks when you enable optional on-device features).

## 1. Architecture (Bring Your Own Server)

Capiba for iOS acts strictly as a client connecting over HTTPS to a Capiba server instance owned and operated by you.

- **No developer cloud backend:** There is no developer-hosted registration, account database, or telemetry collection server for App Store users.
- **Zero third-party tracking SDKs:** Capiba includes no ad SDKs, no IDFA / App Tracking Transparency tracking, no cross-app identifiers, and no third-party analytics or crash SDKs.
- **User-selected model providers:** Your self-hosted Capiba server forwards prompts only to the AI model APIs or local models you configure on your own server. Please review the privacy policies of any external model providers you choose to connect.

## 2. Where Your Data Goes

| Destination | Data Transmitted | Controlled By |
|---|---|---|
| **Your Self-Hosted Capiba Server** (URL entered on the Pairing screen) | Chat messages, attachments you send, saved workspace files, device pairing metadata (device name, model, iOS version, app version), outputs of optional device skills you invoke or approve, simplified Footprint summaries (only if Footprint and signal toggles are enabled), and sanitized client diagnostics/crash summaries (redacted of tokens, passwords, emails, phone numbers, chat content, and raw GPS). | **You** (the server operator). The app developer has zero access. |
| **Apple System Services** | Standard OS services you opt into: APNs push token delivery (if configured on your server), on-device Speech / Vision / NaturalLanguage processing, Apple Maps deep links, and local HealthKit / HomeKit / EventKit / Contacts / Photos storage. | Apple Inc., under Apple platform privacy terms. |
| **Temporary App Review Sandbox** (`demo.tap-yum.com`) | Used solely for Apple App Store Review testing with 100% synthetic sample data. Do not enter personal data on a demo server; demo data is ephemeral and periodically wiped. | Maintainer (isolated container with zero external messaging credentials). |

## 3. Regional Availability (China Mainland Excluded)

The initial App Store release of Capiba for iOS is offered in **English (en-US)** across international App Store territories. **Capiba is not offered or distributed on the China Mainland (CHN) App Store storefront.**

## 4. Device Permissions & Background Modes

All iOS permissions are **optional** and requested only when you enable or trigger a skill. You can pause all device skills globally or toggle each capability individually in **Settings -> Device Permissions & Safety**, or revoke access in iOS Settings.

- **Camera & Photo Library (Read / Add):** Capture receipts/documents, select photos to send to your server, run on-device OCR/vision, or save chat images. Photo GPS EXIF metadata is stripped by default unless you enable "Preserve photo location" in Settings.
- **Speech Recognition:** On-device transcription of user-selected audio files only. Live microphone recording is not used (`NSMicrophoneUsageDescription` is not requested).
- **Calendar (Full Access):** Reads event titles/times in requested ranges. After explicit in-app confirmation, Capiba may create or delete **only** events created by Capiba itself (ownership tracked locally).
- **Reminders, Alarms (AlarmKit) & Contacts:** Queries, creates, updates, or completes items solely on your explicit request.
- **Location (When In Use & Always) + Motion & Fitness:** Powers optional **Footprint** personal trip logging (**OFF by default**) and on-demand lookup. Raw GPS tracks remain locally on your iPhone; only simplified trip polylines or arrival/departure summaries sync to your own server according to your toggles. Motion pauses GPS when stationary and classifies travel mode locally.
- **Apple Health (Read & Write):** Strictly opt-in for personal wellness summaries (steps, heart rate, sleep, workouts, body metrics) or logging weight, water intake, or blood pressure. Never used for advertising, marketing, or data mining; not medical advice.
- **HomeKit, Bluetooth LE & NFC:** Optional on-device skills invoked only on explicit user request on a physical device.
- **Media & Apple Music:** Optionally reads currently playing metadata or controls playback on request.
- **Notifications & Background Modes:** `remote-notification` (push replies from your server), `fetch` (background refresh), `audio` (user-enabled headphone spoken reply playback), and `location` (user-enabled Footprint logging, OFF by default).

*Note:* WeatherKit is disabled in Release builds, and live microphone recording is not included.

## 5. On-Device Storage, Security & Diagnostics

- Pairing credentials are stored in the iOS Keychain; cached chat, saved files, and optional Footprint history reside inside the app's local sandbox.
- Traffic to your server uses standard HTTPS/TLS (local LAN networking is allowed only if you enter a local address).
- Built-in diagnostics and Apple MetricKit crash/hang summaries go strictly to your own server's `/app/v1/telemetry/events` endpoint after automatic redaction of Bearer tokens, API keys, passwords, emails, phone numbers, chat bodies, and GPS coordinates.

## 6. Data Retention, Erasure & Your Controls

- **Clear Media Cache:** **Settings -> Files & Privacy -> Clear Image & File Cache**.
- **Clear Footprint History:** **Settings -> Footprint & Frequent Places -> Clear All Local Footprint Data**.
- **Unpair & Erase Local Data:** **Settings -> Unpair / Switch Server -> Sign Out & Erase Local Footprint and Geofences**.
- **Server-Side Data:** Managed directly on your own self-hosted Capiba server instance.

## 7. Children's Privacy

Capiba is a general productivity app not directed to children under 13 (or applicable local age of consent). The developer does not knowingly collect personal data from children.

## 8. Open-Source Transparency & Policy Updates

Capiba is licensed under Apache-2.0 so you can inspect network calls, permission behavior, and telemetry sanitization directly in source code. Updates to this policy will be posted at this page with a revised Effective Date.

## 9. Contact

- **GitHub Issues:** https://github.com/HanqingLee/capiba/issues
- **Security Advisories:** https://github.com/HanqingLee/capiba/security/advisories
- **Support Page:** https://hanqinglee.github.io/capiba/support.html
- **Email:** hanqingdyx@gmail.com
