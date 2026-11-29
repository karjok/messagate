<p align="center">
  <img src="docs/images/messagate_icon_1080.png" width="200" alt="Messagate logo" />
</p>

<h1 align="center">Messagate</h1>

<p align="center">
  <b>An offline, pre-storage SMS spam firewall — rebuilt around a fully user-editable detection engine.</b>
</p>

<p align="center">
  <a href="https://github.com/karjok/messagate/releases/latest"><img src="https://img.shields.io/github/v/release/karjok/messagate?label=GitHub%20Release&logo=github&color=gray" alt="GitHub Release" /></a>
  <img src="https://img.shields.io/badge/Permissions-Zero%20Internet-brightgreen.svg" alt="No Internet" />
  <img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License" />
</p>

<p align="center">
  <img src="docs/images/1_inbox.png" width="31%" alt="Messagate Inbox — clean messages with category icons" />
  <img src="docs/images/2_message_modal.png" width="31%" alt="Message inspector with 1-tap OTP copy" />
  <img src="docs/images/4_detection_rules.png" width="31%" alt="Ordered detection rules list" />
</p>

> **Fork credit:** Messagate is forked from **Heimdall** by [monkeyscript](https://github.com/monkeyscript/heimdall).
> All credit for the original idea, pre-storage interception design, OTP helper, category heuristics
> and the base UI goes to the Heimdall author. This fork is maintained by
> [Karjok Pangesty](https://github.com/karjok) and is licensed under Apache-2.0, same as upstream.

---

## Screenshots

### Before vs. After "Show spam in feed"

The **Show spam in feed** preference controls whether messages caught by the firewall remain visible in Messagate's inbox. It does not change blocking: the pre-storage drop happens when a message arrives. Use the toggle to audit what was caught, then turn it off for a clean feed.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/8_inbox_before_filter.png" width="100%" alt="Inbox before filtering — spam SMS fill the feed with SPAM badges" />
      <br />
      <b>Before</b> — spam visible in the feed, tagged <code>SPAM</code>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/1_inbox.png" width="100%" alt="Inbox after filtering — only clean messages remain" />
      <br />
      <b>After</b> — spam hidden from the feed; clean messages only
    </td>
  </tr>
</table>

> Spam is still kept in Messagate's local log until the 30-day purge, so you can re-enable the toggle to review it.

### Feature Gallery

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/1_inbox.png" width="100%" alt="Inbox with category icons and unread badges" />
      <br />
      <b>Inbox</b><br />
      Category icons (OTP, Bank, Delivery, and more), unread badges, and stacked sender threads.
    </td>
    <td align="center" width="33%">
      <img src="docs/images/2_message_modal.png" width="100%" alt="Message inspector with copy OTP button" />
      <br />
      <b>Message inspector</b><br />
      Linkified body, category tag, and one-tap <b>Copy OTP</b>.
    </td>
    <td align="center" width="33%">
      <img src="docs/images/3_spam_modal.png" width="100%" alt="Spam message inspector with SPAM badge" />
      <br />
      <b>Spam inspector</b><br />
      See the sender, category, and full body; copy or delete it.
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/4_detection_rules.png" width="100%" alt="Detection rules list with priority, action, field and match chips" />
      <br />
      <b>Detection rules</b><br />
      Ordered priority list; each card shows action, field and match type.
    </td>
    <td align="center" width="33%">
      <img src="docs/images/5_rule_editor.png" width="100%" alt="Rule editor with field, match type, action and stop after match" />
      <br />
      <b>Rule editor</b><br />
      BODY / SENDER / BOTH, six match types, four actions, stop-after-match.
    </td>
    <td align="center" width="33%">
      <img src="docs/images/6_rule_testbench.png" width="100%" alt="Live test bench showing MATCH to BLOCK dropped" />
      <br />
      <b>Live test bench</b><br />
      Paste a sample SMS and see <code>MATCH → BLOCK</code> before saving.
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/7_settings.png" width="100%" alt="Settings screen with master switch, spam filter, quick block and backup" />
      <br />
      <b>Settings &amp; Quick Block</b><br />
      Master switch, spam filter, keyword/REGEX chips, and JSON backup.
    </td>
    <td align="center" width="33%">
      <img src="docs/images/9_search.png" width="100%" alt="Search results with stacked sender threads" />
      <br />
      <b>Search &amp; threads</b><br />
      Debounced search across sender and body; consecutive SMS stack into one card.
    </td>
    <td align="center" width="33%">
      <img src="docs/images/10_multi_select.png" width="100%" alt="Multi-select delete mode with selected message" />
      <br />
      <b>Multi-select delete</b><br />
      Long-press any row to select, then delete in bulk.
    </td>
  </tr>
</table>

---

## How It Works

Most spam blockers move spam into a folder — it still lives in your phone's SMS database, shows up if you switch messaging apps, and gets backed up to the cloud.

Messagate drops spam **before it is ever saved**. When Messagate is your default SMS app, an incoming SMS that matches a rule is silently discarded: no notification, no vibration, and it **never touches the system SMS database**. Clean messages are written to the Telephony provider and notified as usual. If you switch back to Google Messages, your inbox is already clean.

---

## What This Fork Adds

The upstream project is a solid keyword blocker. This fork keeps the interception model and privacy guarantees, and replaces the fixed keyword logic with a small, deterministic rule engine plus the tooling around it.

| Capability | Heimdall (upstream) | Messagate (this fork) |
| :--- | :---: | :---: |
| Pre-storage spam drop | Yes | Yes |
| Zero internet / no telemetry | Yes | Yes |
| Rule matching | Keyword contains | **CONTAINS / WORD / PREFIX / SUFFIX / EXACT / REGEX** |
| Match target | Message body | **Body, sender ID, or both** |
| Rule actions | Block | **BLOCK / ALLOW / TAG / MUTE** |
| Rule order & precedence | — | **Priority list; first BLOCK wins; TAG/MUTE continue unless stop-after-match; ALLOW always first** |
| Rule tester | — | **Live test bench inside the editor** |
| Quick block | — | **One field: TEXT or REGEX, matches sender + body** |
| Backup / restore | — | **Rules + switches as JSON (SAF file picker)** |
| Multi-select delete | Inbox | **Inbox (whole row) + Detection Rules list** |
| Distribution | F-Droid | **GitHub Releases only** |
| App id | `com.heimdall.app` | `com.messagate.app` |

### Highlights

- **Ordered detection engine** — rules evaluate top to bottom; each can stop processing. `ALLOW` rules run in a first pass, so a sender matched by an ALLOW rule is never blocked by a broad BLOCK pattern. Regex compilation is validated in the editor and capped at 256 characters. Evaluation uses a cooperative 40 ms budget between rules plus exception guards, so a malformed rule cannot crash the receiver; a single pathological regex is not preempted.
- **Anti-evasion normalization** — one shared normalizer (zero-width/format characters stripped, locale-safe lowercase, 4 KB cap) is used by live SMS, inbox import and re-evaluation, so spam verdicts never diverge between paths.
- **Quick Block** — Settings → Quick Block: type a word or flip to REGEX; it matches the **sender ID or body** and is inserted at the top of the rule list. Every rule — quick, migrated keyword, or engine-made — appears there as a deletable chip.
- **Detection Rules screen** — drag-free ordering (move up/down), enable/disable, per-rule action and category, live test bench, JSON import/export, long-press multi-select delete.
- **Backup / Restore** — export rules and switches to `messagate-backup-YYYY-MM-DD.json` and import them on another device. Message contents are never included.
- **Rebrand & UI polish** — monoline G+M logo (with a padded Android 12 splash icon), vector icons for every category and the spam warning flag, compact message header (a warning badge with the matched rule name or pattern instead of two chips), yellow text cursors, consistent destructive button styling, fixed label wrapping.
- **Legacy keyword migration** — existing **Messagate** keyword lists from pre-rebrand builds are converted to `BLOCK` rules on first run; nothing is lost. Upstream Heimdall data cannot be imported because the app id changed.
- **Hidden easter egg** — long-press the logo. That's all we're saying.

Roadmap: user-defined categories (add/rename/recolor/reorder), category filters in the inbox, saved views, and undo for bulk deletes. See [`docs/customization-plan.md`](docs/customization-plan.md).

---

## Installation

Releases are published **only on GitHub** (this fork is not on F-Droid):

**[Download the latest APK](https://github.com/karjok/messagate/releases/latest)**

- **New app id:** Messagate installs as `com.messagate.app`, so it does **not** replace an existing Heimdall install and cannot import its data. Uninstall the upstream app to avoid duplicate notifications from its `SMS_RECEIVED` receiver.
- Requires Android 8.0+ (API 26). Tested on Android 13–15.
- Automatic updates: add `https://github.com/karjok/messagate` to [Obtainium](https://github.com/ImranR98/Obtainium).
- Sideloading, Play Protect and restricted-permission help: [`docs/installation.md`](docs/installation.md).

After launching, grant the default-SMS role (required for pre-storage blocking) and notification permission.

---

## Build From Source

### Requirements

| Tool | Version |
| :--- | :--- |
| JDK | 17 or newer (CI uses 17) |
| Android SDK | Platform 34 + Build-Tools 34.0.0 |
| Gradle | included via `./gradlew` (8.9) |
| Kotlin / AGP | 2.0.0 / 8.5.2 |

### 1. Clone and configure the SDK

```bash
git clone https://github.com/karjok/messagate.git
cd messagate

# Point Gradle at your Android SDK (or export ANDROID_HOME instead)
printf 'sdk.dir=%s\n' "$HOME/Android/Sdk" > local.properties
```

`local.properties` is git-ignored. Android Studio users can just open the project and let it generate the file.

### 2. Run the tests and build a debug APK

```bash
# 14 unit tests for the rule engine (JVM, no device needed)
./gradlew testDebugUnitTest

# Debug build → app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleDebug

# Install on a connected device
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### 3. Build a signed release

Release signing is configured through environment variables — never commit a keystore.

```bash
# Place the keystore in the repository root as messagate-release.jks
# (heimdall-release.jks is accepted as a fallback)

export KEYSTORE_PASSWORD='…'
export KEY_PASSWORD='…'
export KEY_ALIAS='messagate'      # default

./gradlew assembleRelease
# → app/build/outputs/apk/release/Messagate-v1.1.0.apk
```

If the keystore or passwords are missing, Gradle still builds an unsigned release.

### 4. Automated release (GitHub Actions)

[`.github/workflows/release.yml`](.github/workflows/release.yml) builds and publishes the APK when a `v*` tag is pushed. Required repository secrets:

- `KEYSTORE_BASE64` — base64 of `messagate-release.jks`
- `KEYSTORE_PASSWORD`
- `KEY_PASSWORD`
- `KEY_ALIAS`

```bash
git tag v1.1.0
git push origin v1.1.0
```

---

## Project Layout

```
app/src/main/java/com/messagate/app/
├── core/engine/        ordered rule engine, compiler, JSON repository, migration
├── data/               message log, prefs, backup/restore, prefs rename migration
├── receiver/           SMS/MMS receivers, OTP copy receiver
├── service/            headless SMS send service (default-SMS eligibility)
├── ui/settings/        rules screen, editor, backup launchers
├── util/               normalizer, OTP, category heuristics, linkify, notifications
└── MainActivity.kt     inbox, detail modal, settings
app/src/test/           JVM tests for the rule engine
docs/                   features, installation, customization plan
```

Detection flow: `SmsReceiver` → `DetectionService` (engine) → `PreferencesManager` log → Telephony provider (clean only, when Messagate is the default SMS app) + notification. The same engine classifies imported and re-evaluated messages.

---

## Privacy

- **No `INTERNET` permission** — the APK cannot reach the network.
- No analytics, accounts, ads or cloud sync.
- All rules, logs and backups stay on the device; backups are written only where you choose in the system file picker.
- When Messagate is the default SMS app, messages classified as spam are withheld from Android's SMS database by design.

---

## Credits & License

- **Original project:** [Heimdall](https://github.com/monkeyscript/heimdall) by **monkeyscript** — interception architecture, OTP extraction, category heuristics, base UI and the original documentation.
- **This fork:** maintained by **Karjok Pangesty** ([@karjok](https://github.com/karjok)).
- **License:** [Apache License 2.0](LICENSE). The original copyright notice (`Copyright 2026 monkeyscript`) is retained; modifications are released under the same license.
- Vector icons, monoline logo and splash artwork are part of this fork.

If you find a bug or have a feature request for the fork, please [open an issue](https://github.com/karjok/messagate/issues). For the original app, use the [upstream tracker](https://github.com/monkeyscript/heimdall/issues).
