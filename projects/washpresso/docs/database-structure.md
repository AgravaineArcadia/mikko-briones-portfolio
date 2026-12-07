[← Back to Washpresso](../README.md)

# Database Structure

Washpresso stores three business tables. The same logical schema exists in MySQL/MariaDB (original development database) and in SQLite (standalone application). Only table structure is documented here; no business records are published.

## Business tables

### `tb_service_class` – service classifications
| Column | Type | Notes |
|---|---|---|
| `servclass_intid` | INT, PK, auto-increment | |
| `service_class` | VARCHAR(150) | Classification name, e.g. *Wash (35 mins)*; unique by application rule |
| `service_fee` | DECIMAL(12,2) | Default 0.00 |
| `is_extra` | TINYINT(1) | 1 = optional add-on |

### `tb_service_cat` – service categories (packages)
| Column | Type | Notes |
|---|---|---|
| `servcat_intid` | INT, PK, auto-increment | |
| `service_category` | VARCHAR(150) | Package name |
| `service_descr` | VARCHAR(150) | Description |
| `service_class` | VARCHAR(75) | Names of the included classifications (stored as text; existence is enforced by the application, not by a foreign key) |
| `max_kg` | DECIMAL(12,2), nullable | Added in v1.2.0 |
| `service_note` | VARCHAR(255) | Added in v1.2.0 |

### `tb_cash_sales` – daily cash sales (v1.2.0)
| Column | Type | Notes |
|---|---|---|
| `cashsale_intid` | INT, PK, auto-increment | |
| `sales_date` | DATE, **unique** | One sheet per day |
| `personnel` | VARCHAR(150) | Required |
| `explanation` | VARCHAR(255) | |
| `cash_sales`, `charge_sales`, `prev_cash`, `paid_salary` | DECIMAL(12,2) | Entered amounts, ≥ 0 |
| `tot_cash_sales`, `total_sales`, `cash_onhand` | DECIMAL(12,2) | **Calculated by the application** from the four entered amounts and re-verified on import |
| `created_at`, `updated_at` | VARCHAR(20) | UTC, ISO 8601 |

Monetary values are handled as integer cents inside the PHP code to avoid floating-point rounding errors.

## Application-internal tables (SQLite only)

| Table | Purpose |
|---|---|
| `wp_meta` | Local history such as the last import; never exported |
| `wp_export_manifest` | Exists only inside `.wpdata` export files: format version, app/schema version, export ID, per-table row counts and SHA-256 checksums, fingerprint |

## Schema versioning

```mermaid
flowchart LR
    V0["new file<br/>user_version = 0"] -->|step 1| V1["v1: service tables<br/>(Washpresso 1.0)"]
    V1 -->|step 2| V2["v2: wp_meta<br/>(1.1, export/import)"]
    V2 -->|step 3| V3["v3: max_kg, service_note,<br/>tb_cash_sales (1.2)"]
```

- SQLite: `PRAGMA user_version` records the structure version. On start, any missing steps are applied in order; a file from a *newer* version is refused. The previous file is copied aside before upgrading.
- MySQL: equivalent changes are delivered as an idempotent upgrade script (`upgrade-to-1.2.sql`); the API reports when a MySQL database still needs upgrading.

## MySQL → SQLite differences handled

| Concern | Handling |
|---|---|
| `AUTO_INCREMENT` vs `AUTOINCREMENT`/`sqlite_sequence` | Sequences reset to the highest ID after import |
| Decimal storage (SQLite has no fixed-point type) | Values normalised to 2-decimal strings for checksums; parsed as text so malformed amounts are reported, not silently rounded |
| Consistent export snapshot | MySQL export uses `START TRANSACTION WITH CONSISTENT SNAPSHOT` |
| 4-byte UTF-8 text | Verified to survive MySQL → `.wpdata` → SQLite (manual check on a disposable MariaDB copy) |
