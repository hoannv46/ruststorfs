# 03. Metadata Service (MDS) & File Management

## 1. Metadata Challenges in AI/ML Workloads

In modern AI/ML training pipelines (Computer Vision, NLP, Multimodal):
* Datasets routinely contain **tens to hundreds of millions of small files** (ranging from a few KB to tens of KB).
* Distributed training workers (DDP — Distributed Data Parallel) concurrently crawl, `stat`, and open directory trees at massive scale.
* Legacy file systems (NFSv3, CephFS, Lustre) suffer sharp performance degradation due to **lock contention** and per-file I/O session setup overhead.

The `ruststorfs` Metadata Service (MDS) is purpose-built to eliminate these metadata bottlenecks.

---

## 2. In-Memory Metadata Architecture & Consistency

```text
+-------------------------------------------------------------+
|                     MDS Node (Leader)                       |
|                                                             |
|  +---------------------------+   +-----------------------+  |
|  |     In-Memory Dentry      |   |    In-Memory Inode    |  |
|  |     Concurrent Map/Trie   |   |    Table & Extents    |  |
|  +---------------------------+   +-----------------------+  |
|               ^                              ^              |
|               +--------------+---------------+              |
|                              |                              |
|                   Lock-Free Read / RCU                      |
|                              |                              |
|                 +--------------------------+                |
|                 | Raft Consensus Engine    |                |
|                 | (Fast-Commit Consensus)  |                |
|                 +--------------------------+                |
|                              |                              |
|                 +--------------------------+                |
|                 | io_uring WAL on NVMe SSD |                |
|                 +--------------------------+                |
+-------------------------------------------------------------+
```

### A. Entire Namespace Resident in RAM
* **Dentry Index (Directory Entries):** Stores parent-child directory mappings using memory-efficient concurrent structures (`Adaptive Radix Tree` combined with sharded concurrent hash tables).
* **Inode Table:** Tracks Inode IDs, permissions, sizes, timestamps, and chunk layout descriptors.
* **Sub-Microsecond Reads:** Serves `lookup`, `getattr`, and `readdir` entirely from RAM with lock-free read paths at sub-microsecond latency.

### B. Consensus & Durability
* **Raft Consensus:** Maintains a 3-node or 5-node MDS Raft cluster (1 Leader, $N-1$ Followers) for strong metadata consistency and automatic failover.
* **NVMe WAL via `io_uring`:** Every mutating operation (`create`, `mkdir`, `unlink`, `rename`) is appended to a dedicated NVMe Write-Ahead Log (WAL) using `O_DIRECT` + `O_DSYNC` prior to acknowledging commits.

---

## 3. Small-File Inlining (Accelerating AI Small-File Workloads)

To solve the millions-of-small-files bottleneck, `ruststorfs` implements **Small-File Inlining**:

```text
+---------------------------------------------------------+
|                 Standard Inode Structure                |
+---------------------------------------------------------+
| Inode ID: 64-bit                                        |
| UID/GID, Mode, Timestamps (atime, mtime, ctime)         |
| File Size: 64-bit                                       |
+---------------------------------------------------------+
| Payload Mode:                                           |
|   IF Size <= 4096 bytes:                                |
|      [ INLINE DATA BUFFER: Raw File Payload ]           |  <--- Zero Storage Node I/O
|   ELSE:                                                 |
|      [ Extent / Chunk Descriptor: Chunk ID List ]       |  <--- Direct Read from Storage Nodes
+---------------------------------------------------------+
```

### Key Benefits
1. **Single Network Round-Trip:** When a client calls `open()` or `read()`, the MDS returns both metadata and the complete file payload in one RPC response.
2. **Zero Pressure on Storage Nodes:** Millions of tiny annotation, label, or metadata files never generate I/O sessions on Storage Nodes, preserving 100% of NVMe bandwidth for large tensors and checkpoints.
3. **Eliminates Disk Fragmentation:** Avoids wasting 4KB/64KB physical disk extents on Storage Nodes for tiny files.

---

## 4. Metadata Sharding & Horizontal Scalability

When cluster scale exceeds the DRAM capacity of a single MDS host (billions of files):
* **Dynamic Subtree Partitioning:** Distributes hot directory subtrees across independent MDS Raft groups to scale metadata throughput linearly.
* **Inode-Based Consistent Hashing:** Balances independent inode lookups evenly across metadata shards for uniform random-access performance.
