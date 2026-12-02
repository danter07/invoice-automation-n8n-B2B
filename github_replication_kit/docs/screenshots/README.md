# Workflow, Branch & Template Screenshots (`F1–F6`, Google Sheets, Redmine & Sample PDFs)

All workflow canvas screenshots below were captured from the sanitized `[DEMO] AP Automation` sandbox, and all spreadsheet screenshots show the **public View-Only Google Sheets templates** (`Zero Secrets / Zero PII`).

---

## 1. End-to-End Pipeline (`F1–F6`) & Exception Branches

| File | Phase / Branch | What It Shows |
|---|---|---|
| [`f1_email_intake_triage.png`](f1_email_intake_triage.png) | **F1 — Intake & AI Triage** | `Gmail Trigger`, `Code: Start Timer`, `IF: Is Empty Email?`, `AI: Classify Email` (`gpt-4.1-mini`), and `Router: Email Intent`. |
| [`branch_empty_email_fallback.png`](branch_empty_email_fallback.png) | **Branch — Empty Email + PDF Fallback** | Fallback recovery for supplier emails sent with an empty Subject/Body (`HTTP: Get Message (Empty)` $\to$ `AI: Classify PDF Attachment` $\to$ `Code: Forward to Classic Flow`). |
| [`f2_pdf_ai_extraction.png`](f2_pdf_ai_extraction.png) | **F2 — PDF Decode & AI Extraction** | `Code: Parse Message` $\to$ `Code: Decode PDF` $\to$ `Extract PDF Text` $\to$ `AI: Extract Invoice Data` (13 JSON fields) $\to$ `Code: Parse AI Response`. |
| [`f3_supplier_dedup_gate.png`](f3_supplier_dedup_gate.png) | **F3 — Supplier & 2-Stage Dedup Gate** | `Get Provider Info (Base Check)` against `infobase`, `Switch: Provider in Base Check`, `Sheets: Read Invoices (Dup Check)`, `Code: Smart Duplicate Evaluator`. |
| [`f4_f5_cnb_reconcile_pdf_pivot.png`](f4_f5_cnb_reconcile_pdf_pivot.png) | **F4/F5 — ČNB FX, DB Reconciliation, PDF & Pivot** | `HTTP: ČNB Exchange Rate API` (§ 24 ZoÚ), `Sheets: Read Billing DB`, `Code: Sum & Reconcile Categories`, `PDF creator` (`%PDF-1.4`), `Create Audit Spreadsheet (2 Sheets)`, `HTTP: Create Native Pivot Table`. |
| [`branch_hitl_gates.png`](branch_hitl_gates.png) | **Branches — HITL & Security Gates** | All non-STP exits: `UNKNOWN_PROVIDER`, `DUP_INVOICE`, `DUP_PERIOD` (Period Conflict), and `Discrepancy > 2%` HITL escalation with Rocket.Chat alerts and `DEMO/Unprocessed` Gmail labeling. |
| [`f1_drive_archival.png`](f1_drive_archival.png) | **F1 — Monthly Google Drive Archival** | `Drive: Search Month Folder` (`YYYY-MM`), `IF: Month Folder Exists?`, uploading both `Reconciliation_*.pdf` and original supplier PDF, and moving the Pivot Audit Sheet. |
| [`f6_redmine_rocketchat.png`](f6_redmine_rocketchat.png) | **F6 — Redmine, Master Registry & Telemetry** | `Redmine: Upload PDF`, `Redmine: Create Subtask`, `Sheets: Append Row to Invoices`, `RocketChat: STP Invoice Processed`, `Code: Collect Telemetry` $\to$ `5_Execution_Logs`. |
| [`demo_launcher_controls.png`](demo_launcher_controls.png) | **Demo Sandbox Controls** | `Demo Launcher Form` (`DEMO-01`–`DEMO-06`, `ALL 6 Scenarios`, `🧹 CLEANUP SANDBOX`) and the 4 parallel sandbox cleanup branches (Sheets, Redmine, Drive, Rocket.Chat & Gmail). |

---

## 2. Public Google Sheets Templates (What Each Table Does)

| File | Table / Sheet Name | Role in the Architecture |
|---|---|---|
| [`sheet_infobase.png`](sheet_infobase.png) | **`infobase`** (`info`) | **Supplier Master Directory:** maps `Legal Entity Name` to Gmail Label ID, Google Drive `FolderID`, Redmine parent ticket ID, and responsible manager. |
| [`sheet_billing_reconciliation.png`](sheet_billing_reconciliation.png) | **`billing_reconciliation`** | **Internal Billing DB:** stores contract lines (`fixed_fee`, `variable_amount`, `deduction_reason`, `deductions_amount`, `net_db_amount`) used as the source of truth for the $\Delta \le 2\,\%$ check. |
| [`sheet_invoices.png`](sheet_invoices.png) | **`Invoices`** (`Sheet1`) | **Business Accounting Registry (14 cols):** receives only `STP Approved` invoices (dates, currency, ČNB rate, CZK net total, Drive & Redmine links, execution time); also queried by F3 for duplicate checks. |
| [`telemetry_sheet.png`](telemetry_sheet.png) | **`Telemetry`** (`5_Execution_Logs`) | **Technical Benchmark Log (24 cols `A..X`):** logs every run (`STP`, `HITL`, `DUPLICATE`, `UNKNOWN`), per-phase timings `F1–F6`, `T_n8n_exec_sec`, OpenAI tokens, and USD cost. |

---

## 3. Redmine Hierarchy & Rendered PDF Documents

| File | Artifact | What It Shows |
|---|---|---|
| [`redmine_issue_81.png`](redmine_issue_81.png) | **Redmine Parent Task (`#81`)** | Isolated demo hierarchy under parent `#81` (`[DEMO] Sandbox Test Runs`) with vendor sub-parents `#83`–`#87`. |
| [`sample_reconciliation_report.png`](sample_reconciliation_report.png) | **Generated Native `%PDF-1.4` Report** | Rendered page of `docs/sample_reconciliation_report.pdf` (branded A4 protocol with DB line breakdown, IVT/SLA deductions, ČNB FX conversion, and STP badge). |
| [`sample_invoice_demo01.png`](sample_invoice_demo01.png) | **Sample Input Invoice (`DEMO-01`)** | Rendered page of `sample_invoices/DEMO-01_STP_EUR.pdf` showing structured text input parsed by `gpt-4.1-mini`. |
