# LemonLab: Prowlarr Through the Tunnel — Indexer Chain End-to-End

*Sunday session that closed the last VPN-blocked branch of the outstanding tasks doc. Started with a first attempt at indexer configuration that hit an unexpected UK ISP block, escalated to deploying WireGuard on Prowlarr's LXC, discovered that AirVPN's infrastructure spans multiple netblocks, learned about Lidarr's silent sync-test methodology, and finished with a proven end-to-end chain from Lidarr's Interactive Search back to a real FLAC candidate on The Pirate Bay.*

---

## Where we started

Yesterday's session (`airvpn-wireguard-notes.md`) finished with qBittorrent tunneled through AirVPN, kill switch working, Lidarr and Prowlarr connected as clients, and Homepage showing all three services under the Media group. Prowlarr had no indexers configured yet — deferred as the next real *arr milestone. The whole "blocked on VPN" branch of the outstanding tasks doc was theoretically unblocked but not yet exercised.

By end of today: Prowlarr routes indexer queries through its own AirVPN tunnel with its own kill switch, three public indexers are configured and returning music results (LimeTorrents, The Pirate Bay, Nyaa.si), the Prowlarr → Lidarr sync mechanism is understood including its quirks, and the full chain has been proven end-to-end with an Interactive Search returning a real FLAC candidate. Nothing has actually been downloaded — that remains blocked on real storage — but every part of the pipeline before "grab the file" is verified working.

---

## Part 1: The 1337x failure and reading TLS errors correctly

First attempt at adding an indexer was 1337x — historically one of the most popular public torrent sites, good coverage for niche music. Prowlarr's Add Indexer dialog took the config cleanly, but the Test button returned:

> Unable to connect to indexer. This is typically caused by DNS/SSL issues. Check DNS settings, ensure IPv6 is working or disabled, consider using different DNS servers, or try a VPN/proxy if needed. The SSL connection could not be established.

### Diagnosing which layer actually failed

The error message throws several possibilities at you — DNS, IPv6, SSL, VPN — without saying which one is the real problem. Correct approach: test each layer independently.

**DNS test:**

```
ssh prowlarr
nslookup 1337x.to
```

Returned Cloudflare IPs (`104.21.40.193`, `172.67.188.67`). DNS is fine. Pi-hole isn't blocking the domain.

**TCP + TLS test:**

```
curl -I -m 5 https://1337x.to/
```

Returned:

```
curl: (35) TLS connect error: error:0A00010B:SSL routines::wrong version number
```

This is a very specific error. It doesn't mean "TLS handshake failed" in the vague sense — it means "the server responded with non-TLS data on a TLS port." That's the signature of a **middleboxed connection**: something between the client and the real destination is intercepting the traffic and returning HTTP-level content (like a "this site is blocked" page) instead of allowing the TLS handshake through.

**Baseline test with a known-good HTTPS site:**

```
curl -I -m 5 https://github.com/
```

Returned `HTTP/2 200`. So Prowlarr's TLS stack is healthy — the problem is specific to certain destinations.

**Confirmation with other torrent sites:**

- `thepiratebay.org` — same TLS "wrong version number" error
- `limetorrents.lol` — DNS didn't resolve at all (Pi-hole or upstream blocking this specific domain)

### The diagnosis

UK ISPs (BT, Sky, Virgin, TalkTalk, etc.) implement High Court orders blocking major torrent site domains at the network level. The mechanism varies — some ISPs return blocked-page HTTP responses (causing the TLS "wrong version number" error), some do DNS blackholing (causing NXDOMAIN), some do IP-level blocks. The result from an application's perspective is "can't connect to the site" regardless of Pi-hole, DNS choice, or client configuration.

Prowlarr running on the home network can't reach these sites regardless of any Prowlarr-side change.

### The generalisable pattern

**"Connection error" is often three or four different problems wearing the same label.** Without layer-by-layer diagnostics, you don't know if the fix is DNS, network, TLS, authentication, or middlebox interception. The specific error `TLS wrong version number` is one of the more informative ones — it points squarely at "something's returning non-TLS data on a TLS port," which narrows the debugging enormously.

**Pattern to remember for future troubleshooting:** when a client reports connection failure, run `curl -I` (or equivalent) manually. The specific curl error code and message tell you which layer failed. This is far more useful than any application's UI-level "failed to connect" message.

---

## Part 2: Deciding to route Prowlarr through the VPN

Once ISP blocking was confirmed, three options were on the table:

**Option A: Route Prowlarr through the same VPN as qBittorrent.** Repeats the pattern from yesterday but in a second container. Adds architectural consistency (everything media-related tunneled through AirVPN), uses a second AirVPN device slot.

**Option B: Use only indexers that aren't ISP-blocked.** Some indexers survive UK blocks — smaller sites, less-targeted trackers. Limits selection, may degrade over time as those get blocked too.

**Option C: Private trackers.** Discussed multiple times before. Requires invitation, ratio commitment, long-term engagement. Deferred as future consideration.

Went with A. Reasons:

1. The WireGuard setup pattern was fresh from yesterday's qBittorrent work — repeatable, not novel
2. VPN-anonymising indexer queries is proper hygiene beyond just avoiding blocks (ISPs also log DNS queries for torrent-related domains even if they can't connect)
3. Architectural consistency — the whole Media stack routes through AirVPN, easier to reason about
4. Solves the ISP-block problem definitively rather than working around whatever ISPs choose to block next

### The AirVPN device model — separate device per container

AirVPN's account model gives you 10 device slots. Each device gets its own keypair. You can either reuse an existing device's config across multiple clients (technically works, but violates AirVPN's ToS since it means concurrent sessions from one device) or create a separate device per client.

Correct approach: separate device per client. Created a second AirVPN device named `prowlarr-lxc` to distinguish from `qbittorrent-lxc`. Generated a config specific to that device.

**AirVPN's Config Generator now includes a device selector at the top** once you have multiple devices, ensuring the generated config uses the right keypair. This is a UI refinement compared to when we generated the first config — AirVPN's UX assumes you'll have per-client devices.

**Naming convention worth adopting:** the AirVPN device name should identify the client (e.g. `prowlarr-lxc`, `qbittorrent-lxc`, `future-jellyfin-lxc`), not the location or purpose. Future-you regenerating configs will need to remember which device is which — clear names save minutes of hunting.

---

## Part 3: The WireGuard setup on Prowlarr — proactively fixing yesterday's traps

The mechanics of `wg-quick` setup were identical to qBittorrent's, but with two learned improvements applied upfront.

### Learned improvement 1: installing openresolv proactively

Yesterday on qBittorrent, `wg-quick up` failed on first attempt because Debian 13 doesn't ship `resolvconf` by default and WireGuard's config generator includes a `DNS = ...` line that requires it. Fixed with `apt install openresolv` after the failure.

Today on Prowlarr, installed openresolv as part of the initial package installation:

```
apt install -y wireguard wireguard-tools openresolv
```

Saved a debug cycle. **Pattern worth internalising: when the same tool needs to be installed on multiple similar hosts, capture the "extras I forgot last time" as part of the base install command from that point forward.** Notes serve this specifically well — the previous session's writeup flagged openresolv explicitly, so it was easy to catch this time.

### Learned improvement 2: IPv4-only in AirVPN Config Generator

Yesterday's initial config from AirVPN included IPv6 setup lines that caused problems (LXC has no IPv6 configured, `wg-quick` tried to add IPv6 routes that went nowhere). Fixed by regenerating with "IP layer Exit: IPv4" in the Advanced settings.

Today, set IPv4-only from the first generation. No debug cycle needed.

### The scp-before-directory-exists trap

Attempted to `scp` the config to Prowlarr before installing WireGuard:

```
scp ~/Documents/AirVPN-configs/prowlarr_Netherlands_UDP-1637.conf prowlarr:/etc/wireguard/wg0.conf
```

Failed with:

```
scp: dest open "/etc/wireguard/wg0.conf": No such file or directory
```

The `/etc/wireguard/` directory doesn't exist until `wireguard-tools` is installed — that's when the package creates it. On qBittorrent yesterday we installed WireGuard first, so this worked by luck of ordering, not by design.

**Correct order: install target software first, copy configs second.** Applies to any config-file-consuming service.

### The tunnel came up cleanly

Handshake completed 15 seconds after `wg-quick up wg0`. `curl -s ifconfig.me` returned `213.152.x.x` — a Netherlands AirVPN IP.

Then the real test: `curl -I -m 5 https://1337x.to/` from inside Prowlarr's container. **This is what we set out to fix.** No more TLS "wrong version number" error. Cloudflare responded (see next section), which is a completely different problem, but the ISP block is defeated.

---

## Part 4: Cloudflare bot protection — the other block

`curl -I -m 5 https://1337x.to/` through the VPN returned `HTTP/2 403` with the response header `cf-mitigated: challenge` and `server: cloudflare`.

**This is Cloudflare's bot protection, not an ISP block.** 1337x uses Cloudflare in front of their site. Cloudflare maintains lists of known VPN exit IPs (including AirVPN's Netherlands range) and flags requests from those IPs as high bot-risk. Instead of serving the actual page, Cloudflare returns a challenge page that requires JavaScript execution to solve. A `curl` request can't execute JavaScript, so it gets 403'd. A real browser could complete the challenge.

**This is the normal problem with public torrent indexers and VPNs** — not something specific to AirVPN or to LemonLab's setup. Same issue affects Deluge/Transmission users on any VPN, same issue affects users on any *arr stack.

### FlareSolverr as the standard fix

The community-standard solution is **FlareSolverr** — a service that runs a headless browser (usually undetected-chromedriver) to solve Cloudflare challenges on behalf of tools like Prowlarr. Deployed as a container, Prowlarr proxies its Cloudflare-protected indexer requests through FlareSolverr, which does the JavaScript challenge and returns the actual page content.

**Deliberately did NOT deploy FlareSolverr today.** Reasons:

- Adds another moving part to debug when something breaks
- Some indexers work without it — worth exploring those first
- Adds latency to every search
- Can be added later if the tested-alternative indexers prove insufficient

**Pattern worth naming: adding infrastructure to solve a specific problem is worth doing when you've confirmed the problem is actually blocking you.** Deploying FlareSolverr "just in case" would be premature — better to see what breaks first.

### Testing alternative indexers

Three indexers tested via the Prowlarr Add Indexer flow:

- **LimeTorrents** (via `.fun` mirror): green tick, saved. Works without FlareSolverr.
- **The Pirate Bay**: green tick, saved. Works without FlareSolverr.
- **Nyaa.si**: green tick, saved. Works without FlareSolverr. Anime-focused rather than music, but worth having for completeness.
- **EZTV**: failed with Cloudflare protection error. Cancelled — not worth adding a broken indexer that would pollute logs with recurring health-check failures.

**Result:** three functional indexers, no FlareSolverr needed. First public search for Animals as Leaders returned 61 releases across enabled indexers, with visible FLAC availability. Chain proven at the Prowlarr level.

---

## Part 5: The kill switch — same pattern, one meaningful improvement

Same six-rule iptables kill switch as qBittorrent, with one important change: the rule allowing outbound traffic to AirVPN's servers had to be broadened.

### The multi-netblock discovery

Yesterday's qBittorrent kill switch used a single netblock (`213.152.x.x/17`). That covers AirVPN's older Netherlands infrastructure. But today, Prowlarr's initial tunnel connection was to `134.19.x.x:1637` — a completely different netblock (`134.19.x.x/16`).

**AirVPN's Netherlands infrastructure spans at least two netblocks.** DNS load-balancing across `nl3.vpn.airdns.org` returns IPs from either range depending on which server has capacity. A kill switch rule allowing only one netblock would break whenever DNS returned an IP from the other.

Confirmed by checking AirVPN's server list documentation — they use multiple hosting providers for redundancy, each with their own IP allocation. Netherlands runs through Global Layer B.V. (`213.152.x.x`) and NForce Entertainment (`134.19.x.x`) among possibly others.

### The rule with two netblocks allowed

Prowlarr's kill switch has an additional rule 6:

```
iptables -A OUTPUT -o lo -j ACCEPT
iptables -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A OUTPUT -d 192.168.x.0/24 -j ACCEPT
iptables -A OUTPUT -o wg0 -j ACCEPT
iptables -A OUTPUT -d 213.152.x.x/17 -p udp --dport 1637 -j ACCEPT
iptables -A OUTPUT -d 134.19.x.x/16 -p udp --dport 1637 -j ACCEPT
iptables -A OUTPUT -j DROP
```

qBittorrent's rule set doesn't have the `134.19.x.x/16` line — it should. **Housekeeping item for next session: add the second netblock rule to qBittorrent's kill switch too.** Otherwise if qBittorrent's tunnel ever reconnects to a `134.19.x.x` server, the kill switch will block the WireGuard handshake and the tunnel will fail to come up. Waiting to happen; better to fix proactively.

**Generalisable pattern: kill switch rules that reference specific IPs or narrow netblocks are fragile against provider-side changes.** Broader netblocks trade a slightly wider allow surface for resilience against DNS load-balancing and infrastructure additions. For a homelab with a single VPN provider you trust, the broader approach is correct.

### Same verification pattern

- Verified working: tunnel up → curl returns Netherlands IP
- Verified failing safely: tunnel down → curl returns empty (blocked)
- Verified persistent: `netfilter-persistent save` + `systemctl enable wg-quick@wg0`
- Verified across reboot: `pct reboot 105`, then confirmed both tunnel and kill switch active on next boot

Full stack survives reboot with tunnel + kill switch coming up automatically. Prowlarr is now at the same operational maturity as qBittorrent.

---

## Part 6: The Prowlarr → Lidarr sync failure and reading logs correctly

Set up Prowlarr as an "App" targeting Lidarr. Full Sync mode. Test passed. Save.

Expected outcome: three indexers propagate to Lidarr. Actual outcome: **only The Pirate Bay** appeared in Lidarr's indexers list. LimeTorrents and Nyaa were not pushed.

### Wrong first theory: category mismatch

Initial hypothesis was that LimeTorrents and Nyaa didn't have music categories enabled in Prowlarr. Checked — all three had Audio category tagged. Not the cause.

**Pattern flagged during debugging** but confirmed wrong: made a confident claim that LimeTorrents was flagged "Enabled, Redirected" based on quick screenshot reading. Second look showed all three had plain green "Enabled" status. **Corrected the error rather than defending it.** Small moment but worth naming — misreading a screenshot and acting on it wastes both people's time.

### The real answer: Lidarr's sync test methodology

Checked Prowlarr's logs (System → Logs → Debug level filter for `Lidarr`). Found the actual reason:

```
2026-09-06 19:29:03|Info|ReleaseSearchService|Searching indexer(s): [Nyaa.si] for Term: [], Offset: 0, Limit: 100, Categories: [3000]
2026-09-06 19:29:05|Warn|HttpClient|HTTP Error - Res: HTTP/1.1 [POST] http://192.168.x.107:8686/api/v1/indexer: 400.BadRequest
  errorMessage: "Query successful, but no results in the configured categories were returned from your indexer."
2026-09-06 19:29:05|Warn|LidarrV1Proxy|No Results in configured categories. See FAQ Entry: Prowlarr will not sync X Indexer to App
```

**What Lidarr actually does during sync:**

1. Prowlarr pushes an indexer definition to Lidarr's API
2. **Lidarr immediately performs a test search** with the empty query (no keyword) filtered to music categories only
3. If the search returns zero results in music categories, Lidarr responds with 400 Bad Request
4. Prowlarr treats this as "indexer rejected" and doesn't complete the sync

TPB was tested with categories `[3000, 3030, 3040, 3050]` (Audio, Audio-Video, Audiobook, Lossless) — returned results, synced.
Nyaa was tested with `[3000]` only (Nyaa only advertises basic Audio capability) — returned nothing for a bare category query, sync rejected.
LimeTorrents wasn't in the log excerpt captured but pattern would be same — its Torznab endpoint returns nothing for empty keyword + Audio category, so sync fails.

### The critical distinction: capability vs behaviour

**LimeTorrents *has* music.** The earlier Prowlarr search test returned all 61 Animals as Leaders results *from LimeTorrents specifically*. So the indexer definitely works for keyword searches with music results.

**But Lidarr's sync test is:** send an empty keyword with just a category filter, expect results back. Some Torznab implementations return empty results for that specific query even when they contain plenty of music. LimeTorrents is one of them.

**Nyaa is different:** it genuinely doesn't have general music (anime-only). Empty search would legitimately return no music. This is the correct behaviour of Lidarr's sync test — it's protecting Lidarr from indexers that won't actually help.

**Pattern:** the test methodology matters. A test that says "yes this indexer has content" (keyword search returns results) is not the same as "yes this indexer can support the caller's use case" (empty category-only search returns results). Different questions, different answers, both valid depending on what you're testing for.

### The fix (if wanted)

For LimeTorrents specifically, if Lidarr sync of it matters:

**Manual Torznab addition** — copy the Torznab feed URL from Prowlarr (Indexers → LimeTorrents → wrench icon), paste into Lidarr as a custom Torznab indexer. This bypasses Prowlarr's sync mechanism entirely, going directly Lidarr → LimeTorrents. Lidarr's initial test on manual adds is more forgiving.

**Not done today.** TPB has good coverage for Lidarr's automated use. LimeTorrents remains available in Prowlarr for manual searches, which is where most of the interesting hits come from anyway. If constant frustration develops with TPB-only coverage, the manual add is a 5-minute job.

---

## Part 7: Proving the chain end-to-end

Added Animals as Leaders as a monitored artist in Lidarr using a throwaway root folder (`/downloads/music` inside Lidarr's own container filesystem — non-functional for actual downloads, just needed to pass Lidarr's "artist requires storage location" validation).

**Note flagged deliberately:** the "storage inside Lidarr container" approach is proof-of-concept only. Not persistent, not shared with qBittorrent, not accessible from other tools. When NAS or NFS is set up properly, this configuration will be deleted and replaced with a real root folder.

Opened one album (Parrhesia), clicked Interactive Search. Lidarr queried its indexers (just TPB post-sync), returned one result:

```
[post-rock, prog-rock] (2022) Animals As Leaders - Parrhesia [FLAC]
Indexer: The Pirate Bay (Prowlarr)
Size: 257.5 MiB
Peers: 18 seeders / 0 leechers
Age: 1610 days
```

**The whole chain proven end-to-end:**

1. Browser → Lidarr Interactive Search
2. Lidarr → Prowlarr's Lidarr proxy (via LAN)
3. Prowlarr → TPB (via AirVPN Netherlands tunnel)
4. TPB → Prowlarr with search results
5. Prowlarr → Lidarr with formatted results
6. Lidarr → Browser with displayed results

No actual grab performed. Grabbing would send the torrent to qBittorrent, which would start downloading through its VPN tunnel and complete the download to storage that doesn't exist properly. Not the point of today's test.

**The point of today's test was proving the search and metadata chain works.** It does. Everything up to "grab and download" is functional.

---

## What's actually running now

Unchanged since yesterday for most services. New this session:

- **Prowlarr WireGuard tunnel `wg0`** — connected via AirVPN device `prowlarr-lxc`, endpoint `nl3.vpn.airdns.org:1637`, exit IPs in `213.152.x.x` or `134.19.x.x` range depending on DNS resolution
- **Prowlarr iptables kill switch** — seven rules with two AirVPN netblocks allowed, verified failing safely, persistent across reboots
- **Three configured indexers in Prowlarr** — LimeTorrents (.fun mirror), The Pirate Bay, Nyaa.si
- **Prowlarr → Lidarr App connection** — Full Sync mode, only TPB currently propagated (see Part 6 for why)
- **Test artist in Lidarr** — Animals as Leaders monitored, all albums marked wanted, throwaway root folder `/downloads/music` inside Lidarr container
- **Test Interactive Search verified** — returns real FLAC candidate from TPB via VPN

Bitwarden entries added:
- Notes updated on `AirVPN - Account` entry to reflect two active devices (`qbittorrent-lxc`, `prowlarr-lxc`)

---

## Things worth reading further

- **Trash Guides — Prowlarr basic setup** — [trash-guides.info/Prowlarr/](https://trash-guides.info/Prowlarr/). Community-maintained guide covering indexer selection, quality profiles, and best practices. Assumes Docker deployment but the config concepts translate.
- **Prowlarr FAQ — "Prowlarr will not sync X Indexer to App"** — [wiki.servarr.com/prowlarr/faq](https://wiki.servarr.com/prowlarr/faq). The specific FAQ entry the sync error message references. Explains the test-search methodology.
- **FlareSolverr documentation** — [github.com/FlareSolverr/FlareSolverr](https://github.com/FlareSolverr/FlareSolverr). For when Cloudflare-protected indexers become worth solving.
- **Torznab specification** — [torznab.github.io/spec-1.3-draft/](https://torznab.github.io/spec-1.3-draft/). The API standard that Prowlarr, Sonarr, Radarr, Lidarr all use for indexer communication. Worth skimming to understand what "categories" mean at the protocol level.
- **UK ISP torrent blocking overview** — plenty of writeups exist; search "UK ISP blocked torrent sites list." Understanding the mechanism (High Court orders, DNS/IP/TLS interception at ISP level) frames why VPN routing is the only clean solution.

---

## Concepts that came up in passing worth knowing about

- **`curl -I` for HTTP-level testing** — `-I` sends a HEAD request instead of GET, gets headers only, faster for connectivity testing. `-m 5` sets a 5-second timeout. Combined, they're the fastest way to test "can I reach this HTTPS endpoint at all."
- **`TLS wrong version number` errors specifically** — this is a very informative error. It means the server responded with data that isn't valid TLS. Doesn't mean TLS handshake failed; means whatever's on the other end of the connection isn't speaking TLS. Almost always a middlebox intercepting.
- **Cloudflare bot protection vs origin server blocking** — different problems, same 403 response code. Distinguishing them matters for the fix: origin server blocking (site blacklists your IP) has no fix from your side; Cloudflare bot protection can be defeated with FlareSolverr or by using non-Cloudflare-protected alternatives.
- **The "sync test methodology" pattern** — many APIs implement a health/test call that has different semantics from normal usage. Lidarr's "test search with empty keyword" is one example. Elasticsearch's `_cluster/health` is another. Understanding what a test call actually tests (as opposed to what it appears to test) is often the difference between passing and failing sync-time validations.
- **Torznab categories and their numbering scheme** — 3000-series are music categories (3000 Audio, 3010 MP3, 3020 Video, 3030 Audiobook, 3040 Lossless, 3050 Other). 5000-series are TV. 2000-series are movies. Sonarr/Radarr/Lidarr all filter by these numeric IDs when talking to indexers.
- **IP netblocks in kill switch design** — `/24` = 256 IPs (a single small subnet), `/16` = 65,536 IPs (a large network), `/17` = 32,768 IPs (half of /16). Larger prefix = broader allow. Choosing the right size is a tradeoff between "narrow enough to be a meaningful kill switch" and "broad enough to survive provider infrastructure changes."
- **Interactive Search vs Automatic Search in *arr apps** — Interactive shows you the results and lets you choose which to grab; Automatic picks the "best" per your quality profile and grabs it without asking. Interactive is better for testing and for cases where the right answer needs human judgment; Automatic is what makes the *arr stack actually automate media acquisition.
- **The "empty search" as a probe** — some Torznab implementations return zero results for empty keyword searches (need a real query). Some return everything (bad implementations). Some return category defaults (LimeTorrents' behaviour returns no results, which fails Lidarr's sync test). This variability is why the *arr stack's category-based tests aren't reliable across all indexers.

---

*Written from the LemonLab session of 6 September 2026. Longest single-topic technical writeup so far, matching how much this session actually covered. The Cloudflare-vs-ISP distinction, AirVPN's multi-netblock infrastructure, and Lidarr's sync-test quirks are all worth remembering for future sessions.*
