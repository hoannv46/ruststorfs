# 05. High-Level Design (HLD)

## 1. Executive Summary & Core Architectural Principles

**`ruststorfs`** is a next-generation, high-performance distributed file system written in 100% Rust, purpose-built for large-scale AI/ML training clusters (PyTorch, TensorFlow, Ray, JAX) and cloud-native Kubernetes environments.

### Five Core Architectural Principles
1. **Strict Control Plane & Data Plane Disaggregation:** Metadata management (Control Plane) is fully decoupled from bulk chunk transfers (Data Plane). User payload data **never traverses the Metadata Server (MDS)**.
2. **Full OS-Bypass (Zero-Copy Data Path):** Combines **RDMA (RoCEv2 / InfiniBand)** with Linux **`io_uring` in `SQPOLL` mode** to achieve zero syscalls, zero context switches, and zero CPU memory copies along the hot data path.
3. **ParallelRaft Distributed Consensus:** Replaces traditional serialized Raft replication with out-of-order log append and out-of-order execution for non-overlapping LBA ranges, eliminating Head-of-Line (HoL) blocking and bounding tail latency ($p99 < 500\mu s$).
4. **Dual-Tier Access Architecture:**
   * **Express AI Lane:** User-space Native Client SDK wrapped via **`PyO3`** and embedded directly inside PyTorch `DataLoader`.
   * **Compatibility Lane:** Full POSIX compliance via **`fuse-uring`** alongside a lightweight **Micro-pNFS** Control Plane gateway (RFC 8435 Flex Files Layout).
5. **Small-File Inlining:** Files $\le 4\text{KB}$ are stored directly inside the MDS Inode payload, collapsing metadata lookup and file data retrieval into **a single network round-trip**.

---

## 2. System Context & Topology

```mermaid
flowchart TB
    subgraph ClientTier["CLIENT ACCESS TIER"]
        direction TB
        subgraph ComputeNodes["GPU / CPU Worker Nodes"]
            PYTORCH["PyTorch / AI Training Process"]
            K8S_POD["Kubernetes Pods (Distributed Training)"]
            LEGACY_APP["Legacy Linux Applications"]
        end

        subgraph ClientDrivers["Client Interfaces"]
            NATIVE_SDK["Native Client SDK (PyO3 / C-ABI)"]
            FUSE_DRIVER["POSIX FUSE Driver (fuse-uring)"]
            CSI_NODE["K8s CSI Node Plugin (RWX DaemonSet)"]
            PNFS_CLIENT["Linux Kernel NFS Client (nfs.ko)"]
        end

        PYTORCH --> NATIVE_SDK
        K8S_POD --> CSI_NODE
        CSI_NODE --> FUSE_DRIVER
        LEGACY_APP --> FUSE_DRIVER
        LEGACY_APP --> PNFS_CLIENT
    end

    subgraph NetworkFabric["TRANSPORT FABRIC"]
        RDMA_FABRIC["RDMA Fabric (RoCEv2 / InfiniBand - Lossless PFC/ECN)"]
        TCP_FABRIC["Zero-Copy Async TCP (io_uring Fallback)"]
    end

    subgraph ControlPlane["CONTROL PLANE (METADATA CLUSTER)"]
        MDS_LEADER["MDS Leader (In-Memory Inode & ART Dentry)"]
        MDS_FOLLOWER_1["MDS Follower 1"]
        MDS_FOLLOWER_2["MDS Follower 2"]
        MDS_LEADER <==>|"Raft Consensus / NVMe WAL"| MDS_FOLLOWER_1
        MDS_LEADER <==>|"Raft Consensus / NVMe WAL"| MDS_FOLLOWER_2
        PNFS_GW["Micro-pNFS Gateway Daemon"]
        PNFS_GW <--> MDS_LEADER
    end

    subgraph DataPlane["DATA PLANE (STORAGE NODES CLUSTER)"]
        DS_1["Storage Node 1\n(NVMe + io_uring SQPOLL)"]
        DS_2["Storage Node 2\n(NVMe + io_uring SQPOLL)"]
        DS_3["Storage Node 3\n(NVMe + io_uring SQPOLL)"]
        DS_4["Storage Node 4\n(NVMe + io_uring SQPOLL)"]
        DS_1 <==>|"ParallelRaft (Out-of-Order Replication / EC 4+2)"| DS_2
        DS_3 <==>|"ParallelRaft (Out-of-Order Replication / EC 4+2)"| DS_4
    end

    %% Control Flows (RPC)
    ClientDrivers -.->|"1. Metadata RPC (Lookup, LayoutGet, Lease)"| ControlPlane

    %% Data Flows (Direct Parallel RDMA)
    NATIVE_SDK ===>|"2. Direct Parallel RDMA Read/Write"| NetworkFabric
    FUSE_DRIVER ===>|"2. Direct Parallel RDMA / TCP I/O"| NetworkFabric
    PNFS_CLIENT ===>|"2. pNFS Direct Storage Read/Write"| NetworkFabric
    NetworkFabric ===> DS_1 & DS_2 & DS_3 & DS_4
```

---

## 3. Subsystem Architecture

### 3.1 Client Tier (Multi-Protocol Access Layer)
* **Native Rust Client SDK:** High-performance user-space library managing Layout Caching, Connection Pooling, and Scatter-Gather Lists, exposing both C-ABI and Python (`PyO3`) bindings.
* **PyTorch Integration:** Transfers batches directly into Pinned Host Memory (`cudaHostAlloc`) or NVIDIA GPUDirect Storage (`cuFile`), bypassing Linux VFS and Page Cache entirely.
* **POSIX FUSE Client (`fuse-uring`):** Full POSIX compliance powered by Linux 6.x+ `fuse-uring` shared ring buffers, cutting context-switch overhead by up to 80%.
* **Micro-pNFS Gateway:** Pure Control Plane gateway implementing RFC 8435 (Flex Files Layout), instructing standard Linux kernel NFS clients (`nfs.ko`) to perform direct parallel I/O against Storage Nodes. **Zero user data passes through the gateway**.
* **Kubernetes CSI Driver:** Compliant with CSI Spec v1.8+, supporting dynamic volume provisioning, online expansion, CoW volume snapshots, and multi-node **`ReadWriteMany (RWX)`** mounts.

### 3.2 Control Plane (Metadata Service — MDS)
* **In-Memory Namespace:** Both Dentries and Inode Tables reside entirely in RAM:
  * **Dentry Index:** **Adaptive Radix Tree (ART)** combined with sharded concurrent hash tables for lock-free lookups.
  * **Inode Table:** Fixed 256-byte Inode records indexed by 64-bit Inode IDs.
* **Durability & Consensus:** Every state mutation (`create`, `mkdir`, `unlink`, `rename`) is synchronously written to an NVMe Write-Ahead Log (WAL) via `io_uring` (`O_DSYNC`) across a 3-node Raft cluster.
* **Small-File Inlining Engine:** Files $\le 4096\text{ bytes}$ are embedded directly in the Inode record and returned immediately on `LOOKUP` / `GETATTR`.
* **Layout & Lease Management:** Issues chunk layout maps paired with cryptographically signed Capability Tokens.

### 3.3 Data Plane (Storage Nodes)
* **Thread-per-Core (Share-Nothing):** Each physical CPU core is pinned to a dedicated worker thread, eliminating global lock contention.
* **Direct I/O via `io_uring SQPOLL`:**
  * Enables `IORING_SETUP_SQPOLL` so the Linux kernel polls submission queues asynchronously (Zero-Syscall).
  * Uses `IORING_REGISTER_BUFFERS` (Fixed Buffers) backed by Linux HugePages.
* **Two-Tier Chunk & Block Allocation:**
  * The MDS allocates coarse **64MB** chunks.
  * Storage Nodes independently allocate 4KB/64KB blocks locally via lock-free bitmaps.
* **ParallelRaft Replication:** Allows non-overlapping LBA ranges to be replicated and committed out-of-order in parallel.
* **Data Protection:** Supports SIMD-accelerated (AVX2 / AVX-512) Reed-Solomon Erasure Coding ($4+2$, $8+2$, or $8+4$).

### 3.4 Transport Fabric
* **RDMA Transport:**
  * Mode: Reliable Connection (RC) Queue Pairs over RoCEv2 or InfiniBand.
  * Operations: **One-Sided RDMA Read / RDMA Write** with zero remote CPU involvement.
  * Memory Registration: Pre-registered HugePage buffer pools ($8\text{GB} - 32\text{GB}$) eliminate runtime `ibv_reg_mr` overhead.
* **Async TCP Fallback:**
  * Zero-copy send/receive via `io_uring` (`IORING_OP_SEND_ZC`).
  * Socket tuning: `TCP_NODELAY`, `SO_BUSY_POLL`.

---

## 4. End-to-End Sequence Workflows

### 4.1 Read Path

```mermaid
sequenceDiagram
    autonumber
    participant App as AI Application / DataLoader
    participant Client as ruststorfs Client
    participant MDS as Metadata Server (MDS)
    participant DS1 as Storage Node 1
    participant DS2 as Storage Node 2

    Note over App,MDS: Phase 1: Metadata Query & Layout Negotiation
    App->>Client: read_file("/datasets/sample.jpg")
    Client->>MDS: RPC LOOKUP_AND_LAYOUTGET(path)

    alt File Size <= 4096 bytes (Small-File Inlining)
        MDS-->>Client: Return Inode + [INLINE DATA PAYLOAD (4KB)]
        Client-->>App: Return Data Immediately (1 Network RTT, Zero DS I/O)
    else File Size > 4096 bytes (Parallel pNFS / RDMA Transfer)
        MDS-->>Client: Return Layout: [DS1: Chunk_0 (0-32MB), DS2: Chunk_1 (32-64MB)] + CapToken
        Note over Client,DS2: Phase 2: Direct Parallel RDMA Reads
        par Parallel Read from DS1
            Client->>DS1: RDMA RPC READ(Chunk_0, offset=0, Client_MR[rkey, va])
            Note over DS1: io_uring Direct Read into Registered Fixed Buffer
            DS1->>Client: RDMA WRITE Payload Directly into Client Memory
            DS1-->>Client: Completion Ack
        and Parallel Read from DS2
            Client->>DS2: RDMA RPC READ(Chunk_1, offset=0, Client_MR[rkey, va])
            Note over DS2: io_uring Direct Read into Registered Fixed Buffer
            DS2->>Client: RDMA WRITE Payload Directly into Client Memory
            DS2-->>Client: Completion Ack
        end
        Client-->>App: Load into Tensor Buffer (Zero Copy)
    end
```

### 4.2 Parallel Checkpoint Write Path

```mermaid
sequenceDiagram
    autonumber
    participant App as AI Training (LLM Checkpoint)
    participant Client as ruststorfs Client
    participant MDS as Metadata Server (MDS)
    participant DS1 as Storage Node 1 (Primary)
    participant DS2 as Storage Node 2 (Parity / Replica)

    App->>Client: write_stream(buffer, size=128MB)
    Client->>MDS: RPC ALLOCATE_LAYOUT(size=128MB)
    MDS-->>Client: Allocate Chunks: [Chunk_101 on DS1, DS2] + Epoch_Token

    par Parallel Streaming Write over RDMA
        Client->>DS1: RDMA WRITE(Chunk_101, offset=0, len=64MB)
        Note over DS1: ParallelRaft Log Append & io_uring Direct Write
        DS1->>DS2: ParallelRaft Out-of-Order Replicate
        DS2-->>DS1: Quorum Ack
        DS1-->>Client: Write Ack (64MB committed)
    end

    Client->>MDS: RPC COMMIT_LAYOUT(file_id, size=128MB, mtime)
    MDS-->>Client: Commit Confirmed (RPO=0)
    Client-->>App: Write Complete
```

---

## 5. High Availability & Fault Tolerance

| Failure Scenario | Detection Mechanism | Recovery & Mitigation | RPO / RTO SLA |
| :--- | :--- | :--- | :--- |
| **MDS Leader Failure** | Raft Heartbeat Timeout ($1000 - 1500\text{ms}$) | Followers elect a new Leader and replay NVMe WAL; clients seamlessly reconnect via Lease Caching. | **RPO = 0**<br>**RTO $< 3\text{ seconds}$** |
| **Storage Node Failure** | Connection Timeout / RDMA Disconnect | Clients automatically reroute I/O to healthy replicas or reconstruct missing blocks via Reed-Solomon Parity. | **RPO = 0**<br>**RTO $< 1\text{ second}$** |
| **Silent Data Corruption (Bit-Rot)** | XXH3-64 Block Checksum mismatch on read | Detected by Background Scrubber or read path; automatically healed from parity/replica shards. | **Self-Healing**<br>Zero data loss |
| **Network Partition (Split-Brain)** | Loss of Quorum ($< \lceil (N+1)/2 \rceil$) | Minority partition transitions to read-only or halts writes; majority partition continues serving traffic. | **Zero Split-Brain** |

---

## 6. Security & Access Control

* **Authentication & Encryption:** Supports mTLS for TCP Control Plane traffic and GUID / Pre-Shared Key validation for RDMA fabrics.
* **POSIX Permissions:** Enforces UID/GID/Mode bits and POSIX ACLs.
* **Signed Capability Tokens (Leases):** Layouts include time-bounded HMAC-SHA256 signed capability tokens. Storage Nodes validate tokens locally before permitting RDMA writes without round-tripping to the MDS.
* **Multi-Tenancy Isolation:** Hard capacity/inode quotas and strict namespace isolation enforced across Tenant $\to$ Volume $\to$ Subvolume hierarchies for Kubernetes CSI and OpenStack Manila.
