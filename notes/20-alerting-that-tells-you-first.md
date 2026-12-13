# LemonLab: Alerting — From Dashboards Nobody Watches to a Message on the Phone

*13 December. The lab had good metrics and a decent dashboard, but nothing acted on them: a failing disk would only be noticed by someone happening to open Grafana. This session added Alertmanager, a baseline-first set of alert rules, a backup-age metric that didn't exist before, alerts that name a drive by model and serial instead of a kernel letter, and an alert that fires when a disk disappears rather than when it reports something bad. Every rule was unit-tested before being trusted.*

---

## Where we started

Prometheus scraped both Proxmox nodes, the containers, and SMART data from the drives (note 16). Uptime Kuma checked whether each service's web page answered and posted to Discord.

Two gaps:

- **Nothing watched the metrics.** Reallocated sectors, a filling disk or a missed backup would all sit quietly in Prometheus.
- **Prometheus was already configured to send alerts** to `localhost:9093`, straight from Debian's sample config, with no rules loaded and nothing listening on that port. It looked half set up; in practice it did nothing.

---

## Part 1: Alertmanager next to Prometheus

Installed Debian's `prometheus-alertmanager` in the Prometheus container, where the sample config already pointed. Alertmanager adds:

- **Routing and notification:** to Discord, in a channel of its own, separate from Uptime Kuma's, so infrastructure alerts don't drown in up/down noise.
- **Grouping:** one reboot doesn't produce ten messages.
- **Repeat intervals:** critical alerts every 4 h until fixed, warnings every 12 h.
- **Silences:** for planned work such as container moves and node reboots.
- **Clustering switched off:** there is one instance, so there's no reason to open its gossip port.

### Keeping the webhook out of everything

A Discord webhook URL is a credential: anyone holding it can post to the channel. So:

- The config uses `webhook_url_file:` pointing at a file readable only by root and the service's group. The URL is never in the config, which means the config can be kept in version control.
- The URL was entered on the server with `read -s` in the owner's own terminal, so it never appeared on screen, in shell history, or in the AI-assisted session that built everything else.
- It was checked afterwards by **shape** (a regex for Discord's webhook format) and permissions, not by printing it.

### A small, instructive mistake

The first start failed: `unexpected single`. The options line in `/etc/default/prometheus-alertmanager` had a trailing `# comment`. That file is read by systemd as an `EnvironmentFile`, which does **not** support trailing comments, so the comment text became part of the command-line arguments. Moving the comment onto its own line fixed it. The new "failed systemd unit" alert then caught the failed start and resolved itself, which was an unplanned first test.

### Generalisable lesson

Secrets belong in a file referenced by the config, not in the config. Then the config can be reviewed, versioned and shared, and the secret has exactly one place to rotate.

---

## Part 2: Rules written against a baseline

Before writing any rule, every metric it would use was queried, and every condition was checked against the current state. A new alert that fires on day one trains you to ignore it.

The baseline caught three things:

- **Eight "failed" systemd units already existed:** `openipmi` (no IPMI hardware) and `nvmf-autoconnect` (no NVMe-over-Fabrics), pulled in by the metrics collectors package and failing harmlessly everywhere. The failed-unit rule excludes exactly those two, so it only fires on new failures.
- **Several containers were stopped on purpose:** the originals kept on the old node for rollback (note 14). A plain "container down" rule would fire for all of them. Joining against Proxmox's `onboot` flag means the rule only covers containers that are *meant* to run:

  ```promql
  pve_up{id=~"lxc/.*"} == 0 and on(id, instance) pve_onboot_status == 1
  ```

- **One container's disk was at 81 %.** That's below the 85 % warning, but worth a look. Prometheus's own history showed it flat for two weeks, so nothing was leaking: it was a web dashboard built from source on a 4 GB disk. It was resized online to 8 GB ahead of the next update, which would need room for the old and new builds side by side.

The rule set, in four groups:

| Group | Fires when |
|---|---|
| Disks | SMART overall health fails; any pending or uncorrectable sectors (critical); reallocated sectors (warning); a drive over 50 °C for 15 min; SMART data more than 2 h old; the USB backup disk missing (Part 4) |
| Storage | any real filesystem over 85 % / 95 %; any Proxmox storage pool over 85 % (a full thin pool corrupts container disks) |
| Availability | a node down; an onboot container stopped; a scrape target down; the NFS server on the NAS down; a new failed systemd unit |
| Backups | see Part 3 |

### Generalisable lesson

Measure the current state before alerting on it. Every alert should mean "something changed", never "this has always been like this".

---

## Part 3: Alerting on missed backups needed a metric that didn't exist

Neither Proxmox nor its exporter reports "when did this container last get backed up". The nightly backup job could fail silently for a week.

### A textfile collector

node-exporter can publish any metric written as text into a folder it watches; the SMART data already arrives this way. So a short script on each node, run every 15 minutes by a systemd timer, writes:

```
vzdump_last_archive_timestamp_seconds{storage="local",type="lxc",vmid="101"} 1797…
vzdump_last_archive_size_bytes{…} 886…
vzdump_pulled_newest_archive_timestamp_seconds{dir="…"} 1797…     # old node only
vzdump_metrics_last_run_timestamp_seconds 1797…
```

Design choices:

- **It loops over the guests that exist now** (`pct list`, `qm list`), not over the archives on disk. Old archives of a deleted container are kept until pruning, sometimes for a month, and would otherwise trigger "no new backup" alerts for a container nobody misses. A guest with no archive at all reports `0`, so "never backed up" shows up too.
- **It reads only.** It finds the newest finished archive (skipping `.log`, `.notes` and in-progress `.tmp` files) and writes its result atomically: temp file, then `mv`, so the exporter never reads half a file.
- **It covers the off-node copy too.** The old node pulls the NAS's backups every night (note 17). That copy keeps the original file times, so its freshness can be measured the same way.
- **It watches itself:** one alert if the script stops updating, another if a node's metrics disappear entirely.

Thresholds follow the schedule. Backups run nightly, so the newest is up to ~24 h old just before the next run. The alert fires past **26 h**. The pull runs two hours after the backup, so its threshold is **28 h**.

### Unit-testing the rules, and a bug in the test

`promtool test rules` replays made-up time series through the real rule file and checks which alerts fire, with which labels and text. The first test said `BackupMissing` never fired at 27 h. The expression was right: evaluated on its own, it returned 97,200 s, comfortably over the 93,600 s threshold.

The test data was the problem. I had written one sample every 15 minutes, and Prometheus only looks back **5 minutes** for a sample. For ten minutes of every fifteen the series didn't exist, so the alert's 30-minute `for:` timer kept restarting. Real data arrives every 15 seconds, so this could never happen in production. With one sample a minute, the tests passed: silent at 26 h 20 m, firing at 27 h, and the same pattern for the pulled copy.

### Generalisable lesson

If the thing you need to alert on has no metric, make one. The textfile collector turns any script into a metric. And test the rules: a rule that can't fire is worse than no rule, because it looks like coverage.

---

## Part 4: Name the drive, and notice when it vanishes

### `sdX` is not an identity

Disk alerts arrive labelled `/dev/sda`, but drive letters can swap between boots (note 13). An alert saying "sda is failing" is ambiguous at the exact moment you need precision. The SMART collector publishes a separate info series per drive with its model, family and serial number. Joining on it puts those into the alert:

```promql
(smartmon_current_pending_sector_raw_value > 0)
  * on(instance, disk) group_left(type, model_family, device_model, serial_number) smartmon_device_info
or on(instance, disk)
(smartmon_current_pending_sector_raw_value > 0)
```

The second half matters. A plain join **drops** any series without a partner, so if the info series were ever missing, the disk alert would silently disappear: the worst possible failure for a disk alert. `or on(instance, disk)` adds back the bare alert for any drive the join didn't match.

The summary template then chooses the best name available: the model if there is one, otherwise the drive type (an NVMe drive reported no model, only a serial), otherwise "model unknown". Three unit-test cases covered each path before it went live.

### The backup disk on another machine

The music library's backup disk is a USB drive on the desktop, so the desktop was added as a scrape target. All the SMART rules above applied to it at once, with no new rules, because none of them names a host.

That exposed a gap in the whole approach: **rules fire on series that exist.** If the USB drive is unplugged, or its enclosure loses power, the SMART collector simply stops listing it. There's no bad value, just no value, and nothing fires. So one rule alerts on absence:

```promql
up{instance="<desktop>:9100"} == 1
  unless on(instance) smartmon_device_info{instance="<desktop>:9100", model_family="Western Digital Blue (CMR)"}
```

"The desktop answers, but the drive is gone", held for 20 minutes to cover the collector's 15-minute cycle. When the whole desktop is off, `up` is 0, so this stays quiet and the target-down alert covers it instead. Tested both ways.

### Generalisable lesson

Ask what each alert does when its data disappears. Joins drop series, and absent data never crosses a threshold. The failures that matter most, such as a dead disk or a disconnected drive, are often the ones that produce *no* data rather than bad data.

---

## Part 5: Who watches the watchers?

Uptime Kuma and Alertmanager overlap, so the question was whether one replaces the other. It doesn't:

- **Uptime Kuma asks "does the service answer?"** It catches an application that has hung inside a running container, which Proxmox still reports as fine.
- **Alertmanager asks "what do the machines report?"** It catches disks, space, backups, and stopped containers, none of which shows up in a web check until it's too late.

So both stay, in separate channels, and each watches the other. Uptime Kuma now checks Alertmanager's health endpoint (it already checked Prometheus) and the NAS's Proxmox UI. Alertmanager's "container stopped" rule covers Uptime Kuma's container.

The honest remaining gap: **both run on the NAS.** If that one machine loses power, every alert source goes down at once and nothing reports it. Closing that needs something outside the box, such as a dead man's switch service that raises an alarm when Alertmanager stops checking in, or a small monitor on separate hardware. It's on the backlog, recorded as a known gap rather than hidden.

---

## What's running now

- Alertmanager beside Prometheus; Discord channel of its own; webhook in a protected file; repeat 4 h / 12 h.
- 19 alert rules in four groups, all unit-tested with `promtool`, config and rules kept in version control.
- A backup-age textfile collector on both nodes, covering the old node's pulled copy of the NAS backups.
- SMART alerts that name drives by model and serial, with a fallback so they can't vanish.
- An absence alert for the USB backup disk, and free-space alerts for it: node-exporter's default `/mnt` exclusion (note 16) was narrowed on the desktop to skip only the music NFS mounts, so the existing 85 %/95 % filesystem rules picked the disk up with no new rule.
- Grafana rows for firing alerts, backup age per container and the backup disk's health; dashboard tiles showing firing alerts and the oldest backup.
- Uptime Kuma watching Alertmanager, Prometheus and both nodes' web UIs.

## Still to do

- A check from outside the NAS (dead man's switch) so a whole-host outage is reported.
- Silences as a standard step before planned maintenance: container moves and the NAS's first kernel upgrade.

## Skills exercised

Alertmanager routing, grouping, inhibition and silences · secrets by file reference · reading systemd `EnvironmentFile` semantics from an error · baseline-first alert design · PromQL joins (`group_left`, `or on()`, `unless on()`) and their failure modes · node-exporter textfile collectors · systemd timers · rule unit testing with `promtool test rules` and Prometheus's lookback window · absence-based alerting · layered monitoring (service checks vs. host metrics)
