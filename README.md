# NoneyxCode Releases

This public repository hosts official NoneyxCode desktop release assets and the `electron-updater` metadata used by stable Windows installations.

Each stable Windows x64 release must include:

- `noneyxcode-desktop-win-x64.exe` — Windows installer
- `noneyxcode-desktop-win-x64.exe.blockmap` — differential update data
- `latest.yml` — release version, download URL and SHA-512 integrity metadata

The application checks this repository's latest stable GitHub Release. No GitHub token is embedded in the application. Source code is maintained separately in the private `razhil1/noneyxcode` repository.
