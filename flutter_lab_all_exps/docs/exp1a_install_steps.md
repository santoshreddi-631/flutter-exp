# Experiment 1 (a) — Install Flutter and Dart SDK

Run these steps once on your Windows machine to set up the
Flutter development environment.

```bash
// Step 1: Install Git from https://git-scm.com/install/windows
//   - Choose VS Code as default editor
//   - Select "Git from command line and 3rd-party software"
//   - Verify in cmd: git --version

// Step 2: Download Flutter SDK ZIP from
//   https://storage.googleapis.com/flutter_infra_release/releases/stable/windows/flutter_windows_3.41.9-stable.zip
//   Extract to C:\flutter  (final path: C:\flutter\bin)

// Step 3: Add C:\flutter\bin to System Environment Variables -> Path

// Step 4: Verify in cmd:
//   flutter --version
//   flutter doctor

// Step 5: Install Android Studio + Android SDK + Emulator
//   - From https://developer.android.com/studio
//   - Open SDK Manager -> install Android SDK Build-Tools, Platform-Tools,
//     Command-line Tools, Emulator, API 35 (or latest stable)
//   - Create Pixel 7 emulator with API 34/35 system image

// Step 6: Accept Android licenses
//   flutter doctor --android-licenses   (press y for all)

// Step 7: Verify final setup
//   flutter doctor      // expect [v] Android toolchain, [v] VS Code
//   flutter devices     // emulator listed
```
