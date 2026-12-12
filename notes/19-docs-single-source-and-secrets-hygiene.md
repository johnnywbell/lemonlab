# LemonLab: One Source of Truth, a Home Git Server, and a Leak Caught Before It Happened

*12 December. Lab documentation had spread across six places: a private infrastructure doc, an Obsidian vault holding a month-old copy of it, this public repo's working folder, a desktop folder of study notes, the Downloads folder, and another project's docs. Consolidating it found a real WireGuard private key in a note waiting to be published here. This note covers how the docs were consolidated, how they're backed up without a third party, and the guard that now stops this repo from ever publishing that kind of thing.*

---

## Where we started

- A **private infrastructure doc** (IPs, MACs, credentials *names*, the real layout) kept current in a local git repo, deliberately never pushed anywhere.
- An **Obsidian vault** for reviewing and planning, containing a *copy* of that doc from 19 November — 88 lines out of date — plus a Kanban backlog whose "to do" column held work finished days earlier.
- **This public repo**, with six session notes (06–11) and a guide written but never committed, plus an untracked "work in progress" folder holding backlog documents with personal and career sections.
- Study notes on the desktop, terminal session logs in Downloads (a folder that gets cleared regularly), and an old pipeline project folder.

The doc called itself the "single source of truth". It wasn't.

---

## Part 1: One copy, many views

Copying files into the vault was what caused the drift. So the vault doesn't hold copies any more; it **links** to the real repositories:

```
vault/
  lab/        → the private infrastructure repo
  portfolio/  → this public repo
  music-gui/  → the music project's docs
  career/, personal notes, wishlist
  archive/    superseded copies, old backlogs, raw logs
```

Edits made in Obsidian land directly in the git repositories (tested: one edit, then `git diff` in the repo). The backlog board moved *into* the infrastructure repo, so it's version-controlled and updated in the same commits as the work it tracks. Superseded copies were archived, not deleted, and scattered files were moved out of folders that get cleaned.

One practical check first: Obsidian was installed as a Flatpak, which only follows links to places its sandbox can see. Its permissions included the home directory, so the links work.

### Generalisable lesson

"Single source of truth" fails through copies, not through bad intentions. The fix is structural: make the convenient view a window onto the source, so there's nothing to keep in sync.

---

## Part 2: Backing up private docs without giving them to a third party

The private repo had no remote: one copy, on one desktop disk. The options:

- **A private GitHub repo:** easy, but it puts a map of the home network on a third party's servers, and one visibility mistake makes it public.
- **A git server on the lab itself:** nothing leaves the house.

The lab already has a container with git and nightly backups (the Ansible control node), so it became the git server:

- A dedicated `git` user whose shell is **`git-shell`**: it can push and pull, and refuses anything else (tested: `ssh git@… id` → refused).
- One authorised key (the desktop's), prefixed with `restrict`: no forwarding, no PTY.
- Two bare repositories: the infrastructure repo, and the **personal half of the vault** — a separate repo whose `.gitignore` excludes the three linked folders, so personal notes and lab docs can never end up in each other's history.
- Verified with fresh clones of both, diffed against the working copies.

Copies now: desktop → git server container → its nightly vzdump on pve-nas → pulled to the ThinkCentre's backup disk (note 17). Still nothing off-site; that's on the board.

---

## Part 3: The leak that nearly happened

Before publishing the six waiting notes, everything that is or could become public was scanned: both GitHub repos (tracked files **and full history**), and the untracked files in this repo's folder. The scanner reports the file, line and *type* of match, never the value.

- **Already public (notes 01–05 and history):** clean. The "passwords" were placeholders, the only email was GitHub's no-reply address.
- **Waiting to be committed:**
  - Note 06 contained a **real WireGuard private key**: correct 44-character format, not a placeholder. Ironically, it was in the section describing that very key's accidental exposure and rotation.
  - Note 11 had the ISP's addresses and the cable modem's MAC.
  - Notes 09 and 11 had real LAN and Tailscale addresses, against this repo's own sanitisation rules.

None of it had been published, but a single `git add . && git push` would have done it. The notes were redacted to the conventions in `notes/README.md`. Test copies of the originals were shredded, and git's unreachable objects pruned, because even a local `git hash-object` leaves a copy in `.git/objects`.

### Generalisable lesson

A rotated secret is still a secret in your notes. And "I'll sanitise it before I commit" is a promise to a future, busier self. Make the tooling keep it instead.

---

## Part 4: A pre-commit guard

This repo now has a local pre-commit hook that scans **staged** content and refuses the commit if it finds:

- real LAN addresses (the published convention is `192.168.x.N`);
- real Tailscale addresses (convention: `100.x.x.x`);
- MAC addresses, private key blocks, WireGuard-shaped keys;
- email addresses other than GitHub's no-reply;
- public IPv4 addresses, apart from well-known resolvers;
- a `password`/`secret`/`api_key`/`token` followed by a real-looking value (placeholders like `<…>` or `[redacted]` pass);
- UUIDs next to "token" or "secret" (Proxmox token secrets are UUIDs; MusicBrainz IDs elsewhere pass).

Deliberate exceptions (for example, public CDN addresses quoted in a DNS lookup) go in a local allow-list, one exact string per line.

The hook was tested both ways before relying on it: fed the **original, unredacted** notes, it blocked every finding, including the key; fed the redacted notes, it passed apart from one item left for a human decision.

Hooks live in `.git/hooks`, which git never pushes, so the guard itself publishes nothing about what it looks for in this specific lab.

---

## What's running now

- One copy of each document; the Obsidian vault links to the repositories.
- A home git server for the private docs and the personal vault, backed up through the lab's own backup chain.
- A pre-commit leak guard on this public repo.

## Still to do

- Off-site, encrypted copy of the private repos.
- Auto-commit for vault edits made in Obsidian.
- Decide which contact details (if any) belong in public notes.

## Skills exercised

Documentation architecture · Obsidian vault design with symlinks · self-hosted git with `git-shell` and restricted keys · secret scanning across history and untracked files · redaction to a published convention · git object hygiene · pre-commit enforcement tested against known-bad input
