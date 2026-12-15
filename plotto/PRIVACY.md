# Plotto — Privacy Policy

_Last updated: 2026-12-06_

This privacy policy applies to the app **Plotto: Daily Shikaku Puzzle**
(package `app.fatmika.plotto`), published on Google Play by the developer
**Fat Mika** (FatMika Games — "we", "us"). Plotto is a daily
rectangle-partition (Shikaku) puzzle game. This policy explains what data the
app collects, why it is collected, who receives it, and how to contact us about
it. Contact: **contact@fatmika.com**.

## No accounts, no sign-in

Plotto has no sign-up, no login and no profile screen. You never give us your
name or email address. To keep your progress between sessions the app
automatically creates an **anonymous Supabase session** on first launch. That
gives your install a random identifier (a UUID) which is not linked to your
name, email, phone number or any other account of yours. The app does not show
this identifier on screen.

## What we collect

- **Anonymous identifier** — the random id described above, plus the session
  token the Supabase client library keeps on your device so you stay
  recognised after a restart.
- **Solve history** — when you finish (or abandon) a daily or weekly puzzle, the
  app stores the puzzle, your solve time, how many hints you used, whether you
  completed it, and the date and time, in our Supabase database under your
  anonymous id.
- **Streak and tier** — your current and longest streak, the date of your last
  solve, a "last seen" timestamp, and the achievement tier you have reached are
  stored in the same database under your anonymous id. They power the streak
  counter, stats and tier promotions.
- **Push token (only if you allow notifications)** — the app can show a daily
  reminder at 8 AM. The reminder itself is scheduled on your device. If you
  grant the notification permission, the app also fetches an **Expo push
  token** for your device and stores it, with a timestamp, in the same
  database row.
- **Purchase information** — Plotto Pro is a one-time purchase handled by
  Google Play and **RevenueCat**. RevenueCat assigns your install an anonymous
  RevenueCat id and receives the purchase and entitlement status from Google
  Play. We do not receive your payment details. The "Fat Mika Pro" entitlement
  is shared across Fat Mika games, so a purchase made in one of our apps can be
  restored in the others through your Google Play account.

## What we don't collect

- No name, email address or phone number: there is no sign-in screen.
- No advertising identifiers, and no ads.
- No location, microphone, camera, contacts or calendar access.
- No analytics or crash-reporting SDKs of our own (such as Firebase, Mixpanel
  or Amplitude) are included in the app.

## Who receives data

- **Supabase** (database and anonymous authentication) stores the data listed
  above and processes standard connection information (such as IP address) when
  your device talks to it — [supabase.com/privacy](https://supabase.com/privacy).
- **RevenueCat** receives the anonymous RevenueCat id and purchase/entitlement
  status — [revenuecat.com/privacy](https://www.revenuecat.com/privacy).
- **Expo** delivers the push notification through its push service, so it
  receives the push token, and the app may check Expo's servers for app updates,
  which involves standard request information such as IP address and app
  version — [expo.dev/privacy](https://expo.dev/privacy).
- **Google Play** handles the purchase, your Google account and payment
  details under Google's own policy —
  [policies.google.com/privacy](https://policies.google.com/privacy).
- **Other players:** the database rules allow any copy of the app to read
  *completed* solve records (anonymous id, puzzle, solve time, hints, date).
  They contain no name or email. The current app does not display other
  players' records.
- **www.fatmika.com** for the More Games list: at most once a day the app downloads the list of our other games and their icons from our website, which GitHub Pages hosts. Nothing about you is sent with it; like any web request, GitHub sees your IP address — see [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

We do not sell your data and we do not use it for advertising.

## How long we keep it

Solve records, streak and tier data and the push token stay in our database
until you ask us to delete them (see below). We do not currently run an
automatic expiry for inactive anonymous ids. Uninstalling the app or clearing
its data removes the session from your device, but does not by itself remove
the records on our servers.

## Deleting your data

Plotto has no accounts, so there is no account to delete — but you can ask us
to delete the data tied to your anonymous id. Email **contact@fatmika.com**
with the subject **"Delete my Plotto data"**; details are on the
[delete your data page](https://www.fatmika.com/plotto/delete-account/). Because
the app does not show your anonymous id, we may not be able to identify your
records from your message alone; tell us what you can (your device model, the
approximate dates you played, and for a purchase your Google Play order
number) and we will do our best to find and delete them. To stop push
delivery yourself, turn notifications off in your device settings. Purchase
history is held by Google Play and RevenueCat; refunds and purchase
management go through Google Play.

## Children

Plotto contains no ads, chat or user-generated content. We do not knowingly
collect personal information from children. If you believe a child's data has
been stored, email us and we will delete it.

## Your rights

Email **contact@fatmika.com** to ask for a copy of the data tied to your
anonymous id, to have it deleted, or to ask any other question about how
Plotto handles your data. Replies typically arrive within a few business days.

## Changes

When this policy changes we will update the date at the top of this page.

---

Plotto is part of [FatMika Games](https://github.com/maxbegin) — the same team
behind NonoPix and SumDoku. Premium ("Fat Mika Pro") unlocks across the Fat
Mika puzzle family.
