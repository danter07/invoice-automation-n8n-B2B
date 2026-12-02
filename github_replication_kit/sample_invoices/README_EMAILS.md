# Demo Invoices & Email Test Templates (`DEMO-01` – `DEMO-10`)

> **Important for manual email testing:**
> `Gmail Trigger` in `[DEMO] AP Automation` listens **only** for emails from `<YOUR_GMAIL_SENDER>` delivered to `<YOUR_GMAIL_RECEIVER>`.
> To ensure the **`🧹 CLEANUP SANDBOX`** branch deletes test emails from Gmail on reset, keep the prefix **`INV-DEMO-`** in the email `Subject` or `Body` (as shown in the templates below).
> Before testing, populate your demo database and spreadsheets using the schemas and synthetic seed data in [`../sheets_templates/`](../sheets_templates/README.md).

---

## 1. `DEMO-01` — STP EUR (`Nordic Cloud & Proxy GmbH`)
- **PDF file:** `DEMO-01_STP_EUR.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-001 — Nordic Cloud & Proxy GmbH (2026-09)`
- **Body:**
```text
Hello,

Please find attached invoice INV-DEMO-202610-001 for billing period 2026-09.

Best regards,
Nordic Cloud & Proxy GmbH
```
- **Expected outcome:** `STP Approved` (`NONE` / `STP_APPROVED | mode=TEXT_LAYER | reason=OK` — DB `14,520.00 EUR` vs. PDF `14,650.00 EUR`, `Δ = 0.89% ≤ 2.0%`, `Δ_CZK ≤ 50,000 CZK`).

---

## 2. `DEMO-02` — STP USD (`Aura Cloud Compute Inc.`)
- **PDF file:** `DEMO-02_STP_USD.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-002 — Aura Cloud Compute Inc. (2026-09)`
- **Body:**
```text
Hello,

Please find attached invoice INV-DEMO-202610-002 for billing period 2026-09.

Best regards,
Aura Cloud Compute Inc.
```
- **Expected outcome:** `STP Approved` (`NONE` / `STP_APPROVED | mode=TEXT_LAYER | reason=OK` — DB `32,825.32 USD` vs. PDF `32,195.50 USD`, `Δ = 1.96% ≤ 2.0%`, `Δ_CZK = 13,695.44 CZK ≤ 50,000 CZK`).

---

## 3. `DEMO-03` — STP CZK (`Vortex Media Solutions s.r.o.`)
- **PDF file:** `DEMO-03_STP_CZK.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-003 — Vortex Media Solutions s.r.o. (2026-09)`
- **Body:**
```text
Dobrý den,

v příloze zasíláme fakturu INV-DEMO-202610-003 za období 2026-09.

S pozdravem,
Vortex Media Solutions s.r.o.
```
- **Expected outcome:** `STP Approved` (`NONE` / `STP_APPROVED | mode=TEXT_LAYER | reason=OK` — DB `8,954,850.38 CZK` vs. PDF Net `8,954,850.38 CZK`, VAT 21% `1,880,518.58 CZK`, Gross `10,835,368.96 CZK`, `Δ = 0.00% ≤ 2.0%`, ČNB rate = `1.0`).

---

## 4. `DEMO-04` — HITL Discrepancy > 2% (`Hyperion Digital Services B.V.`)
- **PDF file:** `DEMO-04_HITL_Discrepancy_EUR.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-004 — Hyperion Digital Services B.V. (2026-09)`
- **Body:**
```text
Hello,

Please find attached invoice INV-DEMO-202610-004 for billing period 2026-09.

Best regards,
Hyperion Digital Services B.V.
```
- **Expected outcome:** `HITL` (`HITL_DISCREPANCY | mode=TEXT_LAYER | reason=PCT_TOLERANCE_EXCEEDED` / `DISCREPANCY_GT_2PCT` — DB `48,821.14 EUR` vs. PDF `52,500.00 EUR`, `Δ = 7.01% > 2.0%` due to unapplied IVT/SLA deductions of `3,678.86 EUR`; alert sent to `<YOUR_ROCKETCHAT_CHANNEL>`, no write to `Invoices`).

---

## 5. `DEMO-05` — HITL Duplicate Invoice / Period Conflict (`PulseMedia Distribution s.r.o.`)
- **PDF files:** `DEMO-05A_Initial_PulseMedia_EUR.pdf` + `DEMO-05_Period_Conflict_EUR.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-005 — PulseMedia Distribution s.r.o. (2026-09 Period Conflict)`
- **Body:**
```text
Hello,

Please find attached revised invoice INV-DEMO-202610-005 for billing period 2026-09.

Best regards,
PulseMedia Distribution s.r.o.
```
- **Expected outcome:** `DUPLICATE` / `DUP_PERIOD` (`HITL_DUPLICATE_CONFLICT | mode=TEXT_LAYER | reason=DUP_PERIOD` — initial invoice `INV-DEMO-202610-005A` registers period `2026-09`, and subsequent invoice `INV-DEMO-202610-005` for the same supplier and period `2026-09` is blocked by `Code: Smart Duplicate Evaluator` Pass 2; alert posted to `<YOUR_ROCKETCHAT_CHANNEL>`).

---

## 6. `DEMO-06` — HITL Unknown Provider (`Shadow Affiliate Network LLC`)
- **PDF file:** `DEMO-06_Unknown_Provider_USD.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-006 — Shadow Affiliate Network LLC (2026-09)`
- **Body:**
```text
Hello,

Please find attached invoice INV-DEMO-202610-006 for billing period 2026-09.

Best regards,
Shadow Affiliate Network LLC
```
- **Expected outcome:** `UNKNOWN_PROVIDER` (`HITL_UNKNOWN_PROVIDER | mode=TEXT_LAYER | reason=UNKNOWN_PROVIDER` — supplier is absent from `infobase`; halted before accounting writes; alert posted to `<YOUR_ROCKETCHAT_CHANNEL>`).

---

## 7. `DEMO-07` — Image Scan Invoice (`VISION_OCR` PNG, `Alpine Hosting & Proxy GmbH`)
- **PNG file:** `DEMO-07_Vision_OCR_Scan_EUR.png`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-007 — Alpine Hosting & Proxy GmbH (2026-09 Scanned PNG)`
- **Body:**
```text
Hello,

Please find attached scanned PNG invoice INV-DEMO-202610-007 for billing period 2026-09.

Best regards,
Alpine Hosting & Proxy GmbH
```
- **Expected outcome:** `STP Approved` (`NONE` / `STP_APPROVED | mode=VISION_OCR | reason=OK` — raster `.png` attachment is routed via `IF: Scanned PDF?` (`is_image === true`) -> `OpenAI: Vision OCR` (`gpt-4.1-mini`) -> `AI: Extract Invoice Data` -> reconciled against `Postgres: Read Billing DB` (`13,456.20 EUR` vs. DB `13,247.20 EUR`, `Δ = 1.55% ≤ 2.0%`) -> full STP archival and registry write).

---

## 8. `DEMO-08` — Multi-Attachment Email (`2 PDFs in 1 Email`, `EchoMetrics Attribution Ltd.` & `Kinetix Ad Exchange OÜ`)
- **PDF files (2 attachments in 1 email):** `DEMO-08A_Multi_EchoMetrics_EUR.pdf` + `DEMO-08B_Multi_Kinetix_EUR.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-008A & INV-DEMO-202610-008B — Multi-Attachment Batch (2026-09)`
- **Body:**
```text
Hello,

Please find attached 2 PDF invoices in a single email:
1) INV-DEMO-202610-008A — EchoMetrics Attribution Ltd. (12,034.08 EUR, 2026-09)
2) INV-DEMO-202610-008B — Kinetix Ad Exchange OÜ (26,606.00 EUR, 2026-09)

Best regards,
Consolidated Billing Desk
```
- **Expected outcome:** `2× STP Approved` — `Code: Parse Gmail Message` splits the 2 PDF attachments into individual items (`attachment_index: 1..2`), processed sequentially via `Loop Over Items` (`batchSize: 1`) and `IF: More Attachments in Loop?` (`Boolean($('Loop Over Items').isExecuted && ($('Loop Over Items').context?.noItemsLeft === false))`):
  1. `EchoMetrics Attribution Ltd.`: `12,034.08 EUR` vs. DB `11,957.55 EUR` (`Δ = 0.64% ≤ 2.0%` -> **STP**);
  2. `Kinetix Ad Exchange OÜ`: `26,606.00 EUR` vs. DB `26,606.00 EUR` (`Δ = 0.00% ≤ 2.0%` -> **STP**).

---

## 9. `DEMO-09` — BEC Fraud / IBAN Mismatch (`BEC_IBAN_MISMATCH`, `Alpine Hosting & Proxy GmbH`)
- **PDF file:** `DEMO-09_BEC_IBAN_Mismatch_EUR.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-009 — Alpine Hosting & Proxy GmbH (2026-08 Spoofed IBAN)`
- **Body:**
```text
Hello,

Please find attached invoice INV-DEMO-202610-009 for billing period 2026-08. Please note our updated bank account IBAN DE89 3704 0044 0532 0999 99.

Best regards,
Alpine Hosting & Proxy GmbH
```
- **Expected outcome:** `HITL` (`HITL_DISCREPANCY | mode=TEXT_LAYER | reason=BEC_IBAN_MISMATCH` — supplier name and invoice amount (`13,456.20 EUR`, `Δ = 1.55% ≤ 2.0%`) are valid, but the extracted IBAN `DE89370400440532099999` mismatches `infobase.expected_iban` `DE89370400443235564624`, triggering a statutory BEC fraud block under `§ 11 ZoÚ / § 29 ZDPH` and Segregation of Duties).

---

## 10. `DEMO-10` — Hybrid Cap > 50,000 CZK (`HYBRID_CZK_CAP_EXCEEDED` / `DISCREPANCY_GT_2PCT`, `Vortex Media Solutions s.r.o.`)
- **PDF file:** `DEMO-10_Hybrid_Cap_50k_CZK.pdf`
- **From:** `<YOUR_GMAIL_SENDER>`
- **To:** `<YOUR_GMAIL_RECEIVER>`
- **Subject:**
  `Invoice INV-DEMO-202610-010 — Vortex Media Solutions s.r.o. (2026-08 Hybrid 50k CZK Cap)`
- **Body:**
```text
Dobrý den,

v příloze zasíláme fakturu INV-DEMO-202610-010 za období 2026-08.

S pozdravem,
Vortex Media Solutions s.r.o.
```
- **Expected outcome:** `HITL` (`HITL_DISCREPANCY | mode=TEXT_LAYER | reason=HYBRID_CZK_CAP_EXCEEDED` — large invoice Net `9,118,992.24 CZK` vs. DB `8,954,850.38 CZK`: percentage variance is `Δ% = 1.80% ≤ 2.0%`, but absolute variance `Δ_CZK = 164,141.86 CZK` exceeds the **`50,000 CZK`** hybrid tolerance ceiling).
