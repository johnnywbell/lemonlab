# LemonLab: Auditing Proxmox API Tokens — Finding Root Where "Read-Only" Was Assumed

*10 and 12 December. Adding pve-nas to the Homepage dashboard turned into an audit of every Proxmox API credential in the lab. Two dashboard tokens that had been described as "scoped" turned out to carry full root rights, and the monitoring exporter was still logging in with a password. All three were replaced with password-less, read-only tokens, and each replacement was proven with an allowed request and a refused one.*

---

## Where we started

The README for this repo claimed "least-privilege API accounts using built-in Proxmox roles (PVEAuditor for read-only monitoring access)". Two consumers talk to the Proxmox API on both nodes:

- **Homepage**, for its Proxmox widgets (CPU, RAM, guest counts).
- **prometheus-pve-exporter**, which Prometheus scrapes for per-guest metrics.

Both only ever *read*. The question was whether their credentials could only read.

---

## Part 1: How Proxmox API tokens actually get their rights

A token belongs to a user (`user@realm!tokenname`). What it can do depends on one checkbox, **Privilege Separation**:

- **Privsep on:** the token's rights are the *intersection* of the user's rights and ACLs granted to the token itself. A token with no ACLs of its own can do nothing, even if its user is root.
- **Privsep off:** the token simply *is* the user. A privsep-off token on `root@pam` has full root API access: create, destroy, change any guest, read any config.

### The trap

Create a token with privsep on, forget to give the token its own ACL, and every request returns 403. The common forum fix is "untick Privilege Separation" — which works immediately, because now the token is root. That is almost certainly how the Homepage tokens got their rights.

---

## Part 2: What the audit found

| Credential | Node(s) | What it really was |
|---|---|---|
| `root@pam!homepage` | both | privsep **off**: full root API rights, used by a dashboard |
| `pve-exporter@pve` | pve-nas | already a token, privsep on, PVEAuditor |
| `pve-exporter@pve` | ThinkCentre | a **password** login (stored in the exporter's config) |

Two more findings on the way:

- The exporter's config file on the ThinkCentre was **world-readable** with that password in it. Fixed immediately (`chmod 600`).
- Homepage's config file held both root tokens in plain text, in a container. Anyone who got into the dashboard container would have had root on both hypervisors.

### Generalisable lesson

"Scoped" in your own documentation is a claim, not a fact. Audit the credential, not the description of it. For Proxmox that's one command per node: list tokens and check the privsep column.

---

## Part 3: The pattern used for every replacement

The same recipe on each node:

1. A dedicated user in the **`pve` realm** (Proxmox's own user database, not Linux PAM accounts), created **without a password**. It can't log in to the web UI at all; it exists only to own a token.
2. A token on that user with **privilege separation on**.
3. The built-in **PVEAuditor** role at `/`, granted to **both the user and the token** (with privsep on, the token needs its own ACL, and its effective rights are the intersection).

Homepage got `homepage@pve!widget` on both nodes. The exporter got `pve-exporter@pve!prometheus` on both nodes.

### Proving it, not assuming it

Each new token was tested in both directions:

- A **read** (`GET /nodes`): **200**.
- A harmless **write** (changing a user's comment field): **403**.

A token that passes only the first test might still be overprivileged. Testing that a write is *refused* is what proves the scope.

Then the old credentials were removed: the two root tokens deleted, and the Homepage config backup that still contained them noted as holding dead tokens.

---

## Part 4: Removing a password that Proxmox has no command to remove

On the ThinkCentre, after switching the exporter to its new token, the `pve-exporter@pve` user still had its password. Proxmox's `pveum passwd` can change a password but not clear one, and deleting and recreating the user would also delete its new token and ACLs.

`pve`-realm password hashes live in `/etc/pve/priv/shadow.cfg`, one line per user. Users created without a password simply have no line there (which is exactly what pve-nas's exporter user looked like). So the fix was to remove that user's line, after a backup.

Verified the same way as everything else: the old password against the ticket endpoint returned **200 before** and **401 after**, and the exporter kept scraping because it no longer used the password at all. Config backups that still held the old password were shredded afterwards.

### Generalisable lesson

When a tool's CLI doesn't cover the state you want, look at what a correctly-configured example looks like on disk and make yours match, carefully, with a backup and a before/after test. Here the "correct example" was the other node.

---

## What's running now

- No `root@pam` API tokens anywhere in the lab.
- Every API consumer uses a password-less `pve`-realm user with a privsep-on token and PVEAuditor at `/`: reads succeed, writes are refused.
- No password-based API logins remain.

## Still to do

- Rotate the read-only tokens on a schedule (they don't expire by default).
- When the exporter moved hosts (note 16), its config moved with it; keep that file's permissions tight wherever it lives.

## Skills exercised

Proxmox RBAC (realms, roles, ACLs, privilege separation) · credential auditing · least-privilege service accounts · positive *and* negative authorisation testing · safe direct edits of Proxmox config files · secrets hygiene in config files and backups
