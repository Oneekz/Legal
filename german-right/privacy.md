# Privacy Policy — German Right

**Last updated: 5 December 2026**

German Right ("the app") is a German course for Ukrainian speakers, developed and published by
**Oneekz Productions LLC**, based in Magnolia, Texas, USA ("we", "us"). It is available for
iPhone and iPad on the App Store and for Android on Google Play. Sections 1–11 describe the
iPhone app; section 12 lists what is different on Android.

**The short version: the app collects no personal data.** There are no accounts, no sign-up,
no advertising, no analytics and no tracking of any kind. The iPhone app contains no
third-party SDK at all; the Android app contains only Google's own Play libraries for purchases
and ratings, none of which sends us or anyone else data about you (section 12).

## 1. What stays on your device

Everything you produce while learning is stored locally on your iPhone or iPad:

- lesson and unit progress, test results, streaks and achievements
- flashcard scheduling data for spaced repetition
- your mistake journal, notes and any cards you create yourself
- app settings

The home-screen widget, if you add it, reads a few of these values (such as when your next
review is due) from the app's own storage on the same device. Study reminders, if you turn them
on, are scheduled on the device; they are not push messages and involve no server.

This data never leaves your device except through the two mechanisms described below, both of
which you control.

## 2. iCloud sync — your choice

If you are signed in to iCloud, the app mirrors a small amount of that progress data (a few
hundred kilobytes of JSON) through Apple's iCloud key-value storage, so it survives a reinstall
or a new device. That copy lives in **your own iCloud account**. We have no access to it, cannot
read it and never receive it. Its handling is governed by
[Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

It is on by default, because losing a year of study along with a phone is the worse outcome —
but it is yours to switch off. The profile screen has an iCloud sync switch: turning it off
stops the syncing and erases the copy already held in iCloud. Your progress on the device is
untouched; it simply stops leaving it. (Signing out of iCloud, or turning iCloud off for German
Right in iOS Settings, also stops the sync.)

The app can also write a manual backup to a plain `.json` file that you choose to save or send.
That file goes wherever you send it — we never see it.

## 3. Microphone and speech recognition

The speaking and pronunciation exercises ask for microphone permission and for speech
recognition. Both are optional; the rest of the app works without them.

- Recorded audio is held in memory only for the few seconds needed to check it. It is never
  written to storage and never uploaded.
- Speech recognition of your German runs **on-device only** (Apple's on-device recognition).
  If your device cannot recognise German offline, the app does not run the check rather than
  send audio to a server.
- We receive no audio, no transcripts and no pronunciation scores.

You can revoke either permission at any time in iOS Settings → German Right.

## 4. Purchases

Levels 2–7 are one-time in-app purchases. **Apple processes the payment.** We never see your
name, email address, card details or billing address.

To unlock the levels you bought, the app sends Apple's cryptographically signed transactions
to our content server at `lang.oneekz.com`. A transaction contains a transaction identifier,
the product identifier, the app's bundle identifier and the purchase date — it does not contain
your name, your email address or your Apple Account. Our server verifies it with Apple's App
Store Server API and then allows the download. It does not store a customer record for you.

## 5. Our content server

The course material is downloaded from `lang.oneekz.com/de`: Level 1 when you start, the free
first unit of another level when you open it, and a whole level after you buy it. When the app
downloads anything, that server sees your device's IP address, exactly as any web server does
when you visit a page. It is used to deliver the download and to rate-limit abuse. It is not
used to build a profile, is not linked to your purchase and is not shared. Standard access logs
are kept only briefly, for security and diagnostics, and are then discarded.

The server holds no user accounts and no database of users.

## 6. What we never do

- We do not sell, rent or share your data — there is nothing to sell.
- We show no advertising and use no advertising identifiers.
- We do not track you across apps or websites, and the app never asks to.
- We use no analytics, crash-reporting or attribution service.

## 7. Children

The app is suitable for all ages. Because it collects no personal data from anyone, it collects
none from children either.

## 8. Deleting your data

Delete the app and the on-device data goes with it. To remove the iCloud copy as well, turn off
iCloud sync in the app's profile screen before deleting, or delete the app's data from iCloud
settings afterwards. Since we hold no personal data on our side, there is nothing for us to
delete on request — but you are welcome to write and ask.

## 9. Your rights

Depending on where you live (for example under the GDPR in the EU, UK data-protection law,
Ukrainian data-protection law or the privacy laws of some US states), you may have the right to
access, correct, export or erase personal data held about you. We hold none, so in practice
these rights are satisfied by the paragraph above. If you believe otherwise, contact us and we
will answer.

## 10. Changes to this policy

If this policy changes, the updated version will be published on this page with a new date at
the top. Material changes will also be noted in the app's release notes.

## 11. Contact

Questions about privacy, or anything else: **oneekz.productions [at] gmail [dot] com**

## 12. The Android app (Google Play)

Everything above applies to the Android app too, with these differences:

- **Storage and backup.** Your learning data is stored on your Android device. Instead of
  iCloud, Android's own backup may copy it to **your Google account** (Android Auto Backup),
  so it comes back when you reinstall the app or set up a new phone. That copy is handled by
  Google under the [Google Privacy Policy](https://policies.google.com/privacy); on current
  Android versions it is end-to-end encrypted with your screen lock, and we cannot read it or
  receive it. Downloaded levels and the app's download keys are left out of it. You control it
  in Android Settings → Google → Backup. There is no in-app iCloud switch on Android. The
  manual backup file works as on the iPhone, and a backup file made on an iPhone can be
  restored on Android.
- **Microphone and speech recognition.** Spoken exercises use Android's speech recogniser in
  on-device mode only; if the device cannot recognise German offline, the exercise switches to
  self-check instead of sending audio anywhere. If the offline German speech pack is missing,
  the app may ask Android to download it; Android does that itself, and no recording is
  involved. The app does not score pronunciation. Audio is never stored or uploaded, exactly as
  on the iPhone.
- **Purchases.** Google Play processes the payment; we never see your name, email address or
  payment details. To unlock the levels you bought, the app sends our content server at
  `lang.oneekz.com` the Google Play purchase token, the product identifier and the app's package
  name. These do not contain your name, email address or Google account. The server checks the
  token with the Google Play Developer API and then allows the download; it keeps no customer
  record. Google's handling of the purchase is governed by the
  [Google Privacy Policy](https://policies.google.com/privacy).
- **Ratings.** After some time of study the app may show Google Play's own rating dialog. Your
  rating goes to Google Play, as with any review; the app is not told whether or how you rated.
- **Notifications.** Study reminders, if you turn them on, are scheduled on the device. During
  an exam mock the app may show a silent notification with the time left. Neither is a push
  message, and no server is involved.
- **Permissions.** Microphone (spoken exercises, optional), notifications (reminders and the
  exam timer, optional), internet (downloads and purchase checks), vibration (answer feedback)
  and foreground services (finishing a level download, and playing a unit's audio with the
  screen off). The app does not use the advertising ID.

You can revoke the microphone or notification permission at any time in Android Settings →
Apps → German Right → Permissions.
