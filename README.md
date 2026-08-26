# AquaWatch

AquaWatch is a Flutter mobile application with a Firebase backend for crowdsourced water quality reporting, aquaculture pond assessment, and authority verification.

## Features

- Water quality submission for both general/drinking water and commercial fish pond samples (`pH`, `TDS`, `EC`, `Salinity`, `Temperature`, plus optional `DO`, `TAN`, `Nitrite`, and `Transparency` for aquaculture)
- Required photographic evidence upload with client-side image compression
- Automatic GPS capture with manual coordinate and Bangladesh district/thana selection fallback
- Potability scoring report with optional ML API prediction integration (`MlPredictionService`)
- Commercial fish pond diagnostic report with species suitability matching, toxicity checks, and remediation action steps (`FishWaterAiService`)
- Public OpenStreetMap view showing verified water quality stations (`GeoMap`)
- Authority portal with verification queue, spatial radius filtering, and FCM alerts for nearby submissions

## Tech Stack

- **Mobile App:** Flutter, Dart (`^3.10.1`), OpenStreetMap (`flutter_map`), `geolocator`, `geocoding`
- **Backend:** Firebase Authentication, Cloud Firestore, Firebase Cloud Messaging, Firebase Cloud Functions (TypeScript / Node 20)
- **Local / External APIs:** AquaWatch ML prediction API (`http://10.0.2.2:8000` on Android emulator or `http://localhost:8000`), OSM Nominatim geocoding, Catbox image upload

## Project Structure

```text
aquawatch/
  android/                  Android Gradle config and native manifest
  functions/                Firebase Cloud Functions (TypeScript)
    src/index.ts            Nearby-authority FCM notification trigger (50 km radius)
  ios/                      iOS Runner config
  lib/
    authentication/         Login, registration, password reset, location setup
    authority/              Admin dashboard, monitoring map, review queue, BD area data
    home/                   Role-aware home screen
    profile/                User profile and settings
    services/               Auth, Firestore readings, verification, ML, pond scoring, FCM
    visualize_data/         Public station map (GeoMap)
    water_quality_detection/ Potable and fish-pond data entry & report screens
    main.dart
  test/                     Unit and widget tests
```

## Getting Started

### Prerequisites

- Flutter SDK (Dart `^3.10.1`)
- Android Studio / Android SDK (JDK 17+)
- Node.js 20 and Firebase CLI (for Cloud Functions)

### Setup

1. Install Flutter dependencies:

   ```bash
   flutter pub get
   ```

2. Ensure Firebase configuration files are in place (`android/app/google-services.json` and `ios/Runner/GoogleService-Info.plist`).

3. Run static analysis and tests:

   ```bash
   flutter analyze
   flutter test
   ```

4. Run the app:

   ```bash
   flutter run
   ```

### Cloud Functions

```bash
cd functions
npm install
npm run build
```

Deploy functions using Firebase CLI:

```bash
firebase deploy --only functions
```
