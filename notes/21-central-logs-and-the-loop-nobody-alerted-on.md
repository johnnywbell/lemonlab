# LemonLab: Central Logs, and the Runaway Loop Nobody Alerted On

*14–15 December. Every machine kept its own logs and nobody read them. This session put them in one searchable place (Loki, fed by the systemd journal of every host and container), added alerts on log patterns that metrics can't see, and tested each alert for real. Along the way: a package shipped with defaults that would have lost every log on reboot, and a dashboard showed a container pinned at 100 % CPU for two days. Nothing had alerted on it, and the cause was a mistake from the previous session.*

---

## Where we started

Metrics and alerting were in place (note 20): Prometheus, Alertmanager to Discord, Uptime Kuma. But logs lived in a dozen separate journals. When an alert said "container stopped", finding out *why* meant SSHing in and running `journalctl`, if the container still existed.

Metrics say **that** something is wrong (disk 81 % full, container down). Logs say **what happened** ("Failed password for root from …", "Out of memory: Killed process 1234"). The lab had the first and not the second.

---

## Part 1: The shape — one collector, small senders

```
each host + container                        logs container
systemd-journal-upload  ── HTTP ──▶  systemd-journal-remote  →  journal files
                                     Alloy (reads them, adds labels)  →  Loki (30 days)
                                                                          ▲        │
                                                      Grafana (search) ───┘        └─▶ Alertmanager
```

The usual design runs a collector agent (Grafana Alloy, formerly Promtail) on every machine. That's about 100 MB of RAM each, across a dozen machines, and some containers only have 512 MB. Instead:

- **Senders are `systemd-journal-upload`**, part of systemd, a few MB each. It records how far it has sent, so if the collector is down the sender catches up later without losing anything.
- **One Alloy**, on the logs container, reads what arrives and ships it to Loki.
- **Few labels on purpose:** `host`, `unit` and `level`. Loki indexes labels, not text, and many label values make it slow. Everything else is searched as text.

Each sender starts **from now**, not from its whole history. The upload tool keeps a state file with its position in the journal, and writing the current position into that file before first start meant the old node didn't push nearly 1 GB of old logs across the network.

### Package defaults worth reading

The Loki package's default config was fine for a quick try and wrong for keeping anything:

- data stored in **`/tmp`**, which is wiped on reboot;
- log level `debug`;
- **anonymous usage statistics sent to the vendor**, on by default.

All three were changed before any real data arrived: data in `/var/lib/loki`, 30-day retention with the compactor deleting old data, level `warn`, statistics off. Alloy's default listen address (localhost only) was widened so Prometheus can scrape its metrics.

### Plain HTTP, written down as such

The senders use HTTP, not HTTPS, on the LAN. That's the same trust level Prometheus already scrapes at, and there's no internal certificate authority yet (that's its own backlog item). It's recorded as a known limit, not left implicit.

---

## Part 2: Alerts on log patterns, baseline first

Disk space, stopped containers and backups were already metric alerts. Log alerts were kept to things only logs can show:

| Alert | Fires on | Severity |
|---|---|---|
| SshLoginFailures | > 5 failed SSH logins on one host in 10 min | warning |
| ProxmoxLoginFailures | > 3 failed Proxmox web/API logins in 10 min | warning |
| OomKill | any process killed for lack of memory | warning |
| DiskIoErrors | kernel I/O or filesystem errors on either node | critical |

Before setting thresholds, the same patterns were counted over **30 days of every machine's own journal**: at most 3 suspicious SSH disconnects a month on any host, 6 failed Proxmox logins in a month on one node, and no OOM kills or disk errors at all. The thresholds sit well above normal and well below an attack or a failing disk.

One detail from the baseline: **password SSH is disabled everywhere, so "Failed password" can never appear.** A rule that only looked for it would never fire. The real signs with key-only SSH are "Invalid user" and connections closed during authentication, so the rule matches those.

### Testing each alert for real

Each alert was triggered once, as close to the real thing as safely possible:

- **SSH:** seven logins to the logs container as a user that doesn't exist.
- **Proxmox:** four logins to the NAS's API with a made-up user and a wrong password.
- **Out of memory:** a throwaway process given a 50 MB limit through `systemd-run`, which then tried to allocate 200 MB. Only that process could be killed.
- **Disk errors:** these can't be caused safely, so a clearly labelled test line containing "I/O error" was written to the NAS's kernel log with `logger`.

All four reached Alertmanager and Discord, then resolved.

One surprise: the OOM kill happened **inside a container but was reported under the NAS host.** The kernel does the killing, and kernel messages belong to the host, so container OOMs will always show up under the node's name. The alert text now says so and points to the log line that names the process.

A fifth alert fired unprompted: **BackupMissing, for the new container.** It was right: the container was a few hours old and had never been backed up. That led to a new step in the new-container checklist: take a first backup straight after building.

---

## Part 3: The runaway loop nobody alerted on

While looking at the Proxmox dashboard, the owner noticed one line in "Guests CPU usage" sitting flat at **100 %**. It was the Prometheus container, and the history showed it jumped from 1 % to 100 % on the morning of 13 December and stayed there.

Inside the container, `top` showed a `bash` process with over two hours of CPU time:

```
bash -c until journalctl -u prometheus-alertmanager ... | grep -q "Notify success"; do :; done
```

It was a **watch loop from the alerting session (note 20)**, started over SSH to wait for Alertmanager to confirm a Discord delivery. Three things went wrong together:

1. Alertmanager **never logs that line** at its default level, so the condition could never come true.
2. The loop had **no pause** (`do :; done`), so it ran `journalctl` as fast as one CPU core allowed.
3. When the session gave up and stopped the task, only the **local** SSH connection closed. The remote shell was taken over by the container's PID 1 and kept running, for 2 days and 7 hours.

Prometheus and Alertmanager kept working on what CPU was left, so nothing looked broken, and no alert existed for "a container is using all its CPU".

The fix was to kill the process, then check every host and running container for other leftover loops (there were none). The working rule from now on: every remote wait loop gets a pause and a hard time limit, and after stopping one, check the remote side too.

### Then close the gap that hid it

A new Prometheus rule, **GuestCpuPinned**: a container's CPU averaged over the last hour is above 80 %, and has stayed above that for another hour. The baseline over the past week showed the busiest container in normal use averaged 16 % in any one hour, and most stayed under 5 %, so 80 % sustained isn't normal use.

It was unit-tested with `promtool` before going live, and **the first test was wrong, not the rule.** The test data started the fake container at 99 % from the first sample, so the one-hour average was high immediately and the alert fired an hour early. Real runaways start after a quiet period, and the average has to climb. The test now has two quiet hours, then the loop. It checks that the alert is pending but silent 80 minutes in, fires at two hours, and never fires for a container steady at 50 %.

On live data the new rule went pending straight away for the Prometheus container, whose one-hour average still included the loop, and cleared without sending anything once the average fell.

### Generalisable lesson

Dashboards catch what alerts weren't written for, but only if someone looks. Each time a person spots something no alert caught, turn it into a rule, so the next one doesn't depend on someone happening to look.

---

## Part 4: "Grafana's log is huge" — it wasn't Grafana

The Grafana container's journal was 457 MB, against 16–60 MB for most containers. The obvious guess was that Grafana logs too much.

Counting showed Grafana writes about **7,000 lines a day**, not a lot. The journal was large because it had **never been trimmed**: no size limit, and history back to the container's creation three and a half months earlier. Two changes:

- **Journal capped at 100 MB.** Loki now keeps 30 days centrally, so a large local copy isn't needed. 457 MB down to 77 MB.
- **Grafana's log level from `info` to `warn`.** About 4,000 of the daily lines were routine "request completed" notes. Errors are still logged.

The most frequent error, "Partial data response error … context canceled", was checked before being dismissed. It's the browser abandoning a query, for example when a 10-second refresh starts the next round before the last one finished, so it's harmless.

---

## Part 5: Why there's no firewall yet

A fair question once the logs container existed: shouldn't it be firewalled? The honest position:

- **From the internet** nothing gets in: the router forwards no ports.
- **Inside the house** the LAN is flat. Any device on the WiFi can reach any container's web page and SSH. Protection there is each service's own login (key-only SSH, passwords with TOTP), not the network.

So yes, a firewall is worth doing as defence in depth. It's planned as its own project, because a careless one locks you out of the Proxmox UI and SSH. The plan:

1. Write per-container allowlists ("Loki accepts logs from lab hosts and queries only from Grafana").
2. Run them in log-only mode for days, with the firewall's logs going into Loki.
3. Only then switch to blocking, containers first and hosts last.

VLANs, which keep IoT devices and guests off the lab network entirely, are the larger fix after that.

---

## What's running now

- A logs container (Loki 3.7, Alloy 1.22, `systemd-journal-remote`), 1 GB RAM, about 130 MB used; 30-day retention.
- 11 senders (both nodes and nine containers); the three media containers join after the planned media move.
- A Grafana data source and a "Logs" dashboard: hosts sending, errors per host, SSH and Proxmox logins, free-text search across everything.
- Four log alerts through the existing Alertmanager, each tested once for real.
- Prometheus scraping Loki and Alloy (so the existing target-down alert covers them), and an Uptime Kuma check on Loki.
- A new CPU alert for any container stuck at full load, unit-tested; 20 metric rules in total.
- The Grafana container's journal capped, and its routine logging turned down.
- A written firewall plan for a later session.

## Still to do

- Senders on the three media containers after the media move.
- The firewall project: log-only first, then enforce.
- A check from outside the NAS, since every alert source still runs on it.

## Skills exercised

Loki single-binary configuration and retention · Grafana Alloy pipelines and relabelling · `systemd-journal-upload` / `-remote` and journal cursors · LogQL queries, metric queries and ruler alerts · baseline-first thresholds from 30 days of history · testing alerts with real but harmless events (cgroup-limited OOM, failed logins) · reading package defaults before trusting them · diagnosing a runaway process from a dashboard back to its command line · `promtool` tests that model realistic history · journald size limits · defence-in-depth reasoning for a flat home network
