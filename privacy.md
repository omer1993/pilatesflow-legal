---
title: Privacy Policy
permalink: /privacy
---

# Pilatist — Privacy Policy

**Effective date:** 27 December 2026

This policy explains what information the Pilatist iOS app ("Pilatist", "the app") collects, why, where it is kept, and the choices you have. The app was called Pilates Flow until 25 December 2026. Pilatist is developed and operated by **Omer Shlomo**, an individual developer based in Israel ("I", "me"). I am responsible for your personal data under this policy.

**Contact:** [support.pilatesflow@gmail.com](mailto:support.pilatesflow@gmail.com)

## Summary

- Pilatist is a tool for Pilates instructors. It stores your account and the teaching content you create so it can sync between your devices.
- I don't sell your data, show ads, or track you across other apps and websites. The app sends me crash reports and anonymous usage counts so I can fix problems and see which features are used. You can turn this off in the app.
- You can delete your account and its data from inside the app at any time.

## Information the app collects

**Account information**
- Your email address and, if you choose, your first name, last name and profile photo.
- If you sign in with Apple or Google, I receive the account identifier and the email and name that provider shares. With Sign in with Apple you can choose to hide your email; I then receive a private relay address.
- Your password, if you use email sign-in. It is stored only as a secure hash by the authentication service; I can't read it.
- If you create an account with an email address and a password, the app emails you a link to confirm the address, and another link if you ask to reset your password. These account emails are the only emails the app sends.

**Content you create**
- Class plans: titles, exercise sequences, reps, timings, spring settings, tags, notes and teaching cues.
- Custom exercises, including a photo if you add one, and your favorite and hidden exercises. Tags you put on exercises are stored with them.
- Studios: names, city, address, color, notes, available props, the springs on the studio's equipment, and the rates and currencies you enter.
- Your schedule: scheduled classes, repeating series, cancellations and paid status.
- Teaching sessions: when you taught, the exercises taught, and anything you add when finishing a class, such as an attendance count, a rating and session notes.
- Your teaching settings: your usual class length, level, apparatus, currency, pace, and how long before a class you want a reminder. These are stored with your account so they follow you to a new phone.

Photos you add to your own exercises are stored privately and can be opened only from your account. They may show people; please add a photo of a person only if you have the right to. A photo is deleted when you delete the exercise or your account.

**Support requests**
- When you contact support from the app, the email it prepares includes your app version, iOS version, device model, account email and account ID, so I can help you. You can edit or remove these details before sending.

**Information that stays on your device**
- Whether reminders and calendar export are on, and your onboarding progress.
- Class reminders are scheduled as local notifications on your device. They are not sent through my servers.
- **Your calendar.** If you turn on calendar export, the app writes your classes into the calendar on your device: the plan's title, the time and the studio. Your class note is added only if you turn on "Include class notes", which is off by default; anyone who can see that calendar can then read the note. If you use "From my calendar", the app reads the events of the next four weeks on your device so you can pick the ones that are classes. For the events you pick, only the start time and length are kept. Event titles and locations are never stored or uploaded, and the app never uploads your calendar.
- **Lock Screen and Dynamic Island.** While you are teaching a class, the plan's title, the studio's name and the exercise names are shown on your Lock Screen and Dynamic Island. Notes are never shown there. Nothing leaves the phone.
- **The Home Screen widget** shows your next class: its time, plan title and studio. Notes are never shown there.
- A local copy of your data, so the app works offline.

**Crash reports and usage counts**

The app sends two kinds of technical information, so I can fix problems and see which features are used. Neither includes your name, your email address, or anything you wrote: no class titles, notes, studio names or exercise names.

- **Crash and error reports.** When the app crashes or an operation fails (for example, a sync that does not go through), a report is sent: what failed and where in the app's code, the app version, the phone model, iOS version and similar technical details (such as language, time zone and free memory), and the names of the last few actions in the app (such as "class scheduled"). Reports are not connected to your account. The service receives the internet address (IP) a report is sent from, uses it to work out an approximate location (city and country), and does not store the address.
- **Usage counts.** The app counts a small set of actions, such as "plan created", "class scheduled" or "teaching finished", with a few fixed details (for example, which apparatus). With each count it sends the app version, iOS version, phone model, screen size, language and region, display settings such as text size and light or dark mode, and how many days the app was used in the last month. So that one person is counted once, each count carries a code made from your account ID by one-way hashing on your phone, which is hashed again on the server. The code cannot be turned back into your account, and I cannot look anyone up with it. No IP address is stored and no location is worked out.

Both are on by default. You can turn both off at any time in Profile → Settings → Privacy → "Share crash and usage data". The setting applies to the phone it is set on.

**What the app does not collect**
- No contacts, health data from Apple Health, advertising identifiers, or browsing history.
- No precise location. The app never asks for your location. The crash-reporting service works out an approximate location (city) from the internet address a report is sent from; see below.
- No advertising tools are included in the app.

**Information about your own clients**
- The app does not ask for information about your students. If you write about a client in a free-text note (for example an injury to work around), you are responsible for having the right to record it. Please avoid entering names or sensitive health details about clients.

**Files you share yourself**
- You can send a plan to another instructor as a file, export your earnings, or share a class as a PDF. These files are made on your phone and go only where you send them; they do not pass through my servers. If you choose "with my notes", the plan file includes your notes. Once a file has left the app, this policy no longer covers what happens to it.

## Why the information is used

- To create and secure your account and sign you in.
- To store, sync and back up your content across your devices.
- To provide the app's features, such as scheduling, reminders, earnings totals and teaching mode.
- To answer support requests.
- To find and fix crashes and errors, and to understand which features are used, without identifying you.
- To keep the service secure and to comply with legal obligations.

The legal bases are performing our agreement with you (providing the app you signed up for), my legitimate interest in keeping the service secure and working and in understanding how the app is used (the crash reports and usage counts described above, which you can turn off), and your consent where the app asks for it (for example notifications and calendar access, which you can withdraw in iOS Settings).

## Where the information is stored and who processes it

Your data is stored with **Supabase**, which provides the app's database, authentication and file storage. Supabase hosts the data on Amazon Web Services servers in the **European Union (Ireland)**. Other service providers involved:

- **Backblaze**, which stores encrypted backups of the database and of stored photos in its EU region. The backups are encrypted before they are uploaded, and only I hold the key.
- **The nightly backup** is made on a computer that I own and keep in Israel. It copies the data from the servers in the EU, encrypts the copy, uploads it to Backblaze, and then deletes its own copy. **GitHub** starts this job on schedule; the data does not pass through GitHub's servers.
- **Sentry** (Functional Software, Inc.), which receives crash and error reports and stores them in the European Union (Germany).
- **TelemetryDeck** (TelemetryDeck GmbH, Germany), which receives the usage counts and stores them in the European Union.
- **Apple**, if you use Sign in with Apple.
- **Google**, if you use Google sign-in.
- **Google (Gmail)**, which sends the account emails: the link that confirms a new email account and the link for resetting a password. They are sent from the support address above. Google receives your email address and the content of that email, and may process them outside the European Union.
- **Your email provider and mine**, when you email support.

These providers process data on my behalf under their own security and privacy terms. I am based in Israel and the servers are in the EU, so if you are elsewhere your data is transferred internationally. The nightly backup passes through my computer in Israel on its way back to the EU. I rely on the providers' contractual safeguards for those transfers.

I don't sell or rent your personal data, and I don't share it with third parties for their own marketing. I may disclose information if required by law or to protect the rights and safety of users.

## How long it is kept

Your account and content are kept for as long as your account exists. When you delete your account in the app (Profile → Delete Account), your account, your content, your profile photo and the photos of your own exercises are deleted from the servers, and the local copy on that device is removed. Encrypted backups are kept for 30 days and then deleted, so a deleted account can remain in backups for up to 30 days.

Signing out does not remove the local copy on your device. It is kept so that changes you made offline are not lost, and it is shown again only after you sign in to the same account. To remove it, delete your account or delete the app.

Crash and error reports are deleted after 90 days at most. Usage counts hold nothing that identifies you and are kept for as long as they are useful for comparing versions of the app.

## Your rights

Depending on where you live (including under the Israeli Privacy Protection Law and, for users in the EU or UK, the GDPR), you may have the right to:

- access the personal data I hold about you;
- correct inaccurate data (you can edit most of it directly in the app);
- delete your data (available in the app);
- receive a copy of your data;
- object to or restrict certain processing, and withdraw consent.

You can get a copy of everything your account holds at any time, without asking me: Profile → Export my data makes one file on your phone, which you can save or send wherever you choose.

To exercise any of these rights, email [support.pilatesflow@gmail.com](mailto:support.pilatesflow@gmail.com). I will answer within 30 days. You may also complain to your local data protection authority; in Israel, the Privacy Protection Authority.

## Security

Data is sent over encrypted connections and protected by access controls, so each account can only reach its own data. No system is completely secure, so please use a strong password and keep your device protected.

If I learn of a breach that affects your personal data, I will tell you without undue delay, by email or in the app, and notify the authorities where the law requires it.

## Children

Pilatist is intended for professional instructors and is not directed at children. You must be at least 16 to use it. If you believe a child has created an account, contact me and I will delete it.

## Changes to this policy

If I change this policy, I'll update the effective date above and, for significant changes, let you know in the app or by email.
