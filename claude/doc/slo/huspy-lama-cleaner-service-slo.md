# Huspy Lama Cleaner Service — SLOs, SLIs & Reliability Score

**Status:** Draft for review | **Owner:** Unknown — no owning team identifiable from the repo or Datadog service catalog; flagged in Open Questions | **Last updated:** 2026-07-24
**Domain boundary:** The whole `huspy-lama-cleaner-service` repo — a forked, near-unmodified copy of the open-source [Sanster/lama-cleaner](https://github.com/Sanster/lama-cleaner) AI image-inpainting tool, packaged as a single synchronous Flask API (`lama_cleaner/server.py`) plus a React client, deployed via `docker-compose.yml`/Jenkins/ArgoCD as `huspy-lama-cleaner-service`. This is **not a business domain** in the sense of Properties/Listing or Mortgage — it is a single-purpose infrastructure/utility service with no discoverable Huspy-specific business logic, no identified owning team, and no confirmed caller. It is scoped here as its own "domain" (service = domain) because the scan found no broader business-domain framing it maps to; see §8 for the recommendation to confirm this framing with a human before investing further.

---

## 1. Critical User Flows

| Flow | Description | Source (route/controller/event scanned) |
|---|---|---|
| Image Inpainting | The sole business-value-delivering flow: accepts an image + mask + inference config, runs synchronous CPU/GPU model inference, returns the processed (object/text/watermark-removed) image. | `POST /inpaint` — `lama_cleaner/server.py:80-133`; dispatches to `lama_cleaner/model_manager.py:36-37` and per-strategy inference in `lama_cleaner/model/base.py:49-150` |
| Switch Active Model | Administrative flow that mutates the single global in-memory model instance used by *all* concurrent Image Inpainting requests. A bad or unsupported target silently or explicitly breaks the primary flow going forward. | `POST /model` — `lama_cleaner/server.py:146-156`; mutation logic in `ModelManager.switch`, `lama_cleaner/model_manager.py:39-46` |

Out of scope / not treated as Critical User Flows (trivial reads or GUI-only plumbing, not business-critical): `GET /model` (`server.py:136-138`), `GET /model_downloaded/<name>` (`server.py:141-143`), `GET /` static index (`server.py:159-161`), `GET /inputimage` (`server.py:164-176`, only relevant to desktop-GUI mode, not the deployed web-service use case). No event/messaging surface exists in this repo (no Kafka/SQS/RabbitMQ/Celery/cron) — confirmed by exhaustive search; this section would otherwise need N/A.

> ⚠️ This flow list is a scan-derived proposal, not confirmed by a domain PO/engineer (none was available this round). See §8.

## 2. Flow Criticality & Weights

**No real Datadog Exposure data exists for this service** — confirmed via three independent Datadog checks (service catalog search, `aggregate_spans` over 30 days, `search_datadog_logs` over 7 days), all returning zero results, re-verified live in this session (`search_datadog_services` with `name:*lama*` → no data). All scores below are **estimates**, standing in for a PO/eng-lead judgment call that was not available this round.

| Flow | Impact (1-3) | Exposure (1-3) | Sensitivity (1-3) | Score | Weight |
|---|---|---|---|---|---|
| Image Inpainting | 3 | 2 | 1 | 6 | 0.60 |
| Switch Active Model | 2 | 1 | 1 | 4 | 0.40 |

**Rationale per flow (all estimates — unconfirmed):**
- **Image Inpainting** — Impact: **High (3)** — it is the entire product function of this service; if it fails, 100% of the service's business value is lost for whatever caller depends on it (likely a property-photo touch-up/watermark-removal use case, per repo naming, but the actual caller/integration is undiscoverable from this repo or Datadog — see §8). Exposure: **Medium (2, estimate)** — no real traffic data exists; scored above "Low" because it appears to be invoked programmatically by another system (not an end-user-facing high-volume page), but below "High" absent any evidence of heavy call volume. Sensitivity: **Low (1)** — processes images only; no PII, financial data, regulated data, or irreversible action is evident in the code.
- **Switch Active Model** — Impact: **Medium (2)** — a failed or misdirected switch doesn't fail immediately but silently degrades or breaks *all* subsequent Image Inpainting calls (global mutable state, no per-request isolation — `model_manager.py:39-46`), so its blast radius is real even though it's an admin action. Exposure: **Low (1, estimate)** — expected to be called rarely (configuration/admin action, not part of the steady-state request path). Sensitivity: **Low (1)** — no regulated/financial/PII concern.

> ⚠️ All scores above are proposals pending confirmation by the domain PO/engineer — see "Open Questions."

## 3. SLIs per Flow

| Flow | SLI | Type | Definition | Measurement | Weight | Rationale |
|---|---|---|---|---|---|---|
| Image Inpainting | Request Availability | Availability | % of `/inpaint` requests that return a successful (non-5xx) response out of all `/inpaint` requests received | Ratio | 0.45 | Highest weight: the handler (`server.py:80-133`) has **no try/except at all** — any corrupt image, unsupported form field, or model exception is an unhandled 500. This is a confirmed, high-severity, easily-detectable gap (not a hypothetical risk). |
| Image Inpainting | End-to-End Request Latency | Latency (p95) | % of `/inpaint` requests completing (request received → response sent, including image decode/resize/encode, not just model inference) under a duration threshold | p95 | 0.30 | Inference is synchronous, CPU-capable-only per the deployed `docker-compose.yml` config (`--device=cpu`), so slow requests are plausible and directly affect whatever caller/user is waiting on the response. p95 chosen per playbook default; no evidence tail latency (p99) is uniquely business-critical here (no payment/legal deadline attached to this flow), so p95 is appropriate, not p99. |
| Image Inpainting | Output Structural Correctness | Correctness | % of successful `/inpaint` responses returning a well-formed, non-empty, decodable image matching the expected output dimensions | Ratio | 0.25 | Weighted lowest of the three **not because correctness matters less in principle** (the rule of thumb is Correctness ≥ Availability), but because this is only a *structural* proxy (no true visual/perceptual quality check is feasible without a human or ML-based judge, and none is proposed here) — a weak signal until a real correctness definition is agreed with a PO. Freshness is N/A for this flow — it is a synchronous request/response call with no persisted data whose staleness would matter. |
| Switch Active Model | Switch Availability | Availability | % of `POST /model` requests that return success (not 403 for unsupported name, not an unhandled 500) out of all `POST /model` requests | Ratio | 0.60 | An admin action failing outright is immediately actionable; weighted majority because it's the more common/likely failure mode of the two SLIs for this flow. |
| Switch Active Model | Switch Correctness | Correctness | % of successful switches where a subsequent `GET /model` (or the very next `/inpaint` call) actually reflects the requested model | Ratio | 0.40 | The dangerous failure mode isn't a loud error — it's a switch that *reports* success but the wrong model stays active (concurrency-unsafe global mutation, `model_manager.py:39-46`), silently corrupting every subsequent Image Inpainting call. High detectability risk (silent) justifies non-trivial weight despite being the secondary SLI. |

### Sub-flow granularity

| Flow | Sub-dimension | Tracked as | Justification |
|---|---|---|---|
| Image Inpainting | `model:{lama,ldm,zits,mat,fcf}` | Tag on parent metric | Different models (`lama_cleaner/model/{lama,ldm,zits,mat,fcf}.py`) have materially different latency/failure profiles, but all serve the same business function — default-to-tag per playbook guidance; none has been shown to carry majority volume or its own SLA. |
| Image Inpainting | `hd_strategy:{ORIGINAL,RESIZE,CROP}` (`HDStrategy` enum, `lama_cleaner/schema.py:6-9`) | Tag on parent metric | Strategy affects latency/memory footprint materially (`model/base.py:49-150`) but is a request-time parameter, not a distinct business flow. |

## 4. SLO Targets

**No historical performance data exists for any SLI below** (confirmed absent in Datadog — see §2). Per playbook Step 5, every target is marked **"needs baseline"** rather than invented. Once instrumentation (§7) ships and a real 28-day window of data accumulates, a PO/eng lead should set targets using Step 5 methods 1 (historical baseline, once data exists) or 4 (industry benchmark, as an interim placeholder only) — not this document.

| Flow | SLI | Target | Window | Method used | Current baseline (if known) |
|---|---|---|---|---|---|
| Image Inpainting | Request Availability | needs baseline | rolling 28 days (proposed) | Needs baseline — no historical data; Step 5 method 4 (industry benchmark) applicable only once instrumentation lands | None — 0 APM spans/logs found (30d/7d Datadog checks) |
| Image Inpainting | End-to-End Request Latency (p95) | needs baseline | rolling 28 days (proposed) | Needs baseline | None — only proxy signal is an unstructured, model-inference-only duration log line (`server.py:116`), not a full-request metric, not queryable |
| Image Inpainting | Output Structural Correctness | needs baseline | rolling 28 days (proposed) | Needs baseline | None — no correctness instrumentation exists at all |
| Switch Active Model | Switch Availability | needs baseline | rolling 28 days (proposed) | Needs baseline | None — no instrumentation on `/model` route at all |
| Switch Active Model | Switch Correctness | needs baseline | rolling 28 days (proposed) | Needs baseline | None |

## 5. Reliability Score Model

```
SLO Attainment (per SLI) = min(actual_performance / target, 1.0)   // capped at 1.0
Flow Score               = Σ (SLI Weight × SLI Attainment)
Domain Reliability Score = 100 × Σ (Flow Weight × Flow Score)
```

**Current real Reliability Score: cannot be computed.** Zero of the five SLIs above have either a real target (§4: all "needs baseline") or real actual-performance data (§2/§6: confirmed zero Datadog spans/logs for this service). Any number produced today would be fabricated, which the playbook and task instructions explicitly prohibit. The honest status is: **Reliability Score = not computable — 0/5 SLIs instrumented, 0/5 targets set.**

**Illustrative worked example only (100% hypothetical placeholder values, NOT real data — shown purely to demonstrate the mechanics for when real data exists):**

Assume, hypothetically, Image Inpainting reached 99.0% availability (target 99.5% → attainment 0.995), p95 latency of 6s vs. a hypothetical 5s target (attainment 0.833), and 97% structural correctness vs. a hypothetical 99% target (attainment 0.980); and Switch Active Model reached 99.5% availability (target 99.5% → attainment 1.0) and 98% switch correctness (target 99% → attainment 0.990):

- Image Inpainting Flow Score = 0.45(0.995) + 0.30(0.833) + 0.25(0.980) = 0.448 + 0.250 + 0.245 = **0.943**
- Switch Active Model Flow Score = 0.60(1.0) + 0.40(0.990) = 0.600 + 0.396 = **0.996**
- Hypothetical Domain Reliability Score = 100 × [0.60(0.943) + 0.40(0.996)] = 100 × [0.566 + 0.398] = **96.4/100 (illustrative only — not a real measurement)**

## 6. Data Sources & Instrumentation Gaps

| Flow | SLI | Data source | Status | Gap / action needed |
|---|---|---|---|---|
| Image Inpainting | Request Availability | None today; proposed: Datadog APM/StatsD counter from Flask handler | Missing | Wrap `POST /inpaint` (`lama_cleaner/server.py:80-133`) in try/except; emit success/error counters tagged by model & hd_strategy. Currently any exception is an unhandled 500 with no capture at all. |
| Image Inpainting | End-to-End Request Latency | Partial: `logger.info(f"process time: {(time.time()-start)*1000}ms")` at `lama_cleaner/server.py:116` | Partial | This only times model inference (excludes image decode/resize/encode and network I/O), is an unstructured text log (not a metric/tag), and is not persisted/queryable in Datadog today. Needs replacement with a full-request Datadog distribution metric wrapping the entire handler. |
| Image Inpainting | Output Structural Correctness | None | Missing | No validation of output image exists anywhere in the codebase. Needs a lightweight post-inference structural check (valid decode, expected dimensions) emitting a counter; true perceptual/quality correctness is out of scope without a PO-defined rubric. |
| Switch Active Model | Switch Availability | None | Missing | No logging at all on `POST /model` / `GET /model` routes (`server.py:136-156`). Needs success/error counters. |
| Switch Active Model | Switch Correctness | None | Missing | Needs a check comparing the requested model name against `ModelManager`'s active model post-switch (`model_manager.py:39-46`), emitted as a counter. |

Additional cross-cutting gap: **the service does not appear in the Datadog service catalog at all** (re-confirmed live this session), meaning even basic host/container-level infra metrics (CPU/memory/restarts) may not be tagged/discoverable under this service name — this should be fixed as part of onboarding, independent of the SLI work above.

## 7. Datadog Implementation Plan

### 7.1 Metrics to define

| Metric name | Type (count/gauge/distribution) | Tags | Source | Status |
|---|---|---|---|---|
| `lama_cleaner.inpaint.request.count` | count | `status:2xx\|5xx`, `model`, `hd_strategy` | New — emit from `lama_cleaner/server.py:80-133` handler | New |
| `lama_cleaner.inpaint.request.duration` | distribution | `model`, `hd_strategy` | New — replace/augment the ad-hoc log at `lama_cleaner/server.py:116`; must wrap full handler, not just inference | New |
| `lama_cleaner.inpaint.output.valid` | count | `model`, `hd_strategy` | New — post-inference structural check in `lama_cleaner/server.py` after line 115 | New |
| `lama_cleaner.model_switch.count` | count | `status:success\|error`, `target_model` | New — emit from `lama_cleaner/server.py:146-156` | New |
| `lama_cleaner.model_switch.confirmed` | count | `target_model`, `matched:true\|false` | New — compare `ModelManager` active model post-switch, `lama_cleaner/model_manager.py:39-46` | New |

No existing Datadog/APM/StatsD library is present in this repo's dependencies today (`requirements.txt`) — `ddtrace` (or `datadog` dogstatsd client) needs to be added as a new dependency before any of the above can be emitted.

### 7.2 Datadog SLO objects

| SLO name | Underlying query | Target | Window | Notes |
|---|---|---|---|---|
| `image-inpainting.availability` | `sum:lama_cleaner.inpaint.request.count{status:2xx}.as_count() / sum:lama_cleaner.inpaint.request.count{*}.as_count()` | needs baseline | 28d | Create only after §7.1 metrics ship and ~28 days of real data accumulate |
| `image-inpainting.latency.p95` | `p95:lama_cleaner.inpaint.request.duration{*}` | needs baseline | 28d | |
| `image-inpainting.correctness` | `sum:lama_cleaner.inpaint.output.valid{valid:true}.as_count() / sum:lama_cleaner.inpaint.output.valid{*}.as_count()` | needs baseline | 28d | |
| `switch-model.availability` | `sum:lama_cleaner.model_switch.count{status:success}.as_count() / sum:lama_cleaner.model_switch.count{*}.as_count()` | needs baseline | 28d | |
| `switch-model.correctness` | `sum:lama_cleaner.model_switch.confirmed{matched:true}.as_count() / sum:lama_cleaner.model_switch.confirmed{*}.as_count()` | needs baseline | 28d | |

### 7.3 Monitors & Alerts

| Monitor name | Type | Condition | Threshold | Notify |
|---|---|---|---|---|
| `huspy-lama-cleaner: inpaint error rate spike` | Metric | 5m rolling error ratio on `lama_cleaner.inpaint.request.count{status:5xx}` | > 5% (proposed — needs baseline to tune) | Owning team channel (TBD — see §8) |
| `huspy-lama-cleaner: inpaint SLO burn` | SLO burn alert | Error budget burn rate on `image-inpainting.availability` | > 2x over 1h (proposed) | Owning team channel (TBD) |
| `huspy-lama-cleaner: model switch mismatch` | Metric | Any `lama_cleaner.model_switch.confirmed{matched:false}` event | ≥ 1 occurrence | Owning team channel (TBD) |

### 7.4 Dashboard
- Dashboard name: **Huspy Lama Cleaner Service — Reliability**
- Widgets: per-flow SLO attainment (Image Inpainting, Switch Active Model), error budget remaining per SLI, domain Reliability Score rollup (once computable), p95 latency trend, availability trend, breakdown by `model` and `hd_strategy` tags, model-switch mismatch event log.

### 7.5 Implementation task list (hand-off to a coding agent)
1. [ ] Add `ddtrace` (or `datadog` dogstatsd client) as a dependency and configure the Datadog Agent/APM env vars in `docker-compose.yml` and the Helm chart referenced by the `Jenkinsfile` pipeline, so this service becomes visible in the Datadog service catalog at all.
2. [ ] Wrap `POST /inpaint` (`lama_cleaner/server.py:80-133`) in try/except; emit `lama_cleaner.inpaint.request.count` tagged by status/model/hd_strategy.
3. [ ] Replace the unstructured duration log at `lama_cleaner/server.py:116` with a `lama_cleaner.inpaint.request.duration` distribution metric covering the full request (decode → inference → encode).
4. [ ] Add a structural output-validity check after inference (`lama_cleaner/server.py`, after line 115) and emit `lama_cleaner.inpaint.output.valid`.
5. [ ] Instrument `POST /model` (`lama_cleaner/server.py:146-156`) with `lama_cleaner.model_switch.count` (status tag) and `lama_cleaner.model_switch.confirmed` (post-switch verification against `model_manager.py:39-46`).
6. [ ] After ~28 days of real data, set real SLO targets (§4) using Step 5 methods 1/2/3 and create the Datadog SLO objects in §7.2.
7. [ ] Build the dashboard in §7.4.
8. [ ] Configure the monitors in §7.3 once thresholds can be tuned against real data.
9. [ ] Separately from SLO work: identify and register the actual owning team and the calling system(s) for this service (see §8) — required before monitor/alert routing (§7.3) can be assigned to a real channel.

## 8. Open Questions / Assumptions

All of the following are unconfirmed proposals made in the absence of a human PO/eng lead this round, plus real risks/gaps the scan surfaced that deserve human attention:

- **Framing itself is unconfirmed**: this document treats the whole repo as a single "domain" because no broader Huspy business domain was discoverable from the repo. A human should confirm whether this service should instead be folded into whatever domain actually calls it (e.g. Properties/Listing, if it's used for property-photo touch-ups) once that caller is identified.
- **Owning team is unknown** — not in the Jenkinsfile, README (which is 100% unmodified upstream OSS boilerplate), or the Datadog service catalog (service doesn't exist there). Needs a human to confirm before any alert routing (§7.3) or review cadence (§9) can be finalized.
- **The actual caller/integration point of this service is not identifiable** from the repo or Datadog (service has zero spans/logs). This should be resolved before scoring Exposure with any confidence — the Exposure=2 (Image Inpainting) / Exposure=1 (Switch Active Model) estimates in §2 are guesses, not measurements.
- **All Flow Impact/Exposure/Sensitivity scores (§2), all SLI weights (§3), and all SLO targets (§4) are unconfirmed estimates/placeholders** — none have been validated by a PO, eng lead, or real Datadog data, per the explicit instruction that this run has no human available. Every number in §2–§5 should be treated as a starting draft, not a commitment.
- **Real gap/risk — no error handling on the core flow**: `POST /inpaint` (`server.py:80-133`) has no try/except; any malformed input or model failure is an unhandled 500. This is a genuine reliability bug, independent of the SLO work, worth a human's attention regardless of whether this SLO effort proceeds.
- **Real gap/risk — unsafe concurrency on model switching**: the single global `ModelManager` instance (`model_manager.py:39-46`) is mutated by `POST /model` with no locking/versioning against in-flight `/inpaint` requests — a race condition that could cause requests to silently run against an unexpected model mid-switch. Worth flagging as a correctness bug, not just an SLI gap.
- **Real risk — repo staleness**: last commit is from 2023-01-16 (~3.5 years stale as of this writing), and the service has zero Datadog footprint. Before investing engineering effort in the instrumentation plan (§7), a human should confirm this service is actually still deployed and receiving production traffic at all — it's equally plausible it has been quietly decommissioned or superseded, in which case this entire SLO effort would be moot.
- **Correctness SLI is a weak proxy** (§3): the proposed "Output Structural Correctness" SLI only checks the response is a valid, well-formed image — it says nothing about whether the inpainting result is visually correct/high-quality. A real correctness definition (possibly requiring human review or an ML-based quality judge) should be worked out with a PO before this SLI is trusted for error-budget decisions.

## 9. Review Cadence & Ownership
- **Monthly:** TBD — no owning team identified (see §8); should default to whichever team is confirmed to own this service, or Huspy's AI/ML-platform group if it remains unowned.
- **Quarterly:** TBD — same owner as above should re-validate the flow list, weights, and SLO targets once real Datadog data exists to re-derive them from Step 5 method 1 (historical baseline) rather than the placeholders in this draft.
- **On incident:** TBD — cannot be assigned until an owning team is confirmed (§8). Until then, any `/inpaint` outage would have no defined responder based on the evidence gathered.
