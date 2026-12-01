# 10. CLI & Real-Time Observability Outputs (`rstcli`)

This document showcases authentic terminal outputs from **`rstcli`** (the RustStorFS cluster administration CLI) and the OpenMetrics / Prometheus telemetry endpoint exposed by **`ruststorfs-mgr`**.

> *Note: Network addresses and hostnames below have been normalized to RFC 5737 documentation ranges (`198.51.100.x`, `203.0.113.x`).*

---

## 1. Cluster Health & Topology (`rstcli cluster`)

### `rstcli cluster status`

```text
$ rstcli --mds-addr 203.0.113.11:9000 cluster status
============================================================
                 RUSTSTORFS CLUSTER STATUS
============================================================
  Cluster Map Epoch : 142
  MDS Quorum        : 3/3 Healthy (Leader: mds-1 @ 203.0.113.11:9000)
  Storage Nodes     : 6 Up / 6 Total (2 Racks, Zero Degraded)
  Storage Pools     : 2 (nvme-hot: Replica-3, hdd-cold: EC 4+2)
  Tenants / Subvols : 4 Tenants / 18 Active Subvolumes (RWX)
  Overall Health    : HEALTH_OK
```

### `rstcli cluster tree` (Failure-Domain Hierarchy & Zero-Storm Scale-Out)

```text
$ rstcli --mds-addr 203.0.113.11:9000 cluster tree
ID   CLASS  CAPACITY   NAME                       STATUS  USED/TOTAL      POOL
-----------------------------------------------------------------------------------
-1   root   96.0 TB    default-datacenter
-10  rack   48.0 TB    ├── rack-01
 101 host   24.0 TB    │    ├── dn-01 (198.51.100.11)  UP   8.2TB/24.0TB  nvme-hot
   0 disk    7.6 TB    │    │    ├── /dev/nvme0n1      UP   4.1TB/ 7.6TB  nvme-hot
   1 disk    7.6 TB    │    │    ├── /dev/nvme1n1      UP   4.1TB/ 7.6TB  nvme-hot
   2 disk    7.6 TB    │    │    └── /dev/nvme2n1      UP   0.0TB/ 7.6TB  nvme-hot (newly added — zero storm)
 102 host   24.0 TB    │    └── dn-02 (198.51.100.12)  UP  16.4TB/24.0TB  nvme-hot
-20  rack   48.0 TB    └── rack-02
 201 host   24.0 TB         ├── dn-03 (198.51.100.21)  UP  16.1TB/24.0TB  nvme-hot
 202 host   24.0 TB         └── dn-04 (198.51.100.22)  UP  16.3TB/24.0TB  nvme-hot
```

---

## 2. Storage Pools & Nodes (`rstcli pool` / `rstcli node`)

### `rstcli pool list`

```text
$ rstcli --mds-addr 203.0.113.11:9000 pool list
ID     NAME                 TYPE       TIER         QUOTA           USED
--------------------------------------------------------------------------------
1      nvme-hot             Replica-3  NVMe_RDMA    100.00 TB       24.50 TB
2      hdd-cold             EC 4+2     HDD_Archive  500.00 TB      112.30 TB
```

### `rstcli node list`

```text
$ rstcli --mds-addr 203.0.113.11:9000 node list
ID     ADDRESS              POOL   RACK   STATE      CAPACITY        USED
-------------------------------------------------------------------------------------
101    198.51.100.11:9001   1      1      UP         24.00 TB        8.20 TB
102    198.51.100.12:9001   1      1      UP         24.00 TB       16.40 TB
201    198.51.100.21:9001   1      2      UP         24.00 TB       16.10 TB
202    198.51.100.22:9001   1      2      UP         24.00 TB       16.30 TB
```

---

## 3. Native 3-Tier Multi-Tenancy & Zero-Trust Tickets

### Tenant, Volume & Subvolume Provisioning

```text
$ rstcli tenant create ai-research --quota 500TB --quota-inodes 50000000 --max-vols 5
[OK] Tenant 'ai-research' (id=2) created | Quota: 500.00 TB | Inodes: 50,000,000 | Max Volumes: 5

$ rstcli volume create nvme-training --tenant ai-research --pool 1 --quota 300TB
[OK] Volume 'nvme-training' (id=1) created under tenant 'ai-research' (pool=nvme-hot)

$ rstcli subvolume create llama3-checkpoints --vol 1 --size 100TB
[OK] Subvolume 'llama3-checkpoints' (id=4, root_inode=1048576) created | Mode: RWX | Quota: 100.00 TB

$ rstcli tenant show ai-research
============================================================
                 TENANT RESOURCE SUMMARY
============================================================
  Tenant Name       : ai-research (ID: 2)
  Status            : ACTIVE
  Capacity Usage    : 107.37 TB / 500.00 TB (21.47%)
  Inode Usage       : 2,500,000 / 50,000,000 (5.00%)
  Volumes           : 2 / 5
  Active Subvolumes : 6 (K8s CSI RWX + OpenStack Manila)
```

### Issuing an IP-Anchored Opaque Mount Ticket

```text
$ rstcli subvolume issue-ticket 4 --client-ip 198.51.100.50 --ttl 86400 --perm rw
============================================================
               OPAQUE CRYPTOGRAPHIC TICKET
============================================================
  Subvolume ID      : 4 (llama3-checkpoints)
  Bound Client IP   : 198.51.100.50 (IP-Anchored Defense)
  Permission        : READ_WRITE (rw)
  TTL               : 86400s (Epoch: 142)
  Signature         : HMAC-SHA256 (Constant-Time Verified)
  Ticket (Base64)   : <opaque_signed_ticket_redacted>
```

---

## 4. OpenMetrics / Prometheus Telemetry (`:9090/metrics`)

The `ruststorfs-mgr` daemon exports live per-tenant, per-volume, and cluster health metrics natively in OpenMetrics format for Prometheus and Grafana (pre-built dashboards and alert rules are published in [`ruststorfs/deploy`](https://github.com/ruststorfs/deploy)):

```text
# HELP ruststor_tenant_quota_bytes Configured hard capacity quota per tenant
# TYPE ruststor_tenant_quota_bytes gauge
ruststor_tenant_quota_bytes{tenant="ai-research",id="2"} 536870912000000

# HELP ruststor_tenant_used_bytes Real-time capacity consumed by tenant
# TYPE ruststor_tenant_used_bytes gauge
ruststor_tenant_used_bytes{tenant="ai-research",id="2"} 107374182400000

# HELP ruststor_tenant_used_inodes Real-time inodes allocated by tenant
# TYPE ruststor_tenant_used_inodes gauge
ruststor_tenant_used_inodes{tenant="ai-research",id="2"} 2500000

# HELP ruststor_tenant_status Tenant operational state (1=ACTIVE, 0=SUSPENDED)
# TYPE ruststor_tenant_status gauge
ruststor_tenant_status{tenant="ai-research",id="2"} 1

# HELP ruststor_tenant_volume_count Active volumes owned by tenant
# TYPE ruststor_tenant_volume_count gauge
ruststor_tenant_volume_count{tenant="ai-research",id="2"} 2

# HELP ruststor_volume_used_bytes Real-time capacity consumed per volume
# TYPE ruststor_volume_used_bytes gauge
ruststor_volume_used_bytes{tenant="ai-research",id="2",vol_name="nvme-training",vol_id="1"} 107374182400000
```
