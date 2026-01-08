# Pool Service Pro - React Native Application

A comprehensive React Native Expo application for managing pool servicing operations, including employee scheduling, time-tracking, job management, and client communication.

## 🚀 Features

### Authentication
- ✅ Email/Password Login & Registration
- ✅ Biometric Authentication (FaceID/Fingerprint)
- ✅ Remember Me functionality
- ✅ Automatic Employee ID generation

### Dashboard/Home
- ✅ Large Clock In/Clock Out button
- ✅ Employee status tracking
- ✅ Theme switcher (Light/Dark/System)
- ✅ Quick stats display

### Profile
- ✅ Tracked hours dashboard (daily/weekly/monthly)
- ✅ Weekly schedule view
- ✅ Time off request form
- ✅ Emergency "Call In" feature

### Jobs & Customers
- ✅ Today's jobs list with status indicators
- ✅ Job details with supplies checklist
- ✅ AI-powered supply suggestions (placeholder)
- ✅ Before/After photo uploads
- ✅ Customer contact shortcuts (Call/SMS)
- ✅ Private notes for customers

### Maps
- ✅ Job location markers
- ✅ Get directions to job sites
- ✅ Current location tracking

## 🛠️ Tech Stack

- **Framework**: React Native with Expo (SDK 54)
- **Language**: TypeScript
- **Styling**: NativeWind (Tailwind for React Native)
- **Navigation**: React Navigation (Bottom Tabs + Stack)
- **State Management**: Context API
- **Backend**: Firebase (Auth, Firestore, Storage)
- **Maps**: react-native-maps
- **Authentication**: expo-local-authentication

## 📁 Project Structure

```
Frontend/
├── src/
│   ├── components/       # Reusable UI components
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Input.tsx
│   │   └── ClockButton.tsx
│   ├── screens/          # Screen components
│   │   ├── auth/
│   │   │   ├── SplashScreen.tsx
│   │   │   ├── LoginScreen.tsx
│   │   │   └── RegisterScreen.tsx
│   │   ├── jobs/
│   │   │   ├── JobsScreen.tsx
│   │   │   └── JobDetailScreen.tsx
│   │   ├── HomeScreen.tsx
│   │   ├── ProfileScreen.tsx
│   │   └── MapsScreen.tsx
│   ├── navigation/       # Navigation configuration
│   │   └── AppNavigator.tsx
│   ├── context/          # Global state management
│   │   ├── ThemeContext.tsx
│   │   └── AuthContext.tsx
│   ├── styles/           # Theme and styling
│   │   └── theme.ts
│   ├── types/            # TypeScript definitions
│   │   └── index.ts
│   └── utils/            # Helper functions
├── App.tsx
├── app.json
└── package.json

Backend/
├── firebase/
│   └── firebase.config.ts
└── ml-model/
    └── README.md
```

## 🎨 Color Palette

The app uses a water/pool-themed color scheme:

- **Primary**: `#0C0E1D` (Dark Water)
- **Secondary**: `#BADEDB` (Light Sky/Water)
- **Accent**: `#79F0B9` (Algae Green)
- **Backgrounds**: `#FCFCFC` (Light) / `#191B2F` (Dark)

## 🔧 Setup Instructions

### Prerequisites

- Node.js (v20+)
- npm or yarn
- Expo CLI
- Firebase account

### Installation

1. **Clone the repository** (if applicable)

2. **Navigate to Frontend directory**:
   ```bash
   cd Frontend
   ```

3. **Install dependencies** (already done):
   ```bash
   npm install
   ```

4. **Configure Firebase**:
   - Create a Firebase project at [https://console.firebase.google.com](https://console.firebase.google.com)
   - Enable Authentication (Email/Password)
   - Create a Firestore database
   - Enable Storage
   - Copy your Firebase config

5. **Create `.env` file**:
   ```bash
   cp .env.example .env
   ```
   
   Then edit `.env` and add your Firebase credentials:
   ```
   EXPO_PUBLIC_FIREBASE_API_KEY=your_api_key
   EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
   EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
   EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   EXPO_PUBLIC_FIREBASE_APP_ID=your_app_id
   ```

6. **Configure Google Maps** (for Android):
   - Get a Google Maps API key
   - Update `app.json` with your API key in `android.config.googleMaps.apiKey`

### Running the App

```bash
# Start Expo development server
npx expo start

# Run on iOS simulator
npx expo start --ios

# Run on Android emulator
npx expo start --android

# Run on web
npx expo start --web
```

## 📱 Testing

### Expo Go App

1. Install Expo Go on your iOS/Android device
2. Scan the QR code from the terminal
3. The app will load on your device

### Physical Device (Recommended for biometric testing)

Biometric authentication requires testing on a physical device as emulators/simulators don't support it properly.

## 🔑 Firebase Setup Details

### Firestore Collections

The app uses these Firestore collections:

- **users**: User profiles with employee IDs and clock-in status
- **timeEntries**: Clock in/out records for payroll
- **jobs**: Job assignments and details
- **customers**: Customer information and notes
- **timeOffRequests**: Time off requests from employees

### Security Rules

Set up Firestore security rules to ensure users can only access their own data.

## 🚀 Future Enhancements

- [ ] Implement ML model for supply suggestions
- [ ] Add real-time notifications for job assignments
- [ ] Implement admin dashboard
- [ ] Add offline mode support
- [ ] Integrate with payroll systems
- [ ] Add job analytics and reporting
- [ ] Implement push notifications

## 🎯 Key Features Details

### Clock In/Out System

- Separate from "Signed In" (app access) vs "Clocked In" (payroll tracking)
- Tracks exact clock in/out times
- Calculates total hours automatically
- Stores time entries in Firestore

### Theme System

- Three modes: Light, Dark, System Default
- Persists preference to AsyncStorage
- Automatic system theme detection
- Smooth transitions between themes

### Biometric Authentication

- Supports FaceID (iOS) and Fingerprint (Android)
- Requires initial password login
- Stores credentials securely
- Fallback to password authentication

## 📄 License

This project is proprietary software for pool service business management.

## 👥 Support

For support or questions about the application, contact your system administrator.
