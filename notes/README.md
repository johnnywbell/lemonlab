# LemonLab session notes

Session-by-session technical writeups of the LemonLab build. Written primarily as personal reference, made public as portfolio evidence.

Each note covers a working session: what was built, what was learned, what went wrong, and the rationale behind non-obvious decisions. Notes are chronological.

## Contents

- **[01-prometheus-grafana-build.md](01-prometheus-grafana-build.md)** — Building the observability stack from scratch. Prometheus and Grafana in separate LXCs, node_exporter across all hosts, pve-exporter for hypervisor metrics via the Proxmox API. Covers the exporter pattern, relabelling rules for indirect exporters, and community dashboard imports.

- **[02-grafana-widget-arr-planning.md](02-grafana-widget-arr-planning.md)** — Integrating Grafana into Homepage as a live widget (a 45-minute detour through Grafana's tiered permission model — service account tokens vs server admin), a Wi-Fi diagnostic session, an honest look at "dashboards for the sake of it," and the initial *arr stack deployment (Prowlarr, Lidarr).

- **[03-media-services-ssh-hardening.md](03-media-services-ssh-hardening.md)** — Wiring the *arr services into Homepage under a new Media group, followed by a full SSH hardening pass across the lab: key-only auth everywhere, password SSH globally disabled, client-side aliases for daily-use convenience.

- **[04-tailscale-termux-cv-lessons.md](04-tailscale-termux-cv-lessons.md)** — Two threads. Technical: Tailscale rollout for off-network access (Proxmox + phone as nodes, tested over mobile data), followed by Termux install and a dedicated phone SSH key so shell access works from anywhere with signal. Meta: a CV-writing sidebar where the first version got flagged for overclaiming and had to be rewritten — that lesson generalises well beyond CV work.

- **[05-github-publishing.md](05-github-publishing.md)** — First real Git use. Publishing this repository. Includes the mental model correction (GitHub isn't just for code), README-as-portfolio thinking, dedicated SSH key for GitHub (separate from lab access), and the mechanics of `git config` through `git push` with explanations of what each step actually does.

- **[06-airvpn-wireguard-qbittorrent.md](06-airvpn-wireguard-qbittorrent.md)** — AirVPN account setup with proper identity compartmentalisation, deploying a qBittorrent LXC with WireGuard tunnel and iptables kill switch, verifying leak safety end-to-end. Includes a real credential leak that got cleanly rotated — and the honest capture of what went wrong and how to prevent it.

- **[07-prowlarr-vpn-indexers.md](07-prowlarr-vpn-indexers.md)** — Routing Prowlarr through its own AirVPN tunnel to bypass UK ISP torrent-site blocks. Diagnosing TLS interception vs Cloudflare bot protection (different errors, different fixes). Discovering AirVPN's Netherlands infrastructure spans multiple netblocks. Understanding why Lidarr's sync test rejects some indexers that work perfectly for keyword searches.

- **[08-nfs-storage-and-end-to-end-pipeline.md](08-nfs-storage-and-end-to-end-pipeline.md)** — NFS from Ubuntu desktop into Proxmox host, bind-mounted into Lidarr and qBittorrent LXCs. Hitting the UID mapping trap for unprivileged LXCs (that most tutorials skip) and fixing with `all_squash` + `anonuid`. Full end-to-end pipeline proven: click missing album in Lidarr, file appears in Strawberry via VPN download and NFS write. Plus the LimeTorrents sync-test workaround discovery — a generalisable pattern for validation-vs-runtime query differences.

- **[09-navidrome-tailscale-and-beets-library-canonicalisation.md](09-navidrome-tailscale-and-beets-library-canonicalisation.md)** — Navidrome for remote streaming from a read-only bind mount, the Proxmox firewall trap, a recurring "SSH freeze" that wasn't, and a DNS audit across every container including Tailscale MagicDNS interactions. Then canonicalising the library with Beets: five configuration mistakes and what each taught, why a perfect rip with embedded MusicBrainz IDs still refused to match, and fixing typos upstream in MusicBrainz rather than working around them locally.

- **[10-beets-move-cover-art-and-bulk-import.md](10-beets-move-cover-art-and-bulk-import.md)** — Confirming hardlinks make cleanup safe, a path-template mistake caught by luck rather than process, then `beet move` for real (289 metadata-only renames, multi-disc sets flattened correctly). Cover-art dead ends, and a 98-album bulk import that first failed because a `while read` loop fed the file to Beets' prompts. The fix, reading the list on a separate file descriptor, applies to any interactive tool driven from a loop.

- **[11-covers-consolidation-lidarr-remote-nas-progress.md](11-covers-consolidation-lidarr-remote-nas-progress.md)** — The fetchart+embedart root cause of the missing covers, and Tailscale on the Proxmox host quietly handing its DNS to every new container. Uptime Kuma monitors with Discord alerts (and why pausing a monitor doesn't test alerting). Consolidating Beets back under one root to make peace with Lidarr, Tailscale subnet routing from the Lidarr container for phone access, the first NAS parts, and diagnosing an ISP physical-layer fault from the modem's own logs.

- **[12-pve-nas-build-and-bring-up.md](12-pve-nas-build-and-bring-up.md)** — The second node: how the build drifted from the September spec, the boot-disk decision that left the library with one copy (and why it was accepted and written down), and bringing the node to fleet parity through the existing Ansible playbooks.

- **[13-8tb-drive-and-library-move.md](13-8tb-drive-and-library-move.md)** — Burning in a single 8TB data disk, deferring SnapRAID honestly, a WiFi-bound bulk copy with hardlinks preserved, and a cut-over proven by checksumming every file — with a trial week and a rollback path kept open.

- **[14-lxc-migration-thinkcentre-to-pve-nas.md](14-lxc-migration-thinkcentre-to-pve-nas.md)** — Moving containers between two non-clustered Proxmox nodes with backup and restore: why not cluster, a layer-2-safe rehearsal, same-MAC restores so nothing else changes, rollback per container, and ordering moves by blast radius and diagnosability.

- **[15-least-privilege-proxmox-api-tokens.md](15-least-privilege-proxmox-api-tokens.md)** — An audit that found "scoped" dashboard tokens with full root rights, how Proxmox privilege separation really works, password-less read-only tokens on every consumer, and proving scope with an allowed *and* a refused request.

- **[16-monitoring-the-nas.md](16-monitoring-the-nas.md)** — An exporter left on the host being retired, Debian's node-exporter hiding everything under `/mnt`, SMART health as metrics, and a provisioned Grafana dashboard that matches drives by model rather than by device letter.

- **[17-backups-across-two-nodes.md](17-backups-across-two-nodes.md)** — Nightly backups for the new node, pulled (not pushed) by the old one with an SSH key that can only read one directory, and a plain statement of what is and isn't covered.

- **[18-remote-access-and-fleet-hygiene.md](18-remote-access-and-fleet-hygiene.md)** — Moving Tailscale off the old host and discovering the LAN's remote route actually lived in a media container; re-enabling Ansible host-key checking safely; why `apt upgrade` is the wrong upgrade for Proxmox.

- **[19-docs-single-source-and-secrets-hygiene.md](19-docs-single-source-and-secrets-hygiene.md)** — Consolidating docs scattered across six places into one source with an Obsidian view, a self-hosted git server for the private half, and a real private key caught before publication — plus the pre-commit guard that now enforces this page's sanitisation rules.

- **[20-alerting-that-tells-you-first.md](20-alerting-that-tells-you-first.md)** — Alertmanager with rules written against a baseline, a backup-age metric built with a textfile collector, unit-tested rules (and a test that was wrong, not the rule), disk alerts that name the drive and can't silently vanish, an alert for a disk that disappears, and why Uptime Kuma stays alongside Alertmanager. Ends with the gap still open: every alert source runs on the same box.

- **[21-central-logs-and-the-loop-nobody-alerted-on.md](21-central-logs-and-the-loop-nobody-alerted-on.md)** — Central logs with Loki fed by each machine's systemd journal (small senders, one collector). Log alerts set from a 30-day baseline and each triggered for real. A watch loop from the previous session that held a container at 100 % CPU for two days with no alert, and the tested rule that now catches it. Ends with why the flat LAN has no firewall yet, and the plan for one.

## Reading order

Chronological (01 → 21) is the intended order — later notes reference concepts and decisions from earlier ones. But each note is standalone enough to read out of order if a specific topic is of interest.

## Sanitisation

Internal network addresses have been redacted. The published versions use generic placeholders (`192.168.x.100`, `192.168.x.101`, etc.) in place of the original internal addresses. The last octet is preserved because it identifies which service is being discussed; the identifying subnet is removed. Similarly, the specific Tailscale IP is replaced with `100.x.x.x` (and the tailnet domain with `tailXXXXXX.ts.net`), VPN provider endpoint IPs are replaced with `213.152.x.x` and `134.19.x.x` (netblock placeholders), the home ISP IP is replaced with `<home-ISP-IP>` (and other ISP addresses with `<ISP-IP>`), and hardware MAC addresses and disk serial numbers are removed. Credentials, tokens, API keys, private keys and TOTP seeds have been removed entirely. Since note 19, a local pre-commit check enforces these rules on every commit.
