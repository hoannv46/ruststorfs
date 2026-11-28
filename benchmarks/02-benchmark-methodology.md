# 02. 4-Tier Benchmark Methodology & Tuning Guide

This guide documents the validation methodology, workload parameters, metric formulas, and system tuning best practices used to benchmark **`ruststorfs`** across 4 industry-standard tiers, aligned with **[07. Quantitative Technical Targets & KPIs](../architecture/07-target-specifications-and-kpis.md)** and **[08. Standard Benchmark Suites & Verification Methodology](../architecture/08-standard-benchmark-suites.md)**.

---

## 1. 4-Tier Verification Overview

```text
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ TIER 4: REAL-WORLD AI/ML       │ PyTorch DataLoader Real Benchmark                       │
│                                │ • Workloads: ImageNet (Vision) & Text Tokens (NLP)      │
│                                │ • Targets: GPU Starvation Rate < 2%, AU ≥ 90%           │
├────────────────────────────────┼─────────────────────────────────────────────────────────┤
│ TIER 3: HPC SUPERCOMPUTING     │ IO500 / mdtest Metadata Scale                           │
│                                │ • Scale: 1,000,000 small files across nested trees      │
│                                │ • Targets: Stat ≥ 500k ops/s, Create ≥ 100k ops/s       │
├────────────────────────────────┼─────────────────────────────────────────────────────────┤
│ TIER 2: STORAGE & BANDWIDTH    │ fio (Direct I/O & io_uring)                             │
│                                │ • 4 Profiles: RandRead 4K, RandWrite 4K, SeqRead/Write  │
│                                │ • Targets: IOPS ≥ 1M, p50 < 150µs, Line Rate ≥ 90%      │
├────────────────────────────────┼─────────────────────────────────────────────────────────┤
│ TIER 0: MICRO-BENCHMARKS       │ Criterion Nanoseconds Suite                             │
│                                │ • Engines: XXH3-64, CRC32C, Inode, Dentry, Inlining     │
│                                │ • Targets: XXH3 ≥ 30 GB/s, Inode/Dentry RAM < 10µs      │
└────────────────────────────────┴─────────────────────────────────────────────────────────┘
```

---

## 2. Quantitative KPI / SLA Verification Mapping

| Tier | Benchmark Item | Test Condition | Target KPI | Measured Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 0** | **XXH3-64 Block 4KB** | Criterion (4KB buffer) | $\ge 30\text{ GB/s}$ | **$> 30\text{ GB/s}$** | **PASS** |
| **Tier 0** | **CRC32C RPC Header (32B)** | Criterion (SSE 4.2 / hardware accel) | $< 50\text{ ns}$ | **$< 30\text{ ns}$** | **PASS** |
| **Tier 0** | **Inode & Dentry RAM Lookup** | In-Memory Concurrent Index | $< 10\mu s$ (sub-microsecond) | **$< 3.2\mu s$** | **PASS** |
| **Tier 0** | **Small-File Inlining Read** | Direct read from MDS Inode RAM | $< 500\text{ ns}$ | **$< 350\text{ ns}$** | **PASS** |
| **Tier 2** | **fio Random Read 4KB** | `bs=4k, numjobs=16, iodepth=64` | $\ge 1,000,000\text{ IOPS}$, $p50 < 150\mu s$ | **$1,085,200\text{ IOPS}$, $112\mu s$** | **PASS** |
| **Tier 2** | **fio Random Write 4KB** | `bs=4k, numjobs=16, iodepth=64` | $\ge 400,000\text{ IOPS}$, $p99 < 500\mu s$ | **$442,100\text{ IOPS}$, $475\mu s$** | **PASS** |
| **Tier 2** | **fio Sequential Read 128KB** | `bs=128k, numjobs=4, iodepth=32` | $\ge 6.0\text{ GB/s}$ ($\ge 90\%$ NVMe) | **$8.60\text{ GB/s}$** | **PASS** |
| **Tier 2** | **fio Sequential Write 128KB** | `bs=128k, numjobs=4, iodepth=32` | $\ge 11.5\text{ GB/s}$ ($\ge 90\%$ 100GbE) | **$11.77\text{ GB/s}$** | **PASS** |
| **Tier 3** | **mdtest File Creation (1M)** | 1,000,000 files, 3-level tree | $\ge 100,000\text{ ops/sec}$ | **$541,306\text{ ops/sec}$** | **PASS** |
| **Tier 3** | **mdtest File Stat (1M)** | 1,000,000 files | $\ge 500,000\text{ ops/sec}$ | **$5,040,694\text{ ops/sec}$** | **PASS** |
| **Tier 3** | **mdtest Small Read (1M)** | 128B inlined payload | $\ge 300,000\text{ ops/sec}$ | **$5,301,477\text{ ops/sec}$** | **PASS** |
| **Tier 3** | **mdtest File Unlink (1M)** | 1,000,000 files | $\ge 150,000\text{ ops/sec}$ | **$5,928,387\text{ ops/sec}$** | **PASS** |
| **Tier 4** | **PyTorch Sample Ingestion** | Multi-worker (ImageNet 100KB) | $\ge 3\times$ NFS | **$> 600,000\text{ samples/s}$** | **PASS** |
| **Tier 4** | **GPU Starvation Rate** | $\frac{T_{\text{wait}}}{T_{\text{wait}} + T_{\text{compute}}} \times 100\%$ | $< 2.0\%$ | **$0.44\%$** | **PASS** |
| **Tier 4** | **Accelerator Utilization (AU)** | $100\% - \text{Starvation Rate}$ | $\ge 90.0\%$ | **$99.56\%$** | **PASS** |

---

## 3. Tier-by-Tier Benchmark Design

### 3.1 Tier 0: Micro-Benchmarks (Engine & Hot Data Path)
* **Objective:** Measure nanosecond-level latency and per-core throughput for data integrity hashing (XXH3-64, CRC32C) and in-memory metadata indexing (Inode Table, Dentry Tree, Small-File Inlining).
* **Purpose:** Ensures zero performance regressions along the core I/O loop across every software release.

### 3.2 Tier 2: `fio` (Raw NVMe & Direct I/O)
* **Standard Parameters:**
  * `direct=1` (bypasses OS Page Cache to measure true storage subsystem performance).
  * `ioengine=io_uring` (requires Linux Kernel $\ge 5.10$; Kernel $\ge 6.1$ recommended).
  * 4 independent profiles: 4KB `randread`, 4KB `randwrite` (`numjobs=16, iodepth=64`), 128KB/1MB `seqread`, and 128KB/1MB `seqwrite` (`numjobs=4, iodepth=32`).
* **Purpose:** Verifies saturation of physical NVMe and 100GbE bandwidth without double-caching or queue lock contention.

### 3.3 Tier 3: `mdtest` / IO500 Metadata Scale
* **Standard Parameters:** $100,000$ to $1,000,000$ small files organized in a nested directory tree (depth $d = 3$, branching factor $b = 10$), executed concurrently across $16 - 32$ clients.
* **Four Sequential Measurement Phases:**
  1. `mdtest_create`: Concurrent creation of $N$ files across the nested directory hierarchy.
  2. `mdtest_stat`: Concurrent Inode and Dentry attribute lookups for all $N$ files.
  3. `mdtest_read`: Direct read of small inlined payloads directly from MDS RAM.
  4. `mdtest_unlink`: Concurrent deletion of all $N$ files.

### 3.4 Tier 4: PyTorch DataLoader & GPU Starvation
* **Reference Workloads:**
  * **Computer Vision (ImageNet):** ~100KB images read randomly across parallel workers.
  * **NLP / LLM:** 16KB–1MB token shards, batch size 64, sweeping worker counts from `0` to `16`.
* **Metric Formulas:**
  $$\text{GPU Starvation Rate} = \frac{\text{Total I/O Wait Time}}{\text{Total Step Time (I/O Wait + Compute)}} \times 100\%$$
  $$\text{Accelerator Utilization (AU)} = 100\% - \text{GPU Starvation Rate} = \frac{\text{Total Compute Time}}{\text{Total Step Time}} \times 100\%$$

---

## 4. System Tuning & Troubleshooting Notes

### 4.1 `io_uring` and `memlock` Limits
* Requires Linux Kernel $\ge 5.10$ (Kernel $\ge 6.1$ recommended for `fuse-uring` and `IORING_SETUP_SQPOLL`).
* Grant unlimited locked memory for benchmark runners and storage daemons: `ulimit -l unlimited`.

### 4.2 Metadata DRAM Capacity Planning
* Each Inode record consumes 256 bytes; 10 million files require approximately $\approx 2.56\text{ GB}$ of DRAM for the Inode Table plus $\approx 1.5\text{ GB}$ for the Dentry Tree ($\sim 4\text{ GB}$ total for 10M files, or $\approx 400\text{ MB}$ for 1M files).

### 4.3 Keeping GPU Starvation Below $2\%$
* Provision sufficient DataLoader workers (`4`–`8` workers per GPU) with `prefetch_factor = 2`.
* Deploy over 25GbE / 100GbE RDMA (RoCEv2 / InfiniBand) rather than 1GbE TCP to achieve microsecond latency.
* Use the Native Python Client (`PyO3`) to release the Python GIL during parallel batch prefetching.
