# Roadmap

Source: [`docs/PRODUCT_BRIEF.md`](https://github.com/itachi1611/ever_moon/blob/main/docs/PRODUCT_BRIEF.md).

## Job to be done

"When the death anniversary or lunar-date milestone of a relative comes, I want to be reminded on the right day so that I never forget and never get the wrong date."

Riskiest assumption: do younger relatives really want to keep the anniversary calendar, or only their parents? A cheap test before building anything shared: send one anniversary card through Zalo.

## Phase 1: personal use (in place)

- Correct lunar calendar with the matching solar date and weekday
- Yearly anniversaries on lunar dates (day and month required, year optional)
- System events: mùng 1, rằm, traditional Tết festivals
- Local reminders per event, with exact-alarm handling
- Upcoming list with countdown, and a calendar with year, month and week views
- Offline first
- Prod builds distributed to testers through Firebase App Distribution and Google Play Internal testing

## Next

1. Confirm the leap-month custom with relatives and fix the rule if the family disagrees.
2. Have 3 to 5 relatives use the personal version.
3. Optional login for backup and restore (Firebase auth). Stable ids, last write wins by `updatedAt`, deletes through `deletedAt`.
4. Share card for one anniversary (a card or link through Zalo or similar; the receiver needs no account). Also the cheap demand test.
5. Google Play: the Internal track is live and Closed testing (Alpha, Vietnam) is in review. Production access needs 12 testers opted in for 14 continuous days, then an application in the Play Console. A TestFlight lane once the Apple account exists.

## Phase 2: family groups (not before the personal version is used)

- Roles: **Owner**, **Editor**, **Viewer**, multiple owners allowed.
- The owner names a successor. If all owners are inactive for a long period (for example 6 to 12 months), a member requests ownership, another editor confirms, and there is a waiting period during which the previous owner can object.
- "Request edit rights" and "request ownership" are separate flows, with gentle wording because an inactive owner may have passed away.
- Agreed in principle: a host (chủ giỗ) per anniversary, attendance and contribution checklist, notes and photos about the deceased, a change history, and notices to members through FCM sent from a Cloud Function that checks the caller is an owner.
- Store requirements once accounts exist: in-app account deletion and a privacy policy covering data about deceased people and family members.

## Deferred

Profiles for the deceased (relationship, burial place, offering notes), first and final anniversary milestones, prayer and offering guides (a possible premium feature), sync to the system calendar, a TV-friendly layout with D-pad navigation, and a manual per-event leap-month override.

See [Decisions](Decisions) for what is already decided.
