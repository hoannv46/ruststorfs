# 01. System Overview & Layered Architecture

## 1. Vision & Design Goals

`ruststorfs` is engineered to eliminate I/O bottlenecks in the era of large-scale AI/ML training and High-Performance Computing (HPC), where:
* GPU clusters (H100, B200, etc.) suffer from **GPU starvation** because legacy storage cannot sustain millions of samples per second.
* Tens or hundreds of millions of **small files** overwhelm traditional distributed file systems due to severe metadata overhead.
* Large model **checkpoints** (hundreds of GBs to TBs) must be flushed to persistent storage as quickly as possible to minimize training pause times.

### Core Design Principles
1. **Strict Separation of Control Plane and Data Plane:** User data never traverses the Metadata Server (MDS).
2. **Zero-Copy & Kernel Bypass:** Maximize throughput and minimize latency via RDMA (RoCEv2 / InfiniBand) and Linux `io_uring`.
3. **Rust-Native Safety & Concurrency:** Eliminate data races and memory leaks without Garbage Collection (GC) pauses.
4. **Multi-Protocol Access:** Unified support for Native Client SDKs, POSIX FUSE, pNFS (NFSv4.1/4.2), and Kubernetes CSI.

---

## 2. High-Level System Architecture

```mermaid
flowchart TB
    subgraph ClientTier["CLIENT TIER & ACCESS INTERFACES"]
        direction TB
        subgraph Apps["Applications"]
            PYTORCH["PyTorch / AI Training"]
            K8S_PODS["Kubernetes Pods (RWX)"]
            LEGACY["Legacy Apps / POSIX"]
        end

        subgraph AccessInterfaces["Access Interfaces"]
            NATIVE["Native Rust Client\n(C / Python PyO3 Bindings)"]
            CSI["K8s CSI Driver\n(Controller & Node Plugin)"]
            FUSE["POSIX Client\n(FUSE / fuse-uring)"]
            NFS_GW["NFSv4.1 / pNFS\nGateway Daemon"]
        end

        PYTORCH --> NATIVE
        K8S_PODS --> CSI
        CSI --> FUSE
        LEGACY --> FUSE
        LEGACY --> NFS_GW
    end

    subgraph NetworkTier["TRANSPORT & NETWORK TIER"]
        RDMA["RDMA Fabric (RoCEv2 / InfiniBand - Zero-Copy)"]
        TCP_ZC["Async TCP (io_uring Zero-Copy Fallback)"]
    end

    subgraph ControlPlane["CONTROL PLANE: METADATA CLUSTER (MDS)"]
        MDS_LEADER["MDS Leader (In-Memory Inode/Dentry + Layouts)"]
        MDS_FOLLOWER1["MDS Follower"]
        MDS_FOLLOWER2["MDS Follower"]
        MDS_LEADER <==>|"Raft Consensus / NVMe WAL"| MDS_FOLLOWER1
        MDS_LEADER <==>|"Raft Consensus / NVMe WAL"| MDS_FOLLOWER2
    end

    subgraph DataPlane["DATA PLANE: STORAGE NODES (DS)"]
        DS1["Storage Node 1\n(NVMe + io_uring)"]
        DS2["Storage Node 2\n(NVMe + io_uring)"]
        DS3["Storage Node 3\n(NVMe + io_uring)"]
        DS4["Storage Node 4\n(NVMe + io_uring)"]
    end

    %% Control flow
    AccessInterfaces -.->|"1. Metadata RPC (Lookup, Get Layout, Lock)"| ControlPlane

    %% Data flow
    NATIVE ===>|"2. Direct RDMA Read/Write"| NetworkTier
    FUSE ===>|"2. Direct RDMA / TCP I/O"| NetworkTier
    NFS_GW ===>|"2. pNFS Direct Storage I/O"| NetworkTier
    NetworkTier ===> DS1 & DS2 & DS3 & DS4
```

---

## 3. End-to-End I/O Workflows

### A. Read Path
1. **Metadata Query:** The client sends a file lookup/read request (e.g., `/dataset/images/sample_001.jpg`) to the MDS Leader.
2. **Layout & Permission Check:** The MDS validates permissions, resolves the in-memory dentry cache, and returns a **Layout Descriptor**:
   * **Small files ($\le 4\text{KB}$):** File contents are returned immediately inside the Inode payload (**Small-File Inlining**), completing the entire read in a single network round-trip.
   * **Large files:** The layout specifies the chunk locations (e.g., *Chunk 0 on Node 1, Chunk 1 on Node 3, Chunk 2 on Node 4...*) along with a signed I/O capability token.
3. **Direct Parallel Transfer:** The client establishes direct parallel RDMA transfers to the target Storage Nodes hosting each chunk.
4. **Zero-Copy Delivery:** Each Storage Node reads directly from NVMe via `io_uring` into pre-registered memory and pushes the payload directly into client memory via **RDMA Write** with zero CPU copies.

### B. Write Path
1. **Layout Allocation:** The client requests write space allocation from the MDS. The MDS allocates chunk IDs across healthy, low-latency Storage Nodes with available capacity.
2. **Parallel Streaming:** The client stripes the outgoing data stream into chunks (e.g., 4MB–16MB stripe units) and streams them in parallel over RDMA to the Storage Nodes.
3. **Data Protection (Replication / Erasure Coding):**
   * **Replication Mode:** Data is replicated across $N$ nodes in parallel using ParallelRaft.
   * **Erasure Coding Mode (e.g., 4+2):** Parity blocks are computed with AVX-512/AVX2 SIMD acceleration and distributed across failure domains.
4. **Metadata Commit:** Once Storage Nodes confirm durable NVMe persistence, the client commits the updated file size, `mtime`, and layout metadata to the MDS to finalize the transaction.

---

## 4. Positioning vs. Existing Distributed Storage Systems

| Criterion | `ruststorfs` | CephFS / Lustre | JuiceFS | WekaFS / VAST Data |
| :--- | :--- | :--- | :--- | :--- |
| **Implementation Language** | **Rust (100%)** | C / C++ | Go + C | C / C++ (Proprietary) |
| **Data Plane** | **Direct NVMe + RDMA** | POSIX OS Page Cache | S3 / Object Storage (High Latency) | Direct NVMe + RDMA |
| **Native pNFS Support** | **Yes (Native)** | No (Custom clients / Ganesha proxy) | No | Yes |
| **AI Small-File Handling** | **Inlined in Inode** | Weak (High metadata overhead) | Good (External KV Metadata) | Excellent |
| **Licensing** | **Proprietary (All Rights Reserved)** | Open Source | Open Source / Commercial | Proprietary Commercial |
