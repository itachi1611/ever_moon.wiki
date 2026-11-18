# Decisions

Architecture decision records live in [`docs/adr/`](https://github.com/itachi1611/ever_moon/tree/main/docs/adr); plans in [`docs/plans/`](https://github.com/itachi1611/ever_moon/tree/main/docs/plans). Decided points are not reopened without the owner.

## ADRs

| ADR | Decision | Page |
|---|---|---|
| [0001](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0001-leap-month-anniversary-rule.md) | Store lunar day and month (required) and an optional death year; use the regular month unless the person died in a leap month and the year has one; day 30 falls back to 29 | [Anniversary Rules](Anniversary-Rules) |
| [0002](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0002-lunar-engine-and-time-zone.md) | Own pure-Dart engine, Vietnamese rules in UTC+7, years 1800 to 2199, `null` outside the range, verified against an independent oracle | [Lunar Engine](Lunar-Engine) |
| [0003](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0003-local-database-drift.md) | Drift (SQLite) with UUID ids, UTC timestamps and soft delete | [Data Storage](Data-Storage) |
| [0004](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0004-device-time-zone-for-reminders.md) | Reminders fire at wall-clock time in the phone's time zone, read with `flutter_timezone` | [Reminders](Reminders) |

## Plans

| Plan | Subject |
|---|---|
| [0001](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0001-lunar-package.md) | The lunar engine package |
| [0002](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0002-template-cleanup.md) | Trimming the base template |
| [0003](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0003-lunar-service-and-anniversary-resolver.md) | The lunar service and the anniversary resolver |
| [0004](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0004-anniversary-storage.md) | Anniversary storage |
| [0005](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0005-anniversary-ui.md) | The user interface |
| [0006](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0006-reminder-scheduling.md) | Reminder scheduling |
| [0007](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0007-ci-cd-firebase-distribution.md) | CI/CD and Firebase distribution |

## Product decisions worth knowing

- Reminders are per event: on or off, days before (0, 1, 3, 7) and time of day (default 07:00). This replaced the first idea of "exact day only" on 2026-11-11.
- Every event repeats yearly. No one-off events and no repeat option.
- Navigation is a modal drawer (not a bottom bar). The list is read-only and tapping a card opens the edit form; edit and delete by swipe live in the calendar.
- Holidays are red, anniversaries purple.
- The intro is shown once; the notification permission is asked from its explanation screen, never at a cold start without context.
- Offline first; stable ids on every entity.
- Groups (phase 2) are not built before 3 to 5 relatives use the personal version. See the [Roadmap](Roadmap).
