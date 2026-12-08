# Pure Storage FlashArray Storage Plugin for Proxmox VE

**[English](README.md)** | **[繁體中文](README_zh-TW.md)** | **[Documentation Site](https://jasoncheng7115.github.io/jt-pve-storage-purestorage/?lang=en)**

This plugin enables Proxmox VE 9.1+ to use Pure Storage FlashArray for VM and Container disk storage via iSCSI or Fibre Channel protocol.

> **DISCLAIMER**
>
> This project is newly developed and has not been extensively tested in production environments.
>
> - **iSCSI**: Basic functionality tested, but not yet validated at scale
> - **Fibre Channel**: Basic functionality tested with FC fabric connectivity verification and diagnostic logging
>
> **USE AT YOUR OWN RISK.** The author assumes no responsibility for any data loss, system downtime, or other damages that may result from using this plugin. Always test thoroughly in a non-production environment before deploying to production systems. Ensure you have proper backups before use.

## CRITICAL: Multipath Safety Rules

These rules apply to **any** SAN storage on Linux, but missing them with
Pure Storage and a typical PVE multipath configuration has been observed
to put PVE daemons into uninterruptible sleep (D state) — only recoverable
by rebooting the node. Read these before installing the plugin.

1. **NEVER run `multipath -F`** (capital F). It flushes ALL unused
   multipath maps on the host, including any non-Pure storage that happens
   to be idle at that moment. Always use the lowercase
   `multipath -f /dev/mapper/<wwid>` form to flush a specific device.

2. **Use `systemctl restart multipathd`, NOT `systemctl reload`.** Reload
   only re-reads the config file. Restart actually re-applies device-mapper
   state. The plugin uses restart in its own helpers for the same reason.

3. **AVOID dangerous defaults.** The combination
   `no_path_retry queue` + a stale device that the plugin is trying to
   clean up will hang `multipath -f`, `sync`, `blockdev --flushbufs`, and
   any process that opens the device. Recommended Pure-friendly settings:

   ```
   defaults {
       polling_interval        10
       no_path_retry           30
       fast_io_fail_tmo        5
       dev_loss_tmo            60
   }
   devices {
       device {
           vendor               "PURE"
           product              "FlashArray"
           path_selector        "queue-length 0"
           path_grouping_policy group_by_prio
           prio                 alua
           hardware_handler     "1 alua"
           failback             immediate
           no_path_retry        30
       }
   }
   ```

4. **The plugin (v1.1.0+) handles cluster-wide cleanup automatically.**
   Each node maintains a WWID tracking file
   (`/var/lib/pve-storage-purestorage/<storeid>-wwids.json`) and
   `pvesm status` runs an orphan-cleanup pass in a backgrounded grandchild
   so the periodic cleanup never blocks the storage daemon. See
   `docs/TESTING.md` Section 6 for the design rationale.

## Upgrade SOP

> **READ FIRST — `/etc/multipath/conf.d/pure-storage.conf` upgrade behaviour**
>
> Starting in 1.1.1 the plugin writes a version marker
> (`# pure-multipath-config-version: N`) into the `pure-storage.conf` it
> generates, and `_ensure_multipath_config` rewrites that file when the
> marker version changes. **Files WITHOUT the marker are left untouched
> on purpose** — the plugin assumes they were created by an older plugin
> version that the operator subsequently customised, or by a third party.
>
> **What this means for upgrades from 1.0.x → 1.1.2:**
>
> | Your existing file | What 1.1.2 does | Your action |
> |---|---|---|
> | No `pure-storage.conf` exists | Plugin writes the new file with `no_path_retry 30` / `fast_io_fail_tmo 5` | Nothing — done |
> | `pure-storage.conf` exists, has the new marker (1.1.1+) | Plugin auto-upgrades to v2 on next `activate_storage` | Nothing — done |
> | `pure-storage.conf` exists, **NO** marker (1.0.x or hand-edited) | Plugin **leaves the file alone** | **You must manually align it** with the new device block — see below |
>
> **If your file falls into the last row, you MUST manually update it** —
> otherwise the new safety settings (`no_path_retry 30`,
> `fast_io_fail_tmo 5`) will not be in effect, and a stale device on a
> host with `no_path_retry queue` in `defaults` can still hang PVE.
>
> The recommended replacement device block:
>
> ```
> devices {
>     device {
>         vendor               "PURE"
>         product              "FlashArray"
>         path_selector        "queue-length 0"
>         path_grouping_policy group_by_prio
>         prio                 alua
>         hardware_handler     "1 alua"
>         failback             immediate
>         no_path_retry        30
>         fast_io_fail_tmo     5
>         dev_loss_tmo         60
>     }
> }
> ```
>
> After editing, run `systemctl restart multipathd` (NOT `reload`).
>
> **The simplest way to opt back in to plugin management** is:
> `rm /etc/multipath/conf.d/pure-storage.conf`. The next
> `pvesm status pure1` will recreate it with the correct settings and
> the marker, and from then on future upgrades will be automatic.

Follow this procedure when upgrading from any earlier version (1.0.x) to
1.1.0 or later. Do this **one node at a time**.

1. **Backup `/etc/multipath.conf`** AND `/etc/multipath/conf.d/pure-storage.conf`
   on every node.
2. **Stop or migrate** running VMs off the node being upgraded if
   possible (recommended; not strictly required).
3. **Install the new package**:
   ```
   dpkg -i jt-pve-storage-purestorage_1.1.40-1_all.deb
   ```
4. **Read the postinst output carefully**. It will warn about:
   - dangerous multipath.conf settings (Section above)
   - any pre-existing stale Pure devices on the node
   - the difference between `restart` and `reload` for multipathd
5. **If postinst warned about multipath.conf**, edit the file as
   instructed and then `systemctl restart multipathd`.
6. **If postinst warned about stale Pure devices**, follow the manual
   cleanup commands shown in the warning. Do NOT use `multipath -F`.
6a. **Check `pure-storage.conf` upgrade status**:
    ```
    head -3 /etc/multipath/conf.d/pure-storage.conf
    ```
    If the file exists but does NOT contain a line starting with
    `# pure-multipath-config-version:`, see the warning box above —
    you must either manually align the device block with the new
    template OR `rm` the file to let the plugin recreate it.
6b. **Restart the PVE services** so they load the new plugin code — the
    package only reloads them, which on many PVE versions keeps the old code
    in memory:
    ```
    systemctl restart pvedaemon pvestatd pveproxy
    systemctl show -p MainPID pvedaemon pvestatd pveproxy   # PIDs must change
    ```
7. **Verify**:
   ```
   pvesm status pure1                                # < 5s, active
   cat /var/lib/pve-storage-purestorage/*-wwids.json # auto-imported
   multipath -ll | grep -c PURE                      # path count looks right
   ```
8. **Move to the next node** only after the current node passes step 7.

## Storage Model

This plugin uses **direct volume provisioning** — every VM disk is
allocated as its own dedicated Pure Storage volume, sized exactly to
the requested capacity. There is no pre-allocated "big LUN" or storage
pool that gets carved into smaller pieces on the host side.

When Proxmox VE asks for a 50 GiB disk, the plugin calls
`volume_create` on the array with size = 50 GiB. When Proxmox VE asks
for a snapshot, the plugin calls `snapshot_create` on that volume.
The semantics map 1:1 — Pure's data services (deduplication,
compression, snapshot, ActiveCluster, async replication) all apply at
the natural unit of one VM disk.

### Direct Volume Provisioning vs Pool-Based SAN Models

```
Traditional pool-based SAN model
=================================

  +----------------------------+
  |  1x big LUN on array       |    admin pre-allocates one
  |  (e.g. 10 TB)              |    giant LUN
  +----------------------------+
                |
                v
  +----------------------------+
  |  LVM / LVM-thin on host    |
  |  +------+ +------+ +-----+ |
  |  | LV   | | LV   | | ... | |    each VM disk is an LV
  |  | vm   | | vm   | |     | |    inside the host's LVM
  |  | -100 | | -100 | |     | |
  |  | -d0  | | -d1  | |     | |
  |  +------+ +------+ +-----+ |
  +----------------------------+

  Snapshots / clones / replication happen at the LVM layer.
  Array sees ONE LUN that is always "in use".


This plugin (direct volume provisioning)
========================================

  +-----------------------------+
  | Pure FlashArray             |
  |                             |
  |   Volume   pve-...-100-d0   |    each VM disk is its own
  |   Volume   pve-...-100-d1   |    volume on the array, sized
  |   Volume   pve-...-101-d0   |    exactly to the request
  |   Volume   pve-...-102-d0   |
  |        ...                  |
  +-----------------------------+

  No host-side LVM. Every volume has its own WWID, snapshot chain,
  and host connections. Snapshots / clones / replication happen on
  the array, natively.
```

The pool-based model puts an LVM (or LVM-thin) layer between the
array and Proxmox VE. Snapshots, clones, and replication then happen
at LVM — the array sees a single giant LUN that is permanently "in
use", and its data services cannot reason about individual VM disks.
This plugin removes that intermediate layer entirely.

### Layer Stack

How a single Proxmox VE volname becomes a usable block device on the
host:

```
Proxmox VE level                vm-100-disk-0            (PVE volname)
        |
        v
Plugin encoding                 pve-pure1-100-disk0      (Naming.pm)
        |
        v
Pure FlashArray volume          50 GiB, WWID 624a9370... (REST API)
        |
        v
Host connections                connected to every       (per-node mode)
                                "pve-<cluster>-*" host
        |
        v
SCSI / FC transport             iSCSI sessions OR        (multiple paths
                                FC fabric                  per host)
        |
        v
Linux SCSI paths                /dev/sdc /dev/sdd ...    (one per portal /
                                                          fabric link)
        |
        v
multipath aggregation           /dev/mapper/3624a9370... (DM-multipath,
                                = /dev/dm-N                ALUA, queue-length 0)
        |
        v
QEMU block device               passed to qemu           (raw, no FS layer
                                                          between)
```

### Implications

- **Snapshots are array-native** — `volume_snapshot` calls
  `snapshot_create` on Pure; rollback uses `volume_overwrite`. No LVM
  copy-on-write cost.
- **Linked clones use array clone** — instant; the new volume shares
  blocks with the source until written. Proxmox VE's "Full Clone" is a
  Proxmox VE design choice (block-by-block copy via `qemu-img`), not a
  plugin limit.
- **Online resize is one API call** — `volume_resize` on the array,
  then per-path SCSI rescan + `multipath_resize_map` on the host. No
  filesystem-level resize on a parent pool.
- **Live migration is implicit** — every volume is connected to every
  node's host (per-node mode), so the same multipath device exists on
  every cluster node simultaneously. Proxmox VE just changes which
  node has the device open; no storage migration step is needed.
- **Per-VM array data services** — dedup ratio, replication policy,
  snapshot retention, QoS, and ActiveCluster Pod membership can all
  be configured per VM disk, because each disk is its own object on
  the array.

## Features

### Storage Operations
- Direct volume provisioning (no LUN indirection like traditional SAN)
- Online volume resize (no VM restart required)
- Automatic multipath configuration for Pure Storage devices

### Snapshot & Clone
- Instant snapshot create/delete/rollback via Pure Storage native snapshots
- Linked Clone from templates (instant, uses Pure Storage snapshot clone)
- RAM snapshot support (Include RAM option)
- Clone dependency protection (Pure Storage prevents deleting snapshots with clones)
- **Automatic VM config backup** - saves VM configuration to Pure Storage with each snapshot

### High Availability
- Cluster-aware for live migration (volumes connected to all nodes)
- ActiveCluster Pod support for synchronous replication
- Automatic host registration on Pure Storage

### Protocol Support
- iSCSI with automatic target discovery and login
- Fibre Channel with WWN auto-detection
- Multipath I/O with automatic configuration

### Content Types
- VM disk images (`images`)
- Container root filesystem (`rootdir`)

## Requirements

- Proxmox VE 9.1 or later
- Pure Storage **FlashArray** reachable over **iSCSI or Fibre Channel**
- FlashArray REST API 1.16 or later (the plugin negotiates the highest
  version the array offers, preferring 2.x — see Platform support below)
- API Token or user credentials for Pure Storage API
- Network connectivity to Pure Storage management interface

### Management address: use the virtual IP

`pure-portal` must point at the array's **virtual management IP** (`vir0`), or
at a hostname that resolves to it. Do **not** point it at `ct0.eth0` or
`ct1.eth0` — the individual controllers' own management addresses.

A FlashArray is assigned three management addresses at setup: one per
controller, plus a virtual IP that is bound to whichever controller is
currently primary for management. If the plugin is pointed at a controller's
own address and that controller fails over, its address goes away with it,
and the plugin loses the REST API entirely.

This is the same requirement Pure places on its other integrations. Pure's
OpenStack Cinder driver documentation states plainly that "the Management VIP
address is required to properly configure the FlashArray driver", and the
FlashArray vSphere Plugin refuses to install with a "No virtual IP configured"
error.

**What a controller failover looks like with each setting:**

| | Data path (iSCSI/FC) | Management path (REST) |
|---|---|---|
| `pure-portal` = `vir0` | multipath fails over to the surviving controller's paths | the VIP moves with the primary role; the plugin never notices |
| `pure-portal` = a controller IP | the same — unaffected | **the REST API becomes unreachable**; storage goes `inactive` after ~30s |

Note what does *not* break in the second case: running guests keep running.
`status()` failing does not touch any device — the multipath maps stay mapped
and I/O continues on the data path. What stops working is everything that
needs the array's API: creating, deleting, resizing, snapshotting, cloning and
migrating, plus the capacity figures in the UI.

**Check which address you are using:**

```bash
# On the array — look for the vir0 row
purenetwork list

# From a Proxmox VE node — the VIP answers, a failed controller's IP does not
for ip in <ct0-ip> <ct1-ip> <vir0-ip>; do
    echo -n "$ip: "
    curl -sk --max-time 3 "https://$ip/api/api_version" || echo unreachable
done
```

**If you need to change it**, `pure-portal` is a fixed property and cannot be
updated with `pvesm set`; the storage has to be removed and re-added. That is
safe to do with guests running, but read this first:

1. Have the API token to hand. Removing the storage runs `on_delete_hook`,
   which deletes `/etc/pve/priv/storage/<storeid>.pure-token`.
2. Reuse **exactly the same storage ID**. Volume names encode it
   (`pve-<storeid>-<vmid>-disk<n>`), so a different ID orphans every existing
   disk.
3. `pvesm remove` only deletes the configuration entry. It does not touch
   volumes on the array, and it does not deactivate the storage — multipath
   devices stay mapped and running guests keep their I/O.
4. Between the remove and the add, Proxmox VE cannot resolve those volids. Do
   not start a guest or run any storage operation in that window.

```bash
pvesm remove <storeid>
pvesm add purestorage <storeid> \
    --pure-portal <vir0-ip> \
    --pure-api-token <token> \
    --pure-protocol iscsi \
    --content images,rootdir
pvesm status <storeid>
```

### Platform support

The plugin depends on three things, none of which vary by FlashArray model,
so the whole FlashArray line is covered — //M, //X, //XR, //C, //XL, //E, //ST:

1. The FlashArray REST API. Version is auto-negotiated at connect time across
   `2.26, 2.21, 2.16, 2.11, 2.4, 2.0, 1.19, 1.17, 1.16`, taking the highest
   the array also supports.
2. The SCSI inquiry strings `vendor "PURE"` / `product "FlashArray"`, used to
   scope the multipath device block.
3. The WWID format `naa.624a9370<serial>` (Pure's IEEE OUI `24:a9:37`), used
   to map a Pure volume to its local `/dev/mapper` device.

**Not supported:**

| Platform / transport | Status |
|---|---|
| **FlashBlade** | Not supported. It is a file/object system (NFS/SMB/S3) with a different REST API and no block LUNs to attach to Proxmox VE. There is no code path for it. |
| **NVMe-oF** (NVMe/FC, NVMe/RoCE, NVMe/TCP) | Not supported, even on arrays whose hardware offers it. `pure-protocol` accepts only `iscsi` or `fc`; host registration sends `iqns`/`wwns` and never `nqns`; and device discovery is entirely SCSI-based (`/sys/class/iscsi_host`, `/sys/class/fc_host`, `multipathd`). NVMe namespaces surface as `/dev/nvme*` under NVMe native multipath, which the plugin does not handle. Use iSCSI or FC. |
| **Cloud Block Store** | Untested. It presents the same REST API and inquiry strings, so it is plausible, but nothing in this project has been validated against it. |
| **FlashArray File Services** (SMB/NFS shares) | Out of scope — this is a block storage plugin. |

**Purity version gates.** Everything above is about whether the plugin works
at all. Individual features have their own floors:

| Feature | Requires |
|---|---|
| Volumes, snapshots, clones, multipath | REST 1.16+ (1.x or 2.x) |
| Pod (ActiveCluster) support | REST 2.x |
| Setting a Pod quota from the GUI | Purity 6.6+ (earlier: CLI or REST only) |
| Realm-based isolation | Purity 6.6+ |
| Snapshot tombstone rename on delete | REST 2.x (1.x has no REST snapshot rename) |
| Paginated listing beyond one page of volumes | REST 2.x (1.x returns the full set in one response) |

### Credential storage

The API token and password are **not** kept in `/etc/pve/storage.cfg`. Proxmox
VE extracts them from the request and the plugin writes them to
`/etc/pve/priv/storage/<storeid>.pure-token` and `<storeid>.pure-pw`
(mode 0600, in a directory pmxcfs keeps root-only) — the same place the
built-in PBS and CIFS plugins keep theirs.

This matters because `GET /storage/<id>` returns the storage configuration to
anyone holding `Datastore.Allocate` on it, which is not root. A Pure API token
is normally array-wide, so leaking it means full control of the FlashArray.

**Upgrading from a release before 1.1.25** needs no action — the plugin falls
back to the value still in `storage.cfg`. To remove that cleartext copy, run
once per storage:

```bash
pvesm set <storeid> --pure-api-token <token>
```

which writes the secret file and removes the old line in one command.

> Do **not** use `--delete pure-api-token` for this. Proxmox VE reports a
> deletion to the plugin as an explicit removal, so it deletes the secret file
> too and leaves the storage with no credentials.

> **Upgrade every node before running the migration.** `/etc/pve` is
> replicated, so the secret file reaches all nodes immediately — but a node
> still running a plugin older than 1.1.25 does not know to read it, and the
> cleartext copy it *was* reading has just been removed. That node's storage
> stops authenticating until its package is upgraded. Confirm with
> `dpkg -l jt-pve-storage-purestorage` on every node first. The plugin prints
> this same warning at the moment you run the migration.
>
> Nothing else about the upgrade needs coordinating: installing the package
> does not touch storage configuration, so an un-migrated storage keeps
> working from the value in `storage.cfg` on old and new nodes alike.

### When the API token stops working

The plugin logs in with the Pure API token (`POST /login`), receives a session
token (`x-auth-token`) and sends every REST call with that. Two different
things can expire:

| What expires | What the plugin does | Action needed |
|---|---|---|
| The **session** (array idle timeout, controller failover, array restart) | Gets HTTP 401, logs in again with the API token and repeats the call once | None. Every code path recovers on its own from 1.1.38 on |
| The **API token** (deleted, expired, its user disabled or removed, password changed for username/password auth) | Logging in again fails too | Replace the token (below) |

While the API token is invalid:

- **Running guests keep running.** Data travels over iSCSI / FC and multipath,
  not over the REST API, so I/O to existing disks is unaffected.
- **Anything that needs the array fails**: creating, deleting or resizing a
  disk, snapshot, rollback, clone, migration that moves or maps a volume, and
  backups in snapshot mode.
- **Starting a guest fails** — including a stop/start, a live migration and an
  HA restart after a node failure — because activating the storage and its
  volumes asks the array first. A reboot issued from inside the guest keeps the
  same QEMU process and is unaffected; the Proxmox VE **Reboot** action is a
  stop and start, and fails.
- **The storage reports `inactive`** on every node.
- **The journal says so.** After 3 consecutive failed status polls each node
  logs `pure-storage: [ERROR] storage '<id>' OUTAGE` with the array's error,
  re-emitted at most every 30 seconds, and `RECOVERED` when it comes back.
  Alert on those two lines.

**Recommendations for production**

1. Create the token for a **dedicated** array user (for example `pve-plugin`),
   not a personal administrator account, so staff changes and account
   reviews do not take the storage down.
2. **Do not give the token an expiry** unless your policy requires one. If it
   does, put the rotation date in your change calendar — the plugin cannot
   warn you before the array rejects the token.
3. Do not delete or disable that user while the storage is in use.

**Replacing the token** — run once, on any node; `/etc/pve` replicates it to
the whole cluster:

```bash
pvesm set <storeid> --pure-api-token <new-token>
```

No service restart is needed: the plugin reads the credential on each call
and keys its client cache on the token, so the next poll uses the new one.
Confirm with `pvesm status`.

For rotation without a gap, create the new token on a **second** dedicated
user, switch to it with the command above, confirm `pvesm status`, then
remove the old token. Do not use `--delete pure-api-token` (see above), and
note that removing and re-adding the storage deletes its secret file — have
the token to hand if you do.

### For iSCSI
- `open-iscsi` package
- `multipath-tools` package
- Network connectivity to iSCSI data interfaces

### For Fibre Channel
- FC HBA with driver installed
- `multipath-tools` package
- FC zoning configured between host and Pure Storage

## Installation

### From .deb package (Recommended)

```bash
# Recommended — apt resolves and installs the iSCSI / multipath / SCSI
# tooling dependencies automatically:
apt install ./jt-pve-storage-purestorage_1.1.40-1_all.deb
```

> **Note:** avoid `dpkg -i` for the first install: it does **not** auto-install
> the declared dependencies (`multipath-tools`, `open-iscsi`, `sg3-utils`).
> If you do use it, the postinst will refuse to configure with a clear
> "missing binaries" error and you'll need to run `apt --fix-broken install`
> to recover.

### From source

```bash
cd /root/jt-pve-storage-purestorage
make install
```

## Configuration

### Basic Setup with API Token (Recommended)

```bash
pvesm add purestorage pure1 \
    --pure-portal 192.168.1.100 \
    --pure-api-token xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
    --pure-protocol iscsi \
    --content images,rootdir
```

### Setup with Username/Password

```bash
pvesm add purestorage pure1 \
    --pure-portal 192.168.1.100 \
    --pure-username pureuser \
    --pure-password secretpassword \
    --pure-protocol iscsi \
    --content images,rootdir
```

### Setup from the web interface (Proxmox VE 9.3 and later)

Proxmox VE 9.3 builds the add and edit dialog for third-party storage plugins
from the plugin's schema. Open **Datacenter > Storage > Add** and pick
**Pure Storage FlashArray** under **Custom Plugins**. Proxmox VE 9.2 and
earlier have no dialog for third-party plugins; use `pvesm` there.

This needs 1.1.40 or later, and `pvedaemon` and `pveproxy` restarted after
the upgrade. An older plugin, or a service still running it, lists the type
as `purestorage` with field names instead of titles.

| Field | Option | Notes |
|-------|--------|-------|
| Management Address (vir0) | `pure-portal` | Set only when adding; read-only afterwards. Use the virtual IP, see [Management address](#management-address-use-the-virtual-ip) |
| API Token / Username / Password | `pure-api-token`, `pure-username`, `pure-password` | Token and password are password fields, stored in `/etc/pve/priv/storage/` as with `pvesm` |
| Protocol, Pod, Host Mode, Target, Verify TLS Certificate | `pure-protocol`, `pure-pod`, `pure-host-mode`, `target`, `pure-ssl-verify` | Main section |
| Timeouts, Rescan Interval, Cluster Name, Pod reporting | `pure-*-timeout`, `pure-activate-deadline`, `pure-rescan-interval`, `pure-cluster-name`, `pure-pod-*` | Shown only with **Advanced** ticked |

When editing:

- **API Token** and **Password** show `Unchanged`. The stored value is never
  sent to the browser; leave the field empty to keep it.
- Clearing any other field removes that option from `storage.cfg`, the same as
  `pvesm set --delete`.
- Do not change **Pod**, **Cluster Name** or **Host Mode** on a storage that
  already has disks. **Pod** decides where the plugin looks for its Volumes;
  **Cluster Name** and **Host Mode** decide which host object on the array the
  disks are connected to. Changing any of them leaves the existing disks
  unreachable until it is set back.

### Capacity and Permission Isolation: Pod and Realm

The plugin connects to the array via REST API and creates Volumes on
demand. By default it uses the entire array's capacity and an
array-wide API token. To bound what the plugin can touch — both for
capacity caps and for API blast-radius isolation — Pure offers two
mechanisms the plugin honours.

**Volume names always use the `pve-<storeid>-` prefix**, so existing
array Volumes that do NOT match this prefix are never read or written
by the plugin even without any of the isolation options below.

#### Option A — Pod with quota (any Purity version)

A Pod is a namespace on the array. Set a `quota_limit` on the Pod and
point the plugin at it; the plugin then reports the Pod's quota
instead of the array total. Volume names get a `pod::` prefix so they
cannot collide with anything outside the Pod.

> **Critical: how to set the Pod quota correctly**
>
> Pod block-level quota is the `Pod.quota_limit` field on the Pod
> object itself. Set it through ONE of these:
>
> - **Pure CLI**: `purepod create --quota-limit 2T pve-pod` (or
>   `purepod setattr --quota-limit 2T pve-pod` to modify later)
> - **Pure REST API**: `PATCH /api/2.x/pods?names=pve-pod` body
>   `{"quota_limit": 2199023255552}`
> - **Pure GUI**: Storage > Pods > `<pod>` > Edit Quota Limit —
>   **only available in Purity 6.6+**. Earlier versions (incl. 6.5.x)
>   have no GUI path; use CLI or REST.
>
> **Do NOT use Storage > Policies → Quota** to set the Pod quota.
> That panel is for FlashArray Files / managed-directory quotas
> only — even though the GUI lets you pick a Pod when creating the
> policy, it is the wrong mechanism for block volumes. Attaching
> any policy from `Storage > Policies` to a Pod marks the Pod as
> having file-services policies attached, which makes Pure reject
> every block volume create with the misleading error
> `Pod contains file systems or policies. (context: <podname>)`.
> If you hit this error: destroy the policy with
> `purepolicy quota destroy <policy-name>` (or via REST
> `DELETE /api/2.x/policies/quota?names=<policy-name>`) and set
> `Pod.quota_limit` instead.

> **Why a Pod can show as 100% full with almost nothing written**
>
> Pure Volumes are thin. What counts against `Pod.quota_limit` at
> allocation time is the *provisioned* size of the Pod's Volumes, not
> the bytes hosts have actually written. A Pod holding one 32 GiB
> Volume reports 32 GiB provisioned from the moment that Volume is
> created, even if it is empty. Set a 3 GiB quota on that Pod
> afterwards and Proxmox VE will immediately show the storage as full
> — correctly: the array **will** refuse the next Volume create or
> grow in that Pod. It will **not** refuse writes into the Volumes
> that already exist, which is why data can still be written.
>
> To resolve: raise the quota (`purepod setattr --quota-limit`, or
> Storage > Pods > Edit in Purity 6.6+), or free provisioned capacity
> by destroying **and eradicating** unused Volumes in the Pod
> (destroyed-but-not-eradicated Volumes keep counting).
>
> To report host-written bytes instead, set
> `pure-pod-usage-metric virtual`. The displayed figure will then match
> the intuitive "how full is it" reading, but it will no longer predict
> when an allocation is about to be refused.
>
> The plugin logs an explanation with the array's raw Pod space figures
> once per hour while a Pod is at or over its quota:
> `journalctl -t pvestatd | grep pure-storage`.

> **Two storages must not share one Pod if you rely on the capacity figures.**
> Each reports the Pod's quota as its total and the Pod's provisioned size as
> its used, so both show the same numbers and Proxmox VE double-counts the
> capacity across them. Volume names stay correctly isolated (each storage
> only ever sees `pve-<its own storage>-*`), so nothing breaks — but
> "available" is wrong on both, and provisioning against it over-commits the
> Pod. Give each storage its own Pod, or accept that the figures are
> per-Pod rather than per-storage.
>
> **A `pure-pod` that does not exist is now a hard error.** Previously the
> capacity lookup fell back to the array total, so a typo made the storage
> report the whole array as free while every volume create failed because the
> Pod was missing.

On Proxmox VE:
```bash
pvesm add purestorage pure1 \
    --pure-portal 192.168.1.100 \
    --pure-api-token xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
    --pure-protocol iscsi \
    --pure-pod pve-pod \
    --content images,rootdir
```

The Status panel will report the Pod's quota. Volume names become
`pve-pod::pve-<storeid>-<vmid>-disk<N>`. Single-array (local) Pods do
**not** require an ActiveCluster license; ActiveCluster is only needed
for stretched (cross-array) Pods.

#### Option B — Realm with quota (Purity 6.6+)

A Realm is a tenant-level isolation boundary on the array. Volumes,
snapshots, hosts, and the API capacity view are all scoped to the
realm. An API token created for a user inside the realm has no
visibility into anything outside.

On Pure:
1. Settings > Access > Realms > Create — name e.g. `pve-realm`,
   set Quota Limit (e.g. `2T`)
2. Settings > Access > Users > Create — username `pve-plugin`,
   realm `pve-realm`, role `storage_admin`
3. Open `pve-plugin` > API Tokens > Create

On Proxmox VE: just use the realm-scoped token. **No plugin option to
set** — the scoping is enforced by the token itself.

```bash
pvesm add purestorage pure1 \
    --pure-portal 192.168.1.100 \
    --pure-api-token <realm-scoped-token> \
    --pure-protocol iscsi \
    --content images,rootdir
```

#### Choosing between them

| | Pod | Realm |
|---|-----|-------|
| Capacity limit | Yes (`quota_limit` on Pod) | Yes (`quota_limit` on Realm) |
| Naming isolation | Yes (`pod::` prefix) | Yes (cross-realm names independent) |
| Permission isolation | No — token still sees other Pods | Yes — token sees only its realm |
| Plugin option needed | `--pure-pod <name>` | None (token enforces) |
| Volume name format | `pve-pod::pve-...` | `pve-...` |
| Purity version | Any | 6.6+ |

Realm is the cleaner choice when available — it isolates capacity AND
permissions in a single mechanism. On older Purity, Pod is the only
built-in mechanism the plugin recognises for capacity reporting; the
Pod's `quota_limit` still gives you a hard capacity cap that the
plugin honours, even though API tokens remain array-wide.

If neither is set, the plugin uses the entire array and the Status
panel reports the array's total capacity. The plugin only reads or
writes Volumes whose name starts with `pve-<storeid>-`, so volumes
named outside that pattern remain untouched in any configuration.

### Restricting the storage to specific cluster nodes

By default a Proxmox VE storage entry is offered to every node in
the cluster. In environments where only some nodes have physical /
fabric access to the Pure Storage backend (asymmetric cabling,
partial iSCSI zoning, intentionally limited per-tenant access), use
PVE's standard `--nodes` option at `pvesm add` time to restrict
visibility:

```bash
pvesm add purestorage pure1 \
    --pure-portal 192.168.1.100 \
    --pure-api-token xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
    --pure-protocol iscsi \
    --nodes pve01,pve02 \
    --content images,rootdir
```

The `nodes` field is a standard PVE Storage attribute — the plugin
just declares that it accepts it. Nodes not in the list will treat
this storage as not-applicable: the Web UI hides / greys it out,
`pvestatd` does not poll it, and operations against it from those
nodes are refused at the PVE layer.

Add or remove nodes later by editing `/etc/pve/storage.cfg` and
amending the `nodes` line, or by re-creating the entry.

### Configuration Options

| Option | Required | Default | Description |
|--------|----------|---------|-------------|
| `pure-portal` | Yes | - | The array's **virtual** management IP (`vir0`) or a hostname resolving to it — **not** a controller's own IP. See [Management address](#management-address-use-the-virtual-ip). Fixed: it cannot be changed with `pvesm set`. |
| `pure-api-token` | No* | - | API token for authentication |
| `pure-username` | No* | - | Username for API authentication |
| `pure-password` | No* | - | Password for API authentication |
| `pure-ssl-verify` | No | 0 | Verify SSL certificate (0=no, 1=yes) |
| `pure-protocol` | No | iscsi | SAN protocol: `iscsi` or `fc` |
| `pure-host-mode` | No | per-node | Host mode: `per-node` or `shared` |
| `pure-cluster-name` | No | pve | Cluster name for host naming |
| `pure-device-timeout` | No | 60 | Device discovery timeout in seconds |
| `pure-portal-probe-timeout` | No | 2 | TCP pre-check timeout per portal before iscsiadm. Set to 0 to disable. |
| `pure-config-backup-timeout` | No | 15 | Timeout (s, 5..60) for the auxiliary config-backup volume's multipath device wait. Non-critical; lower values exit faster on degraded fabric. |
| `pure-status-timeout` | No | 5 | Timeout (s, 2..60) for REST calls on the pvestatd health path (`activate_storage` + foreground of `status`). Short, single-attempt so a slow array fails fast instead of starving sibling storages into `inactive`; the next poll is the retry. The data path and background reaper keep the resilient client. |
| `pure-activate-deadline` | No | 30 | Cumulative wall-clock budget (s, 0..300) for the iSCSI portal discover/login loop in `activate_storage`. Once spent and at least one path is up, remaining portals are deferred to a later activation. Never applies while zero paths are up. Set to 0 to disable. |
| `pure-rescan-interval` | No | 300 | Minimum seconds (0..3600) between the periodic SAN rescans performed by `activate_storage` (iSCSI session rescan, SCSI host scan, `multipathd reconfigure`, `udevadm trigger`). Proxmox VE calls `activate_storage` on every pvestatd poll (~10s), so running these unconditionally means a host-wide multipath rebuild six times a minute on every node. A rescan is always performed immediately when this node logs in to a new iSCSI portal; this interval only bounds the periodic safety net. Set to 0 for the pre-1.1.22 behaviour. |
| `pure-pod` | No | - | Pod name (see Capacity and Permission Isolation). Sets capacity reporting to the Pod's quota and namespaces all Volume names. |
| `pure-pod-usage-metric` | No | provisioned | Which pod space figure is reported as `used` when the pod has a `quota_limit`. `provisioned` = sum of the provisioned sizes of the pod's Volumes; this is what the array checks before allowing the next allocation, so it predicts allocation failures — but because Volumes are thin, a pod can read 100% full with almost nothing written. `virtual` = host-written logical bytes (intuitive, but does not predict allocation failures). `physical` = post-reduction bytes on the array. Reporting only; never changes what the array enforces. |
| `pure-pod-capacity` | No | array | What is reported for a pod that has **no** `quota_limit`. `array` = the whole FlashArray (total capacity and everything used on it, by any host). `pod` = this pod's own usage as `used` (per `pure-pod-usage-metric`) and the array's free space as `available`, total = used + available. Ignored when the pod has a `quota_limit` or `pure-pod` is not set. Reporting only. |
| `target` | No | - | iSCSI only, Proxmox VE 9.3: the array's iSCSI target IQN, exactly as `iscsiadm -m session` shows it. Not used by the plugin; it makes the 9.3 Node > SAN view refuse Wipe and Create VG on this storage's LUNs. Set it only after every node runs 1.1.40 or later. See [Proxmox VE 9.3 SAN view](#proxmox-ve-93-san-view-protect-pure-luns-from-wipe). |
| `content` | Yes | - | Content types: `images`, `rootdir` |
| `nodes` | No | (all) | Comma-separated list of cluster nodes where this storage is offered. Omit to make it available everywhere. Standard PVE storage attribute. |

\* Either `pure-api-token` or both `pure-username` and `pure-password` are required.

### Example storage.cfg Entry

```ini
purestorage: pure1
    pure-portal 192.168.1.100
    pure-api-token xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
    pure-protocol iscsi
    pure-host-mode per-node
    pure-cluster-name mycluster
    content images,rootdir
    shared 1
```

## Usage

### VM Disk Operations

```bash
# Create a disk
pvesm alloc pure1 100 vm-100-disk-0 10G

# List disks
pvesm list pure1

# Check disk size
pvesm volume-size pure1:vm-100-disk-0

# Resize disk (online supported)
qm resize 100 scsi0 +10G

# Delete disk
pvesm free pure1:vm-100-disk-0
```

### VM Operations

```bash
# Create VM with Pure Storage disk
qm create 100 --name myvm --memory 2048 --cores 2 \
    --scsi0 pure1:20,iothread=1 --scsihw virtio-scsi-single

# Start VM
qm start 100

# Stop VM
qm stop 100
```

### Snapshot Operations

```bash
# Create snapshot
qm snapshot 100 snap1

# Create snapshot with RAM (Include RAM)
qm snapshot 100 snap1 --vmstate

# List snapshots
qm listsnapshot 100

# Rollback to snapshot
qm rollback 100 snap1

# Delete snapshot
qm delsnapshot 100 snap1
```

### Template & Clone Operations

```bash
# Convert VM to template
qm template 100

# Linked Clone (Recommended - instant)
qm clone 100 200 --name cloned-vm --full 0

# Full Clone (slower - uses data copy due to PVE limitation)
qm clone 100 200 --name cloned-vm --full 1
```

### Container Operations

```bash
# Create container with Pure Storage
pct create 300 local:vztmpl/debian-12-standard_12.2-1_amd64.tar.zst \
    --rootfs pure1:10 --hostname myct --memory 512

# Start container
pct start 300
```

### Live Migration

```bash
# Migrate VM to another node (online)
qm migrate 100 pve2 --online
```

## Naming Conventions

| PVE Object | Pure Storage Object | Pattern |
|------------|---------------------|---------|
| VM disk | Volume | `pve-{storage}-{vmid}-disk{diskid}` |
| Container rootfs | Volume | `pve-{storage}-{vmid}-disk{diskid}` |
| Cloud-init | Volume | `pve-{storage}-{vmid}-cloudinit` |
| RAM state | Volume | `pve-{storage}-{vmid}-state-{snapname}` |
| VM config backup | Volume | `pve-{storage}-{vmid}-vmconf-{snapname}` |
| Snapshot | Volume Snapshot | `{volume}.pve-snap-{snapname}` |
| Template marker | Volume Snapshot | `{volume}.pve-base` |
| PVE Node | Host | `pve-{cluster}-{node}` |
| Shared Host | Host | `pve-{cluster}-shared` |

### Linked Clone Volume Format

Linked clones use a special naming format to track the parent relationship:
```
base-{basevmid}-disk-{n}/vm-{vmid}-disk-{n}
```

Example: `base-100-disk-0/vm-200-disk-0` indicates VM 200's disk is cloned from VM 100's template.

## Host Mode

### per-node (Default)

Creates a separate host object on Pure Storage for each PVE node.

```
pve-mycluster-pve1
pve-mycluster-pve2
pve-mycluster-pve3
```

Best for:
- Multi-node clusters
- Per-node visibility in Pure Storage
- Granular access control

### shared

Uses a single shared host object for all PVE nodes.

```
pve-mycluster-shared
```

Best for:
- Small clusters (2-3 nodes)
- Simplified management
- All nodes share the same initiators

## Pod Support (ActiveCluster)

When `pure-pod` is configured, all volumes are created within the specified Pod for synchronous replication between two FlashArrays.

```
Volume without pod: pve-pure1-100-disk0
Volume with pod:    prod-pod::pve-pure1-100-disk0
```

Features:
- RPO = 0 (synchronous replication)
- Active-active access from both arrays
- Automatic failover
- Pod quota shown as storage capacity

## VM Config Backup

When creating a snapshot, the plugin automatically backs up the VM configuration file to Pure Storage. This allows you to recover not just the disk data, but also the VM settings at that point in time.

### How It Works

- **Automatic**: Config is saved automatically when creating any snapshot
- **Per-snapshot**: Each snapshot gets its own independent config backup
- **Format**: 1MB ext4 volume containing `{vmid}.conf` and `metadata.txt`
- **Hidden**: Config volumes don't appear in PVE disk listings

### Automatic Cleanup

Config backup volumes are automatically cleaned up:
- When a snapshot is deleted, its corresponding config volume is also deleted
- When a VM is deleted (last disk removed), all its config volumes are deleted

### Retrieving Config Backup

Use the `pve-pure-config-get` command-line tool to easily retrieve config backups.

**Usage:**
```
pve-pure-config-get -s <storage> -v <vmid> [-n <snap>] [-o <output_dir>] [-l] [-r]
```

**Options:**

| Option | Description |
|--------|-------------|
| `-s, --storage <name>` | Pure Storage storage ID (required) |
| `-v, --vmid <id>` | VM ID to retrieve config for (required) |
| `-n, --snap <name>` | Snapshot name to retrieve (skip interactive selection) |
| `-o, --output <dir>` | Output directory (default: `/tmp`) |
| `-l, --list` | List available snapshots only, don't retrieve |
| `-r, --restore` | Disaster recovery mode (see below) |
| `-h, --help` | Show help message |

**Output files:**
```
/tmp/vm-{vmid}-{snapname}-{vmid}.conf      # VM configuration
/tmp/vm-{vmid}-{snapname}-metadata.txt     # Backup metadata (timestamp, source info)
```

**Examples:**

```bash
# List available config backups for VM 100
pve-pure-config-get -s pure1 -v 100 -l

# Retrieve config interactively (will prompt for selection)
pve-pure-config-get -s pure1 -v 100

# Retrieve specific snapshot's config directly
pve-pure-config-get -s pure1 -v 100 -n snap1

# Retrieve to a specific directory
pve-pure-config-get -s pure1 -v 100 -n snap1 -o /root/configs
```

**Example session:**
```
$ pve-pure-config-get -s pure1 -v 100

Searching for config backups for VM 100...

Available config backups:
-----------------------------------------------------------
  No.  Snapshot Name  Volume
-----------------------------------------------------------
     1  backup1        pve1::pve-pure1-100-vmconf-backup1
     2  daily-0126     pve1::pve-pure1-100-vmconf-daily-0126
-----------------------------------------------------------

Enter number to retrieve (1-2), or 'q' to quit: 1

Retrieving config from: pve1::pve-pure1-100-vmconf-backup1
Connecting volume to host 'pve-mycluster-pve1'...
Volume WWID: 624a9370...
Scanning for device...
Found device: /dev/mapper/3624a9370...
Mounting to /tmp/...
Saved: /tmp/vm-100-backup1-100.conf
Saved: /tmp/vm-100-backup1-metadata.txt
Cleaning up...

Done! Config file saved to: /tmp/vm-100-backup1-100.conf
To restore: cp /tmp/vm-100-backup1-100.conf /etc/pve/qemu-server/100.conf
```

### Disaster Recovery (-r / --restore)

The restore mode enables full VM recovery from destroyed volumes on Pure Storage. This is useful when a VM has been accidentally deleted but the volumes are still in Pure Storage's "Destroyed Volumes" (not yet eradicated).

**Features:**
- Searches both active and destroyed volumes
- Displays volume status (`[active]` or `[DESTROYED]`)
- Automatically recovers destroyed config and disk volumes
- Places config file in correct PVE location (`/etc/pve/qemu-server/` or `/etc/pve/lxc/`)
- Connects disk volumes to host
- Safety check: refuses to overwrite existing VM config

**Usage:**

```bash
# List available backups including destroyed volumes
pve-pure-config-get -s pure1 -v 100 -r -l

# Full VM restore from destroyed volumes
pve-pure-config-get -s pure1 -v 100 -n snap1 -r
```

**Example restore session:**
```
$ pve-pure-config-get -s pure1 -v 100 -n snap1 -r

Restore mode: Will recover destroyed volumes and place config in PVE

Searching for config backups for VM 100...

Available config backups:
-------------------------------------------------------------------------
  No.  Snapshot Name  Volume                                  Status
-------------------------------------------------------------------------
     1  snap1          pve1::pve-pure1-100-vmconf-snap1        [DESTROYED]
-------------------------------------------------------------------------

Retrieving config from: pve1::pve-pure1-100-vmconf-snap1
Recovering destroyed config volume...
Config volume recovered.
Connecting volume to host 'pve-mycluster-pve1'...
...

=== Starting VM Restore ===
Found 1 disk volume(s) in config
Recovering destroyed volume: pve1::pve-pure1-100-disk0 ... OK

Connecting disk volumes to host 'pve-mycluster-pve1'...
Rescanning for devices...

Placing config in /etc/pve/qemu-server/100.conf...
Cleaning up config volume...

============================================================
VM 100 restored successfully!
============================================================
Config file: /etc/pve/qemu-server/100.conf
Recovered volumes: 1

You can now start the VM from PVE web UI or CLI:
  qm start 100
```

**Important notes:**
- Works even if VM is completely deleted from PVE
- Volumes must not be eradicated from Pure Storage (still in "Destroyed Volumes")
- If VM config already exists in PVE, restore will be refused (delete it first)

## Known Limitations

### Proxmox VE 9.3 SAN view: protect Pure LUNs from Wipe

Proxmox VE 9.3 adds **Node > SAN**, which can wipe a LUN or create a volume
group on it. It treats a LUN as belonging to a storage when that storage's
`target` matches the LUN's iSCSI target, or while a process on that node has
the LUN open. Because every disk of this plugin is connected to every node,
without `target` the disk of a stopped guest shows as `unused` on all nodes,
and the disk of a running guest on every node except the one it runs on.
Partitions do not block the wipe.

**iSCSI: set `target`** (1.1.40 and later). Upgrade **every** cluster node to
1.1.40 first: an older version of the plugin does not know the key, warns on
every command and removes it from `storage.cfg` the next time that node
changes the storage configuration. Then, on one node:

```bash
iscsiadm -m session | awk '{print $4}' | sort -u   # the array's IQN
pvesm set <storage-id> --target <iqn>
```

The value must match exactly. The plugin compares it with the array's IQN
when it is set and warns if it does not match. With `target` set, the SAN
view refuses Wipe and Create VG with `storage '<storage-id>' serves images
from this target`.

**Fibre Channel: no protection.** The SAN view matches `target` against iSCSI
sessions only. Do not run **Wipe** or **Create VG** on a LUN whose WWID
starts with `3624a9370`; the 24 hex digits after that prefix are the volume
serial on the array. A wiped disk can only be recovered from an array
snapshot.

Details and the multipath alias caveat: `docs/TROUBLESHOOTING.md`, section 14.

### Full Clone Limitation

PVE's Full Clone is designed to use data copy (`alloc_image` + `qemu-img`) rather than calling the storage plugin's `clone_image`. This is a PVE architectural decision, not a plugin limitation.

**Workaround**: Use Linked Clone instead. Pure Storage performs instant cloning via snapshots. If you need a fully independent volume without snapshot dependency, delete the source snapshot after cloning.

### Snapshot Naming Restrictions

Pure Storage snapshot suffixes only allow alphanumeric characters and hyphens (`-`). Underscores and dots in PVE snapshot names are automatically converted to hyphens.

### Destroyed Volume Visibility

Volumes that are destroyed but not yet eradicated on Pure Storage are automatically filtered out from PVE listings.

## Troubleshooting

### Device Not Appearing After Volume Creation

1. Check iSCSI sessions:
   ```bash
   iscsiadm -m session
   ```

2. Rescan for new devices:
   ```bash
   iscsiadm -m session --rescan
   ```

3. Trigger udev refresh:
   ```bash
   udevadm trigger
   ```

4. Check multipath:
   ```bash
   multipathd show maps
   multipath -ll
   ```

5. Reload multipath:
   ```bash
   multipathd reconfigure
   ```

### FC Device Not Appearing

1. Check FC HBA ports are online:
   ```bash
   cat /sys/class/fc_host/host*/port_state
   ```

2. Check FC target ports are visible:
   ```bash
   ls /sys/class/fc_remote_ports/
   ```

3. Verify FC zoning - ensure host WWPNs can see Pure Storage target WWPNs:
   ```bash
   cat /sys/class/fc_host/host*/port_name
   cat /sys/class/fc_remote_ports/rport-*/port_name
   ```

4. Issue LIP (Loop Initialization Primitive) to rescan fabric:
   ```bash
   echo 1 > /sys/class/fc_host/host0/issue_lip
   ```

5. Rescan SCSI hosts for new LUNs:
   ```bash
   echo "- - -" > /sys/class/scsi_host/host0/scan
   ```

6. Check multipath:
   ```bash
   multipathd show maps
   multipath -ll
   ```

### Authentication Failures

1. Verify API token is correct and not expired
2. Check user has required permissions on Pure Storage
3. Test API connectivity:
   ```bash
   curl -k -H "api-token: YOUR_TOKEN" https://PURE_IP/api/2.x/arrays
   ```

### Volume Not Found

1. Verify volume exists on Pure Storage
2. Check volume naming (should start with `pve-`)
3. If using Pod, verify Pod name is correct
4. Check if volume is destroyed but not eradicated

### Slow Listing Performance

1. Ensure using latest plugin version (optimized API queries)
2. For Pod configurations, the plugin uses `pod.name` filter for efficiency
3. Check network latency to Pure Storage management interface

### Linked Clone Not Showing Parent

If VM config shows `vm-X-disk-Y` instead of `base-X-disk-Y/vm-Z-disk-W`:
- The clone was created with an older plugin version
- Recreate the clone with the latest plugin version

## Pure Storage API Requirements

The API user needs the following minimum permissions:

| Object | Permissions |
|--------|-------------|
| Volume | create, delete, list, modify |
| Host | create, delete, list, modify |
| Host Group | create, delete, list, modify (if using shared mode) |
| Snapshot | create, delete, list |
| Pod | list (if using ActiveCluster) |

## Building from Source

```bash
cd /root/jt-pve-storage-purestorage

# Run syntax checks
make test

# Build .deb package
make deb

# Install locally
make install
```

## File Locations

| File | Path |
|------|------|
| Plugin module | `/usr/share/perl5/PVE/Storage/Custom/PureStoragePlugin.pm` |
| API module | `/usr/share/perl5/PVE/Storage/Custom/PureStorage/API.pm` |
| Config retrieval tool | `/usr/bin/pve-pure-config-get` |
| Storage config | `/etc/pve/storage.cfg` |
| Multipath config | `/etc/multipath/conf.d/pure-storage.conf` |

## License

MIT License

## Author

Jason Cheng (Jason Tools)

## Acknowledgements

Special thanks to:
- **Pure Storage** - For providing excellent storage technology and comprehensive REST API
- **MetaAge (邁達特)** - For providing test equipment and environment for development and testing

## Links

- [Pure Storage REST API Documentation](https://support.purestorage.com/Solutions/FlashArray/Products/FlashArray/REST_API)
- [Proxmox VE Storage Plugin Documentation](https://pve.proxmox.com/wiki/Storage)
