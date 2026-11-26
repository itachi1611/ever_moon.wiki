# Evermoon

Evermoon is a Flutter app that registers **yearly events on Vietnamese lunar dates**, mainly death anniversaries (giỗ), and reminds you on the right day. The lunar calendar view is a supporting feature.

Google Calendar cannot do this: iCalendar recurrence has no lunar rule, so a lunar anniversary drifts across the solar calendar every year. Evermoon computes the lunar date itself and schedules a local notification for each year.

## Where to start

| You are | Start here |
|---|---|
| A relative or tester using the app | [Getting Started](Getting-Started), then the [User Guide](User-Guide) and the [FAQ](FAQ) |
| Curious how a date is chosen | [Anniversary Rules](Anniversary-Rules) and the [Glossary](Glossary) |
| A developer | [Development Setup](Development-Setup), [Architecture](Architecture), [Coding Standards](Coding-Standards) |
| Testing a build | [Testing](Testing) and [Troubleshooting](Troubleshooting) |
| Shipping a release | [Release Process](Release-Process) |

## At a glance

- **Platform:** Android is the main target. iOS code is kept but not built (no Apple Developer account yet). See [Platform Notes](Platform-Notes).
- **Offline first:** no login is needed. Events and reminders live on the device.
- **Language:** the interface is Vietnamese (primary) and English.
- **Lunar engine:** our own pure-Dart package, Vietnamese rules (UTC+7), lunar years 1800 to 2199. See [Lunar Engine](Lunar-Engine).
- **State and navigation:** Cubit (flutter_bloc) and GoRouter.
- **Storage:** Drift (SQLite), with a stable UUID on every record so sync can be added later.
- **Distribution:** merging a release pull request (made by `scripts/distribution/release/release_firebase.sh`) builds the prod flavor on GitHub, uploads it to Firebase App Distribution, tags `x.y.z+n` and publishes a GitHub Release. See [Release Process](Release-Process).

## Status and plans

Phase 1 (personal use) is in place: the upcoming list, the add and edit form, the calendar (year, month, week), settings, reminders with exact-alarm handling, and the release pipeline. Optional login, share cards and family groups come later; see the [Roadmap](Roadmap).

## About this wiki

The wiki explains the project to people. The repository stays the source of truth for decisions and rules: [`CLAUDE.md`](https://github.com/itachi1611/ever_moon/blob/main/CLAUDE.md), [`docs/`](https://github.com/itachi1611/ever_moon/tree/main/docs), the ADRs and the plans. If a wiki page and the repository disagree, the repository wins; please fix the wiki page.
