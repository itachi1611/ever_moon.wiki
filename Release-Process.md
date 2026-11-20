# Release Process

Full reference: [`docs/ci-cd.md`](https://github.com/itachi1611/ever_moon/blob/main/docs/ci-cd.md) and [plan 0007](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0007-ci-cd-firebase-distribution.md). This page is the short version.

GitHub builds and publishes only the **prod** flavor (Android now, iOS when an Apple Developer account exists) to Firebase App Distribution. **dev** builds are made on your machine.

## Workflows

| Workflow | When | What |
|---|---|---|
| `ci.yml` | every pull request into `main` | formatting, build_runner, gen-l10n, `flutter analyze`, `flutter test`, engine tests, fastlane helper tests, a check that no version, Firebase app id or tester group is hardcoded in a workflow or the Fastfile, and the SonarQube Cloud scan with its quality gate |
| `distribute.yml` | a push to `main` of a release commit (`chore(release): <version>`), or a pushed tag equal to the pubspec version (the fallback), for example `1.2.0+7` | the release flow below |

## Branch and tag protection

`main` and release tags are protected by two repository rulesets, with no bypass list:

- **`main`:** changes only through a pull request, squash merge only, the `check` job of CI must pass (it includes the SonarQube quality gate), no force push, no deletion, linear history. Required approvals is 0, because GitHub does not let you approve your own pull request. Auto-merge is on, so a pull request can merge by itself once `check` passes.
- **Tags `[0-9]*`:** cannot be moved, deleted or force-pushed. Creating a tag is allowed, so the release workflow can still create one.

Pull request titles must follow Conventional Commits (for example `fix(android): keep the notification icon`): squash merge uses the title as the commit on `main`, and the release notes are built from those titles. The description of a new pull request is filled in from `.github/pull_request_template.md` (Summary, Changes, How it was checked, Notes); the release pull request is the exception, because the script writes its own.

## Cutting a release

A release is one command plus a merge. Merging the release pull request is what starts the build; there is no second step to run.

1. Merge your work into `main` through pull requests.
2. **Prepare:** on `main` run `bash scripts/release_prepare.sh` (add `--dry-run` to see every step without changing anything). It shows the current version and the changes since the last release, suggests a bump from the commit types (`Bump to X? (y/n)`), then `Go ahead? (y/n)`. It creates the branch `release/<x.y.z>`, sets `version:` in `pubspec.yaml` (the build number grows by one), commits `chore(release): <version>` and pushes the branch.
3. **Pull request:** with the GitHub CLI (`gh`, signed in) the script opens the pull request and turns on auto-merge itself. Without `gh` it prints a link with the title (`chore(release): <version>`, do not edit it) and a description already filled in: open it, press **Create pull request**, then **Enable auto-merge** (Squash and merge).
4. When `check` passes the pull request merges by itself, and that merge starts **Distribute prod**. Afterwards run `bash scripts/git_clean.sh`: it switches to `main`, pulls it, and deletes the local branches whose branch on origin is gone (GitHub deletes a branch when its pull request merges), so the local list matches the remote. It works after any merged pull request. Branches never pushed, or still on origin, are kept and listed; `--dry-run` shows the plan, `--all` deletes those too, `--yes` skips the question. A leftover local `release/<x.y.z>` would otherwise stop the next release with the same name.
5. `scripts/release_tag.sh` is only a fallback: the first release (when `pubspec.yaml` already holds the version, so there is no pull request) or a run that has to start again from a tag. It refuses unless the version on `origin/main` is higher than the last release, the tag does not exist, and the newest commit on `origin/main` is the release commit.

**Distribute prod** jobs:

| Job | Does |
|---|---|
| `prepare` | for a push to `main`: skips unless the commit title starts `chore(release): <version>`, `pubspec.yaml` has that version and no tag exists for it (so ordinary pushes stop here); for a tag: stops unless it is `x.y.z+n`, equals the pubspec version and its commit is on `main`; writes the changelog |
| `gate` | the same checks as a pull request |
| `android` | restores the prod secrets, builds the signed APK, checks with `apksigner` that it is signed by the expected key, uploads it to Firebase App Distribution |
| `ios` | the same for iOS; runs only when the repository variable `IOS_ENABLED` is `true` |
| `release` | creates or updates the GitHub Release with the changelog (no APK attached); on a push to `main` it also creates the tag on the built commit |
| `notify` | tells the team how it went, whatever happened |

### When a release run fails

A run started by the merge creates the tag only after the build succeeded, so a failure leaves no tag. For a temporary failure (network, runner, Firebase) use "Re-run failed jobs" on the run. For a failure caused by code, tests, the workflow or the build itself, fix it through a pull request and release the next version; the unused build number is harmless. Once a tag exists it cannot be moved or deleted (a run started from a tag can also be repeated with Actions, Distribute prod, Run workflow, from the tag). In an emergency, set the tag ruleset to Disabled in Settings, Rules, Rulesets, make the change and set it back to Active; only for a tag that has not been released.

## Code quality and pinned actions

- **SonarQube Cloud** scans every pull request and push to `main` from `ci.yml`; its quality gate failing fails `check`, which blocks the merge. Setup and the repository variables are in `docs/ci-cd.md`.
- **Actions are pinned** to full commit SHAs with the version in a comment, so a moved tag cannot change what runs (SonarQube flags unpinned actions). **Dependabot** opens one pull request a month for minor and patch bumps and ignores new major versions; a new major is changed by hand, after reading its release notes, and the next release run is its check.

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
| App version | `version:` in `pubspec.yaml`; the tag equals it |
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

Each message carries the version, Flutter version, result of each job and the changelog. Every channel shows two pictures. The **banner** (`docs/design/notify-banner.png`, the moon) is at the top: the first image of the Teams card, a first embed in Discord, and a photo Telegram receives silently just before the message. The **release preview** is the image of the GitHub release page: Telegram unfolds the release link itself, Discord gets the image URL in its embed, and the Teams card shows it at the bottom, embedded in the message (Teams does not load the GitHub URL; the image is shrunk to about 11 KB to stay under the 28 KB message limit, and the changelog is shortened to fit). The repository must be public for the pictures to load.

## Changelog

The GitHub Release of each version is the permanent changelog. Its text comes from `scripts/release_notes.sh`: commits since the previous release, grouped as breaking changes, features, fixes and other changes. It is also the Firebase release note and the body of the notification. Write commit messages with that in mind; see [Coding Standards](Coding-Standards).

## Not yet proven

iOS: only `flutter build ios --no-codesign` can be checked without an Apple account. Archive, signing, ad-hoc export and upload are unproven. Google Play (internal track) and TestFlight are planned as new lanes next to `distribute_prod`.
