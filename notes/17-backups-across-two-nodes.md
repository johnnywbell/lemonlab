# LemonLab: Backups Across Two Nodes — Pull, Don't Push

*10 December, alongside the first container moves. A second Proxmox node needed its container backups to leave the machine every night. The design has the old node **pull** from the new one with a key that can only read one directory, so a compromised pve-nas can't touch its own off-box backups. This note also records, plainly, what is and isn't covered.*

---

## Where we started

The ThinkCentre had a mature backup setup (note 01's era, restore tested since): nightly vzdump of every container at 21:00 to a 500GB USB disk, zstd, retention 3 daily / 2 weekly / 1 monthly.

pve-nas had nothing. As containers moved onto it (note 14), their backups would otherwise either stop, or sit on the same SSD as the containers themselves — which protects against a bad upgrade but not against the SSD dying.

---

## Part 1: The pve-nas job

A vzdump job on pve-nas: nightly at 21:30 (offset from the ThinkCentre's 21:00 so they never compete), **all containers** (`all 1` rather than a list of IDs, so anything moved or created later is covered automatically), snapshot mode, zstd, same retention as the ThinkCentre, writing to the node's local storage.

On its own that's a same-disk backup. Step two gets it off the box.

---

## Part 2: Push or pull?

Two ways to get pve-nas's dumps onto the ThinkCentre's backup disk:

- **Push:** pve-nas copies to the ThinkCentre. pve-nas then holds credentials that can write to the backup store. If pve-nas is compromised (or a script on it goes wrong), the attacker or the bug can also overwrite or delete the backups — the classic ransomware pattern.
- **Pull:** the ThinkCentre fetches from pve-nas. pve-nas holds **no** credentials for the backup host at all.

Pull won. The backup store should be the more trusted side, reaching out, never reached into.

---

## Part 3: A key that can only read one directory

The ThinkCentre got a dedicated SSH key just for this job. On pve-nas, its entry in `authorized_keys` is locked down with options:

```
from="192.168.x.100",restrict,command="/usr/bin/rrsync -ro /var/lib/vz/dump/" ssh-ed25519 AAAA… proxmox-pull-pve-nas-dumps
```

- `from=` — only accepted from the ThinkCentre's address.
- `command="rrsync -ro …"` — whatever the client asks to run, the server runs `rrsync` instead: rsync's restricted wrapper, **read-only**, confined to the dump directory. No shell, no other paths, no writes.
- `restrict` — no port forwarding, no agent forwarding, no PTY.

If the key leaked, the worst anyone could do with it is read container backups, from one IP.

### The pull job

A small script on the ThinkCentre, run from `/etc/cron.d` at 23:30 (two hours after the job starts, so dumps are finished), rsyncs new dumps into a `pve-nas/` folder on the backup disk and keeps 14 days. It never deletes a file just because pve-nas deleted it, so pve-nas's own retention pruning can't propagate into the off-box copy.

### Verified end to end

Tested by hand on one container, then the first scheduled run (21:30 job + 23:30 pull) was checked the next day: all five containers' dumps present and complete. Restores are tested too: note 14's rehearsal restored one of the ThinkCentre's nightly dumps onto pve-nas.

### Generalisable lesson

`authorized_keys` options turn an SSH key from "a login" into "a capability". `from=`, `command=` and `restrict` together are often enough to make an automated key safe to exist.

---

## Part 4: What's covered, and what honestly isn't

| Data | Copies | Notes |
|---|---|---|
| Containers on the ThinkCentre | host + USB disk | nightly, restore-tested |
| Containers on pve-nas | pve-nas SSD + ThinkCentre USB disk | nightly, pulled |
| Music library | 8TB live + frozen copy on the old drive | nightly snapshots start after the trial week (note 13) |
| Anything | **off-site** | **none yet** — budget-gated |

None of this survives a fire or theft that takes the house's machines together. Off-site backup is a known, written-down gap. The candidate (an object-storage service) is affordable but not free at the library's size, and the media is re-acquirable, so it's sequenced after on-site redundancy. Irreplaceable data (photos, documents) is the reason the lab won't host those services until off-site exists (planned: Immich, Paperless).

---

## Part 5: The ThinkCentre problem this creates

The backup disk, the 21:00 job and the 23:30 pull all live on the ThinkCentre — the box that's meant to be wiped for a security lab. So "migrate everything off the ThinkCentre" now includes "design where backups live next". Likely shape: the USB disk moves to pve-nas for local dumps, plus a separate machine or off-site target for the copy that must not live on the same box. That design happens after the library's trial week, not during it.

---

## What's running now

- pve-nas: nightly vzdump of all containers at 21:30.
- ThinkCentre: nightly vzdump at 21:00, and a restricted read-only pull of pve-nas's dumps at 23:30, kept 14 days.

## Still to do

- Backup design for after the ThinkCentre is retired.
- Monitor the backup disk's fill level (hidden by the node-exporter `/mnt` default — note 16) and alert on a missed backup.
- Off-site.

## Skills exercised

vzdump job design · push vs pull threat modelling · SSH `authorized_keys` restrictions with `rrsync` · retention that doesn't propagate deletions · honest coverage statements
