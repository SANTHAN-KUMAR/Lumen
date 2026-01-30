# Lumen Technical Design Document

**Deep Technical Specification for Implementation**

---

## 1. System Overview

Lumen is a network diagnostics agent that provides statistically rigorous anomaly detection through:
- **Bayesian hierarchical baseline estimation**
- **Physics-informed latency modeling**
- **Multi-source population prior fusion**
- **CUSUM-based residual anomaly detection**

---

## 2. Statistical Framework

### 2.1 Distributional Assumptions

Network RTT follows heavy-tailed distributions. We model in log-space:

```
log(RTT) ~ Normal(μ, σ²)
```

This captures:
- Multiplicative noise (percentage-based variance)
- Long right tail (occasional spikes)
- Positive-only values (RTT > 0)

**Implication:** All baseline calculations operate on log-transformed RTT.

### 2.2 Hierarchical Bayesian Model

Four-level hierarchy:

```
Level 0: Global        θ_global ~ Normal(μ₀, σ₀²)
Level 1: ISP           θ_isp | θ_global ~ Normal(θ_global, σ₁²)
Level 2: Region        θ_region | θ_isp ~ Normal(θ_isp, σ₂²)
Level 3: Individual    θ_you | θ_region ~ Normal(θ_region, σ₃²)
```

**Prior Construction:**
- Bundled priors provide `θ_region` (from M-Lab, RIPE, Cloudflare)
- User observations update `θ_you`

**Posterior Update (Conjugate Normal):**

Given prior `θ ~ N(μ_prior, σ²_prior)` and observations `x₁...xₙ` with known variance `σ²_obs`:

```
μ_posterior = (μ_prior/σ²_prior + Σxᵢ/σ²_obs) / (1/σ²_prior + n/σ²_obs)
σ²_posterior = 1 / (1/σ²_prior + n/σ²_obs)
```

**Weight Transition:**
- Day 1: Prior dominates (prior weight ≈ 0.9)
- Day 7: Balanced (prior weight ≈ 0.5)
- Day 30: Observations dominate (prior weight ≈ 0.1)

### 2.3 Multi-Source Prior Fusion

Sources provide estimates with uncertainty:
- M-Lab: (μ₁, σ₁², n₁)
- RIPE: (μ₂, σ₂², n₂)
- Cloudflare: (μ₃, σ₃², n₃)

**Bayesian Meta-Analysis:**

```
Precision: τᵢ = 1/σᵢ²
Weight: wᵢ = τᵢ (or adjusted for known source reliability)

μ_fused = Σwᵢμᵢ / Σwᵢ
σ²_fused = 1 / Σwᵢ
```

**Source Disagreement Metric:**

```
I² = max(0, (Q - df) / Q)
where Q = Σwᵢ(μᵢ - μ_fused)², df = k-1
```

If I² > 0.5, sources disagree significantly → widen confidence interval.

### 2.4 Credible Intervals

All outputs include 95% credible intervals:

```
CI_95 = [μ_posterior - 1.96×σ_posterior, μ_posterior + 1.96×σ_posterior]
```

For log-normal baseline, transform back:

```
RTT_median = exp(μ_posterior)
RTT_CI = [exp(μ - 1.96σ), exp(μ + 1.96σ)]
```

---

## 3. Physics-Informed Model

### 3.1 RTT Decomposition

```
RTT_observed = RTT_baseline + Δ_queuing + Δ_contention + ε
```

Where:
- `RTT_baseline`: Bayesian posterior estimate
- `Δ_queuing`: Expected delay from bandwidth utilization
- `Δ_contention`: Expected delay from WiFi congestion
- `ε`: Unexplained residual (anomaly signal)

### 3.2 Queuing Delay Model

M/M/1 approximation for router/gateway delay:

```
Δ_queuing = 1 / (C - λ)
```

Where:
- `C`: Link capacity (from historical bandwidth max or MCS rate)
- `λ`: Current arrival rate (observed throughput)

**Practical formula:**

```
ρ = utilization = throughput / capacity
Δ_queuing = base_delay × ρ / (1 - ρ)    for ρ < 0.9
Δ_queuing = base_delay × 10             for ρ ≥ 0.9 (saturation)
```

### 3.3 WiFi Contention Model

CSMA/CA backoff estimation:

```
Δ_contention = f(channel_busy_fraction)
```

Approximation:

```
If channel_busy < 0.3: Δ_contention ≈ 0
If channel_busy 0.3-0.7: Δ_contention ≈ 5ms × (busy - 0.3) / 0.4
If channel_busy > 0.7: Δ_contention ≈ 5ms + 20ms × (busy - 0.7) / 0.3
```

### 3.4 Residual Calculation

```
RTT_expected = RTT_baseline + Δ_queuing + Δ_contention
RTT_residual = log(RTT_observed) - log(RTT_expected)
```

Standardized residual:

```
z = RTT_residual / σ_residual
```

Where `σ_residual` is estimated from recent residual variance.

---

## 4. Anomaly Detection

### 4.1 CUSUM Control Chart

Two-sided CUSUM on standardized residuals:

```
C⁺ₜ = max(0, C⁺ₜ₋₁ + zₜ - k)    # Detects increase
C⁻ₜ = max(0, C⁻ₜ₋₁ - zₜ - k)    # Detects decrease
```

Parameters:
- `k = 0.5`: Slack parameter (half standard deviation)
- `h = 5.0`: Decision threshold (5 standard deviations)

**Alert Condition:**

```
if C⁺ₜ > h: DEGRADATION_DETECTED
if C⁻ₜ > h: IMPROVEMENT_DETECTED
```

### 4.2 Changepoint Detection (BOCD)

Bayesian Online Changepoint Detection for regime identification:

```
P(rₜ | x₁:ₜ) ∝ P(xₜ | rₜ, x₁:ₜ₋₁) × P(rₜ | rₜ₋₁) × P(rₜ₋₁ | x₁:ₜ₋₁)
```

Where `rₜ` = run length (time since last changepoint).

**Run-length distribution:**
- Growth: `P(rₜ = rₜ₋₁ + 1) = 1 - H(rₜ₋₁)`
- Changepoint: `P(rₜ = 0) = H(rₜ₋₁)`
- Hazard function: `H(r) = 1/λ` (constant hazard, λ = expected run length)

**Output:** Probability distribution over run lengths; mode indicates time since last change.

### 4.3 Confidence Scoring

For each anomaly, compute:

```
P(anomaly) = 1 - P(z within normal range)
           = 2 × (1 - Φ(|z|))    where Φ = normal CDF
```

Confidence levels:
- `P > 0.95`: HIGH confidence
- `P > 0.80`: MEDIUM confidence  
- `P > 0.60`: LOW confidence

---

## 5. Telemetry Collection

### 5.1 TCP Metrics

**Linux (tcp_info via getsockopt):**

| Field | Meaning |
|-------|---------|
| `tcpi_rtt` | Smoothed RTT (μs) |
| `tcpi_rttvar` | RTT variance (μs) |
| `tcpi_retransmits` | Retransmit count |
| `tcpi_lost` | Packets lost |
| `tcpi_snd_cwnd` | Congestion window |

**Collection Method:**
- Hook TCP socket establishment via eBPF
- Read tcp_info at 1Hz for active connections
- Aggregate across connections: weighted mean by packet count

### 5.2 WiFi Metrics

**Linux (nl80211 via netlink):**

| Metric | Interface |
|--------|-----------|
| RSSI | `NL80211_BSS_SIGNAL_MBM` |
| Channel | `NL80211_ATTR_WIPHY_FREQ` |
| Channel Width | `NL80211_ATTR_CHANNEL_WIDTH` |
| MCS Rate | `NL80211_RATE_INFO_MCS` |
| Station Info | `NL80211_CMD_GET_STATION` |

**Channel Busy Time:**
- Poll survey data: `NL80211_CMD_GET_SURVEY`
- Fields: `time`, `time_busy`, `time_rx`, `time_tx`
- Calculate: `busy_fraction = time_busy / time`

### 5.3 System Metrics

| Metric | Source (Linux) |
|--------|----------------|
| CPU utilization | `/proc/stat` |
| Memory usage | `/proc/meminfo` |
| Power state | `/sys/class/power_supply/` |
| Thermal | `/sys/class/thermal/` |

---

## 6. Storage Design

### 6.1 Write Optimization

**Problem:** 1Hz sampling = 86,400 writes/day → SSD wear concern.

**Solution:** WAL mode + batch commits:

```
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
```

Batch inserts every 60 seconds (60 samples per transaction).

### 6.2 Retention Policy

| Data Type | Retention | Purpose |
|-----------|-----------|---------|
| Raw samples | 24 hours | Debugging, fine-grained analysis |
| Minute aggregates | 7 days | Hourly patterns |
| Hour aggregates | 30 days | Daily/weekly patterns |
| Day summaries | 1 year | Long-term trends |
| Anomalies | Forever | Forensic record |
| Baseline state | Forever | Bayesian posterior |

**Rollup Process (hourly cron):**

```sql
INSERT INTO hourly_stats (hour, rtt_p50, rtt_p95, rtt_p99)
SELECT 
    strftime('%Y%m%d%H', timestamp, 'unixepoch'),
    percentile(rtt_us, 50),
    percentile(rtt_us, 95),
    percentile(rtt_us, 99)
FROM samples
WHERE timestamp >= strftime('%s', 'now', '-1 hour');

DELETE FROM samples WHERE timestamp < strftime('%s', 'now', '-24 hours');
```

### 6.3 Bundled Priors Schema

Pre-computed, read-only database (~60MB):

```sql
-- ISP/Region baselines
CREATE TABLE isp_priors (
    isp_asn INTEGER,
    region_code TEXT,          -- ISO 3166-2
    rtt_log_mean REAL,         -- log(RTT) mean
    rtt_log_var REAL,          -- log(RTT) variance
    sample_count INTEGER,
    source TEXT,               -- 'mlab', 'ripe', 'cloudflare'
    collected_date TEXT
);

CREATE INDEX idx_isp_region ON isp_priors(isp_asn, region_code);

-- Known equipment issues
CREATE TABLE known_issues (
    id INTEGER PRIMARY KEY,
    equipment_type TEXT,       -- 'router', 'nic', 'driver'
    equipment_id TEXT,         -- Model number or driver version
    issue_signature TEXT,      -- JSON pattern to match
    description TEXT,
    solution TEXT,
    success_rate REAL,
    report_count INTEGER
);
```

---

## 7. API Design

### 7.1 Internal Crate APIs

**lumen-baseline:**

```rust
pub trait BaselineEstimator {
    fn update(&mut self, observation: f64) -> Result<()>;
    fn estimate(&self) -> BaselineEstimate;
    fn credible_interval(&self, level: f64) -> (f64, f64);
}

pub struct BaselineEstimate {
    pub mean: f64,
    pub variance: f64,
    pub sample_count: u64,
    pub prior_weight: f64,
}
```

**lumen-detection:**

```rust
pub trait AnomalyDetector {
    fn update(&mut self, residual: f64) -> DetectionResult;
    fn reset(&mut self);
}

pub enum DetectionResult {
    Stable,
    Degradation { confidence: f64, duration_ms: u64 },
    Improvement { confidence: f64, duration_ms: u64 },
}
```

**lumen-telemetry:**

```rust
pub trait TelemetrySource {
    fn collect(&self) -> Result<TelemetrySample>;
    fn available_metrics(&self) -> Vec<MetricType>;
}

pub struct TelemetrySample {
    pub timestamp: i64,
    pub tcp: Option<TcpMetrics>,
    pub wifi: Option<WifiMetrics>,
    pub system: Option<SystemMetrics>,
}
```

### 7.2 CLI Commands

```
lumen status              # Current health + baseline
lumen history [--hours N] # Recent measurements
lumen anomalies           # List detected anomalies
lumen report [--output X] # Generate forensic report
lumen baseline reset      # Clear learned baseline
lumen daemon start        # Run as background service
lumen daemon stop         # Stop daemon
```

### 7.3 Web API (Internal)

```
GET  /api/status          # Current state
GET  /api/samples?hours=N # Raw samples
GET  /api/baseline        # Current baseline + CI
GET  /api/anomalies       # Anomaly list
POST /api/baseline/reset  # Reset baseline
WebSocket /api/live       # Real-time updates
```

---

## 8. Testing Strategy

### 8.1 Unit Tests

| Component | Test Focus |
|-----------|------------|
| Baseline | Posterior convergence, CI calibration |
| Physics | Queuing model accuracy |
| Detection | CUSUM threshold behavior |
| Storage | Rollup correctness, retention |

### 8.2 Integration Tests

**Synthetic Injection:**

```rust
#[test]
fn detects_30ms_shift_within_60_seconds() {
    let mut detector = CusumDetector::new(k=0.5, h=5.0);
    
    // 100 samples at baseline (20ms)
    for _ in 0..100 {
        detector.update(20.0);
    }
    
    // Inject shift to 50ms
    let detected_at = (0..60).find(|_| {
        matches!(detector.update(50.0), DetectionResult::Degradation { .. })
    });
    
    assert!(detected_at.is_some());
    assert!(detected_at.unwrap() < 60);
}
```

**Coverage Calibration:**

```rust
#[test]
fn credible_interval_95_percent_calibrated() {
    let mut baseline = BayesianBaseline::new(prior_mean=20.0, prior_var=100.0);
    let true_mean = 25.0;
    let mut hits = 0;
    
    for _ in 0..1000 {
        // Generate synthetic observations
        let obs = sample_lognormal(true_mean.ln(), 0.2);
        baseline.update(obs);
        
        let (lo, hi) = baseline.credible_interval(0.95);
        if lo <= true_mean && true_mean <= hi {
            hits += 1;
        }
    }
    
    // Should hit ~950 times
    assert!(hits >= 920 && hits <= 980);
}
```

### 8.3 Performance Benchmarks

| Metric | Target |
|--------|--------|
| Sample processing latency | <1ms |
| Baseline update | <100μs |
| Memory (100K samples) | <10MB |
| Startup time | <500ms |

---

## 9. Deployment

### 9.1 Binary Distribution

Single statically-linked binary (~15MB):

```bash
# Linux
cargo build --release --target x86_64-unknown-linux-musl

# macOS
cargo build --release --target x86_64-apple-darwin

# Windows
cargo build --release --target x86_64-pc-windows-msvc
```

### 9.2 Privilege Management

**Linux:**

```bash
# Option 1: setcap (preferred)
sudo setcap cap_net_admin+ep ./lumen

# Option 2: Run as root (not recommended)
sudo ./lumen
```

**macOS:** Requires System Extension approval (notarization).

**Windows:** Requires Administrator for full telemetry.

### 9.3 Daemon Configuration

```toml
# /etc/lumen/config.toml

[telemetry]
sample_rate_hz = 1
tcp_enabled = true
wifi_enabled = true
system_enabled = true

[storage]
data_dir = "/var/lib/lumen"
raw_retention_hours = 24
aggregate_retention_days = 30

[baseline]
prior_database = "/usr/share/lumen/priors.db"
initial_prior_weight = 0.9
min_samples_for_detection = 100

[detection]
cusum_k = 0.5
cusum_h = 5.0
min_confidence = 0.8

[api]
web_port = 3000
bind_address = "127.0.0.1"
```

---

## 10. Future Considerations

### 10.1 Community Intelligence (Phase 5+)

- Anonymized telemetry upload
- Federated baseline aggregation
- Solution success rate tracking

### 10.2 Mobile Companion

- iOS/Android app for WiFi scanning
- Push notifications for anomalies
- Remote dashboard access

### 10.3 Router Integration

For users with router access:
- SNMP polling for queue depth
- Direct MIB queries
- Enhanced attribution accuracy

---

**Document Status:** Ready for implementation review.
