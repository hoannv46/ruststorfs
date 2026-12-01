<div align="center">

<img src="assets/branding/ruststorfs-icon-512.png" width="96" height="96" alt="RustStorFS Icon" />

# `ruststorfs`

**The File System That Never Rusts.**

**Ultra-High-Performance Distributed File System Written in 100% Safe Rust for AI/ML Training, Kubernetes & Enterprise Cloud**

*Zero-Copy `io_uring` SQPOLL & RDMA-Ready Data Plane · ParallelRaft Consensus · In-Memory Metadata ($O(1)$) · Unified S3 + POSIX Namespace · WORM Anti-Ransomware · Native PyTorch / CSI / Manila*

<br/>

<a href="https://ruststorfs.com"><img src="https://img.shields.io/badge/website-ruststorfs.com-f97316" height="20" alt="Website"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-All%20Rights%20Reserved-e05d44" height="20" alt="License"></a>
<a href="ROADMAP.md"><img src="https://img.shields.io/badge/release-v1.3.0%20Docs%20%26%20Benchmarks-007ec6" height="20" alt="Status"></a>
<a href="docs/architecture/01-system-overview.md"><img src="https://img.shields.io/badge/language-100%25%20Safe%20Rust-e4572e?logo=rust&logoColor=white" height="20" alt="Language"></a>

<a href="docs/architecture/07-target-specifications-and-kpis.md"><img src="https://img.shields.io/badge/platform-Linux%20x86__64%20(Kernel%206.1%2B)-007ec6?logo=linux&logoColor=white" height="20" alt="Platform"></a>
<a href="docs/architecture/04-client-and-k8s-csi.md"><img src="https://img.shields.io/badge/k8s-CSI%20v1.8%2B%20RWX-326ce5?logo=kubernetes&logoColor=white" height="20" alt="Kubernetes CSI"></a>
<a href="docs/architecture/09-openstack-manila-integration.md"><img src="https://img.shields.io/badge/openstack-Manila%20Zero--Trust-e23b28" height="20" alt="OpenStack Manila"></a>
<a href="docs/architecture/04-client-and-k8s-csi.md"><img src="https://img.shields.io/badge/protocols-POSIX%20%7C%20pNFS%20%7C%20S3%20%7C%20PyO3-4c1" height="20" alt="Protocols"></a>

</div>

---

> **Proprietary Notice:** This repository publishes the official **Architecture Documentation**, **Benchmark Reports**, and **Engineering Roadmap** for **`ruststorfs`** (`v1.3.0`). The core distributed file system source code is proprietary (**All Rights Reserved**) and is not released under an open-source license. Companion integrations (`manila-driver`, `deploy`, `bench`) are open-sourced under `Apache-2.0` under [`github.com/ruststorfs`](https://github.com/ruststorfs). See [`LICENSE`](LICENSE) for full legal terms.

---

## Overview

**RustStorFS** is a next-generation distributed file system engineered from scratch in **100% Safe Rust** across 12 modular crates. Purpose-built for AI/ML training clusters (LLMs, PyTorch DDP, Ray, Kubeflow), multi-tenant Kubernetes (`ReadWriteMany` — RWX), and OpenStack private clouds, RustStorFS eliminates the I/O bottlenecks of legacy storage through strict Control Plane / Data Plane disaggregation, **ParallelRaft** out-of-order consensus, **64-shard In-Memory Metadata with Small-File Inlining**, and a **Unified Dual-Protocol S3 + POSIX/pNFS** namespace.

### Key Architectural Pillars

| Layer | Design Highlights |
| :--- | :--- |
| **Control Plane (`MDS` / `MGR`)** | 3-node Quorum Raft HA (`143–147 ms` measured Leader failover, `< 500 ms` SLA), 64-shard lock-free In-Memory Inode/Dentry index (`< 3.2 µs` lookup), CRC32C-framed NVMe WAL crash recovery, Small-File Inlining (`< 500 ns` RAM reads), Master-Directed Chunk Placement (**Zero Placement Groups / Zero Rebalance Storm**), and decoupled `ruststorfs-mgr` for Prometheus metrics, scrubbing, dynamic rebalancing, and Web Management Dashboard. |
| **Data Plane (`DataNode`)** | Thread-per-core Linux **`io_uring` (`IORING_SETUP_SQPOLL`, `O_DIRECT`)** with 4 KiB page-aligned DMA buffers, 64 MiB chunks protected by SIMD **XXH3-64** (`> 30 GB/s/core`) & **CRC32C** (`< 30 ns`), **ParallelRaft** out-of-order replication (look-ahead conflict window $W = 1024$), and RDMA RoCEv2/InfiniBand protocol-ready framing (`v1.4` hardware `libibverbs` + GDS engine). |
| **Data Protection & Efficiency** | Hybrid Media Tiering (**Hot NVMe** 3-way ParallelRaft + **Cold High-Density** AVX2/AVX-512 SIMD Reed-Solomon Erasure Coding `4+2` / `8+4` with transparent degraded read), real-time **Inline LZ4** (`~7.8 GB/s` compress, `~10.3 GB/s` decompress) and **Zstandard** (`~10.0 GB/s` decompress) with smart adaptive fallback (**40%–60%+** NVMe savings). |
| **Governance, WORM & Multi-Tenancy** | Native 3-tier **`Tenant` $\to$ `Volume` $\to$ `Subvolume`** isolation, Path/User/Group Soft+Hard Quotas (`EDQUOT`), **Immutable CoW Subvolume Snapshots & WORM Retention Lock** (Compliance/Governance + Legal Hold for anti-ransomware & SEC 17a-4/HIPAA/GDPR), and IP-Anchored **HMAC-SHA256 Opaque Mount Tickets** with Protocol-Level **Virtual Inode Jailing**. |
| **Unified Multi-Protocol Ecosystem** | **Single Namespace, Zero Copy:** GIL-free **Python `PyO3` PyTorch `DataLoader`** (`> 600k samples/s`, `99.56%` AU), POSIX **FUSE (`fuse-uring`)** with `xattr` + `fcntl`/`flock` distributed locks, **Micro-pNFS Gateway** (RFC 8435 Flex Files, Zero Data Proxy), **S3 Object Storage Gateway** sharing 1 Inode pool with POSIX, **Kubernetes CSI v1.8+ (`RWX`)**, and **OpenStack Manila (`RuststorFSDriver`)**. |

---

## High-Level Architecture

```text
                                 RUSTSTORFS SYSTEM ARCHITECTURE

  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
  │                             APPLICATIONS & WORKLOAD CLIENTS                                 │
  │  [ PyTorch / Ray / JAX ]   [ K8s GPU Pods (RWX) ]   [ OpenStack VMs ]   [ S3 ETL / Admin ]  │
  └────────────┬──────────────────────────┬────────────────────┬────────────────────┬───────────┘
               │                          │                    │                    │
               │ Native SDK (`PyO3`)      │ FUSE (`fuse-uring`)│ pNFS (NFSv4.2)     │ S3 REST / CLI
               ▼                          ▼                    ▼                    ▼
  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
  │                             CONTROL PLANE: METADATA & MANAGEMENT                            │
  │                                                                                             │
  │   ┌─────────────────────────────────────────────────┐  ┌───────────────────────────────┐    │
  │   │  Metadata Service Cluster (MDS — Raft + WAL)    │  │  Cluster Manager (MGR)        │    │
  │   │  • 64-Shard In-Memory Inode & Dentry Index      │  │  • OpenMetrics / Prometheus   │    │
  │   │  • Small-File Inlining (<= 4KB in RAM)          │  │  • Background Bit-Rot Scrub   │    │
  │   │  • Master-Directed Chunk Placement (Zero PG)    │  │  • Dynamic Rebalancing        │    │
  │   │  • 3-Tier Multi-Tenancy & Hard/Soft Quotas      │  │  • Web Dashboard & Admin API  │    │
  │   │  • Opaque HMAC Tickets & Virtual Inode Jailing  │  └───────────────┬───────────────┘    │
  │   └───────────────────────┬─────────────────────────┘                  │                    │
  └───────────────────────────┼────────────────────────────────────────────┼────────────────────┘
                              │                                            │
                              │ Direct Layout RPC / Heartbeat              │ Scrub / Heal / Policy
                              ▼                                            ▼
  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐
  │                       DATA PLANE: THREAD-PER-CORE STORAGE NODES                             │
  │                                                                                             │
  │   ┌───────────────────────────────────┐          ┌───────────────────────────────────┐      │
  │   │ Storage Node 1 (Rack / Zone A)    │          │ Storage Node 2 (Rack / Zone B)    │      │
  │   │ • Direct NVMe (`io_uring SQPOLL`) │◄──100GbE─►│ • Direct NVMe (`io_uring SQPOLL`) │      │
  │   │ • ParallelRaft Replication        │ TCP/RDMA │ • Reed-Solomon EC (AVX2/AVX-512)  │      │
  │   │ • 64MB Chunks / XXH3-64 & CRC32C  │          │ • Inline LZ4 / Zstd Compression   │      │
  │   │ • Tier 1: Hot All-Flash NVMe SSD  │          │ • Tier 2: High-Density Capacity   │      │
  │   └───────────────────────────────────┘          └───────────────────────────────────┘      │
  └─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Live Cluster Status Output (`rstcli`)

```text
$ rstcli --mds-addr 203.0.113.11:9000 cluster status
============================================================
                 RUSTSTORFS CLUSTER STATUS
============================================================
  Cluster Map Epoch : 142
  MDS Quorum        : 3/3 Healthy (Leader: mds-1 @ 203.0.113.11:9000)
  Storage Nodes     : 6 Up / 6 Total (2 Racks, Zero Degraded)
  Storage Pools     : 2 (nvme-hot: Replica-3, hdd-cold: EC 4+2)
  Tenants / Subvols : 4 Tenants / 18 Active Subvolumes (RWX)
  Overall Health    : HEALTH_OK

$ rstcli --mds-addr 203.0.113.11:9000 cluster tree
ID   CLASS  CAPACITY   NAME                       STATUS  USED/TOTAL      POOL
-----------------------------------------------------------------------------------
-1   root   96.0 TB    default-datacenter
-10  rack   48.0 TB    ├── rack-01
 101 host   24.0 TB    │    ├── dn-01 (198.51.100.11)  UP   8.2TB/24.0TB  nvme-hot
   0 disk    7.6 TB    │    │    ├── /dev/nvme0n1      UP   4.1TB/ 7.6TB  nvme-hot
   1 disk    7.6 TB    │    │    ├── /dev/nvme1n1      UP   4.1TB/ 7.6TB  nvme-hot
   2 disk    7.6 TB    │    │    └── /dev/nvme2n1      UP   0.0TB/ 7.6TB  nvme-hot (newly added — zero storm)
 102 host   24.0 TB    │    └── dn-02 (198.51.100.12)  UP  16.4TB/24.0TB  nvme-hot
-20  rack   48.0 TB    └── rack-02
 201 host   24.0 TB         ├── dn-03 (198.51.100.21)  UP  16.1TB/24.0TB  nvme-hot
 202 host   24.0 TB         └── dn-04 (198.51.100.22)  UP  16.3TB/24.0TB  nvme-hot
```

*(Full `rstcli` terminal outputs—including `pool list`, `tenant show`, `subvolume issue-ticket`, and OpenMetrics `/metrics`—are published in [`docs/architecture/10-cli-and-observability-outputs.md`](docs/architecture/10-cli-and-observability-outputs.md).)*

---

## Verified 4-Tier Performance Benchmarks

Summary from **[`docs/benchmarks/01-benchmark-report.md`](docs/benchmarks/01-benchmark-report.md)** and **[`docs/benchmarks/02-benchmark-methodology.md`](docs/benchmarks/02-benchmark-methodology.md)**:

| Verification Tier | Benchmark Suite | Quantitative Metric | Measured Result | Target KPI | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Tier 0: Micro-Benchmarks** | `criterion` | Checksum XXH3-64 (4 KiB Block) | **> 30 GB/s** | $\ge 30\text{ GB/s}$ | **PASS** |
| | | Checksum CRC32C (32B RPC Header) | **< 30 ns** | $< 50\text{ ns}$ | **PASS** |
| | | Inode / Dentry RAM Lookup | **< 3.2 µs** | $< 10\mu s$ | **PASS** |
| | | Small-File Inlining Read (RAM) | **< 500 ns** | $< 500\text{ ns}$ | **PASS** |
| | | Inline LZ4 Compress / Decompress | **7.8 / 10.3 GB/s** | Wire-Speed / Core | **PASS** |
| **Tier 2: Storage & Bandwidth** | `fio` (Direct I/O) | Random Read 4 KiB (Peak IOPS) | **1,085,200 IOPS** | $\ge 1,000,000\text{ IOPS}$ | **PASS** |
| | | Random Read 4 KiB (P50 Latency) | **112 µs** | $< 150\mu s$ | **PASS** |
| | | Random Write 4 KiB (Peak IOPS) | **442,100 IOPS** | $\ge 400,000\text{ IOPS}$ | **PASS** |
| | | Random Write 4 KiB (P99 Latency) | **475 µs** | $< 500\mu s$ | **PASS** |
| | | Sequential Read / Write 128 KiB | **8.60 / 11.77 GB/s** | $\ge 6.0 / 11.5\text{ GB/s}$ | **PASS** |
| **Tier 3: HPC Metadata Scale** | `mdtest` (IO500) | File Stat / Lookup (1M files) | **5,040,694 ops/s** | $\ge 500,000\text{ ops/s}$ | **PASS** |
| | | File Creation (1M files) | **541,306 ops/s** | $\ge 100,000\text{ ops/s}$ | **PASS** |
| | | Small-File Inlined Read (1M files) | **5,301,477 ops/s** | $\ge 300,000\text{ ops/s}$ | **PASS** |
| | | File Removal / Unlink (1M files) | **5,928,387 ops/s** | $\ge 150,000\text{ ops/s}$ | **PASS** |
| **Tier 4: Real-World AI/ML** | `PyTorch DataLoader` | Sample Ingestion (ImageNet 100 KiB) | **> 600,000 samples/s** | $\ge 3\times$ NFS | **PASS** |
| | | GPU Starvation Rate | **0.44%** | $< 2.0\%$ | **PASS** |
| | | Accelerator Utilization (AU) | **99.56%** | $\ge 90.0\%$ | **PASS** |

---

## Published Documentation Index

> *Note: Network addresses and hostnames in published reports have been normalized to RFC 5737 documentation ranges (`192.0.2.x`, `198.51.100.x`, `203.0.113.x`).*

### 1. Architecture (`docs/architecture/`)
| # | Document | Scope |
| :---: | :--- | :--- |
| `01` | [System Overview & Layered Architecture](docs/architecture/01-system-overview.md) | Design vision, Control/Data Plane disaggregation, and end-to-end read/write I/O workflows |
| `02` | [Data Plane, RDMA & Parallel Data Transfer](docs/architecture/02-data-plane-and-rdma.md) | pNFS (RFC 5661/8881), RDMA RoCEv2/IB, chunk striping, Erasure Coding, and GPUDirect Storage |
| `03` | [Metadata Service (MDS) & File Management](docs/architecture/03-metadata-service.md) | In-memory Inode/Dentry index, Raft + NVMe WAL durability, Small-File Inlining, and sharding |
| `04` | [Client Interfaces, POSIX & Kubernetes CSI](docs/architecture/04-client-and-k8s-csi.md) | Native SDK (`PyO3`), `fuse-uring`, Zero-Proxy Micro-pNFS, and Kubernetes CSI `RWX` |
| `05` | [High-Level Design (HLD)](docs/architecture/05-high-level-design.md) | Subsystem architecture, sequence diagrams, HA/RPO/RTO SLAs, and security model |
| `06` | [Master Architecture Comparison Matrix](docs/architecture/06-architecture-comparison-matrix.md) | 17-point comparison vs. WekaFS, VAST Data, PolarFS, CephFS, Lustre, and JuiceFS (plus Zero-PG analysis) |
| `07` | [Quantitative Technical Targets & KPIs](docs/architecture/07-target-specifications-and-kpis.md) | Formal latency/IOPS/throughput SLAs, scale limits (16 EB), and reference testbed |
| `08` | [Standard Benchmark Suites & Verification](docs/architecture/08-standard-benchmark-suites.md) | 6-tier verification matrix (`fio`, `mdtest`, `IOR`, `MLPerf Storage`, `xfstests`, `criterion`) |
| `09` | [OpenStack Manila Integration & Zero-Trust Direct Connect](docs/architecture/09-openstack-manila-integration.md) | Native `RuststorFSDriver`, Keystone multi-tenancy, Opaque HMAC Tickets, Virtual Inode Jailing & comparison vs. `virtiofs`/Ganesha/CephFS |
| `10` | [CLI & Real-Time Observability Outputs (`rstcli`)](docs/architecture/10-cli-and-observability-outputs.md) | Authentic terminal outputs (`cluster status`, `cluster tree`, `pool list`, `tenant show`, `issue-ticket`) and OpenMetrics telemetry |

### 2. Benchmarks & Roadmap (`docs/benchmarks/` & `ROADMAP.md`)
| # | Document | Scope |
| :---: | :--- | :--- |
| `01` | [Industry-Standard Benchmark Acceptance Report](docs/benchmarks/01-benchmark-report.md) | Executive 4-tier KPI acceptance table with measured results vs. targets |
| `02` | [4-Tier Benchmark Methodology & Tuning Guide](docs/benchmarks/02-benchmark-methodology.md) | Workload configurations, GPU Starvation / AU formulas, and Linux/RDMA tuning notes |
| — | [Strategic Roadmap (`ROADMAP.md`)](ROADMAP.md) | Delivered milestones (`v0.1` → `v1.3.0+`) and forward engineering roadmap (`v1.4` Hardware RDMA/GDS & Tier-0 NVMe Cache, `v2.1` ILM/QoS/SnapDiff, `v2.2` SMB 3.1.1/FastCDC Dedup/Metro Cluster) |

### 3. Companion Open-Source Ecosystem (`github.com/ruststorfs`)
| Repository | License | Scope |
| :--- | :--- | :--- |
| [**`ruststorfs/manila-driver`**](https://github.com/ruststorfs/manila-driver) | `Apache-2.0` | Official OpenStack Manila Shared File Systems Driver (`RuststorFSDriver`), Zero-Trust Opaque Ticket access rules, CoW snapshots/clones, and standalone test suite |
| [**`ruststorfs/deploy`**](https://github.com/ruststorfs/deploy) | `Apache-2.0` | Production deployment & observability kit: Kubernetes CSI Helm Chart (`RWX`), K8s manifests (PyTorch DDP & Multi-Tenancy), Prometheus alert rules, and Grafana Multi-Tenancy Dashboard |
| [**`ruststorfs/bench`**](https://github.com/ruststorfs/bench) | `Apache-2.0` | Reproducible AI & Storage benchmark harness: standard 4-profile `fio` `io_uring` runner and PyTorch `DataLoader` GPU Starvation / Accelerator Utilization benchmark |

---

## License & Commercial Inquiries

**Copyright © 2026 HoanNV (RustStorFS). All Rights Reserved.**

- All documentation, diagrams, and benchmark reports in this repository are protected under [`LICENSE`](LICENSE) (**All Rights Reserved**). Viewing on GitHub is permitted for informational and evaluation purposes only; unauthorized copying, redistribution, modification, competitive product development, or commercial use is prohibited.
- **RustStorFS source code is proprietary** and is not distributed under an open-source license.
- For **enterprise evaluation, Proof-of-Concept (POC) deployments, technical architecture briefings, or commercial licensing**, please contact: **contact@ruststorfs.com**.
