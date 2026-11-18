# FAQ

**Do I need an account?**
No. Everything is stored on your phone and reminders are local notifications. An optional login for backup and sync is planned, not built. See the [Roadmap](Roadmap).

**Where is my data?**
On the phone only, in a local SQLite database. The app does not send your anniversaries to a server. Crash reports go to Firebase Crashlytics and Firebase Cloud Messaging is set up for later features; they are not designed to carry the names or notes you enter, but this has not been audited yet (see [Testing](Testing)).

**What if I change phones?**
There is no backup yet, so the list does not move automatically. Sync with an optional login is on the [Roadmap](Roadmap).

**Why did I not get a reminder?**
Check, in this order: notifications are allowed (Settings, **Cho phép thông báo**); the anniversary's reminder is on; the time has not already passed today (past times are skipped); the phone's battery saver is not stopping the app. See [Reminders](Reminders) and [Troubleshooting](Troubleshooting).

**Why does the reminder come a few minutes late?**
Without the "Alarms and reminders" permission Android only allows an approximate alarm. Open Settings, **Nhắc đúng giờ**, and allow it.

**I do not remember the year of death. Can I still add the anniversary?**
Yes. Day and month are enough. The year is optional. See [Anniversary Rules](Anniversary-Rules).

**What if the person died in a leap month?**
Enter the year. If that year has a leap month with the same number, a toggle **Mất vào tháng N nhuận** appears. With it on, the anniversary falls in the leap month in years that have one, and in the regular month in other years.

**The anniversary is on day 30 but the month has 29 days.**
The app uses day 29 that year.

**Is the lunar date the same as other calendar apps?**
The app uses the Vietnamese calendar, time zone UTC+7, not the Chinese calendar (UTC+8). The two can differ on a few dates, for example Tết 1985, 2007, 2030 and 2053. For events within about a minute of midnight the result follows the published tables of the rules' author; see [Lunar Engine](Lunar-Engine).

**Which dates does it support?**
Lunar years 1800 to 2199. Outside that range the app shows no date rather than a guess.

**Can I edit or delete mùng 1, rằm and festivals?**
No. You only turn their reminders on or off in Settings.

**Is there a version for iPhone?**
Not now. iOS code exists but is not built because there is no Apple Developer account yet. See [Platform Notes](Platform-Notes).

**Where do I report a problem?**
Tell Fox, or open an issue on the GitHub repository, with the version from Settings, **Giới thiệu**, and what you did.
