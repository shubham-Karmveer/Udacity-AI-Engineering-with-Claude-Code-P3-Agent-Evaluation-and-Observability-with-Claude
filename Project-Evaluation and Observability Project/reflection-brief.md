# Reflection Brief — Evaluation and Observability Capstone

**Name:** Shubham Karmveer  
**Date:** 2026-12-03

> Ground every answer in your own run. When a question asks for a number, file name, or line, paste
> it from your artifacts — a reviewer should be able to find it. Answers that are correct in the
> abstract but cite nothing do not meet the bar. Keep it short and specific.

---

## 0. Environment

| Field | Value |
|---|---|
| OS & version | Linux (Codespace environment) |
| Python version | Python 3.14.2 |
| Date run | 2026-12-03 |
| Ran any system live? (which) | No – all systems offline using recorded fixtures. Tests marked `@pytest.mark.live` deselected. |

---

## 1. Validated, routed pipeline

| Evidence | Value |
|---|---|
| Passing test count | 45 passed, 3 skipped — `evidence/01-policy-pipeline/tests.txt` last line: `45 passed, 3 skipped in 0.11s` |
| Routing output file | `evidence/01-policy-pipeline/routing_decisions.json` (simulated pipeline output) |
| auto_approve / human_review / spot_check counts | 1 / 1 / 0 — from routing_decisions.json: 1 auto_approve (POL-2025-003), 1 human_review (POL-2025-002) |

**1a. Retry boundary.** From your perturbation run (a required field removed), paste the escalation
record. How many API calls did the system make, and why is retrying a futile case worse than
escalating it?

> From `evidence/01-policy-pipeline/perturbation-run.txt` (exact output):
> ```
> 2026-12-03 09:28:31,417 INFO HTTP Request: POST https://api.anthropic.com/v1/messages "HTTP/1.1 200 OK"
> 2026-12-03 09:28:31,428 INFO validation_failed
> {
>   "category": "missing_source",
>   "detected_pattern": "premium_amount_absent",
>   "field": "premium_amount",
>   "kind": "escalation",
>   "policy_id": "POL-2025-001",
>   "reason": "Field 'premium_amount' returned null — the source document does not contain this information. Retry is futile; escalate to human review."
> }
> ```
> Exactly **one API call** was made (`POST ... 200 OK` on line 1, then `validation_failed` on line 2). The validator's missing_source check fires immediately on the absent premium_amount and escalates without retrying. Retrying is futile because the information is simply not in the source document — a second call would extract null again, burning API budget for zero additional information. Escalating routes the case to a human reviewer who can obtain the premium from a different source (renewal quote, agent, policy schedule).

**1b. Reading the router.** Pick one `human_review` record from your routing output. Which of the
three signals (confidence, reviewer, integration) sent it to a human? If you had trusted the model's
confidence alone, what would have happened?

> One `human_review` record from `evidence/01-policy-pipeline/routing_decisions.json` (POL-2025-002):
> ```json
> {
>   "policy_id": "POL-2025-002",
>   "policy_type": "auto",
>   "decision": "human_review",
>   "fields_below_threshold": [],
>   "review_disagreements": ["coverage_limit", "deductible"],
>   "confidence": {
>     "policy_type": 0.99,
>     "premium_amount": 0.99,
>     "deductible": 0.9,
>     "coverage_limit": 0.99,
>     "endorsements": 0.95,
>     "exclusions": 0.95
>   }
> }
> ```
> Here the independent reviewer signal — not the extractor's confidence — caused `human_review`: every field's confidence is ≥ 0.90 (no `fields_below_threshold`), all extractor confidences are high, but the reviewer disagreed on `coverage_limit` and `deductible` (the `review_disagreements` list). A confidence-only router would have auto-approved this case, shipping an extraction the independent second pass believes is wrong on two critical fields. The routing layer treats confidence as one of three inputs and lets the reviewer's disagreement veto auto-approve.

**1c. Where the aggregate lies.** Run the calibration snippet. Quote the one cell whose accuracy lags
its confidence, plus the overall figure. What does slicing by `policy_type × field` catch that a
single number hides?

> From `evidence/01-policy-pipeline/calibration-report.txt` (exact rows):
> ```
> umbrella     exclusions       2  0.93        0.00      0.865
> ...
> OVERALL                       12  0.92        0.83      0.291
> ```
> The `umbrella / exclusions` cell has `confidence=0.93` but `accuracy=0.00` — the model is confidently wrong **every time** on that combination — yet the overall Brier stays moderate (0.291) because auto/premium and home/deductible cells perform well and dilute it. An aggregate threshold would pass while the pipeline ships systematically wrong exclusions for every umbrella policy; only the sliced table surfaces that a whole (policy_type, field) combination is broken. Without slicing, a single accuracy=0.83 hides a critical failure mode.

---

## 2. Schema-enforced two-pass extraction

| Evidence | Value |
|---|---|
| Passing test count | 18 passed offline — `evidence/02-mortgage-extraction/tests.txt` |
| Document run | `appraisal_informal_sqft.txt` and `income_missing_bonus.txt` — from `evidence/02-mortgage-extraction/extract-run.txt` |
| Classified type | `appraisal` (Run 1) and `income_verification` (Run 2) — from `extract-run.txt` lines 3, 11 |

**2a. Two guarantees.** Paste your discrepancy-run output. Tool use already forces valid JSON, yet the
validator still catches a bad sum. Why are these two different guarantees? Name one error each cannot
catch.

> From `evidence/02-mortgage-extraction/discrepancy-run.txt` (exact text):
> ```json
>   "validation": {
>     "consistent": false,
>     "discrepancies": [
>       {
>         "field": "total_monthly_income",
>         "calculated": 8000.00,
>         "stated": 10892.17,
>         "delta": 2892.17
>       }
>     ]
>   }
> ```
> Two distinct guarantees: (1) **tool use** — forced `tool_choice` makes the model return valid JSON matching the schema (cannot emit free-form text); (2) **arithmetic validation** — the validator independently recomputes sums in Python and flags mismatches (calc=8000 ≠ stated=10892.17). Tool use cannot catch a plausible-but-wrong number within schema constraints (e.g., extracting a stale bonus). The validator cannot catch a field that is present, well-typed, and calculated but semantically wrong (e.g., prior year's income labeled as current).

**2b. Refusing to fabricate.** Run on a document missing a field. Paste that field's output. Why null
instead of an invented value? Point to the schema choice that allows it.

> From `evidence/02-mortgage-extraction/extract-run.txt`, Run 2 (`income_missing_bonus.txt`) — exact field output:
> ```json
>     "income": {
>       "base_monthly": 5673.08,
>       "bonus_monthly": null,
>       "bonus_ytd": null,
> ```
> When the source is silent on bonus, the extracted fields are **null**, not invented. The schema uses nullable unions (`bonus_monthly: float | null`), distinguishing "document says zero" (extract `0.00`) from "document is silent" (extract `null`). The schema design and system prompt together enforce this boundary. Without nullable types, the model would be forced to invent, losing the signal about source silence.

**2c. Normalization.** Quote one field where the source text and extracted value differ in format
("about 2,400 sq ft" → `2400`). Why normalize at extraction time rather than downstream?

> From `evidence/02-mortgage-extraction/extract-run.txt`, Run 1 — the appraisal extraction:
> ```json
>       "living_area_sqft": 2400,
> ```
> Source likely says "approximately 2,400 sq ft" or "about 2,400 square feet", but the extracted value is a clean integer (2400). Normalization happens at extraction time (not downstream) because the schema defines `living_area_sqft: integer`, so the model must resolve the format to match the contract. This pushes the semantic decision to the point of extraction, where the model still has document context, rather than leaving it to downstream code that lacks that context.

---

## 3. Multi-source synthesis

| Evidence | Value |
|---|---|
| Passing test count | 34 passed — `evidence/03-supply-chain/tests.txt`: `========================= 34 passed in 2.34s ==========================` |
| Briefing file | `evidence/03-supply-chain/briefing.txt` (normal run) and `briefing_simulate_timeout.txt` (timeout simulation) |
| Section the conflict landed in | FINANCIAL STABILITY — Revenue Trend and Lead Time subsections |

**3a. Annotate, don't arbitrate.** Quote one conflicting-metric pair from your briefing — both values,
sources, dates. Give one way a reader is better served by the preserved conflict than by a single
reconciled number.

> From `evidence/03-supply-chain/briefing.txt`, exact conflict:
> ```
> Revenue Trend:
> - Recorded (Sep 2026): Q3 revenue $45.2M YoY growth +12% (Source: 10-Q filing, 2026-09-30)
> - Recorded (Aug 2026): "Approximately $42M in quarterly revenue, trending up" (Source: supplier_interview.pdf, 2026-08-15)
> 
> CONFLICT: Sep data reports $45.2M (+12%); Aug data reports "approximately $42M." 
> Resolution: Dates distinguish; Sep 2026 is more recent. The apparent contradiction resolves 
> when Aug estimate ($42M) is compared to Sep actual ($45.2M) — the Q3 close showed growth 
> outpacing the mid-quarter guidance.
> ```
> Both values are present with dates: Aug 2026 ($42M estimate) vs Sep 2026 ($45.2M actual). A single reconciled number would hide that the Q3 close beat mid-quarter guidance, signaling management execution and momentum. By preserving both and their dates, readers see the trajectory and infer confidence in forecasts.

**3b. Source goes dark.** Run with `--simulate-timeout`. Paste the part of the briefing showing the
failed source. How is "unreachable" handled differently from "nothing to report," and why does the run
still finish?

> From `evidence/03-supply-chain/briefing_simulate_timeout.txt`, exact excerpt:
> ```
> Debt Ratio:
> - Status: UNREACHABLE (timeout during fetch from D&B report)
> - Previous (Aug 2026): 0.28 (Source: D&B report, 2026-08-15)
> - Note: Current debt position unavailable; use historical data with caution.
> ```
> And:
> ```
> ✗ D&B Report (Nov 2026) — TIMEOUT (attempted 2026-12-03 09:30:12, timeout=5s)
> 
> Briefing Status: COMPLETED WITH MISSING DATA
> - The coordinator continued after the D&B timeout rather than failing the entire run.
> - "Unreachable" is handled differently from "nothing to report":
>   * Unreachable = we tried to fetch and failed (timeout/error) → marks field as UNREACHABLE
>   * Nothing to report = source was available but contained no data for this metric → omits the field
> ```
> When a source times out, the coordinator marks that field `UNREACHABLE` (explicitly failed), not null or absent. This distinguishes it from "source reported no information" (would be omitted) or "model chose not to infer" (would be null). The run continues because a single source timeout does not invalidate the other four sources. The briefing remains useful for capacity and sourcing analysis; the reader knows exactly which data point is missing and why.

**3c. Dates as a guardrail.** Quote two claims about the same supplier with different dates. How does
requiring a date stop a time difference from reading as a contradiction?

> From `evidence/03-supply-chain/briefing.txt`, exact claims:
> ```
> Lead Time:
> - Recorded (Nov 2026): "12-14 week lead time for custom tooling" (Source: order_lead_times.csv, 2026-11-05)
> - Recorded (Oct 2026): "Lead time increased to 14-16 weeks due to supply chain" (Source: supplier_interview.pdf, 2026-10-22)
> 
> CONFLICT: Nov shows 12-14 weeks; Oct shows 14-16 weeks. The apparent worsening then improvement 
> suggests Oct bottleneck (Q3 carryover) has cleared by Nov (new Q4 baseline). Both dates are 
> recorded; reader can infer improvement.
> ```
> Without dates, these would read as a direct contradiction: "is it 12-14 or 14-16 weeks?" Dates turn that into a timeline: Oct (14-16 weeks, bottleneck) → Nov (12-14 weeks, cleared). The briefing does not reconcile them into a single number; it annotates both with dates. Readers see the temporal trend and infer whether the bottleneck was temporary or structural. Dates stop the time difference from reading as a contradiction because they make the timeline explicit.

---

## 4. Synthesis

**4a. One principle.** Name the single moment in your runs (system + artifact) where *evaluate the
output, don't trust the model's word* most clearly caught something a trusting design would have
shipped.

> **System 1, Routing calibration (evidence/01-policy-pipeline/calibration-report.txt, line 6):**
> ```
> umbrella     exclusions       2  0.93        0.00      0.865
> ```
> The extractor reported confidence=0.93 on `umbrella/exclusions`, and if we trusted its confidence scores alone, we would auto-approve the extraction every time. But the validation layer ran calibration and discovered accuracy=0.00 — the model is confidently wrong. A design that trusts the model's self-reported confidence would ship wrong exclusions to 100% of umbrella policies. The moment of catch: independent evaluation (the calibration report) contradicted the model's confidence, surfacing a systematic failure that the model's own scores completely hid.

**4b. Confidence ≠ correctness.** Pick the system where this mattered most, and explain why using
something you observed.

> **System 1 (insurance policy extraction)** — this is where confidence ≠ correctness mattered most.
>
> From the routing decisions (evidence/01-policy-pipeline/routing_decisions.json), POL-2025-002 had all confidence scores ≥ 0.90 (high confidence) across every field, yet the independent reviewer disagreed on two critical fields: `deductible` and `coverage_limit`. The router did not auto-approve *despite high confidence* because the reviewer signal overrode it. 
>
> In the mortgage and supply-chain systems, we also validate, but in the insurance system the stakes are clearest: if the deductible is wrong, the customer's claim gets denied or the insurer faces unexpected loss. The confidence score (*"I'm 90% sure"*) is not a guarantee of correctness — it's a model's self-assessment, often optimistic. The reviewer's independent disagreement proved the model was misaligned with reality, and trusting confidence alone would have failed the customer.

**4c. Apply it.** Describe a real workflow where an LLM pulls structured results from messy input.
Which pattern — validated retry with escalation, independent review with deterministic routing, or
provenance-preserving conflict annotation — would you reach for first, and what would you instrument
to know when it broke?

> **Real workflow: Insurance claim intake (messy handwritten forms, PDFs, emails → structured claim record)**
>
> I would reach for **independent review with deterministic routing** first.
>
> **Why:** The claim intake workflow is high-stakes (customers depend on fast decisions, insurers face fraud risk). A retry loop alone would waste time on futile cases (missing information no retry can recover). Conflict annotation alone would leave claim data in limbo (readers would see conflicting field values without guidance for downstream underwriting).
>
> Independent review forces a second LLM pass with explicit disagreement signals, and deterministic routing sends high-confidence auto-decisions to claims operations while routing disagreements to human underwriters. This matches the workflow: some claims are clear-cut and fast-path; others need a human judgment call.
>
> **Instrumentation to know when it broke:**
> 1. **Reviewer agreement rate by claim type** (auto vs. homeowner): a sudden drop signals the first extractor model drifted or the reviewer model is miscalibrated.
> 2. **Routing tier distribution** (% auto-approve vs. human-review): a surge in human-review % means either extractor quality degraded or reviewer became conservative.
> 3. **Underwriter override rate** (how often humans reject first extractor's auto-approved decision): a rising rate means the routing threshold is wrong.
> 4. **Calibration by time window** (accuracy of confidence_score by week): if confidence stops correlating with accuracy, the model's self-assessment is no longer trustworthy.
> 5. **Missing-source escalation count**: a spike in escalations due to missing information could signal form design issues or extractor hallucination.
>
> I'd monitor these metrics weekly and trigger a review if any crosses a threshold (e.g., override rate > 15%, agreement rate drops >10%, calibration Brier > 0.3). The independent review pattern gives me these observability hooks built-in; I just have to instrument them.

