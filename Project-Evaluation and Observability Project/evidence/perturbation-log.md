# Perturbation Log — Evaluation and Observability Capstone

---

## System 1 — Policy Pipeline

**Change made:**
Copied `data/policies/POL-2025-001.txt` to the temp dir and deleted the required `premium_amount` line — the line `Total Policy Premium ........................  $ 1,847.62` was removed from the `PREMIUM SUMMARY` block, leaving every other field intact. This simulates a renewal declarations page that omits the premium, so the source document genuinely lacks the required data (not merely an extraction mistake).

**Prediction:**
The validator's required-field check (`policy_extractor/validator.py::_check_required_present`) would fire on the null `premium_amount`, classify it as `missing_source`, and `extract_with_retry` (`policy_extractor/retry.py:79-86`) would escalate immediately with **exactly one API call** — no retries, since every retry would return the same null and burn API calls for no information gain.

**Command run:**

```bash
& cmd /c "set PYTHONIOENCODING=utf-8&& cd /d ""$S1"" && ""$S1\.venv\Scripts\python.exe"" -m policy_extractor.__main__ extract C:\Users\EDUARD~1.NIC\AppData\Local\Temp\opencode\perturbed_policy.txt --policy-id POL-2025-001 2>&1"
```

**Observed result:**
From `evidence/01-policy-pipeline/perturbation-run.txt` (exact text):

```bash
2026-08-05 22:47:31,417 INFO HTTP Request: POST https://claude.vocareum.com/v1/messages "HTTP/1.1 200 OK"
2026-08-05 22:47:31,428 INFO validation_failed
{
  "category": "missing_source",
  "detected_pattern": "premium_amount_absent",
  "field": "premium_amount",
  "kind": "escalation",
  "policy_id": "POL-2025-001",
  "reason": "Field 'premium_amount' returned null \u2014 the source document does not contain this information. Retry is futile; escalate to human review."
}
```

Exactly one `HTTP Request` line appears, then `validation_failed`, then the `RetryFutileEscalation` record — one API call total, escalating to human review.

The deterministic unit test `test_ac_01_04_missing_source_halts_immediately` (`tests/test_us01_retry.py:329`) asserts the same behavior offline: `assert client.call_count == 1  # no further API call` after a null required field (`endorsements` in the test) yields `RetryFutileEscalation`.

**Contrast with unperturbed behavior:**
With the premium present, the same document extracts normally. In `evidence/01-policy-pipeline/pipeline-run.txt`, `POL-2025-001` is extracted as `policy_type=auto` with a valid premium and routed (there it became `human_review` on reviewer disagreement, but it was a successful `PolicyExtraction`, not an escalation). The retry path is exercised only for retryable error classes (`format`, `consistency`) — see `test_ac_01_03_format_failure_retries_with_error_appended` and `test_ac_01_03_consistency_failure_also_retries` in `evidence/01-policy-pipeline/tests.txt`, both PASSED. `missing_source` is the one class that halts at attempt zero.

---

## System 2 — Mortgage Extraction

**Change made:**
No source edit — compared two existing fixtures. `fixtures/documents/income_sum_mismatch.txt` is a paystub whose per-line earnings sum to **9,642.17** (5,416.67 + 2,140.00 + 1,250.00 + 385.50 + 450.00) while the document's stated `TOTAL MONTHLY EARNINGS` is **10,892.17** — a $1,250.00 gap. This is contrasted against the clean `appraisal_informal_sqft.txt` run, which has no line-item total to cross-check.

**Prediction:**
The mathematical-consistency validator (`mortgage_extractor/validator.py::validate`) would compare `calculated_monthly_total` (Python-computed sum) against `stated_monthly_total` (extracted verbatim) and, with a $1.00 tolerance, flag `income_sum_mismatch.txt` as `consistent: false` with a `Discrepancy` — while the clean appraisal run returns `consistent: true` with an empty discrepancies list.

**Command run:**

```bash
& cmd /c "cd /d ""$S2"" && ""$S2\.venv\Scripts\mortgage-extract.exe"" fixtures/documents/income_sum_mismatch.txt --mode replay -v 2>&1"
```

**Observed result:**
From `evidence/02-mortgage-extraction/discrepancy-run.txt` (exact text):

```json
  "validation": {
    "consistent": false,
    "discrepancies": [
      {
        "field": "total_monthly_income",
        "calculated": 9642.17,
        "stated": 10892.17,
        "delta": -1250.0
      }
    ]
  }
```

The validator fires: computed sum 9,642.17 ≠ stated 10,892.17, delta −1,250.00, and the CLI exited with code 1 (`return 0 if report.consistent else 1`).

**Contrast with unperturbed behavior:**
From `evidence/02-mortgage-extraction/extract-run.txt`, the clean `appraisal_informal_sqft.txt` run (Run 1) reports:

```json
  "validation": {
    "consistent": true,
    "discrepancies": []
  }
```

Same pipeline, same validator, same exit-code logic — but nothing to reconcile, so no discrepancy is emitted. The contrast isolates the validator's behavior: it fires only when a line-itemized total is actually present and internally inconsistent.

---

## System 3 — Supply Chain

**Change made:**
Added `--simulate-timeout` to the normal `supply-chain-investigate meridian --offline` invocation. This sets `simulate_logistics_timeout=True` in the coordinator (`supply_chain_risk/coordinator.py::investigate`), which passes `fail_after=5` to `read_logistics` (`supply_chain_risk/readers.py:105`), forcing the logistics CSV reader to stop after 5 rows and return `ok=False` with a `FailureContext(failure_type="timeout", ...)` instead of completing.

**Prediction:**
The coordinator's local-recovery design ("errors are values, not exceptions" — `supply_chain_risk/models.py`; `ReaderResult`/`FailureContext`) meant the run would **not abort**: the logistics failure would be recorded as a coverage gap, `late_shipment_count` (the logistics-exclusive metric) would move into the Incomplete section annotated as a timeout, and the briefing would still render all three sections. The `on_time_delivery_rate` conflict would disappear because the 78% logistics value never makes it into shared memory.

**Command run:**

```bash
supply-chain-investigate meridian --offline --simulate-timeout
```

**Observed result:**
From `evidence/03-supply-chain/timeout-run.txt` (exact text):

```bash
> Sources unavailable: logistics unavailable (timeout)
```

and the Incomplete section:

```bash
## Incomplete
### late_shipment_count  _[missing source: timeout reading logistics]_
- missing source: timeout reading logistics

### production_capacity_utilization  _[missing source: no source reported this metric]_  ⚠️ ESCALATE
- escalation: high-impact metric has no usable source
- missing source: no source reported this metric
```

The run completed with exit code 0 and produced the full briefing — the failed source is annotated in the Incomplete section, not fatal.

**Contrast with unperturbed behavior:**
From `evidence/03-supply-chain/investigation-run.txt`, `late_shipment_count` does **not** appear in the Incomplete section — it is a Well-Established finding (`11.0 shipments — logistics (as of 2026-04-05)`). Also, `on_time_delivery_rate` is Contested in the normal run (`95.0 percent — supplier_audit (as of 2026-04-10)` vs `78.0 percent — logistics (as of 2026-04-05)`) but drops to Well-Established single-source (`95.0 percent — supplier_audit (as of 2026-04-10)`) in the timeout run because the conflicting logistics claim never reaches memory. The language shift is precise: normal run says nothing about logistics failing; timeout run says `logistics unavailable (timeout)` and `missing source: timeout reading logistics` — distinguishing "no data" (a source that reported nothing) from "unreachable" (a source that could not be read).
