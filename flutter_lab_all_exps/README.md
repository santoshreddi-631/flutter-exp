# Flutter Lab — All 10 Experiments in One Project

A single Flutter project containing all 10 prescribed lab experiments. Each
experiment lives in its own entry-point file under `lib/` so you can run any of
them in isolation without copying code around.

## Folder structure

```
flutter_lab_all_exps/
├── pubspec.yaml                       # Flutter + provider + http deps
├── analysis_options.yaml
├── README.md                          # this file
├── lib/
│   ├── exp1_basics.dart               # Exp 1 (b) — Dart console program
│   ├── exp2a_widgets.dart             # Exp 2 (a) — Text, Image, Container
│   ├── exp2b_row_column_stack.dart    # Exp 2 (b)
│   ├── exp3a_responsive_layoutbuilder.dart
│   ├── exp3b_mediaquery_breakpoints.dart
│   ├── exp4_navigation.dart
│   ├── exp5a_stateful_counter.dart
│   ├── exp5b_setstate_provider.dart   # uses provider package
│   ├── exp6a_custom_widgets.dart
│   ├── exp6b_theming.dart
│   ├── exp7_form_validation.dart
│   ├── exp8a_animations.dart
│   ├── exp8b_animations_types.dart
│   ├── exp9_rest_api.dart             # uses http package
│   └── exp10_counter_app.dart         # used by test/widget_test.dart
├── test/
│   └── widget_test.dart               # Exp 10 (a) — unit tests for exp10_counter_app
└── docs/
    ├── exp1a_install_steps.md         # Exp 1 (a) — environment install commands
    └── exp10b_debugging_steps.md      # Exp 10 (b) — debugging walkthrough
```

## One-time setup

1. Make sure Flutter SDK is installed and on PATH (`flutter --version` works).
2. Extract this folder anywhere on disk, e.g. `C:\Users\<you>\Desktop\flutter_lab_all_exps`.
3. In a terminal inside the project folder, run:

   ```bash
   flutter pub get
   ```

   This downloads `provider` and `http` plus the Flutter SDK dependencies.

4. Run `flutter doctor` and fix any issues (emulator should be running for
   Flutter experiments 2–10).

## Running an experiment

### Pure Dart experiment (Exp 1b — console program)

```bash
dart run lib/exp1_basics.dart
```

No emulator or device needed — it runs in the terminal and reads from stdin.

### Flutter experiments (Exp 2 — Exp 10)

Start an Android emulator (Android Studio → Device Manager → Play) or connect
a physical device via USB. Then run any experiment by passing its file with
`-t`:

```bash
flutter run -t lib/exp2a_widgets.dart
flutter run -t lib/exp2b_row_column_stack.dart
flutter run -t lib/exp3a_responsive_layoutbuilder.dart
flutter run -t lib/exp3b_mediaquery_breakpoints.dart
flutter run -t lib/exp4_navigation.dart
flutter run -t lib/exp5a_stateful_counter.dart
flutter run -t lib/exp5b_setstate_provider.dart
flutter run -t lib/exp6a_custom_widgets.dart
flutter run -t lib/exp6b_theming.dart
flutter run -t lib/exp7_form_validation.dart
flutter run -t lib/exp8a_animations.dart
flutter run -t lib/exp8b_animations_types.dart
flutter run -t lib/exp9_rest_api.dart          # needs internet
flutter run -t lib/exp10_counter_app.dart
```

### Hot reload

Once an app is running, press:

- `r`  — hot reload (keeps state, refreshes UI)
- `R`  — hot restart (resets state)
- `q`  — quit

## Running the unit tests (Exp 10a)

```bash
flutter test test/widget_test.dart
```

Expected output: `All tests passed!` (3 tests).

## Common issues

| Issue | Fix |
|-------|-----|
| `Error: Could not find the Flutter SDK` | Run `flutter doctor`, ensure `flutter` is on PATH. |
| `No devices` | Launch the Android emulator first or plug in a device. |
| `http` or `provider` import fails | Run `flutter pub get` again. |
| Hot reload does nothing | Make sure the file you changed matches the file you launched with `-t`. |
| Test fails with `package:widgets_concept/main.dart` not found | Already remapped to `package:flutter_lab/exp10_counter_app.dart`. If you rename the project, update this import in `test/widget_test.dart`. |
