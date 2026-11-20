# Reminders

Reminders are the reason the app exists. They are local notifications scheduled on the phone, so they work offline and without opening the app. Design: [plan 0006](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0006-reminder-scheduling.md) and [ADR 0004](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0004-device-time-zone-for-reminders.md).

## What the user sets

Per anniversary: on or off, how many days before (0, 1, 3 or 7; 0 means on the day) and the time of day (default 07:00). The three system events (mùng 1, rằm, festivals) have one switch each in Settings. Sound and vibration are global settings.

## How scheduling works

- The **database and settings are the only source of truth**. The notifications pending in Android are a disposable copy, rebuilt by one idempotent function, `syncReminders()`: cancel all, then schedule the plan. For 10 to 30 events this is simpler and safer than a diff.
- **Planning window:** occurrences whose fire time is within the next 365 days, at most 60 planned notifications (iOS keeps only 64 pending; the same rule is used on both platforms). When the cap bites, the nearest times win.
- **When it re-plans:** at every app start and resume, after any create, edit, delete or toggle, after a change to sound, vibrate, language or a system-event switch, after the notification permission is granted, after the phone's time zone changes, and after a reboot.
- **Time zone:** a reminder fires at the wall-clock time in the phone's **current** time zone, so 07:00 stays 07:00 for relatives abroad. The phone's zone is read with `flutter_timezone` (see [ADR 0004](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0004-device-time-zone-for-reminders.md)). The lunar date itself is always computed in UTC+7.
- **Past times are skipped:** if today's fire time has already passed, that occurrence is not scheduled; there is no late catch-up. A reminder set for a minute ahead still fires.
- **Text language:** titles and bodies are translated when planned, in the language chosen in Settings, so a language change re-plans.
- **Tap:** tapping a notification opens the app on the list.
- **Channels:** Android fixes sound and vibration per channel, so there is one channel per (sound, vibrate) combination, named `evermoon_reminders_<sound>_<vibrate>`, created when needed.

## Exact versus approximate time

From Android 12 an app needs the "Alarms and reminders" permission for exact alarms.

- With it, a reminder fires at the minute you set.
- Without it, the app falls back to an approximate alarm that can drift by a few minutes (about five on a Pixel 8). Nothing is lost.

The Settings row **Nhắc đúng giờ** shows which one applies and opens the system page to allow exact alarms. The app does not declare `USE_EXACT_ALARM` on purpose, because that is meant for alarm clocks and calendars and would need a store justification.

## After a restart

The plugin's boot receiver re-arms the alarms after the phone restarts, even if the app is never opened. This was checked on a Pixel 5: after a restart and the first unlock, 38 exact alarms were back and the app process had been started by the boot receiver.

## Known limits

- A phone that kills background work aggressively (some manufacturers) may delay notifications; the exact alarm helps.
- If the user force-stops the app, Android removes all its alarms; they come back the next time the app is opened. Revoking "Alarms and reminders" or the notification permission also removes them, and granting it again and returning to the app re-arms them.
- On iOS the limit of 64 pending notifications applies; iOS is not built for now.
- Android TV: how a TV shows notifications, and whether a TV in standby fires alarms, is unverified. See [Platform Notes](Platform-Notes).

Troubleshooting a missing reminder: [Troubleshooting](Troubleshooting).
