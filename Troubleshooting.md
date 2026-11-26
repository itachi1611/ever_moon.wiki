# Troubleshooting

## The app opens on a blank dark screen (release build)

**Seen in:** prod release builds 1.0.0 to 1.0.2 on a Pixel 5. Fixed in 1.0.3+4.

**Cause:** `flutter_local_notifications` looks up the status bar icon by its resource name (`notification`). Release builds shrink resources, and `drawable/notification.xml` is only referenced by name, so it was removed. Startup then failed with `PlatformException(invalid_icon ...)` inside `main()`, before `runApp`, and the app stayed on a blank screen. Debug and dev builds do not shrink resources, so they worked. The error goes only to Crashlytics, not to the screen or the normal log.

**Fix:** list the resource in `android/app/src/main/res/raw/keep.xml`:

```xml
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@raw/soft_bell,@drawable/notification" />
```

Any resource that is only referenced by name from Dart or a plugin (an icon, a sound) belongs in that file.

**How it was found:** the engine log had no error, so temporary `print('BOOT <step>')` lines after each `await` in `main()` showed the last step reached, and a `catch` print showed the exception. A release build writes `print` output to `adb logcat` under the `flutter` tag. Remove the prints afterwards.

Disabling Impeller (`--ez enable-impeller false`) does not help; the rendering backend was not the cause.

## A reminder did not fire

1. Settings, **Cho phép thông báo** shows allowed? On Android 13 and later the permission is needed.
2. The anniversary's reminder is on, and the time today has not passed (past times are skipped).
3. The phone is not in an aggressive battery-saving mode that stops the app.
4. A few minutes late: allow exact alarms from **Nhắc đúng giờ**. See [Reminders](Reminders).
5. After a change of time zone the app re-plans; open the app once if it has been force-stopped.

Check what Android has pending:

```sh
adb shell dumpsys alarm | grep com.fox.evermoon
```

## Gradle warns about "restricted method"

Flutter ignores `JAVA_HOME`. It uses Android Studio's JBR unless told otherwise. Point it at JDK 17 once per machine; see [Development Setup](Development-Setup).

## `bundle exec ruby fastlane/test/evermoon_test.rb` fails with a missing minitest

Seen on one local setup; CI uses the same command and passes. Run `ruby fastlane/test/evermoon_test.rb` locally instead, or check the Bundler setup.

## `analyze` or `test` reports missing generated files

`*.g.dart` and the generated localization files are gitignored. Run:

```sh
fvm dart run build_runner build --delete-conflicting-outputs
fvm flutter gen-l10n
```

## `pub get` refuses the Flutter version

The pubspec pins an exact Flutter version. Switch with `fvm use <version>` to the one in `environment.flutter`.

## A release does not start after merging the release pull request

The merge commit title must start `chore(release): <version>` (squash merge uses the pull request title, so title it exactly as `scripts/distribution/release/release_firebase.sh` prints), `pubspec.yaml` must hold that version, and no tag for it may exist yet; otherwise the `prepare` job skips the run on purpose. See [Release Process](Release-Process). `scripts/distribution/release/release_firebase.sh` stops with "branch already exists" when an old local `release/<x.y.z>` branch is still there: run `bash scripts/utils/git_helper.sh clean` (or delete it with `git branch -D`). Tagging by hand (`scripts/distribution/release/release_tag.sh`) is only the fallback.

## Google Play says "Version code N has already been used"

Play never reuses a version code. Raise the build number after the `+` in `version:` in `pubspec.yaml` (`1.0.0+2` instead of `1.0.0+1`), merge it through a pull request titled `chore(release): <version>`, then upload the new bundle. `release_firebase.sh` stops with "Nothing to release" when there are no commits since the last tag, so make this change by hand. See [Release Process](Release-Process).

## Lunar date differs from another app

The other app may use the Chinese calendar (UTC+8). Evermoon uses UTC+7. For events within about a minute of midnight see [Lunar Engine](Lunar-Engine).
