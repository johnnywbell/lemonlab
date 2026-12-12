# LemonLab: Building pve-nas — From September Spec to a Running Second Node

*October to 18 November. The NAS went from a parts list in note 11 to a second Proxmox node on the switch, hardened to the same standard as the first. The final build drifted a long way from the September spec, and one parts decision quietly created the lab's biggest risk: it left the music library with a single copy.*

---

## Where we started

Note 11 ended with an MSI B760M board passing socket inspection and a plan built around a storage-first box: i5-12400, DDR4, a small NAS case, three 12TB drives eventually, and the ThinkCentre staying on as the container host. Budget estimate for the full spec was £1,100–1,200, acquired in stages.

By 18 November: a Proxmox VE 9.2 node called `pve-nas`, statically addressed, root protected by TOTP, Ansible-managed, on the Homepage dashboard, living in a cupboard. No data drive yet. The plan had also shifted from "storage box" to "storage box that will eventually run everything", which drives most of December's work.

---

## Part 1: Plan versus what was actually built

| Part | September plan | What went in |
|---|---|---|
| CPU | i5-12400 (CeX, used) | i5-14400 (used, eBay) |
| Board | MSI B760M, DDR4 variant | MSI B760M GAMING PLUS WIFI, **DDR5** variant |
| RAM | 32GB DDR4-3200 | 32GB DDR5-6000 (Klevv Urbane V) |
| Case | Jonsbo N4 | Fractal Design Node 804 |
| PSU | be quiet! 550W, then Corsair RM650e by note 11 | Corsair RM650e 650W |
| Cooler | — | Thermalright AXP90-X47 (low profile) |
| Boot disk | budget NVMe | Crucial BX500 1TB SATA SSD (repurposed) |
| Data | 3× 12TB, later | 1× Seagate IronWolf 8TB (arrived 9 Dec — note 13) |

The reasons for each individual swap weren't written down at the time, and this note won't invent them. The likely drivers were the usual three: **cost** (used parts and price swings over the two months), **availability**, and **the project growing** — by November the box was no longer just storage but the future home of every service, which favours more cores, more RAM headroom and a roomier case.

### What stayed constant

The one requirement that survived every revision: **an iGPU**. The F-series CPUs were ruled out in September because Quick Sync matters for a future Jellyfin and because a headless box still needs a console for install and recovery. The i5-14400 keeps both.

### Why the RAM matters more than it looks

32GB was always "the general-purpose VM lab's purpose", not storage overhead. A Windows Server + AD lab wants 12–20GB on its own. Sizing for that up front is what made "move every container onto this box" a realistic option later.

### Generalisable lesson

A spec is a hypothesis. Prices, availability and the role of the box all moved in two months. What's worth writing down isn't the parts list, it's the *requirements* the parts were chosen against (iGPU, RAM headroom, quiet enough for a cupboard), because those are what let you re-decide quickly when the parts change.

---

## Part 2: The boot disk decision that created a risk

The boot disk was a Crucial 1TB SATA SSD that was already in the house — but it wasn't idle. It was the desktop's `/mnt/backup`, the second copy of the music library.

Moving it into pve-nas saved buying a boot drive. It also meant that from mid-November the library existed **only** on the desktop's WD drive. That was known at the time and written into the lab's main doc as a warning at the top of the backup section, in capitals.

### Why it was accepted

- The 8TB was already budgeted and expected within weeks.
- The media is re-acquirable (it was all fetched through the lab's own pipeline), so the worst case was painful, not catastrophic.
- The alternative — buying a boot drive to keep a backup alive for a few weeks — was money the 8TB needed.

### Why it's worth recording anyway

Because it's exactly the kind of trade-off that goes unrecorded and is then forgotten. A risk you've accepted is fine. A risk you've forgotten you accepted is how people lose data. The warning stayed in the doc until note 13's cut-over check closed it.

---

## Part 3: Bringing it up to fleet standard

The ThinkCentre had weeks of hardening behind it (notes 03, 04). A new node that's weaker than the rest becomes the way in, so the checklist was "same as the first node, no exceptions":

- **Static address** at `192.168.x.10`, deliberately *outside* the router's DHCP pool (`.100`–`.249`), so no reservation is needed and nothing else can ever be handed that address.
- **Enterprise repos → no-subscription**, so updates work without a licence.
- **Root 2FA**: TOTP in an authenticator app, recovery keys in the password manager, and a test login using a recovery key before trusting it.
- **SSH key-only**, via the existing Ansible `harden-ssh.yml` playbook rather than by hand. Adding pve-nas to the inventory under a `[proxmox]` group and running `update.yml` + `harden-ssh.yml` proved the node was manageable the same way as everything else.
- **DNS name** in Pi-hole (`pve-nas.lan`) and an SSH alias on the desktop.
- **Homepage widget** — at the time with a scoped API token (note 15 revisits how scoped it really was).

### Generalisable lesson

Onboarding a host through the same automation as the existing fleet is itself the test. If the playbooks run clean against the new node, it's at parity; if they don't, you've found the drift before an attacker or an outage does.

---

## Part 4: Physical placement

pve-nas lives in a downstairs cupboard. Cooling is passive: two holes, cold air in low from the under-stairs space, warm air out high. The floor is concrete, so 3D-printed PETG riser feet (Node 804 feet, scaled up) are planned to lift the intake off the floor. Dust filters go on the maintenance list.

This also explains a constraint that shows up later: the cupboard has Ethernet via the switch, but the desktop that held the library is **WiFi-only** until the structured cabling job happens. Every large copy in note 13 is bounded by that.

---

## What's running now (18 Nov)

- `pve-nas`: Proxmox VE 9.2, i5-14400, 32GB DDR5, boot + container storage on the 1TB SSD (ext4 on LVM-thin, the single-disk default).
- At fleet parity: static IP, root TOTP, key-only SSH, Ansible-managed, on Homepage.
- No data drive. No containers yet.

## Still to do (as of this note)

- Fit and burn in the 8TB — note 13.
- Decide how containers move between two non-clustered nodes — note 14.
- Close the single-copy risk on the library — note 13.

## Skills exercised

Hardware selection against requirements rather than parts lists · Proxmox install and post-install hardening · TOTP and recovery-key verification · onboarding a host through existing Ansible playbooks · explicit risk acceptance and documenting it
