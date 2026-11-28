# 07. Quantitative Technical Targets & KPIs

This document defines the quantitative Key Performance Indicators (KPIs), Service Level Agreements (SLAs), acceptance criteria, and **technical target specifications** for `ruststorfs`.

---

## 1. Core Performance KPIs & SLAs

Measured on an All-Flash NVMe cluster connected via 25GbE / 100GbE RDMA (RoCEv2 or InfiniBand).

| Metric Category | `ruststorfs` Quantitative Target | Test / Benchmark Condition | Comparison vs. CephFS / NFS |
| :--- | :--- | :--- | :--- |
| **Random Read Latency (p50)** | **$< 150\mu s$** | `fio` 4KB random read over RDMA | **10–20× faster** (CephFS: $2 - 5\text{ms}$) |
| **Tail Latency (p99)** | **$< 500\mu s$** | High concurrent write load (ParallelRaft active) | **20–50× faster** (CephFS: $> 20\text{ms}$) |
| **Inode Lookup Latency (Metadata)** | **$< 10\mu s$** | In-memory Dentry / Inode index | **100× faster** (NFS/CephFS: $0.5 - 2\text{ms}$) |
| **Sequential I/O Throughput** | **$\ge 90\%$ physical NVMe speed**<br>*($6 - 12\text{ GB/s}$ per Storage Node)* | `fio` sequential read/write `bs=1MB`, `iodepth=32` | Eliminates double-caching |
| **Network Bandwidth Saturation** | **$\ge 95\%$ Line Rate**<br>*(100GbE $\approx 11.5\text{ GB/s}$, 200GbE $\approx 23\text{ GB/s}$)* | Large file streaming via One-Sided RDMA Write | Optimized zero-copy memory pinning |
| **Random 4KB IOPS** | **$\ge 1,000,000\text{ IOPS}$** per Storage Node | Direct NVMe I/O via `io_uring SQPOLL` | Ceph OSD typically achieves $50\text{k} - 100\text{k IOPS}$ |
| **Metadata Throughput** | **$\ge 500,000\text{ ops/sec}$** per MDS CPU core | `mdtest` concurrent create/stat | Lock-free sharded MDS index |

---

## 2. Detailed Technical Specifications

### A. Capacity & Scale Limits
* **Maximum Cluster Capacity:** $16\text{ Exabytes (EB)}$.
* **Maximum Single File Size:** $1\text{ Exabyte (EB)}$.
* **Maximum Inode Count:** $2^{64} - 1$ (architecturally unbounded; practical target $\ge 10\text{ billion inodes}$).
* **Files per Directory:** Supports $\ge 100\text{ million files}$ in a single directory without lookup degradation (via Adaptive Radix Tree + Dynamic Hash Sharding).
* **Chunk Allocation Unit:** Default **$64\text{MB}$** (configurable range: $4\text{MB} - 128\text{MB}$).
* **In-Chunk Block Granularity:** **$4\text{KB}$** and **$64\text{KB}$**.
* **Small-File Inlining Threshold:** Small files (configurable up to $\le 4096\text{ bytes}$) stored directly inside the MDS Inode record.

### B. On-Disk Storage Characteristics
* **Page-Aligned Direct I/O:** Chunk Headers, 64MB Data Block regions, and Checksum Trailers are strictly $4096\text{-byte}$ aligned for optimal `O_DIRECT` + `io_uring` performance on NVMe drives.
* **End-to-End Data Integrity:** Every 4KB data block is protected by high-speed **XXH3-64** checksums combined with **CRC32C** metadata header verification to detect silent data corruption (bit-rot) instantaneously.
* **Local Space Management:** Storage Nodes manage local block allocation via lock-free bitmaps, eliminating round-trips to the MDS during intra-chunk writes.

### C. Transport & Network Specifications
* **Zero-Copy Binary RPC Framing:** Ultra-compact fixed 32-byte RPC header with hardware-accelerated CRC32C integrity checks and asynchronous request multiplexing.
* **RDMA Transport Parameters:**
  * Transport Mode: **Reliable Connection (RC)** Queue Pairs.
  * Max Inline Data: **$256\text{ bytes}$** (bypasses Receive Queues for small metadata responses).
  * Memory Pool: Pre-allocated Linux HugePages (2MB / 1GB) with **$8\text{GB} - 32\text{GB}$ per node** pre-registered with the HCA.
  * Completion Queues: Pinned polling threads per CPU core (Zero-Interrupt mode).
* **Async TCP Fallback:**
  * Zero-copy send/receive via Linux `io_uring` (`IORING_OP_SEND_ZC` / `IORING_OP_RECV`).
  * Socket tuning: `TCP_NODELAY`, `SO_KEEPALIVE`, `SO_BUSY_POLL`.

### D. Durability, High Availability & Consistency
* **Data Redundancy Policies:**
  * **Metadata & WAL:** Synchronous 3-way replication via Raft consensus.
  * **Data Chunks:** Flexible **Reed-Solomon Erasure Coding (EC)**:
    * Standard profile: **$4+2$** (tolerates 2 simultaneous node failures, $50\%$ storage overhead).
    * High-density profile: **$8+2$** or **$8+4$** (optimized capacity efficiency and Rack failure-domain alignment).
* **Recovery Point Objective (RPO):** **$0$** (every acknowledged write is durably persisted to NVMe WAL / EC stripes with zero data loss).
* **Recovery Time Objective (RTO):**
  * MDS Leader Failover: **$< 3\text{ seconds}$** (Raft election timeout $1000 - 2000\text{ms}$).
  * Storage Node Failover: **$< 1\text{ second}$** (clients transparently fail over to replica/parity nodes via cached Layout metadata).
* **Bit-Rot Detection & Background Scrubbing:**
  * Background Scrubber scans drives at $\ge 500\text{ MB/s}$ per drive, automatically detecting and healing bit-rot via checksums and Erasure Coding while capping foreground I/O impact at $< 5\%$.

### E. Client & AI Engine Specifications
* **PyTorch / AI Native Loader:**
  * Native Python extension (`PyO3` / Rust).
  * Supports direct loading into Pinned Host Memory (`cudaHostAlloc`) and GPUDirect Storage (`cuFile`).
  * Zero Python GIL contention: all batch prefetching runs on Rust background thread pools.
* **POSIX FUSE (`fuse-uring`):**
  * Full standard syscall coverage: `open`, `close`, `read`, `write`, `pread`, `pwrite`, `stat`, `fstat`, `lstat`, `mkdir`, `rmdir`, `readdir`, `unlink`, `rename`, `symlink`, `readlink`, `truncate`, `ftruncate`, `fsync`, `fdatasync`, `chmod`, `chown`.
* **Kubernetes CSI Driver:**
  * Spec compliance: **K8s CSI Spec v1.8+**.
  * Access modes: `ReadWriteMany (RWX)`, `ReadOnlyMany (ROX)`, `ReadWriteOnce (RWO)`.
  * Features: Dynamic Provisioning, Online Volume Expansion, CoW Volume Snapshots.

---

## 3. AI/ML Workload KPIs

1. **Millions-of-Small-Files Dataset Ingestion:**
   * Computer Vision training on ImageNet (> 1.2 million images, ~100KB average size).
   * **Target:** Native Client ingestion throughput **$\ge 3 - 5\times$ faster** than standard NFSv3/v4 or CephFS mounts.
2. **Eliminating GPU Starvation:**
   * Distributed training (DDP / FSDP) across 8-GPU or multi-node GPU clusters.
   * **Target:** **GPU I/O Wait / Starvation Rate $< 2\%$** sustained throughout training epochs.
3. **LLM Checkpointing Throughput:**
   * Large Language Model checkpoints (50GB – 200GB weights + optimizer states).
   * **Target:** Saturate network NIC line rate ($\ge 90\%$) to minimize training pause-to-checkpoint overhead.

---

## 4. Reference Hardware Testbed

* **Minimum Lab / Evaluation Environment:**
  * 3 VMs or physical servers (1 Client, 1 MDS, 2 Storage Nodes).
  * Storage: PCIe 3.0 / 4.0 NVMe SSDs.
  * Network: 10GbE / 25GbE with Soft-RoCE (`rdma_rxe`) or Mellanox ConnectX-4/5/6 NICs.
* **Production Benchmark Environment:**
  * 4–8 Storage Nodes equipped with All-Flash PCIe 4.0 / 5.0 NVMe SSDs.
  * Lossless RoCEv2 / InfiniBand HDR (200Gbps) fabric with ECN/PFC enabled.
  * GPU Compute: 1–2 NVIDIA A100/H100 nodes for real-world GPU starvation and Accelerator Utilization (AU) validation.
