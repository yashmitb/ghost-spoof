# CLAUDE.md

Context for Claude working in this repo. No personal data — safe to share.

## What this is
Private fork of **Ghost** (blueturboguy07/ghost-location), branched from **v0.1.6**.
Ghost is an Electron app that sets an iPhone/Android location over USB or Wi-Fi.

This fork adds **one feature**: export a RemotePairing file so an iPhone can hold a
fake location with **no computer attached**. Full user setup: [SPOOF.md](SPOOF.md).
Fork rationale + file-by-file changes: [FORK_NOTES.md](FORK_NOTES.md).

## The core problem (read before changing the feature)
- iOS only keeps a simulated location while a **trusted developer connection** is open.
  Unplug → iOS reverts to real GPS in seconds. No app setting changes this.
- So the spoof CANNOT live in Ghost (desktop). It lives in a phone app, **Locus**
  (github.com/ChrisMack32/Locus), which runs Apple's location sim on-device over a
  **loopback VPN** (LocalDevVPN, tunnel IP `10.7.0.1`).
- Locus needs an **RPPairing file** = idevice format plist with 3 keys:
  `public_key` (32B Ed25519), `private_key` (32B Ed25519), `identifier` (string).
  NOT the normal lockdown pairing record.
- Ghost's job: make that file over USB. Everything else is on the phone.

## Where the feature lives
- `sidecar/ios_bridge.py` — `export-pairing` method + `PhonePairing` class + `rppairing_plist()`.
  Pairs over `com.apple.dt.remotepairingdeviced.lockdown` (promptless on trusted USB).
  Uses a SEPARATE host identity (`phone_pairing_identifier()`) so it never overwrites
  pymobiledevice3's own pairing cache. Verifies the new record on a fresh channel before returning.
- `backend/ios.mjs` — `exportPairing(device)`, USB only.
- `backend/controller.mjs` — `exportPhonePairing(id, save)`, calls a save callback.
- `electron/main.mjs` — `exportPhonePairing` IPC handler: save dialog, writes file mode 0600.
- `electron/preload.cjs` + `src/preview.js` — expose the IPC method.
- `src/main.js` — "Use iPhone without this computer" dialog + "Create pairing file" button.
- Tests: `sidecar/test_bridge.py` (Python), `tests/ios.test.mjs`, `tests/controller.test.mjs`.

## Key facts
- Pinned `pymobiledevice3==11.12.4` (sidecar/requirements.txt) already has
  `RemotePairingLockdownService`. **No upgrade needed.**
- The `identifier` is deterministic: `uuid3(NAMESPACE_DNS, "ghost-phone-pairing."+hostname).upper()`.
  Rebuildable, so re-export registers the same host entry on the phone.
- Needs iOS 17.4+. Built/tested against iOS 26.
- LocalDevVPN from the App Store works IF Device IP set to `10.7.0.1`. Sideloaded copy
  must share the same Apple ID/Team as Locus (see Locus issue #12).

## Dev commands
```sh
nvm use 24          # Electron 44 needs Node >=22.12; repo targets 24
npm ci
npm run runtime:ios # build iPhone sidecar (uses sidecar/.venv, Python 3.13 ok)
npm run dev         # launch app (hot reload)
npm run preview     # browser-only UI, no phone
node --test tests/*.test.mjs
cd sidecar && .venv/bin/python -m unittest test_bridge.py
```
If `runtime:ios` fails, `npm run dev` still runs the sidecar from `sidecar/.venv`.
`npm run runtime:prepare` ALSO downloads Android tools — slow/can time out; use
`runtime:ios` alone for iPhone-only work.

## Rules
- NEVER commit `*rp_pairing_file.plist` or `*.ipa` — gitignored. A pairing file is
  developer access to a phone.
- This is a spoofing tool. Only ever target a phone the user owns or whose owner agreed.
- Public fork `yashmitb/ghost-location` can't be made private (fork of public repo).
  Code also lives in private `yashmitb/ghost-spoof` — share that one.

## Upstream drift
Upstream moved to 0.1.9 (forced "Sign in with publik" + anonymous usage counts).
This fork stays on 0.1.6 to skip both. Rebase onto latest upstream before any PR
back to blueturboguy07.

## Known issues (from Locus repo + real testing)
- "Could not open the developer tunnel" = LocalDevVPN not connected, or another VPN
  active, or Device IP ≠ 10.7.0.1. First teleport must be on Wi-Fi.
- Location only persists while Locus + LocalDevVPN stay running. iOS suspend → reverts.
- After phone reboot, iOS unmounts the developer image → re-run Ghost Prepare over USB.
- Free Apple ID: Locus re-sign every 7 days; max 3 sideloaded apps.
