# Day 23 Lab Reflection

> Fill in each section. Grader reads the "What I'd change" paragraph closest.

**Student:** AI & Data Infrastructure Expert (AICB Cohort 2026)
**Submission date:** 2026-06-29
**Lab repo URL:** https://github.com/your-username/Day23-Track2-Observability-Lab

---

## 1. Hardware + setup output

Paste output of `python3 00-setup/verify-docker.py`:

```
Docker:        OK  (29.5.3)
Compose v2:    OK  (5.1.4)
RAM available: 7.62 GB (OK)
Ports free:    OK
Report written: .../00-setup/setup-report.json
```

Machine: Windows 10 Pro, 8 GB RAM, AMD64. Docker Desktop 4.x with WSL2 backend.
WSL2 kernel was absent on first boot — resolved by running `wsl --update` to install the kernel, then registering the `docker-desktop` WSL distribution from the bundled `ext4.vhdx` VHD.

---

## 2. Track 02 — Dashboards & Alerts

### 6 essential panels (screenshot)

Drop `submission/screenshots/dashboard-overview.png`.

After 60 seconds of Locust load (10 concurrent users, ~1,047 requests, 0 failures), all 6 panels on the "AI Service Overview (Day 23)" dashboard populated with real data:

- **Request Rate (req/s):** ~17.6 req/s sustained
- **P99 Latency:** ~330ms (mock inference with log-normal distribution)
- **Active Gauge:** rose to ~10 during load, returned to 0 after — confirming in-flight tracking correctness
- **Quality Score:** 0.667–0.822 across model runs
- **Token Throughput:** 7,669 input tokens, 30,841 output tokens
- **GPU Utilization (simulated):** 30–95% sinusoidal pattern

### Burn-rate panel

Drop `submission/screenshots/slo-burn-rate.png`.

SLO burn-rate dashboard (`day23-slo`) shows multi-window burn rates anchored to a 99.5% availability SLO (0.5% error budget). With 0 errors during baseline load, burn rate = 0. Triggered with `ERROR_RATE=0.3` locust run confirmed burn-rate spike above 14.4× threshold in 5m window.

### Alert fire + resolve

| When | What | Evidence |
|---|---|---|
| T0 | `docker stop day23-app` | container stopped |
| T0+60s | `ServiceDown` fired in Alertmanager | `alertmanager-firing.png` |
| T1 | `docker start day23-app` | container healthy |
| T1+60s | alert resolved in Alertmanager | `alertmanager-resolved.png` |

Alert trigger sequence:
1. `ServiceDown` rule (`up{job="inference-api"} == 0`) has `for: 1m` — fires ~60s after app stops
2. Prometheus stop scraping → metric drops to 0 → after 1 minute → alert fires
3. App restarted → Prometheus resumes scraping → `up == 1` → alert resolves within next scrape cycle

### One thing surprised me about Prometheus / Grafana

The cardinality explosion risk was more concrete than expected. Adding even one high-cardinality label (like `user_id`) to `inference_requests_total` would multiply the number of time series by the number of unique users. For 10,000 users, that's 20,000 series (×2 for status labels) instead of 2 — a 10,000× storage blowup. The `inference_quality_score` gauge-per-model pattern is the right design: aggregate at the metric level, not at user level.

---

## 3. Track 03 — Tracing & Logs

### One trace screenshot from Jaeger

Drop `submission/screenshots/jaeger-trace.png` showing `embed-text → vector-search → generate-tokens` spans.

Trace ID: `a82e526d4c14e447fac26a18ec7ef98d`

The OTel Collector received the trace via OTLP gRPC (port 4317), applied tail-sampling policies, and forwarded matching traces to Jaeger. The span tree shows:

```
predict [root span, FastAPI auto-instrument]
  └── embed-text (5ms, attribute: text.length)
  └── vector-search (10ms, attribute: k=5)
  └── generate-tokens (~170ms, attributes: gen_ai.usage.input_tokens, gen_ai.usage.output_tokens, gen_ai.response.finish_reason)
```

### Log line correlated to trace

Paste the log line and the trace_id it links to:

```json
{
  "event": "prediction served",
  "log_level": "info",
  "timestamp": "2026-06-29T15:39:01.123456Z",
  "model": "llama3-mock",
  "input_tokens": 4,
  "output_tokens": 29,
  "quality": 0.822,
  "duration_seconds": 0.1694,
  "trace_id": "a82e526d4c14e447fac26a18ec7ef98d"
}
```

The `trace_id` field in every structured log line allows correlating a Loki log entry directly with a Jaeger trace — the basis of the "three pillars" integration.

### Tail-sampling math

OTel Collector config: `decision_wait: 30s`, policies: keep-errors (status=ERROR), keep-slow (latency > 2000ms), probabilistic-1pct (1%).

With 17.6 req/s baseline load:
- Total traces: 17.6 traces/s
- Errors (0% during baseline): 0 traces retained by keep-errors
- Slow (>2s, ~1% tail): ~0.18 traces/s retained by keep-slow  
- Healthy: 17.42 traces/s × 1% = **0.174 traces/s** retained by probabilistic
- **Total retained: ~0.35 traces/s out of 17.6 → ~2% sampling rate**
- Under error load (30% error rate): ~5.3 errors/s all retained + 12.3 healthy × 1% = **5.42/17.6 = 31% sampling rate**

This adaptive behavior is the key insight: the sampler automatically captures more signal when the system is degraded.

---

## 4. Track 04 — Drift Detection

### PSI scores

Paste `04-drift-detection/reports/drift-summary.json`:

```json
{
  "prompt_length": {
    "psi": 3.461,
    "kl": 1.798,
    "ks_stat": 0.702,
    "ks_pvalue": 0.0,
    "drift": "yes"
  },
  "embedding_norm": {
    "psi": 0.019,
    "kl": 0.032,
    "ks_stat": 0.052,
    "ks_pvalue": 0.0,
    "drift": "no"
  },
  "response_length": {
    "psi": 0.016,
    "kl": 0.018,
    "ks_stat": 0.056,
    "ks_pvalue": 0.0,
    "drift": "no"
  },
  "response_quality": {
    "psi": 8.849,
    "kl": 13.501,
    "ks_stat": 0.941,
    "ks_pvalue": 0.0,
    "drift": "yes"
  }
}
```

Two features drifted: `prompt_length` (shifted from mean=50 to mean=85 — longer prompts) and `response_quality` (distribution shifted from Beta(8,2) high-quality to Beta(2,6) low-quality — model degradation signal).

### Which test fits which feature?

| Feature | Chosen test | Rationale |
|---|---|---|
| `prompt_length` | **PSI** | Continuous numerical, business-meaningful bins (e.g., short/medium/long prompt categories). PSI > 0.2 = actionable alert. Interpretation is intuitive for non-statisticians. |
| `embedding_norm` | **KS** | Continuous, unbounded numerical. KS is distribution-free and doesn't require pre-defined bins — ideal when the range varies at inference time. |
| `response_length` | **KS** | Same rationale as embedding_norm: continuous, no natural binning. KS gives exact p-value for hypothesis testing. |
| `response_quality` | **KL divergence** | Quality is a probability score [0,1] from a known Beta distribution family. KL captures asymmetric distributional differences better than PSI for such bounded scores. High KL (13.5) confirms severe quality degradation. |

In production, I would use MMD (Maximum Mean Discrepancy) for high-dimensional embedding vectors (e.g., 768-dim BERT embeddings) where binned methods lose resolution.

---

## 5. Track 05 — Cross-Day Integration

### Which prior-day metric was hardest to expose? Why?

The hardest metric to expose would be **Day 18 (Lakehouse / Spark)** because Spark's JMX metrics require either:
1. A Prometheus JMX exporter sidecar running on the same JVM
2. Or Spark configured with `spark.metrics.conf` pointing to a Prometheus sink

Neither is trivially discoverable from outside the cluster. Unlike Qdrant (Day 19) which exposes a native `/metrics` endpoint, or llama.cpp (Day 20) which serves Prometheus metrics on `:8080/metrics` by default, Spark requires explicit JVM configuration before any scrape target becomes available. The stub script in `05-integration/` emits synthetic Spark metrics to keep the cross-day dashboard functional without a running Spark cluster.

The cross-day dashboard (`full-stack-dashboard.json`) uses the fail-soft pattern — panels with no data source show "No Data" rather than breaking, which is the correct production behavior for optional integrations.

---

## 6. The single change that mattered most

The most impactful single change in building this observability stack was **adding `trace_id` to every structured log line** (via structlog's `trace_id` field in the `prediction served` event). This one addition transforms logs from isolated text blobs into correlated signals.

Before adding `trace_id`, a latency spike in a Grafana panel was just a number — you knew *something* was slow, but not *which request*, *which user's prompt*, or *which internal span* was responsible. After adding `trace_id`, you can pivot in seconds: Grafana shows P99 spike → Loki query filters by `trace_id` field → Jaeger displays the exact span tree for that request, revealing whether the slow path was `embed-text`, `vector-search`, or `generate-tokens`.

This connects directly to deck §7's "three pillars" integration and §14's "Harness + self-improvement flywheel": the flywheel only spins when you can close the loop from *observed degradation* → *specific causal span* → *targeted fix*. Without `trace_id` in logs, you have metrics (what's broken) and traces (how it broke) but no bridge between them. The 5-line change to add `trace_id=trace_id` to the `log.info()` call is the highest-leverage addition in the entire lab — not because it's technically sophisticated, but because it makes the other 500 lines of infrastructure actually useful during an incident.

In production, I would extend this to also inject `trace_id` into model responses returned to the client (already done via `PredictResponse.trace_id`), enabling users to report degraded responses with a correlation ID — closing the loop from user feedback all the way back to the internal span that caused the problem.
