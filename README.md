# Finora POS — updates

This repository only hosts **Finora POS** update files. It contains no source code.

- `latest.json` — the update manifest the app reads (Settings › Software Updates ›
  Update manifest URL):

  ```
  https://raw.githubusercontent.com/TalhaaSajjad/finora-pos-updates/main/latest.json
  ```

- **Releases** — each version's `FinoraPOS-Setup.exe`, verified by the SHA-256 in
  `latest.json` before the app offers to install it.

Installing an update keeps all existing data (it is stored separately in
`%LOCALAPPDATA%\FinoraTech`).

## Publishing a new version (for the developer)

1. Bump `APP_VERSION` in the app, build the exe and the installer.
2. Create a GitHub release `vX.Y.Z` with `FinoraPOS-Setup.exe` attached.
3. Update `latest.json` (`version`, `download_url`, `sha256`, `notes`) and push.

Every client app checks `latest.json` when it opens and shows an
"Update available" banner when the version is newer.
