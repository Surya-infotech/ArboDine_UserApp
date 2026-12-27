# ArboDine: Order & Dine (`arbodineuserapp`)

Customer mobile application for **ArboDine**, built with React Native and Expo (`expo ~58`).

## App Identifiers
- **Display Name:** `ArboDine: Order & Dine`
- **Package Name:** `arbodineuserapp` (`v1.0.0`)
- **Expo Slug:** `arbodine`
- **Expo Owner:** `arbordy-business-solutions-llp`
- **Android Package / iOS Bundle ID:** `com.arbodine.app`
- **Firebase Project:** `arbordy-business-solutions` (`google-services.json`)

## Prerequisites
- Node.js 20 LTS & npm
- Expo CLI / EAS CLI (`npm install -g eas-cli`)
- Local Android upload keystore & `credentials.json` (for local credentials EAS builds)

## Installation
```bash
npm install
```

## Configuration (`app.json`)
- `expo.extra.BACKEND_URL` — Currently set to `https://backend.arbodine.com` (change only if pointing to a local dev API)
- `expo.extra.eas.projectId` — Linked EAS project ID (`8b06f4ae-67ba-4b10-ade5-e524d143fccc`)

## Scripts & Builds
- `npm start` — Start Expo Metro bundler
- `npm run android` / `npm run ios` / `npm run web` — Launch target platform
- `npm run lint` — Run ESLint (`--max-warnings=-1`)
- `eas build -p android --profile preview` — Build internal APK (`eas.json`)
- `eas build -p android --profile production` — Build Play Store AAB (`app-bundle`)
