# 04. Client Interfaces, POSIX & Kubernetes CSI

`ruststorfs` provides flexible multi-protocol access layers, supporting everything from legacy POSIX/NFS applications to high-throughput distributed AI training clusters on Kubernetes.

---

## 1. Native Client SDK (Maximum Performance for AI/ML)

To achieve bare-metal throughput without OS VFS or page-cache overhead:

### A. Native Rust Client SDK
* Written in 100% Rust with an asynchronous (`async/await`) API communicating directly with the MDS and Storage Nodes over RDMA or zero-copy TCP.
* Implements local Layout & Metadata caching with MDS-driven lease invalidation on writes.

### B. C-ABI & Python Bindings (`PyO3`)
* **Python Extension Module:** Exposes a native `ruststorfs` module directly to Python AI frameworks.
* **PyTorch `Dataset` & `DataLoader` Integration:**
  * Streams training batches directly from `ruststorfs` Storage Nodes into Pinned Host RAM or GPU VRAM, bypassing `os.open()` and the Linux VFS layer.
  * Executes concurrent I/O across true Rust worker thread pools with the Python Global Interpreter Lock (GIL) released.

---

## 2. POSIX Client via FUSE (`fuse-uring`)

For standard Linux applications requiring a local POSIX directory interface:
* **Full POSIX Compliance:** Supports standard file system operations (`open`, `read`, `write`, `seek`, `truncate`, `stat`, `readdir`, `rename`, `unlink`, etc.).
* **Powered by `fuse-uring` (Linux Kernel 6.x+):**
  * Replaces legacy sequential `/dev/fuse` communication with `io_uring`-backed shared ring buffers.
  * Cuts kernel/user-space context-switch overhead by up to 80%.

---

## 3. Rust Micro-pNFS Gateway (Zero Data Proxy)

For enterprise servers or environments where installing FUSE or a custom native client is impractical:
* `ruststorfs` provides a lightweight **Micro-pNFS Gateway** daemon written in 100% Rust.
* **"Zero Data Proxy" Design:** Unlike traditional NFS-Ganesha deployments (which proxy all data through a single node and sacrifice ~50% throughput), the `ruststorfs` pNFS Gateway operates **strictly in the Control Plane**.
* It processes NFSv4.2 metadata RPCs and issues `LAYOUTGET` (RFC 8435 Flex Files Layout) responses. Standard Linux kernel NFS clients (`nfs.ko`) then open parallel RDMA/TCP connections directly to `ruststorfs` Storage Nodes.
* Standard Linux mount syntax:
  ```bash
  mount -t nfs -o minorversion=1,proto=rdma <ip>:/export /mnt/data
  ```

---

## 4. Kubernetes CSI Driver (Container Storage Interface)

Native cloud-native storage orchestration for GPU clusters on Kubernetes (Native K8s, OpenShift, Rancher).

```mermaid
flowchart LR
    subgraph K8sControlPlane["K8s Control Plane"]
        PVC["PersistentVolumeClaim\n(RWX Mode)"]
        PV["PersistentVolume"]
    end

    subgraph CSIDriver["ruststorfs CSI Driver"]
        CTRL["CSI Controller Plugin\n(gRPC Server)"]
        NODE["CSI Node Plugin\n(DaemonSet per Node)"]
    end

    subgraph K8sWorker["K8s GPU Worker Node"]
        POD1["AI Training Pod 1"]
        POD2["AI Training Pod 2"]
        MOUNT["/var/lib/kubelet/pods/...\n(ruststorfs Mount Point)"]
    end

    PVC --> CTRL
    CTRL -->|"Create Subvolume / Quota"| MDS["ruststorfs MDS"]
    CTRL --> PV
    PV --> NODE
    NODE -->|"Mount FUSE / Native"| MOUNT
    MOUNT --> POD1 & POD2
```

### Key CSI Driver Capabilities
1. **`ReadWriteMany (RWX)` Shared Volumes:** Hundreds of distributed training pods (PyTorch Elastic, Kubeflow, Ray) simultaneously read shared datasets and write parallel checkpoints.
2. **Dynamic Volume Provisioning:** Automatically provisions isolated subvolumes and enforces capacity/inode quotas upon `PersistentVolumeClaim` creation.
3. **Instant Volume Snapshots & Cloning:** Uses `ruststorfs` Copy-on-Write (CoW) subvolume snapshots to capture training dataset states in milliseconds.
4. **Topology Awareness:** Guides the Kubernetes scheduler to co-locate GPU pods within the same RDMA fabric topology as the nearest Storage Nodes.
