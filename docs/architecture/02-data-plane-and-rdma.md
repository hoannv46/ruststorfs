# 02. Data Plane, RDMA & Parallel Data Transfer

## 1. Parallel NFS (pNFS — RFC 5661 / RFC 8881)

In traditional NFSv3/v4 architectures, all file data must funnel through a single NFS server, creating severe network bandwidth and CPU bottlenecks.

`ruststorfs` adopts the **pNFS (Parallel NFS)** architecture to unlock direct parallel I/O:
* **MDS as the pNFS Control Server:** Manages directory hierarchies, inodes, access control, and layout operations (`LAYOUTGET`, `LAYOUTCOMMIT`, `LAYOUTRETURN`).
* **Storage Nodes as pNFS Data Servers (DS):** Handle direct parallel read/write operations on data blocks and extents.
* **Supported Layout Standards:** Supports File Layout and Flex Files Layout (RFC 8435), allowing standard Linux kernel NFS clients (`nfs.ko`) or custom native clients to stripe I/O directly across multiple Storage Nodes simultaneously.

```text
       +------------------------------------+
       |       NFS Client (Kernel / App)    |
       +------------------------------------+
              |                       |
   1. LAYOUTGET                       | 2. Direct Parallel I/O
              v                       v
       +-------------+        +-------------------+
       |     MDS     |        |   Storage Nodes   |
       | (Metadata)  |        | (DS1, DS2, DS3..) |
       +-------------+        +-------------------+
```

---

## 2. RDMA Transport Engine (RoCEv2 / InfiniBand)

Remote Direct Memory Access (RDMA) is essential for sustaining microsecond-level latency and 100GbE–200GbE line-rate throughput without saturating host CPUs.

### A. Operating Principles in `ruststorfs`
* **Queue Pairs (QP):** Uses Reliable Connection (RC) or Unreliable Datagram (UD) Queue Pairs paired with `ruststorfs` zero-copy binary RPC framing.
* **Memory Registration (MR):**
  * Client data buffers (or GPU Host Memory) are registered with the Host Channel Adapter (HCA).
  * Storage Nodes execute one-sided **`RDMA Read`** operations to pull data from clients or **`RDMA Write`** operations to push data directly into client memory.
  * **Zero CPU Copy:** Neither the client CPU nor the Storage Node CPU participates in copying payloads between kernel space and user space.

### B. Safe Rust RDMA Abstraction
The RDMA transport layer wraps `rdma-core` (`ibverbs`) with safe Rust abstractions:
* **RAII Memory Lifetimes:** Guarantees deterministic `ibv_dereg_mr` cleanup to prevent memory leaks or DMA use-after-free bugs.
* **Async Completion Integration:** Wraps Completion Queues (CQ) into Rust `Future` primitives seamlessly integrated with async/polling runtimes and `io_uring`.

---

## 3. Chunking & Striping Strategy

Files in `ruststorfs` are partitioned into fixed or configurable chunks for maximal parallelism:
* **Chunk Size:** Defaults optimized for sequential NVMe throughput and AI batch reads (4MB–16MB stripe units within 64MB chunks).
* **Striping Pattern:**
  * Large files are divided into stripe blocks (e.g., 1MB or 4MB).
  * Stripe Block $0$ resides on Storage Node $A$, Stripe Block $1$ on Storage Node $B$, and so on.
  * Reading a large 10GB file allows a client to issue concurrent RDMA transfers across 16+ Storage Nodes simultaneously, multiplying aggregate read bandwidth linearly.

```text
Large File (16MB)
[  0MB -  4MB ]  ---> Node 1 (NVMe Disk 0)
[  4MB -  8MB ]  ---> Node 2 (NVMe Disk 1)
[  8MB - 12MB ]  ---> Node 3 (NVMe Disk 0)
[ 12MB - 16MB ]  ---> Node 4 (NVMe Disk 1)
```

---

## 4. Data Protection: Erasure Coding (EC) & Replication

To combine high durability with maximum storage efficiency and low latency:
1. **3-Way Replication (ParallelRaft):** Used for Metadata WAL and latency-critical hot NVMe workloads where minimal write latency is paramount (no parity computation overhead).
2. **Reed-Solomon Erasure Coding (e.g., $4+2$, $8+2$, or $8+4$):**
   * Reduces raw storage overhead by $50\% - 66\%$ compared to 3-way replication.
   * **SIMD-Accelerated in Rust:** Leverages hardware AVX2, AVX-512, or ARM NEON instructions for Galois Field parity calculations at tens of GB/s per CPU core.

---

## 5. NVIDIA GPUDirect Storage (GDS) Readiness

In GPU-accelerated AI clusters, the traditional data path:
$$\text{Storage Node} \xrightarrow{\text{RDMA}} \text{Host RAM} \xrightarrow{\text{PCIe}} \text{GPU VRAM}$$
introduces bounce-buffer latency and saturates Host RAM and CPU cycles.

The `ruststorfs` Data Plane is designed for **NVIDIA GPUDirect Storage (GDS)**:
* **Direct DMA to VRAM:** Integrates with `cuFile` / `nvidia-fs` so the HCA transfers incoming RDMA payloads directly into GPU HBM over the PCIe switch or NVLink fabric.
* Reduces end-to-end I/O latency by up to $70\%$ while freeing host CPUs for preprocessing and orchestration.
