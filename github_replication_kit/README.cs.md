[English](README.md) | [Čeština](README.cs.md) | [Русский](README.ru.md)

# Automatizace rekonciliace dodavatelských faktur v n8n (PostgreSQL + OpenAI)

> **Otevřená produkční architektura a interaktivní testovací sandbox**  
> **Autor:** Daniil Tieriekhov  

---

## 1. Přehled projektu a řešený podnikový problém

### Co tento projekt řeší?
Tento repozitář představuje open-source prototyp a interaktivní testovací sandbox pro komplexní automatizované zpracování a finanční rekonciliaci přijatých dodavatelských faktur (Accounts Payable — AP) v low-code platformě **n8n** s využitím **OpenAI (`gpt-4.1-mini`, strukturovaná extrakce i Vision OCR)**, relační databáze **PostgreSQL 18.6 (`billing_reconciliation`)** a napojených služeb Google Workspace, Redmine a Rocket.Chat.

Balíček obsahuje:
- Odolnou **98prvkovou jádrovou architekturu v n8n (`84` pracovních uzlů + `14` vícejazyčných poznámek)** doplněnou o **25 uzlů interaktivního Demo Launcher formuláře a 4cestného úklidu sandboxu (celkem `123` prvků)** pokrývající příjem e-mailů, smyčku více příloh, multimodální Vision OCR, extrakci s ochranou `<document>`, 2stupňovou NFD deduplikaci, historické kurzy ČNB, B-tree indexovanou rekonciliaci v PostgreSQL (`93 536` řádků napříč `154` B2B dodavateli v produkci), nativní generování `%PDF-1.4` protokolu, archivaci na Google Drive/Sheets, ticketing v Redmine a notifikace v Rocket.Chatu.
- **10 vzorových scénářů faktur (`DEMO-01` – `DEMO-10`)** ve složce [`sample_invoices/`](sample_invoices/README_EMAILS.md) testujících přímé schválení STP (EUR/USD/CZK), finanční odchylku (`> 2,0 %`), kolizi fakturovaného období, blokaci neznámého dodavatele, rastrový PNG sken přes Vision OCR (`VISION_OCR`), e-mail se 2 PDF přílohami, podvodnou změnu IBANu (`BEC_IBAN_MISMATCH`) a hybridní absolutní strop `50 000 Kč` (`HYBRID_CZK_CAP_EXCEEDED`).
- **Šablony pro PostgreSQL a Google Sheets** ve složce [`sheets_templates/`](sheets_templates/README.md) připravené pro přímý import.
- Interaktivní **1-Click Demo Launcher a 4cestný úklid sandboxu** pro okamžité spuštění testů a vyčištění prostředí.

### Podniková výzva: Manuální rekonciliace přijatých faktur
V digitálních firmách a B2B službách musí být každá přijatá faktura před úhradou položkově ověřena vůči interním databázím spotřeby a smluvním podmínkám. Při ručním zpracování naráží operátor na opakující se úzká hrdla:
1. **Příjem a třídění:** Stahování příloh z různých vláken e-mailů a kontrola formátu (PDF vs. skeny).
2. **Přepis dat:** Ruční vyčítání a přepisování čísel faktur, dat, částek, IČO a bankovních údajů (IBAN).
3. **Devizový přepočet:** Dohledávání oficiálních denních kurzů na webu České národní banky (ČNB).
4. **Finanční kontrola:** Dotazování interní databáze pro součet paušálů, variabilních položek a smluvních srážek (SLA/IVT).
5. **Deduplikace:** Ověření v evidenci, zda číslo faktury či období již nebylo zaúčtováno.
6. **Dokumentace a ticketing:** Vystavení PDF protokolu, založení složek na Google Drive a tvorba úkolů v Redmine a hlášení v Rocket.Chatu.

### Řešení: Přímé zpracování (STP) se zapojením člověka (HITL)
Navržený procesní tok provádí automatizovanou rekonciliaci (**Straight-Through Processing — STP**) při splnění stanovených tolerančních a bezpečnostních pravidel:
- Faktury, které odpovídají záznamům v PostgreSQL databázi `billing_reconciliation` v rámci **hybridního tolerančního stropu (`Δ% ≤ 2,0 %` A ZÁROVEŇ `Δ_CZK ≤ 50 000 Kč`)** a projdou aritmetickou kontrolou (`Netto + DPH == Brutto`) i zákonnou BEC kontrolou (`IBAN` / `IČO`), jsou automaticky schváleny, zaevidovány a archivovány.
- Jakékoli překročení prahu (`Δ% > 2,0 %` nebo `Δ_CZK > 50 000 Kč`), neshoda IBAN/IČO (`BEC_IBAN_MISMATCH`), duplicita, poškozený soubor (*poison-pill*), nedostupnost API ČNB či neznámý dodavatel jsou zastaveny před zápisem do účetnictví a směrovány na ruční kontrolu (**Human-in-the-Loop — HITL**) s okamžitým upozorněním v Rocket.Chatu.

---

## 2. Architektura a vizuální rozklad workflow (`F1–F6`, `84` pracovních uzlů + `14` poznámek)

```mermaid
graph TD
  T1["F1: Gmail Trigger (1 min poll)<br/>From: &lt;YOUR_GMAIL_SENDER&gt;"] --> T0["Code: Start Timer (t_start_ms)"]
  T0 --> EMPTY{"IF: Empty Email Body?"}

  EMPTY -- "Standardní e-mail" --> CL1["F1: AI: Classify Inbound Email<br/>(gpt-4.1-mini, simplify: false)"]
  CL1 --> R1{"Router: INVOICE?"}
  R1 -- "OTHER" --> EXIT_OTHER["Gmail Label + Mark Read<br/>(Výstup: OTHER / OTHER_EMAIL)"]
  R1 -- "INVOICE" --> GMSG["F1: HTTP: Get Email Metadata<br/>+ Code: Parse Gmail Message"]
  GMSG --> HPDF{"IF: Has PDF Attachment?"}
  HPDF -- "NE" --> EXIT_NOPDF["Label Missing PDF + Mark Read<br/>(Výstup: NO_PDF)"]
  HPDF -- "ANO" --> LOOP["Loop Over Items (batchSize: 1)<br/>Izolace více příloh"]

  LOOP --> DPDF["Download PDF + Extract PDF Text<br/>(onError: continueRegularOutput)"]
  DPDF --> SCAN{"IF: Scanned PDF?<br/>(is_image nebo text &lt; 40 znaků)"}
  SCAN -- "ANO (Sken/PNG)" --> OCR["OpenAI: Vision OCR<br/>(gpt-4.1-mini, mode=VISION_OCR)"]
  SCAN -- "NE (Digitální PDF)" --> PREP["F2: Code: Normalize Extracted PDF Text<br/>(&lt;document&gt; + escapeDocTag)"]
  OCR --> PREP

  EMPTY -- "Prázdný předmět/tělo" --> E_BRANCH["F1/F2: Get Empty-Body Email -> Extract PDF<br/>-> AI: Classify PDF Attachment -> Forward"]

  PREP --> AI_EXT["F2: AI: Extract Invoice Data<br/>(gpt-4.1-mini, 13 polí JSON)"]
  E_BRANCH --> AI_EXT
  AI_EXT --> PARSE_AI["F2: Code: Parse AI Response<br/>+ Validace"]
  PARSE_AI --> VALID{"IF: AI Data Valid?"}
  VALID -- "NE (Poison-Pill)" --> EXIT_AIERR["RocketChat: AI Extraction Error<br/>+ Label Unprocessed (HITL)"]

  VALID -- "ANO" --> INF_CHK["F3: Get Provider Info (Base Check)<br/>Sheets: infobase (info)"]
  INF_CHK --> SW_PROV{"Switch: Provider in Base Check"}
  SW_PROV -- "NE" --> EXIT_UNK["F6: RocketChat: Unknown Provider Alert<br/>+ Label Unprocessed (UNKNOWN_PROVIDER)"]
  SW_PROV -- "ANO" --> RD_INV["F3: Sheets: Read Invoices Registry<br/>+ Code: Smart Duplicate Evaluator (NFD)"]

  RD_INV --> SW_DUP{"Switch: Duplicate Check"}
  SW_DUP -- "DUP_INVOICE / DUP_PERIOD" --> EXIT_DUP["F6: RocketChat Alert + Label Duplicate<br/>(Výstup: DUPLICATE, bez přepisu)"]
  SW_DUP -- "NEW" --> FX_BD["F5: HTTP: Fetch ČNB FX Rate (zero-fallback)<br/>+ Postgres: Read Billing DB (PostgreSQL 18.6)"]

  FX_BD --> FX_ERR{"Chyba ČNB API?"}
  FX_ERR -- "ANO" --> EXIT_CNB["RocketChat: ČNB API Unavailable<br/>(Výstup: HITL)"]
  FX_ERR -- "NE" --> REC["F5: Code: Sum & Reconcile Categories<br/>(Net+DPH, BEC IBAN/IČO, Hybridní strop)"]

  REC --> SW_2PCT{"Switch: Discrepancy Check (2%)"}
  SW_2PCT -- "HITL (>2%, >50k Kč, BEC, bez DB)" --> EXIT_HITL["F5/F6: RocketChat Discrepancy Alert<br/>+ Label Unprocessed (Výstup: HITL)"]

  SW_2PCT -- "STP (<= 2.0% & <= 50k Kč)" --> PDF["F5: Code: Generate Audit PDF<br/>(Nativní JS %PDF-1.4 + toWinAnsi)"]
  PDF --> PIVOT["F4/F5: Create Audit Spreadsheet<br/>(2 listy: Transactions + Nativní Pivot)"]
  PIVOT --> DRV["F1: Drive Month Folder (YYYY-MM)<br/>Nahrání PDF + přesun Pivotu"]
  DRV --> RM["F6: Redmine Upload PDF + Create Subtask<br/>(&lt;YOUR_REDMINE_URL&gt;)"]
  RM --> REG["F4: Map 14 Cols -> Append to Invoices"]
  REG --> RC_OK["F6: RocketChat: STP Invoice Processed<br/>+ Provider Label + Mark Read (STP_APPROVED)"]

  subgraph Telemetry ["8. Telemetrie a uzavření smyčky"]
    direction TB
    TEL["Code: Collect Telemetry<br/>(F1-F6, T_n8n_exec_sec, Tokeny, USD)"]
    LOG["Sheets: Log Execution Telemetry<br/>(5_Execution_Logs, 24 sloupců)"]
    MORE{"IF: More Attachments in Loop?"}
    TEL --> LOG --> MORE
  end

  RC_OK --> TEL
  EXIT_HITL --> TEL
  EXIT_CNB --> TEL
  EXIT_DUP --> TEL
  EXIT_UNK --> TEL
  EXIT_AIERR --> TEL
  EXIT_NOPDF --> TEL
  EXIT_OTHER --> TEL
  MORE -. "TRUE (další příloha)" .-> LOOP
```

### Klíčové architektonické, bezpečnostní a databázové prvky

1. **Relační databáze PostgreSQL (`Postgres: Read Billing DB`, `n8n-nodes-base.postgres` v2.5):**
   - Dotazuje **PostgreSQL 18.6 (`billing_reconciliation`, `93 536` transakčních řádků pro `154` B2B dodavatelů v produkci; `10 000` syntetických řádků v demo seedu)** s využitím B-tree indexů (`idx_billing_jur_period`, `idx_billing_jur_name`, `idx_billing_contract`):
     ```sql
     SELECT row_number, record_id, contract_id, jur_name, billing_period, service_category, pricing_model, currency,
            fixed_fee::float8 AS fixed_fee, unit_type, usage_units::float8 AS usage_units, unit_rate::float8 AS unit_rate,
            variable_amount::float8 AS variable_amount, deduction_reason, deductions_amount::float8 AS deductions_amount,
            net_db_amount::float8 AS net_db_amount, tracking_audit_ref, status_snapshot
     FROM billing_reconciliation
     WHERE unaccent(LOWER(TRIM(jur_name))) = unaccent(LOWER(TRIM($1)));
     ```
   - Využívá rozšíření `unaccent()` pro porovnání názvu dodavatele bez diakritiky a přetypování `::float8`, čímž dosahuje doby odezvy databázového dotazu ve fázi F5 v rozmezí **`72–117 ms`**.
2. **Zpracování více příloh (`Loop Over Items` + výzkumná telemetrická vrstva):**
   - `Code: Parse Gmail Message` rozdělí všechny podporované přílohy (`.pdf`, `.png`, `.jpg`, `.webp`) na samostatné položky (`attachment_index: 1..N`).
   - `Loop Over Items` (`batchSize: 1`) zpracuje každou přílohu sekvenčně a izolovaně, aby nedocházelo k promíchání položek ani souběhovým kolizím při kontrole duplicit.
   - *Architektonická poznámka (diplomová telemetrie vs. produkční nasazení):* Uzly `Code: Collect Telemetry` + `Sheets: Log Execution Telemetry` (`5_Execution_Logs`) tvoří **akademickou měřicí vrstvu** přidanou výhradně pro potřeby empirického experimentu bakalářské práce ($N = 154$). Protože do tohoto uzlu ústí všech 6 výstupních větví (včetně mimocyklových větví `Non-Invoice` a `Empty Skip`), kontroluje uzel `IF: More Attachments in Loop?` výraz `Boolean($('Loop Over Items').isExecuted && ($('Loop Over Items').context?.noItemsLeft === false))`. Vzhledem k tomu, že `context.noItemsLeft` je interní vlastnost běhového jádra `SplitInBatches` (která se může v budoucích hlavních verzích n8n změnit), **v čistém produkčním provozu bez diplomového logování** stačí větev `5_Execution_Logs` a uzel `IF` vynechat (případně oddělit logování přeskočených e-mailů do samostatného uzlu) a vést návrat přímo do `Loop Over Items` / jeho nativního výstupu `done` (nebo každou přílohu izolovat přes `Execute Sub-workflow`).
3. **Multimodální Vision OCR (`IF: Scanned PDF?` -> `OpenAI: Vision OCR`):**
   - Detekuje obrázkové přílohy (`is_image === true`) nebo skenovaná PDF bez textové vrstvy (`text.trim().length < 40`) a směruje je do `OpenAI: Vision OCR` (`gpt-4.1-mini`, `mode=VISION_OCR`, `DEMO-07`).
4. **Odolnost s opakováním a karanténa (*3× Retry* -> `onError: "continueRegularOutput"`):**
   - Přechodné síťové chyby a limity (`429 Rate Limit`, timeouty) jsou nejprve automaticky opakovány (`retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 2000`) na uzlech `HTTP: Download PDF Attachment`, `OpenAI: Vision OCR` a `AI: Extract Invoice Data`. Teprve po vyčerpání 3 pokusů – nebo při poškozeném souboru či chybě 400 – předá `onError: "continueRegularOutput"` běh přes `Code: Parse AI Response` -> `IF: AI Data Valid?` (False) -> `RocketChat: AI Extraction Error` -> `Gmail: Label Unprocessed (HITL)` -> `Gmail: Mark Read (HITL)` bez nekonečného zacyklení.
5. **Anti-Injection `<document>`, zákonná BEC kontrola a hybridní strop `50 000 Kč`:**
   - Text dokladu je ošetřen funkcí `escapeDocTag()` a uzavřen do XML značek `<document>...</document>` (`jsonOutput: true`, `temperature: 0`).
   - Dle `§ 11 ZoÚ`, `§ 29 ZDPH` a principu oddělení pravomocí (*Segregation of Duties*) chybějící `IBAN`/`IČO` fakturu neblokuje, avšak neshoda vůči `infobase` (`expected_iban` / `ico`) vyvolá HITL blokaci `BEC_IBAN_MISMATCH` (`DEMO-09`) nebo `BEC_TAX_ID_MISMATCH`.
   - Hybridní finanční brána vyžaduje současné splnění **`Δ% ≤ 2,0 %` A ZÁROVEŇ `Δ_CZK ≤ 50 000 Kč`** (`HYBRID_CZK_CAP_EXCEEDED`, `DEMO-10`).

---

### Vizuální rozklad fází (`F1–F6`) a funkce jednotlivých uzlů

#### Fáze F1: Příjem pošty, AI třídění a klasifikace příloh
![F1 Příjem pošty a třídění](docs/screenshots/f1_email_intake_triage.png)

- **`Gmail Trigger`**: Každou minutu kontroluje nepřečtené zprávy v příjmové schránce `<YOUR_GMAIL_RECEIVER>` od `<YOUR_GMAIL_SENDER>`.
- **`Code: Start Timer`**: Zaznamenává přesné časové razítko `t_start_ms = Date.now()` pro měření čisté strojové doby běhu.
- **`IF: Empty Email Body?`**: Odděluje standardní zprávy od e-mailů s prázdným předmětem i tělem.
- **`AI: Classify Inbound Email` (`gpt-4.1-mini`, `simplify: false`)**: Rozpozná záměr e-mailu (`INVOICE` vs. `OTHER`) a uchovává telemetrii spotřebovaných tokenů.
- **`Router`**: Nefakturační komunikaci směruje do větve `OTHER_EMAIL` (`Gmail: Label Non-Invoice` + `Gmail: Mark Read (Non-Invoice)`) bez jakéhokoli zápisu do evidence.
- **`HTTP: Get Email Metadata` a `Code: Parse Gmail Message`**: Načte úplnou MIME strukturu e-mailu a rekurzivně rozdělí všechny přílohy `.pdf`, `.png`, `.jpg` a `.webp` na samostatné položky (`attachment_index: 1..N`).
- **`IF: Has PDF Attachment?`**: Zprávy bez přílohy odklání přes `Gmail: Label Missing PDF` a `Gmail: Mark Read (Empty Skip)` (`NO_PDF`).

##### Záložní větev: E-mail bez textu (prázdné tělo/předmět)
![Větev prázdného e-mailu](docs/screenshots/branch_empty_email_fallback.png)
- Pokud dodavatel odešle automatickou fakturu bez předmětu či textu, uzel `HTTP: Get Empty-Body Email` stáhne surovou zprávu, `Extract Empty-Body PDF Text` přečte přílohu, `AI: Classify PDF Attachment` ověří, zda jde o fakturu, a `Code: Forward to Classic Flow` sjednotí datovou strukturu pro vstup do fáze F2.

---

#### Fáze F2: Smyčka příloh, Vision OCR a strukturovaná AI extrakce
![F2 Extrakce dat z PDF](docs/screenshots/f2_pdf_ai_extraction.png)

- **`Loop Over Items` (`batchSize: 1`)**: Zpracovává každou přílohu v e-mailu s více PDF (`DEMO-08`) izolovaně, aby se data z více dokumentů nikdy nepromíchala.
- **`HTTP: Download PDF Attachment` a `Code: Decode PDF Binary`**: Stahuje binární přílohu v kódování Base64 z Gmail API a převádí ji na nativní `Buffer` (`onError: continueRegularOutput`).
- **`Extract PDF Text` a `IF: Scanned PDF?`**: Extrahuje digitální textovou vrstvu PDF; pokud jde o obrázek (`is_image === true`) nebo sken s méně než 40 znaky textu, přepíná tok na **`OpenAI: Vision OCR`** (`gpt-4.1-mini`, `mode=VISION_OCR`, `DEMO-07`).
- **`Code: Normalize Extracted PDF Text`**: Ošetřuje nedůvěryhodný text funkcí `escapeDocTag()` a uzavírá jej do oddělovače `<document>...</document>` proti prompt injection.
- **`AI: Extract Invoice Data` (`gpt-4.1-mini`)**: Převádí text faktury do 13položkového JSON objektu (`jur_name`, `supplier_ico`, `invoice_number`, `amount`, `currency`, `tax_amount`, `net_amount`, `billing_period`, `issue_date`, `due_date`, `bank_account_iban`, `discount_or_promo`, `description`).
- **`Code: Parse AI Response` a `IF: AI Data Valid?`**: Parsuje JSON, čistí formátování čísel (`toNum()`), kontroluje povinná pole a poškozené vstupy odklání do **`RocketChat: AI Extraction Error`** (`AI_EXTRACTION_INVALID`).

---

#### Fáze F3: Ověření dodavatele a 2stupňová NFD deduplikace
![F3 Ověření dodavatele a kontrola duplicit](docs/screenshots/f3_supplier_dedup_gate.png)

- **`Get Provider Info (Base Check)`**: Ověřuje přesný název dodavatele `jur_name` v kmenovém registru `infobase` (list `info`).
- **`Switch: Provider in Base Check`**: Neregistrovaný subjekt okamžitě zastaví, odešle `@here` alert (`RocketChat: Unknown Provider Alert`), označí zprávu štítkem `Unprocessed` a zablokuje účetní zápisy (`UNKNOWN_PROVIDER`).
- **`Sheets: Read Invoices Registry`**: Načte dosavadní záznamy faktur z provozního registru `Invoices`.
- **`Code: Smart Duplicate Evaluator`**: Vynucuje přísný **zákaz tichého přepisu** s normalizací české diakritiky (`NFD`) a českých i anglických názvů měsíců ve dvou průchodech:
  1. *1. průchod (Normalizovaný dodavatel + číslo faktury):* Odhalí přesnou shodu dvojice `(supplier_norm + invoice_number_norm)` (`DUP_INVOICE`), takže různí dodavatelé se stejným číslem faktury se navzájem nezablokují.
  2. *2. průchod (Dodavatel + Období):* Převede formáty období („September 2026“, „září 2026“, „09/2026“, „2026-09“) na `YYYY-MM` a zachytí duplicitní fakturaci za totéž období (`DUP_PERIOD`).
- **`Switch: Duplicate Check`**: Nové doklady (`NEW`) pouští do rekonciliace F5, zatímco kolize vyvolají hlášení v Rocket.Chatu a bezpečně ukončí běh (`DUPLICATE`).

---

#### Fáze F4 a F5: Kurz ČNB bez fallbacku, PostgreSQL rekonciliace, nativní `%PDF-1.4` a Audit Pivot
![F4/F5 Rekonciliace s billingem a tvorba reportů](docs/screenshots/f4_f5_cnb_reconcile_pdf_pivot.png)

- **`HTTP: Fetch ČNB FX Rate`**: Dotazuje oficiální REST API ČNB (`api.cnb.cz`) k datu vystavení `issue_date` (§ 24c–24d ZoÚ) s přesností na 6 desetinných míst a kontrolou stáří kurzu (`0 <= fxAgeDays <= 7`, nulový statický fallback). Při výpadku API (`onError: continueErrorOutput`) směruje doklad přes **`RocketChat: ČNB API Unavailable`** do HITL.
- **`Postgres: Read Billing DB` (`n8n-nodes-base.postgres` v2.5)**: Spouští B-tree indexovaný SQL dotaz bez ohledu na diakritiku (`unaccent(LOWER(TRIM(jur_name)))`) do **PostgreSQL 18.6** (`billing_reconciliation`, odezva `72–117 ms`) s explicitním přetypováním `::float8`.
- **`Code: Sum & Reconcile Categories`**: Sčítá očekávané položky (`fixed_fee` + `variable_amount` - `deductions_amount`), kontroluje aritmetiku `net_amount + tax_amount = amount` (`NET_VAT_ARITHMETIC_MISMATCH`), provádí zákonnou mismatch-only kontrolu `IBAN`/`IČO` (`BEC_IBAN_MISMATCH` / `BEC_TAX_ID_MISMATCH`) a vyhodnocuje hybridní toleranci **`Δ% ≤ 2,0 %` A ZÁROVEŇ `Δ_CZK ≤ 50 000 Kč`**.
- **`Code: Generate Audit PDF` (`%PDF-1.4`)**: Pro faktury schválené v režimu STP vygeneruje v čistém JavaScriptu nativní A4 auditní protokol s ASCII-bezpečnou transliterací české diakritiky `toWinAnsi()` bez externích renderovacích závislostí (viz [`sample_reconciliation_report.png`](docs/screenshots/sample_reconciliation_report.png)).
- **`Create Audit Spreadsheet (2 Sheets)` a `HTTP: Create Native Pivot Table`**: Vytvoří dvoulistý auditní sešit Google Sheets (`Transactions` + nativní kontingenční tabulka `Pivot` s kartou `J1:K8` přes `batchUpdate` API).

---

#### Fáze F1 (Archivace): Automatická správa složek na Google Drive
![F1 Archivace na Google Drive](docs/screenshots/f1_drive_archival.png)

- **`Code: Prepare Drive Params` a `Drive: Search Month Folder`**: Ověří existenci měsíční podsložky `YYYY-MM` v kořenovém adresáři dodavatele (`FolderID` z `infobase`).
- **`IF: Month Folder Exists?` a `Drive: Create Month Folder`**: Dynamicky založí chybějící složku a sjednotí její ID v `Code: Resolve Month Folder`.
- **`Drive: Upload Reconciliation PDF`, `Drive: Upload Original Invoice PDF` a `Drive: Move Audit Sheet to Month`**: Archivuje oba PDF dokumenty a přesune dvoulistou tabulku Audit Pivot do příslušné měsíční složky (pouze u větve `STP`).

---

#### Fáze F6: Redmine podúkol, účetní evidence, Rocket.Chat a globální telemetrie
![F6 Redmine, účetní evidence a Rocket.Chat](docs/screenshots/f6_redmine_rocketchat.png)

- **`Redmine: Upload PDF` a `Redmine: Create Subtask`**: Nahraje originální PDF přes `/uploads.json` a založí podúkol pod nadřazeným tiketem dodavatele s přímými odkazy na Drive, Pivot a e-mail.
- **`Code: Map Invoices Row (14 Cols)` a `Sheets: Append Row to Invoices`**: Namapuje a zapíše 14 evidenčních sloupců (`A..N`) do registru `Invoices` (výhradně u větve `STP`).
- **`RocketChat: STP Invoice Processed`**: Odešle potvrzení o zpracování s číslem faktury, částkou, kurzem ČNB, odkazy na Drive/Redmine a označením odpovědného manažera.
- **`Code: Collect Telemetry` a `Sheets: Log Execution Telemetry`**: Zaznamenává čistou dobu běhu `T_n8n_exec_sec` (bez režie zápisu logu), časy fází `F1–F6`, spotřebu tokenů OpenAI, režim extrakce (`TEXT_LAYER` / `VISION_OCR`) a náklady v USD do 24sloupcového listu `5_Execution_Logs`.
- **`IF: More Attachments in Loop?`, `Error Trigger` a `RocketChat: Global Error Alert`**: Uzavírá smyčku více příloh a zajišťuje okamžité hlášení `[ERR] AP Automation Alert` při jakékoli neočekávané chybě běhu.

---

#### Větve výjimek a bezpečnostní brány (HITL, BEC podvod, hybridní strop, duplicity a neznámí dodavatelé)
![Větve výjimek a HITL](docs/screenshots/branch_hitl_gates.png)

- **Odchylka `> 2,0 %` nebo `> 50 000 Kč` (`HITL` / `DEMO-04`, `DEMO-10`)**: Zastaví zápis do účetnictví při neuznaných srážkách SLA/IVT, chybných sazbách či velkých absolutních rozdílech a odešle detailní alert do Rocket.Chatu.
- **BEC podvod / podvržený IBAN nebo IČO (`BEC_IBAN_MISMATCH` / `DEMO-09`)**: Zablokuje fakturu při neshodě `IBAN` či `IČO` oproti `infobase` při zachování oddělení pravomocí.
- **Ochrana před duplicitami (`DUPLICATE` / `DEMO-05`)**: Zastaví duplicitní číslo faktury nebo období (`DUP_INVOICE` / `DUP_PERIOD`) bez přepisu existujících záznamů.
- **Neznámý dodavatel (`UNKNOWN_PROVIDER` / `DEMO-06`)**: Zablokuje neregistrované subjekty a okamžitě upozorní tým přes `@here`.

---

#### Ovládání Demo Sandboxu (`DEMO-01` – `DEMO-10`) a 4cestný úklid
![Ovládání demonstračního sandboxu](docs/screenshots/demo_launcher_controls.png)

- **`Demo Launcher Form`**: Na adrese `/form/demo-scenario-launcher` umožňuje spustit scénáře `DEMO-01` až `DEMO-10` jednotlivě nebo dávkově (`ALL 10 Scenarios`) jedním kliknutím.
- **`🧹 CLEANUP SANDBOX`**: Paralelní 4cestný úklid automaticky vymaže testovací řádky v Google Sheets (`Invoices`, `5_Execution_Logs`), podúkoly v Redmine, měsíční složky na Google Drive, testovací zprávy v Rocket.Chatu a e-maily v Gmailu.

---

### Matice 10 testovacích scénářů (`DEMO-01` – `DEMO-10`, ukázkové soubory v balíčku)

| ID scénáře | Dodavatel (`jur_name`) | Vzorový soubor v `sample_invoices/` | Režim extrakce a výstupní stav | Popis a očekávané chování systému |
|---|---|---|---|---|
| **`DEMO-01`** | `Nordic Cloud & Proxy GmbH` | `DEMO-01_STP_EUR.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP EUR:** PDF `14 650,00 EUR` vs. DB `14 520,00 EUR` (`Δ = 0,89 % ≤ 2,0 %`, `Δ_CZK ≤ 50 000 Kč`). Zápis do `Invoices`, `%PDF-1.4` protokol, archivace na Drive a podúkol v Redmine. |
| **`DEMO-02`** | `Aura Cloud Compute Inc.` | `DEMO-02_STP_USD.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP USD:** PDF `32 195,50 USD` vs. DB `32 825,32 USD` (`Δ = 1,96 % ≤ 2,0 %`, `Δ_CZK = 13 695,44 Kč ≤ 50 000 Kč`). Přepočet historickým kurzem ČNB a STP schválení. |
| **`DEMO-03`** | `Vortex Media Solutions s.r.o.` | `DEMO-03_STP_CZK.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP CZK (tuzemská faktura s 21% DPH):** Netto `8 954 850,38 CZK` + DPH `1 880 518,58 CZK` = Brutto `10 835 368,96 CZK` vs. DB `8 954 850,38 CZK` (`Δ = 0,00 %`, kurz ČNB = `1,0`). Ověřuje kontrolu `Net + VAT == Total`. |
| **`DEMO-04`** | `Hyperion Digital Services B.V.` | `DEMO-04_HITL_Discrepancy_EUR.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`PCT_TOLERANCE_EXCEEDED`) | **HITL odchylka `> 2,0 %`:** PDF `52 500,00 EUR` vs. DB `48 821,14 EUR` (`Δ = 7,01 % > 2,0 %` kvůli nezapočteným srážkám SLA/IVT). Zápis do `Invoices` zastaven; odeslán alert do Rocket.Chatu. |
| **`DEMO-05`** | `PulseMedia Distribution s.r.o.` | `DEMO-05A_Initial_PulseMedia_EUR.pdf` + `DEMO-05_Period_Conflict_EUR.pdf` | `TEXT_LAYER` / `HITL_DUPLICATE_CONFLICT` (`DUP_PERIOD`) | **HITL duplicita / kolize období:** První faktura zaeviduje období `2026-09`, druhá faktura téhož dodavatele za `2026-09` je zablokována ve 2. stupni `Code: Smart Duplicate Evaluator`. |
| **`DEMO-06`** | `Shadow Affiliate Network LLC` | `DEMO-06_Unknown_Provider_USD.pdf` | `TEXT_LAYER` / `HITL_UNKNOWN_PROVIDER` | **HITL neznámý dodavatel:** Neregistrovaný subjekt (`9 500,00 USD`) chybí v `infobase`. Zastaveno v bráně F3 s `@here` alertem. |
| **`DEMO-07`** | `Alpine Hosting & Proxy GmbH` | `DEMO-07_Vision_OCR_Scan_EUR.png` | `VISION_OCR` / `STP_APPROVED` | **Obrázkový sken faktury (`VISION_OCR` PNG):** Rastrový `.png` obrázek (`13 456,20 EUR` vs. DB `13 247,20 EUR`, `Δ = 1,55 % ≤ 2,0 %`) směrovaný přes `IF: Scanned PDF?` -> `OpenAI: Vision OCR` (`gpt-4.1-mini`). |
| **`DEMO-08`** | `EchoMetrics Attribution Ltd.` + `Kinetix Ad Exchange OÜ` | `DEMO-08A_Multi_EchoMetrics_EUR.pdf` + `DEMO-08B_Multi_Kinetix_EUR.pdf` | `TEXT_LAYER` / `2× STP_APPROVED` | **E-mail se 2 PDF přílohami:** Rozděleno v `Code: Parse Gmail Message` a sekvenčně zpracováno přes `Loop Over Items` (`batchSize: 1`) + `IF: More Attachments in Loop?`. |
| **`DEMO-09`** | `Alpine Hosting & Proxy GmbH` | `DEMO-09_BEC_IBAN_Mismatch_EUR.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`BEC_IBAN_MISMATCH`) | **BEC podvod / změna IBANu:** Platný dodavatel i částka (`13 456,20 EUR`, `Δ = 1,55 % ≤ 2,0 %`), ale podvržený IBAN `DE89370400440532099999` ≠ `infobase.expected_iban` `DE89370400443235564624`. |
| **`DEMO-10`** | `Vortex Media Solutions s.r.o.` | `DEMO-10_Hybrid_Cap_50k_CZK.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`HYBRID_CZK_CAP_EXCEEDED`) | **Hybridní strop `> 50 000 Kč`:** Faktura Netto `9 118 992,24 CZK` vs. DB `8 954 850,38 CZK`, kde relativní odchylka je `Δ% = 1,80 % ≤ 2,0 %`, ale absolutní rozdíl `Δ_CZK = 164 141,86 Kč > 50 000 Kč`. |

---

## 3. Nastavení a postup testování krok za krokem

### Krok 1: Příprava PostgreSQL databáze `billing_reconciliation` a tabulek Google Sheets
1. **PostgreSQL `billing_reconciliation` (`Postgres: Read Billing DB`):**
   - Spusťte DDL skript a naimportujte [`sheets_templates/billing_reconciliation_demo_seed.csv`](sheets_templates/billing_reconciliation_demo_seed.csv) do databáze PostgreSQL 18.6 s rozšířením `CREATE EXTENSION IF NOT EXISTS unaccent;` (viz [`sheets_templates/README.md`](sheets_templates/README.md)).
2. **Provozní registry Google Sheets (`infobase`, `Invoices`, `5_Execution_Logs`):**
   - Naimportujte CSV šablony ze složky [`sheets_templates/`](sheets_templates/README.md):
     - `infobase_demo_template.csv` -> list `info` (8 registrovaných demo dodavatelů včetně sloupců `ico` a `expected_iban`; `Shadow Affiliate Network LLC` je záměrně vynechán pro `DEMO-06`).
     - `invoices_registry_template.csv` -> list `Sheet1` (14 českých účetních sloupců `A..N`).
     - `execution_logs_telemetry_template.csv` -> list `5_Execution_Logs` (24 telemetrických sloupců `A..X`).

### Krok 2: Import workflow a nastavení přihlašovacích údajů / zástupných symbolů
Naimportujte [`workflow/demo_ap_automation_sanitized.json`](workflow/demo_ap_automation_sanitized.json) do své instance n8n a nahraďte zástupné symboly vlastními pověřeními a ID:

| Zástupný symbol | Cílové uzly / Umístění | Účel |
|---|---|---|
| `<YOUR_POSTGRES_CREDENTIAL_ID>` | `Postgres: Read Billing DB` | Připojení k PostgreSQL 18.6 (`billing_reconciliation`) |
| `<YOUR_GMAIL_CREDENTIAL_ID>` | Všechny uzly Gmail a `HTTP` Gmail OAuth2 | Čtení příchozích faktur a odesílání demo e-mailů |
| `<YOUR_SHEETS_CREDENTIAL_ID>` | Všechny uzly Google Sheets a `HTTP: Create Native Pivot Table` | Čtení a zápis do `infobase`, `Invoices`, `5_Execution_Logs` a Audit Pivotu |
| `<YOUR_DRIVE_CREDENTIAL_ID>` | Všechny uzly Google Drive | Tvorba měsíčních složek a archivace PDF/Pivotu |
| `<YOUR_OPENAI_CREDENTIAL_ID>` | `AI: Classify Inbound Email`, `AI: Classify PDF Attachment`, `AI: Extract Invoice Data`, `OpenAI: Vision OCR` | Klasifikace, strukturovaná extrakce a Vision OCR (`gpt-4.1-mini`) |
| `<YOUR_REDMINE_CREDENTIAL_ID>` | Všechny HTTP uzly Redmine | Nahrání PDF, tvorba podúkolů a úklid |
| `<YOUR_ROCKETCHAT_CREDENTIAL_ID>` | Všechny HTTP uzly Rocket.Chat | Notifikace STP/HITL/BEC/Error a úklid |
| `<YOUR_GMAIL_SENDER>` / `<YOUR_GMAIL_RECEIVER>` | `Gmail Trigger`, `Build MIME Email`, `List Demo Emails` | Testovací odesílací a přijímací schránka |
| `<YOUR_INFOBASE_SHEET_ID>` | `Get Provider Info (Base Check)`, `Sheets: Get Provider Info (*)` | ID tabulky kmenového registru dodavatelů |
| `<YOUR_INVOICES_SHEET_ID>` | `Sheets: Read Invoices Registry`, `Sheets: Append Row to Invoices`, `Clear Invoices_DEMO` | ID provozní evidence faktur |
| `<YOUR_TELEMETRY_SHEET_ID>` | `Sheets: Log Execution Telemetry`, `Clear Telemetry_DEMO` | ID telemetrického sešitu |
| `<YOUR_REDMINE_URL>`, `<YOUR_REDMINE_PROJECT_ID>` | `Code: Prepare Redmine Payload`, `Redmine: Upload PDF`, `Redmine: Create Subtask` | URL instance Redmine a ID projektů/tiketů |
| `<YOUR_ROCKETCHAT_URL>`, `<YOUR_ROCKETCHAT_ROOM_ID>` | Všechny notifikační uzly `RocketChat: *` | URL instance Rocket.Chat a ID kanálu |
| `<YOUR_N8N_HOST>` | `Note: Demo Controls` a URL formuláře `Demo Launcher Form` | Veřejná/lokální adresa pro 1-Click Demo Launcher |

> [!IMPORTANT]
> **Nastavení globálního `Error Workflow` po importu:** Protože n8n při importu JSON přidělí workflow nové ID, otevřete **Workflow Settings (`...` -> Settings) -> Error Workflow** a vyberte toto naimportované workflow (nebo dedikovaný Error Workflow). Bez tohoto propojení se sebereferenční větev `Error Trigger -> RocketChat: Global Error Alert` při neočekávaném pádu nespustí.

### Krok 3: Spuštění testů a reset sandboxu
1. Aktivujte workflow v n8n (`Active = true`).
2. **Varianta A — 1-Click Demo Launcher:** Otevřete `https://<YOUR_N8N_HOST>/form/demo-scenario-launcher` a spusťte scénáře `DEMO-01` až `DEMO-10` (nebo `ALL 10 Scenarios`; vyčkejte cca 1 min na průchod `Gmail Triggeru`; `DEMO-05` spouštějte po dokončení `DEMO-01`).
3. **Varianta B — Ruční odeslání e-mailů:** Odešlete vzorové soubory ze složky [`sample_invoices/`](sample_invoices/README_EMAILS.md) z adresy `<YOUR_GMAIL_SENDER>` na `<YOUR_GMAIL_RECEIVER>`.
4. **Reset sandboxu (`🧹 CLEANUP SANDBOX`):** Zvolte `🧹 CLEANUP SANDBOX` ve formuláři Demo Launcher (nebo klikněte na `Execute` u `When clicking Execute`) pro automatické vyčištění všech testovacích dat v Google Sheets, Redmine, Google Drive, Rocket.Chatu a Gmailu.

#### Ověřené výstupní artefakty
- **Auditní rekonciliační protokol (`%PDF-1.4`):** Automaticky generovaný pro každou STP fakturu s rozpadem položek, kurzem ČNB a ASCII-bezpečnou transliterací české diakritiky `toWinAnsi()` (standardní Type1 Helvetica bez vkládání externích TTF písem; viz [`docs/sample_reconciliation_report.pdf`](docs/sample_reconciliation_report.pdf)):  
  ![Ukázka rekonciliačního protokolu](docs/screenshots/sample_reconciliation_report.png)
- **Schéma PostgreSQL `billing_reconciliation` a ukázkové záznamy:** Indexovaná relační tabulka pro `93 536` řádků napříč `154` B2B dodavateli (odezva `72–117 ms`):  
  ![Schéma PostgreSQL billing_reconciliation](docs/screenshots/sheet_billing_reconciliation.png)
- **Vzorová vstupní faktura (`DEMO-01`):** Syntetické PDF zpracované automatizovaným tokem (viz [`sample_invoices/DEMO-01_STP_EUR.pdf`](sample_invoices/DEMO-01_STP_EUR.pdf)):  
  ![Ukázka vstupní faktury](docs/screenshots/sample_invoice_demo01.png)

---

## 4. Klíčové architektonické principy

1. **Deterministická finanční verifikace:** LLM zajišťuje nestrukturovanou extrakci textu a Vision OCR (`F2`), zatímco deterministické kódové uzly provádějí normalizaci měn, kontrolu `Net + VAT == Total`, ověření `IBAN`/`IČO`, výpočet hybridní tolerance (`Δ% ≤ 2,0 %` A ZÁROVEŇ `Δ_CZK ≤ 50 000 Kč`) a 2stupňovou NFD deduplikaci.
2. **Rychlá relační rekonciliace:** B-tree indexované SQL dotazy (`unaccent`, `::float8`) nad PostgreSQL 18.6 udržují odezvu databáze v rozmezí `72–117 ms` i při `93 536+` řádcích, zatímco lehké tabulky Google Sheets (`infobase`, `Invoices`, `5_Execution_Logs`) zachovávají okamžitý přehled pro finanční tým.
3. **Soulad s účetní legislativou:** Přepočty cizích měn se řídí denním kurzem ČNB (§ 24c–24d zákona č. 563/1991 Sb., o účetnictví) k datu vystavení bez jakýchkoli statických náhradních kurzů.
4. **Nativní generování PDF v kódu:** Tvorba protokolů `%PDF-1.4` přímo v JavaScriptu (`toWinAnsi()`) nevyžaduje externí renderovací server ani headless prohlížeč.
5. **Hloubková ochrana a karanténa:** Oddělovače `<document>` s funkcí `escapeDocTag()`, karanténa poškozených souborů (`onError: continueRegularOutput`) a globální `Error Trigger` zaručují provoz bez tichých pádů a zacyklení.
6. **Škálování pro ostrý provoz s více e-maily za minutu (`Parent Gmail Trigger -> Execute Sub-workflow`):** Tento jednosouborový replikační balíček je navržen pro snadný 1-click import a předpokládá **nejvýše 1 příchozí e-mail na jeden minutový cyklus `Gmail Triggeru`** (navazující uzly po agregacích v PostgreSQL/Sheets používají `.first()`, aby se nepřerušil řetězec `pairedItem`, a větev `5_Execution_Logs` spojuje všech 6 výstupních cest). V **reálném produkčním provozu** s možným souběhem více faktur v jedné minutě je standardním řešením nadřazený 2uzlový workflow (`Gmail Trigger` -> `Execute Workflow` v sekvenčním režimu *Run Once for Each Item* se zapnutým *Wait For Sub-workflow Completion* a přejmenovaným spouštěčem `When Executed by Another Workflow` na `Gmail Trigger` v podřízeném toku), vyjmutí akademické telemetrické vrstvy `5_Execution_Logs` a migrace `Invoices`/`infobase` do PostgreSQL s `UNIQUE` omezeními. Každý e-mail pak běží v izolovaném 1-e-mailovém běhu bez přepisování `.first()`, bez souběhových kolizí TOCTOU a s čistým uzavřením smyčky přes výstup `done`.
