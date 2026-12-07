[← Back to portfolio](../../README.md)

# Washpresso – Laundry Management System

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-standalone-003B57?logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Release](https://img.shields.io/badge/release-v1.2.0-green)
![Individual](https://img.shields.io/badge/individual-project-blue)
![Business](https://img.shields.io/badge/built%20for-a%20real%20business-informational)

An independently developed business application, built for a real laundry business. It is a browser-based management application built with HTML/CSS/JavaScript on the front end and a PHP API on the back end. It began as a PHP + MySQL (XAMPP) application and was then packaged as a **standalone Windows desktop application** that runs on a bundled local web server with an embedded **SQLite** database, distributed through a per-user installer.

> This repository contains documentation and screenshots only. The application source code is kept private.

---

## Overview

Washpresso lets a laundry shop owner maintain the shop's service catalogue (services, their component classifications and fees) and record daily cash sales. The interesting engineering work is less in the CRUD screens and more in what was needed to hand the application to a non-technical owner:

- moving from a developer-only MySQL/XAMPP setup to a self-contained SQLite deployment,
- a versioned schema with automatic, backed-up upgrades,
- a verified export/import ("business data") file format for backups and moving to a new computer,
- an installer, launcher and owner manual,
- automated tests for data integrity, failures and interruptions.

## Problem Statement

The original application only ran on a development machine with XAMPP (Apache + PHP + MySQL) installed and configured. A shop owner cannot be expected to install and operate a database server. The application needed to:

1. install and start like an ordinary Windows program,
2. keep its records safe across upgrades, crashes and computer changes,
3. keep the original MySQL development setup working during the transition.

## Key Features (implemented)

| Area | Feature |
|---|---|
| Service Classification | Create, view, edit and delete classifications (e.g. *Wash*, *Dry*, *Fold*) with a fee and an "extra" flag |
| Service Category | Manage service packages built from classifications, with description, maximum kilograms and a note; search, filter, sort, pagination, print and download |
| Cash Sales (v1.2.0) | Daily cash-sales sheet: cash sales, charge sales, previously charged cash collected and paid salary; the three totals are calculated by the application; month/year filters, search, totals row, print |
| Admin | Export all business data to a single verified `.wpdata` file; import with validation, preview and a typed `REPLACE` confirmation |
| Standalone deployment | Windows installer (no administrator rights required), launcher, Start-menu Back Up / Restore shortcuts, daily automatic backups (14 kept) |
| Documentation | Owner manual (HTML source, generated PDF) with screenshots |

## System Architecture

```mermaid
flowchart LR
    subgraph Browser["Browser (user interface)"]
        UI["HTML pages + JavaScript<br/>(fetch → JSON API)"]
    end
    subgraph Server["Local web server"]
        API["PHP API (api/*.php)<br/>validation, business rules,<br/>export / import"]
        BOOT["bootstrap.php<br/>selects database driver"]
    end
    UI -- HTTP/JSON --> API
    API --> BOOT
    BOOT -- "WASHPRESSO_SQLITE_PATH set<br/>(standalone app)" --> SQLITE[("SQLite file<br/>per-user data folder")]
    BOOT -- "not set<br/>(XAMPP development)" --> MYSQL[("MySQL / MariaDB")]
```

The same PHP API serves both deployments. The database driver is chosen at runtime: the standalone launcher sets an environment variable pointing at the SQLite file; without it the API connects to MySQL through a local (untracked) configuration file. See [docs/system-architecture.md](docs/system-architecture.md).

## Technologies and Tools

| Layer | Technology |
|---|---|
| Front end | HTML5, CSS3, vanilla JavaScript (Fetch API) |
| Back end | PHP 8.2 (PDO) |
| Databases | MySQL / MariaDB 10.4 (original, development), SQLite 3 (standalone) |
| Standalone runtime | Apache HTTP Server 2.4 + PHP 8.2 module, bound to `127.0.0.1` |
| Packaging | Inno Setup 6, PowerShell launcher (started without a console window via a VBScript stub) |
| Testing | PHP test scripts, Node.js HTTP test, PowerShell installer test |
| Tools | XAMPP, phpMyAdmin, Git |

## Implementation Details

### 1. Database layer and migration (MySQL → SQLite)
- The original schema has three business tables: `tb_service_class`, `tb_service_cat` and (v1.2.0) `tb_cash_sales`. Details: [docs/database-structure.md](docs/database-structure.md).
- In SQLite mode the schema is created and upgraded by ordered, append-only migration steps tracked with `PRAGMA user_version`. Released steps are never edited; before an upgrade, the existing database file is copied to a `before-upgrade-v<N>-<date>` file.
- MySQL deployments receive the equivalent change through a hand-written upgrade script (`upgrade-to-1.2.sql`) that keeps existing rows and is safe to run twice.

### 2. Business-data file format (`.wpdata`)
A portable backup/transfer format, designed so that the same records produce the same fingerprint whether exported from SQLite or MySQL:
- the container is itself a SQLite database containing the business tables and a manifest (format version, app version, schema version, export ID, timestamp, per-table row counts and SHA-256 checksums, overall fingerprint);
- values are normalised before hashing (integers, 2-decimal amounts, strings, `NULL`), so the checksums are independent of the source engine;
- no credentials, file paths or machine settings are stored.

### 3. Safe import
Import is validated before anything is changed: SQLite header → read-only open → `PRAGMA integrity_check` → required tables → manifest and version checks (files from a newer version are refused) → no unknown tables or columns → recomputed checksums must match → application rules (unique names, fee range, valid links, cash-sales formulas, etc.).
If the destination already holds records, the owner must confirm, and a verified safety copy is written first. The import runs inside a single transaction on an upgraded temporary copy and is re-verified before commit; any error rolls everything back. Older backups (v1.0 `.sqlite`, v1.1 format 1) are still accepted and upgraded.

### 4. Standalone Windows deployment
- Minimal Apache 2.4 + PHP 8.2 runtime bundled with the app, bound to `127.0.0.1` on the first free port in a fixed range.
- PHP's built-in development server was deliberately **not** used: during testing a single idle browser connection could freeze it on Windows.
- Per-user installation (no administrator rights); uninstalling removes the program but keeps the owner's records and backups.
- The build script refuses to package local configuration files, SQL dumps, databases, `.env` files or logs.

Details: [docs/deployment.md](docs/deployment.md).

## Development Highlights

- **Dual-database support during migration** – one code path serves both MySQL (development) and SQLite (production), avoiding a big-bang rewrite.
- **Data integrity as a design goal** – versioned schema, checksummed exports, transactional all-or-nothing imports, safety copies before destructive operations.
- **Failure testing** – tests kill processes mid-import and mid-export and inject I/O errors to confirm that no partial data is left behind.
- **Honest scope documentation** – unverified areas (macOS, clean machines, third-party antivirus) are written down as such rather than assumed to work.

## Testing and Validation

| Test | Scope | Result |
|---|---|---|
| `data-format-test.php` | Export/import round trip, checksums, damaged/incomplete/newer files, replace safeguards, rollback, duplicates, legacy backups | **66 checks passed, 0 failed** (re-run during portfolio preparation, Dec 2026) |
| `cash-sales-test.php` | Money parsing, the three cash-sales formulas (incl. 2,000 randomised cases), schema upgrades from 1.0/1.1, round trip | **90 checks passed, 0 failed** (re-run Dec 2026) |
| `interruption-test.php` | Real I/O error during export, real process kill during import/export, exception inside the import transaction, temp-folder cleanup | **18 checks passed, 0 failed** (re-run Dec 2026) |
| `http-test.mjs` | API create/view/modify/delete, formulas, filters, validation, export/import over HTTP | Present in the project; not re-run for this portfolio |
| `installer-test.ps1` | Install, upgrade from the previous version, launcher, backup/restore, reinstall, uninstall keeping data | Present in the project; not re-run for this portfolio |

Manual checks recorded by the developer (October 2026): cash-sales live calculation, layout at 1366 px and 375 px, printing to a single landscape page, and a one-off MySQL-mode check on a disposable MariaDB server.

## Current Status

| Item | Status |
|---|---|
| PHP/MySQL web application | Implemented (development setup) |
| SQLite standalone mode | Implemented and tested on the developer's Windows machine |
| Windows installer (v1.0.0 → v1.2.0) | Built; three installer versions produced |
| Export / import / automatic backups | Implemented and tested |
| Owner manual | Written (HTML + PDF) |
| Deployment at the business | **Not documented in the project files**; no deployment or commercial use is claimed |
| Transaction / order recording | **Proposal only** (design document, not implemented) |
| macOS version | **Not working** – plan and partial scaffold only; never run on a Mac |

## Limitations

- **Not tested on a clean Windows installation.** All installer tests ran on the development machine; a fresh VM test is still outstanding.
- **Unsigned installer** – Windows SmartScreen shows a warning on first run (the manual explains how to proceed).
- **No user accounts or login** – the app assumes a single trusted computer.
- **Catalogue and cash-sales only** – customer orders, payments and receipts are not implemented.
- **Export loads all records into memory** – 60,000 records worked within the bundled 128 MB PHP limit; 200,000 did not. This is far above the expected data size.
- **No automated MySQL test** – MySQL mode was verified manually against disposable copies only.

## Future Improvements

- Transaction/order recording (design drafted; requirements questions pending with the owner).
- Clean-machine installation test and code-signing the installer.
- macOS build (requires Mac hardware and an Apple Developer ID).
- Optional login for multi-user shops.

## Screenshots

All screenshots use sample data (e.g. "Attendant A").

| Home | Service categories |
|---|---|
| ![Home](screenshots/home.png) | ![Service categories](screenshots/category-list.png) |

| Cash sales | Cash-sales entry |
|---|---|
| ![Cash sales](screenshots/cash-sales-list.png) | ![Cash-sales entry](screenshots/cash-sales-entry.png) |

| Admin: export / import |
|---|
| ![Admin](screenshots/admin.png) |

## My Contributions

Washpresso is an **individual project developed for a real business**. I handled the entire project and its development on my own, including:

- the PHP/MySQL web application (user interface, PHP API and database),
- the migration to a standalone SQLite deployment, with versioned schema migrations,
- the `.wpdata` export/import format and safe-import process,
- the Windows installer, launcher and automatic backups,
- the Cash Sales module,
- the automated tests and the owner manual.

The project's repository history is consistent with this: all six commits (September–October 2026) come from a single author account.

## Credits

Designed and developed independently by Mikko Erron C. Briones. Third-party runtime components (Apache HTTP Server, PHP, SQLite, Inno Setup) are used under their respective licenses.
