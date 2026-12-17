# ViceSave — GTA 6 Save Editor

**ViceSave — GTA 6 Save Editor** by **CoronaSend**.
Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage). Modified, unofficial build; not made, checked, sponsored or endorsed by NotHGM. Free software under the GNU GPL v3 — see `LICENSE` and `NOTICE`.

## Download

- **ViceSave 2.1.0 (current, Windows x64):**
  https://github.com/CoronaMods/ViceSave/releases/latest
  Stability, speed, accessibility, opt-in sound, in-app updates, missions & progress export, compare saves, copy edits
  to other saves and History tools. Runs beside ViceSave 1.x/2.0 on port 7284 with the same data folder
  (`%LOCALAPPDATA%\ViceSave2`) and reuses an existing PS5 pairing.
- **ViceSave 2.0.0 (previous stable):**
  https://github.com/CoronaMods/ViceSave/releases/tag/v2.0.0
- **ViceSave 1.63.1 (required update to ViceSave 2.x):**
  https://github.com/CoronaMods/ViceSave/releases/tag/v1.63.1-update-gate
  Unzip it next to the bundled `ViceSave2-2.0.0-windows-x64.zip`; opening `ViceSave.exe` shows the required
  **Update to ViceSave 2.0** screen and starts ViceSave 2.0 (which can then update itself to 2.1.0 from Settings).

ViceSave 2.1 diagnostics stay local in `%LOCALAPPDATA%\ViceSave2\vicesave.log`. In-app updates check this repository's
releases, verify `SHA256SUMS.txt` and stage downloads under `%LOCALAPPDATA%\ViceSave2\updates`; no upstream update feed
is used. Live PS5 round-trip validation for 2.1 is still pending — see the release notes and `LIVE-TEST-CHECKLIST.md`
in the source archive.

## Community and support

- **ViceSave Discord:** https://discord.gg/amkhBfTnr6 — news, help and feedback from CoronaSend.
- Optional support: https://paypal.me/CoronaSend (tips unlock nothing; no upstream support links are used).

## Corresponding source (GPL-3.0)

This repository holds only the download links and required legal notices. The complete corresponding source code for
each build is provided with that build's release as a source zip asset (`ViceSave-2.1.0-source.zip`,
`ViceSave-2.0.0-source.zip`, `ViceSave-1.63.1-source.zip`), alongside the Windows binary zip and `SHA256SUMS.txt`.
The source is licensed under the GNU GPL v3 with the upstream additional terms in `NOTICE`; see `LICENSE`,
`CREDITS.md` and `MODIFICATIONS.md` for attribution and the list of changes.
