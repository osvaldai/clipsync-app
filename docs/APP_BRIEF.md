# ClipSync (clipsync-app repo) — Agent Brief

> **Critical fact:** this repository is ONLY the public product page + docs + media for ClipSync.
> It contains **no source code, no build files, no tests** (`git ls-files` = 18 files: README x2, LICENSE, 2 docs, issue template, 11 PNGs).
> `README.md:84`: "The source code is not published here." `docs/FAQ.md:96-97`: proprietary software.
> Anything about internals (architecture, SDKs, versions, build) is therefore **unknown** from this repo.
> Facts below come from README/INSTALL/FAQ (marketing/user docs) and are claims by the vendor, not verified against code.
> Snapshot: origin/main @ `3718cb8` (2026-10-26).

## 1. What it is

- **Name:** ClipSync, by Osvald Studio (`README.md:84`, `LICENSE.md:1`). Site: https://osvald-studio.com/clipsync (`README.md:13`).
- **Purpose:** connects an Android phone to Linux, Windows and macOS computers over the same local Wi-Fi: shared clipboard (text, rich text, links, images), file transfer (resumable, SHA-256 verified), phone notifications on computer (reply/actions), calls (see/answer/decline/hang up; audio stays on phone), media control both ways (incl. MPRIS/Spotify), phone photo gallery browsing, screen mirroring with sound and optional mouse/keyboard control, find-my-phone, open-link-on-other-device (`README.md:26-36`).
- **Target users:** people who use an Android phone with desktop OSes; privacy-minded (no account, no cloud, no analytics) (`README.md:5-6,52-58`).
- **Platforms** (`README.md:44-48`): Android 8.0+ (APK, no Google services needed); Linux (AppImage / .deb, tray, autostart, MPRIS); Windows (installer / portable .exe); macOS 13+ (menu-bar app, .dmg). **No iOS.** No web app. **No central server for data** (`README.md:50`, `docs/FAQ.md:78-79`). A vendor server exists for licensing and update manifests (see §3, §4).
- **Package ids / bundle ids:** unknown (not in repo). Keychain item name "ClipSync" (`docs/INSTALL.md:63`); Linux deb package name `clipsync` (`docs/INSTALL.md:61`); Linux config dir `~/.config/ClipSync` (`docs/INSTALL.md:61`).
- **Distribution / store status:** NOT on Google Play. Android is an APK downloaded from the vendor site (`docs/FAQ.md:75-76`, `docs/INSTALL.md:3,7`); checksums on https://osvald-studio.com/download. Android self-updates (see §2). Windows installer is not CA code-signed (SmartScreen warning, `docs/INSTALL.md:30`); macOS app is not notarized/verified ("Open Anyway", `docs/INSTALL.md:35-36`). No App Store listing.
- **Version:** unknown (docs use `<version>` placeholders, `docs/INSTALL.md:7,22-23`).
- **Languages (UI):** English, Ukrainian, Polish, German, Spanish, French, Portuguese (BR), Italian, Turkish, Czech (`README.md:71-73`). Repo docs exist in English and Ukrainian only (`README.uk.md`).

## 2. How it works for the user

Flow per `docs/INSTALL.md`:
1. **Install** — Android: download APK, allow installs from browser/file manager, tap Install (`:7-8`). Linux: `sudo apt install ./ClipSync-<v>-amd64.deb` or chmod +x AppImage (`:22-23`). Windows: Setup.exe or portable (`:30`). macOS: dmg → Applications → System Settings → Privacy & Security → Open Anyway, or `xattr -dr com.apple.quarantine /Applications/ClipSync.app` (`:34-36`).
2. **Permissions (Android)** (`:9-13`):
   - Notifications — show phone notifications on computer + media control.
   - Nearby devices / Local network (Android 13+ / 17+) — discovery on Wi-Fi.
   - Camera — only to scan pairing QR (QR scanning built in, no Google services).
   - Optional, asked only when enabling the feature in Settings: Calls, Photos, Microphone (mirroring audio), Accessibility (control phone from computer during mirroring; `docs/FAQ.md:84-85`).
   - macOS: Local Network; Automation for Spotify/Music (`:37-38`). Linux: ufw rule needed (`:24-25`).
3. **Pairing** (`:40-47`): same Wi-Fi → open **Devices** on both → tap **Pair** → 6-digit code (SAS) on both screens, approve if equal. Discovery: Bonjour/DNS-SD plus UDP probe (`README.md:50`); manual IP entry on computer as fallback (`:47`). No guest-Wi-Fi/VPN.
4. **Core use:** clipboard sync works with several paired devices at once (`README.md:26`). Android 10+ cannot read clipboard in background: send via open app, "Send clipboard" tile/notification, or Share sheet; receiving works in background (`:14`). Secrets (from password managers) are memory-only, not in history, cleared after 45 s (`README.md:28`).
5. **Files** saved to `Downloads/ClipSync` (computer) and `Download/ClipSync` (phone); never overwritten, numbered copy instead (`docs/FAQ.md:93-94`).
6. **Settings** mentioned: *Check for updates* (Android daily check on Wi-Fi; manifest signed, also verified against app signing key; Obtainium supported) (`:18`); *Start at login* (Linux XDG autostart, `:26`); **License → Activate / Deactivate this device** (`:52,54`).
7. **Uninstall** (`:58-63`).

## 3. Money model

Source: `README.md:60-66`, `docs/FAQ.md`, `docs/INSTALL.md:49-56`. No code constants available here → product ids/paths **unknown**.

| Aspect | Documented fact |
|---|---|
| Download | Free (APK/installers from website) |
| Trial | **7-day** full trial after the **first pairing** (`README.md:66`, `FAQ.md:87-88`). Where computed: unknown |
| Paid | **One-time $19 license key**, all features, up to **5 devices**, updates included (`README.md:64`, `FAQ.md:66-67`) |
| Subscription | **None** — FAQ explicitly "No" (`FAQ.md:66-67`) |
| Payment | USDC on Base network, crypto only, no card, no account; website `/buy` page; key shown after 6 confirmations (~1 min) (`FAQ.md:69-73`) |
| Key format | `OSV-XXXX-XXXX-XXXX-XXXX` (`INSTALL.md:51`) |
| Activation | Settings → License → Activate, paste key; device takes one of 5 seats → "Pro". Other paired devices get the license over Wi-Fi (encrypted) and register their own seat (`INSTALL.md:52-53`) |
| Server verification | Yes: app re-checks license with the vendor server ~monthly, works offline in between (`INSTALL.md:56`). Seat unlink also at https://osvald-studio.com/activate (`:54`) |
| Free tier | Clipboard **text and links** with **one** paired device; pairing with code (`README.md:66`) |
| Paywall entry points / restore | unknown (no UI in repo). "Restore" ≈ re-entering the same key |
| IAP / Play Billing | **None** (not on Play) |

**Does it match "free download, 14-day full-Premium trial, then lifetime purchase AND monthly subscription"? NO.** Actual documented model: free download, **7-day** trial, then **lifetime** one-time $19 key (crypto). **No monthly subscription**; no store IAP.

## 4. Architecture

Not inferable from this repo (no code). What the docs reveal:

| Path | Role |
|---|---|
| `README.md`, `README.uk.md` | Product page (EN / UK), mirrored structure |
| `docs/INSTALL.md` | Install, permissions, pairing, licensing, uninstall |
| `docs/FAQ.md` | FAQ (pricing, crypto, privacy, offline, KDE Connect) |
| `media/icon.png`, `media/feature-graphic.png` | Branding (96px icon / hero graphic) |
| `media/phone/01-06.png`, `media/uk/01-04.png` | Screenshots (EN 6, UK 4); README uses 01-04 |
| `.github/ISSUE_TEMPLATE/bug_report.md` | Bug template (asks platforms + versions, no personal data) |
| `LICENSE.md` | One line: MIT NOT granted for software; docs/media © Osvald Studio |

Documented product internals (vendor claims, `README.md:52-58`, `docs/INSTALL.md`):
- **Crypto:** per-pair ECDH P-256 + AES-256-GCM E2E; mirroring has per-session key; SAS 6-digit pairing code.
- **Key storage:** Android Keystore, macOS Keychain, Windows DPAPI, Linux Secret Service.
- **Network:** LAN only. TCP ports 8766-8768, UDP 8770, mDNS UDP 5353 (`INSTALL.md:25`). No relay.
- **Vendor backend:** license server (activate/deactivate/monthly check), crypto payment page, download page with SHA-256, signed update manifest. Implementation: unknown.
- **Android extras:** QR scanning built in (no Play services), Accessibility service for remote control, Quick-settings "Send clipboard" tile, in-app updater.
- Desktop framework (Electron/Qt/native?), Android language, SDK versions, build flavors: **unknown**.
- Third-party deps: unknown. Obtainium and Spotify/Music automation are only mentioned as compat.

## 5. Build, test, run

- This repo: nothing to build. Docs are plain Markdown; view/edit directly. No CI config (`.github/` has only the issue template).
- Source code lives elsewhere (private, location **unknown**). `gradle-light`/JDK guidance is not applicable here; check the private source repo.
- Tests: none here (0).
- Signing: unknown. Docs only say the Android APK is verified against the app's signing key and a signed manifest (`INSTALL.md:18`), Windows installer is not CA-signed (`:30`), macOS not notarized (`:35`).
- Secrets: nothing secret-like is tracked (`git ls-files` checked by name only).

## 6. Change history

Only 2 commits on `origin/main` (`git log`):
| Commit | Date | Change |
|---|---|---|
| `40a0452` | 2026-10-25 | docs: ClipSync product page, install & activation guide, FAQ (initial content) |
| `3718cb8` | 2026-10-26 | docs: switch domain references to osvald-studio.com |

No releases/tags documented. **Remote branches:** only `origin/main` (and `origin/HEAD`). No open unmerged branches. Current worktree is at detached `HEAD`.

## 7. Docs index

| Path | Summary |
|---|---|
| `docs/INSTALL.md` | 63 lines: per-OS install, permissions, firewall, pairing, license activation, uninstall |
| `docs/FAQ.md` | 34 lines: subscription (no), crypto payment, no-Google, LAN-only, KDE Connect, Accessibility, free tier, license move, file locations |
| `README.md` | 85 lines: features, platforms, privacy, pricing, languages, support |
| `README.uk.md` | Ukrainian translation of README (must be kept in sync manually) |
| `LICENSE.md` | Proprietary notice |
| `.github/ISSUE_TEMPLATE/bug_report.md` | Bug report template |

No `docs/plans`, `docs/lanes`, PLAY or App Store docs exist in this repo.

## 8. Known issues / risks / TODO

- No code TODOs (no code). No lane reports/audits in repo.
- **Medium — mismatch with fleet assumption:** monetization is 7-day trial + $19 lifetime crypto key, no subscription, no stores. Any agent expecting 14-day/IAP/subscription must not "fix" docs to that without owner decision.
- **Low — doc consistency:** README says Android 13+ / "17+" local-network permission (`INSTALL.md:11`, "Android 13+ / 17+"); wording is ambiguous, unverified.
- **Low — translations:** `README.uk.md` only; FAQ/INSTALL have no UK version; 10 UI languages vs 2 doc languages.
- **Low — trust friction (documented):** unsigned Windows installer, un-notarized macOS app, sideloaded APK; relies on published SHA-256.
- **Info:** claims (E2E, no telemetry) cannot be verified from this repo.
- Unknown: whether docs match the latest shipped app version.

## 9. Quick facts for agents

- This repo = public marketing/docs only. To change app behavior, find the **private source repo** (unknown here); do not look for code here.
- Pricing text appears in 3 places that must stay consistent: `README.md:60-66`, `README.uk.md:65-67`, `docs/FAQ.md:66-67,87-88`, plus `docs/INSTALL.md:49-56`. Trial = 7 days, price = $19, seats = 5.
- Ports to keep in sync with the app: TCP 8766-8768, UDP 8770, 5353 (`INSTALL.md:25`).
- Domain is `osvald-studio.com` (commit `3718cb8`); URLs: /clipsync, /download, /buy, /activate, /support.
- Don't add secrets, logs with personal data, or source code to this public repo (`bug_report.md`, `LICENSE.md`).
- Untracked `.agent-lean-last.md(.err)` in the checkout are untracked agent artifacts, not project files (unknown origin; do not commit).
- Screenshots: `media/phone` (EN) vs `media/uk`; update both sets when UI changes.
- Contact domain/support: https://osvald-studio.com/support; issues via GitHub Issues tab.

## Appendix A. Feature → documentation map (for doc edits)

| Feature | Where described |
|---|---|
| Clipboard sync | `README.md:26`; Android background limits `INSTALL.md:14` |
| Secrets (45 s clear) | `README.md:28` |
| Files / resume / SHA-256 | `README.md:27`; save locations `FAQ.md:93-94` |
| Notifications, calls, media | `README.md:29-31`; permissions `INSTALL.md:10-13` |
| Photos, mirroring | `README.md:32-33`; Accessibility `FAQ.md:84-85` |
| Pairing / discovery | `INSTALL.md:40-47`; `README.md:50` |
| Licensing | `README.md:60-66`; `INSTALL.md:49-56`; `FAQ.md:66-73,90-91` |
| Updates | `INSTALL.md:18` (Android only documented) |
| Firewall ports | `INSTALL.md:24-25` |

## Appendix B. External URLs referenced (all vendor-owned unless noted)

- `https://osvald-studio.com/clipsync` (product), `/download` (APK/installers + SHA-256), `/buy` ($19 USDC checkout), `/activate` (unlink devices), `/support`.
- `https://github.com/ImranR98/Obtainium` — third-party updater, mentioned only (`INSTALL.md:18`).
- Not verified from here (no network allowed): whether these URLs are live.

## Appendix C. Verified counts (git, this snapshot)

- Tracked files: 18; commits on main: 2; remote branches: 1 (`origin/main`).
- Doc line counts: `README.md` 85, `README.uk.md` 85, `docs/INSTALL.md` 63, `docs/FAQ.md` 34, `LICENSE.md` 1.
- Media: 12 PNG (icon, feature graphic, 6 EN phone shots, 4 UK shots).

## Appendix D. Open questions for the owner (all "unknown" above)

1. Where is the private source repo(s) for Android / desktop apps and the license/payment server?
2. Android applicationId, macOS bundle id, current released version.
3. Where is the 7-day trial computed (client only, or server-checked)?
4. Is a Play Store / App Store release planned? If yes, the crypto-only model would conflict with store billing rules (assumption, not documented).
5. Is the "Android 13+ / 17+" wording in `INSTALL.md:11` intentional?
