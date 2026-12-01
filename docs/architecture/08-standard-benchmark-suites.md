# 08. Standard Benchmark Suites & Verification Methodology

This document defines the **6 industry-standard benchmark suites** used to evaluate, validate, and verify the performance and correctness of `ruststorfs`.

Every performance claim made for `ruststorfs` is anchored to reproducible methodologies across these standard tools.

---

## 1. 6-Tier Verification Matrix

```text
┌─────────────────────────────────────────────────────────────┐
│ TIER 4: REAL-WORLD AI/ML    │ MLPerf Storage Benchmark      │
│                             │ PyTorch DataLoader Training   │
├─────────────────────────────┼───────────────────────────────┤
│ TIER 3: HPC SUPERCOMPUTING  │ IOR (IO500 Parallel I/O)      │
│                             │ mdtest (IO500 Metadata Scale) │
├─────────────────────────────┼───────────────────────────────┤
│ TIER 2: STORAGE & BANDWIDTH │ fio (Flexible I/O Tester)     │
│                             │ Direct NVMe & RDMA Line Rate  │
├─────────────────────────────┼───────────────────────────────┤
│ TIER 1: POSIX CORRECTNESS   │ xfstests (Linux FS Suite)     │
│                             │ pjdfstest (POSIX Compliance)  │
├─────────────────────────────┼───────────────────────────────┤
│ TIER 0: MICRO-BENCHMARKS    │ criterion (Nanosecond Suite)  │
│                             │ XXH3 SIMD, Zero-Copy RPC      │
└─────────────────────────────┴───────────────────────────────┘
```

---

## 2. Benchmark Suite Specifications

### Benchmark 1: `fio` — Peak Throughput, IOPS & Latency (Raw Storage & RDMA)
`fio` is the primary industry reference tool for measuring NVMe hardware and network fabric limits.

#### Four Required `fio` Profiles
1. **Random Read 4KB (Peak IOPS & p50 Latency):**
   ```bash
   fio --name=randread_4k \
       --filename=/mnt/ruststorfs/testfile_100g \
       --ioengine=io_uring \
       --rw=randread \
       --bs=4k \
       --numjobs=16 \
       --iodepth=64 \
       --direct=1 \
       --runtime=60 \
       --time_based \
       --group_reporting
   ```
   * **Pass Criteria:** $\ge 1,000,000\text{ IOPS}$ per Storage Node; median latency $p50 < 150\mu s$.
2. **Random Write 4KB (ParallelRaft & p99 Tail Latency):**
   ```bash
   fio --name=randwrite_4k \
       --filename=/mnt/ruststorfs/testfile_100g \
       --ioengine=io_uring \
       --rw=randwrite \
       --bs=4k \
       --numjobs=16 \
       --iodepth=64 \
       --direct=1 \
       --runtime=60 \
       --time_based \
       --group_reporting
   ```
   * **Pass Criteria:** $\ge 400,000\text{ IOPS}$ (with $4+2$ Erasure Coding); tail latency $p99 < 500\mu s$.
3. **Sequential Read 1MB (AI Weight Loading Throughput):**
   ```bash
   fio --name=seqread_1m \
       --filename=/mnt/ruststorfs/testfile_100g \
       --ioengine=io_uring \
       --rw=read \
       --bs=1m \
       --numjobs=4 \
       --iodepth=32 \
       --direct=1 \
       --group_reporting
   ```
   * **Pass Criteria:** $\ge 90\%$ of raw physical NVMe read bandwidth ($6 - 12\text{ GB/s}$ per node).
4. **Sequential Write 1MB (LLM Checkpoint Write Throughput):**
   ```bash
   fio --name=seqwrite_1m \
       --filename=/mnt/ruststorfs/testfile_100g \
       --ioengine=io_uring \
       --rw=write \
       --bs=1m \
       --numjobs=4 \
       --iodepth=32 \
       --direct=1 \
       --group_reporting
   ```
   * **Pass Criteria:** Saturates $\ge 90\%$ of NIC line rate (100GbE $\approx 11.5\text{ GB/s}$).

---

### Benchmark 2: `mdtest` — Directory Tree & Small-File Metadata Scale (IO500)
`mdtest` is the gold standard for evaluating Metadata Server (MDS) scalability in the **IO500** rankings:

```bash
# Create 10 million small files across a hierarchical directory tree
mpirun -np 64 mdtest -z 3 -b 10 -I 1000 \
    -d /mnt/ruststorfs/mdtest_dir \
    -w 3901 -y -u
```
* **Pass Criteria:**
  * **File Stat (Lookup):** $\ge 500,000\text{ ops/sec}$ per MDS core (validates in-memory dentry index).
  * **File Creation:** $\ge 100,000\text{ ops/sec}$ (validates synchronous Raft WAL on NVMe).
  * **Small-File Read (3,901 bytes):** Validates **Small-File Inlining**; complete payload returned directly inside the Inode RPC response.
  * **File Removal (`unlink`):** $\ge 150,000\text{ ops/sec}$.

---

### Benchmark 3: `IOR` — Parallel Supercomputing Bandwidth (IO500 Parallel I/O)
`IOR` simulates large-scale parallel clusters reading and writing shared datasets concurrently:

```bash
# 32 concurrent client processes writing to a single shared file (N-to-1)
mpirun -np 32 ior -a POSIX -w -r -i 3 \
    -b 4g -t 16m \
    -o /mnt/ruststorfs/ior_shared.data \
    -C -e -g
```
* **Pass Criteria:**
  * **Linear Scalability $\ge 85\%$** when scaling from 1 client to 16+ clients.
  * Zero lock-contention throughput collapse when clients write to non-overlapping offsets within the same file (enabled by **ParallelRaft**).

---

### Benchmark 4: `MLPerf Storage Benchmark` — AI/ML Training Validation
Official benchmark suite maintained by **MLCommons** to evaluate storage feeding high-end GPU accelerators:

* **Reference Workloads:**
  1. **ResNet-50 (ImageNet):** > 1.2 million random small JPEG images.
  2. **3D U-Net:** Large 3D medical imaging volumes (high-bandwidth sequential slices).
  3. **CosmoFlow:** Large-scale scientific astrophysics tensors.
* **Pass Criteria:**
  * **Accelerator Utilization (AU):** **$\text{AU} \ge 90\%$**.
  * **GPU Starvation Rate:** **$< 2\%$** GPU time spent waiting on I/O.

---

### Benchmark 5: `xfstests` & `pjdfstest` — POSIX Correctness & Crash Consistency
Standard Linux Kernel file system compliance and integrity test suites:

```bash
# Execute the generic xfstests group against a ruststorfs mount point
./check -g generic
```
* **Validation Scope:**
  * Power-loss **Crash Consistency** and WAL replay durability.
  * Edge-case correctness: atomic `rename` on open files, `fallocate`, large file truncation, symlink loops, and POSIX file locking (`fcntl`).
* **Pass Criteria:** **100% pass rate** across applicable generic network file system tests.

---

### Benchmark 6: `criterion` — Nanosecond Micro-Benchmarks
Executed continuously in internal CI/CD to prevent hot-path performance regressions:

* **Nanosecond Budgets:**
  * `XXH3-64` checksum (4KB block): $\ge 30\text{ GB/s}$ per CPU core.
  * Binary RPC Header parsing (32 bytes): $< 50\text{ ns}$.
  * In-memory Extent/Chunk allocation: $< 500\text{ ns}$.
  * Reed-Solomon Galois Field Erasure Coding (AVX-512): $\ge 15\text{ GB/s}$ per core.

---

## 3. Phased Verification Matrix

| Verification Phase | Required Benchmark Suites | Test Environment | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **Phase 1 (Data Engine)** | `fio` (Direct I/O, SQPOLL), `criterion` | Single-Node NVMe | $\ge 85\%$ physical NVMe throughput |
| **Phase 2 (MDS & POSIX)** | `mdtest` (Metadata), `xfstests` | 3-Node MDS Cluster | Lookup $\ge 500\text{k ops/s}$, 100% POSIX tests passed |
| **Phase 3 (RDMA & AI)** | `MLPerf Storage`, `fio` over RDMA | RoCEv2 / IB Fabric | ImageNet $\ge 3\times$ NFS, AU $\ge 90\%$, $p99 < 500\mu s$ |
| **Phase 4 (Scale & HA)** | `IOR` N-to-1, Chaos Testing | Multi-Pod K8s Cluster | Linear RWX scaling, RPO = 0, RTO $< 3\text{s}$ on node failure |

---

## 4. Published Results & Detailed Methodology

* **Executive Benchmark Acceptance Report:** See [benchmarks/01-benchmark-report.md](../benchmarks/01-benchmark-report.md).
* **4-Tier Benchmark Methodology & Tuning Guide:** See [benchmarks/02-benchmark-methodology.md](../benchmarks/02-benchmark-methodology.md).
