# LemonLab: `beet move` Recovery, Cover Art Dead Ends, and the 98-Album Bulk Import

*Second day of the Beets pipeline work — followed on directly from yesterday's Navidrome + Beets canonicalisation session. Started as "clean up qBT duplicates and finish covers in Navidrome" and turned into a much longer thing: a path-template misconfiguration that briefly moved albums to the wrong place, the actual `beet move` executed cleanly across 92 albums, a systematic orphan folder cleanup, a long detour into why Navidrome still showed blue-vinyl placeholders even after art was correctly embedded, and finally a bulk import that took the managed library from 92 to ~185 albums.*

---

## Where we started

Yesterday's session (`09-navidrome-tailscale-and-beets-library-canonicalisation.md`) ended with 77 albums Beets-managed but not yet moved (Beets had written tags in place; canonical filenames and folder structure hadn't been applied yet). The stated goal for today was fixing the placeholder blue-vinyl covers in Navidrome — roughly 30% of albums were showing no artwork because their FLACs had no embedded PICTURE blocks.

By end of today: 185 albums in the Beets DB with canonical tags, filenames, and paths. External `cover.jpg` files systematically renamed to force Navidrome onto embedded art. qBT incoming duplicates cleared (from ~40 seeding torrents down to ~22). One `beet import` bulk pass through ~98 remaining albums, handling prompts as they came. Along the way, hit a path-template misconfiguration that could have been catastrophic, a Navidrome cover-priority behaviour that no amount of rescanning would clear, and a Beets `--incremental` flag whose semantics I misunderstood twice.

---

## Part 1: qBT incoming cleanup and the hardlink safety confirmation

Started the session by systematically comparing incoming vs library to identify which torrents in qBT could be removed. Lidarr uses hardlinks by default on the same filesystem, so removing an incoming torrent (with "delete files from disk" checked) should NOT delete the linked copy in library. But wanted to verify before doing it at scale.

**Verification approach:**

```bash
stat -c '%i %n' "/mnt/music/incoming/<some album>/track.flac"
find /mnt/music/library -inum <inode from above>
```

Confirmed hardlinks: same inode, two paths. Deleting one path just decrements the link count. The audio file remains as long as at least one link exists.

**metaflac-based inventory to find duplicates:**

```bash
find /mnt/music/incoming -name "*.flac" -exec metaflac --show-tag=ARTIST --show-tag=ALBUM {} \; | ...
find /mnt/music/library -name "*.flac" -exec metaflac --show-tag=ARTIST --show-tag=ALBUM {} \; | ...
```

Merged into unique Artist/Album pairs on each side. Case-sensitive intersection found 21 exact duplicates. Bulk-removed ~18 torrents from qBT via the "delete files from disk" checkbox.

Genuinely new albums identified in incoming:
- Evanescence — The Bitter Truth (2xCD, 2021)
- Biomechanical — Cannibalised (Ltd. Ed., 2007)
- Biomechanical — Eight Moons (2003)
- Mastodon — Marrow Deep (2026)
- Uneven Structure — 8 (Reworked Version) (2013)

The last three plus Cannibalised were `cue+flac` single-file rips — needed splitting before Beets could handle them per-track. The split script from yesterday (`~/repos/lemonlab/scripts/split-flac-albums.sh`) handled the first three. The Uneven Structure one hit a wrinkle worth noting.

**The Uneven Structure "8 tracks.cue" gotcha:**

Two cue files in the folder:
- `Uneven Structure - 8.cue` (1 TRACK entry — described the whole FLAC as one 24-minute continuous track)
- `Uneven Structure - 8 tracks.cue` (8 TRACK entries with proper titles and timings)

The concept album's artistic intent was one continuous piece (hence the single-track cue). The "8 tracks" cue was the utility version. Only the second was useful for splitting into per-track FLACs.

Script's default cue-selection would have picked whichever `find` returned first. For this one, ran `shnsplit` manually against the correct cue:

```bash
shnsplit -f "Uneven Structure - 8 tracks.cue" -t "%n - %t" -o flac "Uneven Structure - 8.flac"
cuetag "Uneven Structure - 8 tracks.cue" [0-9][0-9]*.flac
```

**Pattern to internalise:** cue+flac rips can legitimately have multiple cue files representing different track-boundary decisions. Script logic that grabs "the first cue found" is fragile. Better logic would pick by TRACK entry count, or explicitly by filename pattern.

---

## Part 2: The path-template disaster (caught by luck, not process)

Yesterday's imports worked because the paths template put files where the folder structure already had them. Today's plan was to actually execute `beet move` to apply canonical filenames and any missing folder restructuring. Before doing that, took a full backup:

```bash
rsync -a /mnt/music/library/ /mnt/music/library-backup-20260919-pre-move/
```

(~98GB, matched via `rsync -aic` verification.) This is the second such backup; yesterday's pre-canonicalisation snapshot at `library-backup-20260918/` is still on disk.

Ran `beet move` dry-run:

```bash
beet move --pretend
```

Output showed several hundred files listed as needing to move. Cross-checked a sample and something felt wrong: the destination paths were `/mnt/music/library/<artist>/<album>/track.flac`, missing the `album/` subfolder.

**Root cause:** The paths template in `~/.config/beets/config.yaml` looked like:

```yaml
directory: /mnt/music/library
paths:
  default: $albumartist/$album/$track - $title
```

Beets' `directory` sets the root. The `paths:` template is appended to that root. `default:` template lacked the `album/` prefix. So Beets was about to move everything to `/mnt/music/library/<artist>/<album>/` — flattening the `album/` / `ep/` / `live/` / etc. distinction that yesterday's structure carefully established.

Worse, before catching this on the dry-run properly, `move: yes` got flipped on for a moment during earlier testing, and 6 albums (Biomechanical x3, Mastodon x3) got physically moved from `library/album/<artist>/<album>/` up to `library/<artist>/<album>/` — bypassing the album folder entirely.

**Recovery:**

1. Flipped `move: no` immediately
2. Manually `mv`'d the 6 albums back to `library/album/<artist>/`
3. `beet remove -a artist:"Biomechanical"` and same for Mastodon (choosing "keep files") to purge stale DB entries pointing at the wrong paths
4. Re-imported from the correct locations
5. Fixed the paths template properly:

```yaml
paths:
  default: album/$albumartist/$album%aunique{} ($year)/$track - $title
  singleton: album/Non-Album/$artist - $title
  comp: album/Compilations/$album%aunique{} ($year)/$track - $title
  albumtype:ep: ep/$albumartist/$album%aunique{} ($year)/$track - $title
  albumtype:live: live/$albumartist/$album%aunique{} ($year)/$track - $title
  albumtype:soundtrack: soundtrack/$albumartist/$album%aunique{} ($year)/$track - $title
  albumtype:compilation: compilation/$albumartist/$album%aunique{} ($year)/$track - $title
```

Each template now includes the top-level subfolder (`album/`, `ep/`, etc.) explicitly. `albumtype:` rules route based on MB's release type, so an album MB classifies as EP moves to `library/ep/` on future imports — which is how SikTh's Opacities correctly landed under `ep/` post-move.

**Pattern to internalise:** Beets' path templates are relative to `directory:`. If you want a subfolder like `album/`, it has to be in each template that lands there. `beet move --pretend` before running the real move would have caught this immediately if I'd read the destinations carefully — dry-runs only work if you actually look at what they output.

Also: **backups paid for themselves within an hour of being taken.** Without the pre-move snapshot, the 6-album stray move would have been much harder to recover cleanly.

---

## Part 3: `beet move` for real, and the multi-disc surprise

With the paths template correct and dry-run destinations verified sane, ran the real move:

```bash
beet move
```

Completed in seconds — 289 renames, zero collisions, zero data loss. Fast because it was all same-filesystem renames (ext4 mv is metadata-only, no data copy).

**Multi-disc handling — better than expected:**

The Contortionist's Retrospective was a 3-disc live box set with each disc in its own subfolder (`CD 1/`, `CD 2/`, `CD 3/`) pre-move. Beets consolidated it into a single flat folder `Retrospective_ Live From Atlanta (Box Set) (2023)/` with tracks renumbered continuously 01-32.

Confirmed no track-number collisions:

```bash
ls "/mnt/music/library/album/The Contortionist/Retrospective_ Live From Atlanta (Box Set) (2023)/" | awk -F' - ' '{print $1}' | sort | uniq -c | sort -rn
```

Each track number appears exactly once. The tag `disc` and `disctotal` fields preserve the original disc information; only the physical filenames were renumbered.

Some folders picked up year suffixes (Ascendancy → Ascendancy (2006)). Some renames were case-only (Silence In The Snow → Silence in the Snow) — on ext4 these become separate directories rather than in-place renames, so both variants existed briefly until cleanup.

---

## Part 4: The orphan folder cleanup pattern

After `beet move`, the old-named folders remained on disk containing only leftover Whipper metadata (`.cue`, `.log`, `.toc`, `.m3u`, sometimes `cover.jpg`). Beets moved audio out; non-audio stayed put.

**Two-stage safe-delete pattern:**

Stage 1 — shallow scan (WRONG: caught false positives):

```bash
find /mnt/music/library/album -mindepth 2 -maxdepth 2 -type d | while read dir; do
  if ! ls "$dir"/*.flac >/dev/null 2>&1; then
    echo "NO FLACS: $dir"
  fi
done
```

This lists folders with no FLACs in the immediate directory. Problem: multi-disc unmanaged albums have FLACs in `CD 01/` / `CD 02/` subfolders, not the parent. Bulk-deleting from this list would have wiped real audio.

Stage 2 — deep scan (correct):

```bash
find /mnt/music/library/album -mindepth 2 -maxdepth 2 -type d | while read dir; do
  flac_count=$(find "$dir" -name "*.flac" 2>/dev/null | wc -l)
  if [ "$flac_count" -eq 0 ]; then
    echo "SAFE: $dir"
  fi
done
```

`find -name "*.flac"` recursively counts FLACs anywhere below the folder. Only folders with genuinely zero audio below them get flagged.

26 safe orphans identified and bulk-deleted. FLAC count sanity-checked before (2682) and after (still 2682, confirming no audio touched):

```bash
find /mnt/music/library -name "*.flac" | wc -l
find /mnt/music/library-backup-20260919-pre-move -name "*.flac" | wc -l
```

**Pattern to internalise:** "empty folder" checks need to be recursive, not shallow, when the filesystem legitimately has content nested more than one level deep. Multi-disc albums, box sets, and archive folders all have nested audio. Any "safe to delete" check that ignores nesting is unsafe.

Also caught during cleanup:
- One broken Whipper rip (Disturbed — Ten Thousand Fists with only a `.flac.part` file, no audio) — deleted
- The Metallica cleanup where two folders (Master of Puppets, Ride the Lightning) got `rm -r`'d after Beets had moved audio to new folders. Lost the `.cue`/`.log`/`.toc` metadata files from those folders, but full backup preserves them if ever needed for private-tracker rip provenance.

---

## Part 5: The Navidrome cover-art dead ends

Original session goal. Assumed that after Beets embedded art into every processed FLAC, Navidrome would happily display them on rescan. Reality: some albums showed art after rescan, most didn't, and no amount of scanning changed the outcome for the "no art" set.

**Things tried, in order:**

1. **Hard refresh browser (Ctrl+Shift+R)** — no change
2. **Incognito browser window** — same result, ruled out browser cache
3. **`systemctl restart navidrome`** — no change
4. **`rm -rf /var/lib/navidrome/cache` + restart** — Navidrome regenerated cache from scratch, still no change
5. **Full rescan triggered from UI** — completed, still no change
6. **Checked Navidrome config for `CoverArtPriority`** — not set, using defaults (which include `embedded`)
7. **File permissions check** — Navidrome (UID 1000, GID 991) can read the FLACs (`sudo -u navidrome cat > /dev/null` returned exit 0)
8. **metaflac comparison** between working (Green Day ¡Dos!) and non-working (Trivium Ascendancy) — both had `width: 0, height: 0` embedded pictures, both structurally identical, one worked, one didn't

The single diagnostic that eventually broke the deadlock: **renaming Ascendancy's external `cover.jpg` to `cover-hidden.jpg`** and rescanning. Ascendancy's cover suddenly appeared in Navidrome. So external cover files were somehow breaking Navidrome's cover resolution for specific albums, even though the same albums had valid embedded art that would work as a fallback.

**Not size-based:** ¡Dos!'s external `cover.jpg` (637KB) worked, Ascendancy's (2.1MB) didn't — but other combinations broke the size hypothesis. No obvious property distinguishes working from non-working.

**Fix applied:** systematically rename ALL external `cover.jpg` / `cover.png` / `folder.jpg` files in Beets-managed folders (where embedded art is guaranteed to exist) to `.hidden`:

```bash
find /mnt/music/library -maxdepth 4 -type f \( -name "cover.jpg" -o -name "cover.png" -o -name "folder.jpg" \) | while read cover; do
  dir=$(dirname "$cover")
  first_flac=$(find "$dir" -maxdepth 1 -name "*.flac" | head -1)
  if [ -n "$first_flac" ]; then
    if metaflac --list --block-type=PICTURE "$first_flac" 2>/dev/null | grep -q "PICTURE"; then
      mv "$cover" "$cover.hidden"
    fi
  fi
done
```

The metaflac check is the safety — only rename external covers when embedded art is definitely present, so nothing loses its only image source. 98 covers renamed. Reversible via `mv "$cover.hidden" "$cover"` if anything breaks.

**Pattern to internalise (partially):** when a config-driven behaviour (Navidrome cover priority = `embedded, cover.*, folder.*, front.*` by default) doesn't behave as documented, and no rescan / cache-clear will unstick it, taking away the earlier-priority option can force the fallback. Doesn't explain WHY the earlier option fails — but works as an operational fix.

**What's still unclear:** why Navidrome fails to serve some external `cover.jpg` files but succeeds with others. Structurally identical `PICTURE` blocks, identical folder-level file presence, differ only in album ID / disk path — and the failure is deterministic per album across scans. Filed as an unexplained Navidrome behaviour rather than a general pattern.

---

## Part 6: The `beet import` incremental confusion

Halfway through today wanted to bulk-import the ~100 remaining unmanaged albums. Started with `beet import -i` (incremental), assuming Beets' incremental state would skip albums already in the DB. Test on Ascendancy:

```bash
beet import -i "/mnt/music/library/album/Trivium/Ascendancy (2006)/"
```

**Beets re-imported Ascendancy** — the `-i` flag didn't skip it. Confirmed the album exists in DB (`beet ls -a artist:"Trivium" album:"Ascendancy" -p` showed the correct path). So `-i` should have caught this.

**Root cause:** `-i` tracks by directory path, in a state file, separately from DB membership. This morning's `beet move` renamed most folders (e.g. `Trivium/Ascendancy` → `Trivium/Ascendancy (2006)`). Beets' incremental state has the OLD paths, not the new ones. From `-i`'s perspective, every renamed folder is new.

**The re-import didn't create duplicates** — Beets updated the existing DB entry rather than making a second one — but it wasted time re-running plugins on already-processed files.

**Workaround: query-based skip instead of `-i`:**

```bash
find /mnt/music/library/album -mindepth 2 -maxdepth 2 -type d | while read dir; do
  first_flac=$(find "$dir" -maxdepth 1 -name "*.flac" 2>/dev/null | head -1)
  if [ -z "$first_flac" ]; then
    continue
  fi
  if ! beet ls path:"$first_flac" 2>/dev/null | grep -q .; then
    echo "$dir"
  fi
done > /tmp/new-folders.txt
```

For each folder, check if its first FLAC's exact path is in the Beets DB. If not, the folder is genuinely new; import it. This uses exact path match on the file field, not the flaky regex on directory that a first attempt tried.

106 folders identified. Filtered out multi-disc parents (Opeth Watershed Disc 1, TesseracT Polaris Disc 1, Korn Take a Look in the Mirror Disc 1, Cradle of Filth Midnight in the Labyrinth CD1/CD2, Evile Infected Nations Disc 1, Linkin Park Meteora Disc 1) and one known-problematic album (Chimaira The Impossibility of Reason has duplicate tracks). 98 remained.

**Pattern to internalise:** `-i` tracks paths, not DB entries. If paths change after import (via `beet move` or manual rename), incremental state becomes stale. For a library that's had `beet move` run against it, query-based skip is more reliable than the `-i` flag.

Also: **the first attempt at query-based skip used regex** (`beet ls -a "path::^${dir}/"`) which mishandled the special characters in album folder names (parens, spaces, `¡`, `!`, `?`, apostrophes). Switched to exact-string match on a file inside the folder (`beet ls path:"$first_flac"`), which handled all the special chars trivially.

---

## Part 7: The `read` loop stdin steal

First bulk import attempt used the obvious shell pattern:

```bash
while read dir; do
  beet import "$dir"
done < /tmp/bulk-safe.txt
```

**What went wrong:** the loop's `< /tmp/bulk-safe.txt` redirects stdin. When Beets hit a match prompt for Opeth Deliverance (86% match, needing user input), it read from stdin — which was now the file, not the keyboard. Beets consumed the next line of `bulk-safe.txt` as the answer to its prompt. That line wasn't a valid response (it was a file path), so Beets re-asked, consumed another line, re-asked, and so on until the file was exhausted. Then: `error: stdin stream ended while input required`.

Nothing actually imported — the loop crashed at the first prompt before any commit.

**Fix: use a separate file descriptor for the loop input:**

```bash
while read -u 3 dir; do
  echo "=== $dir ==="
  beet import "$dir"
done 3< /tmp/bulk-safe.txt 2>&1 | tee /tmp/beets-bulk-import.log
```

`3< /tmp/bulk-safe.txt` opens the file on FD 3. `read -u 3` reads from FD 3 specifically. Beets keeps stdin (FD 0) attached to the terminal, so its prompts get real keyboard input.

**Pattern to internalise:** any interactive tool driven by a while-read loop needs stdin protected. Piping via `<` redirects stdin for the whole loop body, so anything inside that reads from stdin gets file lines instead of user input. FD 3 (or any other free descriptor) is the standard workaround.

Applies broadly: `xargs`, `apt`, `docker`, any CLI with interactive confirmations. This is one of those bash idioms that shows up in every serious loop-drives-tool script.

---

## Part 8: The 98-album bulk import — what actually happened

With the FD 3 fix and `timid: no` in config (`sed -i 's/timid: yes/timid: no/' ~/.config/beets/config.yaml`), fired the bulk:

```bash
while read -u 3 dir; do
  echo "=== $dir ==="
  beet import "$dir"
done 3< /tmp/bulk-safe.txt 2>&1 | tee /tmp/beets-bulk-import.log
```

Approximately 45 minutes to work through. Most albums auto-accepted at high confidence (90%+ matches). Handful prompted for human judgement:

**Prompts encountered and how handled:**

- **Monuments — Gnosis (Bonus Tracks Edition):** MB only has the standard "Gnosis" release, not the Bonus Tracks Edition variant. Applying would have lost tracks (bonus track 10, plus tracks 11-12 tagged wrongly). **Skipped**, will submit release to MB or use as-is later.
- **The Contortionist — Intrinsic (both editions):** the Deluxe (11 tracks) got auto-imported despite yesterday's intent to skip. Turns out yesterday's skip held, but the Deluxe was in the bulk-safe.txt list from today. MB still has typos (Sollipsis, Dreaming Schematic) — voting on yesterday's edits hasn't completed. **Skipped the standard**, deferred re-import until MB edits accept (~Sep 25).
- **Dimmu Borgir — Death Cult Armageddon:** accidentally applied the standard-edition match without checking the 14-track version needed (folder has 2 orchestral bonus tracks). Left it for now — will re-import with correct MBID after finding the right edition on MB.

**Broad pattern from the bulk:**

Beets' auto-tagging is very good for well-catalogued mainstream releases (Metallica, Slipknot, Green Day, Rammstein, Tool — all fine). It falters on:

- **Deluxe / Special / Bonus Track editions** where MB has the standard but not the specific variant
- **Regional variants** (UK vs US press with different bonus tracks, e.g. The Rasmus Dead Letters UK edition)
- **New releases** not yet in MB (Marrow Deep 2026, Parasomnia 2025 Dream Theater, Pale White Dot 2026 Periphery)
- **Multi-disc box sets** where discs are in separate folders — Beets treats each as its own release rather than one multi-disc entity
- **Instrumental / demo variants** (Dream Theater's Lost Not Forgotten Archives — Train of Thought Instrumental Demos)

**Pattern to internalise:** `timid: no` is safe for well-catalogued mainstream albums, risky for anything with edition variance. For a mixed library, the compromise is to do the mainstream in bulk with `timid: no`, then handle the edge cases with `timid: yes` (or manually with `beet import --set mb_albumid=<mbid>`) so they get real attention.

---

## What's actually running now

Substantial changes since yesterday's session:

- **185 albums Beets-managed** (up from 92) with canonical tags, filenames, and paths
- **`beet move` executed** — 289 renames, no data loss, multi-disc consolidated (Retrospective 3xCD → flat 32-track folder)
- **Paths template fixed** to include `album/` / `ep/` / etc. prefix explicitly per template
- **26 orphan folders cleaned** — leftover Whipper metadata from pre-move paths
- **1583 FLACs with embedded PICTURE blocks** (all Beets-managed content)
- **External cover.jpg systematically hidden** in Beets-managed folders to force Navidrome onto embedded art
- **qBT torrent count down** from ~40 to ~22 by removing duplicates whose audio is already library-linked
- **Full pre-move backup** at `/mnt/music/library-backup-20260919-pre-move/` (98GB, verified match)
- **Uneven Structure 8 (Reworked Version) split and imported** — the one manual cue+flac split from today
- **Dream Theater — Train of Thought (2003)** grabbed by Lidarr mid-session, imported cleanly (7 tracks, standard release)

Deferred items:
- Dimmu Borgir Death Cult Armageddon re-import with correct 14-track edition MBID
- Contortionist Intrinsic (std + Deluxe) re-import after MB voting completes on typo edits (~Sep 25-26)
- Monuments Gnosis Bonus Tracks Edition — submit to MB or use-as-is
- Multi-disc unmanaged albums: Uneven Structure Februus, Cloudkicker Solitude, Animals as Leaders Joy of Motion, Periphery self-titled, Chimaira Special Editions, Evanescence Bitter Truth 3xCD
- Rename Trivium Silence In The Snow duplicate case-only folder (both variants exist on ext4)
- Investigate chroma/embedart FLAC decode errors (cosmetic — art embeds fine, just warning noise)
- Fix `split-flac-albums.sh` Skip B logic to tolerate `[catalog code]` suffixes in album names
- Systematic scan for other broken Whipper rips (`.flac.part` files with no audio)

Bitwarden entries added this session: none.

---

## Things worth reading further

- **Beets path templates** — [beets.readthedocs.io/en/stable/reference/pathformat.html](https://beets.readthedocs.io/en/stable/reference/pathformat.html) — the reference for what `$field`, `%aunique{}`, `albumtype:ep`, and other template constructs actually do. Would have prevented today's misconfiguration.
- **Beets query syntax** — [beets.readthedocs.io/en/stable/reference/query.html](https://beets.readthedocs.io/en/stable/reference/query.html) — `path:"..."` vs `path::"..."` (regex) matters, and understanding this saved the query-based skip logic once regex kept failing on special characters.
- **`shnsplit` and `cuetag`** — man pages worth reading before splitting any cue+flac. The `%n - %t` format string, the ordering of shnsplit then cuetag, and the handling of multiple cue files per folder all have gotchas.
- **Bash file descriptor redirection** — the GNU bash manual's Redirections section, specifically `n<file` for opening an arbitrary FD. Underused in day-to-day scripting but essential for interactive tools inside loops.
- **Navidrome CoverArtPriority** — [navidrome.org/docs/usage/configuration-options/#coverartpriority](https://navidrome.org/docs/usage/configuration-options/#coverartpriority) — documents what the default priority chain is, though today's behaviour suggests documentation and actual behaviour diverge in edge cases.

---

## Concepts that came up in passing worth knowing about

- **cue+flac vs per-track FLAC** — cue+flac stores an entire album in one big FLAC with a `.cue` file describing where tracks begin/end. Cheaper in filesystem overhead, harder for music players and taggers that expect one-track-per-file. Splitting is the standard normalisation.
- **Hardlinks and Lidarr** — hardlinks are two directory entries pointing at the same inode. Lidarr uses them on same-filesystem imports to avoid duplicating audio data. `stat -c '%i'` shows the inode; two paths with the same inode are hardlinked and deletion of one doesn't touch the other.
- **`shnsplit` vs `cuebreakpoints | shnsplit`** — the latter is the portable idiom for older cue files. `shnsplit -f "file.cue"` handles both cases modernly.
- **Beets' `--pretend` vs `--incremental`** — `--pretend` shows what Beets WOULD process (files it can see), not what it WOULD skip (checks against state). Two different questions.
- **NFS `all_squash` and GID mismatches** — Navidrome's UID 1000 matches NFS's `anonuid=1000`, but its GID 991 doesn't match `anongid=1000`. Read access works because file permissions include world-readable; writes would fail. Fine for a read-only Navidrome.
- **SQLite `-wal` and `-shm` files** — SQLite's write-ahead log and shared memory files. Deleting them (with the database stopped) forces SQLite to reload cleanly. Not the same as deleting the main `.db` file, which is a full reset.
- **Same-name albums on case-insensitive vs case-sensitive filesystems** — ext4 treats "Silence In The Snow" and "Silence in the Snow" as distinct directories; NTFS/APFS would treat them as one. Beets renames don't handle this gracefully; the old folder can be left behind.
- **`beet remove -a` semantics** — removes DB entries and OPTIONALLY files. The prompt "remove files?" is important: "yes" deletes audio, "no" keeps files but purges DB pointers. For DB cleanup only, always "no".
- **Track duration in tags vs actual audio** — tags describe the release's canonical timing per MB. Actual audio decodes to whatever the FLAC contains. Players read the audio's real duration for playback. Tag/audio mismatch is normal from re-tagging against MB canonical data and doesn't affect playback.
- **`timid: no` vs `timid: yes` in Beets** — timid asks for confirmation on every match; non-timid auto-applies strong matches. Bulk work benefits from non-timid; edge cases benefit from timid. Toggling per bulk vs one-off is a legitimate workflow.

---

*Written from the LemonLab session of 19 September 2026. Second half of the two-day Beets pipeline arc — yesterday established the pattern for 77 albums, today scaled it to 185 across a full-library reorganisation. The path-template disaster and the cover-art dead ends are the two lessons I'd most want to remember: dry-runs only help if you actually read the destination paths, and "the config says it should work" doesn't guarantee it does when the runtime behaviour disagrees. Also filed: any while-read loop driving an interactive tool needs FD 3 for its input; it's the sort of thing that seems obvious in retrospect and costs an entire bulk run when forgotten.*
