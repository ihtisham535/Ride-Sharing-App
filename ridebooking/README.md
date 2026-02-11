# 🚖 RideBooking - Flutter Application

A modern ride booking application built with Flutter, designed to connect riders with users for seamless transportation services.

## 🚗 Ride Booking Features

### For Users (Passengers)
- **Request Rides**
  - Real-time ride requests
  - Select pickup and drop-off locations on map
  - View available riders nearby
  - Track ride status in real-time

- **User Profile**
  - Manage personal information
  - View ride history
  - Save favorite locations
  - Upload profile pictures

- **Location Services**
  - Auto-detect current location
  - Interactive map with Flutter Map
  - Search for destinations
  - Route visualization

### For Riders (Drivers)
- **Accept Ride Requests**
  - View incoming ride requests
  - Accept or decline rides
  - Navigate to pickup location
  - Complete ride and update status

- **Rider Profile**
  - Vehicle information management
  - Driver verification
  - Earnings tracking
  - Ride history and statistics

### Authentication & Security
- Secure email/password authentication
- Password reset functionality
- Role-based access control
- User data privacy with Firebase

### Real-time Updates
- Live location tracking with Geolocator
- Real-time database sync with Cloud Firestore
- Push notifications for ride updates
- Dynamic map updates

## 🗂️ App Structure

### Screens
- **Authentication**
  - Login Screen
  - Signup Screen
  - Forgot Password Screen
  - Role Selection (Rider/User)

- **Rider Screens**
  - Rider Dashboard
  - Incoming Ride Requests
  - Active Ride View
  - Rider Profile

- **User Screens**
  - User Dashboard
  - Book Ride
  - Active Ride Tracking
  - User Profile

- **Common Screens**
  - Splash Screen with carousel
  - Profile Settings
  - Ride History

## 🛠️ Technical Stack

### Backend Services
- **Firebase Authentication** - Secure user authentication
- **Cloud Firestore** - Real-time NoSQL database for rides and user data
- **Cloudinary** - Cloud-based image storage for profile pictures
- **Geolocator** - GPS and location services
- **Flutter Map** - Interactive map with route visualization

### UI/UX Enhancements
- **Google Fonts** - Beautiful typography
- **Animate Do** - Smooth page transitions and animations
- **Flutter SpinKit** - Loading indicators
- **Carousel Slider** - Image carousels for onboarding
- **Permission Handler** - Runtime permission management

## 🎯 How It Works

1. **User Registration**
   - Users sign up and select role (Rider or User)
   - Profile creation with optional image upload
   - Firebase authentication secures the account

2. **For Passengers**
   - Open app and allow location access
   - View current location on map
   - Select destination
   - Request ride
   - Track rider in real-time
   - Complete ride and provide feedback

3. **For Riders**
   - Open app and go online
   - Receive ride requests
   - Accept request and navigate to pickup
   - Pick up passenger
   - Navigate to destination
   - Complete ride

## 📱 Quick Start

See the main project README in the parent directory for detailed setup instructions.

### Essential Commands

```bash
# Install dependencies
flutter pub get

# Run the app
flutter run

# Build release APK
flutter build apk --release
```

## 🔐 Firebase Collections Structure

### Users Collection
```
users/
  ├── userId/
      ├── name
      ├── email
      ├── role (rider/user)
      ├── phone
      ├── profileImage
      └── createdAt
```

### Rides Collection
```
rides/
  ├── rideId/
      ├── userId
      ├── riderId
      ├── pickupLocation
      ├── dropoffLocation
      ├── status (pending/active/completed)
      ├── fare
      └── timestamp
```

## 🧩 Key Services

- **AuthService** - Handles all authentication operations
- **LocationService** - Manages GPS and location updates
- **RideService** - Manages ride requests and updates
- **StorageService** - Handles image uploads to Cloudinary

## 📄 License

This project is developed for educational and commercial purposes.

## 👨‍💻 Developer Information

**Developer:** Ihtisham  
**Email:** ihtishamsajjad670@gmail.com  
**Phone:** +923089005419

---

For detailed setup instructions, refer to the main README in the root directory.

**Happy Riding! 🚗💨**

## 👨‍💻 Developer Information

**Developer:** Ihtisham  
**Email:** ihtishamsajjad670@gmail.com  
**Phone:** +923089005419

---

### Support

For questions, issues, or contributions, please contact the developer or create an issue in the repository.

**Happy Coding! 🚀**