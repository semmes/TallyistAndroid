---
layout: default
title: Privacy Policy
description: Tallyist for Android does not collect your data. Nothing you log reaches the developer.
permalink: /privacy/
---

# Tallyist Privacy Policy

**For Tallyist on Android. Last updated: December 24, 2026**

Tallyist does not collect your data. Nothing you log reaches the developer.

This page stays in English even where the app's interface is translated, so that
what it claims can be checked against the app's manifest and its Google Play
Data safety declaration.

It describes version 1.5. Version 1.4 does less: it has no spending, no CSV
export, no lock screen widget and no Quick Settings tile, and it keeps fewer
settings.

## What Tallyist stores

- The drinks you log. One row for each drink: when it was, the beverage type if
  you picked one, the size, the strength, and two housekeeping timestamps.
- The days you record as alcohol-free. One row for each: the date, and the same
  two timestamps.
- What you spend on drinks, if you record it. One row for each amount: the day,
  the amount, its currency, Out or Home if you picked one, when you recorded it,
  and the same two timestamps. **Track spending** in Settings is off until you
  turn it on. Turning it off again hides the amounts and does not delete them.
- Your settings. Eleven values: the country whose standard-drink definition your
  totals use, the light or dark appearance choice, what the counter logs, which
  column of a published survey your weekly average is compared with, six
  switches, and whether the introduction has been seen. The survey's columns are
  all adults, men and women, and the app never asks which you are.

All of it is stored on your device, in the app's own private storage. No account
is required. Tallyist asks for no sign-in, and has no permission to use the
internet.

There is no name in any of it, no email address, no device identifier and no
advertising identifier. The app never reads the advertising ID or any hardware
identifier. Each drink and each amount carries a random identifier generated on
your device, which identifies the row and nothing else.

The app has two text fields, both for spending. One takes an amount, which is
saved as a number. The other searches the list of currencies, and what you type
there is not saved. Drinks are logged by tapping and by dragging a slider, and
times and dates are set on a clock face and a calendar. Android's standard date
picker also offers to take a date as digits instead of taps. That accepts digits
only, and what gets saved is the resulting date, never the characters typed. No
string you type is written to the database, to your settings, or to a backup.

## Where your data can go

Four paths, and they are the only four.

**Android's own backup.** The app keeps a second copy of your log as a file in
its own storage, `files/backup/log.json`, so that your record survives a move to
a new phone. That file is written deliberately into the one directory Android's
backup system is allowed to take. If backup is turned on for your device, Android
copies the file into your Google account's backup, and Android's device-to-device
transfer carries it to a replacement phone during setup.

The file holds every drink row, every recorded alcohol-free day and every amount
you recorded, including rows behind entries you have deleted. Your settings are
not in it, and neither is the database itself, so a restored phone comes back
with the whole log and with every setting at its default, including the
introduction. Amounts come back with the log, and show again once **Track
spending** is on.

Android performs this copy. Tallyist holds no permission to use the internet, so
it does not and cannot contact Google, and the developer never receives the file
and has no way to ask for it. On current versions of Android the backup is
encrypted with a key derived from your device screen lock, which Google does not
hold. Whether it happens at all is a system setting, under Google, then Backup.
Tallyist cannot read that setting and cannot change it.

**Share images.** A month, a year, or a year in review can be rendered as a
picture. A month card carries four figures and a day-by-day grid of that month,
each day shaded by how much was logged. A year card carries twelve such grids, so
it is a day-by-day picture of a year. No card shows spending.

**Exported files.** **Export log as CSV** in Settings writes your whole log as a
file a spreadsheet can open. It has a line for each drink, with its date, time,
type, size, strength, and standard drinks by the country you chose, and a line
for each alcohol-free day. If you have recorded spending, a second file goes with
it, with a line for each amount: the day, the amount, its currency, and Out or
Home if you picked one. Entries you have deleted are in neither file.

Images and files are made on your device, only when you ask for one, and go only
where you send them through the system share sheet. Once one is in another app, it
belongs to that app. Tallyist writes them to one folder in its cache, and empties
that folder before the next share and at every launch. They carry no identifier,
the images carry no embedded metadata, and the app does not record whether or
where anything was shared.

**Widgets and the Quick Settings tile.** None of these is on your phone unless you
place it there.

- The home screen widget is drawn by your launcher, which is a different app on
  your own device. It shows today's count and a caption. No dates, no history, no
  totals, no spending, no per-drink detail.
- The lock screen widget is for phones whose lock screen takes widgets. It shows
  no count, whether the phone is locked or not.
- The **Log a drink** tile is drawn by Android in Quick Settings. While the phone
  is unlocked it can show today's count under its name, or that today is recorded
  as no alcohol. The app takes that line away when the panel closes. If Android
  ends the app while the panel is open, the line can stay until the next time the
  panel opens.

## What the rest of your phone can see

These are not things Tallyist does. They are things Android does with any app,
and this section is here because a policy that left them out would be describing
a device that does not exist.

- **The app switcher.** Android photographs the last screen of every app when it
  goes to the background, and shows it in recents. For Tallyist that is usually
  today's count or the calendar, and with spending on it can include amounts.
  Tallyist does not suppress this.
- **On-screen text.** Android can route the text on screen to a system service,
  for features like assistant, autofill, translation and screen search. On many
  phones that service is made by the phone's manufacturer or by Google. Tallyist
  keeps its two text fields out of autofill, and otherwise takes no step to opt
  out.
- **Your keyboard.** What you type in those two fields goes through your phone's
  keyboard, which is an app of its own.
- **The app's own presence.** The name and the icon say what the app is for. They
  are visible on the home screen, in the app drawer, in recents, in Android's
  Settings under Apps, and to anyone who picks up an unlocked phone. The lock
  screen widget and the tile, if you place them, can be seen on a locked phone
  too, and anyone holding it can log a drink with them. Removing a drink takes an
  unlocked phone.
- **USB backup on older Android.** On Android 8 through 11, a computer connected
  by USB can extract the backup file described above after a confirmation on the
  phone. Android 12 closed this.

## What Tallyist does not do

- No analytics, and no crash-reporting SDKs.
- No advertising, and no tracking of any kind.
- No selling, sharing, or transfer of your data to anyone, because the developer
  never has it in the first place.
- No servers. There is no service the developer runs for this app to talk to, and
  no code in the app that could talk to one.
- No network requests at all. The app does not hold `android.permission.INTERNET`,
  which means Android refuses it a network connection at the operating system
  level. This is not a promise about what the app does with a connection. It
  cannot open one.
- No runtime permissions. Not location, camera, contacts, storage, microphone,
  sensors, calendar, or notifications. The app asks you for nothing. Its manifest
  declares one permission, which the build adds so the app can register a
  receiver with itself. It is signature-level and scoped to this app, and it
  grants access to nothing.
- No health integration. Nothing is read from or written to Health Connect or any
  other health app.
- No link to your money. Spending is only the amounts you enter yourself. The app
  connects to no bank, card or shop.
- No notifications, and no background scheduling.
- No purchases. This version is free and contains no billing code.
- No AI, and nothing sent anywhere to be processed.
- No data from anyone else. The comparison figures on Trends and on the year view
  are published population statistics that ship inside the app. They are not data
  from other Tallyist users, and the comparison is worked out on your device.

The only third-party library Tallyist asks for is Vico, for charts. The app draws
its own charts and uses none of it, so the release build strips it out. The rest
is Android's own libraries and the Kotlin language runtime, together with three
small utility libraries that arrive alongside them and that the release build
strips out too. No Google Play Services, no Firebase, and no networking library
is in the build. The app also removes one Android component that would otherwise
ask Google Play Services for an emoji font, because that request is one the app
never asked to make.

The developer collects nothing, receives nothing, and holds no copy of anything
you log. The one path by which any of it leaves your device without you sending
it is Android's own backup, described above, and that goes to your Google account
rather than to the developer.

## Deleting your data

Three steps, and only the first is inside the app.

1. **In the app.** Any drink and any amount can be deleted, one at a time, from
   Today, from History, or from a day in the calendar. A recorded alcohol-free
   day can be cleared from Today or from the calendar. The home screen widget can
   take back today's latest drink.
   A deletion of this kind hides the entry everywhere in the app, but the row
   stays in storage with the time of the deletion, so that a restored backup does
   not bring it back. Its details stay in that row, and in the backup file, until
   step 2. There is no single control in this version that erases everything at
   once.
2. **On the device.** Uninstalling removes all of it: the database, your
   settings, the backup file, and any unreadable backup the app has set aside.
   The same result without uninstalling is in Android's Settings app, under Apps,
   then Tallyist, then Storage and cache, then Clear storage.
3. **In your Google account.** A backup Android has already taken outlives both
   of the above. Clearing the app's storage does not clear it, and an emptied app
   will not overwrite it, because Tallyist does not write an empty log over an
   existing backup. That copy is removed in Android's Settings under Google, then
   Backup, or in the Google One app under Storage, then Backups, by deleting that
   device's backup or by turning backup off.

Because the developer holds no copy of anything, there is nobody to send a
deletion request to. Deletion is in your hands and the platform's.

One retention detail worth stating. If the app ever finds a backup file it cannot
read, it moves that file aside rather than overwriting it, so that a damaged
record is never silently destroyed. Files set aside this way are not deleted by
the app. Step 2 removes them.

## Changes to this policy

This policy describes the app as it ships today. If a future version ever
collects data, for example if a server component or an optional cloud backup is
added, this policy and the Google Play Data safety declaration will change before
that version ships. This page is published in a public repository at
<https://github.com/semmes/TallyistAndroid>, and every change to it, with its date, is
visible in that repository's history.

## Contact

Questions about this policy can be raised as an issue on the app's public issue
tracker: <https://github.com/semmes/TallyistAndroid/issues>.
