<div align="center">

<img src="images/logo.png" width="112" height="112" alt="BanChecker logo" />

# BanChecker

**Check whether a WhatsApp number is banned, in seconds, on your phone.**

Fast checks. A result screen you can fully redesign. 8 languages. Your numbers are never shared.

[![version](https://img.shields.io/badge/version-2.2.0-2ECC71)](releases/latest.json)
[![Android](https://img.shields.io/badge/Android-5.0%2B%20(API%2024)-3DDC84?logo=android&logoColor=white)](#download)
[![download](https://img.shields.io/badge/download-28%20MB-3498DB)](#download)
[![languages](https://img.shields.io/badge/languages-8-E67E22)](#languages)
[![license](https://img.shields.io/badge/license-Apache--2.0-777)](LICENSE)

</div>

---

## Download

| APK | Get it | Use this if… |
| --- | --- | --- |
| **arm64** _(recommended)_ | **[Download arm64](https://github.com/7ucg/bannchecker-apk/raw/main/Apks/2.2.0/banchecker-arm64.apk)** | You have a modern Android phone or tablet. Best choice for almost everyone. |
| **arm** | [Download arm](https://github.com/7ucg/bannchecker-apk/raw/main/Apks/2.2.0/banchecker-arm.apk) | You have an older 32-bit ARM device. |

> **Latest:** `2.2.0` - released `2026-12-05` - Android 5.0+ - about 28 MB

Not sure? Pick **arm64** first; if it refuses to install, use **arm**.

---

## What is BanChecker?

BanChecker tells you whether a phone number is banned on WhatsApp: a normal ban, a temporary one, or a moderation block, with the ban time, the appeal status, and more. The whole result screen is **yours to customise** - colours, texts, background, logo, and a full drag-and-drop layout builder - so a reseller can brand it once and hand it to their customers.

Everything runs for you privately. **The numbers you check are never shared**, and the community statistics are counts only.

---

## Screenshots

<div align="center">

<!-- SCREENSHOTS -->

</div>

---

## How to use it

1. **Install** the APK (see [Download](#download)) and open **BanChecker**. On first launch a short tutorial walks you through the app, then opens the full Help page.
2. **Enter a number** in international format (country code + number), or paste several at once and pick one from the list.
3. **Tap Check.** Within seconds you get one of:
   - **Not banned** - the number is fine.
   - **Banned** - with the ban type, violation category, whether it is permanent, the ban date, and the appeal status.
   - **Temporary limit** - WhatsApp is rate-limiting; the app shows how long to wait and pauses only that number.
4. **Act on the result:** open the in-app **appeal** composer and follow its live status, **share** the result as an image or as text, or find the number again later in **History**.
5. **Make it yours:** open **Settings** to change colours, texts, background and logo, or open the **design editor** to drag every block into place. Save it, or export the whole look as one code to share.

---

## Feature list

**Checking**

- Check any WhatsApp number for a ban in seconds
- Clear result: not banned / banned / temporary limit
- Rich ban card: ban type, violation category, appeal availability, EU-account indicator
- Ban date and appeal-filing date
- Appeal status fetched automatically: under review, unbanned, rejected, or none filed, with a refresh button
- Permanent-ban detection
- Per-number rate-limit cool-down with a live countdown (only the limited number pauses)
- Paste several numbers at once and pick from a list

**Appeals**

- Submit a ban appeal from inside the app
- Follow the appeal status live, including the ban time and whether the ban is permanent

**History and sharing**

- History of your checked numbers with status and time; search and tap to re-check
- Export your history as CSV and JSON files through the share sheet
- Share a result as an image
- Share a result as text

**Make it yours (design)**

- Editable interface texts: title, check button, footer, number placeholder, autofill label, default country code, header decoration
- Full colour control: accent, text, buttons, card, status banners
- Backgrounds: image, GIF or video, with a card-opacity and overlay slider
- Optional logo on the main screen
- Drag-and-drop layout builder: reorder, hide or add every block (header, title, inputs, status banner, ban details, button, footer, custom text, spacer, logo)
- Customisable ban-detail rows: reorder, rename, hide or add the rows shown for a banned number
- Theme gallery with ready-made presets
- Online themes: publish your own screen, browse and remix themes from other users, mark favourites, and report inappropriate ones
- Design gallery: publish your own ban screen to the cloud and browse and remix designs from others
- Config export and import: share your full theme, texts and layout as one code, or save and load a backup file
- Per-section reset for Colours and Texts

**Everyday**

- News and offers tab
- Invite friends: share your link, enter a friend's code, and unlock a supporter badge
- Home-screen widget
- App shortcuts (long-press the app icon)
- Deep links
- Local and global statistics (checks and users); numbers are never shared
- Searchable in-app Help that explains every button and bar
- Report a bug or request a feature from the menu — it goes straight to the team
- First-run onboarding tutorial
- 8 languages with a picker, including right-to-left layout

**Under the hood**

- Fully responsive layout: the ban card, the editor preview and the settings adapt to screen size and font setting; nothing is cut off, too thick, or invisible
- Friendlier design editor: opens on a live preview, a "+ Block" picker instead of a wall of buttons, plain-language labels, undo for destructive actions, and guardrails that keep blocks on screen
- Encrypted local storage
- In-app update from a signed release

---

## Install notes

- **Updating from 2.1.x?** This build uses the **same signing key**, so it installs **in place as a normal update - no uninstall needed**, and your settings are kept.
- Installing an **old store build** signed with a different key? Uninstall that first, then install this APK.
- You may need to allow **install from unknown sources** in Android settings before opening the APK.

---

## Languages

English, Deutsch, Espanol, Portugues, العربية, Bahasa Indonesia, हिन्दी, اردو - with right-to-left layout for Arabic and Urdu.

---

## Release notes

See **[CHANGELOG.md](CHANGELOG.md)** for the full release history.
