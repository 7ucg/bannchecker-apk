# Changelog

## [2.2.0] - 2026-12-05

### Added

- Searchable in-app Help that explains every button and bar (what it does, how, and what for), in all 8 languages; the first-run tutorial was expanded and links straight to Help
- News and offers tab in the menu
- Invite friends: share your invite link, enter a friend's code, and unlock a supporter badge
- Design gallery: publish your own ban screen to the cloud, and browse and remix designs from other users
- In-app ban appeals: submit an appeal and follow its live status, including the ban time and whether the ban is permanent
- Export your history as CSV and JSON files through the share sheet
- Share a result as text, not only as an image
- Multi-number paste is detected and offers a picker
- Report a bug or request a feature from the menu — it goes straight to the team

### Changed

- Fully responsive layout: the ban card, the editor preview and the settings page now adapt to your screen size and font setting - nothing is cut off, too thick, or invisible
- Friendlier design editor: opens on a live preview, a "+ Block" picker instead of a wall of buttons, plain-language labels, undo for destructive actions, and guardrails that keep blocks on screen (a warning with "Bring on screen", plus "Fit to screen width" and "Fit layout to screen")
- Clearer settings page: per-section reset for Colours and Texts, a reset confirmation, and a layout that stays readable on small screens, at large fonts and right-to-left
- Everything now follows the language picker (several places used to follow the device language)
- Per-number rate-limit cool-down with a live countdown, instead of a single global pause

### Fixed

- Ban time, appeal status and "permanent" now show correctly
- Fixed an editor crash and made rendering fail-soft with a copyable report
- Status badge in the theme preview stays legible even when text and background are set to the same colour
- Various overflow and layout fixes on small screens, at large fonts and right-to-left

### Note

- Installs as an update over 2.1.x (same signing key) - no uninstall needed.

## [2.1.2] - 2026-10-20

### Added

- Online Themes: search, categories, favorites, a full preview before applying, and a "Mine" tab to withdraw your own themes
- 8 languages (English, German, Spanish, Portuguese, Arabic, Indonesian, Hindi, Urdu) with a language picker; right-to-left layout for Arabic and Urdu
- Config backup as a file: save and load next to the code export
- Pick a background image in Settings > Background, with a preview
- Discord link in the menu

### Changed

- Background images are stored as files, so settings and exported codes stay small
- Error messages are shorter and easier to read

### Fixed

- "WhatsApp is limiting requests" (`temporarily_unavailable`) was shown as a WhatsApp Mod block; it now shows how long to wait, and only that number is paused until then
- Crash ("Stack Overflow") with large background images or when changing texts with a video background
- Several smaller fixes in the theme gallery and settings

### Note
- Installs as an update over 2.1.1 (same signing key) — no uninstall needed.

## [2.1.1] - 2026-09-22

### Added
- Share your ban result as an image
- Theme gallery to browse and apply ready-made presets
- Online Themes: publish your own ban screen, browse and apply themes from other users, and report inappropriate ones
- Customizable ban details: reorder, rename, hide or add the rows shown for a banned number
- Statistics screen with local check stats and global community totals (checks & users); phone numbers are never shared
- Home-screen widget
- App shortcuts (long-press the app icon)
- Deep links
- First-run onboarding tutorial
- New theme presets (Aurora, Gold, Daylight and more)

### Fixed
- mod_ban is no longer misreported: a number that only has a WhatsApp mod-client refusal now correctly shows as not banned

### Note
- Installs as an update over 2.1.0 (same signing key) — no uninstall needed.

## [2.1.0] - 2026-09-03

### Added
- Custom layout builder: reorder, hide or add every block on the main screen (header, title, inputs, status banner, ban details, button, footer, custom text, spacer, logo)
- Card size slider (60-140%)
- Editable interface texts: title, check button, footer, number placeholder, autofill label, default country code, header decoration
- Separate Status banner and Ban details blocks
- Config export/import: share your full theme, texts and layout as one code (optional API key)
- Panel API key with live daily quota
- History: search, tap to re-check, CSV export
- Optional logo image on the main screen

### Changed
- Result and status can now be positioned independently

### Important
- New signing key. Android blocks updates signed with a different key, so you must uninstall any previous version before installing 2.1.0.

## [2.0.9] - 2026-09-01

### Important
- New signing key. Android blocks updates signed with a different key, so you
  must uninstall any previous version before installing 2.0.9.

### Changed
- Security & stability improvements

## [2.0.8] - 2026-07-17

### Added
- Video (MP4) and animated GIF backgrounds — pick from gallery or load via URL
- Video sound toggle (mute/unmute)
- Blur slider: set blur to 0 for a fully clear see-through card, or up to 28 for heavy frosted glass
- 8 new themes: Tokyo Night, Dracula, Synthwave, Amber, Forest, Cobalt, Sunset, Ice


## [2.0.7] - 2026-07-07

### Added
- Rich ban card with colored badges for ban type, violation, appeal availability
- Appeal status banner: Under Review / Unbanned / Rejected / No Appeal Filed
- Timestamps for ban date and appeal filing date
- EU account indicator
- 9 themes: Ghost, Neon Purple, Crimson, Cyber, Sakura, Void (+ Ocean Blue, Matrix, Rose Gold)

### Changed
- Ghost UI: transparent cards, hairline borders, near-zero color
- Settings dialog redesigned with glassmorphism to match app aesthetic
- Result dialog adapts to selected theme colors
- Status banner glow and color intensity reduced
- Ban card labels in English
- Batch mode removed

### Fixed
- Violation labels and ban type classification

## [2.0.6] - 2026-05-21

### Added
- Glassmorphism card design — card blurs background image for frosted glass effect
- Transparency slider (0–100%) for card opacity and background overlay darkening
- Theme presets: Neon Purple, Ocean Blue, Matrix, Rose Gold — one tap to switch
- Number history: last 30 checked numbers with status badge and timestamp, stored encrypted
- Batch check mode: enter multiple numbers (one per line) and check all at once
- Copy button directly on the status result banner
- Hex color input (`RRGGBB`) in settings color picker — pick any color
- Settings dialog reorganized into collapsible sections (Themes, General, Transparency, Colors, Texts, Result dialog, Background)

### Changed
- Result dialog redesigned: wider layout, dark glass background, colored left status bar, all-white text
- Status, details and batch result panels now use glassmorphism (blur + transparent background)
- All transparency elements scale correctly with card opacity — truly invisible at 0%
- Full English UI — all labels, section titles and messages translated
- targetSdk bumped to 37, minSdk lowered to 21
- ProGuard rules strengthened: 7 optimization passes, tighter keeps, Kotlin null-check removal

### Fixed
- Card not going fully transparent at 0% opacity (gradient replaced with direct alpha color)
- Inner card border and shadow now fade with opacity instead of staying hardcoded visible
- Result dialog background was using accent color as solid fill — now always dark glass

## [2.0.5] - 2026-04-18

### Added
- In-app APK download & install with live progress bar — fallback to browser if permission denied
- Share BanChecker button in menu
- Telegram channel & website links in menu

### Security
- APK signature check, DEX integrity check, clone/repackage protection
- Encrypted local storage (AES)

### Fixed
- Black screen on startup on some devices

## [2.0.4] - 2026-04-11

### Changed
- Update now opens directly in browser instead of in-app download
- Removed `REQUEST_INSTALL_PACKAGES` permission for Play Store compliance

## [2.0.3] - 2026-04-11

### Fixed
- "Open in Browser" and "Install Now" buttons in the update dialog now work correctly
- "Open in Browser" opens the GitHub releases page instead of doing nothing
- Added missing Android manifest queries for `https://` — `canLaunchUrl` returned false on Android 11+ without it
- Null-safe URL handling to prevent crashes when `apkUrl` is missing

### Added
- In-app APK download dialog with real progress bar (MB downloaded + percentage)
- Automatic installer launch after download completes

## [2.0.2] - 2026-04-11

### Security
- Obscured the API
- Added User-Agent validation — only official app requests are accepted

## [2.0.1] - 2026-04-04
### Fixed
- Non-`temporarily_unavailable` API fail responses are now treated as unbanned results
- `temporarily_unavailable` responses still show as a temporary service warning
- Cleaned update-service logging behavior in the app

### Changed
- Bumped the app version to `2.0.1`

## [2.0.0] - 2026-04-04
### Added
- Flutter-native app interface replacing the previous HTML/WebView-based runtime
- Optional result dialog with separate settings for dialog colors and texts
- Crash reporting with file logging and a visible crash popup
- Four APK variants for easier installation across different Android device architectures

### Changed
- Updated the app package to the `2.0.0` release line
- Improved the result dialog design with a darker semi-transparent background and simplified styling

### Fixed
- Fixed ban-check handling for temporary  availability problems so they no longer appear as normal unbanned results
- Fixed background image handling for base64 data sources

### Performance
- Reduced app size to under 43 MB
- Reduced lag by removing the old embedded web runtime and moving to a Flutter-native interface
- Improved startup and overall stability

## [1.0.0] - 2026-01-24
### Added
- Initial release
- Core banned number checker functionality
- Support for multiple number lists
- In-app update system
- GitHub Releases integration
- Direct APK download

### Technical
- Flutter 3.x
- Dart null safety
- HTTP caching with ETag support
- SHA-256 integrity verification
