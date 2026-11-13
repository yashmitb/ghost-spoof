# Ghost — phone-only location spoof (iPhone)

Fork of Ghost. Adds one thing: pair the iPhone once over USB, then spoof its
location with **no computer attached**.

Ghost can't hold a fake location by itself — iOS drops it the second the cable
leaves. So the spoof lives in an app on the phone (**Locus**). Ghost's job is to
make the pairing file Locus needs.

Base app, how normal USB/Wi-Fi spoofing works, map UI, saved places, routes:
all upstream Ghost. See the original — **blueturboguy07/ghost-location**
(github.com/blueturboguy07/ghost-location). Credit to them. This doc only covers
the phone-only add-on.

## How it works

1. Ghost pairs with the iPhone over USB. No prompt on the phone.
2. Ghost exports a **pairing file** (`rp_pairing_file.plist`) — the key Locus uses.
3. Locus + **LocalDevVPN** on the phone use that file to change location on their own.
4. Unplug. Location holds while Locus + LocalDevVPN stay running.

Works on iOS 17.4+. Built on iOS 26.

---

## Setup (do this on each computer + phone)

### What you need
- Mac (Windows untested — Sideloadly runs on Windows, rest untested)
- iPhone, iOS 17.4+, + its passcode
- USB cable (data cable, not charge-only)
- An Apple ID (throwaway is fine — free account works, re-sign every 7 days)

### 1. Get Ghost on the Mac
```sh
git clone <this-repo> ghost
cd ghost
nvm use 24            # needs Node 24. no nvm: brew install nvm
npm ci
npm run runtime:ios   # builds iPhone helper. runtime:prepare also pulls Android — slow, skip it
```

### 2. Get Sideloadly (installs apps on the phone)
- **Sideloadly**: https://sideloadly.io — download, open the `.dmg`, drag into Applications.
- First open: right-click the app → **Open** (unsigned, Gatekeeper blocks double-click).
- It needs **iTunes + iCloud** installed to see the phone and sign apps:
  - Not from App Store Mac: grab the standalone installers Sideloadly links on its
    site (apple.com iTunes `.exe`/`.dmg` + iCloud), not the Mac App Store versions.
- Plug phone in, open Sideloadly — phone should show in the device dropdown.

### 3. Get the two phone apps (`.ipa` files)
- **Locus** (runs the location sim on-device):
  https://github.com/ChrisMack32/Locus → **Releases** → download `Locus-1.0.2.ipa`.
- **LocalDevVPN** — install from the **App Store** (search "LocalDevVPN"). No sideload
  needed for this one unless the App Store copy fails (see Fallback section).

### 4. Phone: Developer Mode
- Plug in, unlock, tap **Trust This Computer** → enter passcode.
- Settings → Privacy & Security → **Developer Mode** → on → restart → confirm.

### 5. Sideload Locus
- Open Sideloadly. Pick the phone in the dropdown.
- Drag `Locus-1.0.2.ipa` into the window (or click the field, select it).
- Enter your **Apple ID** email + password in Sideloadly's fields.
  - Apple ID has 2FA → use an **app-specific password** (appleid.apple.com → Sign-In
    & Security → App-Specific Passwords), not your normal one.
- Click **Start**. Wait — it signs + installs. Watch the log at the bottom.
- On phone: Settings → General → **VPN & Device Management** → tap your Apple ID
  under Developer App → **Trust**.
- Locus icon should now be on the home screen. Open once so iOS registers it.

**Use the SAME Apple ID for Locus and (if you sideload it) LocalDevVPN** — Locus
issue #12: mismatched signing teams break the tunnel.

### 6. Make the pairing file
```sh
npm run dev
```
- Pick the phone. Click **Prepare** if shown.
- **Use iPhone without this computer** → **Create pairing file** → save it.

### 7. LocalDevVPN
- Install **LocalDevVPN** from the App Store.
- Set **Device IP = `10.7.0.1`** → **Connect** → allow the VPN prompt.
- Check: status bar shows **VPN** badge.

### 8. Load file into Locus
- Get the file on the phone (AirDrop, or Finder → phone → Files → drag onto Locus).
- Locus → Settings → import pairing file → tunnel IP `10.7.0.1`.

### 9. Spoof
- On Wi-Fi, VPN connected. Drop a pin → **Teleport**. Check Apple Maps.
- Unplug. Works on cellular.

---

## Keep it alive
- **Every 7 days:** re-run Sideloadly (free Apple ID apps expire). Auto-refresh if phone + Mac share Wi-Fi.
- **After every phone restart:** plug in → Ghost → **Prepare**.
- **Locus + LocalDevVPN must stay running.** iOS kills either → real location back.

## Common errors
- **"Could not open the developer tunnel"** → VPN not connected. Open LocalDevVPN, Connect. Turn off any other VPN. Device IP = `10.7.0.1`. First teleport on Wi-Fi.
- Still failing with VPN green → wrong pairing file. Each phone needs its own. Re-make in Ghost.
- Airplane-mode trick: VPN on → airplane mode on → Wi-Fi back on → teleport → airplane off.
- **"Could not open location simulation service"** → plug in, Ghost → **Prepare** again.

## Stop / revoke
- Stop spoof: stop in Locus, or disconnect LocalDevVPN.
- Kill Mac's access to the phone: Settings → General → Transfer or Reset → Reset → **Reset Location & Privacy**, + turn Developer Mode off.

## Fallback: sideload LocalDevVPN too
If the App Store LocalDevVPN won't open the tunnel for Locus (tunnel error even
when it shows connected), sideload LocalDevVPN **signed with the same Apple ID as
Locus** (Locus issue #12).
- IPA: github.com/jkcoxson/LocalDevVPN → Actions → latest "Build IPA with Fake
  Signing" run → download `LocalDevVPN-fakesigned.ipa`.
- Sideload it in Sideloadly, same Apple ID you used for Locus.
- Note: creating VPN apps may need a paid Apple Developer account. Free account
  often can't. Try the App Store copy first.

## For the phone's owner (read before you agree)
- This lets the other person's computer change your phone's **GPS location**.
- To do it, their Mac gets a **pairing file** = developer-level access to your phone
  over the local network while the tools run.
- It needs **Developer Mode** on and an app (**Locus**) installed with a Apple ID.
- It does **not** remove your passcode, touch Find My, or read your messages/photos.
- You can undo it anytime: Settings → General → Transfer or Reset iPhone → Reset →
  **Reset Location & Privacy**, and turn **Developer Mode** off. Delete Locus +
  LocalDevVPN.
- Only agree if you trust the person and want this.

## Warning
The pairing file = developer access to that phone. One per phone. Don't commit it, don't share it. Only do this on a phone you own or whose owner agreed.
