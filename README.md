Rob Run Identity Trace Cleanup – A PowerShell script for Windows that removes residual device identity traces left by the game Rob Run (Kefir). Based on reverse engineering of the Il2Cpp game client, it deletes Unity PlayerPrefs, Epic Online Services device tokens, DevToDev analytics databases, Sentry installation IDs, game logs, crash dumps, and temporary files. The script does not spoof hardware IDs; it only clears old traces so the game generates fresh identifiers on next launch.

Key Features

Cleans Unity PlayerPrefs registry keys (HKCU:\Software\Kefir\Rob Run, HKCU:\Software\Unity\UnityGraphicsQuality).

Removes EOS SDK local storage (%LOCALAPPDATA%\EpicOnlineServices, etc.).

Deletes DevToDev SQLite databases and folders under %USERPROFILE%\AppData\LocalLow\Kefir\Rob Run.

Removes Sentry crash reporter installation files and AppData folder.

Clears game logs, temp files, and Unity Analytics cache.

Includes a placeholder for Steam Cloud local cache cleanup (AppID 4262460).

Usage

Close the game completely.

Run PowerShell as Administrator.

Execute the script and confirm with y.

Review the summary (cleaned / failed / skipped).

Important

The script does not bypass or spoof hardware bans; it only removes local identity traces.

No guarantees are provided – use at your own risk.

Intended for educational and privacy‑cleanup purposes only.
