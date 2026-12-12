# LemonLab: AirVPN, WireGuard, and the Torrent-Client-in-a-Tunnel Session

*Full afternoon session covering the AirVPN account setup, WireGuard tunnel deployment inside a qBittorrent LXC, iptables kill switch, key rotation after an accidental credential leak in chat, and wiring the whole thing into Lidarr/Prowlarr as the download client. Second-longest session of the LemonLab build so far, and the one that turned "planned *arr stack" into "functional acquisition pipeline."*

---

## Where we started

The outstanding tasks doc had a whole cluster of items blocked on VPN deployment: Prowlarr indexer configuration, Lidarr's actual usefulness (as opposed to being installed but idle), first end-to-end test grab. AirVPN had been named as the chosen provider weeks earlier but wasn't purchased. Today's session began with "I'm ready to get AirVPN" at 16:53 on a Saturday, aiming to unblock the whole downstream chain.

By the end of the session: AirVPN subscription active with proper account hygiene, qBittorrent running in its own LXC with all outbound traffic routed through a WireGuard tunnel to AirVPN's Netherlands infrastructure, iptables kill switch verified as failing safely, Lidarr and Prowlarr connected as clients, Uptime Kuma monitoring the new container, Homepage displaying its live widget in the Media group. The credential leak that happened partway through was cleanly rotated. The whole stack survived a container reboot with the tunnel and kill switch coming up automatically.

Everything from "blocked on VPN" in the outstanding tasks doc is now unblocked.

---

## Part 1: AirVPN account setup — the identity and payment decisions

Before signing up, worth capturing the two decisions that shape the security posture of this whole subscription.

### Payment method

AirVPN accepts card, PayPal, cryptocurrency (Bitcoin, Monero, others), and cash by post. Each ties the subscription to your identity differently:

- **Card or PayPal** — subscription record permanently linked to your legal identity via the payment processor
- **Cryptocurrency** — anonymous only if the crypto was obtained without ID checks (peer-to-peer, mining, pre-KYC exchange). If bought from a modern exchange with ID verification, provides no anonymity benefit
- **Cash by post** — most anonymous, slowest (weeks), impractical for immediate need

Went with card. Reasoning: no anonymised cryptocurrency on hand, immediate need for the *arr work, established professional identity anyway. AirVPN itself doesn't log traffic — the no-logs policy is what actually matters for the operational threat model. Payment identity link means "someone with legal subpoena power can prove you subscribe to a VPN" which is meaningfully different from "someone can link specific downloaded content to you." The former is fine; the latter is what the no-logs policy protects.

Naming this once as a conscious decision rather than an accident. Future migration to a more privacy-maximal payment path is possible (cancel account, create new one with anonymised payment) if the threat model ever changes.

### Account identity

Three fields with real compartmentalisation implications:

1. **Username** — chosen as `lemonlab` (unrelated to `johnnywbell` GitHub identity or professional email). If AirVPN's user database ever leaks, the username alone doesn't identify me.

2. **Email** — separate email from professional identity. AirVPN allows any email including throwaways; used a Tuta address rather than the professional Proton one.

3. **Password** — generated in Bitwarden, saved as `AirVPN - Account` before submitting the signup form (so if anything went wrong mid-signup, credentials were already captured).

**Pattern to internalise:** every third-party service subscription is another identity to compartmentalise. The professional email address belongs to CV, LinkedIn, GitHub, official interactions. VPN subscriptions, torrent tracker signups, throwaway services get separate identities. Not paranoia; just discipline that costs nothing to build in from the start but a lot to retrofit later.

### Two-factor authentication

Enabled TOTP via Ente Auth immediately after account creation. Two important discoveries:

1. **AirVPN provides a backup TOTP seed** (`<TOTP backup seed>` style string) but no separate recovery codes. If Ente Auth is ever lost and the backup seed wasn't captured, account recovery is impossible — even AirVPN's staff can't help.

2. **The backup seed must be captured before verifying the 2FA code**, because the setup page displays it only during initial setup. Once verification completes, the seed page may not be accessible again.

Saved backup seed to Bitwarden `AirVPN - Account` entry in the notes field. Also enabled Ente Auth's own cloud sync (separate from AirVPN) as a secondary safety net for the TOTP data itself.

### Plan length decision

Options were monthly, 3-month, 6-month, 1-year, 2-year, 3-year, with per-month cost decreasing significantly at longer commitments.

Initially recommended 3-month based on "bail cheaply if service quality declines." Reconsidered given the actual pricing (€49/year vs €15/quarter = €11 saved per year, meaningful) and the fact that VPN dependency isn't going away — this is infrastructure, not experimentation. Annual it is.

**Related pattern:** the "cautious first purchase, upgrade if it works out" instinct is often correctly overridden by the honest realisation that you know what you're buying. €11 saved is a driving lesson or two. Meta-lesson: initial cautious recommendations are worth challenging when the actual numbers argue against them.

---

## Part 2: Config generation and the WireGuard-vs-OpenVPN choice

### Why WireGuard over OpenVPN

WireGuard is the modern default for new VPN deployments. Reasons matter beyond "it's newer":

- **Simpler protocol** — ~4,000 lines of kernel code vs OpenVPN's 100,000+ lines. Smaller attack surface, easier to audit, faster to iterate on
- **Faster** — kernel-level implementation with modern crypto primitives, less overhead per packet
- **Config files are compact and readable** — 5-15 lines vs OpenVPN's 50-100 lines of complex options
- **Kill switch and reconnect logic is simpler to build around** — the interface either exists or it doesn't; routes either point at it or they don't

OpenVPN's advantages are shrinking with each year: better firewall traversal via TCP mode (sometimes needed on hostile networks), longer track record of production deployments, wider VPN provider support. Neither applies to LemonLab's use case.

For Gluetun users, the same argument applies — Gluetun supports both protocols but WireGuard is the recommended default for the same reasons.

### The Config Generator settings

AirVPN's generator produces per-server, per-port, per-protocol config files. Generated four for coverage:

- Netherlands, WireGuard UDP 1637 (primary)
- Netherlands, WireGuard UDP 51820 (backup — official WireGuard port, rarely blocked)
- Switzerland, WireGuard UDP 1637 (geographic redundancy)
- Switzerland, WireGuard UDP 51820 (both backups)

**Why two ports:** in case a network ever blocks the AirVPN-specific port 1637. The official WireGuard port 51820 is universally recognised and rarely blocked.

**Why two countries:** Netherlands for primary use (good torrenting jurisdiction, low latency to UK), Switzerland as backup (strong privacy laws, EU-adjacent). Not simultaneously used — swapping configs takes seconds.

### The critical advanced setting: IPv4 only

AirVPN's Config Generator defaults to "Both IPv4 and IPv6" for the exit layer. This caused a real problem later in the session and needs flagging.

**Corrected to IPv4-only** for consistency with:
- Home network being IPv4-only (Archer AX53, no IPv6 delegated by ISP)
- LXC container being configured with no IPv6
- Kill switch rules being IPv4 iptables only

Enabling IPv6 in the WireGuard config caused `wg-quick up` to configure IPv6 routing rules that had nowhere to go, generating errors during startup and potentially leaking IPv6 traffic if the container ever acquired an IPv6 address by any means. Setting IPv4-only at the source is the clean fix.

### The permissions discipline

WireGuard config files contain the device's private key. Treated as credentials from the start:

```
chmod 600 ~/Documents/AirVPN-configs/*.conf
```

Owner read/write only. Any looser permission and SSH would refuse to use them; any looser and any user on the same machine could read your VPN identity.

---

## Part 3: qBittorrent LXC creation — the critical difference from other services

Standard community-scripts LXC creation, mostly identical to the Prowlarr/Lidarr installs. One critical difference:

**TUN/TAP support must be enabled.**

WireGuard creates a virtual network interface (`tun` device) inside the container. Without TUN/TAP capability in the LXC config, the kernel refuses the interface creation and `wg-quick up` fails immediately.

This is different from Prowlarr/Lidarr which don't need TUN/TAP (they only make outbound HTTP calls, no VPN client inside them). Standard *arr services can leave TUN/TAP off. Anything that runs a VPN client inside itself needs it on.

### Post-install qBittorrent web UI discoveries

Two things that caught us out and are worth remembering:

1. **Default port is 8090, not 8080.** Historically qBittorrent used 8080. The Debian package on modern versions has moved to 8090 to avoid conflicts with other common services. Web UI at `http://<container-ip>:8090`.

2. **The default password is not `adminadmin`.** Modern qBittorrent generates a random temporary password at first startup and logs it to stdout with a specific line: `A temporary password is provided for this session: <random string>`. This password only exists for that session and regenerates on restart until you set a permanent one via the UI.

**Recovery when the temporary password is unrecoverable** (as happened here — the logs were truncated and only the last few lines survived): edit the config file directly to delete the `WebUI\Password_PBKDF2` line, restart the service, and qBittorrent generates a fresh temporary password logged clearly. Location: `/root/.config/qBittorrent/qBittorrent.conf` on the community-scripts install.

Immediately after logging in with the temporary password, set a permanent password AND change the default username from `admin` to something less obvious. Save both to Bitwarden as `qBittorrent - Web UI`.

---

## Part 4: WireGuard installation and the resolvconf trap

Installed with:

```
apt update
apt install -y wireguard wireguard-tools
```

**Unexpected dependency:** the `wireguard` metapackage on Debian 13 pulls in a full Linux kernel image (~108 MB) as a "just in case you need to compile the module" dependency. Wasteful in an LXC context (containers use the host kernel) but harmless. The kernel image just sits on disk, unused.

Would be cleaner to install only `wireguard-tools` (just the userspace commands `wg` and `wg-quick`), since Debian's mainline kernel has WireGuard support built in since 5.6 and the Proxmox host kernel is well past that. Not worth revisiting for a single container's disk waste, but noting for future reference.

### The resolvconf failure and the openresolv fix

First attempt at `wg-quick up wg0` failed with:

```
/usr/bin/wg-quick: line 32: resolvconf: command not found
[#] ip link delete dev wg0
```

Reason: WireGuard configs typically include a `DNS = <server>` line specifying which DNS server to use through the tunnel. The `wg-quick` script tries to configure this DNS by calling the `resolvconf` command. Debian 13 doesn't ship a `resolvconf` implementation by default.

**Two ways to fix:**

1. **Install `openresolv`** — provides a `resolvconf` command that `wg-quick` can use. DNS then routes through the VPN. Chose this.

2. **Remove the `DNS = ...` line** from the WireGuard config. DNS then uses the container's normal resolver (Pi-hole in this case) instead of routing through the VPN.

**Recommendation was option 1** — DNS through the tunnel prevents leaks where the VPN carries application traffic but DNS queries reveal what you're accessing to your ISP or Pi-hole (which then forwards to Cloudflare, revealing the same info to a different party). Small package (~50 KB), no downsides.

**Bigger point:** Debian's decisions to drop `resolvconf` from defaults reflect a broader shift toward systemd-resolved for DNS resolution. `wg-quick` hasn't fully caught up to this shift. The openresolv package is the workaround. Worth knowing this pattern exists — any Debian tool that expects `resolvconf` will hit the same issue.

---

## Part 5: The kill switch — actual iptables rules and the reasoning

**The whole point of a kill switch:** if the VPN tunnel drops, traffic must not fall back to the bare internet. Default behaviour (no kill switch) is exactly this failure mode.

### The rules, one at a time

Six rules, order-dependent (iptables evaluates top-to-bottom, first match wins):

```
iptables -A OUTPUT -o lo -j ACCEPT
iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -d 192.168.x.0/24 -j ACCEPT
iptables -A OUTPUT -o wg0 -j ACCEPT
iptables -A OUTPUT -d 213.152.x.x/17 -p udp --dport 1637 -j ACCEPT
iptables -A OUTPUT -j DROP
```

Reading each:

1. **`-o lo -j ACCEPT`** — allow loopback traffic. Many services use localhost for internal communication (databases talking to their web frontends, log daemons, etc.). Blocking loopback breaks things unexpectedly.

2. **`-m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT`** — allow connection tracker to permit return traffic on established sessions. Without this, every incoming reply packet would need its own explicit rule. Essential efficiency.

3. **`-d 192.168.x.0/24 -j ACCEPT`** — allow traffic to the local LAN. Two purposes: your Ubuntu machine (`.216`) can reach qBittorrent's web UI (`.108:8090`), and Lidarr/Prowlarr (`.106`, `.107`) can talk to qBittorrent to dispatch downloads. Without this rule, the container would be firewalled off from the rest of your lab.

4. **`-o wg0 -j ACCEPT`** — allow all traffic through the WireGuard interface. This is the whole point of the VPN — legitimate application traffic (qBittorrent talking to trackers and peers) goes via `wg0`, into the encrypted tunnel, out through AirVPN.

5. **`-d 213.152.x.x/17 -p udp --dport 1637 -j ACCEPT`** — allow the encrypted WireGuard packets themselves to reach AirVPN's servers. Note the netblock (`/17` = 32,768 addresses) rather than a specific IP. This is the important refinement covered below.

6. **`-A OUTPUT -j DROP`** — everything else dies silently. No error to sender, no fallback route, no leak.

### The DNS load-balancing gotcha

Initial version of rule 5 used a specific IP (`213.152.x.x`). Worked at first, then broke after the AirVPN device rotation.

Root cause: AirVPN's Netherlands cluster has many IPs, and their DNS load-balances across them. `nl3.vpn.airdns.org` resolves to a different IP on each lookup. Every time `wg-quick` starts and does a fresh DNS lookup, the endpoint IP may be different — and the narrow rule blocks the "wrong" IP.

Fix: broaden the rule to cover AirVPN's Netherlands netblock (`213.152.x.x/17`). Trade-off: slightly wider allowed range. Benefit: eliminates DNS-load-balancing failures.

**Generalisable pattern:** kill switch rules that reference specific IPs are fragile against DNS-based load balancing. Reference netblocks where practical, or resolve dynamically (harder — the rule engine doesn't do DNS itself).

### Verifying the kill switch works

The critical test:

```
curl -s ifconfig.me           # Tunnel up: returns AirVPN Netherlands IP
wg-quick down wg0             # Simulate VPN failure
curl -s --max-time 5 ifconfig.me   # Should return nothing (blocked)
wg-quick up wg0               # Restore tunnel
curl -s ifconfig.me           # Should return AirVPN IP again
```

The middle step returning empty output is what you want — proof that with the tunnel down, outbound traffic dies at the firewall instead of falling back to your home IP. Watched this personally; the "before" test showed my real BT IP (`<home-ISP-IP>`), the "with kill switch" test showed nothing.

### Persistence

iptables rules exist in memory only. Reboot the container, they vanish. Fixed with:

```
apt install -y iptables-persistent
netfilter-persistent save
```

Rules get written to `/etc/iptables/rules.v4` and reloaded on boot by the `netfilter-persistent` service.

WireGuard tunnel also needs to come up on boot:

```
systemctl enable wg-quick@wg0
```

Both together mean the container can be rebooted and the whole stack comes back up: tunnel connects, kill switch loads, qBittorrent starts, everything routes through the VPN from the first packet. Verified with an actual reboot test — reboot is the only meaningful proof of "will survive reboots."

---

## Part 6: The credential leak and rotation

Midway through the session, the WireGuard config file's contents were pasted into chat during a diagnostic step. The pasted output included the `PrivateKey = <redacted>` line.

That private key is a credential. Anyone with it, plus knowledge of which AirVPN account it belongs to, could authenticate as the device.

**Reflection:** flagging this once so the discipline sinks in. WireGuard private keys, SSH private keys, API tokens, passwords — none of these should be pasted into chat, even for "quick" troubleshooting. The redaction habit needs to fire *before* pasting, not after.

### The rotation process

AirVPN's Config Generator by default reuses the same keypair per account/device. Generating a new config for the same device produces the same keypair — no rotation. Actual key rotation requires:

1. **AirVPN Client Area → VPN Devices → Manage**
2. **Delete the current device** (this invalidates its keypair on AirVPN's servers)
3. **Add a new device** (name it something meaningful — `qbittorrent-lxc` etc.)
4. **Return to Config Generator, generate new config** — this time AirVPN generates a fresh keypair for the new device

The renamed vs recreated distinction matters. Renaming a device doesn't rotate its keypair. Only deleting and re-adding forces a new keypair.

### The propagation delay

After creating the new device and generating a new config, initial connection attempts failed — the tunnel came up but no handshake completed. AirVPN's fleet takes a few minutes to propagate new device credentials across their servers. Waiting ~60 seconds and retrying got a clean handshake.

**Pattern:** distributed systems have propagation delays. Test "did the change work" after a reasonable propagation window, not immediately. When "it should work but doesn't," waiting is often the correct debugging step.

### Threat model reflection

The realistic threat from the leaked key was low. It would only be useful to someone who:
- Also had access to the raw chat where the key was pasted
- Also knew or could determine which AirVPN account it corresponded to
- Also had a use case that benefited from impersonating my device on AirVPN

Not zero risk, but not high. Rotated anyway because:
1. Discipline — "leaked keys get rotated" as a reflex is worth building
2. Cost of rotation was low (10 minutes)
3. Documentation value for the writeup

**When to skip rotation of a leaked credential:** essentially never for high-value credentials (bank/identity), sometimes for low-value credentials where the rotation cost exceeds the risk. This one was in the "rotate anyway" category on principle.

---

## Part 7: Wiring qBittorrent into Lidarr and Prowlarr

Both use the same UI pattern. Settings → Download Clients → Add → qBittorrent → fill in host/port/credentials → Test → Save.

### The credentials mismatch caught us

Lidarr accepted the credentials first try. Prowlarr didn't. Same qBittorrent, same network, same test just seconds apart.

Cause: had changed the qBittorrent username earlier from `admin` to something else. Lidarr's config had the current username; Prowlarr's still had `admin` from a stale form field or copy-paste.

**Pattern:** when the same operation works in one place and fails in a "should be identical" place, the difference is usually in state you didn't realise was different. Credentials, cached DNS, active configurations that don't match the file on disk, etc. Compare the two configurations field by field.

### The misleading "Unable to connect" error

Prowlarr's error message was "Unable to connect to qBittorrent." But qBittorrent was reachable at the network level — verified by:

```
ssh prowlarr
curl -I http://192.168.x.108:8090
```

Returned `HTTP/1.1 200 OK`. So the "connect" that failed was actually the authentication, not the TCP connection. Prowlarr (and Sonarr/Radarr/Lidarr) all use the same generic error message for any download-client test failure, obscuring what actually went wrong.

**Debugging lesson:** when the error says "connect failed," verify at each network layer whether it means connect-failed-TCP, connect-failed-TLS, or connect-failed-authentication. They're all "connect" in casual usage; they need different fixes.

### What's wired now

- **Prowlarr** searches indexers → results returned → can add torrents directly to qBittorrent
- **Lidarr** monitors artists → searches Prowlarr → grabs added to qBittorrent (categorised as `lidarr-music`)
- **qBittorrent** receives torrents → downloads via AirVPN Netherlands tunnel → on completion, hands files to Lidarr for renaming/filing (once storage is wired)

The pipeline is functional. Missing pieces: indexers configured in Prowlarr (blocked on VPN — now unblocked), monitored artists in Lidarr, storage for downloads (blocked on NAS build).

---

## What's actually running now

Unchanged since previous session for most services. New this session:

- **AirVPN account** — annual subscription, `lemonlab` username, 2FA via Ente Auth, backup TOTP seed in Bitwarden
- **qBittorrent LXC (107)** — Debian 13, 8 GB disk, 2 GB RAM, TUN/TAP enabled, at `192.168.x.108`
- **WireGuard tunnel `wg0`** — connected to AirVPN Netherlands via `nl3.vpn.airdns.org:1637`, DNS routed through AirVPN's `10.128.0.1`, MTU 1320
- **iptables kill switch** — six rules, verified failing safely, persistent across reboots via `iptables-persistent`
- **qBittorrent web UI** — port 8090, credentials in Bitwarden as `qBittorrent - Web UI`
- **Download client wiring** — qBittorrent registered in both Lidarr and Prowlarr with `lidarr-music` category
- **Uptime Kuma** — qBittorrent added as monitored endpoint
- **Homepage** — qBittorrent tile added to Media group with live widget (leech/download/seed/upload stats)

Bitwarden entries added:
- `AirVPN - Account` (login + 2FA backup seed in notes)
- `qBittorrent LXC - root` (container root password)
- `qBittorrent - Web UI` (application credentials)

---

## Things worth reading further

- **WireGuard whitepaper** — [wireguard.com/papers/wireguard.pdf](https://www.wireguard.com/papers/wireguard.pdf). Twelve pages, readable, explains the cryptographic protocol behind the tunnel you now depend on. Worth reading if you want to understand what's happening at handshake time.
- **AirVPN Config Generator documentation** — [airvpn.org/faq](https://airvpn.org/faq) — search for "Config Generator" and "device management." Explains the per-device keypair model that caused the rotation confusion.
- **iptables reference** — the `iptables-extensions(8)` man page is dense but comprehensive. Specifically the `conntrack` module used for stateful firewall rules.
- **Trash Guides — VPN configuration for *arr stack** — [trash-guides.info/Downloaders/qBittorrent/Basic-Setup/](https://trash-guides.info/Downloaders/qBittorrent/Basic-Setup/). Community wisdom on qBittorrent + VPN best practices, though most of their examples assume Docker/Gluetun rather than the pure LXC approach used here.
- **Debian's move away from resolvconf** — [wiki.debian.org/resolv.conf](https://wiki.debian.org/resolv.conf). Context for why `wg-quick` breaks on modern Debian without `openresolv` installed.
- **AirVPN forum on kill switch approaches** — [airvpn.org/forums](https://airvpn.org/forums/). Multiple threads discussing iptables vs nftables vs Eddie-managed kill switches. Different opinions, worth reading for context.

---

## Concepts that came up in passing worth knowing about

- **CGNAT and the 100.64.0.0/10 range** — carrier-grade NAT, reserved IP space used by ISPs and (relevant here) by VPN providers for internal tunnel addressing. AirVPN's `10.128.0.1` DNS server and the `10.x.x.x` tunnel addresses use similar private-range logic.
- **DNS load balancing via round-robin A records** — how one hostname resolves to different IPs at different times. Standard practice for services with multiple backend servers (Google, Cloudflare, AirVPN). Kill switch rules referencing specific IPs are fragile against this pattern.
- **The `conntrack` iptables module and stateful firewalls** — tracks the state of network connections (NEW, ESTABLISHED, RELATED, INVALID) so you can write rules like "allow return traffic on any connection I initiated" without enumerating every possible return-path rule.
- **fwmark and policy-based routing** — WireGuard marks its own packets with `fwmark 51820` so they can be routed via a specific routing table (also `51820`) that sends everything through `wg0`. The rules `ip rule add not fwmark 51820 table 51820` mean "any traffic NOT marked by WireGuard should NOT use the WireGuard routing table." This is how `wg-quick` implements the split of "encrypted packets go to AirVPN's real IP" vs "application traffic goes through the tunnel."
- **TUN/TAP virtual network interfaces** — kernel-level virtual interfaces that userspace programs (VPN clients, virtual machines) can create to send/receive packets programmatically. WireGuard's `wg0` is a TUN device. Requires `TUN/TAP support` capability in LXC configs.
- **Ed25519 vs X25519 vs Curve25519** — related but distinct cryptographic primitives. WireGuard uses Curve25519 for key exchange. SSH keys we generated in earlier sessions use Ed25519 for signing. Same mathematical family, different applications.
- **Kill switch as a defence-in-depth pattern** — the concept generalises beyond VPNs. Any system with a "fail-safe" default (deny) rather than "fail-open" (allow) is applying the same principle. Corporate proxies, DNS filters, EDR agents all use variants.
- **Per-device keypairs vs shared account credentials** — AirVPN's model of one keypair per registered device is more secure than the alternative of one account-wide credential shared across all your devices. Compromise of one device's key doesn't compromise your other devices; rotation of one device's key doesn't disrupt your other devices.

---

*Written from the LemonLab session of 5 September 2026. Substantial session — most complex networking work in the LemonLab build so far. Also the session where a real credential leak happened and was cleanly rotated. Both are worth remembering.*
