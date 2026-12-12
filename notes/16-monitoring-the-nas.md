# LemonLab: Monitoring the NAS — A Misplaced Exporter, a Hidden Mount, and a Dashboard as Code

*12 December. Bringing pve-nas properly into the monitoring stack exposed three things: the Proxmox exporter was still running on the ThinkCentre's host (so pve-nas's metrics took a round trip through the box being retired), the new node had no host-level metrics at all, and Debian's packaged node-exporter silently hides anything mounted under `/mnt` — including the library disk. All three were fixed, and pve-nas got its own Grafana dashboard, built from a script.*

---

## Where we started

Prometheus and Grafana had moved to pve-nas with the rest of the monitoring containers (note 14). Prometheus scraped both nodes' Proxmox metrics through prometheus-pve-exporter. It looked complete. It wasn't.

---

## Part 1: The exporter that no container migration would ever move

The pve-exporter was installed in August directly on the ThinkCentre **host** (a Python virtualenv and a systemd unit), not in a container. So after the migration the data path for pve-nas's own metrics was:

```
Prometheus (container on pve-nas)
  → pve-exporter (ThinkCentre host)
      → pve-nas API          ← pve-nas's numbers
      → ThinkCentre API      ← ThinkCentre's numbers
  ← back to Prometheus on pve-nas
```

Consequences: if the ThinkCentre went down, Prometheus lost *both* nodes' Proxmox metrics, and the monitoring for the new node depended on the box meant to be wiped.

### The move

- Installed the same exporter version in a virtualenv **inside the Prometheus container**. Debian has no package for it, and matching the version avoids changing two things at once.
- Runs as the unprivileged `prometheus` user, with systemd hardening (`NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`). The old one ran as root.
- Listens on **`127.0.0.1` only.** Prometheus is in the same container, so the exporter (and the API tokens in its config) needn't be reachable from the LAN at all.
- Config copied host-to-container in a pipe over SSH, never displayed; file mode 640, readable only by the service's group.
- Tested before switching: same number of series per node as the old exporter.
- Switched Prometheus's `pve` job to `127.0.0.1:9221`, validated with `promtool check config`, reloaded, and confirmed both targets `up` on a scrape after the change. The `instance` labels didn't change, so existing Grafana dashboards kept working.
- Only then removed the old exporter from the ThinkCentre (service, unit, virtualenv, and its config shredded).

### Generalisable lesson

A migration plan built around containers will miss everything installed on the host. Before retiring a host, list what *listens* on it (`ss -ltnp`), what's *scheduled* on it (cron, timers) and what's *mounted* on it. Running that check on the ThinkCentre afterwards also turned up Tailscale and the backup pull job.

---

## Part 2: pve-nas had no host metrics at all

Prometheus's `node` job listed the ThinkCentre and several containers, but never pve-nas. No CPU, RAM or disk metrics for the machine holding the library.

Installed Debian's `prometheus-node-exporter` plus `prometheus-node-exporter-collectors` (matching the ThinkCentre) and added the target. The collectors package adds textfile collectors that run on timers, including **SMART** via `smartctl`, so drive health became a metric.

### The `/mnt` trap

After installing, the root filesystem appeared in the metrics but `/mnt/disk1` — the 8TB, the main reason for monitoring this box — did not. The exporter could see the mount (it was in its `/proc/<pid>/mounts`), so it wasn't a namespace or permissions problem.

The cause was in `--help`: Debian builds node-exporter with a default mount-point exclusion of

```
^/(dev|proc|run|sys|mnt|media|var/lib/docker/.+|var/lib/containers/storage/.+)($|/)
```

`mnt` and `media` are excluded by default, presumably to avoid reporting removable media. For a NAS whose data disk lives under `/mnt`, that hides the most important filesystem.

Fix: set the same regex minus `mnt` in `/etc/default/prometheus-node-exporter`, restart, and the disk appeared. The ThinkCentre has the same default, which means its backup disk's fill level has never been monitored either — noted for the backup redesign.

### Generalisable lesson

When a metric is missing, check whether the collector *chose* to drop it before assuming it can't see it. Distribution packages often change upstream defaults.

---

## Part 3: A dashboard for the library server, generated rather than clicked

The existing "Node Exporter Full" dashboard could already show pve-nas, but nothing put the things that matter for this box on one page. So a dedicated dashboard:

- **Library disk:** fill gauge, free space, fill over time, throughput, and NFS requests per second (which shows clients using the library in real time).
- **SMART:** overall health per drive, temperature, and the four early-warning counters for the IronWolf (reallocated, pending, uncorrectable, CRC). All should be 0, and any non-zero value turns red.
- **Host:** uptime, CPU, RAM, container storage pool, boot/backup disk, containers running.
- **Containers:** CPU and memory per container, by name.

### Matching drives by model, not by `sdX`

The drive letters swap between boots (note 13). A panel built on `device="sda"` would silently start showing the wrong disk after a reboot. Instead, disk I/O series are joined to the SMART info metric, which carries the drive's model family:

```promql
rate(node_disk_read_bytes_total{device=~"sd[a-z]"}[5m])
  * on(instance, device) group_left(model_family)
    label_replace(smartmon_device_info, "device", "$1", "disk", "/dev/(.*)")
```

The legend then says "Seagate IronWolf read" whatever letter the kernel picked today.

### As code

The dashboard JSON is generated by a small Python script, every query was checked against Prometheus before deploying (26 queries, all returning data), and Grafana loads it through **file provisioning** rather than a manual import. The dashboard survives a Grafana rebuild, can be regenerated after changes, and UI edits are still allowed for experiments.

---

## What's running now

- pve-exporter inside the Prometheus container, localhost-only, unprivileged, with read-only tokens (note 15).
- node-exporter on pve-nas with the `/mnt` fix and SMART collectors.
- A provisioned "pve-nas — library server" dashboard.

## Still to do

- Alertmanager. There is finally something worth alerting on: SMART counters, disk fill, failed backups, containers down.
- Apply the `/mnt` fix on the ThinkCentre so its backup disk is visible (or retire that disk with the host).

## Skills exercised

Prometheus scrape configuration and relabelling · moving a service without a metrics gap · systemd service hardening · least-exposure network binding · debugging a missing metric from the collector's defaults · PromQL joins with `label_replace` and `group_left` · Grafana file provisioning · dashboards as generated code
