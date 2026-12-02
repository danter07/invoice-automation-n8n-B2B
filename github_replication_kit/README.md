[English](README.md) | [Čeština](README.cs.md) | [Русский](README.ru.md)

# Automated Accounts Payable (AP) Invoice Reconciliation in n8n (PostgreSQL + OpenAI)

> **Open-Source Production Architecture & Interactive Testing Sandbox**  
> **Author:** Daniil Tieriekhov  

---

## 1. Project Overview & Business Problem

### What is this project?
This repository is an open-source prototype and interactive testing sandbox demonstrating end-to-end automated invoice processing and financial reconciliation for Accounts Payable (AP) using the low-code platform **n8n**, **OpenAI (`gpt-4.1-mini`) structured extraction & Vision OCR**, **PostgreSQL 18.6 (`billing_reconciliation`)**, and integrated Google Workspace / Redmine / Rocket.Chat services.

The package includes:
- A hardened **98-element core n8n architecture (`84` operational nodes + `14` multilingual sticky notes)** wrapped with **25 interactive Demo Launcher & 4-Way Sandbox Cleanup elements (`123` elements total)** covering email intake, multi-attachment looping, multimodal Vision OCR, `<document>` anti-injection extraction, 2-stage NFD deduplication, statutory ČNB FX lookup, B-tree indexed PostgreSQL reconciliation (`93,536` rows across `154` B2B providers in production), `%PDF-1.4` audit protocol generation, Google Drive/Sheets archival, Redmine ticketing, and Rocket.Chat alerts.
- **10 Sample Invoice Scenarios (`DEMO-01` – `DEMO-10`)** in [`sample_invoices/`](sample_invoices/README_EMAILS.md) testing standard Straight-Through Processing (EUR/USD/CZK), financial discrepancy (`> 2.0%`), period conflict deduplication, unknown supplier blocking, raster PNG Vision OCR (`VISION_OCR`), multi-PDF single-email looping, BEC spoofed IBAN fraud blocking (`BEC_IBAN_MISMATCH`), and the hybrid `50,000 CZK` absolute variance ceiling (`HYBRID_CZK_CAP_EXCEEDED`).
- **PostgreSQL & Google Sheets seed templates** in [`sheets_templates/`](sheets_templates/README.md) ready for database import and 1-click Google Sheets setup.
- An interactive **1-Click Demo Launcher and 4-Way Sandbox Cleanup** tool to trigger all 10 test scenarios and reset the test environment in seconds.

### The Business Challenge: Manual AP Reconciliation
In digital businesses and B2B services, incoming supplier invoices must be verified and reconciled line-by-line against internal usage data and contract records before accounting payment.

When performed manually, financial operators face a repetitive, multi-tool bottleneck:
1. **Intake & Classification:** Downloading invoices from disparate email threads and verifying PDF or image scan attachments.
2. **Data Entry:** Manually reading and re-typing invoice numbers, dates, amounts, tax IDs, and IBAN bank details.
3. **FX Conversion:** Searching official central bank websites (e.g., Czech National Bank — ČNB) for statutory daily exchange rates.
4. **Billing Cross-Check:** Querying internal database records to aggregate line items, fixed fees, variable volumes, and SLA/IVT penalties.
5. **Deduplication:** Checking accounting books to ensure the invoice number or billing period was not already billed.
6. **Documentation & Ticketing:** Creating PDF audit protocols, sorting files into cloud folders (Google Drive), and logging tasks in project trackers (Redmine) and chats (Rocket.Chat).

### The Solution: Straight-Through Processing (STP) with Human-in-the-Loop (HITL)
This pipeline performs automated invoice reconciliation (**Straight-Through Processing — STP**) when predefined tolerance and security criteria are met, delegating repetitive data entry and cross-checking tasks to the integration server.

To maintain financial security and accounting integrity, the workflow enforces deterministic guardrails:
- Invoices matching internal PostgreSQL billing records within the **hybrid tolerance ceiling (`Δ% ≤ 2.0%` AND `Δ_CZK ≤ 50,000 CZK`)** and passing arithmetic (`Net + VAT == Total`) and statutory BEC (`IBAN` / `IČO`) checks are automatically approved, registered, and archived.
- Any discrepancy exceeding tolerance (`Δ% > 2.0%` or `Δ_CZK > 50,000 CZK`), IBAN/Tax ID mismatch (`BEC_IBAN_MISMATCH`), duplicate billing, corrupted file (*poison-pill*), unavailable ČNB FX rate, or unknown supplier is halted before accounting writes and routed to **Human-in-the-Loop (HITL)** review with real-time operational alerts in Rocket.Chat.

---

## 2. Architecture & Visual Workflow Breakdown (`F1–F6`, `84` Core Operational Nodes + `14` Sticky Notes)

```mermaid
graph TD
  T1["F1: Gmail Trigger (1 min poll)<br/>From: &lt;YOUR_GMAIL_SENDER&gt;"] --> T0["Code: Start Timer (t_start_ms)"]
  T0 --> EMPTY{"IF: Empty Email Body?"}

  EMPTY -- "Standard email" --> CL1["F1: AI: Classify Inbound Email<br/>(gpt-4.1-mini, simplify: false)"]
  CL1 --> R1{"Router: INVOICE?"}
  R1 -- "OTHER" --> EXIT_OTHER["Gmail Label + Mark Read<br/>(Exit: OTHER / OTHER_EMAIL)"]
  R1 -- "INVOICE" --> GMSG["F1: HTTP: Get Email Metadata<br/>+ Code: Parse Gmail Message"]
  GMSG --> HPDF{"IF: Has PDF Attachment?"}
  HPDF -- "NO" --> EXIT_NOPDF["Label Missing PDF + Mark Read<br/>(Exit: NO_PDF)"]
  HPDF -- "YES" --> LOOP["Loop Over Items (batchSize: 1)<br/>Multi-Attachment Isolation"]

  LOOP --> DPDF["Download PDF + Extract PDF Text<br/>(onError: continueRegularOutput)"]
  DPDF --> SCAN{"IF: Scanned PDF?<br/>(is_image or text &lt; 40 chars)"}
  SCAN -- "YES (Scan/PNG)" --> OCR["OpenAI: Vision OCR<br/>(gpt-4.1-mini, mode=VISION_OCR)"]
  SCAN -- "NO (Digital PDF)" --> PREP["F2: Code: Normalize Extracted PDF Text<br/>(&lt;document&gt; + escapeDocTag)"]
  OCR --> PREP

  EMPTY -- "Empty Subject/Body" --> E_BRANCH["F1/F2: Get Empty-Body Email -> Extract PDF<br/>-> AI: Classify PDF Attachment -> Forward"]

  PREP --> AI_EXT["F2: AI: Extract Invoice Data<br/>(gpt-4.1-mini, 13 JSON fields)"]
  E_BRANCH --> AI_EXT
  AI_EXT --> PARSE_AI["F2: Code: Parse AI Response<br/>+ Validation"]
  PARSE_AI --> VALID{"IF: AI Data Valid?"}
  VALID -- "NO (Poison-Pill)" --> EXIT_AIERR["RocketChat: AI Extraction Error<br/>+ Label Unprocessed (HITL)"]

  VALID -- "YES" --> INF_CHK["F3: Get Provider Info (Base Check)<br/>Sheets: infobase (info)"]
  INF_CHK --> SW_PROV{"Switch: Provider in Base Check"}
  SW_PROV -- "NO" --> EXIT_UNK["F6: RocketChat: Unknown Provider Alert<br/>+ Label Unprocessed (UNKNOWN_PROVIDER)"]
  SW_PROV -- "YES" --> RD_INV["F3: Sheets: Read Invoices Registry<br/>+ Code: Smart Duplicate Evaluator (NFD)"]

  RD_INV --> SW_DUP{"Switch: Duplicate Check"}
  SW_DUP -- "DUP_INVOICE / DUP_PERIOD" --> EXIT_DUP["F6: RocketChat Alert + Label Duplicate<br/>(Exit: DUPLICATE, No Overwrite)"]
  SW_DUP -- "NEW" --> FX_BD["F5: HTTP: Fetch ČNB FX Rate (zero-fallback)<br/>+ Postgres: Read Billing DB (PostgreSQL 18.6)"]

  FX_BD --> FX_ERR{"ČNB API Error?"}
  FX_ERR -- "YES" --> EXIT_CNB["RocketChat: ČNB API Unavailable<br/>(Exit: HITL)"]
  FX_ERR -- "NO" --> REC["F5: Code: Sum & Reconcile Categories<br/>(Net+VAT, BEC IBAN/IČO, Hybrid Cap)"]

  REC --> SW_2PCT{"Switch: Discrepancy Check (2%)"}
  SW_2PCT -- "HITL (>2%, >50k CZK, BEC, No DB)" --> EXIT_HITL["F5/F6: RocketChat Discrepancy Alert<br/>+ Label Unprocessed (Exit: HITL)"]

  SW_2PCT -- "STP (<= 2.0% & <= 50k CZK)" --> PDF["F5: Code: Generate Audit PDF<br/>(Native JS %PDF-1.4 + toWinAnsi)"]
  PDF --> PIVOT["F4/F5: Create Audit Spreadsheet<br/>(2 Sheets: Transactions + Native Pivot)"]
  PIVOT --> DRV["F1: Drive Month Folder (YYYY-MM)<br/>Upload Invoice + Recon PDF + Move Pivot"]
  DRV --> RM["F6: Redmine Upload PDF + Create Subtask<br/>(&lt;YOUR_REDMINE_URL&gt;)"]
  RM --> REG["F4: Map 14 Cols -> Append to Invoices"]
  REG --> RC_OK["F6: RocketChat: STP Invoice Processed<br/>+ Provider Label + Mark Read (STP_APPROVED)"]

  subgraph Telemetry ["8. Telemetry & Loop Closure"]
    direction TB
    TEL["Code: Collect Telemetry<br/>(F1-F6, T_n8n_exec_sec, Tokens, USD)"]
    LOG["Sheets: Log Execution Telemetry<br/>(5_Execution_Logs, 24 Cols)"]
    MORE{"IF: More Attachments in Loop?"}
    TEL --> LOG --> MORE
  end

  RC_OK --> TEL
  EXIT_HITL -.-> TEL
  EXIT_CNB -.-> TEL
  EXIT_DUP -.-> TEL
  EXIT_UNK -.-> TEL
  EXIT_AIERR -.-> TEL
  EXIT_NOPDF -.-> TEL
  EXIT_OTHER -.-> TEL
  MORE -. "TRUE (next attachment)" .-> LOOP
```

### Key Architectural, Security & Database Mechanisms

1. **Relational PostgreSQL Billing Database (`Postgres: Read Billing DB`, `n8n-nodes-base.postgres` v2.5):**
   - Queries **PostgreSQL 18.6 (`billing_reconciliation`, `93,536` rows across `154` B2B providers in production; `10,000` synthetic rows in the demo seed)** using B-tree indexes (`idx_billing_jur_period`, `idx_billing_jur_name`, `idx_billing_contract`):
     ```sql
     SELECT row_number, record_id, contract_id, jur_name, billing_period, service_category, pricing_model, currency,
            fixed_fee::float8 AS fixed_fee, unit_type, usage_units::float8 AS usage_units, unit_rate::float8 AS unit_rate,
            variable_amount::float8 AS variable_amount, deduction_reason, deductions_amount::float8 AS deductions_amount,
            net_db_amount::float8 AS net_db_amount, tracking_audit_ref, status_snapshot
     FROM billing_reconciliation
     WHERE unaccent(LOWER(TRIM(jur_name))) = unaccent(LOWER(TRIM($1)));
     ```
   - Uses PostgreSQL `unaccent()` for diacritics-insensitive vendor matching and explicit `::float8` numeric casting, achieving F5 database query response times of **`72–117 ms`**.
2. **Multi-Attachment Looping (`Loop Over Items` + Academic Telemetry Layer):**
   - `Code: Parse Gmail Message` splits all supported attachments (`.pdf`, `.png`, `.jpg`, `.webp`) into individual items (`attachment_index: 1..N`).
   - `Loop Over Items` (`batchSize: 1`) processes each attachment sequentially to prevent cross-item contamination and duplicate-check race conditions.
   - *Architectural Note (Thesis Instrumentation vs. Production):* `Code: Collect Telemetry` + `Sheets: Log Execution Telemetry` (`5_Execution_Logs`) is an **academic benchmarking layer** added for the bachelor's thesis experiment ($N = 154$) to log timings and tokens across all 6 exit branches (including `Non-Invoice` and `Empty Skip`). Because both loop and non-loop branches converge there, `IF: More Attachments in Loop?` checks `Boolean($('Loop Over Items').isExecuted && ($('Loop Over Items').context?.noItemsLeft === false))`. Since `context.noItemsLeft` is an internal `SplitInBatches` runtime property that may change in future major n8n versions, **in standalone production without thesis telemetry** you should either remove/bypass the `5_Execution_Logs` tail and `IF` node (or give non-loop skip branches their own terminal logger) and wire directly back to `Loop Over Items` / its native `done` output (or isolate each attachment via `Execute Sub-workflow`).
3. **Multimodal Vision OCR (`IF: Scanned PDF?` -> `OpenAI: Vision OCR`):**
   - Automatically detects raster image attachments (`is_image === true`) or scanned PDFs lacking a digital text layer (`text.trim().length < 40`) and routes them to `OpenAI: Vision OCR` (`gpt-4.1-mini`, `mode=VISION_OCR`, `DEMO-07`).
4. **Retry-First Resilience & Poison-Pill Quarantine (`3× Retry` -> `onError: "continueRegularOutput"`):**
   - Transient network/API errors (`429 Rate Limit`, timeouts) are retried first (`retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 2000`) on `HTTP: Download PDF Attachment`, `OpenAI: Vision OCR`, and `AI: Extract Invoice Data`. Only after all 3 attempts fail—or on deterministic `400`/corrupted-PDF poison pills—does `onError: "continueRegularOutput"` route the item cleanly into `Code: Parse AI Response` -> `IF: AI Data Valid?` (False) -> `RocketChat: AI Extraction Error` -> `Gmail: Label Unprocessed (HITL)` -> `Gmail: Mark Read (HITL)` without infinite 1-minute re-polling.
5. **Anti-Injection `<document>` Delimiters, Statutory BEC Guard & Hybrid `50,000 CZK` Cap:**
   - Untrusted email/PDF text is sanitized via `escapeDocTag()` and wrapped in `<document>...</document>` XML delimiters (`jsonOutput: true`, `temperature: 0`).
   - Per Czech statutory accounting rules (`§ 11 ZoÚ`, `§ 29 ZDPH`, Segregation of Duties), missing `IBAN`/`IČO` does not falsely block valid invoices, whereas any mismatch against master `infobase` (`expected_iban` / `ico`) triggers `BEC_IBAN_MISMATCH` (`DEMO-09`) or `BEC_TAX_ID_MISMATCH`.
   - Enforces a dual hybrid tolerance gate: **`Δ% ≤ 2.0%` AND `Δ_CZK ≤ 50,000 CZK`** (`HYBRID_CZK_CAP_EXCEEDED`, `DEMO-10`).

---

### Visual Phase Breakdown (`F1–F6`) & Node Architecture

#### Phase F1: Intake, AI Triage & Email Classification
![F1 Intake & AI Triage](docs/screenshots/f1_email_intake_triage.png)

- **`Gmail Trigger`**: Polls `<YOUR_GMAIL_RECEIVER>` every 60 seconds for unread supplier messages from `<YOUR_GMAIL_SENDER>`.
- **`Code: Start Timer`**: Captures high-resolution timestamp `t_start_ms = Date.now()` to measure end-to-end execution latency.
- **`IF: Empty Email Body?`**: Branches standard emails to AI classification, and empty-body emails to the dedicated attachment fallback.
- **`AI: Classify Inbound Email` (`gpt-4.1-mini`, `simplify: false`)**: Classifies email intent (`INVOICE` vs `OTHER`) via strict system prompts; preserves OpenAI `usage` token telemetry.
- **`Router`**: Non-invoice messages are routed to `EXIT_OTHER` (`Gmail: Label Non-Invoice` + `Gmail: Mark Read (Non-Invoice)`, zero accounting side effects).
- **`HTTP: Get Email Metadata` & `Code: Parse Gmail Message`**: Fetches full MIME structure and recursively splits all `.pdf`, `.png`, `.jpg`, and `.webp` attachments into isolated items (`attachment_index: 1..N`).
- **`IF: Has PDF Attachment?`**: Messages without valid invoice attachments exit cleanly via `Gmail: Label Missing PDF` and `Gmail: Mark Read (Empty Skip)` (`NO_PDF`).

##### Edge-Case Branch: Empty Email Body & PDF Fallback
![Empty Email Fallback Branch](docs/screenshots/branch_empty_email_fallback.png)
- When vendors send automated invoices with an empty subject or body, `HTTP: Get Empty-Body Email` fetches the raw payload, `Extract Empty-Body PDF Text` reads the attachment directly, `AI: Classify PDF Attachment` verifies whether the document is an invoice, and `Code: Forward to Classic Flow` unifies the schema before feeding it into F2.

---

#### Phase F2: Multi-Attachment Loop, Vision OCR & AI Structured Extraction
![F2 PDF Decode & AI Extraction](docs/screenshots/f2_pdf_ai_extraction.png)

- **`Loop Over Items` (`batchSize: 1`)**: Isolates each attachment in a multi-PDF email (`DEMO-08`) so downstream `$input.first()` and `$input.all()` expressions never cross-contaminate items.
- **`HTTP: Download PDF Attachment` & `Code: Decode PDF Binary`**: Downloads URL-safe Base64 attachments from Gmail API and converts them into native binary `Buffer` streams (`onError: continueRegularOutput`).
- **`Extract PDF Text` & `IF: Scanned PDF?`**: Extracts digital text layers; if the attachment is a raster image (`is_image === true`) or has fewer than 40 characters of text, routes to **`OpenAI: Vision OCR`** (`gpt-4.1-mini`, `mode=VISION_OCR`, `DEMO-07`).
- **`Code: Normalize Extracted PDF Text`**: Sanitizes untrusted text via `escapeDocTag()` and wraps it in `<document>...</document>` XML delimiters to prevent indirect prompt injection.
- **`AI: Extract Invoice Data` (`gpt-4.1-mini`)**: Transforms unstructured invoice text into a strictly typed 13-field JSON object: `jur_name`, `supplier_ico`, `invoice_number`, `amount`, `currency`, `tax_amount`, `net_amount`, `billing_period`, `issue_date`, `due_date`, `bank_account_iban`, `discount_or_promo`, and `description`.
- **`Code: Parse AI Response` & `IF: AI Data Valid?`**: Validates JSON structure, cleans numeric separators (`toNum()`), verifies required fields, and routes malformed or poison-pill payloads to **`RocketChat: AI Extraction Error`** (`AI_EXTRACTION_INVALID`).

---

#### Phase F3: Supplier Verification & 2-Stage NFD Deduplication Gate
![F3 Supplier & 2-Stage Dedup Gate](docs/screenshots/f3_supplier_dedup_gate.png)

- **`Get Provider Info (Base Check)`**: Performs a master lookup of `jur_name` in `infobase` (tab `info`).
- **`Switch: Provider in Base Check`**: If unregistered, immediately routes to `RocketChat: Unknown Provider Alert` (`@here`), labels `Unprocessed`, and halts the pipeline with zero accounting side effects (`UNKNOWN_PROVIDER`).
- **`Sheets: Read Invoices Registry`**: Retrieves existing accounting records from `Invoices`.
- **`Code: Smart Duplicate Evaluator`**: Enforces a strict two-pass **no-overwrite policy** with Unicode `NFD` diacritics normalization and bilingual Czech/English month parsing:
  1. *Pass 1 (Normalized Supplier + Invoice Number):* Detects exact duplicate `(supplier_norm + invoice_number_norm)` pairs (`DUP_INVOICE`), ensuring two different suppliers with the same invoice number never collide.
  2. *Pass 2 (Supplier + Normalized Period):* Normalizes diverse date formats (`"September 2026"`, `"září 2026"`, `"09/2026"`, `"2026-09"`) and catches double-billing for the same period (`DUP_PERIOD`).
- **`Switch: Duplicate Check`**: Routes `NEW` invoices to F5 reconciliation, while `DUP_INVOICE` and `DUP_PERIOD` trigger dedicated Rocket.Chat alerts and exit without modifying `Invoices` (`DUPLICATE`).

---

#### Phase F4 & F5: Zero-Fallback ČNB FX, PostgreSQL Reconciliation, Native `%PDF-1.4` & Audit Pivot
![F4/F5 ČNB FX, DB Reconciliation, PDF & Pivot](docs/screenshots/f4_f5_cnb_reconcile_pdf_pivot.png)

- **`HTTP: Fetch ČNB FX Rate`**: Queries the official Czech National Bank REST API (`api.cnb.cz`) for `issue_date` (§ 24c–24d Czech Accounting Act No. 563/1991 Sb.) with 6-decimal precision and a strict 7-day freshness window (`0 <= fxAgeDays <= 7`, zero static fallback). On API failure (`onError: continueErrorOutput`), routes directly to **`RocketChat: ČNB API Unavailable`** (`HITL`).
- **`Postgres: Read Billing DB` (`n8n-nodes-base.postgres` v2.5)**: Executes a B-tree indexed, diacritics-insensitive SQL query (`unaccent(LOWER(TRIM(jur_name)))`) against PostgreSQL 18.6 (`billing_reconciliation`, `72–117 ms` response time) with `::float8` numeric casting.
- **`Code: Sum & Reconcile Categories`**: Aggregates expected fees (`fixed_fee` + `variable_amount` - `deductions_amount`), validates `net_amount + tax_amount = amount` (`NET_VAT_ARITHMETIC_MISMATCH`), performs statutory mismatch-only BEC checks on `IBAN`/`IČO` (`BEC_IBAN_MISMATCH` / `BEC_TAX_ID_MISMATCH`), and enforces the hybrid tolerance gate **`Δ% ≤ 2.0%` AND `Δ_CZK ≤ 50,000 CZK`**.
- **`Code: Generate Audit PDF` (`%PDF-1.4`)**: For STP-approved invoices, generates a branded A4 audit protocol in pure JavaScript with `toWinAnsi()` ASCII-safe transliteration of Czech diacritics and zero external font/rendering dependencies (see [`sample_reconciliation_report.png`](docs/screenshots/sample_reconciliation_report.png)).
- **`Create Audit Spreadsheet (2 Sheets)` & `HTTP: Create Native Pivot Table`**: Generates a 2-tab reconciliation workbook (`Transactions` + native `Pivot` summary card `J1:K8` via Sheets `batchUpdate` API).

---

#### Phase F1 (Archival): Google Drive Automated Folder Management
![F1 Google Drive Archival](docs/screenshots/f1_drive_archival.png)

- **`Code: Prepare Drive Params` & `Drive: Search Month Folder`**: Verifies if the `YYYY-MM` archive folder exists inside the supplier's root Drive directory (`FolderID` from `infobase`).
- **`IF: Month Folder Exists?` & `Drive: Create Month Folder`**: Dynamically creates the month subfolder if missing and unifies `month_folder_id` in `Code: Resolve Month Folder`.
- **`Drive: Upload Reconciliation PDF`, `Drive: Upload Original Invoice PDF` & `Drive: Move Audit Sheet to Month`**: Archives both PDFs and moves the 2-tab Audit Pivot spreadsheet into the month directory (executed strictly on the `STP` branch).

---

#### Phase F6: Redmine Subtask, Accounting Registry, Rocket.Chat & Global Error Telemetry
![F6 Redmine, Master Registry & Telemetry](docs/screenshots/f6_redmine_rocketchat.png)

- **`Redmine: Upload PDF` & `Redmine: Create Subtask`**: Uploads the original PDF attachment to Redmine (`/uploads.json`) and creates an audit subtask under the supplier's parent issue with direct links to Drive, Pivot, and email.
- **`Code: Map Invoices Row (14 Cols)` & `Sheets: Append Row to Invoices`**: Maps and appends 14 accounting columns (`A..N`) into the primary operational registry `Invoices` (strictly on the `STP` branch).
- **`RocketChat: STP Invoice Processed`**: Posts real-time confirmation with invoice number, amount, ČNB FX rate, and direct links to Drive/Redmine, tagging the responsible manager.
- **`Code: Collect Telemetry` & `Sheets: Log Execution Telemetry`**: Captures net execution time `T_n8n_exec_sec` (excluding log-write overhead), phase timestamps (`F1–F6`), OpenAI token usage, extraction mode (`TEXT_LAYER` / `VISION_OCR`), and API cost, writing a 24-column record to `5_Execution_Logs`.
- **`IF: More Attachments in Loop?`, `Error Trigger` & `RocketChat: Global Error Alert`**: Closes the multi-attachment loop cleanly and ensures any unhandled runtime exception triggers an `[ERR] AP Automation Alert` in `#Providers`.

---

#### Exception & Security Gates (HITL, BEC Fraud, Hybrid Cap, Duplicates & Unknown Suppliers)
![HITL & Exception Gates](docs/screenshots/branch_hitl_gates.png)

- **Discrepancy `> 2.0%` or `> 50,000 CZK` (`HITL` / `DEMO-04`, `DEMO-10`)**: Prevents erroneous accounting payouts caused by SLA/IVT deductions, stale contract rates, or high-value absolute variances. Alerts the operations team via Rocket.Chat with line-item variance.
- **BEC Spoofed IBAN / Tax ID (`BEC_IBAN_MISMATCH` / `DEMO-09`)**: Blocks invoices whose `IBAN` or `IČO` conflicts with master `infobase` records while respecting Segregation of Duties.
- **Duplicate Protection (`DUPLICATE` / `DEMO-05`)**: Blocks duplicate payouts (`DUP_INVOICE` / `DUP_PERIOD`), leaves existing records intact, and triggers an alert.
- **Unknown Supplier (`UNKNOWN_PROVIDER` / `DEMO-06`)**: Blocks unregistered vendors and triggers an immediate `@here` alert for supplier onboarding verification.

---

#### Demo Launcher Controls (`DEMO-01` – `DEMO-10`) & 4-System Sandbox Cleanup
![Demo Sandbox Controls](docs/screenshots/demo_launcher_controls.png)

- **`Demo Launcher Form`**: Accessible at `/form/demo-scenario-launcher`, allows testers to trigger scenarios `DEMO-01` through `DEMO-10` or `ALL 10 Scenarios` with 1 click.
- **`🧹 CLEANUP SANDBOX`**: A 4-way parallel automated cleanup that resets all demo artifacts across Google Sheets (`Invoices`, `5_Execution_Logs`), Redmine subtasks, Google Drive month folders, Rocket.Chat demo messages, and Gmail threads in seconds.

---

### 10 Test Scenarios Matrix (`DEMO-01` – `DEMO-10`, Sample Files Provided)

| Scenario ID | Supplier (`jur_name`) | Sample File(s) in `sample_invoices/` | Extraction Mode & Exit Status | Description & Expected System Behavior |
|---|---|---|---|---|
| **`DEMO-01`** | `Nordic Cloud & Proxy GmbH` | `DEMO-01_STP_EUR.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP EUR:** PDF `14,650.00 EUR` vs. DB `14,520.00 EUR` (`Δ = 0.89% ≤ 2.0%`, `Δ_CZK ≤ 50,000 CZK`). Full accounting write, `%PDF-1.4` report, Drive archive & Redmine subtask. |
| **`DEMO-02`** | `Aura Cloud Compute Inc.` | `DEMO-02_STP_USD.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP USD:** PDF `32,195.50 USD` vs. DB `32,825.32 USD` (`Δ = 1.96% ≤ 2.0%`, `Δ_CZK = 13,695.44 CZK ≤ 50,000 CZK`). Historical ČNB USD rate conversion & STP approval. |
| **`DEMO-03`** | `Vortex Media Solutions s.r.o.` | `DEMO-03_STP_CZK.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP CZK (Domestic + 21% VAT):** Net `8,954,850.38 CZK` + VAT `1,880,518.58 CZK` = Gross `10,835,368.96 CZK` vs. DB `8,954,850.38 CZK` (`Δ = 0.00%`, ČNB FX = `1.0`). Verifies `Net + VAT == Total` arithmetic check. |
| **`DEMO-04`** | `Hyperion Digital Services B.V.` | `DEMO-04_HITL_Discrepancy_EUR.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`PCT_TOLERANCE_EXCEEDED`) | **HITL Discrepancy `> 2.0%`:** PDF `52,500.00 EUR` vs. DB `48,821.14 EUR` (`Δ = 7.01% > 2.0%` due to unapplied SLA/IVT deductions). Halts accounting write; posts Rocket.Chat alert. |
| **`DEMO-05`** | `PulseMedia Distribution s.r.o.` | `DEMO-05A_Initial_PulseMedia_EUR.pdf` + `DEMO-05_Period_Conflict_EUR.pdf` | `TEXT_LAYER` / `HITL_DUPLICATE_CONFLICT` (`DUP_PERIOD`) | **HITL Duplicate / Period Conflict:** First attachment registers `2026-09`; second invoice for the same supplier & period `2026-09` is blocked by `Code: Smart Duplicate Evaluator` Pass 2. |
| **`DEMO-06`** | `Shadow Affiliate Network LLC` | `DEMO-06_Unknown_Provider_USD.pdf` | `TEXT_LAYER` / `HITL_UNKNOWN_PROVIDER` | **HITL Unknown Provider:** Unregistered supplier (`9,500.00 USD`) absent from `infobase`. Halted at F3 security gate with `@here` alert. |
| **`DEMO-07`** | `Alpine Hosting & Proxy GmbH` | `DEMO-07_Vision_OCR_Scan_EUR.png` | `VISION_OCR` / `STP_APPROVED` | **Image Scan Invoice (`VISION_OCR` PNG):** Raster `.png` image (`13,456.20 EUR` vs. DB `13,247.20 EUR`, `Δ = 1.55% ≤ 2.0%`) routed via `IF: Scanned PDF?` -> `OpenAI: Vision OCR` (`gpt-4.1-mini`). |
| **`DEMO-08`** | `EchoMetrics Attribution Ltd.` + `Kinetix Ad Exchange OÜ` | `DEMO-08A_Multi_EchoMetrics_EUR.pdf` + `DEMO-08B_Multi_Kinetix_EUR.pdf` | `TEXT_LAYER` / `2× STP_APPROVED` | **Multi-Attachment Email (2 PDFs in 1 Email):** Split by `Code: Parse Gmail Message` and processed sequentially via `Loop Over Items` (`batchSize: 1`) + `IF: More Attachments in Loop?`. |
| **`DEMO-09`** | `Alpine Hosting & Proxy GmbH` | `DEMO-09_BEC_IBAN_Mismatch_EUR.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`BEC_IBAN_MISMATCH`) | **BEC Fraud / Spoofed IBAN Block:** Valid supplier & amount (`13,456.20 EUR`, `Δ = 1.55% ≤ 2.0%`), but spoofed IBAN `DE89370400440532099999` ≠ `infobase.expected_iban` `DE89370400443235564624`. |
| **`DEMO-10`** | `Vortex Media Solutions s.r.o.` | `DEMO-10_Hybrid_Cap_50k_CZK.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`HYBRID_CZK_CAP_EXCEEDED`) | **Hybrid Cap `> 50,000 CZK`:** Large invoice Net `9,118,992.24 CZK` vs. DB `8,954,850.38 CZK` where percentage delta is `Δ% = 1.80% ≤ 2.0%`, but absolute variance `Δ_CZK = 164,141.86 CZK > 50,000 CZK`. |

---

## 3. Setup & Step-by-Step Testing Guide

### Step 1: Prepare PostgreSQL `billing_reconciliation` & Google Sheets Registries
1. **PostgreSQL `billing_reconciliation` (`Postgres: Read Billing DB`):**
   - Run the DDL and import [`sheets_templates/billing_reconciliation_demo_seed.csv`](sheets_templates/billing_reconciliation_demo_seed.csv) into your PostgreSQL 18.6 database with `CREATE EXTENSION IF NOT EXISTS unaccent;` (see [`sheets_templates/README.md`](sheets_templates/README.md)).
2. **Google Sheets Operational Registries (`infobase`, `Invoices`, `5_Execution_Logs`):**
   - Import the CSV templates from [`sheets_templates/`](sheets_templates/README.md):
     - `infobase_demo_template.csv` -> tab `info` (pre-populated with 8 registered demo suppliers + `ico` and `expected_iban` columns; `Shadow Affiliate Network LLC` is intentionally omitted for `DEMO-06`).
     - `invoices_registry_template.csv` -> tab `Sheet1` (14 statutory header columns `A..N`).
     - `execution_logs_telemetry_template.csv` -> tab `5_Execution_Logs` (24 telemetry header columns `A..X`).

### Step 2: Import Workflow & Configure Credentials / Placeholders
Import [`workflow/demo_ap_automation_sanitized.json`](workflow/demo_ap_automation_sanitized.json) into your n8n instance and replace the sanitized placeholders with your sandbox credentials and IDs:

| Placeholder | Target Nodes / Location | Purpose |
|---|---|---|
| `<YOUR_POSTGRES_CREDENTIAL_ID>` | `Postgres: Read Billing DB` | PostgreSQL 18.6 connection (`billing_reconciliation`) |
| `<YOUR_GMAIL_CREDENTIAL_ID>` | All Gmail nodes & `HTTP` Gmail OAuth2 nodes | Polling incoming invoices & sending demo emails |
| `<YOUR_SHEETS_CREDENTIAL_ID>` | All Google Sheets nodes & `HTTP: Create Native Pivot Table` | Read/write access to `infobase`, `Invoices`, `5_Execution_Logs` & Audit Pivot |
| `<YOUR_DRIVE_CREDENTIAL_ID>` | All Google Drive nodes | Month folder creation & PDF/Pivot archival |
| `<YOUR_OPENAI_CREDENTIAL_ID>` | `AI: Classify Inbound Email`, `AI: Classify PDF Attachment`, `AI: Extract Invoice Data`, `OpenAI: Vision OCR` | `gpt-4.1-mini` classification, structured extraction & Vision OCR |
| `<YOUR_REDMINE_CREDENTIAL_ID>` | All Redmine HTTP nodes | PDF upload, subtask creation, cleanup |
| `<YOUR_ROCKETCHAT_CREDENTIAL_ID>` | All Rocket.Chat HTTP nodes | STP/HITL/Security/Error notifications & cleanup |
| `<YOUR_GMAIL_SENDER>` / `<YOUR_GMAIL_RECEIVER>` | `Gmail Trigger`, `Build MIME Email`, `List Demo Emails` | Dedicated demo sender & receiver mailboxes |
| `<YOUR_INFOBASE_SHEET_ID>` | `Get Provider Info (Base Check)`, `Sheets: Get Provider Info (*)` | Supplier master sheet ID |
| `<YOUR_INVOICES_SHEET_ID>` | `Sheets: Read Invoices Registry`, `Sheets: Append Row to Invoices`, `Clear Invoices_DEMO` | Operational invoice registry sheet ID |
| `<YOUR_TELEMETRY_SHEET_ID>` | `Sheets: Log Execution Telemetry`, `Clear Telemetry_DEMO` | Telemetry workbook ID |
| `<YOUR_REDMINE_URL>`, `<YOUR_REDMINE_PROJECT_ID>` | `Code: Prepare Redmine Payload`, `Redmine: Upload PDF`, `Redmine: Create Subtask` | Redmine endpoint & parent issue IDs |
| `<YOUR_ROCKETCHAT_URL>`, `<YOUR_ROCKETCHAT_ROOM_ID>` | All `RocketChat: *` alert nodes | Rocket.Chat endpoint & room ID |
| `<YOUR_N8N_HOST>` | `Note: Demo Controls` & `Demo Launcher Form` URL | Public/local URL for 1-Click Demo Launcher |

> [!IMPORTANT]
> **Configure Global Error Workflow after Import:** Because n8n assigns a new workflow ID on JSON import, open **Workflow Settings (`...` -> Settings) -> Error Workflow** and select the imported workflow itself (or a dedicated Error Workflow). Without this binding, the self-referential `Error Trigger -> RocketChat: Global Error Alert` branch will not fire on unhandled runtime crashes.

### Step 3: Run Test Scenarios & Reset via Cleanup
1. Activate the workflow in n8n (`Active = true`).
2. **Option A — 1-Click Demo Launcher:** Open `https://<YOUR_N8N_HOST>/form/demo-scenario-launcher` and run `DEMO-01` through `DEMO-10` sequentially (or select `ALL 10 Scenarios`; wait ~1 min per poll cycle for `Gmail Trigger` to process each email; run `DEMO-05` after `DEMO-01` finishes).
3. **Option B — Manual Email Testing:** Send the sample invoices from [`sample_invoices/`](sample_invoices/README_EMAILS.md) from `<YOUR_GMAIL_SENDER>` to `<YOUR_GMAIL_RECEIVER>`.
4. **Reset Sandbox (`🧹 CLEANUP SANDBOX`):** Select `🧹 CLEANUP SANDBOX` in the Demo Launcher Form (or click `Execute` on `When clicking Execute`). The cleanup tool automatically purges test records from `Invoices`, `5_Execution_Logs`, Redmine demo subtasks, Drive month folders, Rocket.Chat demo messages, and Gmail threads.

#### Verified Output Artifacts
- **Branded Audit Reconciliation Protocol (`%PDF-1.4`):** Generated automatically for every STP-approved invoice with line-item breakdown, ČNB FX rate conversion, and `toWinAnsi()` ASCII-safe transliteration of Czech diacritics (standard Type1 Helvetica without external TTF embedding; see [`docs/sample_reconciliation_report.pdf`](docs/sample_reconciliation_report.pdf)):  
  ![Sample Reconciliation Report](docs/screenshots/sample_reconciliation_report.png)
- **PostgreSQL `billing_reconciliation` Schema & Sample Rows:** Indexed relational table supporting `93,536` production rows across `154` B2B providers (`72–117 ms` query time):  
  ![PostgreSQL Billing Reconciliation Schema](docs/screenshots/sheet_billing_reconciliation.png)
- **Sample Input Invoice (`DEMO-01`):** Synthetic supplier PDF processed by the pipeline (see [`sample_invoices/DEMO-01_STP_EUR.pdf`](sample_invoices/DEMO-01_STP_EUR.pdf)):  
  ![Sample Input Invoice](docs/screenshots/sample_invoice_demo01.png)

---

## 4. Key Architectural Insights & Design Principles

1. **Deterministic Financial Verification:** LLMs handle unstructured text extraction and Vision OCR (`F2`), while deterministic code nodes perform currency normalization, `Net + VAT == Total` validation, BEC `IBAN`/`IČO` checks, hybrid tolerance calculation (`Δ% ≤ 2.0%` AND `Δ_CZK ≤ 50,000 CZK`), and 2-stage NFD deduplication.
2. **High-Throughput Relational Reconciliation:** Running B-tree indexed SQL queries (`unaccent`, `::float8`) against PostgreSQL 18.6 keeps database lookup latency at `72–117 ms` even at `93,536+` rows, while lightweight Google Sheets (`infobase`, `Invoices`, `5_Execution_Logs`) preserve instant human visibility.
3. **Statutory Regulatory Compliance:** Currency conversions adhere to official central bank daily rates (§ 24c–24d Czech Accounting Act No. 563/1991 Sb.) fetched automatically by invoice date without static fallback rates.
4. **Pure-Code Document Generation:** Generating `%PDF-1.4` audit protocols natively in JavaScript (`toWinAnsi()`) eliminates heavyweight external headless browser containers or third-party PDF services.
5. **Defense-in-Depth & Quarantine:** `<document>` delimiters with `escapeDocTag()`, poison-pill error routing (`onError: continueRegularOutput`), and a global `Error Trigger` guarantee zero silent failures or infinite polling loops.
6. **Production Burst Scaling (`Parent Gmail Trigger -> Execute Sub-workflow`):** This single-file replication template is intentionally packaged as a self-contained monolith for 1-click import and assumes at most **1 incoming email per 60-second `Gmail Trigger` poll** (because downstream nodes after SQL/Sheets aggregations rely on `.first()` to avoid `pairedItem` chain breaks, and `5_Execution_Logs` merges all 6 exit branches). In **real high-throughput production** where multiple supplier emails can arrive within the same minute, wrap this workflow under a 2-node Parent (`Gmail Trigger` -> `Execute Workflow` in sequential *Run Once for Each Item* mode with *Wait For Sub-workflow Completion = ON* and `When Executed by Another Workflow` named `Gmail Trigger` in the child), remove the academic `5_Execution_Logs` telemetry layer, and migrate `Invoices`/`infobase` to PostgreSQL with `UNIQUE` constraints. Every email then runs in an isolated 1-email execution with zero `.first()` rewrites, zero TOCTOU duplicate races, and clean `Loop Over Items` `done` closure.
