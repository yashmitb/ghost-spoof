# Ghost — phone-only location spoof (iPhone)

Fork of Ghost. Adds one thing: pair the iPhone once over USB, then spoof its
location with **no computer attached**.

Ghost can't hold a fake location by itself — iOS drops it the second the cable
leaves. So the spoof lives in an app on the phone (**Locus**). Ghost's job is to
make the pairing file Locus needs.

## How it works

1. Ghost pairs with the iPhone over USB. No prompt on the phone.
2. Ghost exports a **pairing file** (`rp_pairing_file.plist`) — the key Locus uses.
3. Locus + **LocalDevVPN** on the phone use that file to change location on their own.
4. Unplug. Location holds while Locus + LocalDevVPN stay running.

Works on iOS 17.4+. Built on iOS 26.

---

## Setup (do this on each computer + phone)

### What you need
- Mac (Windows untested)
- iPhone, iOS 17.4+, + its passcode
- USB cable
- An Apple ID (throwaway is fine)

### 1. Get the tools on the Mac
```sh
git clone <this-repo> ghost
cd ghost
nvm use 24            # needs Node 24
npm ci
npm run runtime:ios   # builds the iPhone helper
```
- Download **Sideloadly** from sideloadly.io → drag into Applications.
- Download **Locus** ipa: github.com/ChrisMack32/Locus → releases → `Locus-1.0.2.ipa`.

### 2. Phone: Developer Mode
- Plug in, unlock, tap **Trust**.
- Settings → Privacy & Security → **Developer Mode** → on → restart → confirm.

### 3. Sideload Locus
- Open Sideloadly. Pick the phone. Drag in `Locus-1.0.2.ipa`.
- Enter Apple ID → **Start**.
- On phone: Settings → General → VPN & Device Management → tap the Apple ID → **Trust**.

### 4. Make the pairing file
```sh
npm run dev
```
- Pick the phone. Click **Prepare** if shown.
- **Use iPhone without this computer** → **Create pairing file** → save it.

### 5. LocalDevVPN
- Install **LocalDevVPN** from the App Store.
- Set **Device IP = `10.7.0.1`** → **Connect** → allow the VPN prompt.
- Check: status bar shows **VPN** badge.

### 6. Load file into Locus
- Get the file on the phone (AirDrop, or Finder → phone → Files → drag onto Locus).
- Locus → Settings → import pairing file → tunnel IP `10.7.0.1`.

### 7. Spoof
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
