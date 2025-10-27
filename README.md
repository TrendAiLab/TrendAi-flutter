# Trend AI

A Flutter application for trending news and articles.

## How to Set Up

### Prerequisites
- Flutter SDK (version 3.8.0 or higher)
- Dart SDK
- Android Studio or Xcode (for mobile development)
- VS Code or Android Studio IDE

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd trendai_flutter
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Set up environment variables** (if needed)
   - Create a `.env` file in the root directory
   - Add any required configuration variables

4. **Run the application**
   ```bash
   flutter run
   ```

### Additional Setup

- **Generate code** (for freezed/json_serializable)
  ```bash
  flutter pub run build_runner build --delete-conflicting-outputs
  ```

- **Generate icons and splash screen**
  ```bash
  flutter pub run flutter_launcher_icons
  flutter pub run flutter_native_splash:create
  ```

## Folder Structure

```
trendai_flutter/
├── lib/
│   ├── core/                       # Core utilities and services
│   │   ├── network/               # Network configuration
│   │   ├── services/              # Core services
│   │   └── theme/                 # App theme configuration
│   ├── features/                   # Feature modules
│   │   ├── article_detail/        # Article detail screen
│   │   ├── bookmarks/             # Bookmarks feature
│   │   ├── chatbot/               # Chatbot feature
│   │   ├── home/                  # Home screen
│   │   ├── profile/               # User profile
│   │   ├── search/                # Search functionality
│   │   └── settings/              # Settings screen
│   ├── splash/                     # Splash screen
│   ├── utils/                      # Utility functions
│   │   ├── appwrite/              # Appwrite utilities
│   │   └── date_utils.dart        # Date helper functions
│   └── main.dart                   # Application entry point
├── assets/
│   ├── fonts/                      # Custom fonts (Inter)
│   ├── icons/                      # App icons and navigation icons
│   └── images/                     # Images and logos
├── android/                        # Android platform code
├── ios/                           # iOS platform code
├── web/                           # Web platform code
├── windows/                       # Windows platform code
├── linux/                         # Linux platform code
├── macos/                         # macOS platform code
└── pubspec.yaml                   # Project dependencies
```

### Key Directories

- **lib/features/**: Contains feature-based modules, each with its own view and logic
- **lib/core/**: Core functionality like network, services, and theme
- **assets/**: Static resources including fonts, icons, and images
- **Platform folders** (android/, ios/, etc.): Platform-specific code