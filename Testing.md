# Testing

## Automated tests

```sh
fvm flutter test                       # app tests
cd packages/lunar_calendar && fvm dart test   # lunar engine tests
bundle exec ruby fastlane/test/evermoon_test.rb   # fastlane helper tests (CI form)
```

Pull requests into `main` run formatting, build_runner, gen-l10n, `flutter analyze`, `flutter test`, the engine tests and the helper tests (see [Release Process](Release-Process)). On 2026-11-17 the app suite had 204 passing tests.

| Area | How it is tested |
|---|---|
| Lunar engine | Fixtures from the independent oracle, the author's published anchors, a round trip on every month, `null` for out-of-range or non-existent input. Never expected dates from memory. See [Lunar Engine](Lunar-Engine). |
| Anniversary resolver | The leap-month and day-30 rules, with a fake lunar service |
| Repository and database | A real in-memory SQLite database; soft delete, timestamps, CHECK constraints, schema defaults |
| Migrations | Generated step-by-step tests plus a data test for v1 to v2 (`test/drift/app_database/migration_test.dart`) |
| Reminders | The planner (window, cap, past times, days before) and the sync with a fake notification backend |
| Pages and widgets | Cubit and widget tests per page, including form validation, swipe actions and the time picker at several text scales |
| Localization | `vi` and `en` ARB key parity, no duplicate keys, weekday lists |
| Theme | Fonts, primary color, holiday mark distinct from the error color |

## Device checks

Some things only a phone can prove. They are recorded in [plan 0006](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0006-reminder-scheduling.md) (N5) and [plan 0005](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0005-anniversary-ui.md).

- **Reminders:** firing on time, tap opening the app, edit and delete re-planning, restart, time zone change, exact and approximate alarms. Run on a Pixel 5 (Android 14) and a Pixel 8.
- **UI:** TalkBack, large text, dark mode, a 360 dp-wide screen, animations and frame drops on the lowest-powered device you have.
- **Release builds:** always open the real release build before announcing it. A release build shrinks resources and can fail where debug does not; see [Troubleshooting](Troubleshooting).

## Firebase App Testing agent

Firebase App Distribution has an AI-guided test runner (preview). Its test cases live in `docs/testcases/firebase/app-testing-agent.yaml` in the repository and use the agent's own format: a `tests:` list with `displayName`, `id`, optional `prerequisiteTestCaseId`, and `steps` of `goal`, `hint` and `finalScreenAssertion`.

- It drives the real UI with taps, text entry and swipes, so it suits flows such as the intro, adding, editing and deleting an anniversary, the calendar views and settings.
- It cannot check exact alarm timing, restarts, performance or system permission dialogs.
- Each test has a 5 minute timeout, and the preview quota is 200 tests a month per Firebase project; a test on two devices counts twice.
- Import: console, App Distribution, Test Cases, Import (one file per import), or `firebase apptesting:execute --app=<android app id> --test-dir=docs/testcases/firebase <apk>`.

## What to test by hand after a change

1. Add an anniversary with and without a year; check the countdown and solar date.
2. Edit, then delete; check the calendar and that the reminder is gone.
3. Switch month, week and year views; swipe to edit and delete.
4. Change language and theme; open Terms and Privacy.
5. For reminder changes: set a reminder a few minutes ahead and wait for it.
