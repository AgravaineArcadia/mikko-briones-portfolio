[← Back to Washpresso](../README.md)

# Deployment and Distribution

## Release history (from the project's version control)

| Version | Content |
|---|---|
| – | Initial UI; UI connected to the MySQL database |
| 1.0.0 | Standalone Windows deployment: SQLite, installer, launcher, owner manual |
| 1.1.0 | Admin export/import of business data with safe replace; hardened failure handling and interruption tests |
| 1.2.0 | Cash Sales module, maximum kg and note on service categories, MySQL upgrade script, macOS plan (not built) |

## Standalone package

| Part | Detail |
|---|---|
| Installer | Inno Setup 6, per-user install (no administrator rights), stable `AppId` so new versions upgrade in place |
| Runtime | Minimal Apache 2.4 + PHP 8.2 taken from XAMPP, with license notices included |
| Port | First free port in a fixed 10-port range on `127.0.0.1` |
| Launcher | PowerShell script started through a VBScript stub (no console window); start, stop, duplicate-start prevention, backup, restore |
| Records | SQLite file in the user's local app-data folder |
| Backups | Manual and safety copies plus daily automatic backups (newest 14 kept) in the user's Documents folder |
| Uninstall | Removes program files and shortcuts; records and backups are kept |

## Build safeguards

- The build stages the application and refuses to continue if local configuration files, SQL dumps, `.sqlite` databases, `.env` files or logs are present in the staged files.
- Build outputs are excluded from version control.

## Upgrade process

1. Increase the version number (installer and application constant).
2. Any schema change is added as a new migration step; released steps are never edited.
3. Run the test suite, including an upgrade test from the previous released installer.

## Verified vs. not verified

| Verified (on the developer's Windows 11 machine) | Not verified |
|---|---|
| Install, upgrade 1.1 → 1.2, start/stop, backup/restore, reinstall, uninstall-keeps-data (`installer-test.ps1`, per project test documentation) | Clean Windows 10/11 machine without XAMPP or the VC++ runtime |
| Hard kill of the web server during writes and during import: acknowledged records kept, imports all-or-nothing (Oct 2026, per project notes) | OS-level power loss (unflushed disk cache) |
| Export of up to 60,000 records within the 128 MB PHP memory limit | The owner's own antivirus software |
| | Any macOS execution |

The installer is not code-signed, so Windows SmartScreen shows a warning on first launch; the owner manual documents this.
