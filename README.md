# NutriScanner (mobile app)

A React Native (Expo) mobile app for scanning packaged food products and seeing a safety score based on their additives and processing level. This is the frontend for the [`nutriscanner`](https://github.com/devi-w-eya/nutriscanner) Spring Boot API — they're split into two repos (one backend, one mobile client), which is a perfectly normal way to organize it.

`React Native` · `Expo` · `React Navigation` · `AsyncStorage` · `Axios`

## What it does

- **Register / log in** (`LoginScreen`, `RegisterScreen`), or continue as a guest without an account.
- **Scan a barcode** with the camera (`HomeScreen`) → shows the product's score, color, and detected additives (`ScanResultScreen`).
- **Scan a label photo** when a barcode lookup doesn't have enough data (`LabelScanScreen`) → sends the photo to the backend, which reads the ingredients list via an AI vision model.
- **Ask the AI assistant** a question about a specific product's additives (`AIAssistantScreen`).
- **Favorites** and **scan history** (`FavouritesScreen`, `HistoryScreen`).
- **Profile** screen for account info / logout (`ProfileScreen`).

## Architecture

- **Expo + React Native**, navigation via `@react-navigation/stack`. `App.js` switches between an `AuthStack` (Login/Register) and an `AppStack` (everything else) based on whether a user is logged in (`AuthContext`, backed by `AsyncStorage`).
- **`src/api/api.js`** is the single Axios client for all backend calls. It attaches the locally stored `userId` as an `X-User-Id` header on every outgoing request (no server-verified session token is sent — see note below).
- **`src/context/AuthContext.js`** persists `userId`, `token`, `email`, and `fullName` in `AsyncStorage` after login/register, and restores them on app start. Also supports a "guest" mode with no backend account.

## Project structure

```
nutriscanner-front/
├── App.js                      Navigation: Auth stack vs. App stack
├── index.js                    Expo entry point
├── app.json                    Expo app config (name, icons, splash)
├── src/
│   ├── api/api.js              Axios client — all backend calls live here
│   ├── context/AuthContext.js  Login state, persisted in AsyncStorage
│   ├── constants/              colors.js, fonts.js — shared design tokens
│   └── screens/
│       ├── LoginScreen.js / RegisterScreen.js
│       ├── HomeScreen.js            Barcode scanning
│       ├── LabelScanScreen.js       Photo-based label scanning (camera)
│       ├── ScanResultScreen.js      Score + additive breakdown
│       ├── AIAssistantScreen.js     Chat with the additive assistant
│       ├── HistoryScreen.js / FavouritesScreen.js
│       └── ProfileScreen.js
└── assets/                     App icons & splash image
```

## Running it locally

**Requirements:** Node.js, Expo CLI (`npx expo ...`, no global install needed), and the [`nutriscanner`](https://github.com/devi-w-eya/nutriscanner) backend running somewhere reachable from your phone/emulator.

1. Install dependencies:
   ```bash
   npm install
   ```
2. **Point the app at your backend.** Right now the API base URL is hardcoded in `src/api/api.js`:
   ```js
   const BASE_URL = 'http://192.168.1.9:8081/api/v1';
   ```
   Change this to wherever your backend actually runs (your machine's current LAN IP if testing on a physical device, or `10.0.2.2` for the Android emulator talking to `localhost`). This is the #1 thing that will break for anyone else running this project.
3. Start the dev server:
   ```bash
   npx expo start
   ```
   Then open it on Android, iOS, or web from the Expo CLI menu (or scan the QR code with Expo Go).

