---
layout: default
title: Little Peanut Privacy Policy
---

# Little Peanut Privacy Policy

**Effective:** December 20, 2026 · **Developer:** Ronnie Simonelli

Little Peanut is a baby tracker for iPhone: feeds, sleep, diapers, baths, pumping and tummy
time, shared between the caregivers of one household through iCloud. This policy explains
what the app stores, where it goes, and what never leaves your phone. The short version:
there is no account, no analytics, no advertising, and no server of ours that keeps your
data.

## What the app stores

Everything in the app is entered by you or another caregiver in your household:

- **Your baby:** name, birthday and the time zone of the birth, and an optional photo.
- **What you keep about your baby:** growth measurements, ticked milestones, journal notes
  and photos, a photo for each month, clothing and diaper sizes, and a health card you fill
  in yourself (blood type, allergies, your pediatrician's name, office, address and phone
  number, and the vaccinations your baby has had, with their dates).
- **Caregivers:** each caregiver's name and optional photo, and the identifier iCloud
  gives their account so the app can tell caregivers apart.
- **Entries:** each feed (a solid meal with its foods and any reaction you note included),
  sleep, diaper, bath, pump and tummy time, with its times, amounts, sides, kind and any
  note you type.
- **Settings:** the household's preferences (units, night hours, feeding style, which
  rings show) and each caregiver's own display preferences.
- **Timer tokens:** while a timer runs as a Live Activity, each phone in the household
  records the token Apple issued for that activity, with an identifier for the phone, so
  the other phones' timers can be kept in step (see "Live timers" below).

Little Peanut does not ask for your location, contacts, calendar, microphone or the Health
app's data. The only health information in the app is what you type into the baby's health
card. It never reads your photo library: a profile photo is chosen with the system's photo
picker, which hands the app only the picture you pick.

## Where it lives: your iCloud

The household's data is stored in iCloud, in the CloudKit database of the caregiver who
created the household, under Apple's account and privacy terms. Other caregivers join
through an iCloud share, the same mechanism Notes and Reminders use, and see the whole
household: every entry, profile and setting. A copy stays on each caregiver's phone so the
app works offline and syncs when it can.

We cannot see any of it. Apple hosts the data; the developer has no server that holds a
copy, no way to read your household, and no key to it. Apple's handling of iCloud data is
described in [Apple's privacy policy](https://www.apple.com/legal/privacy/).

Most device-local preferences (for example whether the awake Live Activity shows) are
kept on that phone only. Your theme and night mode choices are also saved in your own
iCloud account, so they come back after a reinstall and follow you to your other
iPhones; other caregivers don't receive them and the developer cannot read them.
The Today widget and the Lock Screen timer read a small snapshot of today's figures that
the app writes on the same phone.

## Live timers: what passes through the relay

When a caregiver starts, changes or stops a timer, the household's other phones update
their Lock Screen timer within seconds. Apple's push service delivers those updates, and
sending a push needs a signing key that cannot ship inside an app. So the phone making the
change sends the update to a small relay service run by the developer (a Cloudflare
Worker), which checks that the request comes from a genuine Apple device running Little
Peanut (Apple's DeviceCheck), signs the update and hands it to Apple's push service.

What the relay handles, in transit only: the update's content (the baby's name, the
timer's start, end and predicted times, amounts, sides and kind of milk, the day's earlier
bottle total, and an identifier for the entry), the push tokens and channel identifier of
the phones it is addressed to, and the DeviceCheck token. It **stores none of it**. It keeps
no database, writes no payloads, tokens or identifiers to its logs (the logs count requests
and record Apple's status codes, nothing else), and forgets each request as soon as it is
forwarded. Cloudflare, which runs the relay, sees each request's IP address to limit
abuse, under [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/);
the relay does not record it.

The relay is a convenience, not a requirement: if it is unreachable, timers still update
through iCloud, just more slowly. Everything else in the app works without it.

## Apple Maps: the pediatrician's office

To save typing, the health card can find your pediatrician's office on Apple Maps. The
words you type into that search are sent to Apple Maps, which answers with matching
places. The place you pick (its name, address, phone number and position on the map) is
saved to the health card like anything else you enter, and from then on the card shows a
small map of the office, which Apple Maps draws. Little Peanut does not ask for your
location and does not send it, for the search or for the map; Apple handles those requests
under [Apple's privacy policy](https://www.apple.com/legal/privacy/). The Directions button
opens the Maps app with the office's address; the route from where you are is worked out
by Maps, not by Little Peanut.

You never have to search. Every field can be typed by hand, and an office typed by hand
sends nothing to Apple Maps and shows no map.

## Siri, widgets and Live Activities

Logging with Siri ("Start a nap in Little Peanut") runs on your phone through Apple's App
Intents; what you say to Siri is handled by Apple under its terms. Widgets and the Lock
Screen timer are drawn on your phone from the snapshot above.

## Exports and backups

You can export your history as a CSV file, share a PDF summary for the pediatrician, and
save a backup file of the whole household (including photos). Each of these is created on
your phone and goes only where you send it, through the share sheet or the file picker. A
backup can be restored on a new phone from the welcome screen.

## What we don't do

- No account, sign-up or password.
- No analytics, usage tracking, advertising or advertising identifiers.
- No third-party SDKs; the app talks only to Apple's services and the relay above.
- No selling or sharing of data with anyone.

If you have turned on "Share With App Developers" in your iPhone's analytics settings,
Apple may share crash reports with the developer. They contain no household data. That
setting is yours, in Settings ▸ Privacy & Security ▸ Analytics & Improvements.

Settings ▸ About ▸ Report a Problem can make a diagnostics file: the app's version, your
iPhone's model, iOS version and time zone, where iCloud sync stands, a log of what the app
did and any crash reports iOS gave it, with no names, notes or photos. The app never sends
it. If you choose to send it to us, we use it only to look into the problem you reported and
delete it afterwards.

## Deleting your data

Entries can be edited or deleted in the app; a deletion syncs to every caregiver's phone. A
baby's and a caregiver's name and photo can be changed, and a baby can be archived, which
keeps the history; a baby added by mistake, with nothing logged, can be deleted. The
caregiver who created a household can delete it in the app while their phone holds another
one (Settings ▸ Caregivers & Sharing ▸ Delete Household). To remove your only household,
delete the app's data from iCloud (Settings ▸ your name ▸ iCloud ▸ Manage Account Storage ▸
Little Peanut) and delete the app. Anyone else can leave the share, which removes the
household from their phone, and the owner can stop sharing at any time. Deleting the app
from a phone alone does not delete the household from iCloud.

## Children

Little Peanut is made for parents and caregivers, not for children, and does not knowingly
collect anything from a child. The information about a baby is entered by their caregivers
and stays in those caregivers' iCloud.

## Changes

If this policy changes, the new version will be posted at the same address with a new
effective date, and the app's What's New page will say so when the change matters.

## Contact

Questions about privacy: ronnie.simonelli@gmail.com.
