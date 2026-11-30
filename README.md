# 🌿 GreenYuva

> **Youth climate action, made local, social, and rewarding.**

GreenYuva is a Flutter app that helps students turn sustainability from a good intention into a campus habit. It brings climate learning, location-aware missions, community activity, reuse, and progress tracking into one place.

<p align="center">
  <img src="assets/images/logo.png" alt="GreenYuva logo" width="112" />
</p>

<p align="center">
  <a href="https://github.com/vallabhatech/greenyuva"><img alt="Repository" src="https://img.shields.io/badge/GitHub-GreenYuva-181717?logo=github"></a>
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Backend-FFCA28?logo=firebase&logoColor=222">
  <img alt="Platforms" src="https://img.shields.io/badge/Platforms-Android%20%7C%20Web-2E7D32">
  <img alt="License" src="https://img.shields.io/badge/License-not%20specified-lightgrey">
</p>

<p align="center">
  <a href="#-at-a-glance">Overview</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-getting-started">Getting started</a>
</p>

---

## 🌱 At a glance

| | |
|---|---|
| **What it is** | A student-focused climate education and campus action app |
| **Built with** | Flutter, Dart, Firebase Authentication, Cloud Firestore |
| **Also integrates** | Google Maps, Gemini API, Supabase (optional configuration), location services |
| **Targets in this repository** | Android and Flutter Web |
| **Primary audience** | Students, campus communities, and sustainability clubs |
| **Core loop** | Discover → learn or act → share/verify → track progress |

GreenYuva groups its experience into named modules: **GreenRush** for map-based missions, **YuvaSense** for environmental learning and information, **YuvaVibe** for community activity, **YuvaSwap** for campus reuse, **YuvaSathi** for AI-assisted learning, and **GreenKarma** for points and progress.

## ✨ Features

| Module | What students can do | Relevant code |
|---|---|---|
| **GreenRush** | Explore campus eco-action hubs, view missions, use location-aware maps, and follow mission progress | `lib/screens/climagame_screen.dart`, `lib/services/climagame_service.dart`, `lib/models/ecore.dart` |
| **YuvaSense** | Explore quizzes, environmental case studies, air-quality information, and disaster-related content | `lib/screens/climasights_screen.dart`, `lib/services/aqi_service.dart`, `lib/services/news_service.dart` |
| **YuvaVibe** | Browse campus posts, create community content, and participate in activity-oriented spaces | `lib/screens/community_screen.dart`, `lib/services/post_service.dart` |
| **YuvaSwap** | Browse or create listings for pre-owned campus items and request an exchange or giveaway | `lib/screens/yuvaswap_screen.dart`, `lib/services/yuvaswap_service.dart` |
| **YuvaSathi** | Ask climate and sustainability questions; the app can use Gemini when configured and has contextual fallback responses | `lib/screens/ai_chat_screen.dart`, `lib/services/ai_service.dart` |
| **GreenKarma** | View points, streaks, activity, and leaderboard-style progress | `lib/models/user.dart`, `lib/services/reward_service.dart`, `lib/screens/leaderboard_screen.dart` |
| **Accounts & profiles** | Register/sign in, maintain a profile, and associate a user with a school | `lib/screens/auth_screen.dart`, `lib/services/user_service.dart` |
| **Verification & moderation** | Submit activity proof and provide admin-facing verification or moderation screens | `lib/services/verification_service.dart`, `lib/screens/admin_verification_screen.dart`, `lib/screens/admin_moderation_dashboard_screen.dart` |

> **Integration note:** Feature availability depends on Firebase project configuration, device permissions, network access, and optional API credentials. Some services deliberately fall back to local or sample content when a live source is unavailable.

## 🖼️ Screenshots

The repository includes these app captures:

| Home & community | Climate learning | Campus action |
|---|---|---|
| ![Home dashboard](screenshots/showcase/01_home_dashboard.png) | ![YuvaSense quizzes](screenshots/showcase/10_yuvasense_quizzes.png) | ![GreenRush radar map](screenshots/showcase/08_greenrush_radar_map.png) |
| ![Community actions](screenshots/showcase/04_community_actions.png) | ![Disaster tracker](screenshots/showcase/11_disaster_tracker.png) | ![Campus activities](screenshots/showcase/14_campus_activities.png) |

More screens are available in [screenshots/showcase](screenshots/showcase) and [screenshots](screenshots).

## 🧭 Use cases

| User | Goal | Typical path |
|---|---|---|
| Student | Find a practical sustainability activity | Open GreenRush → choose a campus hub → review a mission → complete and submit proof where the flow supports it |
| Student | Learn about climate topics | Open YuvaSense → choose a quiz or case study → complete the learning activity |
| Student | Reuse useful campus items | Open YuvaSwap → filter/search listings → review an item → request or coordinate an exchange |
| Student | Ask a climate question | Open YuvaSathi → ask a question → receive a configured AI response or contextual fallback |
| Student group | Share an initiative | Use YuvaVibe/community screens to publish or engage with campus posts and activities |
| Campus moderator | Review participation | Use the admin verification or moderation screens to inspect relevant submissions |

## 🏗️ Architecture

The app follows a feature-oriented Flutter structure: screens render the user interface, services handle application and data operations, and models represent the records exchanged by those layers.

```mermaid
flowchart TD
    U["Student or moderator"] --> UI["Flutter screens and widgets"]
    UI --> S["Feature services"]
    S --> M["Models and local preferences"]
    S --> F["Firebase Auth and Firestore"]
    S --> E["Optional external APIs"]
    E --> MAPS["Maps and location"]
    E --> AI["Gemini AI"]
    E --> AQI["AQI and climate news"]
    F --> UI
    M --> UI
```

### Main code areas

| Path | Purpose |
|---|---|
| `lib/main.dart` | Initializes app services, Firebase, optional integrations, routes, themes, and the root widget |
| `lib/screens/` | Feature pages and user flows |
| `lib/widgets/` | Reusable interface elements |
| `lib/services/` | Firebase access, AI, AQI, location, quizzes, activities, posts, rewards, and marketplace logic |
| `lib/models/` | User, mission, quiz, post, listing, verification, and other data models |
| `lib/utils/` | Environment configuration, Firebase helpers, map loading, migration/setup utilities, and performance helpers |
| `lib/theme/` | Shared visual themes |
| `assets/` | App imagery, icons, and sample quiz data |
| `android/` | Android host application and Gradle configuration |
| `web/` | Flutter Web entry point, manifest, and icons |
| `test/` | Flutter widget tests |

### Example: mission participation

```mermaid
sequenceDiagram
    actor Student
    participant Screen as GreenRush screen
    participant Service as ClimaGameService
    participant Store as Firestore
    Student->>Screen: Explore nearby hubs
    Screen->>Service: Load hubs and missions
    Service->>Store: Read mission and school data
    Store-->>Service: Available records
    Service-->>Screen: Models for map and cards
    Student->>Screen: Select a mission
    Screen-->>Student: Show mission details and next action
```

The exact data path depends on the screen and service. Some content can be locally supplied or cached, so the diagrams describe the broad application structure rather than a guarantee that every screen makes a live network request.

## 🧰 Tech stack

| Area | Technology |
|---|---|
| App framework | Flutter / Dart |
| Authentication | Firebase Authentication |
| Cloud data | Cloud Firestore |
| Local preferences | Shared Preferences |
| Maps & location | Google Maps Flutter, Geolocator, Geocoding, Flutter Map, LatLong |
| AI chat | Gemini API integration with contextual fallback |
| Optional backend integration | Supabase Flutter client |
| UI & media | Material, Google Fonts, SVG, Lottie, animations, cached images |
| Web hosting configuration | Firebase Hosting configuration in `firebase.json` |

For the package versions and complete dependency list, see [pubspec.yaml](pubspec.yaml).

## 🚀 Getting started

### Prerequisites

Install:

- Flutter SDK compatible with the Dart constraint in `pubspec.yaml`
- Android Studio or Android SDK for Android builds
- A Firebase project with Authentication and Firestore enabled for cloud-backed flows
- Git

For Web development, use a supported desktop browser. Google Maps, Gemini, and Supabase credentials are optional at build/run time, but the related features need their configuration.

### 1. Clone the repository

```bash
git clone https://github.com/vallabhatech/greenyuva.git
cd greenyuva
```

### 2. Install packages

```bash
flutter pub get
```

### 3. Configure Firebase

Firebase configuration files are excluded from this repository. Configure your own Firebase project locally; do not commit its Android config file or API keys:

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Enable the Firebase products used by your chosen flows, especially **Authentication** and **Cloud Firestore**. Review and deploy the included Firestore rules and indexes to your own Firebase project before using real user data:

```bash
firebase deploy --only firestore:rules,firestore:indexes
```

Do not expose service-account credentials in the app. Firebase client configuration is not a substitute for secure Firestore rules.

### 4. Add optional environment values

The app attempts to load a root `.env` file. No `.env.example` is currently included, so create `.env` yourself and add only the keys for integrations you plan to enable:

```dotenv
FIREBASE_WEB_API_KEY=
FIREBASE_ANDROID_API_KEY=
GEMINI_API_KEY=
GOOGLE_MAPS_API_KEY=
SUPABASE_URL=
SUPABASE_ANON_KEY=
NEWS_API_KEY=
GNEWS_API_KEY=
```

| Variable | Used for | Required? |
|---|---|---|
| `GEMINI_API_KEY` | Gemini-backed YuvaSathi responses | Optional; fallback responses exist |
| `GOOGLE_MAPS_API_KEY` | Google Maps configuration, especially Web maps | Optional; map behavior may be limited without it |
| `SUPABASE_URL` and `SUPABASE_ANON_KEY` | Optional Supabase initialization | Optional |
| `NEWS_API_KEY` | NewsAPI integration path | Optional; currently disabled by an in-code feature flag |
| `GNEWS_API_KEY` | GNews climate-news integration | Optional |

Restrict provider keys to the platforms, APIs, and origins that need them. Do not commit private keys or service-account files.

### 5. Run the app

Android emulator or connected device:

```bash
flutter run
```

Flutter Web:

```bash
flutter run -d chrome
```

List available targets with:

```bash
flutter devices
```

### 6. Build

Android APK:

```bash
flutter build apk --release
```

Web bundle:

```bash
flutter build web --release
```

The repository also contains `build_android_optimized.bat` for a Windows Android build workflow. Review the script before running it in your environment.

## 🧪 Tests and analysis

Run the existing Flutter checks locally:

```bash
flutter analyze
flutter test
```

The repository currently contains a widget test at `test/widget_test.dart` and a standalone map performance script at `test_map_performance.dart`. These checks have not been run as part of this documentation update.

## 🔐 Data and permissions

- Location is used by location-aware features. The location service requests permission and falls back to the configured campus coordinates when location is unavailable or denied.
- Firestore access is controlled by [firestore.rules](firestore.rules); review these rules against your actual deployment and role model.
- Optional AI and news providers receive relevant requests over the network when enabled.
- Keep credentials out of source control. Use platform restrictions for client-side API keys and server-side secret storage for privileged credentials.
- Sample and fallback content may appear when remote data or credentials are missing; check the UI context before treating a value as live data.

## 🗂️ Repository map

```text
greenyuva/
├── android/                 # Android application shell
├── assets/
│   ├── data/                # Sample quiz data
│   ├── icons/
│   └── images/
├── lib/
│   ├── models/              # Domain data models
│   ├── screens/             # App pages and feature flows
│   ├── services/            # Data and integration services
│   ├── theme/
│   ├── utils/
│   └── widgets/
├── screenshots/             # App captures and showcase
├── test/                    # Flutter tests
├── web/                     # Flutter Web shell
├── firebase.json
├── firestore.rules
├── pubspec.yaml
└── README.md
```

## 🛣️ Project notes

- The app contains both live integration code and sample/local fallback paths. Configure and validate each service independently before a public deployment.
- Push notifications are represented by a preference and notification service interface; the current service implementation logs notification content rather than delivering operating-system push notifications.
- External data providers may change their APIs, quotas, and availability. Handle unavailable data gracefully and show users when content is sample or cached.
- Current tests should be reviewed as the app evolves; keep widget tests aligned with GreenYuva screens and flows.

## 🤝 Contributing

Contributions are welcome.

1. Open an issue describing the bug, idea, or proposed change.
2. Keep changes focused and follow the existing Dart/Flutter structure.
3. Run `dart format .`, `flutter analyze`, and relevant tests.
4. Include screenshots for user-interface changes.
5. Submit a pull request with a clear summary and testing notes.

## 📄 License

A license file is not currently present in this repository. Add a license before redistributing or reusing the project.

---

<p align="center">
  Built to help campus communities turn small green choices into visible collective action 🌍
</p>
