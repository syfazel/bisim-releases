# Bisim — push-to-talk walkie-talkie for Android

<img src="icon.png" width="96" alt="Bisim icon">

Bisim turns your Android phone into a walkie-talkie. **Hold to talk, let go to listen.** Voice only — no accounts, no texts, no files.

**Download:** [latest release](https://github.com/syfazel/bisim-releases/releases/latest) · **Website:** https://syfazel.github.io/bisim-releases/

Android 7.0 or newer, 64-bit (arm64) phones.

## Features
- **Field Radio talk pad** — a big rubber pad with TX, RX and BUSY lamps; it clicks and vibrates on press, says ON AIR only once the channel is yours, and lifting your finger always stops talking. One talker at a time; a busy channel tells you to wait.
- **Open public channels** — pick a frequency (100–999); anyone in your band on the same frequency hears you.
- **Private channels** — a channel code plus a PIN, shared with your group yourself; never listed; end-to-end encrypted. Each talk turn is up to 60 seconds.
- **Server or Direct** — voice goes through the server, or straight from phone to phone when every phone can reach the others; Auto picks the path.
- **Keeps the line open** — reconnects across Wi-Fi/mobile data changes and runs with an ongoing notification so it can stay on with the screen off.
- **Talk keys** — hold a volume key or your headset button to talk; Opus audio with echo and noise suppression.
- **Night, Day or Auto** theme (Auto follows your phone's dark mode), text that grows with your font size, a short intro on first launch, built-in help, and Help → Diagnostics to share a problem report.
- **Signed, optional updates** from this repository.

## Privacy, plainly
- **Private channels are end-to-end encrypted.** The key is derived on your phone from the channel code and PIN; the relay server cannot hear you. Five wrong PINs lock that phone out of the channel for 15 minutes.
- **Public channels are encrypted in transit only** (phone ↔ relay). They are open to anyone on the same frequency and are **not** end-to-end encrypted.
- **Direct path:** voice goes straight between the phones, encrypted, and the phones on that channel can see each other's internet address — so Direct on public channels stays off unless you turn it on.
- No accounts. Name, quick channels and settings stay on the phone; your name is shown only to people on the same channel. On the server path voice is relayed live by LiveKit Cloud and is not recorded by Bisim. Diagnostics hold timings and states only and leave the phone only if you share them.
- Permissions: microphone, notifications, nearby devices (headset buttons), and "install unknown apps" for Bisim's own updates.

## Install
1. On your phone, open the [latest release](https://github.com/syfazel/bisim-releases/releases/latest) and tap **Bisim-x.y.z.apk**.
2. Open the downloaded file. If Android asks, allow your browser or file manager to **install unknown apps** (Settings → Apps → Special access → Install unknown apps).
3. Tap **Install**, open Bisim and allow the microphone.

**Coming from 1.0.x?** Install the latest version once by hand — the 1.0.x test builds cannot update themselves. From 1.1.0 on, Bisim updates itself.

## How updates work
Each release carries `update.json` and `update.json.sig`:
- `update.json` names the version, the APK URL, its size and SHA-256.
- `update.json.sig` is an Ed25519 signature over the exact bytes of `update.json`.

The app fetches `releases/latest/download/update.json` (fallback: the copy at the root of this site), checks the signature against the public key built into the app, downloads the APK, checks its size and SHA-256, and only then asks Android to install it. Android also refuses any APK not signed with the same certificate as the installed app. Updates are never forced.

Release signing certificate (SHA-256): `a88ae2c44c3b37f99589132d8906cdb7ee1818dae349899831d9df63eb347326`

## Licenses
Bisim is built with Godot Engine (MIT), the LiveKit Android SDK and WebRTC, Kotlin coroutines, and the Noto Sans and Vazirmatn fonts. See [LICENSES.md](LICENSES.md).

© Yasin Fazel
