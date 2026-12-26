# Meditation App

A Flutter wellness app with a Persian, right-to-left interface. The home screen brings together wellness categories such as suggested nutrition, exercise, meditation, and yoga, with a video-based meditation experience.

> Repository name: `Meditaion`

## Features

- Persian home screen and right-to-left layout.
- Wellness category cards for suggested diet, exercise, meditation, and yoga.
- Search-bar interface on the home screen.
- Dedicated meditation screen.
- Video playback page with play controls, looping, and playback options.
- SVG illustrations and icons.
- Custom Persian fonts and image/video assets.

## Tech Stack

- **Flutter** and **Dart**
- **video_player** — video playback
- **chewie** — video player controls and playback options
- **flutter_svg** — rendering SVG assets
- **IranSans**, **Lalezar**, and **Vazirmatn** — custom typography

## Project Structure

```text
lib/
├── Screens/
│   ├── home_page.dart
│   ├── meditation_screen.dart
│   └── player_page.dart
├── constans/
├── widget/
└── main.dart

assets/
├── icons/
├── images/
├── videos/
└── fonts/
```

## Getting Started

### Requirements

- Flutter SDK (compatible with the Dart SDK constraint in `pubspec.yaml`)
- Android Studio, VS Code, or another Flutter-compatible IDE
- Android SDK or an iOS development environment for the target platform

### Run locally

```bash
git clone https://github.com/thzu0/Meditaion.git
cd Meditaion
flutter pub get
flutter run
```

### Build an Android APK

```bash
flutter build apk --release
```

## Assets

The video player currently loads a bundled video from `assets/videos/vid-1.mp4`. Keep the declared asset paths in `pubspec.yaml` in sync when adding or replacing media.

## Author

[thzu0](https://github.com/thzu0)
