# Development Setup

Use [fvm](https://fvm.app) for every command. Never run bare `flutter` or `dart`.

## Prerequisites

- fvm and Git. Flutter is pinned exactly in `pubspec.yaml` (`environment.flutter`, currently 3.47.1); `pub get` refuses any other Flutter, so CI and your machine cannot differ. `.fvmrc` stays `stable` and only selects the SDK on your machine.
- JDK 17 (`.java-version`). Flutter ignores `JAVA_HOME` and may use Android Studio's newer JBR, which prints a Gradle "restricted method" warning. Point it at JDK 17 once per machine:
  `fvm flutter config --jdk-dir "/Library/Java/JavaVirtualMachines/zulu-17.jdk/Contents/Home"`
  (it writes `jdk-dir` in `~/.config/flutter/settings`; delete that line to undo).
- Android SDK and a phone or emulator.
- Ruby from `.ruby-version` through rbenv, and Bundler, only for the fastlane lanes. Homebrew's Ruby 4.x does not work with Bundler on this Mac.

## First run

```sh
git clone git@github.com:itachi1611/ever_moon.git
cd ever_moon
fvm install
fvm flutter pub get
bash scripts/setup/setup_env.sh          # creates assets/env/.env.<flavor> from the .example files
fvm flutter gen-l10n
fvm dart run build_runner build --delete-conflicting-outputs
```

`assets/env/.env.*` are bundled into the app, so put only non-secret values there.

## Firebase files

The Firebase configuration files are git-ignored and generated per machine:

```sh
npm install -g firebase-tools
firebase login
fvm dart pub global activate flutterfire_cli
bash scripts/setup/config_firebase.sh     # both flavors; pass dev or prod for one
```

This writes `lib/firebase/<flavor>/firebase_options.dart`, `google-services.json` and `GoogleService-Info.plist`. The app must work without login.

## Run and build

```sh
fvm flutter run --flavor dev  -t lib/main_dev.dart
fvm flutter run --flavor prod -t lib/main_prod.dart
fvm flutter build apk --flavor prod -t lib/main_prod.dart --release
bash scripts/utils/build.sh               # asks flavor and type (apk or aab), runs the fastlane lane
```

Always pass `--flavor <env> -t lib/main_<env>.dart`. A `prod` release build needs `android/key.properties` and fails on purpose without it; see [Release Process](Release-Process).

## Daily checks

```sh
fvm dart format lib
fvm dart analyze                    # must report no issues
fvm flutter test
```

After editing `@JsonSerializable` or `@RestApi` files run build_runner; after ARB edits run `fvm flutter gen-l10n`. Never edit generated files by hand. More in [Coding Standards](Coding-Standards) and [Testing](Testing).

## Working with a device

```sh
adb devices
adb logcat -d | grep -E "AndroidRuntime|FATAL|flutter"
```

Release builds print little; startup errors before `runApp` go only to Crashlytics. [Troubleshooting](Troubleshooting) shows how to find them.
