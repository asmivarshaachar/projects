# GatePass: QR Campus Entry App

Minor project (7th semester, November 2026), team of 2. **My part:** designing how the app looks and flows (UI and user flows), and presenting and demoing the full system at the final evaluation.

## What it does

GatePass replaces paper and ID-card checks at RV University's gates with a QR pass in an Android app built in Flutter.

- **Students and faculty** get a QR pass that keeps changing and is locked to their own phone, so a screenshot or an old code is rejected at the gate.
- **Security guards** scan passes with the phone camera. If a pass will not scan, they can scan the QR on the RVU ID card instead, and that lookup is logged.
- **Admins** approve new students, add gates, see a live log of entries and exits, and approve moving a pass to a new phone.

## Built with

Flutter (Dart), ML Kit barcode scanning, Google Sign-In
