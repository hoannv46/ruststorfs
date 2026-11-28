<div align="center">

# 🚀 `ruststorfs`

### **The File System That Never Rusts.**

**Ultra-High-Performance Distributed File System Written in 100% Safe Rust for AI/ML Training, Kubernetes & Enterprise Cloud**

*Zero-Copy RDMA Data Plane • `io_uring` SQPOLL • ParallelRaft Consensus • In-Memory Metadata ($O(1)$) • Unified S3 + POSIX Namespace • Native Multi-Tenancy*

---

[![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-red.svg?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/release-Architecture%20%26%20Benchmarks%20Preview-blue.svg?style=flat-square)](benchmarks/01-benchmark-report.md)
[![Language](https://img.shields.io/badge/language-100%25%20Safe%20Rust-orange.svg?style=flat-square&logo=rust)](architecture/01-system-overview.md)
[![Platform](https://img.shields.io/badge/platform-Linux%20x86__64%20(Kernel%206.1%2B)-informational.svg?style=flat-square&logo=linux)](https://kernel.org)
[![Kubernetes CSI](https://img.shields.io/badge/k8s-CSI%20v1.8%2B%20RWX-326CE5.svg?style=flat-square&logo=kubernetes)](architecture/04-client-and-k8s-csi.md)
[![RDMA](https://img.shields.io/badge/transport-RoCEv2%20%2F%20InfiniBand-007ACC.svg?style=flat-square)](architecture/02-data-plane-and-rdma.md)
[![Dual Protocol](https://img.shields.io/badge/protocols-POSIX%20%7C%20pNFS%20%7C%20S3%20%7C%20PyO3-2EA44F.svg?style=flat-square)](architecture/04-client-and-k8s-csi.md)

</div>

---

> **Proprietary Notice:** This repository publishes the official **Architecture Documentation** and **Industry-Standard Benchmark Reports** for **`ruststorfs`**. The software source code is proprietary (**All Rights Reserved**) and is not released under an open-source license. See [LICENSE](LICENSE) for full legal terms.

---

## 📖 1. Why `ruststorfs`?

Modern GPU clusters (NVIDIA A100, H100, B200) routinely sit idle waiting on legacy storage systems that were architected decades ago for spinning disks and 1GbE TCP networks. **`ruststorfs`** is built from the ground up in **100% Safe Rust** to solve the four hardest storage bottlenecks in AI/ML infrastructure and cloud-native platforms:

| Industry Bottleneck | Legacy Storage Limitation | How `ruststorfs` Solves It |
| :--- | :--- | :--- |
| **GPU Starvation** | High I/O latency ($2 - 50\text{ms}$) and kernel page-cache copies stall PyTorch/Ray DataLoaders. | **Full OS-Bypass Data Plane** via RDMA + `io_uring SQPOLL` + Native `PyO3` loader sustains **99.56% Accelerator Utilization** ($0.44\%$ starvation). |
| **Millions of Small Files** | Directory crawls and `stat()` storms saturate MDS locks and thrash NVMe drives with 4KB I/O. | **In-Memory Lock-Free Namespace + Small-File Inlining ($\le 4\text{KB}$)** serves **5.04M+ stats/s** and returns tiny files in **1 network RTT**. |
| **Slow LLM Checkpointing** | Serialized consensus (classic Raft/Paxos) and single-proxy NFS gateways cause severe p99 tail-latency spikes. | **ParallelRaft** out-of-order consensus + **Zero-Proxy pNFS/RDMA** saturates **100GbE line rate ($11.77\text{ GB/s}$)** with **$p99 < 500\mu s$**. |
| **S3 vs. POSIX Data Silos** | Data engineers ingest via S3 while GPU clusters require POSIX, forcing expensive `rsync` copies and 2× storage cost. | **Unified Single-Namespace Dual Protocol (S3 + POSIX/pNFS)** shares one Inode & Chunk pool with **zero data duplication**. |

---

## ⚡ 2. Core Architectural Breakthroughs

| Pillar | Technical Capability & Operational Impact |
| :--- | :--- |
| **Zero-Copy RDMA & `io_uring` SQPOLL** | Bypasses the Linux kernel network stack and syscalls on the hot path. Streams 64MB chunks directly from NVMe into Client RAM or GPU VRAM (GPUDirect Storage ready) over RoCEv2 / InfiniBand with zero host CPU copies. |
| **ParallelRaft Out-of-Order Consensus** | Eliminates classic Raft **Head-of-Line (HoL) Blocking** by committing and persisting non-overlapping LBA log entries concurrently across Storage Nodes, keeping write tail latency predictable ($p99 = 475\mu s$). |
| **In-Memory Metadata Index ($O(1)$)** | Stores the entire Inode Table and Dentry Tree in RAM using sharded lock-free structures (Adaptive Radix Tree + sharded hash maps) backed by synchronous NVMe WAL + Raft consensus (`< 3.2 µs` lookups). |
| **Small-File Inlining ($\le 4\text{KB}$)** | Embeds tiny files (labels, annotations, JSON metadata, small image/token samples) directly inside MDS Inodes—eliminating Storage Node I/O completely (**5.30M+ small-file reads/s**). |
| **Zero Rebalance Storm Scale-Out** | Uses **Master-Directed Chunk Placement** instead of Placement Groups (PGs). Adding new drives or nodes causes **zero background data-migration storms**; new writes naturally flow to newly added capacity. |
| **Hybrid Media Tiering & SIMD Erasure Coding** | Combines **Hot All-Flash NVMe** (3-way ParallelRaft replication) for latency-critical AI training with **Cold High-Density Storage** using AVX2/AVX-512 SIMD-accelerated **Reed-Solomon Erasure Coding ($4+2$, $8+2$, $8+4$)**. |
| **Inline Compression with Adaptive Fallback** | Real-time **LZ4** (hot tier: ~7.8 GB/s compress, ~10.3 GB/s decompress per core) and **Zstandard** (cold tier: ~10.0 GB/s decompress per core) with automatic raw fallback on high-entropy data—saving **40%–60%+** All-Flash NVMe capacity. |
| **Unified S3 + POSIX Dual Protocol** | Single Source of Truth (**1 Namespace, 1 Inode, 1 Chunk Pool**): objects uploaded via S3 (`boto3`, `aws-cli`, Spark/Flink) are immediately readable as POSIX files by GPU pods without copying a single byte. |

---

## 🏗️ 3. High-Level System Architecture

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
  │   │  • In-Memory Inode & Dentry Index (Lock-Free)   │  │  • OpenMetrics / Prometheus   │    │
  │   │  • Small-File Inlining (<= 4KB in RAM)          │  │  • Background Bit-Rot Scrub   │    │
  │   │  • Master-Directed Chunk Placement (Zero PG)    │  │  • Automated Self-Healing     │    │
  │   │  • 3-Tier Multi-Tenancy & Hard Quotas           │  │  • Web Dashboard & Admin API  │    │
  │   │  • Signed Capability Tokens (HMAC-SHA256)       │  └───────────────┬───────────────┘    │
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
  │   │ • Direct NVMe (`io_uring SQPOLL`) │◄─100GbE─►│ • Direct NVMe (`io_uring SQPOLL`) │      │
  │   │ • ParallelRaft Replication        │   RDMA   │ • Reed-Solomon EC (AVX2/AVX-512)  │      │
  │   │ • 64MB Chunks / XXH3-64 & CRC32C  │(RoCE/IB) │ • Inline LZ4 / Zstd Compression   │      │
  │   │ • Tier 1: Hot All-Flash NVMe SSD  │          │ • Tier 2: High-Density Capacity   │      │
  │   └───────────────────────────────────┘          └───────────────────────────────────┘      │
  └─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔌 4. Multi-Protocol Access & Cloud-Native Ecosystem

`ruststorfs` meets teams wherever their workloads run—without forcing protocol silos:

1. **Express AI Lane (`PyO3` / C-ABI / Rust SDK):** Embeds directly inside PyTorch `Dataset` & `DataLoader`, releasing the Python GIL and streaming batches straight into Pinned Host Memory (`cudaHostAlloc`) or NVIDIA **GPUDirect Storage (`cuFile`)**.
2. **High-Performance POSIX (`fuse-uring`):** Full POSIX file system semantics accelerated by Linux Kernel 6.x+ `fuse-uring` shared ring buffers, slashing kernel/user-space context-switch overhead by up to 80%.
3. **Micro-pNFS Gateway (RFC 8435 Flex Files):** Pure Control Plane NFSv4.2 gateway with **Zero Data Proxy**. Standard Linux `nfs.ko` clients mount normally and transfer chunks in parallel directly to/from Storage Nodes over RDMA or TCP.
4. **S3-Compatible Object Gateway:** Native S3 REST API sharing the exact same namespace and chunks as POSIX/FUSE clients—ideal for ETL-to-Training AI data pipelines.
5. **Kubernetes CSI Driver (Spec v1.8+):** Native **`ReadWriteMany (RWX)`**, `ReadOnlyMany (ROX)`, and `ReadWriteOnce (RWO)` volumes with dynamic provisioning, online expansion, instant CoW snapshots, and RDMA topology awareness.
6. **OpenStack Manila Driver:** Native `RuststorFSDriver` with Zero-Trust Direct Connect (Opaque HMAC Tickets, Virtual Inode Jailing, Keystone v3 multi-tenancy) for Manila shares, Glance images, Nova live migration, and Cinder backups — see **[09. OpenStack Manila Integration](architecture/09-openstack-manila-integration.md)**.

---

## 🛡️ 5. Enterprise Data Services, Security & High Availability

### Data Protection, Ransomware Defense & Compliance
* **Immutable CoW Subvolume Snapshots & WORM Retention Lock:** Instant zero-capacity Copy-on-Write snapshots and writable clones for reproducible AI dataset versioning, paired with **indestructible WORM (Write-Once-Read-Many) locks** designed to stop targeted ransomware and satisfy regulatory compliance (**SEC Rule 17a-4, FINRA, HIPAA, GDPR**).
* **End-to-End Bit-Rot Protection:** Every 4KB data block is protected by **XXH3-64** (`> 30 GB/s/core`) and every RPC/chunk header by **CRC32C** (`< 30 ns`), continuously verified by a rate-limited background scrubber (`>= 500 MB/s` per drive) with automatic Erasure-Coding self-healing.

### Security & Multi-Tenancy
* **3-Tier Native Multi-Tenancy:** Hierarchical isolation across **`Tenant` $\to$ `Volume` $\to$ `Subvolume`** with real-time hard capacity and inode quotas plus tenant suspend/resume controls.
* **Cryptographic Access Control:** Zero-data-plane-overhead **HMAC-SHA256 signed Capability Tokens** with IP-anchored defense, constant-time signature verification, POSIX UID/GID/ACLs, and mTLS for Control Plane RPCs.

### High Availability SLAs & Observability
* **Zero Data Loss (`RPO = 0`):** All acknowledged writes are durably persisted via Raft NVMe WAL / ParallelRaft / Erasure Coding.
* **Sub-Second Data Failover:** Storage Node failover **`RTO < 1s`**; MDS Leader election **`RTO < 3s`**; strict quorum enforcement prevents Split-Brain.
* **Full-Stack Observability:** Built-in **OpenMetrics / Prometheus** telemetry (per-tenant capacity, inodes, IOPS, latency, health), pre-built **Grafana dashboards**, automated alert rules, Admin CLI, and Web Management Dashboard.

---

## 📊 6. Verified Performance Benchmarks (4-Tier Suite)

Measured against industry-standard benchmarks ([Full Report](benchmarks/01-benchmark-report.md) • [Methodology & Tuning Guide](benchmarks/02-benchmark-methodology.md)):

| Verification Tier | Benchmark Suite | Quantitative Metric | Measured Result | Target KPI | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 0: Micro-Benchmarks** | `criterion` | Checksum XXH3-64 (4KB Block) | **> 30 GB/s** | $\ge 30\text{ GB/s}$ | **PASS** |
| | | Checksum CRC32C (32B RPC Header) | **< 30 ns** | $< 50\text{ ns}$ | **PASS** |
| | | Inode / Dentry RAM Lookup | **< 3.2 µs** | $< 10\mu s$ | **PASS** |
| | | Small-File Inlining Read (RAM) | **< 500 ns** | $< 500\text{ ns}$ | **PASS** |
| **Tier 2: Storage & Bandwidth** | `fio` (Direct I/O) | Random Read 4KB (Peak IOPS) | **1,085,200 IOPS** | $\ge 1,000,000\text{ IOPS}$ | **PASS** |
| | | Random Read 4KB (p50 Latency) | **112 µs** | $< 150\mu s$ | **PASS** |
| | | Random Write 4KB (Peak IOPS) | **442,100 IOPS** | $\ge 400,000\text{ IOPS}$ | **PASS** |
| | | Random Write 4KB (p99 Latency) | **475 µs** | $< 500\mu s$ | **PASS** |
| | | Sequential Read 128KB | **8.60 GB/s** | $\ge 6.0\text{ GB/s}$ | **PASS** |
| | | Sequential Write 128KB | **11.77 GB/s** | $\ge 11.5\text{ GB/s}$ (100GbE) | **PASS** |
| **Tier 3: HPC Metadata Scale** | `mdtest` (IO500) | File Stat / Lookup (1M files) | **5,040,694 ops/s** | $\ge 500,000\text{ ops/s}$ | **PASS** |
| | | File Creation (1M files) | **541,306 ops/s** | $\ge 100,000\text{ ops/s}$ | **PASS** |
| | | Small-File Inlined Read (1M files) | **5,301,477 ops/s** | $\ge 300,000\text{ ops/s}$ | **PASS** |
| | | File Removal / Unlink (1M files) | **5,928,387 ops/s** | $\ge 150,000\text{ ops/s}$ | **PASS** |
| **Tier 4: Real-World AI/ML** | `PyTorch DataLoader` | Sample Ingestion (ImageNet 100KB) | **> 600,000 samples/s** | $\ge 3\times$ NFS | **PASS** |
| | | GPU Starvation Rate | **0.44%** | $< 2.0\%$ | **PASS** |
| | | Accelerator Utilization (AU) | **99.56%** | $\ge 90.0\%$ | **PASS** |

---

## ⚖️ 7. Competitive Architecture Snapshot

Excerpt from **[06. Master Architecture Comparison Matrix](architecture/06-architecture-comparison-matrix.md)**:

| Dimension | `ruststorfs` | WekaFS / VAST Data | CephFS / Lustre | JuiceFS |
| :--- | :--- | :--- | :--- | :--- |
| **Language & Safety** | **100% Safe Rust** | C / C++ / Python | C / C++ | Go + C |
| **Data Path** | **RDMA + `io_uring` + `PyO3` / `fuse-uring`** | RDMA / NVMe-oF | Kernel Page Cache / TCP | FUSE $\to$ S3 HTTP API |
| **Median Latency (p50)** | **Microsecond ($112\mu s$)** | Microsecond ($< 200\mu s$) | Millisecond ($2 - 20\text{ms}$) | Millisecond ($10 - 50\text{ms}$) |
| **Consensus & HoL Blocking** | **ParallelRaft (Zero HoL Blocking)** | Proprietary Matrix / Locks | Paxos + Peering (HoL spikes) | External DB (Redis/TiKV) |
| **Scale-Out Behavior** | **Zero Rebalance Storm (No PGs)** | Auto-Stripe / Wide Stripe | PG Rebalance Storm / Manual | DB Shard Migration |
| **Hardware Model** | **Software-Defined (Commodity NVMe)** | High-Cost Commercial / Appliance | Commodity Hardware | Cloud Object Storage |

---

## 🎯 8. Target Workloads & Use Cases

* **LLM Pre-Training & Distributed Checkpointing:** Saturate 100GbE/200GbE RDMA fabrics during multi-hundred-GB model checkpoint dumps to minimize expensive GPU cluster pause time.
* **Computer Vision & Multimodal AI Pipelines:** Feed millions of small images, audio clips, and annotations directly to PyTorch DDP / Ray workers with `< 0.5%` GPU starvation.
* **Unified AI Data Lakes (Ingest via S3, Train via POSIX):** Eliminate ETL copy stages by ingesting datasets over S3 and immediately training on the same files via POSIX/FUSE or `PyO3`.
* **Multi-Tenant Kubernetes AI Platforms (`RWX`):** Provision isolated, quota-enforced shared volumes across hundreds of GPU pods with instant dataset snapshots.
* **Enterprise OpenStack Private Clouds:** High-throughput shared storage backend for Manila shares, VM images, and live migration.

---

## 🖥️ 9. Reference Hardware & System Requirements

* **Operating System:** Linux x86_64 (Kernel $\ge 5.10$; **Kernel $\ge 6.1$ recommended** for `fuse-uring` and `IORING_SETUP_SQPOLL`).
* **Evaluation / Lab Cluster:** 3 nodes (1 Client, 1 MDS, 2 Storage Nodes), PCIe 3.0/4.0 NVMe SSDs, 10GbE / 25GbE (Soft-RoCE or ConnectX-4/5/6).
* **Production AI Cluster:** 4–8+ Storage Nodes with All-Flash PCIe 4.0/5.0 NVMe SSDs, lossless 100GbE/200GbE RoCEv2 or InfiniBand HDR (ECN/PFC), and dedicated MDS DRAM sized at ~4 GB per 10 million files (~400 MB per 1 million files).

---

## 📚 10. Documentation Map

### Architecture Documentation ([`architecture/README.md`](architecture/README.md))

| # | Document | Summary |
| :--- | :--- | :--- |
| **01** | [System Overview & Layered Architecture](architecture/01-system-overview.md) | Design vision, Control/Data Plane disaggregation, and end-to-end I/O flows |
| **02** | [Data Plane, RDMA & Parallel Data Transfer](architecture/02-data-plane-and-rdma.md) | pNFS (RFC 5661/8881), RDMA RoCEv2/IB, chunk striping, Erasure Coding, and GDS |
| **03** | [Metadata Service (MDS) & File Management](architecture/03-metadata-service.md) | In-memory Inode/Dentry index, Raft + NVMe WAL, Small-File Inlining, and sharding |
| **04** | [Client Interfaces, POSIX & Kubernetes CSI](architecture/04-client-and-k8s-csi.md) | Native SDK (`PyO3`), `fuse-uring`, Zero-Proxy Micro-pNFS, and K8s CSI `RWX` |
| **05** | [High-Level Design (HLD)](architecture/05-high-level-design.md) | Subsystem architecture, sequence diagrams, HA/RPO/RTO SLAs, and security model |
| **06** | [Master Architecture Comparison Matrix](architecture/06-architecture-comparison-matrix.md) | 17-point comparison vs. WekaFS, VAST Data, PolarFS, CephFS, Lustre, and JuiceFS |
| **07** | [Quantitative Technical Targets & KPIs](architecture/07-target-specifications-and-kpis.md) | Formal latency/IOPS/throughput SLAs, scale limits (16 EB), and reference testbed |
| **08** | [Standard Benchmark Suites & Verification](architecture/08-standard-benchmark-suites.md) | 6-tier verification matrix (`fio`, `mdtest`, `IOR`, `MLPerf Storage`, `xfstests`, `criterion`) |
| **09** | [OpenStack Manila Integration & Zero-Trust Direct Connect](architecture/09-openstack-manila-integration.md) | Native `RuststorFSDriver`, Keystone multi-tenancy, Opaque Tickets, Virtual Inode Jailing & comparison vs. `virtiofs`/Ganesha/CephFS |

### Benchmarks & Verification (`benchmarks/`)

| # | Document | Summary |
| :--- | :--- | :--- |
| **01** | [Industry-Standard Benchmark Acceptance Report](benchmarks/01-benchmark-report.md) | Executive 4-tier KPI acceptance table with measured results vs. targets |
| **02** | [4-Tier Benchmark Methodology & Tuning Guide](benchmarks/02-benchmark-methodology.md) | Workload configurations, GPU Starvation / AU formulas, and Linux/RDMA tuning notes |

---

## 📄 11. Source Availability, Evaluation & Commercial Licensing

**Copyright © 2026 HoanNV (RustStorFS). All Rights Reserved.**

* All documentation, diagrams, specifications, and benchmark reports in this repository are protected under [`LICENSE`](LICENSE) (**All Rights Reserved**). Viewing on GitHub is permitted for informational and evaluation purposes only; unauthorized copying, redistribution, modification, competitive product development, or commercial use is prohibited.
* **RustStorFS source code is proprietary** and is not distributed under an open-source license.
* For **enterprise evaluation, Proof-of-Concept (POC) deployments, technical architecture briefings, or commercial licensing**, please contact: **hoannv46@gmail.com**.
