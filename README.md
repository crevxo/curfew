<img src="icon.png" width="128" height="128" alt="Curfew icon">

# Curfew

A macOS app that opens and closes other apps at times you choose.

Curfew is a setup tool. Open it to change a schedule, then quit. macOS runs the
schedules through launchd.

## What it does

**Apps:** Add an app and set the times you want it opened and closed, and the
days that applies to. It can open only, close only, or both. Closing either
asks the app to quit politely, like ⌘Q, or forces it if it refuses. Closing can
also take the app out of the Dock, for something you'd rather not have on show.

**Skip Days:** Dates when apps are left alone. They live in named calendars,
such as school or work, and each app picks which it follows. One app can
pause for school while another pauses for work. Import a `.ics`, or add dates
by hand.

## Permissions

Automation lets Curfew ask an app to quit normally instead of force-quitting
it. Curfew still works without it.

## Installing

Download the DMG or ZIP from the [**Releases page**](../../releases/latest).
Open the DMG or unzip the archive, then drag **Curfew.app** into your Applications folder.

### If Apple can’t verify Curfew

Curfew hasn’t been notarized by Apple. Only continue if you trust the download
and are confident it hasn’t been modified.

1. Open **Curfew** from Applications, then dismiss the verification alert.
2. Go to **System Settings → Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** beside Curfew and confirm.

The button appears for about an hour after a blocked launch. If it’s missing,
try opening Curfew again. On managed Macs, contact your administrator.

**Stop if macOS says the app is damaged or will harm your Mac.**
See [Apple’s guide to these warnings](https://support.apple.com/en-us/102445).

**Apple silicon only** (M1/M2/M3/M4). It will not run on an Intel Mac.

## Updates

Curfew checks this repository for updates when it opens.

## Source

The source is in a private repo. This one holds the builds.

## Bugs

Open an [issue](../../issues). This has run mostly on my own Mac, so real
reports are useful.
