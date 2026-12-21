<div align="center">

<img src="docs/assets/icon.png" width="112" alt="AlphaGuard AI icon" />

# AlphaGuard AI

**A family safety app for Android, with a parent mode and a child mode in one app.**
It keeps children safe without spying on them.

> **This repository is only for downloading the AlphaGuard AI Android app.** It holds the APK (in Releases) and these notes.
> The source code is private and is not in this repository.

### [Download the Android app (APK)](https://github.com/bhuvan-somisetty/alphaguard-ai/releases/latest/download/AlphaGuard-AI.apk)

<sub>Android 7.0 or newer, 32-bit and 64-bit phones. Free. Updates arrive inside the app.</sub>

</div>


## ✦ What it does

**Parent phone**

- **Live map** of each child with saved places (home, school) and arrive, leave and late alerts.
- **SOS**: full-screen alarm with the child's location, front and back camera pictures, and the nearest police and hospitals.
- **Screen time and apps**: daily limit, bedtime, per-app limits, extra time, install approvals. Every rule change needs the parent's PIN or fingerprint.
- **Check in**: live camera, live screen, live audio, ring the phone, flashlight. The child always sees the request.
- **DISHA AI**: ask anything about your child from real data, plus daily and Saturday weekly reports (PDF).
- **Chat and calls**: messages, photos, voice notes, voice and video calls.

**Child phone**

- A home of their own: a big SOS button, mood check-in, **Walk me home**, **Get me out** (a pretend call to leave an uncomfortable place), to-dos, rewards, XP levels, trust levels and a time bank.
- **DISHA** for homework help and routines.
- A page that says exactly what the parent can and cannot see.

## ✦ Try it

1. Tap **Download the Android app** above and open the file.
2. If Android asks, allow installs from your browser, then tap **Install** (the app is not on the Play Store yet, so Android shows a warning).
3. Open AlphaGuard and choose **Parent** to create an account, or **Child device** on a second phone and connect it with the parent's QR or 6-digit code.

> The demo server runs on a free plan and sleeps when idle, so the first action after a while can take about 50 seconds.
>
> This download is the demo build. App lock and the website filter use an Android accessibility service, which Google Play Protect blocks for apps installed from a browser, so they are left out here and come with the full version.

## ✦ Built with

| | |
|---|---|
| App | React Native, Expo (SDK 58), TypeScript, Expo Router, Reanimated, Skia, MapLibre |
| Native | Own Kotlin module: accessibility-based app lock, usage stats, device admin, step counter |
| Backend | Node.js, Express, Socket.IO, PostgreSQL (Neon), hosted on Render |
| Realtime | LiveKit voice and video, Firebase Cloud Messaging |
| AI | DISHA on an OpenAI-compatible API (Groq) |
| Updates | Expo EAS Update (over the air) |


<div align="center"><sub>Built by <a href="https://github.com/bhuvan-somisetty">Bhuvan Somisetty</a></sub></div>
