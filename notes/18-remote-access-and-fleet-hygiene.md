# LemonLab: Moving Remote Access, Finding Undocumented State, and Re-tightening Ansible

*11 and 12 December. Moving Tailscale off the ThinkCentre host revealed that the docs were wrong about how remote access worked: the subnet route everyone's phone relied on lived inside the Lidarr container, not on the host. The same day, Ansible's host-key checking (switched off at some point for convenience) went back on, and the update playbook's treatment of Proxmox hosts was found wanting.*

---

## Where we started

The lab's main doc said: "Tailscale on the Proxmox host + phone". Remote access was assumed to depend on the ThinkCentre host — another thing to move before that machine is wiped (note 16's "what listens on the host" check had found `tailscaled`).

---

## Part 1: Installing Tailscale on pve-nas

- Installed from Tailscale's own signed Debian repository for this release.
- Joined with `--accept-dns=false`, matching the ThinkCentre. With MagicDNS accepted, Tailscale rewrites `resolv.conf`, and the hypervisor would stop using Pi-hole — note 11 had already hit exactly that DNS leak on the ThinkCentre.
- **Key expiry disabled** for this node. Tailscale node keys expire after 180 days by default. For a server you can only re-authenticate from home, expiry means losing remote access exactly when you're away.
- Tested properly: from the phone **on mobile data, WiFi off**, reached the pve-nas web UI by its Tailscale address. A test on home WiFi would prove nothing.

Then the ThinkCentre was logged out of the tailnet (which expires its key) and the package, repository entry, keyring and state directory removed — followed by removing the expired machine from the admin console, which logout alone doesn't do.

---

## Part 2: The tailnet didn't match the documentation

Listing the tailnet from pve-nas showed five devices, not two:

| Device | Role |
|---|---|
| pve-nas | new |
| ThinkCentre host | plain node, no routes |
| **Lidarr container** | **advertising the LAN subnet** — the subnet router |
| Navidrome container | plain node, for streaming to the phone |
| Phone | client |

Note 11 had set Tailscale up inside the Lidarr container with subnet routing so a phone app could reach Lidarr from anywhere — and that same route is what made *every* LAN address reachable remotely. The main doc never caught up. The September backlog even said "per-container Tailscale installs — deferred, host-only".

### Why it matters

- Removing Tailscale from the ThinkCentre host only removed direct access to that one box. The LAN route was unaffected.
- But **remote access to the whole LAN depends on one media container.** If Lidarr is down — or being migrated, which is coming (note 14) — remote access goes with it.
- Lidarr and Navidrome carry their Tailscale state inside the container, so it will move with them. The migration checklist now includes "both rejoin with the same addresses, and the route still works off-LAN".

The sturdier design is pve-nas advertising the route as well. Tailscale supports two routers for the same subnet with failover. It needs IP forwarding on the hypervisor and touches the frozen media containers, so it's scheduled after the trial week.

### Generalisable lesson

Ask the system, not the docs. One `tailscale status` showed what months of documentation had drifted away from. Before changing anything that "everyone knows" how it works, list the live state.

---

## Part 3: Ansible host-key checking was off

Reviewing the playbooks (to confirm none used `pct` against the ThinkCentre, which would break when containers moved) turned up `host_key_checking = False` in `ansible.cfg`.

With that off, Ansible connects to whatever answers at an address — including an impostor — and hands it root-level commands. It's a common convenience setting while building a fleet, and easy to forget.

Turning it back on safely:

1. Checked that every inventory host was already in the control node's `known_hosts`.
2. Ran `ansible all -m ping` with checking **forced on** for that one run: all 13 hosts answered.
3. Only then removed the setting, and pinged again.

Moved containers keep their SSH host keys (they're inside the restored filesystem), so the migration doesn't trip the check — and a container that *did* come back with a different key would now be refused, which is the point.

The inventory also had an uncommitted change sitting for three weeks. It was reviewed (one host added, nothing else) before committing, so the new work went on top of a known state.

---

## Part 4: `apt upgrade` is the wrong upgrade for Proxmox

`update.yml` runs `apt upgrade: safe` on every host. On a Proxmox host, kernel and Proxmox packages often need new dependencies, which a safe upgrade **holds back**. The playbook reports success while the hypervisor quietly stays behind.

Fix (scheduled): a separate play for the `[proxmox]` group using a full/dist upgrade, run at a quiet time with a reboot planned — not during the library trial week, because pve-nas is now the library's NFS server and a reboot takes the share away. The ThinkCentre host isn't in the inventory at all yet; adding it means giving the control node root there, which matches its access everywhere else, and is also scheduled for after the trial week.

---

## What's running now

- Tailscale on pve-nas (key expiry off), and inside the Lidarr (subnet router) and Navidrome containers. Gone from the ThinkCentre host.
- Ansible with host-key checking on, all 13 hosts verified.

## Still to do

- Make pve-nas a (second) subnet router; update Tailscale in the media containers.
- A dist-upgrade play for Proxmox hosts; add the ThinkCentre host to the inventory.

## Skills exercised

Tailscale node management (DNS, key expiry, subnet routes) · off-network testing · discovering live state vs documentation · SSH host-key verification in automation · safely re-enabling a security control · package-manager semantics on Proxmox
