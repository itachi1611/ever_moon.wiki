# Lunar Engine

`packages/lunar_calendar` is a pure-Dart package that converts between solar and Vietnamese lunar dates for lunar years **1800 to 2199**. The app reaches it only through our own `LunarCalendarService` interface in `lib/services/lunar/`. Decisions: [ADR 0002](https://github.com/itachi1611/ever_moon/blob/main/docs/adr/0002-lunar-engine-and-time-zone.md), analysis: [`technical-analysis-lunar-engine.md`](https://github.com/itachi1611/ever_moon/blob/main/docs/technical-analysis-lunar-engine.md), plan: [plan 0001](https://github.com/itachi1611/ever_moon/blob/main/docs/plans/0001-lunar-package.md).

## Rules it implements

Published rules of Dr. Hồ Ngọc Đức, time zone **UTC+7**:

- Day 1 (mùng 1) is the local day containing the new moon.
- The lunar month containing the December solstice (sun longitude 270 degrees) is month 11.
- If two consecutive month 11s are 13 months apart, the year has a leap month.
- The leap month is the first month after month 11 without a principal term (sun longitude a multiple of 30 degrees).

Never use a Chinese-calendar library (UTC+8): results can differ on some dates. Never use the "year modulo 19" shortcut in code.

## How it computes

Our own implementation, not a copy or translation of the original JavaScript (its licence could not be confirmed): Meeus chapter 49 for the new moon, a truncated VSOP87 Earth series, Espenak and Meeus Delta T, and low-accuracy aberration and nutation. Months are computed on demand for a span (month 11 to the next month 11) and cached.

## Contract

- Out-of-range input and non-existent dates return `null`: no exception and no guessed date. For example, day 30 of a 29-day month converts to `null`.
- It answers "does lunar year Y have a leap month, and which number?", which the anniversary rule needs. See [Anniversary Rules](Anniversary-Rules).
- `AnniversaryResolver` in `lib/services/lunar/` applies the leap-month and day-30 rules on top of the engine.

## How it is verified

- An **independent oracle** in `tools/lunar_oracle/` (Python, third-party astronomy library, no shared code) generates fixtures in `packages/lunar_calendar/test/fixtures/`. Tests compare against those, never against dates written from memory or from the code under test.
- Published anchors: the author's tables for 1984 and 1985, and Tết 1985, 2007, 2030 and 2053.
- A mutation check: with UTC+8 instead of UTC+7, eight tests fail, including Tết 1985. The tests therefore catch the time-zone error the design exists to prevent.
- Run with `fvm dart test` inside `packages/lunar_calendar`.

## Known limits

- Events within about a minute of local midnight depend on a convention. The engine follows the author's published tables; the oracle uses the apparent conjunction and disagrees on 13 months in six years (1938, 1944, 1967, 2077, 2085, 2174 to 2175; none between 1990 and 2060). They are pinned in `convention_differences.json`.
- Delta T uncertainty grows toward 2199.
- No official published calendar has been used as an anchor yet, so the engine is verified against the oracle and the author's tables, not against an official source.
