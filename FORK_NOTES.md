# Fork notes

Private fork of Ghost (blueturboguy07/ghost-location), branched from **v0.1.6**.

Goal: spoof an iPhone's location with the computer unplugged. See [SPOOF.md](SPOOF.md) for setup.

## What I added
One feature: export a **RemotePairing file** so a phone-side app (Locus) can run
the location sim itself.

| File | Change |
|---|---|
| `sidecar/ios_bridge.py` | `export-pairing` method. Mounts dev image, pairs over USB (promptless), returns the RPPairing plist Locus reads. Uses a separate host identity so it doesn't touch pymobiledevice3's own pairing cache. |
| `backend/ios.mjs` | `exportPairing()` — USB only. |
| `backend/controller.mjs` | `exportPhonePairing()` — hands the record to a save callback. |
| `electron/main.mjs` | Save dialog, writes file 0600. |
| `electron/preload.cjs`, `src/preview.js` | Wire the IPC method. |
| `src/main.js` | "Use iPhone without this computer" dialog + **Create pairing file** button. |
| `sidecar/test_bridge.py`, `tests/*.mjs` | Tests. |

## Why it's built this way
- iOS only holds a sim location while a trusted "computer" is connected.
- Locus makes the phone act as its own computer via a loopback VPN (LocalDevVPN).
- Locus needs an **RPPairing** file (idevice format: `public_key`, `private_key`, `identifier`).
- pymobiledevice3 (pinned 11.12.4, already bundled) can make that over USB with no prompt. No upgrade needed.

## Test
```sh
npm ci && npm run runtime:ios
node --test tests/*.test.mjs          # JS
cd sidecar && .venv/bin/python -m unittest test_bridge.py   # Python
```

## Upstream
Upstream is on 0.1.9 now (adds forced publik sign-in + usage counts). This fork
stays on 0.1.6 to skip both. Rebase onto newest upstream before any PR.

## Never commit
Pairing files (`*rp_pairing_file.plist`) and app files (`*.ipa`) — gitignored.
The pairing file is developer access to a phone.
