# Grab&Go

**Pre-order, skip the line, ease the canteen rush.**

Grab&Go is a Flutter mobile app built to **lessen congestion and long queues in campus cafeterias** (Batangas State University). Students pre-order meals, pick a short pickup window, and collect at an express lane with a QR receipt — no waiting in the food line. Stalls prepare orders ahead of time against a live prep list, so the counter moves faster and crowds thin out during break time.

Built with Flutter + Firebase (Firestore + Auth). Version 1.0.0+1.

## Purpose
- Reduce crowding and queueing at the canteen during breaks
- Let students order ahead and collect at a dedicated express lane
- Give stalls a real-time prep list so food is ready at the chosen window

## Features
**Customer**
- Self-registration (Student / Employee / Visitor) and role-based login
- Browse stalls/dishes, dish photos, live tray stock counter
- Pick a 10-minute pickup window within the stall's own operating hours (7 AM–7 PM default); per-stall order limit
- Pay at counter only (GCash/QRPh coming soon)
- Receipt with a real QR code; pickup window + 10-minute grace period, then the order expires
- My Orders (Active / History), notifications, profile

**Stall admin**
- Prep list with live expiry (expired orders leave the queue automatically)
- Live camera QR scanner with flashlight (plus photo upload and manual order number fallback)
- Verify & claim flow; claimed receipts cannot be reused; "Claimed today" list
- Manage dishes (with photo upload), stock, and the stall's storefront photo + pickup schedule
- Sales and earnings reports with real CSV export via the share sheet

**Main admin**
- Dashboard (orders, sales, claimed, no-shows, sales by stall)
- Manage stalls, stall requests, accounts, reports
- Earnings share (18% to the app owner, 82% to the stall) and payouts

**Backend**
- Firebase Auth + Cloud Firestore with role-scoped security rules (`firestore.rules`)
- Per-campus separation (`campusId`), real-time listeners, session persists until explicit logout
- Live QR scanning (`mobile_scanner`), QR generation (`qr_flutter`), CSV export (`share_plus`)

## Setup
1. Install Flutter (stable, Dart SDK `^3.11.5`) and an Android SDK/emulator, or Chrome/Edge for web
2. `flutter pub get`
3. Firebase project `grab-go-60f46` is configured via `android/app/google-services.json` and `lib/src/firebase_options.dart`
4. **Publish the Firestore rules**: Firebase Console → Firestore Database → Rules → paste `firestore.rules` → Publish. This must be done before the app will boot past the splash
5. `flutter run` (Android/Web)

On first launch the app signs in/creates the built-in main admin and seeds the campus. The rules include a one-time bootstrap allowance for the built-in admin email.

**Built-in main admin:** `admin@gmail.com` / `Grab&Go#Admin2026` — change this password in Firebase Console before any real deployment (it is hardcoded in source). Delete/disable any old `admin@batstate-u.edu.ph` account in Firebase Authentication.

## Release
- `flutter test` and `flutter analyze` must be clean (9 tests)
- `flutter build apk --release` → `build/app/outputs/flutter-apk/app-release.apk`
- `flutter build web` → `build/web`
- Release signing uses `android/key.properties` + `android/grab_go-release.jks`, which are **git-ignored** and not in the repo — copy them securely to any PC that must build release APKs. Losing the keystore means you cannot update an installed release.

## Git workflow
- `main` — stable/release code (default branch)
- `testing` — QA/integration branch
- Work on `testing`, verify on device, then merge into `main` and push both

## Notes
- Pickup windows are generated per stall's hours; changing hours/limits applies to future windows
- Payments are counter cash only; money counts as earnings only when the stall marks an order Claimed
- Online-payment refunds are not implemented (they will only apply once GCash/QRPh goes live)
- Photos (dish + storefront) are stored as base64 inside Firestore documents to avoid extra services
