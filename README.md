# 🍕 FOODIE - Food Delivery App

A modern Flutter-based food delivery application with Firebase backend integration, featuring user authentication, admin panel, and real-time order management.

## ✨ Features

### User Features
- **Onboarding Experience** - Welcome screens with app introduction
- **User Authentication** - Login/Signup with Firebase Auth
- **Food Categories** - Browse Pizza, Burgers, Ice Cream, and Salads
- **Food Details** - Detailed view of food items with descriptions
- **Shopping Cart** - Add items to cart and manage orders
- **User Profile** - Manage personal information
- **Wallet Integration** - Digital wallet for payments
- **Order Tracking** - Track order status and history
- **Password Recovery** - Forgot password functionality

### Admin Features
- **Admin Dashboard** - Dedicated admin panel
- **Food Management** - Add, edit, and manage food items
- **Order Management** - View and process customer orders
- **Image Upload** - Upload food images to Firebase Storage

## 🛠️ Tech Stack

- **Frontend**: Flutter (Dart)
- **Backend**: Firebase
  - Firebase Auth (Authentication)
  - Cloud Firestore (Database)
  - Firebase Storage (Image storage)
- **State Management**: StatefulWidget
- **Navigation**: Curved Navigation Bar
- **Local Storage**: SharedPreferences

## 📱 Screenshots

The app includes various screens showcasing:
- Onboarding screens (`screen1.png`, `screen2.png`, `screen3.png`)
- Food categories with visual icons
- Modern UI with custom fonts (Poppins)

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>=3.2.6 <4.0.0)
- Dart SDK
- Firebase project setup
- Android Studio / VS Code
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Food-Delivery-App-main
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Firebase Setup**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com/)
   - Enable Authentication, Firestore, and Storage
   - Download configuration files:
     - `google-services.json` for Android (place in `android/app/`)
     - `GoogleService-Info.plist` for iOS (place in `ios/Runner/`)

4. **Run the app**
   ```bash
   flutter run
   ```

## 📁 Project Structure

```
lib/
├── admin/                 # Admin panel screens
│   ├── add_food.dart     # Add food items
│   ├── admin_login.dart  # Admin authentication
│   └── home_admin.dart   # Admin dashboard
├── pages/                # User-facing screens
│   ├── bottom_nav_bar.dart
│   ├── details_page.dart
│   ├── forgot_pass_page.dart
│   ├── home_page.dart
│   ├── login_page.dart
│   ├── onboard_page.dart
│   ├── order_page.dart
│   ├── profile.dart
│   ├── signup_page.dart
│   └── wallet_page.dart
├── service/              # Backend services
│   ├── auth.dart        # Authentication service
│   ├── database.dart    # Firestore operations
│   └── shared_pref.dart # Local storage
├── widgets/              # Reusable components
│   ├── content_model.dart
│   └── widget_support.dart
└── main.dart            # App entry point
```

## 🔧 Dependencies

### Core Dependencies
- `flutter` - UI framework
- `firebase_core` - Firebase initialization
- `firebase_auth` - User authentication
- `cloud_firestore` - NoSQL database
- `firebase_storage` - File storage

### UI & Navigation
- `curved_navigation_bar` - Custom navigation bar
- `cupertino_icons` - iOS-style icons

### Utilities
- `shared_preferences` - Local data storage
- `image_picker` - Image selection
- `random_string` - Generate random strings

## 🔥 Firebase Configuration

The app uses Firebase for:
- **Authentication**: User login/signup
- **Firestore**: Store user data, food items, orders
- **Storage**: Upload and store food images
- **Real-time updates**: Live order tracking

## 🎨 UI/UX Features

- **Custom Font**: Poppins for modern typography
- **Material Design**: Following Flutter's design principles
- **Responsive Layout**: Adapts to different screen sizes
- **Image Assets**: High-quality food images and icons
- **Smooth Navigation**: Curved navigation bar for better UX

## 📱 Platform Support

- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Windows
- ✅ macOS

## 🔐 Security Features

- Firebase Authentication for secure user management
- Secure API key configuration
- Input validation and sanitization
- Protected admin routes

## 🚀 Deployment

### Android
```bash
flutter build apk --release
```

### iOS
```bash
flutter build ios --release
```

### Web
```bash
flutter build web --release
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact the development team

## 🔄 Version History

- **v1.0.0** - Initial release with core features
  - User authentication
  - Food browsing and ordering
  - Admin panel
  - Firebase integration

---

**Built with ❤️ using Flutter and Firebase**