# Navidrome — Design Doc

**Status:** Storage complete (2026-12-01). Kubernetes manifests in progress.
**Owner:** Jeffrie

## 1. Requirements

- Ad-free access to house music DJ sets (sourced from YouTube / SoundCloud) on iPhone.
- Single user. Listen at home now; remote access later via WireGuard.
- Library grows over time (~150 MB per set).
- Future: a link-to-library pipeline (MeTube) that downloads sets straight into the music folder.

## 2. The app

- Navidrome — single container (`deluan/navidrome`), Subsonic/OpenSubsonic API, port **4533**.
- No external database server: uses an embedded **SQLite** database.
- iOS client: Narjo (Subsonic-compatible).

Navidrome uses two kinds of storage:

| Path | Contents | Access | If lost |
|---|---|---|---|
| `/data` | SQLite DB, cache: users, playlists, favorites, play counts | read-write | User data gone; library index rebuilds from a rescan |
| `/music` | Audio files | read-only (for Navidrome) | Re-downloadable, but slow |

## 3. Storage design

### Decisions

| Data | Location | Why |
|---|---|---|
| `/data` (SQLite) | K3s `local-path` PVC | SQLite needs reliable file locking; NFS locking is unreliable. Navidrome 0.64.2 itself fixed "database is locked" errors on slow/USB storage. Matches the existing pattern: Immich and Nextcloud Postgres also run on local-path. |
| `/music` | NFS from pve4: DAS drive `sde`, partition 2 | MeTube (future) must write to it while Navidrome reads. NFS supports multiple clients (RWX). |
| `/navibackup` | NFS from pve4: DAS drive `sdd`, `/mnt/backups/navidrome` | Backups on **different physical hardware** from the live DB. |

**Tradeoff accepted:** local-path pins the pod to one node. If that node dies, Navidrome is down until it returns, or until the DB is restored on another node from the NFS backup. Acceptable for a single-user music app.

**Future:** revisit replicated storage (e.g. Longhorn) once more stateful services exist.

### Physical layout (pve4 + USB DAS)

| Drive | Serial | Partition | Mount | Use |
|---|---|---|---|---|
| `sde` — Seagate Exos ST6000NM0115 | ZAD38JLQ | `sde1` 1.8 TiB | `/mnt/nextcloud-data-v2` | Nextcloud (existing) |
| | | `sde2` 500 GiB, label `navidrome-music` | `/mnt/navidrome-music` | Navidrome library |
| `sdd` — Seagate Exos ST6000NM0115 | ZAD382GP | `sdd1` 5.5 TiB, label `backups` | `/mnt/backups` | Backups for all apps (`navidrome/`, `nextcloud/`, `immich/`) |

- `sde2` was placed at the **end** of `sde`, leaving ~3.2 TiB free directly after `sde1` so Nextcloud can grow in place.
- Both filesystems are ext4 with `-m 1` (1% reserved). The disks are filled by automated writers (MeTube, backup jobs), so a small reserve prevents ext4 from hitting 100%. Reversible with `tune2fs -m`.
- Mounted by **UUID** in `/etc/fstab` with `nofail,x-systemd.device-timeout=10s`, so a missing DAS doesn't hang boot.
- The DAS USB bridge reports placeholder serials (`0000…0001`); real serials were read with `smartctl -d sat`.

### Safe-change procedure used

1. Confirm the target disk by real serial (`smartctl -i -d sat`) and current mounts. `sdX` names can change between boots.
2. Back up the partition table: `sgdisk --backup`, copied off the host.
3. Dry run with `sgdisk -P` and verify the existing partition is unchanged. This caught two mistakes before anything was written.
4. Apply, `partprobe`, verify with `lsblk`, and confirm the Nextcloud data is still intact.
5. Back up `/etc/fstab` and `/etc/exports` before editing; test with `mount -a` before any reboot.

### NFS exports

```
/mnt/navidrome-music    .50 .51 .52 .53 (rw,sync,no_subtree_check,root_squash)
/mnt/backups/navidrome  .50 .51 .52 .53 (rw,sync,no_subtree_check,root_squash)
```

- **Clients limited to the four K3s node IPs**, not the whole `/24`. With `sec=sys`, NFS trusts the UID the client claims, so the IP allow-list is the real access control.
- **`root_squash`:** nothing needs root. Verified: root on a K3s node gets `Permission denied`, while UID 1000 can write.
- **Music is exported `rw`.** Read-only for Navidrome is enforced in Kubernetes (`readOnly: true` on its volumeMount), so MeTube can still write to the same share.
- **Backups export only the `navidrome/` subfolder** (least privilege). Navidrome can't see other apps' backups.

### Ownership

- App identity: **UID/GID 1000:1000**. This is the default for both Navidrome and MeTube.
- Nextcloud uses UID 33 (`www-data`), so there's no collision.
- `/mnt/navidrome-music` and `/mnt/backups/navidrome` are owned by `1000:1000` with mode `755`.

## 4. Deployment method

**Plain manifests, managed by ArgoCD.**

I evaluated the community chart (`djjudas21/navidrome` 6.8.7) by rendering it with `helm template`:
- It produced only a Deployment and a ClusterIP Service.
- It had no persistence, no securityContext, and `TZ=UTC`.
- It was built on the bjw-s `common` library **0.2.2** (current: 5.3.0).

For a single-container app, plain manifests are simpler, more transparent, and easier to explain. Tradeoff: I bump the image tag myself on upgrades.

## 5. Config & secrets

| Setting | Value | Notes |
|---|---|---|
| `ND_PASSWORDENCRYPTIONKEY` | Sealed Secret | Set before first start; keep a copy. Losing it makes stored passwords unreadable. |
| `ND_BACKUP_PATH` | `/navibackup` | Points at the NFS backup mount |
| `ND_BACKUP_SCHEDULE` | `30 3 * * *` | Daily, 3:30 AM |
| `ND_BACKUP_COUNT` | `3` | ~1 change/day, so 3 days of history. Accepted risk: a problem unnoticed for 4+ days can't be rolled back. |
| `TZ` | `America/New_York` | K3s VMs run UTC. Without this, 3:30 "AM" runs at 10:30 PM local. |
| `ND_PROMETHEUS_ENABLED` | TBD | Harmless to enable; needs a ServiceMonitor to be scraped |

The admin account is created on first login, so log in immediately after the first deploy.

## 6. Networking

- Service type **LoadBalancer** on **4533** (K3s ServiceLB). This exposes the port on every node IP.
- 4533 was checked free. Immich uses 2283 and Nextcloud 8080.
- Remote access: WireGuard (planned), not internet exposure.

## 7. Security

- `runAsUser: 1000`, `runAsGroup: 1000`, so not root.
- `automountServiceAccountToken: false`. Navidrome never calls the Kubernetes API (least privilege).
- Music mounted `readOnly: true` in the pod.
- Image pinned to a version (no `latest`).
- `strategy: Recreate`, so two pods never write the SQLite DB at once.

## 8. Day-2 operations

- **Backups:** Navidrome's built-in daily backup to NFS (separate disk from the live DB).
- **Monitoring:** add to the homelab status script (daily run + email). Optionally Prometheus metrics, later Uptime Kuma.
- **Upgrades:** bump the image tag in git and let ArgoCD sync. Read release notes for DB migrations first.
- **Drive health:** both DAS drives were checked with SMART (0 reallocated/pending sectors). `sde` runs warm (46–49 °C), so check DAS airflow.

## 9. Findings along the way

- **No backups exist for Nextcloud or Immich files or databases.** `sdd` was empty, and there were no cron jobs, timers, or CronJobs. This is the next priority after Navidrome.
- Nextcloud's NFS export allows the whole `/24` with `no_root_squash`, and several Nextcloud folders are `777`. These need hardening.
- All local-path PVs have reclaim policy `Delete`. Deleting a PVC deletes the DB.
- k3s-worker-1 rebooted around 2026-11-12 (svclb restart correlation). Root cause not yet investigated.
- `/mnt/nextcloud-data` (old 500 GB `sda`, Nextcloud v1) is still mounted. Retire or reuse it.

## 10. Build checklist

- [x] Storage: partitions, filesystems, fstab, exports, client tests
- [ ] Commit pve4 `/etc/fstab` and `/etc/exports` to `hosts/pve4/`
- [ ] `apps/navidrome/namespace.yaml`
- [ ] PV/PVC: music (NFS) and backups (NFS)
- [ ] PVC: data (local-path)
- [ ] Sealed Secret: `ND_PASSWORDENCRYPTIONKEY`
- [ ] Deployment
- [ ] Service (LoadBalancer :4533)
- [ ] `argocd-apps/navidrome-app.yaml` and `kubectl apply`
- [ ] First login (create admin), add a test set, connect Narjo
- [ ] Verify a backup appears in `/mnt/backups/navidrome`
