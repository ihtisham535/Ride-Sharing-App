# 🚖 RideBooking App

A comprehensive Flutter-based ride booking application with Firebase integration, featuring real-time location tracking, user authentication, and role-based access for riders and users.

## 📱 Features

- **User Authentication**
  - Email/Password Sign up and Login
  - Firebase Authentication integration
  - Password recovery functionality
  - Role-based access (Rider/User)

- **Real-time Location**
  - GPS location tracking
  - Interactive maps with Flutter Map
  - Geolocation services

- **User Experience**
  - Beautiful splash screens with carousel
  - Smooth animations with Animate Do
  - Loading indicators with SpinKit
  - Google Fonts integration
  - Image upload capabilities

- **Backend Integration**
  - Cloud Firestore for data storage
  - Cloudinary for image management
  - HTTP requests handling
  - Persistent data with SharedPreferences

## 🛠️ Prerequisites

Before you begin, ensure you have the following installed:

- **Flutter SDK** (3.0.0 or higher)
  - Download from: https://flutter.dev/docs/get-started/install
- **Dart SDK** (comes with Flutter)
- **Android Studio** or **VS Code** with Flutter extensions
- **Git** for version control
- **Firebase Account** (free tier works)
- **Active Internet Connection**

### Platform-Specific Requirements

#### For Android Development:
- Android Studio
- Android SDK (API level 21 or higher)
- Java JDK 11 or higher

#### For iOS Development (Mac only):
- Xcode 12 or higher
- CocoaPods
- iOS Simulator or physical iOS device

## 📦 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/ridebooking.git
cd ridebooking
cd ridebooking
```

### Step 2: Install Flutter Dependencies

```bash
flutter pub get
```

This will download all the required packages specified in `pubspec.yaml`.

### Step 3: Firebase Setup

1. **Create a Firebase Project**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Click "Add Project" and follow the setup wizard
   - Give your project a name (e.g., "RideBooking")

2. **Enable Firebase Authentication**
   - In Firebase Console, go to Authentication
   - Click "Get Started"
   - Enable "Email/Password" sign-in method

3. **Create Cloud Firestore Database**
   - In Firebase Console, go to Firestore Database
   - Click "Create Database"
   - Start in **test mode** (you can secure it later)
   - Choose a location closest to your users

4. **Configure Firebase for Android**
   - In Firebase Console, click on Android icon
   - Register app with package name: `com.example.ridebooking` (or your package name from `android/app/build.gradle.kts`)
   - Download `google-services.json`
   - Place it in `ridebooking/android/app/` directory

5. **Configure Firebase for iOS (if needed)**
   - In Firebase Console, click on iOS icon
   - Register app with bundle ID from Xcode
   - Download `GoogleService-Info.plist`
   - Place it in `ridebooking/ios/Runner/` directory

6. **Verify firebase_options.dart**
   - The file `lib/firebase_options.dart` should already exist
   - If not, run: `flutterfire configure`

### Step 4: Configure Permissions

**Android Permissions** (already configured in this project):
- Location permissions
- Internet access
- Camera and storage for image upload

**iOS Permissions** (check `ios/Runner/Info.plist`):
- Location permissions should be configured

### Step 5: Cloudinary Setup (Optional - for image uploads)

1. Create account at [Cloudinary](https://cloudinary.com/)
2. Get your cloud name and API credentials
3. Update the configuration in your code where Cloudinary is used

## 🚀 Running the Project

### Check Flutter Installation

```bash
flutter doctor
```

Fix any issues reported by Flutter Doctor before proceeding.

### Run on Android Emulator/Device

1. **Start an Android Emulator** or connect a physical device
2. **Verify device is connected:**
   ```bash
   flutter devices
   ```

3. **Run the app:**
   ```bash
   flutter run
   ```

### Run on iOS Simulator/Device (Mac only)

1. **Start iOS Simulator** or connect a physical device
2. **Install CocoaPods dependencies:**
   ```bash
   cd ios
   pod install
   cd ..
   ```

3. **Run the app:**
   ```bash
   flutter run
   ```

### Run on Web

```bash
flutter run -d chrome
```

## 🔧 Build for Production

### Android APK

```bash
flutter build apk --release
```

The APK will be generated at: `build/app/outputs/flutter-apk/app-release.apk`

### Android App Bundle (for Play Store)

```bash
flutter build appbundle --release
```

### iOS (Mac only)

```bash
flutter build ios --release
```

Then open the project in Xcode and archive it.

## 📁 Project Structure

```
ridebooking/
├── android/                  # Android native code
├── ios/                      # iOS native code
├── lib/
│   ├── main.dart            # App entry point
│   ├── firebase_options.dart # Firebase configuration
│   ├── models/              # Data models
│   ├── screens/             # UI screens
│   │   ├── auth/           # Authentication screens
│   │   ├── rider/          # Rider-specific screens
│   │   ├── user/           # User-specific screens
│   │   └── common/         # Common screens
│   ├── services/           # Business logic & services
│   ├── utils/              # Utility functions
│   └── widgets/            # Reusable widgets
├── assets/                  # Images and assets
├── pubspec.yaml            # Dependencies
└── README.md               # This file
```

## 📚 Key Dependencies

- `firebase_core` & `firebase_auth` - Firebase integration
- `cloud_firestore` - Cloud database
- `flutter_map` & `latlong2` - Map functionality
- `geolocator` - Location services
- `image_picker` - Image selection
- `cloudinary_public` - Image cloud storage
- `shared_preferences` - Local data persistence
- `google_fonts` - Custom fonts
- `animate_do` - Animations
- `flutter_spinkit` - Loading indicators
- `permission_handler` - Runtime permissions

## 🐛 Troubleshooting

### Common Issues:

1. **Firebase initialization error**
   - Verify `google-services.json` is in `android/app/`
   - Run `flutter clean` then `flutter pub get`

2. **Build failed on Android**
   - Check that you have Java JDK 11+ installed
   - Verify Android SDK is properly configured

3. **Location permissions not working**
   - Make sure permissions are declared in AndroidManifest.xml
   - Request runtime permissions in the app

4. **Packages not found**
   - Run: `flutter clean && flutter pub get`
   - Restart your IDE

5. **iOS build issues**
   - Run `pod install` in the ios folder
   - Clean build folder in Xcode

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📄 License

This project is available for use under standard software licensing terms.

## 👨‍💻 Developer Information

**Developer:** Ihtisham  
**Email:** ihtishamsajjad670@gmail.com  
**Phone:** +923089005419

---

### 📞 Support

For questions, issues, or contributions, please contact the developer or create an issue in the repository.

### ⭐ Show Your Support

Give a ⭐️ if this project helped you!

**Happy Coding! 🚀**
