# Anniversary Rules

These rules decide which solar date an anniversary falls on in a given year. They were decided by Fox from his family's real data and are recorded in [ADR 0001](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0001-leap-month-anniversary-rule.md). They are design rules, not a verified universal tradition.

## What is stored

- **Lunar day and lunar month**: required.
- **Year of death (lunar)**: optional and never hard-validated. Many families remember the day and month but not the year.
- **Died in a leap month**: only meaningful when the year is known and that year has a leap month with the same number as the month. In every other case it is ignored and stored as false.

## Which month is used in year Y

| Situation | Month used |
|---|---|
| No year given | The regular month, every year |
| Year given, "died in a leap month" is off | The regular month, every year |
| "Died in a leap month" is on, and year Y has a leap month with that number | That leap month |
| "Died in a leap month" is on, and year Y has no leap month with that number | The regular month |

So an anniversary never disappears: a year without the right leap month simply uses the regular month.

The toggle appears in the form only when the year you typed has a leap month with the same number as the month you picked. Otherwise the month is not ambiguous and the toggle stays hidden.

## Day 30 in a 29-day month

If the anniversary is on day 30 and the chosen month has only 29 days in year Y, the app uses day 29.

## What is not supported

- No manual override per event (regular, leap or both). Revisit only if the family asks for it.
- No one-off events and no repeat option: everything repeats yearly.
- No "tiên thường" (the offering some families hold the day before). The app reminds on the exact anniversary day, or a chosen number of days before (0, 1, 3 or 7).

## System events

Mùng 1 (the first of each lunar month), rằm (the 15th) and the traditional Tết festivals are built in. You cannot create or edit them; you only turn their reminders on or off in Settings. The festivals the app knows include Tết Nguyên Đán, Tết Nguyên Tiêu, Tết Hàn Thực, Tết Đoan Ngọ, Tết Trung Nguyên, Tết Trung Thu, Tết Táo Quân and Giỗ Tổ Hùng Vương.

## Open questions

- Does anyone in the family actually have an anniversary in a leap month?
- Confirm with relatives the custom for leap-month years. "Regular month" is a design default, not a verified tradition.

See also: [Glossary](Glossary), [Lunar Engine](Lunar-Engine), [Reminders](Reminders).
