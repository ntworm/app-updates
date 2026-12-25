# App Updates

Release channel of the desktop apps by Gabriel Worm. This repository holds only the
signed update manifests and the installers they point to. There is no source code here.

## Apps

| App | Manifest | Installer |
|---|---|---|
| RC Setlist | [`rc-setlist.json`](rc-setlist.json) | [Releases](../../releases) |
| PhaseSlip Standalone | [`phaseslip.standalone.json`](phaseslip.standalone.json) | [Releases](../../releases) |
| PhaseSlip for Ableton Live | [`phaseslip.live.json`](phaseslip.live.json) | [Releases](../../releases) |
| PhaseSlip for LUNA | [`phaseslip.luna.json`](phaseslip.luna.json) | [Releases](../../releases) |
| RC Surface for LUNA | [`rc-surface-luna.json`](rc-surface-luna.json) | [Releases](../../releases) |

## What you need to do

Nothing. When a new version is out, the app tells you and asks if you want to install it.
You can also get the installer from the [Releases](../../releases) page, or from the
place where you bought the app.

## How an update is checked

1. The app asks the update service for its manifest, `<app>.json`.
2. The manifest is `{ "payload": "...", "sig": "..." }`. The payload names the version,
   the notes and, for each system, the installer address, its size and its SHA-256.
3. The `sig` is an Ed25519 signature of the payload, made with a release key that stays
   with the author. The matching public key is built into the app.
4. The app refuses the update when the signature is wrong, when the file does not match
   its SHA-256, or when the address is not an allowed host.

So a public repository is safe here: nobody can publish an update the apps would accept
without the private key. To turn an update off, the author removes or reverts the
manifest, and the apps stop offering it within minutes.

## Privacy

Checking for an update sends the app name and its version to the update service and
nothing else. The apps need an active license or trial to run and to update.

## Layout

- `<app>.json`: the signed manifest of the current version.
- Releases `<app>-v<version>`: the installers of that version.
