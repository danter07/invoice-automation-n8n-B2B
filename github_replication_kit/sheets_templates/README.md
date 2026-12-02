# Database & Google Sheets Templates (`PostgreSQL` + `Google Sheets` CSV Seed Schemas)

This directory contains the import-ready CSV schemas and synthetic demo seed data required by [`workflow/demo_ap_automation_sanitized.json`](../workflow/demo_ap_automation_sanitized.json) (`DEMO-01` – `DEMO-10`).

---

## 1. Storage Architecture (PostgreSQL `billing_reconciliation` + Google Sheets Operational Registries)

The workflow uses a hybrid storage architecture combining PostgreSQL and Google Sheets:
1. **Relational Billing Database (`Postgres: Read Billing DB`, `n8n-nodes-base.postgres`):**
   - **Table:** `billing_reconciliation` (**`93,536` transactional rows** across **`154` B2B providers** in production on PostgreSQL 18.6; seeded for the 10-scenario sandbox via [`billing_reconciliation_demo_seed.csv`](billing_reconciliation_demo_seed.csv)).
   - **B-tree Indexes & Query:** Indexed on `(jur_name, billing_period)` (`idx_billing_jur_period`), `unaccent(LOWER(TRIM(jur_name))) = unaccent(LOWER(TRIM($1)))` for diacritics-insensitive lookup (`~72–117 ms`), with explicit `::float8` numeric casting on `fixed_fee`, `usage_units`, `unit_rate`, `variable_amount`, `deductions_amount`, and `net_db_amount`.
2. **Google Sheets Operational Registries (`infobase`, `Invoices`, `5_Execution_Logs`):**
   - Lightweight operational registries remain in Google Sheets for instant human collaboration and zero-code visibility.

---

## 2. Workbook & Table Specifications

### A. Supplier Master Registry — `infobase_demo_template.csv`
- **Placeholder ID in workflow:** `<YOUR_INFOBASE_SHEET_ID>`
- **Required Tab Name:** `info`
- **Referenced by nodes:** `Get Provider Info (Base Check)`, `Sheets: Get Provider Info (Duplicate)`, `Sheets: Get Provider Info (Period Conflict)`

| Col | Exact Header | Type | Description |
|---|---|---|---|
| **A** | `#` | Integer | Sequential row index (`1`–`8`) |
| **B** | `Provider Number` | String | Internal supplier code (`DEMO-PROV-01`..`08`) |
| **C** | `Legal Entity Name` | String | Exact legal name matched against AI-extracted `jur_name` |
| **D** | `Label Id` | String | Gmail label ID applied after STP processing |
| **E** | `FolderID` | String | Root Google Drive folder ID for the supplier (where `YYYY-MM` is created) |
| **F** | `Redmine` | Integer | Numeric Redmine parent issue ID under which subtasks are created |
| **G** | `Responisble manager` | String | Rocket.Chat handle (e.g., `@demo_manager_1`) |
| **H** | `ico` | String | Statutory Tax / VAT ID (`IČO` / `DIČ`) for conditional BEC verification (`§ 11 ZoÚ`, Segregation of Duties) |
| **I** | `expected_iban` | String | Master bank account IBAN for conditional BEC fraud verification (`BEC_IBAN_MISMATCH`) |
| **J** | `bic` | String | Bank SWIFT/BIC code |

**Seed coverage:** Pre-populated with the 8 registered demo suppliers covering `DEMO-01`–`DEMO-05` and `DEMO-07`–`DEMO-10`. **`Shadow Affiliate Network LLC` (`DEMO-06`) is intentionally omitted** so the `UNKNOWN_PROVIDER` security gate triggers.

---

### B. Transactional Billing Database — `billing_reconciliation_demo_seed.csv` (PostgreSQL `billing_reconciliation`)
- **Node in workflow:** `Postgres: Read Billing DB` (`<YOUR_POSTGRES_CREDENTIAL_ID>`)
- **Table Name:** `billing_reconciliation`
- **Referenced by nodes:** `Postgres: Read Billing DB`, `Code: Sum & Reconcile Categories`, `Code: Map Detailed Rows`

```sql
CREATE EXTENSION IF NOT EXISTS unaccent;

CREATE TABLE IF NOT EXISTS billing_reconciliation (
  row_number SERIAL PRIMARY KEY,
  record_id TEXT,
  contract_id TEXT,
  jur_name TEXT,
  billing_period TEXT,
  service_category TEXT,
  pricing_model TEXT,
  currency TEXT,
  fixed_fee NUMERIC(14,2),
  unit_type TEXT,
  usage_units NUMERIC(14,2),
  unit_rate NUMERIC(14,4),
  variable_amount NUMERIC(14,2),
  deduction_reason TEXT,
  deductions_amount NUMERIC(14,2),
  net_db_amount NUMERIC(14,2),
  tracking_audit_ref TEXT,
  status_snapshot TEXT DEFAULT 'LOCKED_FINAL'
);

CREATE INDEX IF NOT EXISTS idx_billing_jur_period ON billing_reconciliation (jur_name, billing_period);
```

**Seed totals (`2026-09`) across `DEMO-01` – `DEMO-10`:**
- `Nordic Cloud & Proxy GmbH` (`DEMO-01`): **`14,520.00 EUR`** (vs. PDF `14,650.00 EUR`, `Δ = 0.89% ≤ 2.0%` -> **STP**)
- `Aura Cloud Compute Inc.` (`DEMO-02`): **`32,825.32 USD`** (vs. PDF `32,195.50 USD`, `Δ = 1.96% ≤ 2.0%` -> **STP**)
- `Vortex Media Solutions s.r.o.` (`DEMO-03` & `DEMO-10`): **`8,954,850.38 CZK`** (vs. `DEMO-03` PDF `8,954,850.38 CZK`, `Δ = 0.00%` -> **STP**; vs. `DEMO-10` PDF `9,118,992.24 CZK`, `Δ% = 1.80% ≤ 2.0%` but `Δ_CZK = 164,141.86 CZK > 50,000 CZK` -> **HITL `HYBRID_CZK_CAP_EXCEEDED`**)
- `Hyperion Digital Services B.V.` (`DEMO-04`): **`48,821.14 EUR`** (vs. PDF `52,500.00 EUR`, `Δ = 7.01% > 2.0%` -> **HITL `PCT_TOLERANCE_EXCEEDED`**)
- `PulseMedia Distribution s.r.o.` (`DEMO-05`): **`22,105.30 EUR`** (2 invoices in `2026-09` -> **HITL `DUP_PERIOD`**)
- `Alpine Hosting & Proxy GmbH` (`DEMO-07` & `DEMO-09`): **`13,247.20 EUR`** (vs. `DEMO-07` PNG `13,456.20 EUR`, `Δ = 1.55%` -> **STP `VISION_OCR`**; vs. `DEMO-09` PDF with spoofed IBAN `DE89370400440532099999` -> **HITL `BEC_IBAN_MISMATCH`**)
- `EchoMetrics Attribution Ltd.` + `Kinetix Ad Exchange OÜ` (`DEMO-08`): **`11,957.55 EUR`** & **`26,606.00 EUR`** (2 PDFs in 1 email -> **2× STP via `Loop Over Items`**)

---

### C. Operational Invoice Registry — `invoices_registry_template.csv`
- **Placeholder ID in workflow:** `<YOUR_INVOICES_SHEET_ID>`
- **Required Tab Name:** `Sheet1`
- **Referenced by nodes:** `Sheets: Read Invoices Registry`, `Code: Map Invoices Row (14 Cols)`, `Sheets: Append Row to Invoices`, `Clear Invoices_DEMO`
- **Note on header language:** The 14 column headers (`A..N`, written **only** on the `STP` branch) use Czech statutory accounting labels because `Code: Map Invoices Row (14 Cols)` and `Code: Smart Duplicate Evaluator` map directly to these exact column names:
  `Datum přijetí`, `Datum vystavení`, `Datum splatnosti`, `Period`, `Číslo faktury`, `Dodavatel`, `Měna`, `Částka Netto (Měna)`, `Kurz ČNB`, `Částka Netto (CZK)`, `Stav / Režim`, `Složka měsíce (Drive)`, `Redmine Link`, `Doba běhu n8n (s)`.

---

### D. Execution Telemetry Log — `execution_logs_telemetry_template.csv`
- **Placeholder ID in workflow:** `<YOUR_TELEMETRY_SHEET_ID>`
- **Required Tab Name:** `5_Execution_Logs`
- **Referenced by nodes:** `Code: Collect Telemetry`, `Sheets: Log Execution Telemetry`, `Clear Telemetry_DEMO`

24 header columns (`A..X`, written on **all exit branches**):
`Timestamp`, `Execution_ID`, `Invoice_No`, `Supplier`, `Period`, `Currency`, `Invoice_Net_Amt`, `DB_Expected_Amt`, `Delta_Pct`, `Path_Type`, `Status`, `F1_n8n_sec`, `F2_n8n_sec`, `F3_n8n_sec`, `F4_n8n_sec`, `F5_n8n_sec`, `F6_n8n_sec`, `T_n8n_exec_sec`, `Prompt_Tokens`, `Completion_Tokens`, `Total_Tokens`, `Token_Cost_USD`, `PDF_Reconciliation_Report`, `Redmine_Link`.
