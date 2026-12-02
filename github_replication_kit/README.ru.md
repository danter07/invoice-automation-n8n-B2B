[English](README.md) | [Čeština](README.cs.md) | [Русский](README.ru.md)

# Автоматизация сверки счетов (Accounts Payable) в n8n (PostgreSQL + OpenAI)

> **Открытая продакшн-архитектура и интерактивная песочница для тестирования**  
> **Автор:** Даниил Терехов (Daniil Tieriekhov)  

---

## 1. Обзор проекта и решаемая бизнес-задача

### Что это за проект?
Этот репозиторий представляет собой open-source прототип и интерактивную песочницу, демонстрирующую сквозную автоматизацию обработки и финансовой сверки входящих счетов поставщиков (Accounts Payable — AP) на базе low-code платформы **n8n**, **OpenAI (`gpt-4.1-mini`, структурированное извлечение и Vision OCR)**, реляционной базы данных **PostgreSQL 18.6 (`billing_reconciliation`)** и интегрированных сервисов Google Workspace, Redmine и Rocket.Chat.

Состав комплекта:
- Защищённая **98-элементная базовая архитектура n8n (`84` рабочих узла + `14` многоязычных заметок)**, дополненная **25 узлами интерактивного Demo Launcher и 4-сторонней очистки песочницы (итого `123` элемента)**, которая охватывает приём почты, цикл мульти-вложений, мультимодальный Vision OCR, извлечение с защитой `<document>`, 2-ступенчатую NFD-дедупликацию, загрузку курсов ЧНБ, B-tree индексированную сверку в PostgreSQL (`93 536` строк по `154` B2B-провайдерам в продакшне), нативную генерацию PDF-протокола `%PDF-1.4`, архивацию в Google Drive/Sheets, тикетинг в Redmine и уведомления в Rocket.Chat.
- **10 тестовых сценариев счетов (`DEMO-01` – `DEMO-10`)** в [`sample_invoices/`](sample_invoices/README_EMAILS.md) для проверки сквозного автопроведения (EUR/USD/CZK), расхождения (`> 2,0 %`), конфликта периода, неизвестного поставщика, PNG-скана через Vision OCR (`VISION_OCR`), письма с 2 PDF-вложениями, подмены IBAN (`BEC_IBAN_MISMATCH`) и гибридного потолка `50 000 Kč` (`HYBRID_CZK_CAP_EXCEEDED`).
- **Шаблоны для PostgreSQL и Google Sheets** в [`sheets_templates/`](sheets_templates/README.md) для быстрого развёртывания.
- Интерактивный **1-Click Demo Launcher и 4-сторонняя очистка** для запуска всех 10 сценариев и сброса среды за секунды.

### Бизнес-проблема: ручная сверка счетов
В B2B-компаниях входящие счета от поставщиков перед оплатой должны сверяться с внутренними данными биллинга и условиями договоров. При ручной обработке оператор сталкивается с рутинным узким горлышком:
1. **Приём и сортировка:** скачивание вложений из писем и проверка формата (PDF или скан).
2. **Ввод данных:** ручное чтение и перенос номеров счетов, дат, сумм, налоговых ID и банковских реквизитов (IBAN).
3. **Валютный пересчёт:** поиск официальных курсов на сайте центрального банка (ČNB).
4. **Сверка с биллингом:** выгрузка и агрегация фиксированных сборов, переменных объёмов и штрафов (SLA/IVT) в БД.
5. **Проверка дублей:** поиск в учётной таблице, чтобы не оплатить один счёт или период повторно.
6. **Документация и тикеты:** создание PDF-отчётов, раскладка по папкам Google Drive, создание подзадач в Redmine и отбивка в Rocket.Chat.

### Решение: Straight-Through Processing (STP) с контуром Human-in-the-Loop (HITL)
Конвейер автоматически проводит счета (**Straight-Through Processing — STP**) при выполнении финансовых и защитных проверок:
- Счета, совпадающие с базой PostgreSQL `billing_reconciliation` в пределах **гибридного порога (`Δ% ≤ 2,0 %` И `Δ_CZK ≤ 50 000 Kč`)** и прошедшие арифметическую (`Netto + НДС == Brutto`) и BEC-проверку (`IBAN` / `IČO`), автоматически утверждаются, записываются в учёт и архивируются.
- Любые превышения порога (`Δ% > 2,0 %` или `Δ_CZK > 50 000 Kč`), несовпадение IBAN/IČO (`BEC_IBAN_MISMATCH`), дубликаты, битые файлы (*poison-pill*), недоступность API ЧНБ или счета от незарегистрированных поставщиков останавливаются до записи в бухучёт и передаются оператору (**Human-in-the-Loop — HITL**) с уведомлением в Rocket.Chat.

---

## 2. Архитектура и визуальный разбор workflow (`F1–F6`, `84` рабочих узла + `14` заметок)

```mermaid
graph TD
  T1["F1: Gmail Trigger (опрос 1 мин)<br/>От: &lt;YOUR_GMAIL_SENDER&gt;"] --> T0["Code: Start Timer (t_start_ms)"]
  T0 --> EMPTY{"IF: Empty Email Body?"}

  EMPTY -- "Обычное письмо" --> CL1["F1: AI: Classify Inbound Email<br/>(gpt-4.1-mini, simplify: false)"]
  CL1 --> R1{"Router: INVOICE?"}
  R1 -- "OTHER" --> EXIT_OTHER["Gmail Label + Mark Read<br/>(Выход: OTHER / OTHER_EMAIL)"]
  R1 -- "INVOICE" --> GMSG["F1: HTTP: Get Email Metadata<br/>+ Code: Parse Gmail Message"]
  GMSG --> HPDF{"IF: Has PDF Attachment?"}
  HPDF -- "НЕТ" --> EXIT_NOPDF["Label Missing PDF + Mark Read<br/>(Выход: NO_PDF)"]
  HPDF -- "ДА" --> LOOP["Loop Over Items (batchSize: 1)<br/>Изоляция мульти-вложений"]

  LOOP --> DPDF["Download PDF + Extract PDF Text<br/>(onError: continueRegularOutput)"]
  DPDF --> SCAN{"IF: Scanned PDF?<br/>(is_image или text &lt; 40 симв.)"}
  SCAN -- "ДА (Скан/PNG)" --> OCR["OpenAI: Vision OCR<br/>(gpt-4.1-mini, mode=VISION_OCR)"]
  SCAN -- "НЕТ (Цифровой PDF)" --> PREP["F2: Code: Normalize Extracted PDF Text<br/>(&lt;document&gt; + escapeDocTag)"]
  OCR --> PREP

  EMPTY -- "Пустое письмо" --> E_BRANCH["F1/F2: Get Empty-Body Email -> Extract PDF<br/>-> AI: Classify PDF Attachment -> Forward"]

  PREP --> AI_EXT["F2: AI: Extract Invoice Data<br/>(gpt-4.1-mini, 13 полей JSON)"]
  E_BRANCH --> AI_EXT
  AI_EXT --> PARSE_AI["F2: Code: Parse AI Response<br/>+ Валидация"]
  PARSE_AI --> VALID{"IF: AI Data Valid?"}
  VALID -- "НЕТ (Poison-Pill)" --> EXIT_AIERR["RocketChat: AI Extraction Error<br/>+ Label Unprocessed (HITL)"]

  VALID -- "ДА" --> INF_CHK["F3: Get Provider Info (Base Check)<br/>Sheets: infobase (info)"]
  INF_CHK --> SW_PROV{"Switch: Provider in Base Check"}
  SW_PROV -- "НЕТ" --> EXIT_UNK["F6: RocketChat: Unknown Provider Alert<br/>+ Label Unprocessed (UNKNOWN_PROVIDER)"]
  SW_PROV -- "ДА" --> RD_INV["F3: Sheets: Read Invoices Registry<br/>+ Code: Smart Duplicate Evaluator (NFD)"]

  RD_INV --> SW_DUP{"Switch: Duplicate Check"}
  SW_DUP -- "DUP_INVOICE / DUP_PERIOD" --> EXIT_DUP["F6: RocketChat Alert + Label Duplicate<br/>(Выход: DUPLICATE, без перезаписи)"]
  SW_DUP -- "NEW" --> FX_BD["F5: HTTP: Fetch ČNB FX Rate (zero-fallback)<br/>+ Postgres: Read Billing DB (PostgreSQL 18.6)"]

  FX_BD --> FX_ERR{"Ошибка API ЧНБ?"}
  FX_ERR -- "ДА" --> EXIT_CNB["RocketChat: ČNB API Unavailable<br/>(Выход: HITL)"]
  FX_ERR -- "НЕТ" --> REC["F5: Code: Sum & Reconcile Categories<br/>(Net+НДС, BEC IBAN/IČO, Гибридный порог)"]

  REC --> SW_2PCT{"Switch: Discrepancy Check (2%)"}
  SW_2PCT -- "HITL (>2%, >50k Kč, BEC, нет БД)" --> EXIT_HITL["F5/F6: RocketChat Discrepancy Alert<br/>+ Label Unprocessed (Выход: HITL)"]

  SW_2PCT -- "STP (<= 2.0% & <= 50k Kč)" --> PDF["F5: Code: Generate Audit PDF<br/>(Нативный JS %PDF-1.4 + toWinAnsi)"]
  PDF --> PIVOT["F4/F5: Create Audit Spreadsheet<br/>(2 листа: Transactions + Нативный Pivot)"]
  PIVOT --> DRV["F1: Drive Month Folder (YYYY-MM)<br/>Загрузка PDF + перенос Pivot"]
  DRV --> RM["F6: Redmine Upload PDF + Create Subtask<br/>(&lt;YOUR_REDMINE_URL&gt;)"]
  RM --> REG["F4: Map 14 Cols -> Append to Invoices"]
  REG --> RC_OK["F6: RocketChat: STP Invoice Processed<br/>+ Provider Label + Mark Read (STP_APPROVED)"]

  subgraph Telemetry ["8. Телеметрия и завершение цикла"]
    direction TB
    TEL["Code: Collect Telemetry<br/>(F1-F6, T_n8n_exec_sec, Токены, USD)"]
    LOG["Sheets: Log Execution Telemetry<br/>(5_Execution_Logs, 24 столбца)"]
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
  MORE -. "TRUE (след. вложение)" .-> LOOP
```

### Ключевые архитектурные, защитные и БД-механизмы

1. **Реляционная БД PostgreSQL (`Postgres: Read Billing DB`, `n8n-nodes-base.postgres` v2.5):**
   - Выполняет B-tree индексированный SQL-запрос к **PostgreSQL 18.6 (`billing_reconciliation`, `93 536` строк по `154` B2B-провайдерам в продакшне; `10 000` синтетических строк в демо-сиде)**:
     ```sql
     SELECT row_number, record_id, contract_id, jur_name, billing_period, service_category, pricing_model, currency,
            fixed_fee::float8 AS fixed_fee, unit_type, usage_units::float8 AS usage_units, unit_rate::float8 AS unit_rate,
            variable_amount::float8 AS variable_amount, deduction_reason, deductions_amount::float8 AS deductions_amount,
            net_db_amount::float8 AS net_db_amount, tracking_audit_ref, status_snapshot
     FROM billing_reconciliation
     WHERE unaccent(LOWER(TRIM(jur_name))) = unaccent(LOWER(TRIM($1)));
     ```
   - Использует расширение `unaccent()` для сопоставления без учёта диакритики и приведение типов `::float8`, обеспечивая время отклика БД в фазе F5 **`72–117 мс`**.
2. **Обработка мульти-вложений (`Loop Over Items` + исследовательский слой телеметрии):**
   - `Code: Parse Gmail Message` разделяет все поддерживаемые вложения (`.pdf`, `.png`, `.jpg`, `.webp`) на отдельные элементы (`attachment_index: 1..N`).
   - `Loop Over Items` (`batchSize: 1`) обрабатывает каждое вложение последовательно и изолированно, исключая смешивание контекста и гонки при проверке дубликатов.
   - *Архитектурное примечание (дипломная телеметрия vs. чистый продакшн):* Узлы `Code: Collect Telemetry` + `Sheets: Log Execution Telemetry` (`5_Execution_Logs`) образуют **исследовательский слой замеров**, добавленный специально для эмпирического эксперимента в рамках дипломной работы автора (`N = 154`) для фиксации таймингов и токенов по всем 6 выходным веткам (включая внецикловые `Non-Invoice` и `Empty Skip`). Поскольку туда сходятся все ветки, узел `IF: More Attachments in Loop?` проверяет `Boolean($('Loop Over Items').isExecuted && ($('Loop Over Items').context?.noItemsLeft === false))`. Так как `context.noItemsLeft` — внутреннее свойство ядра `SplitInBatches` (которое может измениться в будущих мажорных версиях n8n), **в чистом продакшне без дипломных замеров** ветку `5_Execution_Logs` и этот узел `IF` можно убрать (или вынести логирование пропущенных писем в отдельный узел) и возвращать поток напрямую в `Loop Over Items` / его нативный выход `done` (либо изолировать каждое вложение через `Execute Sub-workflow`).
3. **Мультимодальный Vision OCR (`IF: Scanned PDF?` -> `OpenAI: Vision OCR`):**
   - Автоматически распознаёт растровые изображения (`is_image === true`) или PDF-сканы без текстового слоя (`text.trim().length < 40`) и направляет их в `OpenAI: Vision OCR` (`gpt-4.1-mini`, `mode=VISION_OCR`, `DEMO-07`).
4. **Отказоустойчивость с повторами и карантин (*3× Retry* -> `onError: "continueRegularOutput"`):**
   - Временные сетевые сбои и лимиты API (`429 Rate Limit`, таймауты) сначала автоматически повторяются (`retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 2000`) на узлах `HTTP: Download PDF Attachment`, `OpenAI: Vision OCR` и `AI: Extract Invoice Data`. Лишь после исчерпания 3 попыток — либо при повреждённом файле / ошибке `400` — `onError: "continueRegularOutput"` передаёт элемент через `Code: Parse AI Response` -> `IF: AI Data Valid?` (False) -> `RocketChat: AI Extraction Error` -> `Gmail: Label Unprocessed (HITL)` -> `Gmail: Mark Read (HITL)` без бесконечного зацикливания.
5. **Анти-инъекционные теги `<document>`, законная BEC-проверка и гибридный потолок `50 000 Kč`:**
   - Текст документа экранируется через `escapeDocTag()` и оборачивается в XML-теги `<document>...</document>` (`jsonOutput: true`, `temperature: 0`).
   - Согласно `§ 11 ZoÚ`, `§ 29 ZDPH` и принципу разделения полномочий (*Segregation of Duties*), отсутствие `IBAN`/`IČO` не блокирует счёт, но несовпадение с эталоном в `infobase` (`expected_iban` / `ico`) вызывает HITL-блокировку `BEC_IBAN_MISMATCH` (`DEMO-09`) или `BEC_TAX_ID_MISMATCH`.
   - Гибридный порог сверки требует одновременного выполнения **`Δ% ≤ 2,0 %` И `Δ_CZK ≤ 50 000 Kč`** (`HYBRID_CZK_CAP_EXCEEDED`, `DEMO-10`).

---

### Визуальный разбор фаз (`F1–F6`) и назначение узлов

#### Фаза F1: Приём почты, AI-триаж и классификация вложений
![F1 Приём почты и триаж](docs/screenshots/f1_email_intake_triage.png)

- **`Gmail Trigger`**: Каждую минуту проверяет непрочитанные письма в ящике `<YOUR_GMAIL_RECEIVER>` от `<YOUR_GMAIL_SENDER>`.
- **`Code: Start Timer`**: Фиксирует метку времени `t_start_ms = Date.now()` для расчёта машинного времени выполнения.
- **`IF: Empty Email Body?`**: Отделяет обычные письма от сообщений с пустыми темой и телом.
- **`AI: Classify Inbound Email` (`gpt-4.1-mini`, `simplify: false`)**: Классифицирует письмо (`INVOICE` или `OTHER`) и сохраняет телеметрию токенов `usage`.
- **`Router`**: Нефактурную почту отправляет в `OTHER_EMAIL` (`Gmail: Label Non-Invoice` + `Gmail: Mark Read (Non-Invoice)`) без записи в учёт.
- **`HTTP: Get Email Metadata` и `Code: Parse Gmail Message`**: Загружает полную MIME-структуру и рекурсивно извлекает вложения `.pdf`, `.png`, `.jpg`, `.webp` (`attachment_index: 1..N`).
- **`IF: Has PDF Attachment?`**: Письма без нужных вложений закрываются через `Gmail: Label Missing PDF` и `Gmail: Mark Read (Empty Skip)` (`NO_PDF`).

##### Резервная ветка: Пустое письмо (только PDF-вложение)
![Ветка пустого письма](docs/screenshots/branch_empty_email_fallback.png)
- Если поставщик присылает счёт без темы и текста, `HTTP: Get Empty-Body Email` скачивает сырое письмо, `Extract Empty-Body PDF Text` читает PDF, `AI: Classify PDF Attachment` подтверждает, что это счёт, а `Code: Forward to Classic Flow` приводит структуру к общему виду перед входом в F2.

---

#### Фаза F2: Цикл вложений, Vision OCR и структурированное AI-извлечение
![F2 Декодирование PDF и AI-извлечение](docs/screenshots/f2_pdf_ai_extraction.png)

- **`Loop Over Items` (`batchSize: 1`)**: Обрабатывает каждое вложение в мульти-PDF письме (`DEMO-08`) изолированно, исключая смешивание контекста.
- **`HTTP: Download PDF Attachment` и `Code: Decode PDF Binary`**: Скачивает Base64-вложение из Gmail API и преобразует его в нативный бинарный `Buffer` (`onError: continueRegularOutput`).
- **`Extract PDF Text` и `IF: Scanned PDF?`**: Извлекает текстовый слой PDF; если это растровый скан (`is_image === true`) или текста меньше 40 символов, направляет файл в **`OpenAI: Vision OCR`** (`gpt-4.1-mini`, `mode=VISION_OCR`, `DEMO-07`).
- **`Code: Normalize Extracted PDF Text`**: Экранирует текст через `escapeDocTag()` и оборачивает его в `<document>...</document>` для защиты от prompt injection.
- **`AI: Extract Invoice Data` (`gpt-4.1-mini`)**: Преобразует неструктурированный текст в JSON из 13 полей (`jur_name`, `supplier_ico`, `invoice_number`, `amount`, `currency`, `tax_amount`, `net_amount`, `billing_period`, `issue_date`, `due_date`, `bank_account_iban`, `discount_or_promo`, `description`).
- **`Code: Parse AI Response` и `IF: AI Data Valid?`**: Парсит JSON, очищает числа (`toNum()`), проверяет обязательные поля и направляет сбойные/битые файлы в **`RocketChat: AI Extraction Error`** (`AI_EXTRACTION_INVALID`).

---

#### Фаза F3: Проверка поставщика и 2-ступенчатая NFD-дедупликация
![F3 Проверка поставщика и дедупликация](docs/screenshots/f3_supplier_dedup_gate.png)

- **`Get Provider Info (Base Check)`**: Ищет юридическое название `jur_name` в справочнике `infobase` (лист `info`).
- **`Switch: Provider in Base Check`**: Незарегистрированный контрагент немедленно останавливается, отправляет `@here`-алерт (`RocketChat: Unknown Provider Alert`), получает метку `Unprocessed` и не попадает в учёт (`UNKNOWN_PROVIDER`).
- **`Sheets: Read Invoices Registry`**: Загружает существующие записи из реестра `Invoices`.
- **`Code: Smart Duplicate Evaluator`**: Реализует строгий **запрет перезаписи** с нормализацией чешской диакритики (`NFD`) и поддержкой чешских/английских месяцев в два прохода:
  1. *Проход 1 (Номер счёта):* Ловит точный дубль номера (`DUP_INVOICE`).
  2. *Проход 2 (Поставщик + Период):* Нормализует даты (`"September 2026"`, `"září 2026"`, `"09/2026"`, `"2026-09"`) в `YYYY-MM` и блокирует повторный счёт за тот же период (`DUP_PERIOD`).
- **`Switch: Duplicate Check`**: Новые счета (`NEW`) идут в сверку F5, а дубликаты вызывают алерт в Rocket.Chat и завершают выполнение (`DUPLICATE`).

---

#### Фаза F4 и F5: Курс ЧНБ без fallback, PostgreSQL-сверка, нативный `%PDF-1.4` и Audit Pivot
![F4/F5 Курс ЧНБ, сверка с БД и отчёты](docs/screenshots/f4_f5_cnb_reconcile_pdf_pivot.png)

- **`HTTP: Fetch ČNB FX Rate`**: Запрашивает официальный REST API ЧНБ (`api.cnb.cz`) на дату выставления `issue_date` (§ 24c–24d Закона о бухучёте ЧР) с точностью до 6 знаков и окном свежести 7 дней (`0 <= fxAgeDays <= 7`, без статических fallback-курсов). При сбое API (`onError: continueErrorOutput`) отправляет алерт через **`RocketChat: ČNB API Unavailable`** в HITL.
- **`Postgres: Read Billing DB` (`n8n-nodes-base.postgres` v2.5)**: Выполняет B-tree индексированный SQL-запрос с `unaccent(LOWER(TRIM(jur_name)))` к **PostgreSQL 18.6** (`billing_reconciliation`, отклик `72–117 мс`) с приведением типов `::float8`.
- **`Code: Sum & Reconcile Categories`**: Суммирует ожидаемые начисления (`fixed_fee` + `variable_amount` - `deductions_amount`), проверяет арифметику `net_amount + tax_amount = amount` (`NET_VAT_ARITHMETIC_MISMATCH`), выполняет BEC-сверку `IBAN`/`IČO` (`BEC_IBAN_MISMATCH` / `BEC_TAX_ID_MISMATCH`) и проверяет гибридный допуск **`Δ% ≤ 2,0 %` И `Δ_CZK ≤ 50 000 Kč`**.
- **`Code: Generate Audit PDF` (`%PDF-1.4`)**: Для одобренных по STP счетов формирует в памяти бинарный A4-протокол с ASCII-безопасной транслитерацией чешской диакритики `toWinAnsi()` (стандартный Type1 Helvetica без встраивания внешних TTF-шрифтов; см. [`sample_reconciliation_report.png`](docs/screenshots/sample_reconciliation_report.png)).
- **`Create Audit Spreadsheet (2 Sheets)` и `HTTP: Create Native Pivot Table`**: Создаёт 2-листовую таблицу аудита (`Transactions` + сводный лист `Pivot` с карточкой `J1:K8` через `batchUpdate` API).

---

#### Фаза F1 (Архивация): Автоматическое управление папками Google Drive
![F1 Архивация на Google Drive](docs/screenshots/f1_drive_archival.png)

- **`Code: Prepare Drive Params` и `Drive: Search Month Folder`**: Проверяет наличие подпапки `YYYY-MM` в корневой папке поставщика (`FolderID` из `infobase`).
- **`IF: Month Folder Exists?` и `Drive: Create Month Folder`**: Создаёт недостающую папку месяца и объединяет её ID в `Code: Resolve Month Folder`.
- **`Drive: Upload Reconciliation PDF`, `Drive: Upload Original Invoice PDF` и `Drive: Move Audit Sheet to Month`**: Сохраняет оба PDF и переносит таблицу Audit Pivot в папку месяца (только на ветке `STP`).

---

#### Фаза F6: Подзадача Redmine, запись в реестр, Rocket.Chat и глобальная телеметрия
![F6 Redmine, реестр и телеметрия](docs/screenshots/f6_redmine_rocketchat.png)

- **`Redmine: Upload PDF` и `Redmine: Create Subtask`**: Загружает исходный PDF на `/uploads.json` и создаёт подзадачу под карточкой поставщика со ссылками на Drive, Pivot и письмо.
- **`Code: Map Invoices Row (14 Cols)` и `Sheets: Append Row to Invoices`**: Записывает 14 столбцов (`A..N`) в операционный реестр `Invoices` (строго на ветке `STP`).
- **`RocketChat: STP Invoice Processed`**: Отправляет отчёт о проведении счёта с суммой, курсом ЧНБ, ссылками на Drive/Redmine и тегом ответственного менеджера.
- **`Code: Collect Telemetry` и `Sheets: Log Execution Telemetry`**: Фиксирует чистое время выполнения `T_n8n_exec_sec` (без учёта времени записи лога), тайминги фаз `F1–F6`, токены OpenAI, режим экстракции (`TEXT_LAYER` / `VISION_OCR`) и стоимость в USD в 24 столбца `5_Execution_Logs`.
- **`IF: More Attachments in Loop?`, `Error Trigger` и `RocketChat: Global Error Alert`**: Корректно закрывает цикл вложений и гарантирует отправку `[ERR] AP Automation Alert` при любых необработанных сбоях.

---

#### Ветки исключений и защитные шлюзы (HITL, BEC-фрод, гибридный потолок, дубли и неизвестные поставщики)
![Ветки исключений и HITL](docs/screenshots/branch_hitl_gates.png)

- **Расхождение `> 2,0 %` или `> 50 000 Kč` (`HITL` / `DEMO-04`, `DEMO-10`)**: Блокирует запись в учёт при неучтённых вычетах SLA/IVT, старых тарифах или крупных абсолютных расхождениях и отправляет детальный алерт в Rocket.Chat.
- **BEC-фрод / подмена IBAN или IČO (`BEC_IBAN_MISMATCH` / `DEMO-09`)**: Останавливает счёт при расхождении `IBAN`/`IČO` с эталоном `infobase` при соблюдении разделения полномочий.
- **Защита от дублей (`DUPLICATE` / `DEMO-05`)**: Блокирует повторный номер счёта или период (`DUP_INVOICE` / `DUP_PERIOD`) без перезаписи данных.
- **Неизвестный поставщик (`UNKNOWN_PROVIDER` / `DEMO-06`)**: Останавливает незарегистрированных контрагентов с `@here`-уведомлением.

---

#### Управление Demo Sandbox (`DEMO-01` – `DEMO-10`) и 4-сторонняя очистка
![Управление песочницей](docs/screenshots/demo_launcher_controls.png)

- **`Demo Launcher Form`**: По адресу `/form/demo-scenario-launcher` позволяет запустить сценарии `DEMO-01` – `DEMO-10` по отдельности или все сразу (`ALL 10 Scenarios`) в 1 клик.
- **`🧹 CLEANUP SANDBOX`**: Параллельная 4-сторонняя очистка удаляет тестовые строки из Google Sheets (`Invoices`, `5_Execution_Logs`), подзадачи Redmine, папки месяца на Google Drive, демо-сообщения Rocket.Chat и цепочки Gmail.

---

### Матрица 10 тестовых сценариев (`DEMO-01` – `DEMO-10`, сэмплы в комплекте)

| ID сценария | Поставщик (`jur_name`) | Файл(ы) в `sample_invoices/` | Режим экстракции и статус | Описание и ожидаемое поведение системы |
|---|---|---|---|---|
| **`DEMO-01`** | `Nordic Cloud & Proxy GmbH` | `DEMO-01_STP_EUR.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP EUR:** PDF `14 650,00 EUR` против БД `14 520,00 EUR` (`Δ = 0,89 % ≤ 2,0 %`, `Δ_CZK ≤ 50 000 Kč`). Запись в `Invoices`, `%PDF-1.4` отчёт, архивация на Drive и подзадача в Redmine. |
| **`DEMO-02`** | `Aura Cloud Compute Inc.` | `DEMO-02_STP_USD.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP USD:** PDF `32 195,50 USD` против БД `32 825,32 USD` (`Δ = 1,96 % ≤ 2,0 %`, `Δ_CZK = 13 695,44 Kč ≤ 50 000 Kč`). Конвертация по историческому курсу ЧНБ и STP-проведение. |
| **`DEMO-03`** | `Vortex Media Solutions s.r.o.` | `DEMO-03_STP_CZK.pdf` | `TEXT_LAYER` / `STP_APPROVED` | **STP CZK (внутренний счёт с НДС 21%):** Netto `8 954 850,38 CZK` + НДС `1 880 518,58 CZK` = Brutto `10 835 368,96 CZK` против БД `8 954 850,38 CZK` (`Δ = 0,00 %`, курс ЧНБ = `1,0`). Проверка `Net + VAT == Total`. |
| **`DEMO-04`** | `Hyperion Digital Services B.V.` | `DEMO-04_HITL_Discrepancy_EUR.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`PCT_TOLERANCE_EXCEEDED`) | **HITL расхождение `> 2,0 %`:** PDF `52 500,00 EUR` против БД `48 821,14 EUR` (`Δ = 7,01 % > 2,0 %` из-за неучтённых вычетов SLA/IVT). Запись в `Invoices` остановлена; алерт в Rocket.Chat. |
| **`DEMO-05`** | `PulseMedia Distribution s.r.o.` | `DEMO-05A_Initial_PulseMedia_EUR.pdf` + `DEMO-05_Period_Conflict_EUR.pdf` | `TEXT_LAYER` / `HITL_DUPLICATE_CONFLICT` (`DUP_PERIOD`) | **HITL дубликат / конфликт периода:** Первый счёт регистрирует период `2026-09`, второй счёт того же поставщика за `2026-09` блокируется во 2-м проходе `Code: Smart Duplicate Evaluator`. |
| **`DEMO-06`** | `Shadow Affiliate Network LLC` | `DEMO-06_Unknown_Provider_USD.pdf` | `TEXT_LAYER` / `HITL_UNKNOWN_PROVIDER` | **HITL неизвестный поставщик:** Незарегистрированный контрагент (`9 500,00 USD`) отсутствует в `infobase`. Остановка в F3 с `@here` алертом. |
| **`DEMO-07`** | `Alpine Hosting & Proxy GmbH` | `DEMO-07_Vision_OCR_Scan_EUR.png` | `VISION_OCR` / `STP_APPROVED` | **PNG-скан счёта (`VISION_OCR` PNG):** Растровое изображение `.png` (`13 456,20 EUR` против БД `13 247,20 EUR`, `Δ = 1,55 % ≤ 2,0 %`), распознанное через `IF: Scanned PDF?` -> `OpenAI: Vision OCR` (`gpt-4.1-mini`). |
| **`DEMO-08`** | `EchoMetrics Attribution Ltd.` + `Kinetix Ad Exchange OÜ` | `DEMO-08A_Multi_EchoMetrics_EUR.pdf` + `DEMO-08B_Multi_Kinetix_EUR.pdf` | `TEXT_LAYER` / `2× STP_APPROVED` | **Письмо с 2 PDF-вложениями:** Разделяется в `Code: Parse Gmail Message` и последовательно проводится через `Loop Over Items` (`batchSize: 1`) + `IF: More Attachments in Loop?`. |
| **`DEMO-09`** | `Alpine Hosting & Proxy GmbH` | `DEMO-09_BEC_IBAN_Mismatch_EUR.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`BEC_IBAN_MISMATCH`) | **BEC-фрод / подмена IBAN:** Валидный поставщик и сумма (`13 456,20 EUR`, `Δ = 1,55 % ≤ 2,0 %`), но подменённый IBAN `DE89370400440532099999` ≠ `infobase.expected_iban` `DE89370400443235564624`. |
| **`DEMO-10`** | `Vortex Media Solutions s.r.o.` | `DEMO-10_Hybrid_Cap_50k_CZK.pdf` | `TEXT_LAYER` / `HITL_DISCREPANCY` (`HYBRID_CZK_CAP_EXCEEDED`) | **Гибридный потолок `> 50 000 Kč`:** Крупный счёт Netto `9 118 992,24 CZK` против БД `8 954 850,38 CZK`, где относительная дельта `Δ% = 1,80 % ≤ 2,0 %`, но абсолютная разница `Δ_CZK = 164 141,86 Kč > 50 000 Kč`. |

---

## 3. Пошаговая настройка и тестирование

### Шаг 1: Подготовка БД PostgreSQL `billing_reconciliation` и таблиц Google Sheets
1. **PostgreSQL `billing_reconciliation` (`Postgres: Read Billing DB`):**
   - Выполните DDL-скрипт и импортируйте [`sheets_templates/billing_reconciliation_demo_seed.csv`](sheets_templates/billing_reconciliation_demo_seed.csv) в PostgreSQL 18.6 с расширением `CREATE EXTENSION IF NOT EXISTS unaccent;` (см. [`sheets_templates/README.md`](sheets_templates/README.md)).
2. **Операционные реестры Google Sheets (`infobase`, `Invoices`, `5_Execution_Logs`):**
   - Импортируйте CSV-шаблоны из [`sheets_templates/`](sheets_templates/README.md):
     - `infobase_demo_template.csv` -> лист `info` (8 демо-поставщиков со столбцами `ico` и `expected_iban`; `Shadow Affiliate Network LLC` намеренно отсутствует для `DEMO-06`).
     - `invoices_registry_template.csv` -> лист `Sheet1` (14 чешских учётных столбцов `A..N`).
     - `execution_logs_telemetry_template.csv` -> лист `5_Execution_Logs` (24 столбца телеметрии `A..X`).

### Шаг 2: Импорт workflow и настройка учётных данных / плейсхолдеров
Импортируйте [`workflow/demo_ap_automation_sanitized.json`](workflow/demo_ap_automation_sanitized.json) в n8n и замените плейсхолдеры на свои учётные данные и ID:

| Плейсхолдер | Целевые узлы | Назначение |
|---|---|---|
| `<YOUR_POSTGRES_CREDENTIAL_ID>` | `Postgres: Read Billing DB` | Подключение к PostgreSQL 18.6 (`billing_reconciliation`) |
| `<YOUR_GMAIL_CREDENTIAL_ID>` | Все узлы Gmail и `HTTP` Gmail OAuth2 | Опрос входящих писем и отправка демо-счетов |
| `<YOUR_SHEETS_CREDENTIAL_ID>` | Все узлы Google Sheets и `HTTP: Create Native Pivot Table` | Доступ к `infobase`, `Invoices`, `5_Execution_Logs` и Audit Pivot |
| `<YOUR_DRIVE_CREDENTIAL_ID>` | Все узлы Google Drive | Создание папок месяца и архивация PDF/Pivot |
| `<YOUR_OPENAI_CREDENTIAL_ID>` | `AI: Classify Inbound Email`, `AI: Classify PDF Attachment`, `AI: Extract Invoice Data`, `OpenAI: Vision OCR` | Классификация, структурированное извлечение и Vision OCR (`gpt-4.1-mini`) |
| `<YOUR_REDMINE_CREDENTIAL_ID>` | Все HTTP-узлы Redmine | Загрузка PDF, создание подзадач и очистка |
| `<YOUR_ROCKETCHAT_CREDENTIAL_ID>` | Все HTTP-узлы Rocket.Chat | Уведомления STP/HITL/BEC/Error и очистка |
| `<YOUR_GMAIL_SENDER>` / `<YOUR_GMAIL_RECEIVER>` | `Gmail Trigger`, `Build MIME Email`, `List Demo Emails` | Почтовые ящики отправителя и получателя |
| `<YOUR_INFOBASE_SHEET_ID>` | `Get Provider Info (Base Check)`, `Sheets: Get Provider Info (*)` | ID таблицы справочника поставщиков |
| `<YOUR_INVOICES_SHEET_ID>` | `Sheets: Read Invoices Registry`, `Sheets: Append Row to Invoices`, `Clear Invoices_DEMO` | ID операционного реестра счетов |
| `<YOUR_TELEMETRY_SHEET_ID>` | `Sheets: Log Execution Telemetry`, `Clear Telemetry_DEMO` | ID таблицы телеметрии |
| `<YOUR_REDMINE_URL>`, `<YOUR_REDMINE_PROJECT_ID>` | `Code: Prepare Redmine Payload`, `Redmine: Upload PDF`, `Redmine: Create Subtask` | URL Redmine и ID задач |
| `<YOUR_ROCKETCHAT_URL>`, `<YOUR_ROCKETCHAT_ROOM_ID>` | Все узлы `RocketChat: *` | URL Rocket.Chat и ID канала |
| `<YOUR_N8N_HOST>` | `Note: Demo Controls` и URL `Demo Launcher Form` | Хост для 1-Click Demo Launcher |

> [!IMPORTANT]
> **Настройка Global Error Workflow после импорта:** Так как при импорте JSON в n8n процессу присваивается новый ID, откройте **Workflow Settings (`...` -> Settings) -> Error Workflow** и выберите сам импортированный workflow (или отдельный Error Workflow). Без этой привязки ветка `Error Trigger -> RocketChat: Global Error Alert` не будет срабатывать при необработанных ошибках.

### Шаг 3: Запуск тестов и сброс песочницы
1. Активируйте workflow в n8n (`Active = true`).
2. **Вариант A — 1-Click Demo Launcher:** Откройте `https://<YOUR_N8N_HOST>/form/demo-scenario-launcher` и запустите `DEMO-01` – `DEMO-10` (или `ALL 10 Scenarios`; интервал опроса `Gmail Trigger` ~1 мин; `DEMO-05` запускайте после завершения `DEMO-01`).
3. **Вариант B — Ручная отправка:** Отправьте файлы из [`sample_invoices/`](sample_invoices/README_EMAILS.md) с `<YOUR_GMAIL_SENDER>` на `<YOUR_GMAIL_RECEIVER>`.
4. **Сброс (`🧹 CLEANUP SANDBOX`):** Выберите `🧹 CLEANUP SANDBOX` в форме или нажмите `Execute` на `When clicking Execute` для удаления тестовых артефактов из Google Sheets, Redmine, Google Drive, Rocket.Chat и Gmail.

#### Проверенные выходные артефакты
- **Аудит-протокол сверки (`%PDF-1.4`):** Автоматически создаётся для каждого STP-счёта с разбивкой по позициям, курсом ЧНБ и ASCII-безопасной транслитерацией чешской диакритики `toWinAnsi()` (стандартный Type1 Helvetica без встраивания внешних TTF; см. [`docs/sample_reconciliation_report.pdf`](docs/sample_reconciliation_report.pdf)):  
  ![Образец протокола сверки](docs/screenshots/sample_reconciliation_report.png)
- **Схема PostgreSQL `billing_reconciliation` и примеры строк:** Индексированная реляционная таблица на `93 536` строк по `154` B2B-провайдерам (отклик `72–117 мс`):  
  ![Схема PostgreSQL billing_reconciliation](docs/screenshots/sheet_billing_reconciliation.png)
- **Пример входного счёта (`DEMO-01`):** Синтетический PDF, обрабатываемый конвейером (см. [`sample_invoices/DEMO-01_STP_EUR.pdf`](sample_invoices/DEMO-01_STP_EUR.pdf)):  
  ![Пример входного счёта](docs/screenshots/sample_invoice_demo01.png)

---

## 4. Ключевые архитектурные принципы

1. **Детерминированная финансовая верификация:** LLM отвечает только за извлечение данных и Vision OCR (`F2`), а все финансовые расчёты (`Net + VAT == Total`, сверка `IBAN`/`IČO`, гибридный порог `Δ% ≤ 2,0 %` И `Δ_CZK ≤ 50 000 Kč` и 2-ступенчатая NFD-дедупликация) выполняются детерминированным кодом.
2. **Высокопроизводительная реляционная сверка:** B-tree индексированные SQL-запросы (`unaccent`, `::float8`) к PostgreSQL 18.6 обеспечивают отклик `72–117 мс` даже при `93 536+` строках, а лёгкие таблицы Google Sheets (`infobase`, `Invoices`, `5_Execution_Logs`) сохраняют удобство ручного контроля.
3. **Соответствие требованиям бухучёта:** Пересчёт валют выполняется по официальному курсу ЧНБ на дату выставления счёта (§ 24c–24d Закона о бухучёте ЧР) без статических заглушек.
4. **Нативная генерация PDF в коде:** Создание протоколов `%PDF-1.4` в чистом JavaScript (`toWinAnsi()`) избавляет от тяжёлых контейнеров headless-браузеров и сторонних сервисов.
5. **Глубокая защита и карантин:** Разделители `<document>` с `escapeDocTag()`, карантин битых файлов (`onError: continueRegularOutput`) и глобальный `Error Trigger` исключают тихие сбои и зацикливание.
6. **Масштабирование для высокой нагрузки (`Parent Gmail Trigger -> Execute Sub-workflow`):** Данный однофайловый пакет намеренно упакован как монолит для удобного 1-click импорта и рассчитан максимум на **1 входящее письмо за 60-секундный цикл опроса `Gmail Trigger`** (так как узлы после агрегаций SQL/Sheets используют `.first()` во избежание разрыва цепочки `pairedItem`, а ветка `5_Execution_Logs` объединяет все 6 выходов). В **реальном высоконагруженном продакшне**, где в одну минуту может прийти несколько писем, стандартным решением является обёртка из 2-узлового родительского workflow (`Gmail Trigger` -> `Execute Workflow` в последовательном режиме *Run Once for Each Item* с *Wait For Sub-workflow Completion = ON* и переименованием триггера `When Executed by Another Workflow` в `Gmail Trigger` в дочернем потоке), удаление исследовательского слоя `5_Execution_Logs` и перенос `Invoices`/`infobase` в PostgreSQL с ограничениями `UNIQUE`. Тогда каждое письмо выполняется в полностью изолированном запуске без перезаписи `.first()`, без гонок TOCTOU при проверке дублей и с чистым выходом `done` из `Loop Over Items`.
