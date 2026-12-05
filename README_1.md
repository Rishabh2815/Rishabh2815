<p align="center">
  <img src="assets/banner.png" alt="Rishabh Jha, Backend and ML Systems Engineer. Go, Rust, Python, C++." width="100%" />
</p>

**Backend & ML-systems engineer** · Go · Rust · Python · C++
B.Tech CSE '28 (ADGIPS, GGSIPU) · Delhi NCR, India · Open to Summer 2027 SDE internships

[LinkedIn](https://www.linkedin.com/in/rrishabh2815) · [rrishabh2815@gmail.com](mailto:rrishabh2815@gmail.com)

---

I build backend systems where **latency, failure behaviour and observability** are part of the design, and where ML sits in the serving path and has to earn its place: it runs under a timeout budget, degrades safely, and is evaluated against a baseline.

Every number below was measured by me, with the conditions stated next to it. Anything I haven't verified is labelled as such in the repo.

## Selected work

| Project | What it is | Measured result (conditions in the repo) |
|---|---|---|
| [**Vigil**](https://github.com/Rishabh2815/Vigil) · [live](https://vigil-akeghw.fly.dev/) | Rust time-series engine with a crash-safe WAL, Gorilla compression and an online anomaly detector | 1.50M points/s ingest, p99 6.7 ms (1 vCPU, loopback). Detector F1 0.985 vs 0.74 for the best rolling-σ baseline on held-out synthetic data |
| [**TraceBack**](https://github.com/Rishabh2815/TraceBack) · [live](https://traceback-snowy.vercel.app) | Incident investigator: spike detection, deploy correlation, runbook retrieval, evidence-linked reports | 120/120 healthy checkouts at 81.62 req/s across a 3-service Docker topology; queue drained (synthetic local traffic) |
| [**Sentinel**](https://github.com/Rishabh2815/Sentinel) | Go API gateway with Redis sliding-window rate limiting and an ML bot-scoring service | p95 15.19 ms at 50 VUs; 99.17% of a 12,001-request bot flood rejected (k6, Docker Compose) |

---

### Vigil: streaming time-series engine with online anomaly detection

`Rust` `Axum` `WAL` `Gorilla codec` `Prometheus` `Grafana` `Docker` `Fly.io`

```mermaid
flowchart LR
  C[Clients] -->|HTTP write| H[Axum: validate, limit, route]
  H -->|"hash(series) % N, bounded queue"| S
  subgraph S[N shard threads]
    direction TB
    Q[Drain queue] --> D[Holt + volatility detector per series]
    D --> G[Gorilla chunks, bounded retention]
    Q --> W[WAL append, group-commit fsync]
  end
  S --> M[Prometheus metrics] --> GR[Grafana]
```

**Design decisions**
- **Shard-per-core actors.** Each shard owns its series, WAL and detectors, so the data path takes no locks. Queues are bounded and full queues return `429 + Retry-After` instead of growing memory.
- **Fail-stop on I/O errors.** A failed `fsync` is never retried; the shard goes read-only and `/readyz` turns red. Restart replays the durable prefix.
- **ML with a negative result.** A streaming isolation forest was implemented, benchmarked and rejected on the data. The write-up is in the repo.
- **Self-observing.** The engine feeds its own latency and queue metrics through its own detectors.

**Measured** (1 vCPU, shared with the load generator, not extrapolated): 1.50M points/s at `fsync=interval:100`; 13M points recovered in 1.2 s; 40 `SIGKILL`s mid-request lost none of 525,000 acknowledged points; 12/12 injected bugs caught by a mutation check.

**Known limits:** single node with no replication; stop-the-world WAL compaction (one 837 ms pause measured); detection quality measured on synthetic labelled data; Docker, Kubernetes, Fly and CI files are syntax-checked but not executed in my test environment.

---

### TraceBack: AI/ML incident investigation

`Python` `FastAPI` `PostgreSQL` `Durable job queue` `Docker Compose`

```mermaid
flowchart LR
  E[Services emit events + deploys] -->|POST, 202 Accepted| A[FastAPI]
  A -->|"one transaction: event + job"| P[(PostgreSQL)]
  P --> W[Worker: leases, retries, crash reclaim]
  W --> X[Anomaly windows] --> Y[Deploy correlation] --> Z[Runbook retrieval] --> R[Evidence-linked report]
  R --> UI[Dashboard / API]
```

**Design decisions**
- **Transactional enqueue.** Telemetry and its analysis job commit together; the API returns `202` and a separate worker claims jobs with leases, retries with backoff and reclaims work after a crash (at-least-once, duplicate-safe).
- **Deterministic by default.** The investigator cites only retrieved evidence. An optional OpenAI-compatible mode falls back to deterministic output if the provider call fails, and model confidence is treated as a label, not a probability.
- **Versioned schema** through SQL migrations; PostgreSQL in Compose, SQLite for light local runs.

**Measured** (synthetic local traffic, one Docker host): 120/120 healthy checkouts, 81.62 req/s, 120 correlated traces, 384 events, drained queue; PostgreSQL restart, duplicate delivery and retry checks recorded in `reports/`.

**Known limits:** the labelled evaluation is a single-case smoke test, not a statistical benchmark; the numbers are not a production capacity claim.

---

### Sentinel: API gateway with ML-based bot detection

`Go` `Redis (Lua)` `FastAPI` `scikit-learn` `k6` `Prometheus` `Grafana` `Docker`

```mermaid
flowchart LR
  C[Client] --> G[Go reverse proxy]
  G -->|atomic sliding window| R[(Redis, Lua script)]
  G -->|"risk score, 150 ms timeout, fail-open"| M[FastAPI + scikit-learn scorer]
  G --> U[Upstream service]
  G --> O[Prometheus] --> GR[Grafana]
```

**Design decisions**
- **Atomic limiter.** The sliding-window check runs as a single Redis script, so counts stay correct under concurrent requests.
- **ML as a bounded dependency.** The risk score tightens a client's limit in real time. If the scorer is slow or down, the gateway keeps serving and only detection degrades.

**Measured** (k6, single machine, Docker Compose): p95 15.19 ms at 50 VUs; in a 200 req/s bot flood, 99.17% of 12,001 requests were rejected. That figure shows rate-limit enforcement, not ML accuracy.

---

## More systems

| Project | Summary |
|---|---|
| [**RakshaGrid**](https://github.com/Rishabh2815/RakshaGrid) · [live](https://rakshagrid-six.vercel.app) | Verified hyperlocal SOS dispatch: Go, Redis geospatial matching with auto-escalation, WebSocket alerts, JWT, multi-tenant PostgreSQL with an append-only audit trail, offline-first React PWA. Selected for the **Grand Finale of Yantrika 1.0** (University of Delhi) |
| [**WireSpectra**](https://github.com/Rishabh2815/WireSpectra) | Multi-threaded C++ deep packet inspection engine: PCAP parsing, 5-tuple flow table, TLS SNI extraction, per-flow blocking, hash-based flow affinity across worker threads |
| [**AWS Disaster Recovery**](https://github.com/Rishabh2815/AWS-Disaster-Recovery-Simulations.) | Warm-standby multi-region design in modular Terraform (network, compute, database, DNS failover) with RDS cross-region replicas and Route 53 failover. 135 s RTO and ~1 s RPO come from **local Docker/Lambda failover simulations**, not a live AWS deployment |
| [DSA solutions](https://github.com/Rishabh2815/DSA-solutions) | Striver's SDE Sheet in C++; 200+ LeetCode problems |

## How I work

- **Measure, then claim.** Benchmarks ship with methodology, hardware and the raw output, and say what they do not show.
- **Design the failure path first.** Timeouts, backpressure, fail-open versus fail-stop, crash recovery.
- **Evaluate ML against a baseline.** Report the comparison, including the approaches that lost.
- **Reproducible by default.** `docker compose up` or `make` targets, pinned configs, test and load scripts in the repo.

## Stack

**Languages:** Go · Rust · Python · C++ · SQL · JavaScript
**Backend & distributed systems:** REST, microservices, concurrency, write-ahead logging, durable job queues, rate limiting, backpressure, WebSockets, JWT, TCP/IP & TLS, FastAPI, Axum
**ML:** scikit-learn, online anomaly detection, time-series forecasting, model evaluation, TF-IDF retrieval, LLM API integration
**Data:** PostgreSQL · Redis (Lua, geospatial) · SQLite
**Cloud & DevOps:** AWS (VPC, ALB/ASG, RDS, Route 53) · Terraform · Docker · Fly.io · Vercel
**Testing & observability:** unit, integration, property-based and fault-injection testing · k6 · Prometheus · Grafana
**Fundamentals:** DSA, OOP, operating systems, DBMS, computer networks, system design (HLD & LLD)

## Credentials

- Yantrika 1.0 Grand Finale (RakshaGrid), organized by the Faculty of Technology, University of Delhi
- AWS Cloud Practitioner Essentials
- Striver's SDE Sheet completed; 200+ LeetCode problems

## Reach me

Looking for **Summer 2027 SDE internships** in backend, distributed systems or ML infrastructure. Email is fastest: **rrishabh2815@gmail.com**
