# 09. OpenStack Manila Integration & Zero-Trust Direct Connect

This document defines the architectural design, Manila Share Driver interface, multi-tenancy model, and **Zero-Trust Direct Connect** isolation architecture for integrating **`ruststorfs`** into **OpenStack** private clouds—specifically **OpenStack Manila (Shared File Systems Service)**.

---

## 1. Security & Performance Challenges in Multi-Tenant Private Clouds

### 1.1 Line-Rate Requirements for AI / GPU Private Clouds
Modern OpenStack clusters powering LLM training, HPC, and scientific computing require:
* Thousands of Nova GPU instances demanding **100Gbps – 400Gbps** aggregate throughput and microsecond-level latency.
* **NVIDIA GPUDirect Storage (GDS)** readiness: streaming data directly from NVMe Storage Nodes over SR-IOV RDMA (RoCEv2 / InfiniBand) into guest GPU VRAM, bypassing host hypervisor CPUs and system RAM.

### 1.2 Why Hypervisor-Mediated Proxies (Such as `virtiofs`) Bottleneck Scale
While `virtiofs` (`virtiofsd` over `vhost-user-fs`) offers strong hypervisor-level isolation, deploying it in high-throughput distributed storage clusters exposes three severe bottlenecks:
1. **Compute Host CPU Bottleneck:** Every guest I/O traverses `virtiofsd` threads on the physical compute host. At hundreds of thousands of random IOPS, host CPU cores saturate quickly.
2. **Double Context-Switch Overhead:** Payloads traverse multiple layers (`Guest Kernel` $\to$ `QEMU Virtqueue` $\to$ `virtiofsd User-Space` $\to$ `Host Kernel FUSE` $\to$ `Host NIC Driver`).
3. **Breaks RDMA & GDS:** Because I/O terminates in the host hypervisor, guest VMs cannot leverage hardware zero-copy RDMA directly from Storage Nodes into GPU VRAM.

### 1.3 Critical Multi-Tenant Isolation Risks of Direct Connect
Allowing untrusted Guest VMs to connect directly to the storage fabric requires eliminating four attack vectors:
1. **Path Probing / Directory Traversal:** A `root` user inside a VM attempting to guess or enumerate another tenant's share path (e.g., `/shares/<victim_tenant_uuid>/<share_id>`).
2. **Accidental Cross-Tenant Mounts:** Automation or configuration bugs attaching Tenant A's share to Tenant B's VM.
3. **Data-Plane Chunk Snooping:** A compromised VM attempting raw reads against another tenant's 64MB chunks on Storage Nodes.
4. **IP Spoofing & Token Theft:** Copying an authorized mount credential to an unauthorized VM elsewhere in the cloud.

---

## 2. Zero-Trust Direct Connect Architecture

To achieve **100% hardware line-rate throughput (hypervisor bypass)** alongside **strict multi-tenant isolation**, `ruststorfs` enforces **Three Protocol-Level Security Pillars**:

```text
                           ZERO-TRUST DIRECT CONNECT ARCHITECTURE
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│ PILLAR 1: OPAQUE SHARE TICKET & VIRTUAL INODE JAILING (Stops Path Probing & Traversal)      │
│  • Eliminates string mount paths completely — replaced by signed Opaque Mount Tickets.      │
│  • MDS hard-jails each session to its Subvolume Root Inode; '..' traversal never escapes.   │
├─────────────────────────────────────────────────────────────────────────────────────────────┤
│ PILLAR 2: RDMA HARDWARE PROTECTION DOMAIN & rkey ISOLATION (Protects NVMe Chunks)           │
│  • Storage Nodes issue scoped RDMA rkeys and Protection Domains (PDs) per authorized chunk. │
│  • NIC ASIC hardware drops unauthorized LBA/chunk reads at line rate with zero CPU cost.    │
├─────────────────────────────────────────────────────────────────────────────────────────────┤
│ PILLAR 3: IP-ANCHORED HMAC SIGNATURE (Stops IP Spoofing & Token Theft)                      │
│  • Signed mount tickets are cryptographically bound to the VM IP enforced by Neutron.       │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

```mermaid
flowchart TD
    subgraph OpenStackControlPlane["OpenStack Control Plane"]
        Manila["OpenStack Manila Service\n(RuststorFSDriver)"]
        Neutron["Neutron (Port Security & Anti-Spoofing)"]
        Nova["Nova Compute Service"]
    end

    subgraph RuststorFS_MDS["RuststorFS Control Plane (MDS Cluster)"]
        MDS_Core["MDS Engine\n• HMAC-SHA256 Ticket Signer\n• Virtual Inode Jail Engine\n• Subvolume & Quota Manager"]
    end

    subgraph NovaVM["Nova Guest VM (Untrusted Workload / GPU Instance)"]
        VM_Client["ruststorfs Client (fuse-uring / Native SDK)\n• Direct SR-IOV RoCEv2 / IB vNIC\n• Line-Rate Direct Connect (Zero Host Proxy)"]
    end

    subgraph StorageDataNodes["RuststorFS Data Nodes (NVMe Pool)"]
        DN1["Storage Node 1\n• HW RDMA rkey/PD Validation\n• io_uring SQPOLL Direct I/O"]
        DN2["Storage Node 2\n• HW RDMA rkey/PD Validation\n• io_uring SQPOLL Direct I/O"]
    end

    Manila -->|"1. Request Access (tenant_id, share_id, vm_ip)"| MDS_Core
    MDS_Core -.->|"2. Issue Opaque Cryptographic Ticket"| Manila
    Manila --> Nova
    Nova -->|"3. Inject Ticket via Metadata / ConfigDrive"| VM_Client

    VM_Client -->|"4. RPC Connect(Ticket) — NO STRING PATH"| MDS_Core
    MDS_Core -.->|"5. Session Established (Jailed at Subvolume Root)"| VM_Client

    VM_Client <==>|"6. Direct Zero-Copy Read/Write (Line-Rate)"| DN1
    VM_Client <==>|"Direct Zero-Copy Read/Write"| DN2
```

---

## 3. Deep Dive Into the Three Isolation Pillars

### 3.1 Pillar 1: Opaque Share Ticket & Virtual Inode Jailing

#### Eliminating String Mount Paths
* **Traditional Approach (Vulnerable):** Clients mount via plaintext paths like `mount mds_ip:/shares/tenant-A/share-01`, exposing predictable paths to brute-force probing.
* **`ruststorfs` Approach:**
  * Physical subvolume hierarchies exist strictly inside the MDS metadata engine; guest VMs never see or supply directory strings to mount.
  * OpenStack Manila issues a compact, cryptographically signed **Opaque Mount Ticket**:
    ```bash
    # Mount inside Guest VM — contains zero filesystem path strings:
    ruststorfs-mount --ticket="<opaque_signed_ticket>" /mnt/data
    ```

#### Protocol-Level Virtual Inode Jailing
* When a guest client presents its ticket to the MDS, the session is permanently pinned (**jailed**) to the subvolume's `root_inode_id` at the wire-protocol level:
  1. No client RPC accepts absolute paths starting with `/`; all directory operations reference `(parent_inode_id, child_name)`.
  2. Calling `Lookup(root_inode, "..")` always resolves back to `root_inode` (mirroring Linux root `/` semantics).
  3. Any crafted RPC referencing an `inode_id` outside the subvolume subtree is rejected in $O(1)$ time with an **Access Denied** error.

### 3.2 Pillar 2: Hardware RDMA Protection Domain & `rkey` Isolation
* When a VM requests data layout via `LAYOUTGET`, the MDS returns a short-lived, HMAC-SHA256 signed **Chunk Access Descriptor** specifying the target chunk, Storage Node endpoint, scoped RDMA Remote Key (`rkey`), permission mask (`READ`/`WRITE`), and authorization epoch.
* Storage Nodes register Fixed Buffers into isolated **Protection Domains (PDs)** on Mellanox ConnectX / RoCEv2 NICs. If a compromised VM attempts an RDMA Read/Write against another tenant's `chunk_id` or DMA address, the **NIC ASIC drops the packet at hardware line rate (Remote Protection Error)** without consuming Storage Node CPU cycles.

### 3.3 Pillar 3: IP-Anchored HMAC Signatures
* **Neutron Anti-Spoofing Integration:** With OpenStack Neutron `port_security_enabled = True`, Open vSwitch / SmartNIC enforces hardware MAC/IP binding (e.g., `198.51.100.50`), preventing guest IP spoofing.
* **IP-Bound Cryptographic Verification:** Every issued ticket is signed over the client's authorized IP:
  $$\text{Signature} = \text{HMAC-SHA256}(\text{ShareID} \parallel \text{RootInode} \parallel \text{ClientIP} \parallel \text{Epoch}, \text{ClusterSecret})$$
* On connection, the MDS and Storage Nodes extract the verified peer IP directly from the transport layer and validate signatures in constant time. Any mismatch ($\text{packet.source\_ip} \neq \text{token.client\_ip}$) terminates the session immediately—rendering stolen tickets useless on any other VM.

---

## 4. OpenStack Manila Driver Architecture (`RuststorFSDriver`)

### 4.1 Provisioning & Access Control Flow
`ruststorfs` ships a native Python Share Driver (`manila.share.drivers.ruststorfs.driver.RuststorFSDriver`) that maps OpenStack Keystone Projects automatically onto `ruststorfs`'s 3-tier **Tenant $\to$ Volume $\to$ Subvolume** hierarchy:

```mermaid
sequenceDiagram
    autonumber
    participant Tenant as OpenStack User / Horizon
    participant Manila as OpenStack Manila
    participant MDS as RuststorFS MDS
    participant Nova as Nova Compute / VM

    Tenant->>Manila: 1. Create Share (100GB, RWX)
    Manila->>MDS: 2. Ensure Tenant & Volume, create Subvolume (quota=100GB)
    MDS-->>MDS: Allocate Root Inode & Enforce Hard Quota in RAM
    MDS-->>Manila: 3. Return Subvolume ID & Confirmation

    Tenant->>Manila: 4. Allow Access for VM (IP: 198.51.100.50)
    Manila->>MDS: 5. Issue Signed Ticket (share_id, ip=198.51.100.50, mode=RW)
    MDS-->>MDS: Compute HMAC-SHA256 Opaque Ticket
    MDS-->>Manila: 6. Return Opaque Ticket
    Manila->>Nova: 7. Inject Ticket via ConfigDrive / Metadata Service

    Note over Nova,MDS: 8. Direct Mount Bypassing Compute Host Proxy
    Nova->>MDS: Connect with Opaque Ticket
    MDS-->>Nova: Jailed Session Established
```

### 4.2 Manila Share Driver Capabilities Matrix

| Manila Operation | Driver Method | Action on `ruststorfs` Cluster |
| :--- | :--- | :--- |
| **Create Share** | `create_share` | Auto-provisions Keystone `Tenant` and `Volume` if absent; creates isolated `Subvolume` with hard capacity and inode quotas. |
| **Delete Share** | `delete_share` | Marks Subvolume deleted and asynchronously reclaims all 64MB chunks across Storage Nodes. |
| **Extend Share** | `extend_share` | Updates hard byte quota live in MDS RAM ($< 1\text{ms}$, zero downtime). |
| **Shrink Share** | `shrink_share` | Validates live used bytes; updates quota safely or raises `ShareShrinkingPossibleDataLoss` if unsafe. |
| **Create Snapshot** | `create_snapshot` / `create_snapshot_cow` | Triggers instant zero-copy CoW subvolume snapshot on the Inode tree. |
| **Clone from Snapshot** | `create_share_from_snapshot` | Creates an instant writable CoW clone subvolume from an existing snapshot. |
| **Delete Snapshot** | `delete_snapshot` | Releases unshared CoW extents back to the storage pool. |
| **Allow Access** | `allow_access` / `update_access` | Issues an IP-anchored, HMAC-SHA256 signed Opaque Mount Ticket (`rw` or `ro`). |
| **Deny Access** | `deny_access` | Increments subvolume `epoch_id`, revoking previous tickets cluster-wide in $< 1\text{ms}$. |
| **Telemetry & Health** | `get_share_stats` / `ensure_share` | Reports live pool capacity, provisioning metrics, and share availability to `manila-scheduler`. |

---

## 5. Performance & Security Comparison Matrix

Comparison of **`ruststorfs` Zero-Trust Direct Connect** against common OpenStack shared file system deployment patterns:

### 5.1 Performance & Scalability Matrix

| Criterion | `virtiofs` (Host Proxy) | NFSv4.1 / NFS-Ganesha | CephFS Native Driver | `ruststorfs` Zero-Trust Direct Connect |
| :--- | :--- | :--- | :--- | :--- |
| **Data Path** | Proxied via Host CPU (`virtiofsd`) | Proxied via Single Gateway | Direct VM $\to$ OSDs | **Direct VM $\to$ NVMe Data Nodes (Host Bypass)** |
| **Max Throughput / VM** | $15 - 25\text{ Gbps}$ (host thread bound) | $10 - 20\text{ Gbps}$ (gateway bottleneck) | $40 - 60\text{ Gbps}$ (VM FUSE/Kernel CPU bound) | **Hardware Line Rate ($100 - 400\text{ Gbps}$)** |
| **4KB Random Read (p50)** | $35 - 60\mu s$ (multi-layer context switches) | $200 - 500\mu s$ (TCP proxy overhead) | $120 - 250\mu s$ (CRUSH + TCP Messenger) | **Microsecond Direct I/O (RDMA / `io_uring`)** |
| **GPUDirect Storage (GDS)** | Not supported (host RAM bounce) | Not supported | Not supported | **Supported (Direct NVMe $\to$ GPU VRAM)** |
| **Compute Host CPU Cost** | Very High (1–2 cores per VM share) | High on Gateway nodes | Low on host | **0% Host CPU (Full Hypervisor Bypass)** |
| **High-Density Scaling (100 VMs/Host)** | Severe host CPU contention | Gateway bandwidth saturation | High per-VM RAM/CPU cost | **Fully independent, linear isolation** |

### 5.2 Multi-Tenant Security Matrix

| Security Dimension | `virtiofs` | NFSv4.1 / NFS-Ganesha | CephFS Native Driver | `ruststorfs` Zero-Trust Direct Connect |
| :--- | :--- | :--- | :--- | :--- |
| **Path Probing / Traversal Defense** | Strong (host chroot) | Weak (guessable `/shares/...` exports) | Moderate (string path mounts) | **Absolute (Zero mount paths; Opaque Ticket + Jailed Inode)** |
| **Mis-Mount Prevention** | Strong (VM XML bound) | Weak (IP/export misconfiguration risk) | Moderate (keyring management) | **Absolute (HMAC ticket bound to Neutron VM IP)** |
| **Data-Plane Chunk Isolation** | Host-mediated | Gateway-mediated | Ceph OSD capabilities | **Hardware RDMA Protection Domain & scoped `rkey`** |
| **IP Spoofing Defense** | N/A (shared memory) | Vulnerable on shared subnet | Vulnerable if secret leaks | **Enforced (`packet.source_ip == token.client_ip` + Neutron)** |
| **Access Revocation Speed** | Restart/kill `virtiofsd` | Slow (NFS lease expiry) | Slow (cap revocation) | **Instantaneous ($< 1\text{ms}$ via MDS Epoch increment)** |

---

## 6. Unified OpenStack Storage Backbone

Beyond Manila, `ruststorfs` serves as a high-throughput unified file backbone across the entire OpenStack control plane:

```mermaid
flowchart LR
    RSTF["ruststorfs\nDistributed File System"]

    Glance["Glance\n(Image Service)"]
    Cinder["Cinder\n(Backup Service)"]
    Nova["Nova\n(Ephemeral & Live Migration)"]
    Manila["Manila\n(Shared File Systems)"]

    Glance -->|"Shared Image Store / Parallel Boot"| RSTF
    Cinder -->|"High-Throughput Backup Target"| RSTF
    Nova -->|"Shared Instances & Instant Migration"| RSTF
    Manila -->|"Multi-Tenant RWX Shared File Systems"| RSTF
```

* **Glance Image Store:** Parallel 64MB NVMe chunk reads eliminate VM boot storms when launching hundreds of compute instances concurrently.
* **Nova Shared Ephemeral Storage:** Enables instant live migration across compute hosts without copying disk images over the network.
* **Cinder Backup Target:** High-throughput backup target backed by `io_uring` Direct I/O and inline LZ4/Zstd compression.
