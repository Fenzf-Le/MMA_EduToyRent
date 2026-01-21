# MMA_EduToyRent — Toy Store Mobile App (Assignment)

A React Native assignment project: a toy store mobile app with simple e-commerce interface for educational purposes.

## Technologies
- Framework: React Native
- JavaScript (primary)
- TypeScript (limited usage)
- Expo

## Requirements
- Node.js (>= 14 recommended)
- npm or yarn
- For Expo:
  - expo-cli (optional globally: `npm install -g expo-cli`)
  - Expo Go app on your iOS/Android device (for physical device testing)
- For React Native CLI (native builds):
  - Android Studio (Android SDK & emulator) for Android
  - Xcode (macOS) for iOS
  - Platform-specific setup: follow the official React Native environment docs

## Setup & Run

### Using Expo (recommended for development)
1. Clone the repository
   ```bash
   git clone https://github.com/Fenzf-Le/MMA_EduToyRent.git
   cd MMA_EduToyRent
   ```
2. Install dependencies
   ```bash
   npm install
   # or
   yarn
   ```
3. Start Expo
   ```bash
   npx expo start
   # or if you have expo-cli installed:
   expo start
   ```
4. Open the app
   - Scan the QR code with Expo Go (Android/iOS), or
   - Press `i` to open the iOS simulator (macOS + Xcode), or
   - Press `a` to open an Android emulator

### Using React Native CLI (native builds)
1. Ensure native prerequisites are configured (Android Studio / Xcode).
2. Install dependencies
   ```bash
   npm install
   # or
   yarn
   ```
3. Run on Android emulator/device
   ```bash
   npx react-native run-android
   ```
4. Run on iOS simulator (macOS)
   ```bash
   npx pod-install ios
   npx react-native run-ios
   ```

## Project Overview
```text
/MMA_EduToyRent
├── App.tsx
├── package.json
├── /assets         # Expo's images
├── /components     # Reusable UI components and Screen components
├── /storage        # MockAPI call and AsyncStorage configuration
└── README.md
```

## Features
- Browse a list of toys (product list)
- Product details screen
- Add to favorite
- Search and basic filtering
- MockAPI data

## Notes for Grading / Review
- This is an assignment project demonstrating React Native fundamentals: component composition, navigation, state management, and styling.
- If you intend to present or submit this assignment, highlight:
  - Which screens are implemented
  - Any trade-offs or missing features (e.g., no real backend, no authenticationor)
  - Key files to review (e.g., `src/components/Home.js`, `src/components/Detail.js`)

## License
MIT © Fenzf-Le
