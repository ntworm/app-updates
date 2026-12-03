# app-updates

Update manifests and release files of Gabriel Worm's apps (AAFton, RC Setlist, PhaseSlip).

Each app reads `<app>.json` through its reports service: `{ payload, sig }`, the payload signed with the release key (Ed25519) whose public half the app carries. The app checks the signature and the SHA-256 of the file before it installs anything. The files of each version are in the release `<app>-v<version>`.

The apps need an active license or trial to run and to update.
