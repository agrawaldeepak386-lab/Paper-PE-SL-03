# Paper PE-SL-03 — Sarathi Logistics

## Candidate

- **Name:** Deepak Singhal
- **Candidate ID:** 1372
- **Workspace user:** deepaksinghal@cyntexa.com

## Catalog

- **Catalog:** `sarathi` (schemas `raw`, `bronze`, `silver`, `gold`, `ai`, `ops`)
- **Dataset volume:** `sarathi.raw.landing` — the supplied dataset is kept unchanged at
  `/Volumes/sarathi/raw/landing/sarathi_logistics_dataset/sarathi_logistics_dataset/`
- **Job:** `Paper PE-SL-03` (id 605139751924756)
- **Reference date:** 2026-11-30 23:59:59 IST; session timezone Asia/Kolkata
- All notebooks live in this project folder:
  `/Users/deepaksinghal@cyntexa.com/Paper-PE-SL-03/PE-SL-03_1372/`

## Models used

- **`system.ai.gpt-oss-120b`** (Task R7 only) — driver-note field extraction via SQL
  `ai_query` (temperature 0, `failOnError => false` so one bad note never stops the
  batch). R1–R6 use no AI models. The managed AI-function backing model
  (`ai_extract` etc.) is disabled for this workspace, so extraction is routed to
  this Unity Gateway open-weight model service.

## Task-by-task: where the work and results are

### R1 — Raw ingestion (bronze)
- **Notebooks:** `Setup` (id 3118229997641380) — catalog/schemas/volume; `bronze`
  (id 3118229997641383) — all landing loads.
- **Results:** `sarathi.raw` tables (`hubs`, `customers`, `vehicles`, `drivers`,
  `shipments`, `rate_cards`, `invoices`, `shipment_events` — every column STRING,
  no corrections, per-file idempotency), `sarathi.bronze.landed_files` registry,
  `sarathi.raw.shipment_events_rejects`, `sarathi.ops.ingestion_log`.

### R2 — Trusted layer (silver)
- **Notebook:** `silver(trusted layer)` (id 3118229997641387).
- **Results:** `sarathi.silver.shipments` (497 trusted rows; weights/dates/hub codes
  normalized), `silver.shipment_events` (3430), `silver.shipment_status` (483 DELIVERED
  with delivery_time and failed_attempts), quarantine + reconciliation tables,
  `silver.run_parameters` (reference cutoffs).

### R3 — Driver history (SCD2)
- **Notebook:** `silver(driver history)` (id 3118229997641392).
- **Results:** `silver.driver_dim` SCD2 (52 versions incl. new drivers D041/D042),
  `apply_driver_change_file` procedure + idempotent run log,
  `silver.event_driver_version` (event → driver version valid at event time),
  `silver.driver_hub_deliveries`.

### R4 — Business model (gold)
- **Notebook:** `gold(business model)` (id 3118229997641394).
- **Results:** `sarathi.gold` star schema — `dim_hub`, `dim_customer`, `dim_vehicle`,
  `dim_driver` (SCD2 from R3), `dim_date`, `fact_shipment` (497 rows; chargeable weight
  + rate-card join; total freight 393,516 INR) and `fact_tracking_event` (3430 rows).
  Output cells in the notebook: rate-card overlaps, KPIs (483 delivered, on-time
  62.11%, first-attempt 79.71%, avg delay 13.60 h), invoice reconciliation
  (MATCHED 440 / OVERBILLED 5 / UNDERBILLED 6 / DUPLICATE 3 / NOT_INVOICED 6 /
  UNKNOWN_SHIPMENT 2). Run audit lands in `sarathi.ops.pipeline_run_audit`.

### R5 — Job parameterization and quality gates
- **Job:** `Paper PE-SL-03` (id 605139751924756) — task chain ingestion → trusted layer →
  quality gate → driver history → business model; job parameters `catalog`,
  `reference_date`, `event_delivery_number`, `run_id` passed to tasks.
- **Notebooks:** parameterized versions of `bronze`, `silver(trusted layer)`,
  `silver(driver history)`, `gold(business model)`; `quality gate` notebook
  (id 498132799278057) — a delivery fails if unreadable+rejected lines exceed 2%.
- **Other files:** Declarative Automation Bundle in folder `paper_pe_sl_03/`
  (dev target, strict validation passed).

### R6 — Delivery performance
- **Notebook:** `R6` (id 498132799278150) — on-time rate by service level × origin
  region, hub dwell (median + p90), late rate by origin×destination region, weekly
  on-time trend.
- **Dashboard:** `Sarathi Delivery Performance` (`Sarathi Delivery Performance.lvdash.json`,
  published) — counters, weekly trend, late rate by region pair, hub dwell, freight
  reconciliation variance.

### R7 — Driver exception notes (LLM extraction + evaluation)
- **Notebook:** `R7` (id 498132799278271) — model `system.ai.gpt-oss-120b`.

**How each Task 7 requirement is met:**

- **A note that cannot be processed does not stop the others; its failure is recorded.**
  Extraction uses `ai_query` with `failOnError => false`: a failing note returns an error
  message for that row only and the batch continues through all 116 notes. Every note
  that is not `PROCESSED` is written with its status and error message to
  `sarathi.ai.exception_note_failures` (notebook cell "Failures recorded, others
  unaffected"). Current state: 116/116 attempted, 116 PROCESSED, 0 failures recorded.
- **Quality vs the 40 reference notes — per field, for all fields together, and
  separately for English and Hinglish — recorded in MLflow.**
  `sarathi.ai.driver_note_quality` (notebook cell "Quality vs the 40 reference notes")
  scores exact match for exception_code, responsible_party, customer_contacted and
  reattempt_requested_date, plus ALL_FIELDS, in scopes overall / english / hinglish
  (22 English, 18 Hinglish of the 40 references; the split uses the recorded language
  field because the reference file carries no language column). The full evaluation is
  logged to MLflow: experiment
  `/Users/deepaksinghal@cyntexa.com/Paper-PE-SL-03/PE-SL-03_1372/r7_driver_note_extraction`,
  run `quality_vs_40_reference_notes`.
- **The repository shows the output table, the quality results, and the Task 9 judgement.**
  Output table: `sarathi.ai.driver_note_output` (notebook cell "Output table (all
  notes)" displays all 116 rows). Quality results: `sarathi.ai.driver_note_quality`,
  reproduced in the table below, plus the MLflow run. Judgement: notebook R7 cell
  "Credit-decision readiness verdict", summarized after the quality table below.

- **Results (tables in `sarathi.ai`):**
  - `exception_notes` — all 116 driver notes as supplied
  - `exception_note_labels` — the 40 reference notes
  - `exception_note_extraction` — frozen model output per note (single source of truth)
  - `driver_note_output` — **the output table**: language, exception_code,
    responsible_party, customer_contacted, reattempt_requested_date per note
    (all 116 PROCESSED, 0 failures)
  - `exception_note_failures` — failure audit trail (currently empty)
  - `driver_note_quality` — accuracy vs the 40 references
- **MLflow:** experiment
  `/Users/deepaksinghal@cyntexa.com/Paper-PE-SL-03/PE-SL-03_1372/r7_driver_note_extraction`,
  run `quality_vs_40_reference_notes`.
- **Quality (exact match vs 40 references):**

  | Field | Overall | English (n=22) | Hinglish (n=18) |
  | --- | --- | --- | --- |
  | exception_code | 90.0% | 86.4% | 94.4% |
  | responsible_party | 90.0% | 86.4% | 94.4% |
  | customer_contacted | 80.0% | 95.5% | 61.1% |
  | reattempt_requested_date | 100.0% | 100.0% | 100.0% |
  | All fields together | 70.0% | 81.8% | 55.6% |

- **Task 9 readiness verdict (notebook R7, verdict cell):**
  `NOT_YET_USABLE_FOR_TASK_9_CREDIT_DECISIONS` — 3 below-bar checks: exception_code and
  responsible_party at 86.4% in English (bar 90%), customer_contacted at 61.1% in
  Hinglish (bar 75%). Before Task 9 relies on this output, tighten the extraction
  prompt (few-shot the missed English notes) or derive `responsible_party`
  deterministically from `exception_code` (fully determined by the task mapping) and
  re-evaluate.
