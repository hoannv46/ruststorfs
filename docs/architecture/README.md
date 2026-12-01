# `ruststorfs` Architecture Documentation

Welcome to the official public architecture documentation for **`ruststorfs`** (`v1.3.0`) — a high-performance distributed file system written in 100% Safe Rust, purpose-built for AI/ML training clusters, Kubernetes (`RWX`), and OpenStack private clouds.

---

## 📑 Architecture Table of Contents

1. **[01. System Overview & Layered Architecture](./01-system-overview.md)**
   * Design philosophy and core architectural principles.
   * Strict Control Plane (MDS) and Data Plane (Storage Nodes) disaggregation.
   * Overall system topology and end-to-end read/write I/O workflows.

2. **[02. Data Plane, RDMA & Parallel Data Transfer](./02-data-plane-and-rdma.md)**
   * Parallel NFS (pNFS) architecture and Direct I/O.
   * RDMA Transport (RoCEv2 / InfiniBand) and zero-copy memory registration.
   * Chunking, striping, Erasure Coding, and NVIDIA GPUDirect Storage (GDS).

3. **[03. Metadata Service (MDS) & File Management](./03-metadata-service.md)**
   * In-memory metadata indexing with Raft consensus and NVMe WAL durability.
   * Small-File Inlining for AI datasets containing millions of small files.
   * Metadata sharding and horizontal scalability.

4. **[04. Client Interfaces, POSIX & Kubernetes CSI](./04-client-and-k8s-csi.md)**
   * Native Client SDK (Rust, C-ABI, and Python/PyTorch `PyO3` bindings).
   * Full POSIX compliance via FUSE / `fuse-uring`.
   * Rust Micro-pNFS Gateway (Zero Data Proxy) and Kubernetes CSI Driver (`RWX`, Dynamic Provisioning, CoW Snapshots).

5. **[05. High-Level Design (HLD)](./05-high-level-design.md)**
   * System context, subsystem architecture, end-to-end sequence diagrams, high availability (RPO/RTO), and security model.

6. **[06. Master Architecture Comparison Matrix](./06-architecture-comparison-matrix.md)**
   * Multi-dimensional comparison across `ruststorfs`, WekaFS, VAST Data, PolarFS, CephFS, Lustre, and JuiceFS.
   * Strategic positioning and why `ruststorfs` eliminates Placement Groups (PGs).

7. **[07. Quantitative Technical Targets & KPIs](./07-target-specifications-and-kpis.md)**
   * Quantitative SLAs: $p50 < 150\mu s$, $p99 < 500\mu s$, $\ge 1,000,000\text{ IOPS/node}$, $\ge 90\%$ NVMe throughput.
   * Storage, RDMA/TCP transport, HA/durability specifications, and reference benchmark hardware.

8. **[08. Standard Benchmark Suites & Verification Methodology](./08-standard-benchmark-suites.md)**
   * Six industry-standard verification suites: `fio`, `mdtest`, `IOR`, `MLPerf Storage`, `xfstests`/`pjdfstest`, and `criterion`.
   * Phased verification acceptance matrix.

9. **[09. OpenStack Manila Integration & Zero-Trust Direct Connect](./09-openstack-manila-integration.md)**
   * Native `RuststorFSDriver` for OpenStack Manila, automatic Keystone multi-tenancy (`Tenant` $\to$ `Volume` $\to$ `Subvolume`), and Zero-Trust Direct Connect (Opaque Tickets, Virtual Inode Jailing, RDMA PD/`rkey`, IP-anchored HMAC).
   * Performance and security comparison vs. `virtiofs`, NFS-Ganesha, and CephFS Native.

10. **[10. CLI & Real-Time Observability Outputs (`rstcli`)](./10-cli-and-observability-outputs.md)**
    * Authentic terminal outputs (`cluster status`, `cluster tree`, `pool list`, `node list`, `tenant show`, `subvolume issue-ticket`) and OpenMetrics `/metrics` telemetry.

---

## 📊 Performance Benchmarks & Roadmap

* **[01. Industry-Standard Benchmark Acceptance Report](../benchmarks/01-benchmark-report.md)**
* **[02. 4-Tier Benchmark Methodology & Tuning Guide](../benchmarks/02-benchmark-methodology.md)**
* **[Strategic Roadmap (`ROADMAP.md`)](../../ROADMAP.md)**

---

> **Copyright:** © 2026 HoanNV (RustStorFS) — **All Rights Reserved**. See [LICENSE](../../LICENSE) for details. Commercial & POC inquiries: **contact@ruststorfs.com**.
