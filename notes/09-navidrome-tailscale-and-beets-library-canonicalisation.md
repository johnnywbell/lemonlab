# LemonLab: Navidrome Remote Streaming, DNS Estate Audit, and Beets Library Canonicalisation

*Marathon Friday session that started with a phone-can't-reach-my-music complaint and ended eleven hours later with remote FLAC streaming working from anywhere on 4G, plus roughly 77 albums canonically tagged with embedded artwork through Beets. Fixed a class of DNS bug affecting one LXC and could have affected more. Submitted a MusicBrainz community edit correcting real typos in a well-known album's tracklist. Made several mistakes worth logging — wrong pricing quotes, wrong config values, wrong flag names — that are more useful captured than glossed over.*

---

## Where we started

Previous session (`08-nfs-storage-and-end-to-end-pipeline.md`) had the full *arr music acquisition pipeline working end-to-end, but only from the Ubuntu desktop. The library was locked to the LAN. Question that opened this session: how do I stream this library to my phone when I'm not home?

By end of today: Navidrome running in its own LXC, reading the same NFS-backed library, exposed to the phone via Tailscale so that `http://navidrome:4533` resolves and streams on any network — verified on 4G. Beets installed on the Ubuntu desktop and ~77 albums across 15 artists imported into MusicBrainz-canonical tags with embedded artwork. A submitted MusicBrainz edit correcting real typos in Chimaira's Intrinsic tracklist. And a growing appreciation that fatigue makes end-of-session errors, so knowing when to stop matters.

What follows is the sequence of decisions, gotchas, and generalisable patterns — plus the errors, because the errors are where the real learning lives.

---

## Part 1: Navidrome LXC deployment

Music streaming from a homelab has two architectural questions before you install anything:

1. **Where does the music live**, and does the streamer need write access?
2. **How does the phone reach the streamer** when off-network?

### Read-only bind mount, not NFS

Navidrome only reads its library. It doesn't need write access. This matters for the same UID-mapping reasons the previous session covered — every additional writer means another point where unprivileged LXC UIDs and NFS `all_squash` mappings can go wrong.

Existing pattern from Lidarr (106) and qBittorrent (107): NFS export from Ubuntu → Proxmox host mounts it → bind-mount into each LXC. Same pattern here, but with `ro=1` on the bind mount:

```
mp0: /mnt/music,mp=/mnt/music,ro=1
```

Compromised Navidrome can't touch the music files. Lidarr and qBittorrent need `rw`; Navidrome doesn't. Locking it down means one less blast radius.

### The IP convention

Existing convention across the estate: LXC ID + 1 = last octet of IP (LXC 100 → .101, LXC 108 → .109). Navidrome LXC 109 → .110. Self-documenting and predictable.

Set as static inside Proxmox (`Network → eth0 → Static: 192.168.x.110/24`) rather than as a router-side DHCP reservation. Matches the pattern used for other LXCs. Trade-off: if the LXC range collides with the router's DHCP pool, another device could theoretically be assigned .110 — worth ensuring the router's pool starts higher than the LXC range.

### The RAM sizing question

Navidrome idles under 100MB. Scan operations spike to ~300MB with a large library. Bare LXC + apt operations can spike higher during package installs. Went with 512MB memory + 512MB swap. Enough for steady state, tight for apt operations — the ffmpeg install caused what looked like a freeze but turned out to be legitimate CPU-bound work churning through 500MB of dependency downloads.

**Rule of thumb for LXCs running a single lightweight service:** whatever the service uses at steady state, plus 300-400MB headroom for apt/dpkg operations. If package installs feel painful, bump memory not swap — swap thrashing under apt is worse than the install itself.

### The Navidrome install: no official apt repo

Assumed Navidrome had an official Debian apt repository (many self-hosted apps do). Attempted install via a URL I'd seen in older documentation — 404. **Navidrome doesn't have an official apt repository.** The install methods are:

1. Docker/Podman container
2. Pre-built binary from GitHub releases (what we used)
3. Build from source

For an LXC dedicated to Navidrome, the binary approach is cleanest:

```bash
install -d -o root -g root /opt/navidrome
install -d -o root -g root /var/lib/navidrome
cd /tmp
VERSION=0.64.0
wget "https://github.com/navidrome/navidrome/releases/download/v${VERSION}/navidrome_${VERSION}_linux_amd64.tar.gz"
tar -xzf navidrome_${VERSION}_linux_amd64.tar.gz -C /opt/navidrome
```

Then a systemd unit at `/etc/systemd/system/navidrome.service` with `User=navidrome, Group=navidrome`, and a `useradd -u 1000` to match the NFS squash UID.

**Pattern for anyone else's homelab:** don't trust old blog posts about "apt install [service]" — many services have moved away from managing apt repositories because it's operational overhead they'd rather skip. Check the official docs' install page before adding apt sources.

### The tag-along IPv6 problem

First `apt update` on the new LXC returned tens of "Network is unreachable" errors, all with IPv6 addresses (`2a04:4e42:...`). We'd disabled IPv6 on the LXC's network config (Static/None) but Debian's apt still resolves AAAA records first, tries them, and fails without falling back cleanly.

Fix:

```bash
echo 'Acquire::ForceIPv4 "true";' > /etc/apt/sources.list.d/99force-ipv4.conf
```

**This is worth baking into a base LXC setup habit.** Every new unprivileged LXC we create with IPv6 disabled at the network layer will hit this. Adding it after the fact means an initial confused apt session for the person who deploys the next LXC. A five-line script that gets run on every new LXC (or a snippet embedded in the Debian template) would prevent this.

### The Proxmox firewall trap

Ticked "Firewall" on the Network tab during LXC creation without thinking. Proxmox firewall + no rules = **default deny inbound**. Navidrome bound to `0.0.0.0:4533`, curl from localhost worked, curl from Proxmox host timed out silently.

Signature: **"connection timed out"** (not "connection refused"). Refused means "port is open but nothing's listening"; timed out means "firewall silently dropped the SYN." Learning to distinguish these two error types saves debugging time.

Diagnosis:

```bash
pct config 109 | grep firewall
```

Compared to a working LXC:

```bash
pct config 107 | grep firewall
```

109 had `firewall=1`, 107 had no firewall clause. Untick the box in Proxmox UI, reboot the LXC.

**Pattern:** when deploying new services, compare the container's config against a known-working peer. Differences in the network stanza are prime suspects for connectivity problems.

---

## Part 2: The recurring "SSH freeze" that wasn't

Throughout the day, SSH sessions to the new LXC appeared to freeze during heavy operations — ffmpeg install, Beets imports, long tag operations. Each time, the terminal stopped producing output for minutes. Each time, we'd `pct enter` from the Proxmox host as a bypass.

By end of day, the pattern was clear: **SSH wasn't actually freezing.** Two things were being conflated:

1. **Grep buffering**: `ssh -v navidrome 2>&1 | grep -iE "alive|keepalive"` looked frozen but was working — grep buffers output until enough accumulates or the command exits. During a heavy operation with no keepalive matches, no output appears.

2. **Heavy install output overwhelming the terminal**: ffmpeg install produces thousands of lines. The terminal appeared to stall because the display can't keep up with the stream, not because SSH itself was hung.

Only diagnosis that mattered:

```bash
time ssh -o BatchMode=yes -o ConnectTimeout=10 navidrome true
```

Returned 0.41 seconds. SSH was working the whole time.

### SSH keepalive as belt-and-braces

Added to `~/.ssh/config` on Ubuntu desktop:

```
Host *
    ServerAliveInterval 30
    ServerAliveCountMax 3
    TCPKeepAlive yes
```

Wildcard block at the bottom, applies to every SSH connection. Doesn't fix the "buffering makes it look frozen" problem — nothing does — but does prevent genuine idle-connection drops that could happen during long-running remote commands or after network wobbles.

**Pattern worth internalising:** before assuming an SSH session is hung, run a parallel `time ssh <host> true` from another terminal. If that returns fast, the "hung" session isn't hung — it's either buffering, or waiting on something that appears silent. Killing and reopening SSH sessions can lose in-progress work; better to diagnose first.

---

## Part 3: DNS audit and Tailscale MagicDNS interactions

Discovered by accident. New Navidrome LXC's `/etc/resolv.conf` contained:

```
# --- BEGIN PVE ---
search tailXXXXXX.ts.net
nameserver 100.x.x.x
nameserver fd7a:115c:a1e0::53
# --- END PVE ---
```

Those are Tailscale's MagicDNS nameservers. But Tailscale wasn't installed on the LXC yet — how did they get there?

**Answer:** Proxmox creates new LXCs by copying `/etc/resolv.conf` from the host into the container. The Proxmox host has Tailscale installed with MagicDNS accepted, so the host's `/etc/resolv.conf` points at Tailscale's resolver. Every new LXC inherits this. DNS fails until Tailscale is installed or DNS is explicitly reconfigured.

### The audit across all 10 LXCs

```bash
for id in 100 101 102 103 104 105 106 107 108 109; do
  echo "=== LXC $id ==="
  pct exec $id -- cat /etc/resolv.conf 2>/dev/null
done
```

Findings sorted by category:

- **Correct (Pi-hole primary, router or Cloudflare fallback)**: pihole (100), uptime-kuma (101), homepage (102), prometheus (103), grafana (104), flaresolverr (108)
- **AirVPN DNS by design** (correct — these route all traffic through VPN, DNS must not leak): prowlarr (105), qbittorrent (107)
- **Broken**: lidarr (106) had Pi-hole only, no fallback — technically works but fragile if Pi-hole is down
- **Broken**: navidrome (109) had Tailscale MagicDNS (100.x.x.x) — worked accidentally through Tailscale's own resolver, but depended on Tailscale being up for basic DNS

### Fixing lidarr

Simple: Proxmox UI → LXC 106 → DNS tab → `192.168.x.101 1.1.1.1` → reboot.

### Fixing navidrome — and the MagicDNS decision

Two options:

**A. Leave Tailscale managing DNS** — MagicDNS names (`http://navidrome:4533`) resolve from inside the LXC. But LXC's DNS depends on Tailscale being up.

**B. Take DNS back from Tailscale** — LXC uses Pi-hole; Tailscale still handles transport. MagicDNS names don't resolve *inside the LXC*, but the LXC doesn't need to resolve its own hostname.

Went with B:

```bash
tailscale set --accept-dns=false
```

**Critical insight**: MagicDNS resolution happens on the *client* device (the phone), not the *server* device (the LXC). The phone's Tailscale client resolves `navidrome` to the LXC's tailnet IP; the LXC never needs to resolve its own name. Taking DNS back from Tailscale on the LXC doesn't break the phone's ability to reach `http://navidrome:4533` — that still works, because the phone's DNS knows how to resolve it.

**Pattern:** understanding which end of a network path needs to know what is worth pausing on. In Tailscale specifically, DNS overrides are a per-node decision; you can leave phones and laptops using MagicDNS while servers use whatever their organisation's DNS is. Not all-or-nothing.

### The wider audit finding

Two other LXCs (lidarr, flaresolverr) had the `search tailXXXXXX.ts.net` line but no Tailscale nameservers. Harmless — search domains just tell the resolver "append this if the query is unqualified" — but confirmed the Proxmox-host-DNS-leak pattern was in fact estate-wide. Every LXC created after Tailscale was installed on the host got at least the search domain inherited.

**Would have caught this earlier if `/etc/resolv.conf` was part of a standard post-provisioning check.** Adding "verify DNS config" to a post-create checklist would prevent this class of issue. Or better: fix the Proxmox host's `/etc/resolv.conf` to use real DNS servers, so future LXCs inherit correct config from the start.

---

## Part 4: Beets architecture and installation

Original problem: Navidrome UI showed placeholder "blue vinyl" cover art on ~30% of albums because those FLACs had no embedded artwork and no `cover.jpg` alongside them. Manually fetching artwork per-album is tedious; something needs to do it programmatically. Also — Strawberry has been showing duplicate artist entries (Lamb of God vs Lamb Of God vs LAMB OF GOD) caused by tag inconsistency across albums.

Beets solves both problems: it identifies each album against MusicBrainz canonical, rewrites tags to match, and fetches missing artwork.

### The three modes of Beets, and choosing Mode 2

Beets can operate in three ways:

**Mode 1: Full library management.** Beets moves files to a canonical path structure (`Artist/Album/track.flac`), fetches everything, becomes the source of truth. Best for from-scratch libraries.

**Mode 2: Tag in place.** Beets rewrites tags but doesn't move files. Coexists with Lidarr's existing folder layout.

**Mode 3: Targeted commands only.** Beets is a tool you invoke for specific fixes (fetch this artwork, dedupe these tags), never a library manager.

Went with Mode 2. Reasoning:

- Files already exist in Lidarr-compatible paths; moving them would break Lidarr's tracking
- Lidarr writes new downloads; if Beets moved them post-import, Lidarr's next scan would think they went missing
- Mode 2 gets the tag/artwork benefits without disrupting existing infrastructure

Config:

```yaml
import:
  copy: no
  move: no
  write: yes
```

**The `copy: no move: no` combination is what makes this Mode 2** — most Beets tutorials assume Mode 1 and set neither.

### Where Beets lives

Two options considered:

**Beets in an LXC** — matches the rest of the lab pattern. But Beets is a manual-invocation tool, not a service. LXC would be over-engineering.

**Beets on Ubuntu desktop** — where the files physically live and where Whipper already runs for CD ripping. Direct filesystem access, no NFS write concerns, no UID mapping problems.

Went with Ubuntu desktop. Beets is one of very few things it makes more sense to run on a workstation than a server, precisely because you're invoking it interactively for tagging decisions.

### Installation via pipx on Ubuntu 26.04

Ubuntu 26.04 enforces PEP 668 (externally-managed environments): you can't `pip install` system-wide anymore. Options are venvs, `--break-system-packages`, or pipx.

pipx is the right tool for CLI apps. It creates an isolated venv per tool, exposes the CLI on your PATH, and keeps everything off system Python.

```bash
sudo apt install -y pipx ffmpeg imagemagick
pipx ensurepath
pipx install beets
pipx inject beets requests pylast pyacoustid mutagen
sudo apt install -y libchromaprint-tools
```

`pipx inject` adds Python packages to an existing pipx-installed tool's venv. Beets plugins have varying dependencies; injecting them into Beets' own venv keeps them isolated from anything else on the system.

`libchromaprint-tools` provides the `fpcalc` binary that Beets' `chroma` plugin uses for audio fingerprinting.

---

## Part 5: The Beets configuration journey — what I got wrong

Multiple config errors during this session, worth logging honestly because each one taught something.

### Error 1: Wrong colour name

Copied `text_highlight_minor: gray` into the config from a docs example. Beets rejected it with a long list of accepted values. `gray` isn't valid; `darkgray` and `lightgray` are.

**Pattern:** YAML configs with enum values fail with helpful error messages that list valid options. Read the error rather than assuming your value is a typo.

### Error 2: Threshold too tight

Initial config set `strong_rec_thresh: 0.04`. This is *extremely* tight — Beets refused to auto-match even a perfect Whipper rip with valid MusicBrainz IDs (Otep - Sevas Tra). Log showed:

```
Album ID match recommendation is 0
```

"0" here means "insufficient confidence to recommend," not "zero matches." Loosened to Beets default of `0.1` and matching worked immediately.

**Pattern:** default values in mature tools are usually calibrated by people who know the tool. If you're tightening defaults without a specific reason, you're probably overcorrecting.

### Error 3: Wrong `--pretend` semantics

Told the user `-p` was the pretend flag. In Beets 2.x, `-p` = `--resume`. The actual pretend flag is `--pretend` with no short form. And `--pretend` in modern Beets is weaker than I described — it prints files it would scan but doesn't show tag diffs.

The correct "safe first run" workflow is not `--pretend`; it's running normal interactive `beet import` and pressing `S` (skip) on any prompt you don't want to commit.

**Pattern:** flag semantics change between major versions of tools. Cross-checking against the specific version's `--help` beats memory.

### Error 4: `musicbrainz` plugin confusion

Log line during a failed match:

```
chroma: musicbrainz plugin not enabled; acoustid matches will not produce candidates
```

I interpreted this as "add `musicbrainz` to your plugin list." Wrong — MusicBrainz support is built into Beets core, not a plugin. That log line is chroma's internal check for a bundled sub-integration, not user-facing configuration guidance.

Actual cause of the match failures was the tight threshold from Error 2.

**Pattern:** error messages sometimes describe internal states rather than user actions. Reading them as "here's what you need to do" can lead you down wrong paths. When a suggested fix doesn't help, doubt the diagnosis before doubling down.

### Error 5: `preferred: media:` breaking valid matches

Config included:

```yaml
preferred:
  media: ['CD', 'Digital Media']
```

MusicBrainz stores media types per release. When a release's media type wasn't in the preferred list (e.g. "Enhanced CD", "12" Vinyl"), Beets penalised the match heavily even when track counts and MBIDs were exact matches. Commenting out the whole `preferred` block restored matching.

Added back later only `countries: ['GB', 'US']` and `original_year: yes`. Left `media` out entirely.

**Pattern:** overly specific "preferred" lists in matching systems are a common own-goal. Any restriction is a penalty on releases outside it. Better to leave preferences off and rely on the underlying match algorithm.

### The final working config

After iteration:

```yaml
directory: /mnt/music/library
library: ~/.config/beets/library.db

import:
  copy: no
  move: no
  write: yes
  autotag: yes
  quiet_fallback: skip
  timid: yes
  log: ~/.config/beets/import.log

match:
  strong_rec_thresh: 0.1
  medium_rec_thresh: 0.25
  rec_gap_thresh: 0.25
  preferred:
    countries: ['GB', 'US']
    original_year: yes

plugins:
  - fetchart
  - embedart
  - scrub
  - edit
  - lastgenre
  - chroma
  - missing
  - duplicates
  - info
  - fromfilename

fetchart:
  auto: yes
  sources: [filesystem, coverart, itunes, amazon, albumart]
  minwidth: 500
  maximum_height: 1500
  maximum_width: 1500
  enforce_ratio: yes
  cover_names: cover front folder

embedart:
  auto: yes
  maxwidth: 1000
  compare_threshold: 50

scrub:
  auto: yes

lastgenre:
  auto: yes
  source: album
  count: 3
  api_key: [redacted]
```

---

## Part 6: Mass import — patterns discovered

77 albums imported across 15 artists by end of session. Roughly two-thirds auto-applied at high confidence; the remaining third needed some manual intervention. Documenting the recurring patterns because they'll repeat across the remaining 100+ albums.

### Backup discipline before mass changes

Full rsync backup before any Beets writes:

```bash
rsync -av --info=progress2 /mnt/music/library/ /mnt/music/library-backup-$(date +%Y%m%d)/
```

95GB, took ~10 minutes on the WD Blue. Free space was 753GB, so trivial. Also snapshotted Lidarr's and Navidrome's SQLite databases as pre-Beets copies.

Never had to use the backup. That's the ideal outcome — safety net exists, safety net is never triggered.

**Pattern:** the cost of "just in case" backup for bulk operations is small; the cost of not having one when something goes wrong is enormous. Do it every time.

### Handling reissue and edition ambiguity

The recurring failure mode: Beets matches a Deluxe/Remastered/Special edition to the standard version of the same album, because the standard version's tracklist is a subset of the deluxe and matches highly on the shared tracks.

Concrete examples from today:
- **Trivium - Vengeance Falls (2023 Remaster)** — folder had 10 tracks, all standard Vengeance Falls candidates showed 11. Beets matched to standard 2013 at 74.8%. Needed manual MBID hunt on MusicBrainz to find the 2023 remaster (`d84a798c-3252-415f-abd1-8ae64bf6434b`, 10 tracks).
- **Lamb of God - Ashes of the Wake** — folder had 18 tracks (20th anniversary reissue with pre-production demos, remixes, live). Beets matched to standard 11-track UK Epic 2004 at 77.1%, leaving 7 tracks unmatched. Manual MBID hunt found the XW 18-track anniversary edition.
- **The Contortionist - Intrinsic (Deluxe)** — Beets matched to standard release, wanted to strip "(Deluxe Edition)" from album title.

### The MusicBrainz hunt pattern

For any album where Beets picks the wrong edition, the diagnostic is a direct MusicBrainz API query:

```bash
curl -s "https://musicbrainz.org/ws/2/release?query=release%3A%22ALBUM%22+AND+artist%3A%22ARTIST%22&limit=25&fmt=json" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); \
    [print(f\"{r['id']} | {r.get('date','?')} | {r.get('country','?')} | {r['title']} | {r['media'][0].get('track-count', '?')}tracks | {r.get('disambiguation','')}\") \
     for r in d['releases']]"
```

Lists every release matching the album/artist with release date, country, track count, and disambiguation label. Find the one that matches your file count. Then in Beets, press `I` (Enter Id), paste the MusicBrainz release ID, Beets fetches and re-attempts the match.

**Pattern:** any editionally-ambiguous album name (Deluxe, Special, Anniversary, Redux, Remastered, Expanded) needs this hunt. Watch for these keywords in folder names.

### MusicBrainz has typos too

Intrinsic by The Contortionist showed two proposed renames:
- `Solipsis` (correct) → `Sollipsis` (typo — double L is wrong)
- `Dreaming Schematics` (correct) → `Dreaming Schematic` (missing plural)

Verified against Wikipedia and Discogs — MusicBrainz's data was wrong. Submitted an edit to fix both track titles on both the standard and Deluxe releases.

Skipped the Beets import until the edits are accepted, added to a "re-import later" list.

**Pattern:** treat MusicBrainz as canonical but not infallible. When something looks wrong, check a second source. Community submission is the correct fix, not local workaround.

### The 87.6% "clean" match

Chimaira - Resurrection matched cleanly at 87.6%. Diffs were pure capitalisation:

- `Pleasure In Pain` → `Pleasure in Pain`
- `No Reason To Live` → `No Reason to Live`
- `Killing The Beast` → `Killing the Beast`

MusicBrainz canonical uses English title case rules: prepositions and articles (`in`, `to`, `the`, `of`, `for`) stay lowercase within track titles. Beets was correcting inconsistent capitalisation from the original tags to canonical form. This is exactly the tag cleanup we wanted.

**Pattern:** don't skip an album just because there are diffs. Diffs that fix inconsistency toward a canonical standard are the point.

### Batching with `timid: no`

Started the session with `timid: yes` — Beets asks for confirmation on every album, even 100% matches. This works for the first 20 albums when you're learning the tool. It becomes fatigue-inducing by album 40.

Flipped to `timid: no` for System of a Down + Slipknot + SikTh (12 albums):

```bash
sed -i 's/timid: yes/timid: no/' ~/.config/beets/config.yaml
```

Strong matches auto-applied silently; ambiguous ones still prompted. Only one manual selection needed across 12 albums (SikTh - The Future in Whose Eyes?).

**Pattern:** timid mode is training wheels. Once you trust the tool and the library, non-timid mode with a tight `strong_rec_thresh` gives speed on obvious matches while retaining safety on ambiguous ones. For a long tail of one-and-two-album artists, this is the right setting.

### Discovering a broken Whipper rip

Metallica's artist folder had a `Metallica/Metallica/` subfolder containing only:
- A 0-byte `.part` file
- A `.toc` file

**Aborted Whipper rip.** Whipper reads the disc's Table of Contents first, then writes track files. This one got as far as the TOC read, then failed on the first track (likely disc read error), left the partial state behind, and was never cleaned up.

The working copy (`Metallica (1991)/`) had been separately grabbed by Lidarr from a torrent. Both folders coexisted. Beets only imported the working one.

Deleted the ghost folder. **Systematic question worth investigating in a future session:** are there other broken Whipper rips scattered through the library? A quick scan for folders containing `.part` files or having no `.flac` files would find them:

```bash
find /mnt/music/library -type d -exec sh -c '
  if ! ls "$1"/*.flac >/dev/null 2>&1; then echo "$1"; fi
' _ {} \;
```

**Pattern:** ripping tools should validate their own output before returning success. Whipper didn't, or its failure was silent enough that a folder with no audio was left behind and forgotten. Any rip workflow should include a post-rip sanity check ("does this folder actually have all N expected tracks?").

---

## Part 7: MusicBrainz Picard Album ID vs Beets' matching threshold

Worth calling out separately because it took an hour to diagnose.

Whipper rips include MusicBrainz IDs in the FLAC tags — every ID: album, track, artist, release group. Beets should be able to jump straight to the canonical release using these IDs, skipping fuzzy matching entirely.

But early in the session, Beets refused to match even a perfect Whipper rip (Otep - Sevas Tra). Verbose logs showed:

```
Searching for discovered album ID: 26b922bd-a931-4938-93f5-b9a09d227c10
Album ID match recommendation is 0
```

The album ID was extracted correctly. MusicBrainz returned data. Beets rejected the match anyway.

Root cause: the `preferred: media:` restriction combined with the tight `strong_rec_thresh: 0.04` was penalising the match to zero recommendation strength. Beets requires *both* a valid ID *and* a passing recommendation score to auto-match. Even a perfect ID match got zero points if the release's media type wasn't in the preferred list.

Fix: remove `media` from preferred, loosen threshold to 0.1.

**Pattern:** Beets' matching is not a single "does this match" check — it's a scored composition of many sub-checks (ID, tracks, durations, country, media, year, etc.), each contributing to a total. Restrictions that seem "safe defaults" can zero out otherwise-perfect matches. Understanding this requires reading Beets' source (or its verbose logs at `-vv`) rather than trusting intuition.

---

## Part 8: MusicBrainz community contribution

Two edits submitted:
1. Chimaira - Intrinsic (standard release, MBID `cc50bfa2-...`): fix tracks 6 and 9
2. Chimaira - Intrinsic (Deluxe Edition, MBID `c6ebf55e-...`): fix tracks 6, 9, and 11

Edit notes cited Wikipedia's tracklist as source. Standard MusicBrainz voting period is 7 days for basic corrections; simple typo fixes often accepted faster.

**Community benefit:** every future user who tags Intrinsic gets correct data. Every future Beets run against this album auto-matches with correct titles instead of overwriting good tags with typos. One person's afternoon fixes something for everyone.

**Pattern:** when a canonical data source has errors, the correct fix is to submit corrections upstream, not to work around them locally. Local workarounds don't propagate; upstream fixes do.

---

## What's actually running now

Substantial changes since last session:

- **Navidrome LXC 109 (.110)**: unprivileged Debian 13, 512MB RAM, static IP, read-only bind mount of `/mnt/music`, Navidrome 0.64.0 as systemd service running as UID 1000
- **Tailscale on Navidrome LXC** with `--ssh --hostname=navidrome --accept-routes`, key expiry disabled
- **Tailscale MagicDNS override** via `tailscale set --accept-dns=false` on the LXC — Pi-hole handles DNS instead
- **Phone → Tailscale → Navidrome verified end-to-end** on 4G, playback working
- **DNS on Lidarr LXC 106** — added Cloudflare fallback to Pi-hole primary
- **SSH keepalive** in `~/.ssh/config` on Ubuntu desktop, wildcard block for all hosts
- **`Acquire::ForceIPv4`** in Navidrome LXC's apt config
- **Beets 2.14.1 on Ubuntu desktop** via pipx with 10 plugins configured
- **Last.fm API key** for lastgenre plugin
- **~77 albums, ~700+ tracks** canonically tagged with embedded artwork
- **Full library backup** at `/mnt/music/library-backup-20260918/` (95GB)
- **Beets library database** at `~/.config/beets/library.db`

Bitwarden entries added:
- `Navidrome admin - kinglemon`
- `Last.fm - kinglemon` with API key custom field
- `LXC 109 navidrome root`
- `MusicBrainz - kinglemon` (already existed from Whipper session)

MusicBrainz edits submitted:
- Intrinsic (standard) track title corrections
- Intrinsic (Deluxe Edition) track title corrections

---

## Deferred items

**Beets-specific:**
- Re-import Contortionist - Intrinsic (standard) after MB edit accepted (~7 days)
- Re-import Contortionist - Intrinsic (Deluxe Edition) after MB edit accepted (~7 days)
- Clean up Chimaira - The Impossibility of Reason: delete duplicate tracks (MD5-confirmed identical), decide fate of unnamed bonus tracks, re-import
- Investigate why chroma and embedart error on some 16-bit FLACs — cosmetic bug, non-blocking
- Rename Trivium's `Vengeance Falls (2013)/` folder to reflect its actual 2023 Remaster content

**Beets pipeline remaining scope:**
- 4-album tier: Rammstein, Periphery, Otep (3 remaining), Korn, Cloudkicker — ~19 albums
- 3-album tier: 8 artists — ~24 albums
- 2-album tier: 15 artists — ~30 albums
- 1-album tier: 32 artists
- Non-`album/` folders untouched: `ep/`, `live/`, `compilation/`, `soundtrack/`

Approximately 100+ albums remaining, plus the release-type subfolders.

**Next-session config plan for the long tail:**

```yaml
match:
  strong_rec_thresh: 0.05

import:
  timid: no
```

Tighter auto-apply threshold (0.05 vs current 0.1) combined with non-timid mode gives speed on the obvious matches and forces prompts only on genuine ambiguity. Right settings for batching 60+ single-and-double-album artists.

**Infrastructure hygiene worth batching:**
- Add `Acquire::ForceIPv4` to Proxmox's LXC template or a post-provision script, so future LXCs don't hit the IPv6 apt hang
- Fix the Proxmox host's `/etc/resolv.conf` to not leak Tailscale MagicDNS to new LXCs
- Add a post-provision checklist for new LXCs: check DNS, check firewall, verify apt update works
- Systematic check for other broken Whipper rips (folders with `.part` files or no FLACs)

**Non-Beets outstanding work (higher priority than more Beets):**
- NAS build hardware ordering (motherboard, CPU, PSU, RAM, NVMe, 4× 4TB drives)
- ISC2 CC by November — primary priority; homelab is meant to be a break from cert study
- CV rewrite for IT/SOC-track framing
- Job listings research (20-30 listings across bridge and pure helpdesk/SOC roles)
- Sparky job (Cat6, socket upgrades, ONT relocation) — spec ready

---

## Things worth reading further

- **Navidrome documentation** — [www.navidrome.org/docs](https://www.navidrome.org/docs) — covers Subsonic API compatibility, transcoding profiles, and configuration reference. Worth reading the transcoding section specifically before serving remote users; default profiles cover most use cases but the mobile Opus setup is where bandwidth savings live.
- **Beets documentation** — [beets.readthedocs.io](https://beets.readthedocs.io) — the plugin reference is the important part. Each plugin's own page describes its config options and interactions with core Beets. The `chroma` and `lastgenre` pages explain the API key setup that isn't covered in the main install guide.
- **MusicBrainz Picard vs Beets** — Beets is Picard-plus-a-library-database. If you understand Picard's tagging philosophy, Beets is Picard's tagging engine with SQLite for tracking what you own and CLI for automation. Worth reading MusicBrainz's own comparison at [wiki.musicbrainz.org](https://wiki.musicbrainz.org).
- **Tailscale MagicDNS documentation** — [tailscale.com/kb/1081/magicdns](https://tailscale.com/kb/1081/magicdns) — specifically the `--accept-dns` flag and its interactions with node-level DNS. The behaviour where phones get MagicDNS but servers don't is the intended architecture, not a workaround.
- **The Beets manual match workflow** — [beets.readthedocs.io/en/stable/reference/cli.html#import](https://beets.readthedocs.io/en/stable/reference/cli.html#import) — the keys and their semantics (`A`, `M`, `S`, `U`, `I`, `E`, `B`) are documented here. Worth memorising for anyone doing more than a handful of imports.
- **MusicBrainz editing guidelines** — [wiki.musicbrainz.org/Style](https://wiki.musicbrainz.org/Style) — before submitting community edits, worth understanding the style rules so your corrections don't get voted down for violating existing conventions.

---

## Concepts that came up in passing worth knowing about

- **Connection refused vs connection timed out.** Refused = TCP reached the host and got a "no service listening" response. Timed out = TCP got no response at all, packets silently dropped. First is application-layer, second is firewall or routing. Distinguishing them saves debugging time.
- **Subsonic API and its ecosystem.** Navidrome exposes the Subsonic API — a documented protocol from the (now defunct) Subsonic media server. Any Subsonic-compatible client works with Navidrome: Symfonium, Tempo, Substreamer, DSub on Android; play:Sub, DSub, iSub on iOS. Client choice is independent of server; you can switch either without touching the other.
- **The pipx pattern for Python CLI tools.** On modern Debian/Ubuntu with PEP 668 enforcement, pipx is the correct install method for Python-based CLI tools you use interactively. Each tool gets its own venv, injected dependencies stay isolated, and system Python remains untouched. Useful for anything else Python-CLI you install (yt-dlp, pgcli, httpie, etc.).
- **Whipper's rip workflow: TOC first, then tracks.** Whipper reads the CD's Table of Contents, writes a `.toc` file, then extracts each track in sequence. If a track read fails, the rip aborts with the TOC and partial track already on disk. This is what creates broken folders like the Metallica ghost.
- **MusicBrainz IDs at every level.** A properly tagged FLAC has: MUSICBRAINZ_ALBUMID (release), MUSICBRAINZ_RELEASEGROUPID (album across all releases), MUSICBRAINZ_TRACKID (recording), MUSICBRAINZ_RELEASETRACKID (this recording on this specific release), MUSICBRAINZ_ARTISTID, MUSICBRAINZ_ALBUMARTISTID, MUSICBRAINZ_DISCID. Each ID identifies a different concept in MB's data model. Beets uses them cumulatively to build match confidence.
- **The "0" recommendation in Beets matching.** Not "zero matches found" — means "matches exist but their combined score is below the minimum recommendation threshold." Every restriction in your config is a potential score deduction. Debugging requires reading verbose logs, not user-facing messages.
- **YAML colour name enums vs terminal colour codes.** Tools that let you configure terminal colours use different naming conventions. Beets uses a limited enum (`gray` isn't accepted, `darkgray` is). Other tools accept SGR codes directly, others hex, others 256-colour palettes. When a config value is rejected, the enum's docs are usually right where the enum is defined.
- **`--pretend` flags in modern tools are weaker than you think.** Often they list what would be affected without running the operation, but don't show what changes would be made. For interactive tools like Beets, the safe "first run" is just running normally and using explicit skip/abort options.
- **Fatigue as an engineering hazard.** After 8+ hours of a session, error rates rise. Mistakes get costly precisely when you're most tempted to "just do one more thing." Stopping at a natural breakpoint is a legitimate engineering decision, not weakness. The remaining work isn't going anywhere.
- **The "throwaway infrastructure" pattern extended.** Previous session established that NFS-from-desktop is throwaway until the NAS arrives. Today extends it: Beets on Ubuntu desktop is *not* throwaway even after the NAS — Beets is a workstation tool, and even with the NAS as canonical library storage, Beets will still run from wherever the user does tagging work. Understanding which parts of a stack are permanent vs interim is worth being explicit about.

---

*Written from the LemonLab session of 18 September 2026. Longest session by hours, largest single expansion of the running services and the tagged library. Two takeaways I'd most want future-me to remember: first, that Tailscale MagicDNS leaks from the Proxmox host into new LXCs and quietly makes their DNS depend on Tailscale being up — this deserves a template fix, not per-container remediation; second, that Beets' matching is scored, not boolean, and every "preferred" restriction is a potential deduction that can zero out otherwise-perfect matches. The MusicBrainz typo fix was the small win I'll remember most fondly — one afternoon's library work becomes a permanent improvement for everyone who tags Intrinsic ever again.*
