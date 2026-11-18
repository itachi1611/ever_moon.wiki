# Glossary

Vietnamese terms are kept so code, docs and conversations stay consistent. Mirrors [`docs/GLOSSARY.md`](https://github.com/itachi1611/ever_moon/blob/main/docs/GLOSSARY.md).

| Term | Meaning |
|---|---|
| Lunar date (âm lịch) | A date in the Vietnamese lunar calendar: day, month and year. |
| Giỗ | Death anniversary, held yearly on the lunar date of the death. The core event type of Evermoon. |
| Tiên thường | An offering some families hold the day before the main anniversary. Not supported: the app reminds on the anniversary day or a chosen number of days before. |
| Leap month (tháng nhuận) | An extra month added in some lunar years that repeats a month number. In the reference algorithm it is the first month without a major solar term (trung khí). |
| Regular month (tháng thường) | The non-leap month with a given number. The default month for anniversaries. |
| Sóc | The new moon. Lunar day 1 (mùng 1) is the day containing the new moon, computed in UTC+7. |
| Trung khí | A major solar term. A month containing none is the leap month. |
| Đông chí | The winter solstice. The lunar month containing it is month 11 in the reference algorithm. |
| Mùng 1 | The first day of each lunar month. A system event that users can toggle. |
| Rằm | The 15th day of each lunar month. A system event that users can toggle. |
| Tết | The lunar new year and other traditional festivals. System events that users can toggle. |
| System event | A built-in lunar event (mùng 1, rằm, Tết festivals) that users toggle but do not create. |
| `diedInLeapMonth` | Flag on an anniversary: the person died in a leap month. Meaningful only when the death year is known. |
| Oracle | The independent astronomy-based reference used to test the lunar engine. See [Lunar Engine](Lunar-Engine). |
| Flavor | One of the two build variants, `dev` and `prod`. See [Development Setup](Development-Setup). |
