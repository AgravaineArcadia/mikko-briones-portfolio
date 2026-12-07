[← Back to Washpresso](../README.md)

# System Architecture

## Components

| Component | Responsibility |
|---|---|
| HTML pages (`index`, service category, service classification, cash sales, admin) | Layout and forms; one page per module, with list and entry views |
| JavaScript (`common.js` + one script per module) | Calls the JSON API with `fetch`, renders tables, client-side search/sort/pagination, live cash-sales calculation, print views |
| PHP API (`api/*.php`) | One endpoint per resource (service classifications, service categories, cash sales, admin export/import, health). Validates input, enforces business rules, performs all database access through PDO |
| `bootstrap.php` | Shared request handling and database connection; selects SQLite or MySQL at runtime |
| `schema.php` | SQLite creation and versioned migrations |
| `data-format.php` | `.wpdata` export/import, checksums, validation |
| Launcher (PowerShell) | Standalone mode only: picks a free local port, generates Apache/PHP configuration, starts/stops the server, opens the browser, runs backups and restores |

## Request flow

```mermaid
sequenceDiagram
    participant U as Owner (browser)
    participant JS as Page script
    participant API as PHP API
    participant DB as SQLite / MySQL
    U->>JS: Save cash-sales sheet
    JS->>API: POST /api/cash-sales.php (JSON)
    API->>API: validate date, personnel, amounts ≥ 0,<br/>recalculate the three totals
    API->>DB: INSERT/UPDATE (prepared statement)
    DB-->>API: ok / unique-date violation
    API-->>JS: JSON result or field errors
    JS-->>U: updated table and totals
```

The browser never computes stored totals on its own authority: the API recalculates them, and import re-verifies them.

## Deployment modes

| | Development (original) | Standalone (current) |
|---|---|---|
| Web server | XAMPP Apache | Bundled minimal Apache 2.4 bound to `127.0.0.1` |
| PHP | XAMPP PHP 8.2 | Bundled PHP 8.2 (only the extensions it needs: PDO SQLite, mbstring) |
| Database | MySQL/MariaDB | SQLite file in the user's local app-data folder |
| Configuration | Local untracked PHP config file (credentials never committed) | Generated at each start by the launcher |
| Import | Not available | Available (Admin page, Restore shortcut) |

## Export / import pipeline

```mermaid
flowchart TD
    E1[Export request] --> E2{Source passes<br/>schema + rule checks?}
    E2 -- no --> E3[Refuse, name the problem]
    E2 -- yes --> E4[Write tables + manifest<br/>with SHA-256 per table] --> E5[".wpdata file"]
    I1[".wpdata or legacy .sqlite"] --> I2[Header, integrity_check,<br/>tables, manifest, version]
    I2 --> I3[Recompute checksums<br/>+ application rules]
    I3 -- fail --> I4[Refuse, nothing changed]
    I3 -- pass --> I5{Destination<br/>has records?}
    I5 -- yes --> I6[Owner confirms REPLACE<br/>+ verified safety copy]
    I5 -- no --> I7
    I6 --> I7[Upgrade temp copy,<br/>replace all tables in one transaction,<br/>re-verify, commit or roll back]
```
