# LemonLab: The 8TB Drive and Moving a Live Music Library Without Losing a File

*9–11 December, with a trial week running to ~18 December. A single Seagate IronWolf 8TB went into pve-nas, was burned in, and became the live home of the music library, replacing a WiFi-attached drive on the desktop. The move was planned as a numbered runbook with a verification step for every claim, and a rollback path kept open until the new setup has earned trust.*

---

## Where we started

From note 12: pve-nas running, no data drive, and the music library (~268 GB, ~6,600 files, heavily hardlinked between the download area and the library) living on a single 931GB WD drive in the WiFi-only desktop. The desktop served it over NFS to the Lidarr, qBittorrent and Navidrome containers on the ThinkCentre (note 08). The library's second copy had been sacrificed to become pve-nas's boot disk.

By 11 December: the library lives on the 8TB, pve-nas serves it over NFS, every file has been checksummed against the original, and the old drive is frozen read-only as the rollback copy.

---

## Part 1: One disk, and why SnapRAID was deferred

The long-term plan was SnapRAID + mergerfs: a pool of data disks plus a parity disk. With **one** data disk, that plan doesn't work:

- SnapRAID parity must be at least as large as the largest data disk. One 8TB disk means a second 8TB for parity before parity means anything.
- mergerfs pools multiple disks into one tree. Pooling one disk is just extra moving parts.

Decision (9 Dec): **defer both until a second disk arrives**, use the single disk as plain ext4, and get redundancy from a *backup* instead (the old WD drive becomes a nightly snapshot store once the move is proven).

### Generalisable lesson

Redundancy and backup are different things, and with one disk you can only have the second. RAID/parity protects against a disk dying; it does nothing against `rm -rf`, a bad tag-fixing script, or a corrupted filesystem. A versioned backup protects against all of those — so it's the right first layer anyway.

---

## Part 2: Burn-in and preparing the disk

- **SMART long test** before trusting it with data: passed, with reallocated, pending and offline-uncorrectable sector counts all zero.
- **Addressed by ID, never by letter.** `/dev/sda` and `/dev/sdb` swapped between the SSD and the 8TB across reboots. Everything (partitioning, fstab, monitoring later) uses `/dev/disk/by-id/…` or the filesystem label.
- One ext4 partition, label `disk1`, mounted at `/mnt/disk1` via fstab with `nofail` — so a missing or dead data disk can't stop the hypervisor booting.
- Reserved blocks dropped to 1% (`-m 1`). The ext4 default of 5% is meant for root filesystems; on a data disk it's ~400 GB of space nobody can use.
- **Not added as Proxmox storage.** Container root disks stay on the SSD. The data disk only ever holds data, so a full library can never fill a container's filesystem and vice versa.

---

## Part 3: The bulk copy — over WiFi, with a temporary read-only share

The source was on a WiFi-only desktop, so the copy was bounded by WiFi throughput. The approach:

1. The desktop shared its drive **read-only**, to pve-nas only, via a temporary NFS export and a one-address firewall rule.
2. pve-nas pulled with `rsync`, preserving hardlinks (`-H` matters: hardlinks between `incoming/` and `library/` must survive as hardlinks, or the copy doubles in size and the download client loses its seeding files).
3. Result: exit 0, ~268 GB in ~9.5 hours. Only 250 GB used on the target, because hardlinked files are stored once.

The temporary share and its firewall rule were removed the next day. Leaving a "temporary" export in place is how a read-only path becomes a permanent, forgotten one.

---

## Part 4: The cut-over, and proving nothing changed

A copy that "finished without errors" isn't a verified copy. The cut-over had its own checks, each with a number attached:

1. **Stop the writers.** Lidarr, qBittorrent and Navidrome stopped so nothing changes mid-check.
2. **Final sync.** Exit 0. Only one folder's timestamp had changed since the bulk copy.
3. **Checksum every file on both sides.** sha256 of all 6,632 files: **ALL MATCH**.
4. **Hardlinks preserved.** 382 hardlinked files on the source, 382 on the target.
5. **Switch the clients.** pve-nas serves `/mnt/disk1/music` over NFS (read-write, `all_squash` to the media uid, the same trick as note 08). The ThinkCentre's mount points at pve-nas; the desktop mounts it read-write and read-only.
6. **Freeze the old drive.** The WD is remounted read-only. It is now the rollback copy, not a live one.
7. **Restart and check the apps.** Navidrome plays; Lidarr's health check is clean. Four torrents whose folders had been renamed in the library were removed from the client with files kept.

### The library health-check as a regression test

The music pipeline has its own health-check tool (a separate project). Run against the new disk, it reported 0 added, 0 removed, 0 modified, 0 hardlink changes, and every file "replaced" — same names and sizes, new inode numbers. That's exactly what a correct move looks like: a tool that compares by inode sees every file as new, while content and structure are identical. The pre-existing findings count didn't change either, so the move introduced no new issues.

### Generalisable lesson

Write down what "correct" looks like *before* you check. "Every file replaced" would look alarming without the prediction; with it, it's confirmation. The same applies to the counts: 6,632 files, 382 hardlinks — numbers you can compare, not "looks fine".

---

## Part 5: The trial week and the rollback path

The new setup is on probation until ~18 December:

- The WD stays **frozen read-only**.
- The desktop's firewall still allows NFS from the ThinkCentre, deliberately, so that if anything goes wrong the desktop can serve the WD again and the containers just remount.
- Nothing else touches the disk, the NFS exports or the media containers during the week. Other lab work (note 14) was scheduled around it.

Only after the trial week does the WD become the nightly snapshot store (hardlinked snapshots, so unchanged files cost nothing), and only then is there a restore drill.

### Honest status of the risk

Since 11 December there are two copies of everything that existed at cut-over: live on the 8TB, frozen on the WD. Anything added *after* the cut-over exists only on the 8TB until nightly snapshots start. Neither copy is off-site. That's written down, not hidden.

---

## What's running now

- IronWolf 8TB in pve-nas at `/mnt/disk1`, ext4, ~4% used, SMART healthy.
- pve-nas is the NFS server for the library; the ThinkCentre's media containers and the desktop are clients.
- The WD is frozen read-only as the rollback copy.

## Still to do

- Finish the trial week, then turn the WD into the snapshot store and run a restore drill.
- Move the media containers onto pve-nas and replace NFS with bind mounts (note 14).
- Off-site backup — budget-gated.

## Skills exercised

Disk burn-in and SMART interpretation · stable device naming · ext4 tuning for data disks · rsync with hardlink preservation · checksum-based verification of a migration · designing and keeping a rollback path · stating predictions before checking
