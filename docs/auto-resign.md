# How the auto re-sign works

Apps you build yourself and install with a **free Apple account** stop
opening 7 days after they were signed. coverwave's auto re-sign rebuilds,
re-signs and reinstalls the app on the iPhone the day before that happens,
with no input from you. These notes describe how it works, as a starting
point for a Mac app that does the same for every app you've built.

The code: [`ios/auto-resign.sh`](../ios/auto-resign.sh) (the check and the
re-sign) and [`ios/install-auto-resign.sh`](../ios/install-auto-resign.sh)
(the background schedule).

## The cycle

1. **Sleep until it's needed.** A macOS launch agent wakes the script once,
   24 hours before the signature expires, and also at login (in case the Mac
   was off at that time). There's no polling the rest of the week.
2. **Read the expiry.** The built app carries its signing profile, and the
   profile has an `ExpirationDate`:
   ```sh
   security cms -D -i Coverwave.app/embedded.mobileprovision \
     | plutil -extract ExpirationDate raw -
   ```
   The app on the phone is the one this script last installed, so the built
   copy tells you when the installed one expires.
3. **Find the phone.** `xcrun devicectl list devices` lists paired devices,
   plugged in ("connected") or on the same Wi-Fi ("available (paired)").
   Keep only physical iPhones and iPads, never the Apple Watch.
4. **Clear the old profile.** Xcode reuses a free profile until it expires,
   so a rebuild a day early would keep the old expiry date. Delete this app's
   own profile from
   `~/Library/Developer/Xcode/UserData/Provisioning Profiles/`, matched by its
   `Entitlements.application-identifier` ending in the bundle ID. The next
   build then gets a fresh 7-day one.
5. **Build, sign and install:**
   ```sh
   xcodebuild -project App.xcodeproj -scheme App -configuration Debug \
     -destination "id=$UDID" -allowProvisioningUpdates build
   xcrun devicectl device install app --device "$UDID" path/to/App.app
   ```
   `-allowProvisioningUpdates` lets Xcode fetch the new profile with the
   Apple account signed in to Xcode. That's why this must run on your Mac,
   not in CI.
6. **Reschedule.** If it worked: post a notification with the new expiry,
   then schedule the next run for the day before it. If the phone wasn't
   reachable or the build failed: retry every hour until it works.

## The launch agent

A plist in `~/Library/LaunchAgents/`, loaded with
`launchctl bootstrap gui/$(id -u) <plist>`. It runs as you, so Xcode can
use your signing identity in the keychain. The script rewrites the plist to
switch between two timings:

- **Once:** `StartCalendarInterval` with Month, Day, Hour and Minute set to
  the day before expiry.
- **Retrying:** `StartInterval` of 3600 (hourly).

Three details matter:

- **`AbandonProcessGroup`:** the job reschedules itself by reloading its own
  plist, which would kill the running script. The reload happens in a
  detached child process, and `AbandonProcessGroup` lets that child outlive
  the job.
- **`RunAtLoad`:** this makes every reload start the job again. The script
  saves the current schedule (`~/Library/Caches/coverwave-resign-schedule`)
  and only reloads when it changes, so it can't loop.
- **Logging:** stdout and stderr go to a log
  (`~/Library/Logs/coverwave-resign.log`). Notifications come from
  `osascript -e 'display notification ...'`.

## What the first real run showed

From 30 November to 1 December 2026:

- **Sleep delays runs.** Due at 18:56, it first ran at 23:41, when the Mac
  woke. Hourly retries also pause while the Mac sleeps. The Mac has to be
  awake (and logged in) for anything to happen.
- **"Available" isn't the same as reachable.** `devicectl` listed the phone
  as available over Wi-Fi, but `xcodebuild` couldn't find it ("Unable to find
  a destination"), probably because the phone was locked or asleep. The
  hourly retry is what saved it: it worked at 07:35. A better check before
  building: ask `xcodebuild -showdestinations` for the UDID, or require the
  phone to be unlocked.
- **Charging can't be read.** Nothing in `devicectl` says whether the phone
  is charging, so "plugged in or on the same Wi-Fi" is the closest rule.

## For an app that handles all your apps

- **List of apps:** for each app, keep the project path, scheme,
  configuration, bundle ID, and where the built `.app` lands (use a fixed
  `-derivedDataPath` per app, so the expiry can be read from it).
- **One schedule for all:** wake for the earliest expiry among them, then
  re-sign every app due within the next day in one session, while the phone
  is reachable.
- **Free-account limits:** at most **3 apps you signed yourself** can be
  installed on a device at once, and a free account can create about **10
  new App IDs per 7 days**. Reuse bundle IDs; don't make new ones per build.
- **Rebuilding from source:** the Rust core here needs `ios/build-core.sh`
  first, or `ios/fetch-core.sh` to download it from CI. A general tool needs
  a per-app "prepare" command for steps like that.
- **Without rebuilding:** an existing `.app` can be re-signed with
  `codesign` and a fresh profile, but getting that profile still takes an
  Xcode build for a free account. Rebuilding is the dependable path.
- **What to show:** each app's expiry, last result, the next run, and a
  "re-sign now" button (`ios/auto-resign.sh --force` here). Plus a
  menu-bar warning when an app is close to expiring and the phone hasn't
  been seen.
