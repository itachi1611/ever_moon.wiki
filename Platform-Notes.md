# Platform Notes

Android is the main target. iOS code is kept but not built for now (no Apple Developer account). Other platforms stay in the repository; this page records where they differ. It is not a promise that they are tested. Source: [`docs/platform-notes.md`](https://github.com/itachi1611/ever_moon/blob/main/docs/platform-notes.md).

| Topic | Android | iOS | Web and desktop |
|---|---|---|---|
| Build status | Main target | Not built | Not built |
| Local notifications | Supported; exact alarms need the "Alarms and reminders" permission, which is off by default on Android 14 (the app asks for it). A force-stop removes the alarms until the app is opened again | Supported; the system limits pending notifications to 64, the app keeps 60. Not tested; the soft bell sound is not in the Xcode project yet, so iOS plays the default sound | Limited or unsupported on web; check each desktop platform |
| FCM push | Works with `google-services.json` | Needs an APNs key from a paid Apple Developer account | Web needs a VAPID key; desktop is not supported by `firebase_messaging` |
| Firebase options | Generated for dev and prod | Generated if built | Not generated |
| `permission_handler` | Supported | Supported | Not supported on web |
| Time zone | Lunar rules always use UTC+7; the device zone matters only for scheduling: reminders fire at the wall-clock time of the phone's zone, and a time zone change re-plans them even when the app is closed. Some phones report the old name `Asia/Saigon`, which the app maps to a known zone | same | same |
| Flavors | `dev` and `prod` | Schemes and xcconfig for `dev` and `prod` | Not configured |

iOS uses Swift Package Manager only (no CocoaPods), so a plugin that needs CocoaPods cannot be added.

## Tested devices

- Pixel 5 (Android 14): the second reminder run: exact alarm on the minute, edit, delete, on and off, days before, language and sound changes, system events, restart, force-stop, time zone change, revoked permissions, and the swipe actions in the calendar.
- Pixel 8 (Android 17): the first reminder run: the approximate alarm, a notification arriving after the app was swiped away, tapping it, and a time already past.

## Android TV

Step (a), the minimum to install and open the app, is in place: the manifest declares `touchscreen` and `leanback` as not required (the same APK still installs on phones), a second launcher entry for the TV home screen, a TV banner, and the portrait lock is skipped on TV. Step (b), using the app comfortably with a remote, has no plan yet.

Known gaps to confirm on a TV:

- Navigation is by D-pad but the screens were designed for touch: focus highlights, the drawer, the calendar's swipe edit and delete (no D-pad equivalent) and the add button need checking.
- The layout is portrait phone-first; a TV renders about 960 by 540 dp in landscape.
- Reminders: how Google TV shows app notifications, and whether a TV in standby fires alarms, is unverified.
- A published TV listing needs a raster 320 by 180 banner with the app name.

Update this page when a new platform-specific behavior is found.
