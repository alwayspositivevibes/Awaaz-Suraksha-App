<div align="center">

<img src="assets/app_logo.png" width="120" alt="Awaaz Suraksha Logo"/>

# 🛡️ Awaaz Suraksha — आवाज़ सुरक्षा

**Voice-First Emergency Safety App for Women in India**

![Military-Grade Security](https://img.shields.io/badge/Security-Military--Grade%20Architecture-critical?logo=shield&logoColor=white)
![AES-GCM Encrypted](https://img.shields.io/badge/Encryption-AES--GCM%20On--Device-success?logo=lock&logoColor=white)
![Gemini Antigravity](https://img.shields.io/badge/Built%20with-Gemini%20Antigravity-4285F4?logo=googlegemini&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/Hardened%20with-GitHub%20Copilot-8957E5?logo=githubcopilot&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-3.27.1-02569B?logo=flutter&logoColor=white)
[![Build Status](https://github.com/alwayspositivevibes/Awaaz-Suraksha-App/actions/workflows/build.yml/badge.svg)](https://github.com/alwayspositivevibes/Awaaz-Suraksha-App/actions)
![Android](https://img.shields.io/badge/Android-API%2024+-3DDC84?logo=android&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Made in India](https://img.shields.io/badge/Made%20with%20%E2%9D%A4%EF%B8%8F-India-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

> Built for the **Wispr Flow × Scaler AI Voice Hackathon (India Runs on Voice)** by **Team CTRL ALT ELITE**

[🐳 Quick Start (Docker)](#-quick-start-docker) • [📥 Download APK](#-download-apk) • [🛡️ Play Protect Guide](#️-google-play-protect--sideloading-notice) • [✨ UI & Features](#-ui--features) • [🔐 Military-Grade Security](#-military-grade-security--privacy-architecture) • [🤖 AI & Flutter Stack](#-gemini-antigravity-github-copilot--flutter-implementation)

</div>

---

## 🐳 Quick Start (Docker)

Run the interactive **AWAAZ SOS** web prototype in one command — **no `.env` file or secret API keys required**:

```bash
docker compose up
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser.

---

## 📥 Download APK

Download the pre-built Android APK directly from **[GitHub Releases](https://github.com/alwayspositivevibes/Awaaz-Suraksha-App/releases)** (or from the latest passing workflow run in **[Actions](https://github.com/alwayspositivevibes/Awaaz-Suraksha-App/actions)**):

| Variant | Artifact / Release File | Permissions & Alert Delivery | Recommended For |
| :--- | :--- | :--- | :--- |
| **Standard APK** | `awaaz-suraksha-standard-debug-apk` | **Zero `SEND_SMS` permission.** Opens pre-filled WhatsApp alerts + direct `tel:` emergency call buttons | General installation with minimal Android permissions |
| **Auto-SMS APK** | `awaaz-suraksha-autosms-debug-apk` | Includes opt-in native Android SMS bridge (`AwaazSmsPlugin`) + WhatsApp & `tel:` fallback | Full hands-free emergency SMS dispatch without manual taps |

### Installation Steps
1. Download the `.apk` from **[Releases](https://github.com/alwayspositivevibes/Awaaz-Suraksha-App/releases)** on your Android device.
2. Enable **Install unknown apps** for your browser or file manager (`Settings → Apps → Special app access → Install unknown apps → Allow`).
3. Tap the downloaded `.apk` to install.

---

## 🛡️ Google Play Protect & Sideloading Notice

When installing a `.apk` downloaded from GitHub, **Android / Google Play Protect may display a warning** (such as *"This app is unknown to Play Protect"* or *"This app can request access to sensitive data"*).

### Why This Happens (And Why the App Is Safe)
- **Third-Party Sideloading & Debug Signing:** Google Play Protect automatically flags any APK installed outside the Google Play Store that is signed with a debug/testing certificate rather than a Google Play Store key.
- **Legitimate Emergency Permissions:** Because Awaaz Suraksha is a hands-free safety app, it uses **Microphone** (offline wake-word detection & opt-in encrypted evidence), **Live GPS Location** (emergency coordinates), and **SMS** (in the Auto-SMS variant only). Play Protect warns on unverified APKs requesting these permissions as a standard Android security check.
- **Zero Malware, Zero Cloud, 100% Open Source:** Every line of Dart, Kotlin, and Web code in this repository is publicly auditable, processes speech locally offline, encrypts evidence with AES-GCM on-device, and has passed 3× security review (`SECURITY-REVIEW.md`) and automated CI gates.

> **How to proceed during installation:** Tap **More details → Install anyway** (or **Send for security check → Install**). If you prefer fewer permission prompts, install the **Standard APK** variant.

---

## 🎯 Problem We Solve

Every 16 minutes, a woman is harassed in India. Existing SOS apps require unlocking a phone and tapping tiny buttons — impossible during panic or physical restraint. **Awaaz Suraksha** activates hands-free with your voice, a shake, or a discreet hardware press, even when your phone is in your pocket.

---

## ✨ UI & Features

### 🗣️ Offline-First Voice Detection & Custom Wake Word
- **On-Device Speech Recognition:** Uses a local **`English (India; offline)`** speech model—voice commands never leave your phone.
- **Custom & Built-In Wake Phrases:** Set any custom wake word in Settings (default `"help"`), while `"Bachao"`, `"Help me now"`, and `"Emergency"` remain active at all times.
- **Hands-Free Deactivation:** Say **"Awaaz I'm safe"** or **"I'm safe"** to cancel countdowns or stop an active SOS.

### 🚨 Multi-Trigger SOS
| Trigger | How It Works |
| :--- | :--- |
| 🗣️ **Voice** | Say your custom wake phrase (`"help"`) or `"Bachao"` / `"Help me now"` |
| 👆 **Tap** | Tap the central **SOS — TAP TO ALERT** button |
| 📳 **Shake** | Shake phone **3× within 1.5 seconds** |
| 🤫 **Silent** | Hold the top-left shield logo for **3 seconds** (or press power/volume 3× rapidly) for stealth zero-sound dispatch |

### 🧭 4-Tab Safety Suite (`SOS` · `Vault` · `Tools` · `Contacts`)
- **SOS Tab:**
  - Live hardware readiness pills (**`Mic`**, **`GPS`**, **`BG Service`**) and real-time speech status indicator
  - One-tap Indian emergency helplines: **112** (Emergency) · **181** (Women) · **100** (Police) · **108** (Ambulance)
  - Quick-access **Test SOS** (Demo Mode) and **Fake Call** buttons, plus on-screen **Voice Wake Word**, **Silent SOS Mode**, **SOS Siren (Audio + Haptic)**, and **Shake to SOS** toggles
- **SOS ACTIVE Takeover Screen:**
  - Displays `SILENT` stealth indicator, live GPS coordinates with meter-level accuracy (`±13m`), **Open in Google Maps →**, direct per-contact **Call** & **WA** buttons, **CALL 112 — EMERGENCY**, and a full-width **I'M SAFE — CANCEL SOS** button
  - Dispatches structured emergency alerts containing exact Google Maps coordinates, accuracy radius, timestamp, and emergency helpline numbers
- **Vault Tab:**
  - **Audio Evidence Vault:** Opt-in SOS audio recorder encrypted on-device with **AES-GCM** (recording stays **OFF** by default until explicitly enabled in Settings)
  - **Incident Log:** Local chronological audit trail of every SOS trigger, shake detection, and cancellation event
- **Tools Tab:**
  - **Fake Incoming Call:** Realistic incoming call screen to exit unsafe situations safely—choose caller (**`Maa`**, **`Dad`**, **`Didi`**, **`Bhai`**, **`Friend`**, **`112 Control Room`**) and delay (**`Now`**, **`5s`**, **`10s`**, **`30s`**)
  - **24/7 Emergency Utilities:** One-tap navigation to **Nearest Hospital**, **Nearest Police Station**, **Women's Shelter / NGO**, and **24-hr Pharmacy**
- **Contacts & Settings:**
  - Add up to **5 trusted contacts** with strict `+91` 10-digit Indian phone validation
  - Configure **Demo Mode**, **Live Location Share**, **Encrypted audio evidence (AES-GCM)**, and the off-by-default **Contact test alerts** switch

---

## 🔐 Military-Grade Security & Privacy Architecture

Awaaz Suraksha is built on a **Zero-Trust, Air-Gapped Local-First Architecture** so sensitive location data, voice commands, and emergency recordings remain strictly under the user's physical control. Full audit findings and remediations are documented in **[`SECURITY-REVIEW.md`](SECURITY-REVIEW.md)**.

| Defense Layer | Military-Grade Implementation |
| :--- | :--- |
| **AES-GCM Encrypted Evidence Vault** | Opt-in emergency audio recordings are encrypted at rest on the device using **AES-GCM authenticated encryption**, protecting confidentiality and preventing file tampering. |
| **100% On-Device Offline Voice Processing** | Speech recognition runs locally via an on-device **Indian-English (`en-IN`) offline model**—zero audio streams are ever transmitted to cloud servers. |
| **Zero-Cloud, Zero-Telemetry Privacy** | **No backend servers, no user accounts, no analytics, and no third-party trackers.** All contacts, settings, and incident logs live strictly inside OS-sandboxed device storage. |
| **Dual-Layer Destination Firewall** | Trusted phone numbers undergo strict E.164 `+91` 10-digit regex validation in Dart and are **re-validated natively inside the Kotlin SMS bridge (`AwaazSmsPlugin.kt`)** before dispatch—blocking unauthorized SMS redirection. |
| **Injection-Proof JSON Serialization** | Contact records use structured JSON serialization with safe legacy migration instead of raw delimiter-separated strings, eliminating delimiter-injection vulnerabilities. |
| **Human-in-the-Loop Safe Guardrails** | Includes a 5-second abort window with voice override (`"I'm safe"`), **Demo Mode**, opt-in-only recording, and an **OFF-by-default Contact test alerts** toggle gated behind explicit user confirmation. |
| **Runtime Root & Integrity Detection** | Active device-integrity checks detect rooted or compromised Android environments and warn the user immediately. |
| **Least-Privilege Split APK Builds** | Distributed as **Standard APK** (zero `SEND_SMS` permission) and **Auto-SMS APK**, allowing users to choose the exact permission footprint they trust. |
| **3× Audited CI/CD Verification Gates** | Every commit passes GitHub Actions static analysis (`flutter analyze`), unit & security regression tests, scaffold reconstruction, and artifact integrity checks. |

---

## 🤖 Gemini Antigravity, GitHub Copilot & Flutter Implementation

Awaaz Suraksha was architected, built, and hardened through a multi-agent engineering workflow combining **Google Gemini Antigravity**, **GitHub Copilot**, and **Flutter**:

- **Google Gemini Antigravity (Agentic Architecture & Prototyping):** Used for end-to-end system architecture, 4-tab emergency UX design, offline-first PWA web-demo engineering (`web-demo/`), and cross-platform verification workflows.
- **GitHub Copilot (Security Hardening & CI/CD Auditing):** Used to execute 3× deep vulnerability scans (`SECURITY-REVIEW.md`), implement AES-GCM encrypted evidence storage, harden contact storage to JSON, build dual Dart + Kotlin SMS destination validation, add confirmation-gated test alerts, and stabilize GitHub Actions build/test gates.
- **Flutter & Native Kotlin (High-Reliability Mobile Core):** Built on **Flutter 3.27.1** and **Kotlin** to deliver low-latency offline wake-word listening (`flutter_foreground_task`), multi-sensor shake detection (`sensors_plus`), AES-GCM encrypted audio capture, and native Android telephony/SMS bridging.

---

## 🏗️ Architecture

```
Awaaz-Suraksha-App/
├── docker-compose.yml              # One-command container serving web-demo on port 3000
├── SECURITY-REVIEW.md              # 3x vulnerability audit & hardening verification report
├── lib/main.dart                   # 4-Tab Flutter Android App (SOS / Vault / Tools / Contacts + Settings)
│   ├── _SosBackgroundHandler       # Persistent background listener via flutter_foreground_task
│   ├── StorageService              # Hardened JSON SharedPreferences + safe legacy migration
│   ├── LocationService             # High-accuracy GPS (±meter precision) + network fallback
│   ├── RecordingService            # Opt-in AES-GCM encrypted audio evidence capture
│   ├── WhatsAppService             # Multi-contact wa.me & confirmation-gated test alerts
│   ├── SecurityService             # Runtime root & tamper detection
│   └── FakeCallScreen              # Realistic incoming call escape simulator
├── packages/awaaz_sms/             # Native Kotlin SMS bridge (AwaazSmsPlugin.kt) with destination firewall
├── android/ & MainActivity.kt      # Native Kotlin channel & least-privilege Android permissions
└── web-demo/                       # Zero-dependency offline-ready PWA for browser & Docker
    ├── index.html                  # Single-screen emergency UI + helplines + modals
    ├── styles.css                  # High-contrast dark safety theme
    ├── app.js                      # Web Speech API (en-IN), MediaRecorder, Geolocation & IndexedDB Vault
    ├── manifest.json               # Android Home Screen PWA manifest
    └── sw.js                       # Offline cache service worker
```

---

## 📦 Stack

| Layer | Technology |
| :--- | :--- |
| **AI Engineering Workflow** | Google Gemini Antigravity, GitHub Copilot |
| **Mobile Framework** | Flutter 3.27.1 (Dart 3.3+) |
| **Native Android** | Kotlin (`MainActivity.kt`, `AwaazSmsPlugin.kt`) |
| **Voice & TTS** | `speech_to_text 6.6.2` (Offline `en-IN` model), `flutter_tts 4.0.2`, Web Speech API |
| **Security & Cryptography** | On-device **AES-GCM** encryption, Dual Dart/Kotlin destination validation, Root detection |
| **Background & Sensors** | `flutter_foreground_task 8.11`, `sensors_plus 5.0.1` |
| **Location & Media** | `geolocator 13.0.2`, `record 6.0.0`, MediaRecorder API |
| **Web Demo & Container** | HTML5 / CSS3 / Vanilla JS PWA + Docker (`python:3.11-alpine`) |
| **CI / CD** | GitHub Actions (`build.yml` + Flutter 3.27.1 + Java 17 + `SECURITY-REVIEW.md`) |

---

## 🏃 Run & Build Locally

### Web Demo (Docker)
```bash
docker compose up
# App available at http://localhost:3000
```

### Android APK (Flutter)
```bash
flutter pub get
flutter build apk --debug --target-platform android-arm64
# APK output: build/app/outputs/flutter-apk/app-debug.apk
```

---

## 🏆 Hackathon

Built for the **Wispr Flow × Scaler AI Voice Hackathon — India Runs on Voice**

**Team CTRL ALT ELITE**

> *Made with ❤️ in India*

---

<div align="center">
<sub>Offline-ready · AES-GCM Encrypted · 100% On-Device Privacy · Military-Grade Local Isolation · Zero Tracking · Open Source</sub>
</div>
