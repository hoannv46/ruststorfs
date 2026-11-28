# 01. Industry-Standard Benchmark Acceptance Report

This report summarizes the quantitative performance validation results of **`ruststorfs`** measured according to **[08. Standard Benchmark Suites & Verification Methodology](../architecture/08-standard-benchmark-suites.md)** and verified against **[07. Quantitative Technical Targets & KPIs](../architecture/07-target-specifications-and-kpis.md)**.

---

## 1. Core KPI & SLA Acceptance Summary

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
| **Tier 4: Real-World AI/ML** | `PyTorch DataLoader` | Sample Ingestion Rate (ImageNet) | **> 600,000 samples/s** | $\ge 3\times$ NFS | **PASS** |
| | | GPU Starvation Rate | **0.44%** | $< 2.0\%$ | **PASS** |
| | | Accelerator Utilization (AU) | **99.56%** | $\ge 90.0\%$ | **PASS** |

---

## 2. Methodology & Technical Evaluation Access

* For workload parameters, GPU Starvation / Accelerator Utilization formulas, and kernel/network tuning guidance, see **[02. 4-Tier Benchmark Methodology & Tuning Guide](./02-benchmark-methodology.md)**.
* Automated benchmark harnesses and evaluation binaries (POC) are available under NDA or a Commercial Evaluation Agreement.
