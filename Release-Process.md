# Release Process

Full reference: [`docs/ci-cd.md`](https://github.com/itachi1611/ever_moon/blob/main/docs/ci-cd.md) and [plan 0007](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0007-ci-cd-firebase-distribution.md). This page is the short version.

GitHub builds and publishes only the **prod** flavor (Android now, iOS when an Apple Developer account exists) to Firebase App Distribution. **dev** builds are made on your machine.

## Workflows

| Workflow | When | What |
|---|---|---|
| `ci.yml` | every pull request into `main` | formatting, build_runner, gen-l10n, `flutter analyze`, `flutter test`, engine tests, fastlane helper tests, and a check that no version, Firebase app id or tester group is hardcoded in a workflow or the Fastfile |
| `distribute.yml` | push of a tag equal to the pubspec version, for example `1.0.3+4` | the release flow below |

## Cutting a release

1. Merge your work into `main`; the working tree must be clean.
2. On `main` run `bash scripts/distribution.sh` (add `--dry-run` to see every step without changing anything). It shows the current version and the changes since the last release grouped by commit type, suggests a bump from the commit types, and asks you to confirm.
3. After a final confirmation it sets `version:` in `pubspec.yaml` (the build number grows by one), commits `chore(release): <version>`, tags it and pushes both.
4. The tag starts **Distribute prod**:

| Job | Does |
|---|---|
| `prepare` | stops unless the tag is `x.y.z+n`, equals the pubspec version, and its commit is on `main`; writes the changelog |
| `gate` | the same checks as a pull request |
| `android` | restores the prod secrets, builds the signed APK, checks with `apksigner` that it is signed by the expected key, uploads it to Firebase App Distribution |
| `ios` | the same for iOS; runs only when the repository variable `IOS_ENABLED` is `true` |
| `release` | creates or updates the GitHub Release with the changelog (no APK attached) |
| `notify` | tells the team how it went, whatever happened |

To re-run a failed release use "Re-run jobs" on the run, or Actions, Distribute prod, Run workflow, from the tag.

## Before you announce a build

Open the **release** build on a real phone. Release builds shrink resources, and a resource that is only referenced by name (a notification icon, a sound) can be removed; the 1.0.2 release showed a blank screen for that reason. See [Troubleshooting](Troubleshooting).

## Building on your machine

```sh
bundle config set --local path vendor/bundle   # once
bundle install
bundle exec fastlane lanes
bash scripts/build.sh                          # asks flavor and type, runs the lane
bundle exec fastlane android build_dev         # APK
bundle exec fastlane android build_dev_aab     # app bundle
```

| Lane (per platform) | Does |
|---|---|
| `build_dev`, `build_prod` | pub get, build_runner, then the release build. No credentials needed. |
| `build_dev_aab`, `build_prod_aab` | Android only: an app bundle |
| `distribute_dev`, `distribute_prod` | the matching build, then upload to the flavor's Firebase app and tester group |

A `prod` release build on your machine needs `android/key.properties`; without a keystore it fails on purpose and is never signed with the debug key.

## Where each value comes from

| Value | Source |
|---|---|
| Flutter version | `environment.flutter` in `pubspec.yaml` |
| Ruby, Java | `.ruby-version`, `.java-version` |
| App version | `version:` in `pubspec.yaml`; the tag must equal it |
| Firebase project and app ids | `firebase.json` |
| Tester groups | `fastlane/distribution.yml` |
| Entry file | `lib/main_<flavor>.dart` |

Nothing above is written in a workflow or the Fastfile.

## Secrets and variables

Set in the GitHub Environment `prod` (you can require a reviewer there): `FIREBASE_SERVICE_ACCOUNT`, `GOOGLE_SERVICES_JSON_B64`, `ANDROID_KEYSTORE_B64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`, and the variable `ANDROID_SIGNING_SHA256` (print it with `bash scripts/signing_fingerprints.sh`). Notification secrets go in **repository** secrets so the notify job does not ask for approval again.

Keep out of the repository: service account JSON, `google-services.json`, `GoogleService-Info.plist`, keystores, `key.properties`, `.p8` keys, webhook URLs. Back up the prod keystore outside your machine: losing it means installed apps cannot be updated.

## Notifications

The `notify` job sends to every channel that has its secrets and does nothing when none is set.

| Channel | Secrets |
|---|---|
| Telegram | `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` |
| Discord | `DISCORD_WEBHOOK_URL` |
| Microsoft Teams | `TEAMS_WEBHOOK_URL` |

Each message carries the version, Flutter version, result of each job and the changelog. Telegram unfolds the GitHub release link itself. Discord and Teams webhooks do not unfold links, so the workflow reads the release page's preview image and puts it in the Discord embed and the Teams card, with `docs/design/notify-banner.png` as a fallback. The repository must be public for those images to load.

## Changelog

The GitHub Release of each tag is the permanent changelog. Its text comes from `scripts/release_notes.sh`: commits since the previous release, grouped as breaking changes, features, fixes and other changes. It is also the Firebase release note and the body of the notification. Write commit messages with that in mind; see [Coding Standards](Coding-Standards).

## Not yet proven

iOS: only `flutter build ios --no-codesign` can be checked without an Apple account. Archive, signing, ad-hoc export and upload are unproven. Google Play (internal track) and TestFlight are planned as new lanes next to `distribute_prod`.
