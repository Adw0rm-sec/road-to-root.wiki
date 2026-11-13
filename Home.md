# Road to Root

A hands-on, story-driven Linux privilege-escalation range you run on your own
machine with Docker. You start with a low-privilege foothold on a target; your
job is to become **root** — then write up what you did, how a defender would
catch it, and how they would fix it.

## The engagement

You're an operator for **BlackReef Security**, running a red-team engagement
against the client, **Hollow Industries**. Phishing already got you a standard
user account — `labuser1 / password123` — on their internal boxes, so your
work starts *after* the foothold, not before it. Prove how far an attacker
climbs on each host by reading the root-only flag at `/root/flag.txt`, format
`R2R{...}`.

Every chapter is one compromised host with one class of flaw and several
independent paths to root inside it, so you can fail one and still win.

## Quick start

Clone the repo, bring the range up, and SSH into the first target from the
attacker box:

```bash
git clone https://github.com/Adw0rm-sec/road-to-root
cd road-to-root
make up                                # attacker + target-suid
make attacker                          # shell on attacker
# inside attacker:
ssh labuser1@target-suid               # password: password123
```

`make up` builds and starts two containers on a private Docker bridge network
called `labnet`: the attacker container (with `nmap`, `linpeas`, LES and a few
other staples prefetched) and the `target-suid` box for Chapter 01. `make
attacker` drops you into a shell on the attacker. From there `target-suid`
resolves by name because both containers share `labnet`.

When you're done, `make down` tears the range down. Need a clean slate on a
target you've already broken? `make reset-suid` rebuilds it back to
pristine-vulnerable.

## Campaign roster

| # | Chapter | Root cause | Difficulty | Status |
|---|---|---|:---:|:---:|
| 01 | SUID Bits | Misused SUID binaries | ★☆☆☆ → ★★★☆ | ✅ Ready |
| 02 | Cron Jobs | Root's timers trust the wrong things | ★☆☆☆ → ★★★☆ | ✅ Ready |
| 03 | Sudo Rules | Dangerous `sudoers` entries | ★☆☆☆ → ★★★☆ | ✅ Ready |
| 04 | PATH & env | Untrusted `$PATH` in root context | ★★☆☆ | ⏳ Planned |
| 05 | Capabilities | `cap_setuid` on a binary | ★★★☆ | ⏳ Planned |
| 06 | Writable `/etc/passwd` | Weak file permissions | ★☆☆☆ | ⏳ Planned |
| 07 | NFS `no_root_squash` | Exported share mounts as root | ★★★☆ | ⏳ Planned |
| 08 | Docker socket | `/var/run/docker.sock` exposed | ★★★☆ | ⏳ Planned |

Three chapters are live today; the rest land one at a time, each one only
after it has been built and run end-to-end on a clean host. See
[[The-Campaign-Bible]] for the in-world lore and the design rules every
chapter follows.

## What you'll learn

- **Enumerate SUID anywhere.** Read a listing fast, spot the `-rws` bit, and
  know which SUID files are normal and which are not.
- **Exploit five cron patterns.** Writable scripts, writable sourced configs,
  writable drop directories, cron `$PATH` hijack, and the `tar *` wildcard
  trick — all driven by one root timer.
- **Audit sudo like a defender.** Five classes of sudoers mistake — GTFOBins
  binaries, writable scripts, `env_keep` code-loaders, wildcard+symlink,
  argv injection via `eval` — and the one-liner `sudo -l` recon that surfaces
  each one.
- **Detect and fix each path, not just break it.** Every chapter ships with a
  blue-team section: the log line, audit rule, `find` sweep, or permissions
  change that would have killed the bug.
- **FHS literacy.** Where root-owned code lives (`/usr/local/bin`,
  `/etc/cron.d`, `/etc/sudoers.d`, `/opt`), what lives in `/tmp` and why
  you should not trust it, and how `$PATH` resolution turns a bad entry
  into code execution.
- **Think like an attacker on timer-based, permissions-based, and
  delegation-based bugs.** The pattern is always the same: find the writable
  thing — or the controllable input — that a higher-privileged process trusts.

## Where to start

New to the range? Read [[Getting-Started]] first. It covers the prerequisites
(Docker, `make`, a few GB of disk), the Makefile shortcuts, the SSH login,
where the flags live on each box, and how to reset a target when you've
clobbered it.

## Suggested learning path

If you're new, work through the wiki in this order: [[Getting-Started]] →
[[Chapter-01-Overview]] (the five SUID stations, start with
[[C01-Station-A-GTFOBins-find]]) → [[Chapter-02-Overview]] (the five cron
stations, start with [[C02-Station-A-Writable-Cron-Script]]) →
[[Chapter-03-Overview]] (the five sudo stations, start with
[[C03-Station-A-GTFOBins-sudo-find]]) → [[Cron-Privesc-Reference]] and
[[SUID-Privesc-Reference]] (the patterns across all paths) →
[[Blue-Team-Playbook]] (how a defender would have caught each one). After
that, [[Glossary]] and [[References-And-Further-Reading]] are good to keep
open while you hunt. Stuck or seeing something odd?
[[FAQ-And-Troubleshooting]] covers the usual ones.

## Repo

Source, Dockerfiles, writeups and the Makefile live at
<https://github.com/Adw0rm-sec/road-to-root>. Contributions are welcome — see
[[Contributing-New-Chapters]] for the template every lab follows.
