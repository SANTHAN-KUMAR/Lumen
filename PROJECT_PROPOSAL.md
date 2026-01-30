# Project Lumen

**Endpoint WiFi Diagnostics with Bayesian Intelligence**

*Version 1.0 | January 2026*

---

## Overview

Lumen is a lightweight agent that monitors your network connection and answers one question:

> **"Is the problem my device, my network, or my ISP?"**

It works without router access, learns your personal baseline over time, and provides evidence-backed diagnostics.

---

## Problem

When WiFi is slow, users can't determine the cause:
- Is it my laptop? (CPU throttling, driver bugs)
- Is it my local network? (Router congestion, WiFi interference)  
- Is it my ISP? (Throttling, routing issues)

**Current options:**
- Speed tests → One-time snapshots, not continuous
- Enterprise tools → Expensive ($5K+/year)
- DIY (SmokePing) → Requires technical setup

**Lumen fills the gap:** Rigorous diagnostics, zero cost, minimal setup.

---

## Solution

### Core Features

| Feature | Description |
|---------|-------------|
| **Passive Monitoring** | Watches real traffic (TCP); no synthetic pings |
| **Bayesian Baseline** | Learns what's normal for YOU over time |
| **Population Priors** | Day 1: Compare against millions of similar users |
| **Physics Model** | Uses network theory to explain expected delays |
| **Anomaly Detection** | CUSUM on residuals with confidence levels |
| **Actionable Reports** | Evidence for ISP complaints or self-diagnosis |

### User Value Progression

| Time | What You Get |
|------|--------------|
| **Day 1** | "Your ISP typically delivers 18ms; you're at 45ms" (from population data) |
| **Week 1** | "You're 40% slower than your own baseline" (self-history) |
| **Month 1** | "Degradation happens 8-10 PM; consistent pattern" (trend analysis) |
| **With Community** | "847 users with your router fixed this by changing channel" (opt-in) |

---

## Technical Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        LUMEN AGENT                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ LAYER 4: REPORTING                                    │ │
│  │  • Dashboard (TUI/Web)                                │ │
│  │  • Anomaly alerts with confidence                     │ │
│  │  • Exportable evidence reports                        │ │
│  └───────────────────────────────────────────────────────┘ │
│                          ▲                                  │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ LAYER 3: DETECTION                                    │ │
│  │  • CUSUM on Bayesian residuals                        │ │
│  │  • Changepoint detection (BOCD)                       │ │
│  │  • Time-pattern analysis                              │ │
│  └───────────────────────────────────────────────────────┘ │
│                          ▲                                  │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ LAYER 2: BASELINE                                     │ │
│  │  • Bayesian hierarchical model                        │ │
│  │  • Multi-source population priors                     │ │
│  │  • Physics-informed expectations                      │ │
│  └───────────────────────────────────────────────────────┘ │
│                          ▲                                  │
│  ┌───────────────────────────────────────────────────────┐ │
│  │ LAYER 1: TELEMETRY                                    │ │
│  │  • TCP metrics (RTT, jitter, loss)                    │ │
│  │  • System state (CPU, memory, power)                  │ │
│  │  • WiFi metrics (RSSI, channel, MCS)                  │ │
│  └───────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## Key Algorithms

### 1. Bayesian Hierarchical Baseline

Combines population data with your personal measurements:

```
Prior (Day 1):
  θ_you ~ LogNormal(μ_population, σ²_population)

Posterior (after n observations):
  θ_you ~ LogNormal(μ_posterior, σ²_posterior)
  
  where:
  μ_posterior = weighted_mean(population, your_data)
  σ²_posterior shrinks as your data grows
```

**Key property:** Uncertainty is honest. Day 1 has wide confidence intervals; Day 30 has narrow ones.

### 2. Multi-Source Population Priors

Bundled with the app (updated quarterly):

| Source | Data | Weight |
|--------|------|--------|
| M-Lab NDT | ISP RTT by region | 0.30 |
| RIPE Atlas | Global latency baselines | 0.25 |
| Cloudflare Radar | CDN connection quality | 0.25 |
| Self-History | Your own measurements | 0.20 → 0.80 |

Sources are fused via Bayesian meta-analysis (uncertainty-weighted, not averaged).

### 3. Physics-Informed Residuals

```
RTT_expected = baseline + Δ_queuing + Δ_contention
RTT_residual = RTT_observed - RTT_expected
```

| Component | Model |
|-----------|-------|
| Queuing delay | M/M/1: Δ = 1/(μ - λ) |
| WiFi contention | CSMA/CA: f(channel_busy_time) |

Anomaly detection runs on **residuals**, not raw RTT. This removes predictable variance.

### 4. CUSUM Anomaly Detection

Cumulative sum control chart on residuals:

```
C⁺ = max(0, C⁺ + (z - k))
C⁻ = max(0, C⁻ + (-z - k))

Alert when C⁺ > h or C⁻ > h
```

Where `z` = standardized residual, `k` = slack (0.5σ), `h` = threshold (5σ).

---

## Technology Stack

### Core

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | **Rust** | Performance, safety, single binary |
| Async | Tokio | Industry standard |
| CLI | Clap + Ratatui | Rich terminal UI |
| Web UI | Leptos | Rust WASM, ships as one binary |
| Storage | SQLite (WAL) | Embedded, fast, portable |

### Platform Telemetry

| Platform | TCP Metrics | WiFi Metrics | Privilege |
|----------|-------------|--------------|-----------|
| Linux | `tcp_info` via eBPF (Aya) | nl80211 | CAP_NET_ADMIN |
| macOS | Network.framework | CoreWLAN | System Extension |
| Windows | ETW tracing | WLAN API | Administrator |

### Statistics

| Task | Library |
|------|---------|
| Distributions | `statrs` |
| Linear algebra | `nalgebra` |
| Time-series | Custom (CUSUM, BOCD) |

---

## Data Model

### Local Storage (SQLite)

```sql
-- Raw samples (24h retention, 1Hz)
CREATE TABLE samples (
    timestamp INTEGER PRIMARY KEY,
    rtt_us INTEGER,
    jitter_us INTEGER,
    cpu_percent INTEGER,
    rssi_dbm INTEGER,
    channel_busy_percent INTEGER
);

-- Hourly aggregates (30 day retention)
CREATE TABLE hourly_stats (
    hour INTEGER PRIMARY KEY,
    rtt_p50 INTEGER,
    rtt_p95 INTEGER,
    rtt_p99 INTEGER,
    anomaly_count INTEGER
);

-- Detected anomalies (permanent)
CREATE TABLE anomalies (
    id TEXT PRIMARY KEY,
    start_time INTEGER,
    end_time INTEGER,
    severity TEXT,
    confidence REAL,
    context_json TEXT
);

-- Bayesian state (persistent)
CREATE TABLE baseline_state (
    key TEXT PRIMARY KEY,
    posterior_mean REAL,
    posterior_var REAL,
    sample_count INTEGER,
    updated_at INTEGER
);
```

### Bundled Priors (Read-Only, ~60MB)

```sql
-- ISP baselines from M-Lab + RIPE + Cloudflare
CREATE TABLE isp_priors (
    isp_hash TEXT,
    region_hash TEXT,
    rtt_p50 REAL,
    rtt_p95 REAL,
    variance REAL,
    sample_count INTEGER,
    source TEXT
);

-- Known issues database
CREATE TABLE known_issues (
    equipment_type TEXT,  -- 'router', 'nic', 'driver'
    equipment_id TEXT,
    issue_description TEXT,
    solution TEXT,
    success_rate REAL
);
```

---

## Implementation Phases

### Phase 1: Core Agent (Weeks 1-4)

**Goal:** Basic monitoring on Linux.

| Task | Output |
|------|--------|
| TCP telemetry via `tcp_info` | RTT, jitter, loss collection |
| SQLite storage | Samples + aggregates |
| Simple baseline (rolling mean) | Anomaly threshold |
| CLI dashboard | Real-time TUI |

**Deliverable:** Working Linux agent with basic anomaly detection.

### Phase 2: Bayesian Baseline (Weeks 5-8)

**Goal:** Rigorous statistical foundation.

| Task | Output |
|------|--------|
| Bundled M-Lab priors | Pre-computed SQLite file |
| Bayesian updating | Posterior mean + variance |
| Credible intervals | 95% CI on all estimates |
| Confidence-based alerts | "P(anomaly) = 97%" |

**Deliverable:** Mathematically rigorous baseline with uncertainty quantification.

### Phase 3: Attribution Context (Weeks 9-12)

**Goal:** Add system telemetry and physics model.

| Task | Output |
|------|--------|
| System telemetry | CPU, memory, power state |
| WiFi telemetry | RSSI, channel, MCS |
| Physics model | Queuing + contention estimates |
| Residual-based detection | CUSUM on (observed - expected) |

**Deliverable:** Attribution context in anomaly reports.

### Phase 4: Cross-Platform + UI (Weeks 13-16)

**Goal:** macOS, Windows, and web dashboard.

| Task | Output |
|------|--------|
| macOS port | Network.framework + CoreWLAN |
| Windows port | ETW + WLAN API |
| Web dashboard (Leptos) | Browser-based visualization |
| Report export | PDF/JSON for ISP complaints |

**Deliverable:** Cross-platform agent with web UI.

### Phase 5: Community Intelligence (Future)

**Goal:** Opt-in crowdsourced intelligence.

| Task | Output |
|------|--------|
| Anonymized telemetry upload | Privacy-preserving sharing |
| Known issues database | Community-validated solutions |
| Solution success rates | "72% fixed by..." |

**Deliverable:** Community-powered troubleshooting (optional enhancement).

---

## Project Structure

```
lumen/
├── Cargo.toml              # Workspace root
├── PROJECT_PROPOSAL.md     # This document
├── README.md               # User documentation
│
├── crates/
│   ├── lumen-core/         # Core types, config, errors
│   ├── lumen-telemetry/    # Platform-specific data collection
│   ├── lumen-baseline/     # Bayesian statistics + physics model
│   ├── lumen-detection/    # CUSUM, changepoint detection
│   ├── lumen-storage/      # SQLite + priors management
│   ├── lumen-cli/          # Terminal UI
│   └── lumen-web/          # Leptos web dashboard
│
├── priors/
│   └── baselines.db        # Bundled population priors (M-Lab, RIPE)
│
└── tests/
    ├── synthetic/          # Synthetic anomaly injection tests
    └── integration/        # End-to-end tests
```

---

## Success Metrics

| Metric | Target | How Measured |
|--------|--------|--------------|
| Detection sensitivity | >95% for 30ms+ shifts | Synthetic injection |
| Detection latency | <60 seconds | Time to alert |
| False positive rate | <5% daily | User feedback |
| Baseline convergence | <7 days to ±5ms CI | Statistical validation |
| Coverage calibration | 95% CI correct 95% of time | Holdout testing |
| CPU overhead | <3% | Benchmarking |
| Memory usage | <50MB | Profiling |
| Binary size | <20MB | Compilation |

---

## Privacy Principles

1. **Local-First:** All data stored on user's device by default.
2. **Opt-In Sharing:** Community features require explicit consent.
3. **No PII:** Never collect browsing history, IPs, or identifiers.
4. **Anonymization:** Shared data uses hashed identifiers.
5. **Self-Hostable:** Full server code available for communities.

---

## Risks & Mitigations

| Risk | Likelihood | Mitigation |
|------|------------|------------|
| M-Lab data gaps | Medium | Multi-source fusion; honest "unknown" regions |
| Platform API changes | Low | Abstraction layer; graceful degradation |
| User adoption friction | High | Focus on single-binary install; clear value prop |
| Statistical pitfalls | Medium | Thorough testing; conservative defaults |
| Scope creep | High | Strict phase boundaries; MVP first |

---

## Team Roles

| Role | Responsibilities |
|------|------------------|
| **Core Developer** | Rust agent, telemetry, storage |
| **Stats/ML** | Bayesian model, detection algorithms |
| **Platform** | Cross-platform ports (macOS, Windows) |
| **Frontend** | Web dashboard, CLI polish |
| **Data** | Population priors ETL, known issues DB |

---

## Getting Started

### Prerequisites

- Rust 1.75+ (edition 2024)
- SQLite development libraries
- Linux: libpcap (optional, for packet capture)
- macOS: Xcode command line tools
- Windows: Visual Studio Build Tools

### First Steps

```bash
# Clone repository
git clone https://github.com/your-org/lumen.git
cd lumen

# Build all crates
cargo build --workspace

# Run tests
cargo test --workspace

# Run CLI (Linux, requires elevated privileges)
sudo target/debug/lumen-cli
```

---

## References

### Data Sources
- [M-Lab NDT Data](https://www.measurementlab.net/data/)
- [RIPE Atlas](https://atlas.ripe.net/)
- [Cloudflare Radar](https://radar.cloudflare.com/)

### Statistical Methods
- Bayesian Data Analysis (Gelman et al.)
- Time Series Analysis (Hamilton)
- Statistical Process Control (Montgomery)

### Network Theory
- Queuing Theory (Kleinrock)
- IEEE 802.11 CSMA/CA specification

---

**Ready to build. Let's go.**
