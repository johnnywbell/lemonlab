# Single-FLAC Image Rip Recovery Guide

Sep 13, 2026 (v4)

## What this covers

Some torrents ship albums as one giant FLAC file plus a `.cue` sheet describing where tracks start/stop. Lidarr can't import these because it expects one file per track. This guide splits them into per-track FLACs, tags them from the cue, and moves them into the library.

## Prerequisites

Tools installed on the desktop (already done, but for reference):

```bash
sudo apt install shntool cuetools flac
```

Note: `cuetag` on Debian/Ubuntu, NOT `cuetag.sh` — that name is documented in some guides but doesn't exist in the package.

**For hi-res files (24bit and/or 88.2kHz+), also install flacon** — shnsplit's cue timing is CD-locked (44.1kHz/16bit assumption) and produces corrupted splits on hi-res sources. Flacon handles hi-res correctly:

```bash
# Install via Flatpak (PPA has patchy Ubuntu 24.04 support)
flatpak install -y flathub com.github.Flacon

# Grant access to your music mount (Flatpak sandbox default only allows ~/Downloads and ~/Music)
flatpak override --user --filesystem=/mnt/music com.github.Flacon

# Run
flatpak run com.github.Flacon
```

## Step 1 — Detect single-FLAC albums

From any shell on the desktop:

```bash
find /mnt/music/incoming -maxdepth 4 -not -path "*/.temp/*" -name "*.cue" -printf "%h\n" | sort -u | while read dir; do
    flac_count=$(find "$dir" -maxdepth 1 -name "*.flac" | wc -l)
    if [ "$flac_count" -eq 1 ]; then
        echo "SINGLE FLAC: $dir"
    fi
done
```

Only reports folders with exactly one `.flac` file (single-file image rip). Folders that also contain a `.cue` but already have split tracks are skipped.

Two important flags on the outer `find`:
- `-maxdepth 4` — catches nested candidates like `Dimmu Borgir [restored]/2005 - Stormblast MMV/` (depth 3) and `Uneven Structure/CD 1/` (depth 3). The old maxdepth of 2 missed these.
- `-not -path "*/.temp/*"` — excludes qBittorrent's in-flight download folder. Never process a file that's still downloading — you'll get corrupt/truncated tracks or the split will error partway through.

**Check for hi-res files before running the script.** shnsplit fails on anything above CD quality (44.1kHz/16bit). Any hi-res candidate needs the flacon workflow instead (see "Hi-resolution FLAC files" in edge cases).

```bash
# For each candidate from the previous command, check bit depth and sample rate
find /mnt/music/incoming -maxdepth 4 -not -path "*/.temp/*" -name "*.cue" -printf "%h\n" | sort -u | while read dir; do
    flac_count=$(find "$dir" -maxdepth 1 -name "*.flac" | wc -l)
    if [ "$flac_count" -eq 1 ]; then
        flac_file=$(find "$dir" -maxdepth 1 -name "*.flac" | head -1)
        rate=$(metaflac --show-sample-rate "$flac_file")
        bps=$(metaflac --show-bps "$flac_file")
        if [ "$rate" != "44100" ] || [ "$bps" != "16" ]; then
            echo "HI-RES ($bps-bit / $rate Hz): $dir"
        else
            echo "CD-QUALITY: $dir"
        fi
    fi
done
```

- `CD-QUALITY` entries → use the script (Step 2 onwards)
- `HI-RES` entries → use flacon (see edge cases section below)

## Step 2 — Dry-run the split script

Script location: `~/repos/lemonlab/scripts/split-flac-albums.sh` (symlinked to `~/split-flac-albums.sh` for convenience).

Dry-run first — shows what WOULD be done without doing it:

```bash
~/split-flac-albums.sh
```

Reports per album:
- Artist (from cue `PERFORMER` field)
- Album (from cue `TITLE` field)
- Year (from cue `REM DATE` field — may show `<unknown>` if missing)
- Cue and FLAC filenames

**The script has three skip mechanisms.** All fire during dry-run and real run:

**Skip A — Already split in-place.** If the folder already contains files matching `NN - *.flac`, script skips. This handles re-runs where you split earlier and left the tracks in incoming (not yet moved to library).

**Skip B — Already in library.** Script extracts the artist and album from the cue, then checks `/mnt/music/library/album/{Artist}/` for any subfolder containing the album name. If found, skips. This handles the normal workflow where you split, move to library, and leave source files in incoming for seeding.

Skip B output format:
```
SKIP (already in library: /mnt/music/library/album/Textures/Polars (2004)): /mnt/music/incoming/2004 - Polars
```

**Skip C — Manual skip list.** A hardcoded list of paths at the top of the script that always skip, regardless of what Skip A and Skip B would decide. Used for known edge cases where Skip B misfires (see below).

Skip C output format:
```
SKIP (manual list): /mnt/music/incoming/Chimaira [Japan RRCY-21248]
```

Review the dry-run output for anything weird before executing:
- Malformed artist names (folder name leaking into PERFORMER field)
- Missing year (need to derive from folder name or MusicBrainz)
- Unusual album title punctuation (forward slashes, brackets, etc.)
- Anything appearing as a candidate that you know is already in your library (means Skip B misfired — see edge cases below)

## Step 3 — Run the split for real

```bash
~/split-flac-albums.sh run
```

For each unskipped album:
1. Splits the single FLAC into per-track files named `NN - Track Title.flac` using cue timing info
2. Applies per-track tags (ARTIST, ALBUM, TITLE, TRACKNUMBER) via `cuetag`
3. Leaves the original files in place (single FLAC, cue, log) so qBittorrent keeps seeding cleanly

You may see `cueprint: error: track number out of range` warnings during tagging. Cosmetic — cuetools tries to read one past the last track index and complains. Tags apply correctly regardless. Verify by checking a couple of tracks (see Step 4).

## Step 4 — Verify one split before mass-moving

Pick one album, check tags:

```bash
metaflac --show-tag=ARTIST --show-tag=ALBUM --show-tag=TITLE --show-tag=TRACKNUMBER \
    "/mnt/music/incoming/<some-album>/01 - "*.flac
```

Expected output:
```
ARTIST=<Artist Name>
ALBUM=<Album Title>
TITLE=<Track Title>
TRACKNUMBER=01
```

If tags look right, proceed. If TITLE or ARTIST are blank or wrong, the cue file's metadata is bad — needs manual tagging or MusicBrainz Picard.

Also check the last track (sometimes the cueprint errors mean tag application skipped it):

```bash
metaflac --show-tag=ARTIST --show-tag=ALBUM --show-tag=TITLE --show-tag=TRACKNUMBER \
    "/mnt/music/incoming/<some-album>/11 - "*.flac
```

(Substitute the actual last track number.)

## Step 5 — Check for cover art per album

```bash
ls "/mnt/music/incoming/<album-folder>/" | grep -iE "folder|cover|jpg|jpeg|png"
```

Look for:
- `folder.jpg` or `Folder.jpg` — standard, keep
- `cover.jpg` or similar — standard, keep
- `IMG_XXXX.JPG`, `scan.jpg`, or files in a `SCANS/`, `Covers/`, `Artwork/` subfolder — likely booklet scans, NOT album cover. Skip.

If no suitable cover found, don't worry — Lidarr fetches cover art from MusicBrainz on rescan anyway.

## Step 6 — Move to library

For each album, one at a time (don't batch — folder names need manual verification):

```bash
mkdir -p "/mnt/music/library/album/<Artist>/<Album Title> (<Year>)"
mv "/mnt/music/incoming/<source-folder>/"[0-9]*.flac \
   "/mnt/music/library/album/<Artist>/<Album Title> (<Year>)/"
```

Then copy cover art if found (use `cp`, not `mv`, so qBittorrent still has the source file for seeding):

```bash
cp "/mnt/music/incoming/<source-folder>/Folder.jpg" \
   "/mnt/music/library/album/<Artist>/<Album Title> (<Year>)/folder.jpg"
```

Note: rename to lowercase `folder.jpg` in destination for consistency. Lidarr and Strawberry both accept either case, but consistency helps.

## Step 7 — Rescan Lidarr

Lidarr → Artists → click into affected artist → refresh icon (top of artist page).

Or bulk: Library → Update Selected (with all affected artists selected).

Verify each new album shows all tracks as present (green), not missing.

If Lidarr doesn't have the album in its DB (e.g. a compilation or reissue that's filtered out by the Metadata Profile), tracks will be visible on disk but Lidarr won't track them. Two options:
- Leave the files in place — Strawberry sees them, plays them fine, Lidarr just ignores
- Move the album folder outside Lidarr's managed root (e.g. into `library/compilation/`)

## Adding to the manual skip list

When you find an album that keeps showing as a candidate but is already processed (Skip B misfired), add it to the manual skip list in the script.

**Edit the script:**

```bash
nano ~/repos/lemonlab/scripts/split-flac-albums.sh
```

Find the `MANUAL_SKIP` array near the top:

```bash
MANUAL_SKIP=(
    "/mnt/music/incoming/Chimaira [Japan RRCY-21248]"
    "/mnt/music/incoming/Architects - Lost Forever ,, Lost Together (2014) [FLAC]"
)
```

Add a new line for the offending path — copy the exact path from the dry-run output between the quotes. Watch for:

- **Trailing slash** — don't include it. The find output produces paths without trailing slashes; the comparison is exact-string.
- **Special characters** — commas, brackets, ampersands are fine; the quotes protect them.
- **Case** — must match filesystem case exactly (Linux is case-sensitive).

Save (Ctrl+O, Enter, Ctrl+X). No `chmod` or restart needed — next run picks up the change.

**Verify by re-running dry:**

```bash
~/split-flac-albums.sh
```

The newly-added path should now show as `SKIP (manual list): ...` at the top of output.

**When to use manual skip vs the `~/staging/` workaround:**

- **Manual skip (permanent):** the album is genuinely already processed and you're going to keep the source in incoming for seeding. Add it to the list once, forget about it.
- **`~/staging/` (temporary):** you're testing something, or the album needs re-splitting for some reason, or you're not sure whether to keep it. Move it aside for one run, put it back after.

The manual skip list also protects against accidental damage: if you later delete the library copy of that album, the script won't automatically re-create it from the incoming source. That's usually what you want (the deletion was intentional), but worth knowing.

**Cleanup — removing entries:**

If an album is deleted from your library and you WANT the script to re-detect it, remove that path from the `MANUAL_SKIP` list. Save. Next run will treat it normally.

---

## Edge cases and gotchas

### Hi-resolution FLAC files
Anything above CD quality (44.1kHz/16bit) will fail with shnsplit. Symptoms in the script output:

```
shnsplit: warning: m:ss.ff format can only be used with CD-quality files
Splitting [Album.flac] (49:28.387) --> [01 - Track.flac] (4:50.400) :   0% ERROR
shnsplit: warning: error while transferring 167270400 bytes of data
shnsplit: error: failed to split file
```

Cause: shnsplit's cue timing assumes 75 frames per second (CD standard). Hi-res files have different sample counts, so timing calculations produce garbage split points and the encoder fails immediately.

**Fix: use flacon for these.** Flacon handles arbitrary sample rates and bit depths correctly.

Confirm hi-res before switching tools:

```bash
metaflac --show-sample-rate --show-bps "/mnt/music/incoming/<album-folder>/<album>.flac"
```

If output shows anything other than `44100` and `16`, you're hi-res.

**Flacon workflow (per album):**

1. Launch: `flatpak run com.github.Flacon`
2. **File → Open** (or the `Add disc` toolbar button)
3. Navigate to the album folder in `/mnt/music/incoming/`, select the `.cue` file (Flacon reads it and finds the FLAC automatically)
4. Verify the metadata panel on the left:
   - Artist, Album — should populate from the cue
   - Year — often blank if cue lacks REM DATE, fill it in manually
   - Genre — optional
5. Set output format to **FLAC** (defaults to WAV — change it)
6. Click the cog icon next to Format to open Preferences:
   - Directory: `~/Music` (Flatpak sandbox default)
   - Pattern: `%n - %t` (matches script convention)
   - Compression: **8** (max, still lossless, better ratio)
   - Maximum bit depth: **Same as source** (preserves 24bit)
   - Maximum sample rate: **Same as source** (preserves 96kHz)
   - ReplayGain: **Disabled** (Lidarr/Strawberry handle this if needed)
   - CUE and cover image tab: **embed cover art** if available
7. Verify the File column shows expected filenames (`01 - Title.flac` etc.)
8. Click **Convert** in the top toolbar
9. Wait — hi-res + compression 8 takes a couple minutes per album

Output lands in `~/Music/`. Move to library the same way as with the script:

```bash
mkdir -p "/mnt/music/library/album/<Artist>/<Album> (<Year>)"
mv ~/Music/[0-9]*.flac "/mnt/music/library/album/<Artist>/<Album> (<Year>)/"
```

**Add hi-res albums to the manual skip list** after processing, so future dry runs don't flag them. They'd fail on shnsplit again anyway:

```bash
nano ~/repos/lemonlab/scripts/split-flac-albums.sh
# Add the incoming path to MANUAL_SKIP array
```

### Hi-res workflow limitations

- **One album at a time.** Flacon is a GUI, no batch mode.
- **Manual output move.** Nothing writes directly to `/mnt/music/library/`. The Flatpak sandbox has `~/Music` access by default; extending to `/mnt/music/library/` needs another `flatpak override` call, but you're moving manually anyway to place in the right artist/album folder.
- **Flatpak GUI overhead.** First launch is slow. Once running, it's fine.

If you regularly deal with hi-res single-FLAC rips, the workflow adds real time. Worth it for anything you can't replace — mostly older prog metal, jazz, classical releases where hi-res is available and CD-only is uncommon.


### Malformed artist name from cue
Example: `Chimaira [Japan RRCY-21248]` — the folder name bled into the cue's PERFORMER field. Split will work, but when moving to library, manually use the correct artist name (`Chimaira`), not the polluted one.

**Consequence for Skip B:** because the cue's artist is malformed, `find /mnt/music/library/album/Chimaira [Japan RRCY-21248]/` returns nothing, so Skip B doesn't detect the album is already in the library. You'll see it as a candidate on every dry run.

**Fix:** add the path to the `MANUAL_SKIP` list in the script (see "Adding to the manual skip list" above). Or, for one-off runs, move the source folder out of incoming temporarily (`mv "<folder>" ~/staging/`).

### Missing year in cue
Example: `Chimaira - The Impossibility Of Reason 2003` — cue had no `REM DATE`, script showed `Year: <unknown>`. Use the year from the folder name (2003) or look it up on MusicBrainz.

### Forward slash in album title (folder-name mismatch)
Example: `Architects - Lost Forever // Lost Together` — `/` is a filesystem-forbidden character. Check what Lidarr expects the folder to be called first:

```bash
ls "/mnt/music/library/album/Architects/"
```

If Lidarr already has other albums for that artist, match its naming convention (usually `-` replaces `/`). Common Lidarr default per the Colon Replacement / illegal character settings.

**Consequence for Skip B:** the cue's title has `//`, your library folder has `-`. String match fails, Skip B doesn't fire, script attempts to re-split.

**Fix:** add the path to the `MANUAL_SKIP` list (see "Adding to the manual skip list" above). Or, for one-off runs, move source folder out of incoming temporarily.

### Case-sensitivity mismatches
Skip B uses `-iname "*${album}*"` — case-insensitive substring match. Works for most cases. Fails when:
- Punctuation differs (see forward slash example above)
- The library folder name is a substring rather than superset of the album title
- Cue has extra prefix/suffix the library folder doesn't (e.g. `[Deluxe Edition]`)

When Skip B misfires and you don't want to re-split, either add the path to `MANUAL_SKIP` (permanent, see above) or move the source folder to `~/staging/` (one-off).

### Target folder already exists / was previously deleted
If you moved split tracks somewhere and then removed them, the target folder may no longer exist when you re-run. `mv` fails with "No such file or directory". Just recreate:

```bash
mkdir -p "/mnt/music/library/album/<Artist>/<Album> (<Year>)"
```

Then re-run the mv.

### `.temp` folder — in-flight downloads
qBittorrent stores incomplete downloads under `/mnt/music/incoming/.temp/`. The script now excludes this via `-not -path "*/.temp/*"` in the find. Never disable this exclusion — splitting an in-flight file will produce corrupt tracks or fail mid-run, and renaming the `.temp` folder confuses qBittorrent's file tracking.

If you specifically want to process something in `.temp` (e.g. it's stalled and won't ever complete), best to let qBittorrent finish or delete the torrent first via its UI, then the file moves out of `.temp` naturally.

### Multi-disc image rips
Example: `Uneven Structure/CD 1/` + `Uneven Structure/CD 2/`, each containing single FLAC + cue.

Script processes each folder independently — good. Each disc's cue has correct per-disc metadata, tracks split cleanly. But when moving to library, use the multi-disc folder structure Lidarr expects:

```bash
mkdir -p "/mnt/music/library/album/<Artist>/<Album> (<Year>)/CD 01"
mkdir -p "/mnt/music/library/album/<Artist>/<Album> (<Year>)/CD 02"
mv "/mnt/music/incoming/<Artist>/CD 1/"[0-9]*.flac "/mnt/music/library/album/<Artist>/<Album> (<Year>)/CD 01/"
mv "/mnt/music/incoming/<Artist>/CD 2/"[0-9]*.flac "/mnt/music/library/album/<Artist>/<Album> (<Year>)/CD 02/"
```

Note: source folders use `CD 1` / `CD 2` (single-digit), library uses `CD 01` / `CD 02` (zero-padded per Lidarr's Multi Disc Track Format).

### Reissue year vs original year
Example: `Dream Theater - Lost Not Forgotten Archives: Train of Thought Instrumental Demos (2003)` — the cue shows Year: 2022 (reissue year) but the album title parenthetically references 2003 (original recording year). Which to use in the folder name depends on your convention. Common approach: use the release year Lidarr expects, which is usually the earliest release year the album was published under.

### Bonus tracks
Some cue files include "Hidden Track" or "Bonus Track 1" entries. These split correctly but MusicBrainz may not have them as part of the album. Lidarr will import what it recognises and leave the bonus tracks flagged as "unmapped." Harmless — bonus tracks still playable via Strawberry.

### Cue file has weird names
Example: `CDImage.cue` and `CDImage.flac` (rather than named after the album). Script handles this fine — it reads metadata from the cue's PERFORMER/TITLE fields, not the filenames. Output will show correct artist/album regardless.

### Album exists but under different Metadata Profile
Example: Dream Theater's `Lost Not Forgotten Archives - Train of Thought Instrumental Demos` — a demo compilation reissue. Not in Lidarr's list of tracked albums because the Metadata Profile is set to Standard (Album + Studio only, excludes Compilation/Live/Demo).

Files can still live in the library folder — Lidarr just won't track them. Strawberry sees them. If you want Lidarr to track it, either change the Metadata Profile (broad impact — starts wanting live/deluxe editions for every artist) or accept the album as an "off-Lidarr" entry.

## Post-completion cleanup

**Don't delete the source files.** Leave the original single FLAC + cue + log in the incoming folder so qBittorrent keeps seeding.

If you're finished with the torrent (ratio met, no longer seeding, or you never intended to seed): delete via qBittorrent → right-click torrent → Delete permanently (with delete-content option). Removes both the torrent and all its files.

Never delete files from the filesystem directly while qBittorrent is actively seeding — causes qBittorrent to error and potentially re-check the whole torrent.

## Preventing this going forward

Watch for these signals in torrent names when browsing search results — they usually indicate single-FLAC/image-mode rips:

- `EAC.FLAC` or `EAC-FLAC` — Exact Audio Copy, often defaults to image mode
- `FLAC+CUE` — explicit
- `IMAGE` in the name
- `WavPack+CUE`
- Older scene releases with generic tags

Prefer torrents that indicate track-mode: names with `[FLAC]` alone often are, but not always. When in doubt, check the torrent's file list before downloading — if you see one big `.flac` and a `.cue`, it's image mode.

## Takeaway

- Image-mode rips are usually GOOD rips (often EAC-verified) — don't reflexively delete them, split them
- Detection needs the single-FLAC + cue combination, not just presence of a cue
- **Check sample rate and bit depth before running the script.** Hi-res files (anything above 44.1kHz/16bit) fail on shnsplit — use flacon for those.
- The skip logic (A + B) catches ~90% of previously-processed albums automatically. String mismatches (case, punctuation, prefixes) will misfire — for those, add to the `MANUAL_SKIP` list (permanent) or move to `~/staging/` (one-off)
- Manual review at the move-to-library step catches metadata weirdness before it hits the library
- Leave source files in place — qBittorrent seeds them, deleting causes re-check errors
- Never process files in `.temp/` — the script excludes it automatically
- Lidarr rescan is the final validation — anything showing missing after rescan needs individual attention

## Changelog

- **v4 (13 Sep 2026):** Added flacon workflow for hi-res FLAC files (24bit and/or 88.2kHz+) since shnsplit only handles CD quality. New pre-run hi-res detection command in Step 1. Full "Hi-resolution FLAC files" edge case with flacon install, config, workflow, and limitations.
- **v3 (13 Sep 2026):** Added Skip C (manual skip list) documentation. New "Adding to the manual skip list" section explains how to add/remove entries and when to prefer manual skip vs. `~/staging/` workaround.
- **v2 (12 Sep 2026):** Updated to reflect script improvements — deeper find depth (2 to 4), `.temp` exclusion, dual skip mechanism (already-split-in-place + already-in-library). Added edge cases for multi-disc, reissue year, malformed artist names, Metadata Profile exclusion, string-match misfires.
- **v1 (12 Sep 2026):** Initial version, workflow proven on 9 albums.
