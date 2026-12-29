---
title: "Hifz Companion Is on Google Play"
date: 2026-12-29
description: "My Qur'an revision planner for Android is now on Google Play. Here's what changed since the first version, from the scheduler and settings to how each release is tested."
tags:
  - projects
  - android
  - kotlin
  - testing
---

[Hifz Companion](https://play.google.com/store/apps/details?id=ca.salmanfs.hifzcompanion), my Android app for revising Qur'an memorization, is now on Google Play. Version 1.3.0 is the first one anyone can install from there.

Hifz is the Arabic word for memorizing the Qur'an. Memorized pages fade if you don't keep reciting them, and with a few hundred pages it's hard to know which ones to revise today. The app makes that list each day. You recite each page from your own printed copy or a Qur'an app, then rate it Strong, Good, Weak or Failed. Weak and Failed pages come back sooner. It works offline with no account, and there are no ads or tracking.

![Two screens of Hifz Companion with sample data. The dashboard shows 4 of 13 pages completed, counts for each queue and the next page to memorize. The review session shows page 560, a checkbox to rate all of At-Tahrim, and the four rating buttons.](/images/hifz-companion/dashboard-and-review.png)

I wrote about [the design of the first version](/posts/hifz-companion-android/) in August. This post is about what changed between that version and the one on Google Play.

## The schedule didn't do what the settings said

The first version had a setting called "Rotation days", 14 by default. It was described as the number of days the app takes to go through everything you've memorized. But a page rated Strong was scheduled two rotations out, so it came back after 28 days.

The other defaults didn't suit everyone either. The whole Qur'an is 604 pages, so a 14-day rotation needs about 43 pages a day, and the app stopped at 30.

To see what this did over time, I added a simulation that runs the real scheduling code for 180 simulated days, with different amounts memorized, different ratings and some missed days. For someone with half the Qur'an memorized who rated most pages Strong, almost nothing was due for about three weeks. Then 23 to 28 pages a day came due for five days. With half the Qur'an or more, over half of the long-term reviews came later than the 14 days promised.

Version 1.2.0 changed the rules:

- A long-term page is never scheduled later than the review cycle, however well it went last time.
- Each review goes on a day that still has room, so the work is spread out.
- Pages chosen during setup are spread over the first cycle, where before they were all due on day one.

In the same simulation, if most ratings are Strong and no days are missed, no long-term review comes late anymore.

## Fewer settings

The August version let you configure almost everything: daily capacity, minimum pages, overload and the exact steps for new, weak and failed pages. That meant you had to work out the right numbers yourself.

Now the app works them out from how much you've memorized. For the whole Qur'an, it suggests a 15-day cycle at about 41 pages a day. With one juz (about 20 pages), the cycle is 5 days. You can still change the review cycle and the daily goal, and the other numbers are gone from Settings.

As you memorize more, the app suggests new values. After four weeks of reviews it also looks at how they went. If you keep falling behind, it suggests a longer cycle, and if many pages come back Weak or Failed, a shorter one. Nothing changes unless you accept it.

I got part of this wrong in 1.2.0. It judged past days by today's goal, which goes up as you memorize more. Someone who had finished every review could look like they'd been stopping early, and get a suggestion to slow down. In the simulation, someone who accepted every suggestion went from a 14-day cycle to a 60-day one. Version 1.2.1 compares each day with the goal it had at the time.

## Things I noticed while using it

I use the app for my own revision, and two of the recent changes came from that.

One morning I had 18 pages to review, including the first page of Surah At-Talaq. I recited both of its pages and logged them both. A page of Surah Al-Qalam then disappeared from the day's list. Later I logged an extra page of Surah Nuh, and the Al-Qalam page came back. The app was working out the list again after every review and counting the extra pages against the day's limits. Now the list is made once a day, and a page stays on it until you review it.

The other was about short surahs. When one page of a two-page surah comes up, I may as well recite the whole surah. But then I had to leave the review session to log the other page. In 1.3.0 there's a checkbox to give the whole surah the same rating, for surahs of 2 to 4 pages.

## Reminders that didn't arrive

Reminders first ran as WorkManager jobs. Android can hold those back while the phone is asleep, so a morning reminder might not show up until you opened the app. They now use AlarmManager, with alarms that are allowed to go off while the phone is idle.

The automated checks later found another problem. On Android 8, force-stopping the app cleared its alarms, but the app still thought they were set. It now sets them again every time it opens.

## Checking a release

A bad update could lose someone's revision history, so the automated checks cover upgrades as well as the screens. Every pull request runs on two emulators, Android 8.0 (the oldest version the app supports) and the newest one. Among other things, the checks:

- Upgrade an older version with about 300 pages and two months of reviews, and compare the data before and after.
- Open every screen of the release build, turn it sideways and back, and go through the app again with large text.
- Set up the app and finish a review with no internet connection.
- Wait for a reminder with the screen off, then restart the device and check that the reminders are still set.

Some things still have to be checked by hand on a real phone, like signing in to Google Drive for backups, and reminders on phones with aggressive battery savers.

## Getting on Google Play

In August the app was an APK you downloaded from GitHub. Google requires new personal developer accounts to run a closed test with at least 12 testers for 14 days before an app can go public, so it was in closed testing first. Google Play is now the only place I publish it, and updates arrive automatically.

## What it doesn't do yet

If you've memorized a lot and many pages come back Weak or Failed, those pages take up most of the day's limit, and some of your other pages will still come up late. I haven't solved that yet.

The page numbers also follow one print, the 15-line Madinah mushaf with 604 pages. If your copy has a different layout, the pages won't match.

You can [install Hifz Companion from Google Play](https://play.google.com/store/apps/details?id=ca.salmanfs.hifzcompanion) on Android 8.0 or newer. The code is on [GitHub](https://github.com/salmanfs815/HifzCompanion), where you can also report a problem.
