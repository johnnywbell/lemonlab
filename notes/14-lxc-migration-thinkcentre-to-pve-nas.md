# LemonLab: Migrating LXCs Between Two Non-Clustered Proxmox Nodes

*10 and 12 December. Seven containers moved from the ThinkCentre to pve-nas with one to two minutes of downtime each, using backup-and-restore rather than Proxmox's built-in migration (which needs a cluster). The method was rehearsed on a disposable copy first, every move kept a rollback path, and the order was chosen around what would hurt most if it went wrong.*

---

## Where we started

Two Proxmox nodes on the same switch, **not clustered**: the ThinkCentre running all twelve containers, and pve-nas (note 12) running nothing. The goal is to move every service onto pve-nas and free the ThinkCentre for a Security Onion detection lab.

By 12 December: seven containers on pve-nas (Uptime Kuma, Homepage, Prometheus, Grafana, Ansible, qbt-exporter, FlareSolverr). Pi-hole and the media stack are still on the ThinkCentre, deliberately (Part 5).

---

## Part 1: Why not cluster the nodes?

Proxmox's live and offline migration (`pct migrate`) needs both nodes in one cluster. Clustering two nodes brings its own problems:

- **Quorum.** A two-node cluster loses quorum when either node goes down, and without quorum the surviving node won't start or change guests. Fixing that means a third vote (a QDevice) or overriding expected votes — more moving parts for a lab that wants to *retire* one node, not run two forever.
- **Corosync wants a reliable, low-latency link** and ideally a dedicated one.
- **It's not easily reversible.** Removing a node from a cluster cleanly is its own procedure.

The alternative uses the tools already trusted every night: **vzdump** (which already backs up every container) and **pct restore**. Slower, with downtime, but every step is understood and reversible.

---

## Part 2: Rehearsal on something disposable

Before touching a real service, the method was proved on a throwaway copy:

1. Copy last night's backup of the Homepage container from the ThinkCentre to pve-nas.
2. `pct restore 902 <dump> --storage local-lvm --unique` — a **new ID**, and `--unique` to generate a **new MAC address**.
3. **Before starting it**, disconnect its network: `pct set 902 --net0 '…,link_down=1'` (net0 must be given in full).
4. Start it, check the service runs and its config files are byte-identical (sha256) to the live container's.
5. Destroy it.

### Why the MAC and link-down steps matter

A restored container is a clone: same MAC, same IP config. Starting it while the original runs means two machines answering for one address — ARP confusion, flapping connections, possibly the router's DHCP reservation handing the address to the wrong one. The rehearsal had to be invisible to the network, so it got a new MAC and no link at all.

The rehearsal passed: the container started, the service answered on localhost, and all seven config files matched. (Its systemd sat at "starting" — waiting for a network it didn't have, which is expected with the link down.)

### Generalisable lesson

Rehearse the *mechanism* on something whose failure costs nothing, but make sure the rehearsal can't affect the real thing. Here that meant thinking about layer 2 before pressing start.

---

## Part 3: The real moves — one container at a time

For each container:

1. **ThinkCentre:** shut it down, take a fresh `vzdump` in stop mode (consistent, because nothing is writing).
2. **ThinkCentre:** set the original to `onboot 0`, tag it `moved-to-pve-nas`, and add `link_down=1` to its network. Now it can't come back by accident — not on reboot, not on a mistaken start.
3. **pve-nas:** copy the dump across and compare **sha256 on both ends**.
4. **pve-nas:** `pct restore <id>` with the **same ID and same MAC** this time (no `--unique`), start it, and check the service from another machine.

Keeping the MAC is what makes the move invisible to the rest of the network: the router's DHCP reservation still matches, the IP stays the same, and Prometheus targets, Homepage widgets and the Ansible inventory (all by IP) need no changes.

### Copying between nodes without giving either one keys to the other

Neither node had SSH keys for the other, and adding permanent cross-node root keys just for a migration is a lot of trust. Instead: SSH from the desktop to pve-nas **with agent forwarding**, and pull from the ThinkCentre from there. The data goes ThinkCentre → switch → pve-nas, not through the WiFi desktop; the desktop only lends its key for the session. The copy is rate-limited (`scp -l`) so it can't saturate the link.

### Results

| Date | Containers | Downtime each |
|---|---|---|
| 10 Dec | Uptime Kuma, Homepage, Prometheus, Grafana, Ansible | 1.5–2 min |
| 12 Dec | qbt-exporter, FlareSolverr | 1.5–2 min |

Checks were service-specific, not just "it's running": Prometheus serving its targets, the qBittorrent exporter returning the same metric count as before, FlareSolverr completing a real test request, Jackett answering, and Prowlarr (still on the ThinkCentre) reaching FlareSolverr across nodes.

### Rollback, per container

`pct stop` on pve-nas, then on the ThinkCentre remove `link_down=1` and start the original. The originals stay stopped for a week after each move before deletion.

---

## Part 4: Things the method doesn't carry

- **Snapshots.** vzdump backs up the current state, not snapshot history. One container had a "before upgrade" snapshot that only survives on the original until it's deleted.
- **Per-guest firewall rules** live in `/etc/pve/firewall/<id>.fw`, outside the backup. Checked before moving: none existed.
- **Anything on the host itself.** The migration moves containers. Note 16 covers the monitoring exporter that turned out to be installed on the ThinkCentre *host*, which no container move would ever catch.

---

## Part 5: The order, and what's deliberately waiting

- **Pi-hole moves last.** It's the house's only DNS resolver. A failed restore mid-migration would take name resolution down for every device. It also waits until after pve-nas's first full upgrade and reboot, so that reboot doesn't take DNS with it.
- **The media stack waits for the library's trial week** (note 13). Lidarr, qBittorrent and Navidrome use the library mount. Changing the containers *and* the storage at once would make any failure ambiguous. One change at a time.
- **qbt-exporter and FlareSolverr went early** (12 Dec) because neither touches the library or NFS. **Prowlarr was held back** even though it doesn't either: Lidarr's searches go through it, so a Prowlarr problem during the trial week would look like a library problem.

### Generalisable lesson

Order migrations by blast radius and by how *diagnosable* a failure would be, not by convenience. "Could I tell what broke?" is as important a question as "what breaks?".

---

## What's running now

- **pve-nas:** Uptime Kuma, Homepage, Prometheus, Grafana, Ansible, qbt-exporter, FlareSolverr.
- **ThinkCentre:** Pi-hole, Prowlarr, Lidarr, qBittorrent, Navidrome, plus the stopped, network-disconnected originals of the moved containers.

## Still to do

- Delete the originals a week after each move.
- After the trial week: move the media stack, replacing NFS with bind mounts from the local disk (which also enables hardlinking new downloads into other media libraries); reproduce the uid mapping, Navidrome's read-only mount and the VPN kill switches exactly.
- Pi-hole, last.

## Skills exercised

Proxmox backup/restore as a migration tool · reasoning about cluster quorum · layer-2 safety (MAC/IP clones) · SSH agent forwarding instead of standing trust · checksum-verified transfers · rollback design · ordering changes by blast radius and diagnosability
