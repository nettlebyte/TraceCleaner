# Rob Run Identity Trace Cleanup

PowerShell script for Windows that removes residual device identity traces left by the game **Rob Run** (Kefir). The script is based on reverse engineering of the Il2Cpp game client.

> **This script does NOT spoof hardware IDs and does NOT bypass bans.**  
> It only removes old local identity traces so the game can generate fresh identifiers on the next launch.

---

## Features

- Cleans Unity PlayerPrefs registry keys:
  - `HKCU:\Software\Kefir\Rob Run`
  - `HKCU:\Software\Unity\UnityGraphicsQuality`
- Removes Epic Online Services (EOS SDK) local device token storage.
- Deletes DevToDev analytics SQLite databases and related folders.
- Removes Sentry crash reporter installation ID files and AppData folder.
- Clears game logs, crash dumps, temporary files, and Unity Analytics cache.
- Includes a placeholder for local Steam Cloud cache cleanup (AppID `4262460`).

---

## Requirements

- Windows
- PowerShell
- Administrator privileges recommended
- The game must be **closed** before running the script

---

## Usage

1. Close **Rob Run** completely.
2. Run PowerShell **as Administrator**.
3. Execute the script.
4. Confirm with `y`.
5. Review the summary: `Cleaned`, `Failed`, `Skipped`.

---

## What It Cleans

| Category | Target |
|---|---|
| Unity PlayerPrefs | Registry keys under `HKCU:\Software\Kefir\Rob Run` and `HKCU:\Software\Unity` |
| EOS SDK | `%LOCALAPPDATA%\EpicOnlineServices` and alternate paths |
| DevToDev | `.db`, `.sqlite`, `.sqlite3` files under `%USERPROFILE%\AppData\LocalLow\Kefir\Rob Run` |
| Sentry | Installation ID files and `%LOCALAPPDATA%\Sentry` |
| Game cache | Logs, crash dumps, Unity temp data, Unity Analytics cache |
| Steam Cloud | Local cache placeholder (AppID `4262460`) |

---

## Important Notes

- The script does **not** spoof HWID.
- The script does **not** guarantee removal of all traces.
- Some files may fail to delete if the game is running or permissions are insufficient.
- Run the script at your own risk.

---

## Disclaimer

This project is provided for educational and local privacy-cleanup purposes only.  
The author is not responsible for any consequences of using this script.
