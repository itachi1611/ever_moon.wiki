# User Guide

Evermoon has three sections in the navigation drawer: **Ngày giỗ** (the upcoming list), **Lịch** (the calendar) and **Cài đặt** (settings). Open the drawer from the menu button.

## The upcoming list (Ngày giỗ)

The home screen lists what is coming, nearest first.

- A **today card** appears when something falls on today, with the chip **Hôm nay**. The header counts people and how many anniversaries are today.
- Each card shows the name, the lunar date (for example "15 tháng 7 âm lịch", or "tháng 7 nhuận" for a leap month), the matching solar date with the weekday, and a countdown ("còn N ngày").
- Sections are **Hôm nay** and **Sắp tới**.
- Tap a card to open it for editing. Delete lives inside the edit form.
- Tap **Thêm** (the add button) to create a new anniversary.
- With no anniversaries you see "Chưa có ngày giỗ nào" and a button to add the first one.
- If the list cannot load, an error with **Thử lại** (retry) appears.

## Add or edit an anniversary

| Field | Required | Notes |
|---|---|---|
| Tên người mất (name) | Yes | |
| Ngày (lunar day) | Yes | 1 to 30 |
| Tháng (lunar month) | Yes | 1 to 12 |
| Năm mất (lunar year of death) | No | Leave it empty if the family does not remember the year. Up to four digits. |
| Mất vào tháng N nhuận (died in a leap month) | Only shown when it applies | Appears only when the year you typed really has a leap month with the same number as the month. See [Anniversary Rules](Anniversary-Rules). |
| Nhắc tôi (remind me) | | On by default |
| Nhắc trước (remind before) | | Đúng ngày (on the day), 1, 3 or 7 days before |
| Giờ nhắc (reminder time) | | Defaults to 07:00 |
| Địa chỉ (address) | No | For example, "nhà bác cả" |
| Ghi chú (note) | No | For example, what to prepare |

Below the lunar date the form shows when the next occurrence falls ("Lần tới rơi vào ..."), and a summary line of the reminder ("Nhắc lúc 07:00, đúng ngày giỗ ..."). Save with **Lưu ngày giỗ** (new) or **Lưu thay đổi** (edit).

Every anniversary repeats yearly on its lunar date. There is no one-off event and no repeat option.

### Delete

Open the anniversary, then tap **Xoá ngày giỗ**. A dialog asks "Xoá ngày giỗ của (name)?" with **Giữ lại** (keep) and **Xoá** (delete). The record and its reminders disappear from the app; you can add it again at any time.

## The calendar (Lịch)

Three views, switched with **Năm**, **Tháng** and **Tuần**, with previous and next buttons for each.

- **Month:** a grid with the weekday row T2 to CN. Each day shows the solar number and the lunar day. A dot marks a day with an anniversary; days that are mùng 1, rằm or a Tết festival are marked in red. The legend explains the marks. Tap a day to see its list: the lunar date, then each event with a chip **Ngày giỗ** or **Ngày lễ** (holiday).
- **Week:** the same, for seven days.
- **Year:** twelve month tiles with the number of anniversaries and named festivals in each. Tap a tile to open that month.

**Swipe an anniversary** in the month or week view: left to edit, right to delete. Holidays cannot be edited. The same actions (**Sửa**, **Xoá**) are also available as accessibility actions, so they work with TalkBack.

You can also add an anniversary from the calendar; it opens the same empty form.

## Settings (Cài đặt)

| Setting | What it does |
|---|---|
| Ngôn ngữ (language) | Vietnamese or English |
| Giao diện (theme) | Hệ thống (follow the phone), Sáng (light), Tối (dark) |
| Cho phép thông báo | Shows whether notifications are allowed. Tap to ask again, or to open the phone's app settings when Android no longer shows the dialog. |
| Nhắc đúng giờ | Shows whether exact alarms are allowed; opens the system page where you can allow them |
| Âm thanh (sound) | Mặc định của máy (phone default), Chuông nhẹ (soft bell), Không âm thanh (silent) |
| Rung (vibrate) | On or off |
| Mùng 1 hằng tháng | Remind on the first of every lunar month (off by default) |
| Rằm hằng tháng | Remind on the 15th of every lunar month (on by default) |
| Tết và lễ cổ truyền | Remind on traditional festivals (on by default) |
| Giới thiệu (about) | Version, **Điều khoản & Điều kiện** (terms), **Quyền riêng tư & Chính sách** (privacy) |

How a reminder is scheduled and what can delay it is explained in [Reminders](Reminders).
