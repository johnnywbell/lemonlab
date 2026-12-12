# LemonLab: Cover Art Fix, Beets Consolidation, Lidarr Remote Access, and NAS Progress

*Multi-day arc across Sun 20, Tue 22, and Thu 24 September. Started as "finish the Navidrome cover art job" and cascaded through: a nuclear Navidrome DB reset, discovering why fetchart+embedart silently no-ops, a Beets structure war with Lidarr that ended in a philosophical retreat (categorical organisation → tags-only), Tailscale on the Lidarr LXC with subnet routing so nzb360 works from the phone, a batch of cue+FLAC splits, and hands-on with the MSI B760M motherboard for the incoming NAS build. Also diagnosed a Virgin Media physical-layer fault via the Hub 3.0 DOCSIS event log — evidence-quality "not us" to hand to ISP support.*

---

## Where we started

Saturday's session (`10-beets-move-cover-art-and-bulk-import.md`) finished with 92 albums Beets-managed, 98 more bulk-imported, and cover art fixed for the visible-embedded cases via a `cover.jpg` → `cover.jpg.hidden` rename trick. But a chunk of albums were still showing blue vinyl in Navidrome, the fetchart→embedart pipeline hadn't been run library-wide, and the Beets library was scattered across `album/`, `ep/`, `live/`, `compilation/`, and `soundtrack/` folders — an organisation that Beets loves and Lidarr hates.

By end of Thursday: cover art at ~95% coverage (10-15 blue vinyls remain, all albums CAA doesn't have art for), Beets library consolidated back under a single `album/` root, Lidarr sees all content correctly, nzb360 on the phone can add albums from anywhere with Tailscale-routed access, and 5 more albums imported cleanly through the cue+FLAC split pipeline. NAS mobo arrived and passed socket inspection. Virgin Media has a genuine physical-layer fault on their plant with Hub logs to prove it.

---

## Part 1: Nuclear Navidrome and the fetchart+embedart discovery

### The dead-end path from Saturday

Saturday established that `cover.jpg` files sitting alongside FLACs were somehow blocking Navidrome from reading embedded PICTURE blocks. Renaming them to `cover.jpg.hidden` unblocked the embedded fallback. But that trick only helped albums that already had embedded art. Many still showed blue vinyl because either:
- The embedded PICTURE block was corrupted (`width:0/height:0` was suspicious but appeared on working albums too)
- There was no embedded art at all
- Navidrome was caching a bad state

Sunday morning showed the fix was incomplete: fresh browser, cache clear, systemctl restart — some albums stubbornly refused to show art.

### Nuclear reset

```bash
pct exec 109 -- systemctl stop navidrome
pct exec 109 -- rm /var/lib/navidrome/navidrome.db{,-wal,-shm}
pct exec 109 -- systemctl start navidrome
```

Recreated admin user, triggered full scan. 227 folders scanned (down from a stale 263 — some ghost albums from earlier import experiments were still in the DB). Full scan took 6m15s.

Result: cleaner state, but still blue vinyls on the same albums.

### The real root cause

Beets has an `embedart` plugin that reads external cover images and embeds them into FLAC PICTURE blocks. And a `fetchart` plugin that downloads cover art from Cover Art Archive. Together they should have populated every album with proper embedded art.

They weren't. Two problems layered:

**Problem 1: `imagehash` module missing.** The `embedart` plugin has a `compare_threshold` setting that uses image similarity checks before deciding to embed. Without the `imagehash` Python module, the comparison silently fails and the embed is aborted. No error, no warning — just no embed happens.

Fixed with:
```bash
pipx inject beets imagehash
# Verified: pipx runpip beets show imagehash → v4.3.2
```

**Problem 2: `compare_threshold: 50`.** Even with imagehash installed, the threshold was set high enough that any minor difference between existing embedded art and new art triggered a skip. Set to 0 to always embed:

```bash
sed -i 's/compare_threshold: 50/compare_threshold: 0/' ~/.config/beets/config.yaml
```

Test on Rammstein Reise, Reise: succeeded, embedded 355KB JPEG.

Fired library-wide:
```bash
beet embedart
# Y at 190 album prompt
```

Result: most albums now have proper embedded art. Notable remaining failures — Rammstein Mutter, Slayer Christ Illusion, AxeWound Vultures, Otep KULT 45, Biomechanical Empires of the Worlds, and about 10 others — all cases where CAA has no cover art for that specific release. Accepted these as edge cases; declared victory at ~95% coverage.

### Generalisable lesson

When a Beets plugin silently doesn't do what you expect, check the *config values that suggest optional-feature behaviour* (comparison thresholds, quality gates) and check the *optional Python dependencies* it hints at needing. Both bit us here, and both failed silently rather than erroring loudly. `compare_threshold: 0` is now the standing setting.

---

## Part 2: Proxmox host DNS leak

### The symptom

New LXCs created after Tailscale was installed on the Proxmox host inherited a resolv.conf pointing at Tailscale's MagicDNS server (`100.x.x.x`) rather than Pi-hole. Real problem: containers using MagicDNS for general lookups adds latency and defeats Pi-hole filtering.

### Root cause

Tailscale on the host was installed with `--accept-dns=true` (the default). The Tailscale daemon actively overwrites `/etc/resolv.conf` with its own DNS config on every restart.

### Fix

```bash
# Stop Tailscale managing DNS
tailscale up --accept-dns=false

# Manually set what we actually want
cat > /etc/resolv.conf << 'EOF'
nameserver 192.168.x.101
nameserver 1.1.1.1
EOF
```

After this change, new LXCs inherit the correct DNS (Pi-hole primary, Cloudflare fallback). Tailscale still works — the Proxmox host just doesn't resolve `.ts.net` hostnames anymore. That's fine because peer connections work by IP anyway.

Verified with `ping 100.x.x.x` (Navidrome LXC): first response 171ms (relay path), immediately dropped to 0.5ms (direct WireGuard tunnel established). Standard Tailscale cold-to-warm behaviour.

### Gotcha for next time

If you want a Proxmox host to keep `.ts.net` name resolution but not clobber system DNS, you'd need to configure it differently (custom nameserver order, split-horizon DNS). For servers where you're connecting *to* Tailscale peers by IP, `--accept-dns=false` is cleaner.

---

## Part 3: Uptime Kuma monitors and Discord notifications

Given the same-day discovery of Virgin Media flakiness (see Part 6), setting up proper WAN monitoring was a direct response — get evidence automatically next time the connection drops, don't rely on catching it in the moment.

### Monitor structure

Organised into parent groups for dashboard sanity:

- **WAN Health**: pings to 1.1.1.1 (30s), 8.8.8.8 (60s)
- **LAN Health**: ping to router (192.168.x.1), ping to Pi-hole (192.168.x.101)
- **Services**: DNS resolution check against Pi-hole (queries `google.com`), Navidrome HTTP check (192.168.x.110:4533)
- **Media Pipeline**: Jackett, Lidarr, Prowlarr, qBittorrent
- **Monitoring**: Prometheus, Grafana

### The auto-pause bug

Assigning a parent group to existing monitors auto-paused them in Kuma's UI, and the Resume button was greyed out. Uptime Kuma bug — documented in their GitHub issues.

Failed workaround attempt: SQLite direct edit to flip the paused flag. `sqlite3` wasn't installed in the LXC, but before installing it, a `systemctl restart uptime-kuma` cleared the state on its own. The restart apparently re-reads DB state fresh and applies whatever's actually there. Good to know for future — the restart is simpler than the SQL fix.

### Discord webhook

Created a personal Discord server (`LemonLab`), added an `#alerts` channel, generated a webhook URL from Integrations → Webhooks. Pasted URL into Kuma → Settings → Notifications → Discord. Ticked "Apply on all existing monitors" so every monitor uses it.

Tested via Kuma's test button in the notification config — chime hit Discord. But test button doesn't exist per-monitor, so verifying actual monitor→alert flow requires an actual failure. Paused a monitor to trigger a Down alert; nothing fired. Reason: Kuma treats user pauses as intent, not failure. Actual failures do trigger, and the same-day Virgin flapping proved this within an hour.

### What this bought us

Next Virgin outage generates precise timestamps in Discord automatically. Historical outage data is now capturable rather than after-the-fact reconstruction from router logs.

---

## Part 4: The Beets consolidation war with Lidarr

### The setup

Saturday's Beets path template split content across type folders:

```yaml
paths:
  default: album/$albumartist/$album%aunique{} ($year)/$track - $title
  albumtype:ep: ep/$albumartist/$album%aunique{} ($year)/$track - $title
  albumtype:live: live/$albumartist/$album%aunique{} ($year)/$track - $title
  albumtype:soundtrack: soundtrack/$albumartist/$album%aunique{} ($year)/$track - $title
  albumtype:compilation: compilation/$albumartist/$album%aunique{} ($year)/$track - $title
```

Semantic and pretty on disk. But Lidarr organises by artist, and one artist can have releases across multiple type folders. Corelia had an album (in `album/Corelia/`) AND an EP (in `ep/Corelia/`). Lidarr shows Corelia's EP as 0/7 tracks — its cached path is `album/Corelia`, so `ep/Corelia/Nostalgia (2011)` is invisible.

### The failed fix attempts

**Attempt 1: Add `/mnt/music/library` as an additional Lidarr root folder.**

Lidarr won't let you add a root that's the parent of an existing root. Refused.

**Attempt 2: Edit existing root's path.**

Path field is greyed out. Lidarr doesn't allow editing an existing root's path after creation. You can only delete and re-add.

**Attempt 3: Add new root at `/mnt/music/library`, use Mass Editor to move all artists.**

Tested on Amsvartner. Clicked "No, I'll move the files myself" when Lidarr prompted about physical move. Result: Lidarr updated its internal path pointer from `/mnt/music/library/album/Amsvartner` to `/mnt/music/library/Amsvartner`, then couldn't find any files (they're still at the old path on disk). Amsvartner's albums all showed as missing.

The core mismatch: Lidarr expects one artist folder containing all their releases. Beets scatters releases across type folders. These paradigms fundamentally don't fit each other.

### The retreat

Four options considered:

**A.** Single root at `/mnt/music/library`, manually fix per-artist paths. Works for artists whose content is all in one type folder. Corelia (album + EP across two folders) is still broken.

**B.** Multiple roots per type folder. Lidarr assigns one root per artist. Same Corelia problem.

**C.** Change Beets to stop splitting by `albumtype`. Everything under `album/` regardless of type. Loses categorical organisation on disk, but tag metadata still identifies release type — players can filter by `albumtype = EP` if needed.

**D.** Accept the split, use Lidarr only for standard albums, treat EPs/live/compilations as manually-managed and Beets-only.

Chose **C**. Reasoning: Lidarr accuracy > pretty folders. If Lidarr shows Corelia has 0 EPs when it actually has one, the risk is re-downloading something you already have. That's worse than losing the semantic folder structure.

### The consolidation execution

Config change:
```yaml
paths:
  default: album/$albumartist/$album%aunique{} ($year)/$track - $title
  singleton: album/Non-Album/$artist - $title
  comp: album/Compilations/$album%aunique{} ($year)/$track - $title
```

(Removed all `albumtype:` rules.)

Backup first: `rsync -a /mnt/music/library/{ep,live,compilation,soundtrack} /mnt/music/library-backup-20260921-pre-consolidate/` — critically without `--delete`, which would have made each subsequent rsync wipe the previous one. (My first-draft command had `--delete`; Johnny caught it before I fired.)

`beet move --pretend` showed only 21 items — content in `ep/` that Beets tracked. Live/compilation/soundtrack content wasn't in Beets DB at all (previously manually placed, or leftover from before Beets was set up).

Executed the move. Then manually relocated the non-Beets folders under `album/`:
- Slipknot 9.0: Live (both discs) → `album/Slipknot/`
- Periphery Juggernaut Alpha/Omega (both discs) → `album/Periphery/`
- TesseracT Polaris/Errai Disc 2 → `album/TesseracT/`
- Mushroomhead XX re-issue → `album/Mushroomhead/`
- Tenacious D Pick of Destiny → `album/Tenacious D/`
- Spider-Man 2 OST → `album/Various Artists/`
- Contortionist EPs → `album/The Contortionist/`
- Cloudkicker EPs → `album/Cloudkicker/`
- Linkin Park Road to Revolution → `album/Linkin Park/`

FLAC count preserved throughout (2694). Empty type folders cleaned up. Lidarr rescan picked up everything at the new locations.

### Contortionist Intrinsic cleanup

The bulk import on Saturday accidentally auto-accepted Contortionist Intrinsic (Deluxe Edition) despite it being on the skip list. Files ended up in the same folder as an existing standard edition, disambiguated with `.1.flac` suffixes:

```
01 - Holomovement.flac       (standard, 6 days ago)
01 - Holomovement.1.flac     (deluxe, yesterday)
06 - Dreaming Schematic.flac   (standard)
06 - Dreaming Schematics.flac  (deluxe — note the "s")
09 - Solipsis.flac             (standard)
09 - Sollipsis.flac            (deluxe — awaiting MB voting on spelling fix)
11 - Parallel Trance (Alt. version).flac  (deluxe bonus track)
```

`beet move` wanted to rename `.1.flac` → `.flac`, which would have overwritten the standard-edition files with the deluxe versions. Blocked and cleaned up:

```bash
beet remove -a artist:"The Contortionist" album:"Intrinsic"
# Kept files on disk

cd "/mnt/music/library/album/The Contortionist/Intrinsic (2012)/"
rm *.1.flac
rm "06 - Dreaming Schematics.flac"
rm "09 - Sollipsis.flac"
rm "11 - Parallel Trance (Alt. version).flac"
```

Left with clean standard-edition files, deferred until MB voting on Sollipsis→Solipsis and Schematic→Schematics completes (~Sep 25-26). Then both editions can be re-imported with correct MBIDs.

### Generalisable lesson

Beets and Lidarr have incompatible mental models for organisation. Beets thinks in terms of release types; Lidarr thinks in terms of artists. If you're using both, your folder structure has to serve Lidarr's model (one folder per artist) and let tag metadata carry the type information. Categorical folder organisation is a Beets-only luxury.

Also: `beet import` in non-timid mode with `timid: no` in config will auto-accept high-confidence matches. Great for bulk, dangerous for edge cases. Contortionist Intrinsic Deluxe got in because the standard edition was already in DB, MB matched the Deluxe against a different release, and Beets happily imported both. Solution: use `-t` (timid) for any import where you're not 100% sure MB has one clean match.

---

## Part 5: The MSI motherboard, CPU decision, and NAS progress

### What arrived

MSI MAG B760M GAMING PLUS WIFI DDR4 mobo, ordered earlier in the week. Contents on unboxing:
- Motherboard (in anti-static bag)
- 1× SATA cable (only one — will need 3 more for the planned 4×IronWolf setup)
- Wi-Fi antenna
- Rear I/O shield (MSI-branded metal plate)
- M3 standoff / M2 screw pack
- Quick Installation Guide + EU Regulatory sheet

Socket inspection: all ~1700 pins uniform, no visible bends or flats, retention frame intact, no debris. Passed visual check with phone flashlight at shallow angle.

### The CPU decision

Original spec: i5-12400 new (~£173 Amazon). Pressure-tested cheaper options:

- **i3-12100**: 4 cores, has UHD 730 iGPU, ~£140 Amazon
- **i5-12400F**: 6 cores, NO iGPU, ~£137 Amazon

Realised iGPU matters — for Jellyfin/Plex hardware transcodes via Quick Sync, and for headless install/console access without needing a discrete GPU. Ruled out F variants.

Then i3 vs i5. Real question: is the NAS going to be storage-only or also host services? Answer: storage-first, with the existing ThinkCentre continuing as the LXC host. Under that split, i3-12100 is plenty. But when the Amazon i3 price came out at £140 vs the CeX used i5-12400 at £95 (with 5-year warranty), the used i5 became the obvious pick.

CeX warranty considerations:
- 5-year warranty is legitimate, well-documented
- CPU failure rate at low workloads is <1% over 5 years
- Warranty payout is store credit, not cash — fine if you'd buy from CeX again
- Physical condition unknown, but LGA1700 pins are on the motherboard not the CPU, so bent-pin risk isn't a CPU concern
- CeX doesn't grade CPUs like they do phones (no A/B/C rating) — they're either functional or returned

Decision: order the CeX used i5-12400 at £95. (Order pending as of session end.)

### Remaining parts

- CPU: i5-12400 (CeX £95, pending order)
- PSU: Corsair RM650e 650W (specified)
- RAM: 32GB DDR4-3200 CL16 kit (SKU TBD — any of Crucial/Corsair/G.Skill mainstream will do)
- Boot NVMe: budget 256-500GB (SKU TBD — WD Blue SN580, Crucial P3, Lexar NM610 all fine)
- HDDs: 2× Seagate IronWolf 4TB (to be purchased last)

Also flagged: motherboard has only 4 SATA ports. For expansion beyond 4 HDDs later, will need an HBA card (LSI SAS 9207-8i on eBay ~£40-60) or a SATA expansion card (JMB585-based, ~£30).

### Not doing yet

Installing the motherboard into the Node 804 case tonight. Reason: no CPU/RAM/cooler mounted yet, and every extra handling cycle is ESD/screwdriver-slip risk. Standard build order is CPU + cooler + RAM into mobo *outside* the case, then mount populated mobo into case. So mobo goes back in the anti-static bag until the CeX CPU arrives.

---

## Part 6: The Virgin Media diagnosis

### The symptom

Intermittent "connected but no internet" flapping. Every 5-10 minutes.

### Initial (wrong) diagnosis path

First analysis assumed Sky Broadband based on IP patterns in Archer AX3000 syslog:
- <ISP-IP> = "Sky DHCP"
- <ISP-IP> = "Sky DNS"
- 192.168.100.20 = "classic BT/Sky OpenReach modem management"
- WAN LED cycling = "DSL sync dropping"

All wrong. Johnny's ISP is Virgin Media with the Hub 3.0 in modem mode. Corrected:
- Virgin Media is cable/DOCSIS, not DSL — "modulation" doesn't apply
- 192.168.100.x is the Virgin Hub's own management subnet when in modem mode
- Archer syslog was showing DHCP release/renew from Virgin's DHCP server, falling back to the Hub's local subnet during disconnects

### Getting into the Hub

Virgin Hub in modem mode still has a management interface at `192.168.100.1`. Login credentials on the physical sticker (Settings password — different from Wi-Fi password).

### The DOCSIS metrics

**Downstream** (Hub 3.0, 24 bonded channels):
- Power: 1.2 - 2.2 dBmV (excellent — target -7 to +7)
- SNR: 37-38 dB (excellent — target >35)
- Modulation: 256 QAM across all channels

**Upstream** (6 bonded channels):
- Power: 29.5 - 32 dBmV (**LOW** — target 38-48)
- Symbol Rate: 5120 ksps
- T1/T2/T3/T4 timeout counters: all 0 (per-channel; event log shows one T3 event)

The low upstream power was the smoking gun.

### The Network Log

Repeating pattern every 5-10 minutes over the observation window:
- `Lost MDD Timeout` — modem stopped receiving MAC Domain Descriptor beacon
- `RCS Partial Service` — Receive Channel Set losing sync on some downstream channels
- One critical `No Ranging Response received - T3 time-out` at 12:34:33 — modem couldn't talk upstream at all
- `DCC-ACK rejected authentication failure` at 12:45:58 — Dynamic Channel Change handshake failed

### The diagnosis

Physical layer issue on Virgin's plant, not homelab-side. Combining low upstream power with repeated MDD/RCS failures points at one of:

1. **Bad connector or damaged cable** between the property and the nearest amp/node
2. **Overloaded or failing amplifier/node** in the area
3. **RF ingress** somewhere in the line (bad F-connector, water ingress, faulty splitter)

Low upstream power specifically suggests either the signal is being reflected back (mismatched impedance somewhere) or the CMTS is receiving too strongly (needs the modem to attenuate).

### What to hand to Virgin support

- Symptom: connection dropping every 5-10 minutes
- Timestamps of drops from the Hub event log (12:31, 12:34, 12:37, 12:46, 12:55, 13:01, 13:09, 13:16)
- Cable MAC: <cable-modem-MAC>
- Observation: upstream power around 30 dBmV, which seems low

Virgin engineers can pull the same metrics from their side. They should either:
1. Run a line test that shows correctable/uncorrectable errors climbing
2. Reprovision or remote-reset the modem
3. Book an engineer to check the line

### Generalisable lesson

Two useful patterns here:

**Get the ISP right before diagnosing.** IP patterns can mislead when ISPs share DHCP infrastructure or when hubs run in modem mode. Ask the user before pattern-matching.

**When a fault might be ISP-side, capture DOCSIS/DSL metrics from the modem itself.** Router-side logs show *symptoms* (WAN interface dropping). Modem-side logs show *causes* (which specific channel or handshake failed). Every UK cable/DSL modem has some form of management UI accessible on a local IP — this is the primary evidence source, and ISP support respects timestamps + Cable MAC + event log excerpts more than "my internet keeps dropping."

---

## Part 7: Lidarr remote access via Tailscale + nzb360

### The workflow goal

Add albums to Lidarr from the phone when out and about. Someone recommends an album at work → add the request → have it downloaded by the time home. Common use case.

### The options considered

**A. Web UI over Tailscale.** Zero build, works instantly. But Lidarr's admin UI is bad on mobile (small buttons, no touch optimisation).

**B. Custom API shortcut** (iOS Shortcut or Android HTTP request app). Learning value with Lidarr's REST API. But: single-album adds are the hard API path (async metadata lookup, exact-title matching that silently misses, no result picker without more code, no feedback loop — you fire the request and won't know if it grabbed until you're home).

**C. nzb360** (Android app, purpose-built for *arr stack). Full search-and-pick UI, live queue, history. Paid £5 unlock. Closed-source pointing at your tailnet with API keys — minor security concern but the endpoint isn't public, only reachable via Tailscale.

Learning APIs was a nice-to-have, not a required outcome. C wins on outcome — reliable album adds with feedback. Any API learning can happen on lower-stakes local tasks (weekly wanted-albums email, Beets/Last.fm gap analysis, dashboard scripts).

### The tailnet setup gotchas

**Wrong LXC first.** Installed Tailscale on LXC 107 initially, forgetting the IP convention (LXC 107 = qBittorrent, not Lidarr — Lidarr is LXC 106, IP 192.168.x.107). qBT container tried to auth but hung: DNS was `10.128.0.1` (AirVPN's DNS server, since qBT routes through VPN), which couldn't resolve Tailscale's `derp*.tailscale.com` bootstrap hostnames. This is expected — you can't cleanly run Tailscale in the same container that's already tunnelled through another VPN. Aborted the 107 install (stopped tailscaled, left package installed).

**LXC missing TUN device.** Started tailscaled on LXC 106, failed with `/dev/net/tun does not exist` and `Module tun not found`. Unprivileged LXCs don't get TUN device passthrough by default. Fix at the Proxmox host level:

```bash
cat >> /etc/pve/lxc/106.conf << 'EOF'
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
EOF
pct restart 106
```

Cribbed from the Navidrome LXC's config (109) — which had these lines because we hit the same issue when setting up Tailscale on Navidrome. Should have known.

**IP forwarding disabled.** First `tailscale up` printed a warning about IP forwarding being off, which blocks subnet routing. Fix:

```bash
pct exec 106 -- bash -c "echo 'net.ipv4.ip_forward = 1' >> /etc/sysctl.d/99-tailscale.conf"
pct exec 106 -- bash -c "echo 'net.ipv6.conf.all.forwarding = 1' >> /etc/sysctl.d/99-tailscale.conf"
pct exec 106 -- sysctl -p /etc/sysctl.d/99-tailscale.conf
```

### The subnet router pattern

Rather than installing Tailscale on every LXC that needs remote access, ran `tailscale up` on Lidarr with `--advertise-routes=192.168.x.0/24`. Approved the subnet in the Tailscale admin console. Result: phone (on Tailscale) can reach *any* device on the 192.168.1.x LAN through Lidarr as a jump point.

Also disabled key expiry on the Lidarr node in Tailscale admin (default is 180 days — annoying for always-on servers).

### Testing from phone

Phone on cellular, Tailscale connected. Browsed to `http://100.x.x.x:8686` — Lidarr web UI loaded. Tailnet routing confirmed working.

Installed nzb360 from Google Play, configured Lidarr: Host `100.x.x.x`, Port `8686`, API Key from Lidarr Settings → General. Test connection succeeded.

Also configurable in nzb360 (deferred): qBittorrent at 192.168.x.107:8080 (reachable via subnet routing), Prowlarr at 192.168.x.105:9696.

### Generalisable lesson

For remote access to multiple LAN services, Tailscale's subnet router pattern is cleaner than installing Tailscale in every container. One node advertises the LAN, everyone else reaches through it by regular LAN IPs.

Also: DNS problems and TUN passthrough are the two most common Tailscale-in-LXC failures. Check both before assuming the tailnet is broken.

---

## Part 8: More Beets imports

Cleared the backlog of albums sitting in incoming as full-CD FLAC+cue image rips, waiting to be split into per-track FLACs and imported.

### The cue split script

`~/repos/lemonlab/scripts/split-flac-albums.sh` — walks `/mnt/music/incoming/`, finds folders with a single continuous FLAC + a matching cue, runs `shnsplit` to break into per-track files. Skips folders in a MANUAL_SKIP array and folders already in Beets library.

Runs in dry-run mode by default. `./split-flac-albums.sh run` to execute.

### The Sol Niger Within edge cases

Fredrik Thordendal's Special Defects — Sol Niger Within had 6 different pressings in the incoming folder (Avalon Japan, Nuclear Blast Germany, two UAE Sweden variants, Relapse US Version 3.33, Metal Mind Poland Remaster). Decided to keep 3:
- 1997 Nuclear Blast (canonical original)
- 1999 Version 3.33 (extended/reworked — different content)
- 2010 Remastered (modern master of original)

Deleted the other 3.

Split attempt on the 3 kept pressings hit one failure: **Nuclear Blast cue had 29 INDEX entries under a single TRACK 01**, rather than 29 separate TRACK entries. This is a legitimate rip choice for a "one continuous piece" album — the CD had internal INDEX markers for sub-sections while the actual audio is one long track. shnsplit refuses this format ("no split points given"). Deleted Nuclear Blast (same album content is on the 2010 Remaster anyway).

### The Contortionist Intrinsic deferral

Already covered in Part 4. Left both editions un-imported until MB voting on the typo fixes completes (~Sep 25-26).

### Successful imports this batch

- Children of Bodom - Are You Dead Yet? (9-track EU pressing — the 11-track US/GB pressing has 2 bonus tracks; the source rip was the 9-track version, matched cleanly)
- Deadlock - Hybris (11 tracks + 2 bonus tracks)
- Sol Niger Within Version 3.33 (28 tracks)
- Sol Niger Within (2010 Remaster) (29 tracks)
- Dream Theater - Train of Thought (7 tracks — the actual 2003 studio album, separate from the existing 2021 Instrumental Demos archive release Beets already tracked)
- ForTiorI - Triton (16 tracks — was on disk in library/album/ but not in Beets DB; imported the existing library folder rather than the incoming duplicate)

### Beets import config gotcha

Discovered `import: copy: no, move: no` in config. This means Beets tracks files at their original incoming paths — doesn't copy or move them into library. After import, everything sits where it was, still in incoming. `beet move` afterwards relocates to canonical library paths per the path template.

Two-step pattern:
1. `beet import -tI /path/to/incoming/folder` (tracks in place)
2. `beet move` (relocates to library)

Verified with hardlink counts: files with `stat -c '%h'` > 1 are in library (Beets hardlinked or moved), = 1 means still incoming-only.

### Post-batch state

- Beets DB: 2537+ tracks
- Filesystem: 2788 FLACs in library
- Incoming: empty except `.temp/` (qBT's in-progress downloads)

---

## Still to do

- Order the CeX i5-12400 (£95, pending)
- Remaining NAS purchases: PSU, RAM, boot NVMe, then HDDs last
- Contortionist Intrinsic — re-import both editions after MB voting on Sollipsis/Schematics completes (~Sep 25-26)
- Chimaira Special Editions — need MB match for Special Limited Edition (2005) and Impossibility of Reason Special Edition 2CD (2003); currently sitting as Lidarr Unmapped Files
- Spider-Man 2 OST — Various Artists compilation, needs `beet import --comp` or singleton handling
- Call Virgin Media 150 or 0345 454 1111 with the DOCSIS event log timestamps and Cable MAC
- Fix `split-flac-albums.sh` Skip B logic for `[catalog code]` suffixes in cue album titles
- Systematic scan for broken Whipper rips (`.flac.part` files)
- 2nd Pi-hole for DNS redundancy (deferred again)
- ISC2 CC study — November access deadline is real
- CV rewrite for IT/SOC track
- Job listings research (20-30 across bridge and pure helpdesk/SOC roles)

---

## Skills exercised this arc

- **Nuclear reset as diagnostic tool** — when a cache invalidation puzzle has too many possible causes, wiping SQLite state and rescanning is often faster than tracing which cache was stale.
- **Reading DOCSIS event logs** — the language ("Lost MDD Timeout", "RCS Partial Service", "T3 time-out", "DCC-ACK rejected") is opaque until you understand it maps to specific layers of the cable modem handshake. Once you can read the log, ISP support becomes evidence-based conversation rather than a support-ticket beg.
- **Choosing between paradigms** — Beets vs Lidarr conflict wasn't a bug to fix; it was two tools designed around incompatible mental models. The right choice was accepting that one had to give (Beets' categorical folders), not trying to make both work perfectly.
- **Pressure-testing "learning" as goal justification** — the API script for Lidarr remote access was appealing partly because "learning APIs is cool." But learning APIs isn't the actual outcome; reliable album adds is. Separating the two lets you pick the right tool for each (nzb360 for outcome, side projects for API learning).
- **Tailscale subnet router** — cleaner pattern than installing Tailscale everywhere. One entry point advertises the LAN, phone reaches every service by regular LAN IP.
- **rsync --delete danger** — `--delete` removes files in destination that don't exist in source. Running multiple rsyncs with `--delete` to the same destination wipes each previous copy. Johnny caught this before firing. Would have lost 3 of 4 backup folders.
