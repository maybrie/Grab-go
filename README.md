# Grab&Go

<p align="center">
  <a href="https://github.com/DenverCoder1/readme-typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=F57C00&center=true&vCenter=true&width=520&lines=Pre-order+your+meal+%F0%9F%8D%B1;Pick+a+10-minute+pickup+window+%E2%8F%B0;Show+your+QR+receipt+%F0%9F%A7%BE;Skip+the+line.+Grab+%26+Go!" alt="Typing animation">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/Firestore-F57C00?style=flat-square&logo=firebase&logoColor=white" alt="Firestore">
  <img src="https://img.shields.io/badge/version-1.0.0%2B1-F57C00?style=flat-square" alt="Version">
</p>

## 🌾About
<p align="center"> Grab&Go is a Flutter mobile app built to lessen congestion and long queues in campus cafeterias (<b>Batangas State University</b>). Students pre-order meals, pick a short pickup window, and collect at an express lane with a QR receipt, so there is no waiting in the food line. Stalls prepare orders ahead of time against a live prep list, so the counter moves faster and crowds thin out during break time. </p>

## 🎯Purpose
- Reduce crowding and queueing at the canteen during breaks
- Let students order ahead and collect at a dedicated express lane
- Give stalls a real-time prep list so food is ready at the chosen window

## 🔄How It Works

```mermaid
flowchart LR
  A([Student]) --> B[Browse stalls<br/>& dishes]
  B --> C[Pick a 10-min<br/>pickup window]
  C --> D[Get QR receipt]
  D --> E[Express lane]
  E --> F{Stall scans QR}
  F -->|Valid| G[Order claimed]
  F -->|Late| H[Order expires<br/>after 10-min grace]
```

## ✨ Features

### 🎒 Customer

| | Feature | What it means |
|---|---|---|
| 📝 | **Registration & login** | Self-register as Student, Employee, or Visitor, with role-based login. |
| 🍛 | **Browse & order** | Stalls, dish photos, and a live tray stock counter. |
| ⏰ | **Pickup windows** | Pick a 10-minute window within the stall's operating hours (7 AM to 7 PM default), with a per-stall order limit. |
| 💵 | **Payment** | Pay at the counter only. GCash/QRPh coming soon. |
| 🧾 | **QR receipt** | A real QR code. Valid for the pickup window plus a 10-minute grace period, then the order expires. |
| 📦 | **My Orders** | Active and History tabs, notifications, and profile. |

### 🧑‍🍳 Stall Admin

| | Feature | What it means |
|---|---|---|
| 📋 | **Prep list** | Live expiry: expired orders leave the queue automatically. |
| 📷 | **QR scanner** | Live camera scanner with flashlight, plus photo upload and manual order number as fallbacks. |
| ✅ | **Verify & claim** | Claimed receipts cannot be reused. A "Claimed today" list is included. |
| 🍽️ | **Manage dishes** | Photo upload, stock, storefront photo, and pickup schedule. |
| 📊 | **Reports** | Sales and earnings reports with real CSV export via the share sheet. |

### 🛠️ Main Admin

| | Feature | What it means |
|---|---|---|
| 📈 | **Dashboard** | Orders, sales, claimed, no-shows, and sales by stall. |
| 🏪 | **Management** | Manage stalls, stall requests, accounts, and reports. |
| 💰 | **Earnings share** | 18% to the app owner, 82% to the stall, plus payouts. |

## ⚙️Backend

- Firebase Auth and Cloud Firestore with role-scoped security rules (firestore.rules)
- Per-campus separation (campusId), real-time listeners, and sessions that persist until explicit logout
- Live QR scanning (mobile_scanner), QR generation (qr_flutter), and CSV export (share_plus)

## 🌱Run It Locally

1.Setup
- Install Flutter (stable, Dart SDK `^3.11.5`) and an Android SDK/emulator, or Chrome/Edge for web
- `flutter pub get`
- Firebase project `grab-go-60f46` is configured via `android/app/google-services.json` and `lib/src/firebase_options.dart`
- **Publish the Firestore rules**: Firebase Console → Firestore Database → Rules → paste `firestore.rules` → Publish. This must be done before the app will boot past the splash
- `flutter run` (Android/Web)

> On first launch the app signs in/creates the built-in main admin and seeds the campus. The rules include a one-time bootstrap allowance for the built-in admin email.

**Built-in main admin:** `admin@gmail.com` / `Grab&Go#Admin2026` — change this password in Firebase Console before any real deployment (it is hardcoded in source). Delete/disable any old `admin@batstate-u.edu.ph` account in Firebase Authentication.

## 🚀 Release

| Task | Command |
|---|---|
| Tests (9 tests, must be clean) | `flutter test` |
| Static analysis (must be clean) | `flutter analyze` |
| Android APK | `flutter build apk --release` |
| Web build | `flutter build web` |

- The APK is written to `build/app/outputs/flutter-apk/app-release.apk` and the web build to `build/web`.
- Release signing uses `android/key.properties` and `android/grab_go-release.jks`. Both are git-ignored and not in the repo. Copy them securely to any PC that must build release APKs.

> [!CAUTION]
> Losing the keystore means you cannot update an installed release.

## 🌿 Git Workflow

| Branch | Purpose |
|---|---|
| `main` | Stable/release code (default branch) |
| `testing` | QA/integration branch |

Work on `testing`, verify on a device, then merge into `main` and push both.

```bash
git checkout testing
# make changes, test on a device
git checkout main
git merge testing
git push origin main testing
```

## 📝 Notes

- Pickup windows are generated per stall's hours. Changing hours or limits applies to future windows.
- Payments are counter cash only. Money counts as earnings only when the stall marks an order **Claimed**.
- Online-payment refunds are not implemented. They will only apply once GCash/QRPh goes live.
- Photos (dishes and storefront) are stored as base64 inside Firestore documents to avoid extra services.

## 🧑‍🤝‍🧑 The Team

<table align="center">
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/urmchaa"><img src="https://github.com/urmchaa.png" width="90" alt="Micha Rubala"></a><br>
      <b>Micha Rubala</b><br>
      <sub>@urmchaa</sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/maybrie"><img src="https://github.com/maybrie.png" width="90" alt="Ma. Bridget Faye Carubio"></a><br>
      <b>Ma. Bridget Faye Carubio</b><br>
      <sub>@maybrie</sub>
    </td>
    <td align="center" width="200">
      <a href="https://github.com/Jannashii"><img src="https://github.com/Jannashii.png" width="90" alt="Janna Alexis Raras"></a><br>
      <b>Janna Alexis Raras</b><br>
      <sub>@Jannashii</sub>
    </td>
  </tr>
</table>
