<div align="center">
  <img src="assets/01_feature_graphic_1024x500.png" alt="Budget Buddy — Smart Daily Budget & Personal Finance" width="100%" />

  <br />
  <br />

  <h1>
    <img src="assets/00_app_icon_512x512.png" alt="Budget Buddy Icon" width="34" align="absmiddle" />
    &nbsp;Budget Buddy
  </h1>

  <p>
    <strong>Offline-First Personal Finance &amp; Smart Daily Budget App (Android &amp; iOS)</strong><br />
    <sub>تطبيق ذكي لإدارة الميزانية الشخصية والمصاريف اليومية — شغال أوفلاين بالكامل مع مزامنة سحابية اختيارية وآمنة</sub>
  </p>

  <p>
    <a href="https://amkh3092005-creator.github.io/budget-buddy-app/">
      <img src="https://img.shields.io/badge/Live_Showcase-Visit_Website-19C3A6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Showcase" />
    </a>
    <a href="https://github.com/amkh3092005-creator/budget-buddy-app/releases/download/v1.0.0/Budget_Buddy_v1.0.0_arm64.apk">
      <img src="https://img.shields.io/badge/Android_Beta-Download_v1.0.0_APK-0D9488?style=for-the-badge&logo=android&logoColor=white" alt="Download Android Beta APK v1.0.0" />
    </a>
    <img src="https://img.shields.io/badge/Google_Play-Coming_Soon-1F2937?style=for-the-badge&logo=google-play&logoColor=white" alt="Google Play Coming Soon" />
    <img src="https://img.shields.io/badge/App_Store-Coming_Soon-1F2937?style=for-the-badge&logo=apple&logoColor=white" alt="App Store Coming Soon" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/Languages-8_(RTL_%2F_LTR)-102825?style=flat-square" alt="8 Languages" />
    <img src="https://img.shields.io/badge/Currencies-155_ISO_4217-102825?style=flat-square" alt="155 Currencies" />
    <img src="https://img.shields.io/badge/Architecture-Flutter_%2B_Drift_%2B_Firebase-102825?style=flat-square" alt="Architecture" />
  </p>
</div>

---

## About Budget Buddy

**Budget Buddy** helps you take control of your monthly salary without messy spreadsheets. Enter your salary and commitments once, and the app calculates your **Safe Daily Limit** in real time—while tracking expenses, recurring bills, subscriptions, installments, savings goals, and personal debts.

- **Offline-First & Private**: Works 100% offline locally via **Drift (SQLite)** with zero ads and zero trackers.
- **Optional Encrypted Cloud Sync**: Sign in with **Google** or **Apple** via **Firebase Auth** to sync cleanly across devices with owner-isolated **Cloud Firestore** security rules.
- **Built for the World**: Supports **8 languages** (`AR / ar_EG`, `EN`, `DE`, `ES`, `FR`, `ID`, `TR`, `UR`) with full RTL/LTR layout and **155 world currencies** stored in exact integer minor units.

> **عن التطبيق:** يحوّل Budget Buddy راتبك الشهري والفواتير والاشتراكات والأقساط وأهداف الادخار إلى **حد يومي آمن وواضح** في ثواني، مع عمل كامل أوفلاين ومزامنة سحابية اختيارية، ودعم 8 لغات و 155 عملة، وحماية بالبصمة أو PIN.

---

## Download Android Beta (`v1.0.0`)

Try the early Android Beta release directly right now while **Google Play** and **App Store** listings are being finalized:

| Build Variant | Target Devices | Size | Download | SHA-256 Checksum |
|---|---|---|---|---|
| **ARM64 (Recommended)** | Modern 64-bit Android phones (`Android 7.0+`) | `30.2 MB` | [**Download Beta APK (`v1.0.0`)**](https://github.com/amkh3092005-creator/budget-buddy-app/releases/download/v1.0.0/Budget_Buddy_v1.0.0_arm64.apk) | `1D026DF8A1A1E55C38EC94B790E012D37C5E786457F99EF1C29AEF373AE71F82` |
| **ARMv7 (32-bit Legacy)** | Older 32-bit Android phones | `28.4 MB` | [Download 32-bit APK (`v1.0.0`)](https://github.com/amkh3092005-creator/budget-buddy-app/releases/download/v1.0.0/Budget_Buddy_v1.0.0_armeabi-v7a.apk) | `11653BE7430233D56C44B2FAC9457D5831313C8D83E427F792B710B0DCC74CA3` |

> Interactive Showcase Website (with 3D screenshot coverflow, bilingual EN/AR switcher & scroll animations): **[budget-buddy-app Live Showcase](https://amkh3092005-creator.github.io/budget-buddy-app/)**

---

## Official App Trailers (EN + AR)

Watch the 24-second `1080p` product tour directly on the showcase website (auto-switches between English and Egyptian Arabic voiceover with the page language):

- **Watch Live on Website**: https://amkh3092005-creator.github.io/budget-buddy-app/#trailer
- **English Trailer (MP4, `1080p`, 24s)**: [`assets/budget_buddy_trailer_en.mp4`](assets/budget_buddy_trailer_en.mp4)
- **Arabic Trailer (Egyptian Voiceover, MP4, `1080p`, 24s)**: [`assets/budget_buddy_trailer_ar.mp4`](assets/budget_buddy_trailer_ar.mp4)

---

## App Screenshots

<div align="center">

| Home & Safe Daily Limit | Subscriptions & Installments | Savings & Debts |
| :---: | :---: | :---: |
| <img src="assets/02_screenshot_1_home_1080x1920.png" width="240" alt="Home Dashboard" /> | <img src="assets/03_screenshot_2_subscriptions_1080x1920.png" width="240" alt="Subscriptions & Installments" /> | <img src="assets/04_screenshot_3_savings_1080x1920.png" width="240" alt="Savings Goals & Debts" /> |

| Visual Reports & Charts | 155 Currencies & 8 Languages | Privacy & Offline Sync |
| :---: | :---: | :---: |
| <img src="assets/05_screenshot_4_reports_1080x1920.png" width="240" alt="Reports & Analytics" /> | <img src="assets/06_screenshot_5_currencies_1080x1920.png" width="240" alt="Global Currencies" /> | <img src="assets/07_screenshot_6_security_1080x1920.png" width="240" alt="Security & Privacy" /> |

</div>

---

## Tech Stack Overview

- **Mobile App**: Flutter (`Dart ^3.5`), Material 3 (Light & Dark), Feature-First modular architecture
- **State & Navigation**: `flutter_riverpod` (`^2.6.1`), `go_router` (`^14.6.2`)
- **Local Storage**: SQLite via `drift` (`^2.22.1`) — 10 relational tables with soft-deletes and integer minor-unit precision
- **Backend & Sync**: Firebase Auth (Google & Apple Sign-In), Cloud Firestore bidirectional sync (`SyncService`), strict owner-scoped `firestore.rules`
- **Charts & Native Features**: `fl_chart`, biometric/PIN lock (`local_auth`), scheduled notifications (`flutter_local_notifications`), Home Screen Widget (`home_widget`)
- **Automated Testing**: 30 automated test suites (calculators, repositories, UI flows, localization QA, and two-device sync)

---

## Official & Google Play Legal Links

- **Live App Showcase & Download**: https://amkh3092005-creator.github.io/budget-buddy-app/
- **Privacy Policy**: https://amkh3092005-creator.github.io/budget-buddy-app/privacy-policy.html
- **Account & Data Deletion**: https://amkh3092005-creator.github.io/budget-buddy-app/account-deletion.html
- **Terms of Use**: https://amkh3092005-creator.github.io/budget-buddy-app/terms.html
- **Contact**: `support@n9studio.app`

> **Proprietary Notice**: This public repository hosts only the showcase website, store graphics, release APKs, and compliance pages. Application source code is private and **All Rights Reserved**.
