# ClickAway Helpers

Native helpers for the ClickAway Chrome extension.

- `native/` — macOS helper (Swift source, installer and uninstaller).
- `native/windows/` — Windows helper (Go source, prebuilt x64/ARM64 binaries and PowerShell installers).
- `release/` — ready-to-upload ZIP files for GitHub Releases.

The Chrome extension itself is distributed separately (Chrome Web Store).

## macOS

```bash
bash native/install.sh
```

## Windows

```powershell
powershell -ExecutionPolicy Bypass -File native\windows\install.ps1
```
