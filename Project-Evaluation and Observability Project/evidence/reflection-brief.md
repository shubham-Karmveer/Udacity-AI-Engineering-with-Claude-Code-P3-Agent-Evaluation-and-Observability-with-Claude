# Reflection Brief — Evaluation and Observability Capstone

**Name:** Eduardo
**Date:** 2026-08-05

---

## 0. Environment

| Field | Value |
|---|---|
| OS & version | Microsoft Windows 11 Enterprise (10.0.26200 Build 26200, x64) |
| Python version | Python 3.14.6 |
| Date run | 2026-08-05 |
| Ran any system live? (which) | yes – System 1 policy-extractor pipeline + perturbation (live API); Systems 2 and 3 offline (replay / recorded fixtures) |

---

## 1. Validated, routed pipeline

| Evidence | Value |
|---|---|
| Passing test count | 45 passed (3 live integration tests deselected) — `evidence/01-policy-pipeline/tests.txt` last line: `45 passed, 3 deselected` |
| Routing output file | `evidence/01-policy-pipeline/routing_decisions.json` (live pipeline run) |
| auto_approve / human_review / spot_check counts | 0 / 8 / 1 — from `pipeline-run.txt`: `"auto_approve": 0, "human_review": 8, "spot_check": 1` (plus `"escalations": 1`) |

**1a. Retry boundary.**
> From `evidence/01-policy-pipeline/perturbation-run.txt` (exact output):
> ```
> 2026-08-05 22:47:31,417 INFO HTTP Request: POST https://claude.vocareum.com/v1/messages "HTTP/1.1 200 OK"
> 2026-08-05 22:47:31,428 INFO validation_failed
> {
>   "category": "missing_source",
>   "detected_pattern": "premium_amount_absent",
>   "field": "premium_amount",
>   "kind": "escalation",
>   "policy_id": "POL-2025-001",
>   "reason": "Field 'premium_amount' returned null \u2014 the source document does not contain this information. Retry is futile; escalate to human review."
> }
> ```
> I removed the premium line from a copy of `POL-2025-001.txt` and ran `policy-extractor extract`. Exactly **one API call** was made (a single `POST ... 200 OK`, then `validation_failed`, then escalation). The deterministic unit test `test_ac_01_04_missing_source_halts_immediately` (`tests/test_us01_retry.py:329`) asserts the same count: `assert client.call_count == 1  # no further API call`. Retrying this case is futile because the validator's `_check_required_present` fires on the absent `premium_amount` regardless of prompt — the information is simply not in the source document, so attempt 2 would return the same null and burn a call for zero information gain. Escalating instead routes the case to a human reviewer who can obtain the premium from a different source (renewal quote, agent, policy schedule).

**1b. Reading the router.**
> One `human_review` record from `evidence/01-policy-pipeline/routing_decisions.json` (POL-2025-002):
> ```
> "policy_id": "POL-2025-002", "policy_type": "auto", "decision": "human_review",
> "fields_below_threshold": [],
> "reviewer_disagreements": ["coverage_limit", "deductible"],
> "integration_failures": [],
> "confidence_summary": {"policy_type": 0.99, "premium_amount": 0.99, "deductible": 0.9,
>                        "coverage_limit": 0.99, "endorsements": 0.95, "exclusions": 0.95},
> "reason": "reviewer_disagreement=['coverage_limit', 'deductible']"
> ```
> Here the independent reviewer signal — not the extractor's confidence — caused `human_review`: every field's confidence is ≥ 0.90 (no `fields_below_threshold`), the extractor's self-rated `confidence_summary` is high, but the reviewer disagreed on `coverage_limit` and `deductible`. A confidence-only router would have auto-approved this case (all confidences at/above threshold), shipping an extraction that the independent second pass believes is wrong on two fields. The routing layer (`policy_extractor/routing.py::route_extraction`) treats confidence as one of three inputs and lets the reviewer's disagreement veto the auto-approve path (`test_ac_04_06_high_confidence_plus_reviewer_disagreement_still_routes_to_human_review` PASSED).

**1c. Where the aggregate lies.**
> From `evidence/01-policy-pipeline/calibration-report.txt` (exact rows):
> ```
> auto      premium_amount  n=3 conf=0.95 acc=1.00 brier=0.003
> home      deductible      n=1 conf=0.90 acc=1.00 brier=0.010
> umbrella  exclusions      n=2 conf=0.93 acc=0.00 brier=0.865
> OVERALL brier=0.291
> ```
> Slicing by `policy_type × field` reveals what the overall number hides: the `umbrella / exclusions` cell has `acc=0.00` with `conf=0.93` — the model is confidently wrong **every time** on that combination — yet the overall Brier stays moderate (0.291) because the auto/premium and home/deductible cells perform well and dilute it. An aggregate threshold check would pass while the pipeline ships systematically wrong exclusions for every umbrella policy; only the sliced table surfaces that a whole (policy_type, field) combination is broken.

---

## 2. Schema-enforced two-pass extraction

| Evidence | Value |
|---|---|
| Passing test count | 25 passed — `evidence/02-mortgage-extraction/tests.txt` last line: `25 passed in 1.56s` |
| Document run | `appraisal_informal_sqft.txt` and `income_missing_bonus.txt` — from `evidence/02-mortgage-extraction/extract-run.txt` |
| Classified type | `appraisal` (Run 1) and `income_verification` (Run 2) — from `extract-run.txt`: `classify: model=claude-haiku-4-5 in=2169 out=108 type=appraisal` and `... type=income_verification` |

**2a. Two guarantees.**
> From `evidence/02-mortgage-extraction/discrepancy-run.txt` (exact text):
> ```
>   "validation": {
>     "consistent": false,
>     "discrepancies": [
>       {
>         "field": "total_monthly_income",
>         "calculated": 9642.17,
>         "stated": 10892.17,
>         "delta": -1250.0
>       }
>     ]
>   }
> ```
> The pipeline provides two distinct guarantees: (1) **tool use / structured output** — the classification pass is forced with `tool_choice={"type":"tool","name":...}` and the extraction pass with `tool_choice={"type":"any"}` (`mortgage_extractor/pipeline.py`), so the model returns valid JSON matching the schema and cannot emit free-form prose; (2) **arithmetic consistency validation** — `mortgage_extractor/validator.py::validate` recomputes `calculated_monthly_total` in Python and compares it against `stated_monthly_total`, so a schema-valid JSON document can still be internally wrong (`sum(line_items)=9642.17 ≠ stated 10892.17`). Each guarantee has a blind spot: tool use cannot catch a plausible-but-wrong number that still validates against the schema (e.g. $5,000 vs the true $5,416.67); the consistency validator cannot catch a field that is present and well-typed but semantically wrong (e.g. extracting the prior tax year's income as the current one — it validates, and there is no line-item to reconcile).

**2b. Refusing to fabricate.**
> From `evidence/02-mortgage-extraction/extract-run.txt`, Run 2 (`income_missing_bonus.txt`) — exact field output:
> ```
>     "income": {
>       "base_monthly": 5673.08,
>       "bonus_monthly": null,
>       "bonus_ytd": null,
>       ...
>     }
> ```
> The document contains no bonus (only Regular Salary / Holiday Pay / PTO), so `bonus_monthly` is `null`, not an invented number. The mechanism that permits — and signals — absence is the schema's nullable declaration: `"bonus_monthly": {"type": ["number", "null"]}` in `mortgage_extractor/schema.py` (and `bonus_monthly: float | None = None` in `mortgage_extractor/models.py`). The model is instructed to return `null` when the information is not present. Fabricating a value would be structurally valid but factually wrong, and downstream users would have no way to distinguish a guessed bonus from a real extraction — `null` makes the absence explicit and machine-detectable.

**2c. Normalization.**
> From `evidence/02-mortgage-extraction/extract-run.txt`, Run 1 (`appraisal_informal_sqft.txt`):
> - Source text (fixture): the appraisal describes the area informally as *"about 2,400 sq ft"*.
> - Extracted value: `"gross_living_area_sqft": 2400` — a clean integer.
> Normalizing once at the extraction boundary is better than leaving it downstream because every consumer of "about 2,400 sq ft" would otherwise have to independently parse the string, strip the qualifier "about", and agree on a rounding convention (2,400 vs 2,400.5). Normalizing at extraction time means the rule ("about N sq ft" → integer N) lives in exactly one place — the extractor — so if the rule changes there is one place to fix it, and every downstream consumer gets an integer it can use directly in comparisons and arithmetic without re-parsing.

---

## 3. Multi-source synthesis

| Evidence | Value |
|---|---|
| Passing test count | 34 passed — `evidence/03-supply-chain/tests.txt` last line: `34 passed, 2 warnings in 49.49s` |
| Briefing file | `evidence/03-supply-chain/briefing.md` (rendered from the `supply-chain-investigate meridian --offline` run) |
| Section the conflict landed in | Contested |

**3a. Annotate, don't arbitrate.**
> From `evidence/03-supply-chain/briefing.md`, Contested section (exact text):
> ```
> ## Contested
> ### on_time_delivery_rate  _[2 sources, conflicting]_  ⚠️ ESCALATE
> - escalation: high-impact metric is contested across sources
> - Reported values by source:
>     - 95.0 percent — supplier_audit (as of 2026-04-10)
>     - 78.0 percent — logistics (as of 2026-04-05)
> ```
> Both values are kept, with both sources and both dates. A reader is better served by seeing both values because the two measurements come from different time periods and methodologies — the audit's 95.0% (as of 2026-04-10) vs the logistics Q1 shipment-derived 78.0% (as of 2026-04-05). A single reconciled number (e.g. an average of ~86.5%) would destroy the information that delivery performance *degrades* when measured over actual shipments vs the supplier's self-reported audit figure — the preserved conflict lets the reader understand the gap and the trend rather than being handed a meaningless average (`synthesis.py` annotates, never averages: "conflicts are annotated, not arbitrated").

**3b. Source goes dark.**
> From `evidence/03-supply-chain/timeout-run.txt` (exact text):
> ```
> > Sources unavailable: logistics unavailable (timeout)
> ...
> ## Incomplete
> ### late_shipment_count  _[missing source: timeout reading logistics]_
> - missing source: timeout reading logistics
> ```
> "Unreachable" differs from "nothing to report": a reachable source that genuinely has no findings contributes the information that no risk was found (a valid empty `ReaderResult`), whereas a source that times out cannot contribute that signal — the system cannot distinguish "no risk found" from "didn't look". Marking `late_shipment_count` Incomplete with `timeout reading logistics` preserves that uncertainty for the reader instead of silently treating absence of data as absence of risk. The run finishes (exit 0, full briefing rendered) because `read_logistics` returns a `ReaderResult(ok=False, error=FailureContext(failure_type="timeout", ...))` — an error as a value, not an exception — and the coordinator proceeds on the remaining sources (`coordinator.py`: "the coordinator proceeds on the remaining sources and annotates the gap in the briefing rather than aborting").

**3c. Dates as a guardrail.**
> From `evidence/03-supply-chain/briefing.md`, two dated claims about the same supplier's delivery metric:
> ```
>     - 95.0 percent — supplier_audit (as of 2026-04-10)
>     - 78.0 percent — logistics (as of 2026-04-05)
> ```
> Requiring a date on every claim prevents a time difference from appearing as a contradiction: without dates, "on-time rate 95%" and "on-time rate 78%" look like two sources disagreeing about the same fact. With dates, the reader can see that one measurement is the audit as of 2026-04-10 and the other is the Q1 logistics collection as of 2026-04-05 — compatible observations from different periods and measurement bases, not necessarily a conflict that requires resolution. The date requirement (`Claim.source_date: date` in `supply_chain_risk/models.py`, enforced by every reader) moves the information from the "two sources disagree" bucket toward a well-established trend the reader can reason about.

---

## 4. Synthesis

**4a. One principle.**
> The clearest catch of "evaluate the output, don't trust the model's word" was **System 2** — `evidence/02-mortgage-extraction/discrepancy-run.txt`: the consistency validator reported
> ```
> "field": "total_monthly_income", "calculated": 9642.17, "stated": 10892.17, "delta": -1250.0
> ```
> The model's extraction was schema-valid JSON (passed the tool-use contract) yet internally inconsistent — the line items summed to 9,642.17 while the document's stated total was 10,892.17. A trusting design would have accepted the `stated_monthly_total` verbatim and shipped 10,892.17 to a mortgage underwriter, propagating a $1,250/month overstatement into the debt-to-income ratio. Instead, the validator recomputed the sum in Python and flagged the mismatch for human review before the number reached anyone downstream.

**4b. Confidence ≠ correctness.**
> **System 1** showed the starkest gap. From `evidence/01-policy-pipeline/calibration-report.txt`:
> ```
> umbrella  exclusions      n=2 conf=0.93 acc=0.00 brier=0.865
> ```
> The model self-rated 0.93 confidence on every umbrella `exclusions` extraction and was wrong on every one of them (acc = 0.00). Confidence scores alone are insufficient as a release gate for this system because the extractor's stated confidence is not calibrated — it can be high precisely where it is wrong, so gating on `confidence ≥ 0.90` would auto-approve exactly the umbrella exclusions that are all wrong. The system compensates with the three-input router (confidence + independent reviewer + integration checks) and with sliced calibration reporting that makes the mis-calibrated cell visible — an aggregate Brier of 0.291 would not have surfaced it.

**4c. Treat unavailable data as a distinct signal.**
> **System 3** introduced a third failure mode: absence of *process* (timeout) must not be confused with absence of *finding*. From `evidence/03-supply-chain/timeout-run.txt`:
> ```
> > Sources unavailable: logistics unavailable (timeout)
> ## Incomplete
> ### late_shipment_count  _[missing source: timeout reading logistics]_
> - missing source: timeout reading logistics
> ```
> A reader of System 2's mortgage briefing can distinguish "field not in document" (null) from "field present but wrong" (discrepancy). System 3 adds a third category: "data unreachable" (timeout). The system did not return a wrong `late_shipment_count` or an empty one — it marked the field Incomplete and preserved the timeout signal. This prevents the reader from mistaking "we looked and found nothing wrong" with "we tried to look and failed." The same principle applies to Systems 1 and 2: a schema-enforced extraction like System 2 that marks a field `null` signals "not in source," and a router like System 1 that escalates rather than auto-approves a missing field signals "action required"—each system makes its operational boundary explicit rather than silent.

**4d. Apply it.**
> In my work, a relevant real workflow is **procurement contract / invoice extraction** in B2B SaaS: an LLM reads messy PDF invoices and purchase orders and emits structured line items, totals, and vendor details that feed a finance system. The failure modes I would guard against come directly from these three systems: (1) **deterministic validation** (System 2 pattern) — extract line items and totals under strict JSON schema, then validate that `sum(line_items) == stated_total` in Python code, escalating any discrepancy for human review before it reaches the finance system; (2) **retry boundaries** (System 1 pattern) — retry only on retryable errors (rate limit, transient network), never on "missing source" or repeated validation failure, escalating `missing_source` to an accounts-payable clerk immediately (the same boundary proven in my System 1 perturbation run); (3) **timeout as data** (System 3 pattern) — when pulling vendor master data or bank details during extraction, capture timeout as a distinct outcome type and mark the extraction Incomplete rather than returning default values or stale cache, so downstream users know "we tried and failed" rather than "we checked and found nothing."
> 
> Two concrete instrumentation points that would tell me the system was degrading before a user noticed: (1) a **validator discrepancy rate** metric — `discrepancies / total_documents`, sliced by document type and by vendor, logged on every extract run and alarmed when the weekly rate rises above its baseline (this would catch the System 2 paystub pattern at scale); (2) a **calibration + completeness dashboard** — a weekly sliced reliability table (like System 1's `calibration_report`) combined with a **data-availability rate** (fraction of fields successfully extracted without timeout or missing source, sliced by field and vendor). The dashboard would surface both the System 1 pattern (confidence miscalibrated for umbrella/exclusions) and the System 3 pattern (vendor timeout increasing, late_shipment data becoming incomplete) before a customer discovered the degradation.
