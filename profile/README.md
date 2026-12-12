<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hourwing/.github/main/profile/hourwing-wordmark-dark.svg?v=2">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/hourwing/.github/main/profile/hourwing-wordmark-light.svg?v=2">
    <img alt="Hourwing" src="https://raw.githubusercontent.com/hourwing/.github/main/profile/hourwing-wordmark-light.svg?v=2" height="48">
  </picture>
</p>

**A strong-durability, Prometheus-compatible distributed time series database written in Rust — packaged as a single binary.**

[Website](https://hourwing.com/) · [Benchmark Report](https://hourwing.com/bench/) · [Live Native Console](https://hourwing.com/console/) · [Grafana Explore](https://hourwing.com/grafana/explore)

---

### Core Design Guarantees

- **Synchronous RF=2 Dual-Disk Durability**: Every Prometheus Remote Write returns `HTTP 204` only after both primary and secondary replicas durably `fdatasync` their shared group-commit WAL. Under-replicated writes fail closed (`HTTP 503`) rather than silently downgrading to RF=1.
- **Prometheus 3.16.0 PromQL Eval Corpus (2,434 / 2,434, 100%)**: Full compatibility with 0 diffs and 0 skipped tests, distributed local `sum()` / `rate()` / `increase()` pushdown, and exponential + custom-bucket native histograms (Remote Write 1.0 & 2.0).
- **First-Class Multi-Tenant Isolation (`RouteKey`)**: Per-tenant isolated L0 sections, single-scope L1 parts, optional strict Bearer RBAC (`require_route_key`), and per-scope/per-tenant cardinality quotas (`HTTP 429`).
- **Single Binary, Optional Compute/Storage Separation (`--role`)**: Run converged (`--role all`) or separate stateless compute/query gateways (`--role gateway`, zero local disk) from storage voters (`--role storage`) using the exact same executable.
- **Verified Safety**: Bounded TLA+/TLC model checking (`Inv1`–`Inv10`), a 23,000-seed deterministic fault matrix (`M1-G6`), and `#![forbid(unsafe_code)]` across all distributed storage and cluster crates.

### Repositories

| Repository | Description | Language |
| --- | --- | --- |
| **[hourwing/hourwing](https://github.com/hourwing/hourwing)** | Core distributed TSDB engine, OpenRaft control plane, PacificA RF=2 replication, PromQL evaluator, TLA+ specs, and Docker Compose quickstart | Rust |
| **[hourwing/hourwing-ui](https://github.com/hourwing/hourwing-ui)** | Public portal (`hourwing.com`), structured benchmark report (`/bench/`), and zero-dependency native cluster console (`/console/`) | JS / Python |

### License & Security

All public Hourwing repositories are licensed under the **Apache License 2.0**. Please report security vulnerabilities privately via [`SECURITY.md`](https://github.com/hourwing/hourwing/blob/main/SECURITY.md).
