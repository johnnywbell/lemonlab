# LemonLab: NFS Storage, End-to-End Music Pipeline, and Indexer Coverage Realities

*Wednesday session that closed out the storage question and put the whole music acquisition pipeline into actual working use. Went beyond just proving the chain: hit real UID mapping gotchas that most tutorials skip, discovered a workaround for Lidarr's Torznab sync validation, and understood why aggregator indexers like Knaben partially fail without accounts on the underlying trackers. Also handled the qBittorrent kill switch housekeeping item flagged in the previous session's notes.*

---

## Where we started

Sunday's session (`prowlarr-vpn-indexer-notes.md`) finished with the *arr stack functionally proven end-to-end via Interactive Search — Lidarr could find real music results through Prowlarr through the VPN tunnel through TPB. But nothing had actually been grabbed. The last real blocker was storage: Lidarr had a throwaway root folder inside its own container, which was fine for validation but wouldn't work for actual downloads that need to persist and be accessible from the desktop.

By end of today: NFS share from Ubuntu desktop serves `/mnt/music` to the Proxmox host, bind-mounted into both Lidarr and qBittorrent LXCs with correct UID/GID mapping. Full grab-to-Strawberry pipeline proven with a real album. Extra indexers added (Knaben, PandaCD, Nipponsei) beyond the original three. Critical Lidarr sync-test workaround discovered that unlocks LimeTorrents (the biggest music library of the public indexers). qBittorrent kill switch broadened to match Prowlarr's netblock coverage.

Real acquisition pipeline now works. What follows is the sequence of decisions, gotchas, and generalisable patterns.

---

## Part 1: The storage architecture decision

Deferred multiple times previously as "waiting for NAS build" — but the NAS timeline is months out and Lidarr's usefulness was fully blocked without shared storage.

### Three real options considered

**Option A: NFS from Ubuntu desktop → Proxmox → LXCs (bind-mounted)**

Interim solution. Uses existing hardware (WD Blue 1TB in Orico enclosure connected to Ubuntu desktop). Requires desktop to run 24/7. Everything set up gets thrown away when NAS arrives.

**Option B: Move the drive physically to Proxmox**

Simplest technically. Enclosure plugs into the ThinkCentre, `/mnt/music` becomes local storage, straightforward bind mount into Lidarr. But desktop loses access to the music library — breaks the primary listening setup (Strawberry on desktop).

**Option C: Wait for NAS**

Clean architecture eventually. But months away. Lidarr and the entire *arr stack sits idle until then.

### The decision framework

Two questions that clarified the choice:

1. **How do you actually listen to music day-to-day?** Answer: mostly desktop via Strawberry, move albums to phone occasionally. This eliminates Option B — moving the drive breaks the primary listening setup.

2. **Are you OK with the desktop-24/7 commitment for months?** Real cost is ~£150-200/year in electricity, plus ambient noise and drive wear. Answer: yes, acceptable given the alternative is deferred Lidarr entirely.

Went with Option A. Explicitly acknowledged: **all this NFS setup gets torn down when the NAS arrives.** That's OK. The learning is transferable (NFS patterns, bind mount syntax, UID mapping) even if the specific config doesn't survive.

**Pattern to internalise:** "throwaway work" is a legitimate category when the alternative is doing nothing. Perfect infrastructure that arrives too late is worse than imperfect infrastructure that unblocks progress now.

### Folder structure planned with Jellyfin in mind

Before touching NFS, restructured the existing `/mnt/music/` layout. Whipper's default output puts MusicBrainz release-type folders at the top (album, compilation, ep, live, soundtrack). Moved all of those into a new `library/` parent and added an empty `incoming/` alongside:

```
/mnt/music/
├── library/
│   ├── album/          (existing curated CD rips, 28GB)
│   ├── compilation/    (1.2GB)
│   ├── ep/             (207MB)
│   ├── live/           (1.4GB)
│   └── soundtrack/     (700MB)
├── incoming/           (empty, Lidarr's grabs will land here)
└── lost+found/         (filesystem metadata, ignore)
```

Reasoning: Jellyfin (on the roadmap for near-future) reads a `library/` folder as its media source, ignores `incoming/`. Same pattern will apply to movies eventually (`/mnt/movies/library/` + `/mnt/movies/incoming/`). Establishing the convention now costs 30 seconds of directory moves; retrofitting later would mean reorganising both filesystem and Lidarr paths.

**Pattern:** decide the folder structure once, with future consumers in mind, not per-service. Music went in cleanly because we thought about Jellyfin before Lidarr was writing anything.

---

## Part 2: NFS server setup — and the UFW port trap

Installed `nfs-kernel-server` on Ubuntu. Standard. Then configured `/etc/exports`:

```
/mnt/music    192.168.x.100(rw,sync,no_subtree_check,no_root_squash)
```

That's the initial version. Options broken down:

- **`/mnt/music`** — folder being shared
- **`192.168.x.100`** — Proxmox host IP (only allowed client)
- **`rw`** — read+write
- **`sync`** — writes complete before server acknowledges (slower but safer than async)
- **`no_subtree_check`** — modern default, skips a legacy security check
- **`no_root_squash`** — the fiddly one, revised later (see Part 3)

Reload with `sudo exportfs -ra`. Verify with `sudo exportfs -v`.

### The showmount trap

Standard post-install verification is `showmount -e <server>` from the client, which queries the NFS server for its export list. From Proxmox:

```
showmount -e 192.168.x.216
```

Hung indefinitely. No response.

First debugging instinct was UFW blocking. Correct instinct. Only allowed port 2049 initially:

```
sudo ufw allow from 192.168.x.100 to any port nfs
```

Still hung after that. The gap: **`showmount` uses NFSv3's mountd protocol, which requires the RPC portmapper (port 111)**, not just the main NFS port 2049. UFW's `nfs` app profile only covers 2049.

Added the second rule:

```
sudo ufw allow from 192.168.x.100 to any port 111
```

Then it worked. But by then we'd already tried a different approach that told us something useful.

### The direct NFSv4 mount that worked without showmount

While debugging why `showmount` hung, tried mounting directly:

```
mount -t nfs4 192.168.x.216:/mnt/music /mnt/music
```

Succeeded immediately. This taught us: **NFSv4 uses only port 2049**, no portmapper, no auxiliary services. `showmount` failing didn't mean NFS was broken — it meant NFSv3-specific diagnostics were broken.

**Pattern worth naming:** many "connection check" tools use older or auxiliary protocols that aren't required for the actual service to work. When a check tool fails but the service you're checking might already be functional, try the actual operation directly. `showmount` hanging while `mount -t nfs4` succeeds is the general shape of this.

### Persistent mount via fstab

Once the direct mount worked, added to `/etc/fstab` on Proxmox for persistence across reboots:

```
192.168.x.216:/mnt/music  /mnt/music  nfs4  defaults,_netdev,x-systemd.automount,x-systemd.device-timeout=30  0  0
```

Options breakdown:
- **`_netdev`** — tells systemd this needs network up before mounting (critical for NFS)
- **`x-systemd.automount`** — lazy-mount on first access rather than at boot. Means Proxmox boots cleanly even if Ubuntu is off
- **`x-systemd.device-timeout=30`** — wait up to 30 seconds for the NFS server before failing
- **`0 0`** — no dump backup, no fsck at boot (correct for network filesystems)

**The `x-systemd.automount` decision is important.** Without it, Proxmox boot-time mount attempts would block until the NFS server responded, and if Ubuntu were off, Proxmox itself would boot slowly or fail. Lazy-mount pattern means the mount attempt happens the first time something tries to access `/mnt/music`, not at boot.

Rebooted Proxmox to verify the mount survives. It did. All 8 containers came back automatically. Real proof of persistence.

---

## Part 3: The UID mapping trap that most tutorials skip

This is the specific fiddly bit flagged multiple times in previous planning. It genuinely earned its reputation for being annoying.

### What happens by default

Bind-mounted the NFS share into Lidarr's LXC (`mp0: /mnt/music,mp=/mnt/music` in the container config). Container sees the folder, can read files. Attempted to add `/mnt/music/library` as a Root Folder in Lidarr's UI. Got the error:

> Folder '/mnt/music/library' is not writable by user 'root'

Even though the NFS export had `no_root_squash` and `rw`.

### Why it happens

**Unprivileged LXCs remap their UIDs.** Root inside the container (UID 0) is actually **UID 100000 on the Proxmox host**. This is a security feature — even if a process in the container escalates to root, on the host it's still an unprivileged user.

When Lidarr (running as root in the container) writes through the NFS mount, the write request reaches Ubuntu as UID 100000. Ubuntu has no user with UID 100000, so the NFS server treats the request as "unknown user" and rejects it.

**The `no_root_squash` we set didn't help here.** That option only affects the root user squashing (UID 0). By the time the request reaches Ubuntu, it's already UID 100000 due to the LXC remapping — not root anymore.

### The fix: all_squash + anonuid

Changed the NFS export to force ALL remote users to appear as your Ubuntu user (johnny-bell, UID 1000):

```
/mnt/music    192.168.x.100(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)
```

Options change:
- **Removed `no_root_squash`** — no longer needed
- **Added `all_squash`** — all remote users get squashed to a single local user
- **`anonuid=1000`** — that single user's UID (matches johnny-bell)
- **`anongid=1000`** — matching group

After `sudo exportfs -ra`, tested writing from inside the container:

```
ssh proxmox "pct exec 106 -- touch /mnt/music/library/test_write && \
             pct exec 106 -- ls -la /mnt/music/library/test_write"
```

Result: `-rw-r--r-- 1 nobody nogroup 0 Sep 9 11:34 /mnt/music/library/test_write`

**Two important observations from that output:**

1. **Write succeeded** — the file exists, was created by Lidarr's container root, and Ubuntu accepted the write
2. **Ownership shows `nobody nogroup` from the container's perspective** — because the container doesn't know about UID 1000 either. But on Ubuntu itself, `ls -la /mnt/music/library/test_write` shows the file owned by johnny-bell.

That's the trade-off of the `all_squash` approach: files appear as `nobody:nogroup` inside the container, as your real user on Ubuntu. Works for the pipeline, looks confusing in some tooling.

### The security trade-off flagged explicitly

`all_squash` means any process on Proxmox that reaches this NFS mount appears as johnny-bell to Ubuntu. If Proxmox is ever compromised at any level, the attacker has full write access to the music library.

**For this specific threat model:**
- The music library isn't sensitive data
- Home network is trusted (single-user)
- NFS export is restricted to a single IP (Proxmox host)
- Alternative is unusable file ownership blocking all writes

Acceptable trade-off for a homelab. Would not be acceptable for anything containing credentials or sensitive personal data.

### Generalisable pattern

**Unprivileged containers and network filesystems have a UID coordination problem that gets glossed over in tutorials.** Real solutions are:

1. **`all_squash` at the NFS server** — simplest, works if you accept that all container writes look like one user
2. **Match UIDs across systems** — set container to use UID 1000 (matching host), or set host user to match container's 100000. Cleaner but harder to maintain
3. **Privileged containers** — bypasses the issue entirely but loses the security benefit of unprivileged
4. **Different filesystem entirely** — bind-mounting a local filesystem rather than NFS avoids remote UID translation

Went with option 1 for simplicity. Options 2 and 3 are the "correct" answers per LXC purism but the added complexity doesn't buy anything meaningful in a single-user homelab.

---

## Part 4: Wiring qBittorrent to the same share

Same bind mount pattern as Lidarr, but on container 107:

```
pct stop 107
nano /etc/pve/lxc/107.conf
```

Add:
```
mp0: /mnt/music,mp=/mnt/music
```

```
pct start 107
```

Then in qBittorrent's web UI → Tools → Options → Downloads:
- **Default Save Path:** `/mnt/music/incoming/`
- **Keep incomplete torrents in:** ticked, path `/mnt/music/incoming/.temp/`

The `.temp` subfolder decision:
- Downloads in progress land in `.temp/` (hidden folder by Unix convention)
- Completed downloads move to `/mnt/music/incoming/` root
- Lidarr scans `/mnt/music/incoming/lidarr-music/` (category-based subfolder created by qBittorrent) and imports completed files
- The `.temp/` folder is invisible to Lidarr's scans

Alternative would have been leaving incomplete torrents on qBittorrent's own container disk (8GB), which would work but constrains you to that size.

### Housekeeping: qBittorrent kill switch broadened

Fixed the item flagged in the previous session's notes. qBittorrent's kill switch only allowed `213.152.x.x/17` (one of AirVPN's Netherlands netblocks). Prowlarr's kill switch already had `134.19.x.x/16` too. Made them match:

```
iptables -I OUTPUT 6 -d 134.19.x.x/16 -p udp --dport 1637 -j ACCEPT
netfilter-persistent save
```

Now if qBittorrent's tunnel reconnects to any Netherlands server across either netblock, the handshake succeeds instead of being kill-switched. Same as Prowlarr.

---

## Part 5: The first real end-to-end grab

**Confidence check before grabbing anything.** Verified VPN + kill switch active on qBittorrent:

```
ssh qbittorrent "wg show | grep handshake && curl -s ifconfig.me"
```

Handshake recent, exit IP Netherlands. Then tested kill switch:

```
ssh qbittorrent "wg-quick down wg0 && curl -s --max-time 5 ifconfig.me; wg-quick up wg0"
```

Middle command returned empty (kill switch blocked bare traffic). Tunnel back up cleanly. Both verifications passed.

**Then in Lidarr:**

Added `/mnt/music/library` as the Root Folder. Lidarr scanned the folder and automatically populated the library with all existing artists it recognised via MusicBrainz metadata matching. Never had to manually "Add Artist" for anything already ripped — a nice bonus.

Picked an existing artist, clicked a missing album, Interactive Search returned a FLAC candidate on TPB. Clicked grab.

**Warning appeared:** "Lidarr was unable to determine which artist and album this release was for. Lidarr may be unable to automatically import this release."

Cause: the torrent title used a non-standard format (with square-bracketed genre tags) that Lidarr's parser doesn't recognise cleanly. Clicked Grab anyway — worst case is manual import at the end.

### What actually happened

- Torrent added to qBittorrent, downloading via VPN tunnel to `/mnt/music/incoming/.temp/`
- Downloaded slowly (peer availability issue, not a pipeline issue)

While waiting, tried a **different artist** that Lidarr had suggested as missing. That download hit better peer counts, completed in a few minutes, and:

1. qBittorrent moved completed files from `.temp/` to `/mnt/music/incoming/lidarr-music/`
2. Lidarr's next poll detected the completion
3. Lidarr parsed the files (ID3 tags matched a known artist)
4. Files renamed per Lidarr's naming convention
5. Files moved to `/mnt/music/library/album/Artist/Album/`
6. Strawberry (running on Ubuntu, scanning the same NFS-shared folder) picked them up instantly on next refresh

**Full end-to-end proven.** Click missing album in Lidarr → wait → file appears in Strawberry on the desktop. No manual intervention.

### Pattern to internalise

**Lidarr's parse warnings at grab time are cautionary, not blocking.** The actual import success depends on file-level metadata, not the torrent's naming. Grab anyway; worst case is manual import fallback which is a known, documented path.

---

## Part 6: Indexer coverage — the LimeTorrents workaround

Sunday's session left us with three indexers synced to Lidarr (LimeTorrents failed Lidarr's sync test). Today added three more via Prowlarr's Add Indexer UI:

- **Knaben** — meta-search aggregator
- **PandaCD** — music-focused
- **Nipponsei** — anime music

All three synced to Lidarr normally. Six total indexers now visible in Lidarr's Interactive Search — except LimeTorrents still missing.

### Real-world impact of LimeTorrents missing

Searched for Fear Factory in Prowlarr directly. 62 results across all indexers, **62 from LimeTorrents specifically**. Then searched the same in Lidarr Interactive Search — only a handful of results, all from other indexers.

**LimeTorrents holds the majority of public torrent music coverage.** Missing it means missing most of the actual searchable universe.

### The workaround: Manual Torznab add with "Other" category

Prowlarr's built-in Lidarr sync passes an empty query with music categories (3000/3010/3040) to test each indexer. LimeTorrents returns empty for that specific query, so Lidarr rejects it during sync.

But if you add LimeTorrents to Lidarr **manually** as a generic Torznab indexer (bypassing Prowlarr's sync), you can pick which category Lidarr tags it with. LimeTorrents happens to return results for the "Other" category (5000-series), which passes Lidarr's test — Lidarr saves the indexer.

Then, and this is the key insight: **the category tag only affects the sync test, not subsequent keyword searches.** Once saved, Lidarr's Interactive Search sends keyword queries and LimeTorrents returns music results normally, tagged as Audio like any other indexer.

Steps:

1. Prowlarr → Indexers → LimeTorrents → get its Torznab URL (`http://192.168.x.106:9696/1/api` in this setup)
2. Prowlarr → Settings → General → copy API Key
3. Lidarr → Settings → Indexers → Add → Torznab
4. URL from step 1, API Key from step 2, Name: "LimeTorrents"
5. Categories: pick "Other" (5000-series) even though we're using it for music
6. Test → succeeds (because LimeTorrents returns Other-category results for the test) → Save

After saving, Interactive Search shows LimeTorrents hits alongside all others. Coverage restored.

### Generalisable pattern

**Sync-time validation tests and runtime queries are different queries with different semantics.** Passing one doesn't guarantee passing the other, and failing one doesn't mean failing the other. When validation fails but you believe the underlying service works, look for ways to pass validation with a semantically different query — the runtime behaviour may still be what you want.

**Applies beyond Torznab:** database health checks that query a specific table vs actual application queries, API health endpoints that don't touch the real business logic, sync tests in any distributed system.

---

## Part 7: Knaben's partial failures explained

Knaben returned results and grabs, but some grabs would silently fail — the torrent would show as added in Lidarr but never appear in qBittorrent.

**Checked Prowlarr's logs. Found:**

> Downloading for release failed [...] `knabensource=rutracker` [...] HTTP request failed: [403:Forbidden]

**Knaben is an aggregator, not a direct indexer.** When it returns a search result, that result actually lives on another tracker. Knaben tells Prowlarr "the file is at rutracker.org, go get it there." Prowlarr then tries to fetch the torrent file from RuTracker, but RuTracker requires an account, so Prowlarr gets 403 Forbidden.

**Knaben is only as useful as your account coverage on the underlying trackers it aggregates.** Currently zero accounts on any of them → many Knaben results are ungrabbable.

### Pattern for aggregator indexers

**Aggregators shift the "which trackers do I need accounts on" question from "which do I add to Prowlarr" to "which do the aggregator's results point at."** Adding one aggregator to Prowlarr doesn't reduce the number of tracker accounts you need — it changes which accounts matter.

For meaningful Knaben coverage, need accounts on the underlying trackers (RuTracker being the largest by far).

### Attempted RuTracker registration

Signed up with a Tuta email. Registration went through, initial confirmation email arrived. Attempted to log in with Prowlarr — failed. Attempted password reset — reset email never arrived. Deferred to another session.

**Suspected cause:** either username was recorded differently than typed (possible during registration, given Russian UI complexity), or RuTracker's outbound email to Tuta specifically is failing.

**Deferred correctly.** RuTracker isn't blocking anything critical — LimeTorrents alone (unlocked via the workaround above) gives substantial coverage. RuTracker would add more, especially lossless niche stuff, but it's the "nice to have" not "need to have."

---

## What's actually running now

Substantial changes since last session:

- **NFS share** — Ubuntu's `/mnt/music/` exported to Proxmox host with `all_squash,anonuid=1000,anongid=1000` mapping
- **Persistent mount** on Proxmox via `/etc/fstab` with `x-systemd.automount` for lazy loading
- **Bind mount `mp0`** in both Lidarr (LXC 106) and qBittorrent (LXC 107) containers, pointing at `/mnt/music`
- **Folder structure**: `/mnt/music/{library, incoming}` with library subdivided by MusicBrainz release type
- **qBittorrent save path**: `/mnt/music/incoming/` with `.temp/` subfolder for in-progress downloads
- **qBittorrent kill switch broadened** to include `134.19.x.x/16` netblock (matching Prowlarr)
- **Additional Prowlarr indexers**: Knaben, Nipponsei, PandaCD (synced to Lidarr normally)
- **LimeTorrents** added to Lidarr manually via the Other-category workaround (six indexers now searchable from Lidarr)
- **Automatic library scan** — Lidarr picked up all existing artists from `/mnt/music/library/` via MusicBrainz metadata matching, without manual Add Artist for existing content
- **Full pipeline verified end-to-end** — Lidarr grab → qBittorrent VPN download → NFS write → Strawberry pickup on Ubuntu, no manual intervention

Bitwarden entries added:
- `RuTracker - Account` (created but not currently functional, deferred)

---

## Things worth reading further

- **Linux NFS documentation** — `man exports`, specifically the sections on squashing (`root_squash`, `all_squash`, `anonuid`, `anongid`). The definitive reference for the UID mapping options and their security implications.
- **Proxmox LXC bind mount docs** — [pve.proxmox.com/wiki/Linux_Container](https://pve.proxmox.com/wiki/Linux_Container) — the sections on unprivileged containers and mount point configuration explain the UID remapping formally.
- **systemd.mount and systemd.automount man pages** — the fstab options we used (`x-systemd.automount`, `x-systemd.device-timeout`) are documented here. Worth understanding for any network-mounted filesystem.
- **Torznab specification** — [torznab.github.io](https://torznab.github.io/spec-1.3-draft/) — the protocol underlying every indexer we're using. Understanding what categories mean at the wire level helps with debugging why Lidarr's sync test does what it does.
- **Trash Guides — Lidarr setup** — [trash-guides.info/Lidarr/](https://trash-guides.info/Lidarr/) — community best practices for Lidarr configuration, including quality profiles and naming conventions.

---

## Concepts that came up in passing worth knowing about

- **NFSv3 vs NFSv4 port requirements** — v3 uses portmapper (111), mountd, statd, lockd (dynamic ports). v4 uses only port 2049. Firewall rules and mount commands need to reflect which version you're using. `showmount` requires v3-style ports even against a v4-capable server.
- **The `x-systemd.automount` fstab option** — critical for network filesystems where the server might not always be available. Delays the mount attempt until first access, so boot doesn't block on unavailable servers. Companion `x-systemd.device-timeout` sets how long to wait when access is finally attempted.
- **Unprivileged LXC UID remapping** — the 100000+ offset is the security feature that keeps container root from being host root. Interacts badly with network filesystems that expect real user IDs. Understanding this is essential for any homelab that uses unprivileged containers plus shared storage.
- **NFS squash options** — `no_root_squash` (root stays root), `root_squash` (root becomes nobody), `all_squash` (everyone becomes anonymous user). The `anonuid`/`anongid` options let you specify which user "anonymous" maps to. Combined with `all_squash`, this is the standard workaround for the LXC-plus-NFS UID coordination problem.
- **The difference between validation queries and runtime queries** — a service can pass a health check that touches nothing real, while failing at actual work. Or fail a validation query while succeeding at real queries. Debugging requires understanding what the check actually tests vs what the real usage does.
- **Meta-search aggregators as indexers** — aggregators surface results from other sources. Convenient for discovery but useless without accounts on the underlying sources. Prowlarr treats them as regular indexers but the grab step exposes the dependency.
- **File metadata (ID3 tags) vs container/folder naming** — Lidarr matches downloads to library entries primarily via file metadata, not the torrent's name. A poorly-named torrent with correctly-tagged files inside imports cleanly; a well-named torrent with garbage tags won't.
- **"Throwaway" infrastructure as a valid pattern** — building things you know you'll delete later is sometimes correct. The alternative is doing nothing while waiting for the perfect solution. Trick is being honest that it's throwaway (avoid over-investing in polish) and being clear about the successor timeline (so you actually replace it).

---

*Written from the LemonLab session of 9 September 2026. Longest and most technically dense session so far, but everything actually works end-to-end now. The UID mapping insight is the one I'd most want to remember: NFS + unprivileged LXC coordination is a real category of problem with a well-defined solution, and most tutorials skip over it entirely. The LimeTorrents category workaround is the second: sync-time validation and runtime behaviour don't have to match, and that opens fixes that aren't obvious.*
