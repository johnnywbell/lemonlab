# LemonLab
 
A self-directed infrastructure lab running on Proxmox VE, built to develop and demonstrate the sysadmin, monitoring, and security-conscious operational skills expected of infrastructure and engineering roles.
 
Started 29 August 2026 on a repurposed Lenovo ThinkCentre M710e (Intel i5-7400, 24GB RAM). Since November, a second node, `pve-nas` (i5-14400, 32GB DDR5, 8TB data disk), built for storage and to take over the services. Documented per session in [`notes/`](notes/) for reference and further study. This repository is a portfolio, not based on automation — the lab exists on hardware; this repo is essentially a written guide on the structure and purpose of it.
 
## Stack
 
- **Hypervisor:** Proxmox VE 9.2 on two nodes (not clustered; containers move by backup and restore)
- **Containers:** 12 unprivileged LXCs, mid-migration to the new node
- **Storage:** Seagate IronWolf 8TB serving the music library over NFS
- **DNS filtering:** Pi-hole with StevenBlack blocklist
- **Uptime monitoring:** Uptime Kuma
- **Unified dashboard:** Homepage
- **Observability:** Prometheus + Grafana with node_exporter, pve-exporter (both nodes, read-only tokens) and SMART disk health; dashboards provisioned as code
- **Alerting:** Alertmanager to Discord, with unit-tested rules for disk health, space, availability, missed backups and runaway CPU
- **Central logs:** Loki + Grafana Alloy, fed by every host's systemd journal; 30-day retention; alerts on login failures, OOM kills and disk errors
- **Media services:** Prowlarr, Lidarr, qBittorrent (AirVPN WireGuard + kill switch), Navidrome, FlareSolverr
- **Remote access:** Tailscale mesh VPN with a subnet route to the LAN
- **Backups:** Nightly vzdump on both nodes, ZSTD-compressed, layered retention; the new node's backups are pulled off-box with a key that can only read the dump directory; restores tested

## Practices in place
 
- SSH key-only authentication across every host; password SSH globally disabled
- TOTP MFA on every service that supports it (Proxmox web UI, Pi-hole, Uptime Kuma)
- Network-wide DNS filtering for ads, trackers, telemetry, and known malware/phishing domains
- Least-privilege API access: password-less, privilege-separated read-only tokens (PVEAuditor) for every dashboard and exporter, verified with refused writes
- Credentials managed in a password manager with a consistent naming convention that makes entries easy to search
- Per-session technical documentation covering non-obvious decisions and the rationale behind them
- Pre-commit secret scanning on this repository, enforcing the sanitisation rules in `notes/README.md`

## Scope statement
 
Real and running as of latest update:
 
- Two Proxmox VE nodes, twelve LXCs, all healthy
- NAS with the music library on a burned-in 8TB disk, migration verified by checksum
- Full monitoring stack rendering live metrics
- Nightly automated backups with a tested restore procedure
- Off-network access via Tailscale, proven end-to-end from mobile data
- Alerting to Discord, tested end to end (fired and resolved)
- Central logs, searchable in Grafana, with log alerts each tested once for real

Planned but not yet built:
 
- Media stack onto the NAS with local bind mounts; Jellyfin, Sonarr and Radarr after it
- Retiring the ThinkCentre from services (backup design first) to host a Security Onion lab
- An alert path that doesn't depend on the NAS staying up
- LAN firewall: per-container allowlists, log-only first, then enforced
- VLAN segmentation via pfSense/OPNsense (blocked pending structural Ethernet install)
- Security Onion detection lab (blocked pending network buildout)
- Frigate NVR (blocked pending cameras and VLAN)

Not a production environment. No HA, no on-call rotation, no formal change control, no dedicated secrets management, no audit log retention. The lab exists to develop and demonstrate transferable patterns, not to run business-critical services.
 
## Repository structure
 
```
lemonlab/
├── README.md              This file
├── LICENSE                MIT
├── ansible/               Playbooks and a redacted inventory example
├── notes/                 Session-by-session technical writeups
└── guides/                Standalone how-to guides
```
 
The `notes/` folder contains the detailed writeups. Each note covers a working session: what was built, what was learned, what went wrong, what got documented for future reference. Written primarily as a personal reference, made public as portfolio evidence.
 
## Purpose
 
Built as part of a career pivot toward infrastructure and security engineering. The lab is deliberately built on-premises with plain LXC rather than cloud services or heavy automation frameworks, prioritising understanding of fundamentals over convenience until it becomes plausible. Cloud and orchestration concepts are being developed separately.
 
## License
 
MIT — see [LICENSE](LICENSE).
