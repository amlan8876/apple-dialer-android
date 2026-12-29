# Phone — Apple-Style Dialer App for Android

A native, zero-dependency Android Phone & Default Dialer app designed to replicate the Apple iOS Phone app (Light & Dark Mode) with full Android Telecom integration.

## Prebuilt Installable APK

- **APK:** `build/AppleDialer.apk` (compiled for Android 8.0+ / API 26–35, signed with debug key)
- **Package:** `com.appledialer.phone`

### Install on an Android Device

```bash
adb install -r build/AppleDialer.apk
```

Or copy `build/AppleDialer.apk` to your phone and open it to install (enable *Install unknown apps* if prompted). After launching, tap **Set** on the top banner (or open **Contacts → Settings icon → Default Dialer Status**) to set it as your default Phone app for real incoming & outgoing cellular call screens.

### Rebuild from Source

```bash
./build.sh
```

Requires Java 11+ (`javac`, `keytool`) and Android SDK build-tools 35.0.0 (`aapt2`, `d8`, `zipalign`, `apksigner`). Zero internet or Maven downloads required.

## Included Features

### 1. Favorites Tab
- Add contacts via **+** with default action choice (`Call`, `Message`, `Video`, `Mail`)
- Circular gradient avatars with initials
- **Edit** mode to reorder (`↑`/`↓`) or remove favorites
- Info (`i`) button opening the full Contact Poster Detail card

### 2. Recents Tab
- Centered **All | Missed** segmented control pill
- Real-time rounded **Search** bar
- **Edit** mode with **Clear All Recents** and per-row delete
- Missed calls highlighted in iOS Red (`#FF3B30`) with grouped call count badges `(2)`
- Outgoing call arrow icons and smart relative timestamps (`h:mm a`, `Yesterday`, weekday, short date)
- Backed by Android `CallLog.Calls` when permitted

### 3. Contacts Tab
- Large bold iOS title, **My Card** header, real-time search bar
- Alphabetically grouped sections (`A`–`Z`, `#`)
- Interactive right-edge **A–Z quick-jump index scrubber** with haptic ticks
- **+** New Contact sheet (writes to `ContactsContract` when permitted + local storage)
- **Settings gear** opening iOS grouped Phone Settings

### 4. Keypad Tab
- Iconic 3×4 circular Apple buttons with DTMF tones (`ToneGenerator`) and haptic feedback
- Auto-sizing thin formatted phone number display (US, India `+91`, international, USSD `*`/`#`)
- Live **T9 smart contact match** pill above the keypad (tap to fill number)
- Long-press **`0` → `+`**, **`*` → `,` (pause)**, **`#` → `;` (wait)**, **`1` → voicemail**
- Tap green Call button with empty display to redial last dialed number
- **Add Number** quick sheet (Create New Contact / Send Message)
- Backspace (tap to delete one, long-press to clear all)

### 5. Voicemail Tab
- Visual Voicemail list with unread blue indicator dots
- Expandable inline player with interactive **waveform scrubber** and transcript preview
- Call Back, Share, Delete, and **Call Voicemail** button (`TelephonyManager.getVoiceMailNumber()` / configurable number)

### 6. Full-Screen Incoming & Active Call Screen (`InCallService`)
- Registers as Android Default Phone App (`RoleManager.ROLE_DIALER`) and handles `tel:` links
- Dark Contact Poster gradient background with lock-screen wake (`showWhenLocked`, `turnScreenOn`)
- **Incoming Call:** `Remind Me` & `Message` quick replies + **Slide to Answer** capsule (shimmering animated handle) or **Decline / Accept** circular buttons (configurable in Settings)
- **Active Call:** 3×2 frosted glass controls (`audio` earpiece/speaker/Bluetooth picker, `FaceTime`/video, `mute`, `add call`/`merge`, `hold`, `keypad` overlay with live DTMF tones and `Hide`), multi-call swap bar, live call timer, red End Call button
- Proximity sensor screen-off wake lock during earpiece calls
- Minimized green **Touch to return to call** banner when switching back to the dialer tabs

### 7. Contact Poster Card & Phone Settings
- Full-bleed gradient poster header with 4 quick-action tiles (`message`, `call`, `video`, `mail`), recent call history, favorite toggle, share, **Block / Unblock Caller** (`BlockedNumberContract` when default dialer), and delete
- Settings: Default Dialer status, **Appearance** (`Automatic`, `Light`, `Dark`), **Keypad Sounds**, **Haptic Feedback**, **Incoming Call Style**, **Silence Unknown Callers**, **Blocked Contacts** manager, **Voicemail Number**, **My Card** editor, **Sample Data** toggle, and instant **Preview Incoming Call** / **Preview Active Call** demos (works even on phones without a SIM card!).

## Note on First Run & Permissions

Sample contacts, call history, and visual voicemails are pre-populated so every screen can be explored immediately on first launch. Once you grant **Contacts**, **Call Log**, and **Phone** permissions, real device data merges in automatically (and sample data can be toggled off anytime in **Settings → Show Sample Contacts & History**).
