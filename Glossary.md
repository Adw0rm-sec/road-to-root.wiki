# Glossary

> Every term in this range, in plain English. If a word trips you up in a
> station, start here. The **Where it shows up** line is the page to open
> next. For mechanism-level write-ups see [[SUID-Privesc-Reference]],
> [[Cron-Privesc-Reference]] and [[Blue-Team-Playbook]].

---

## A

**anacron** — Companion to cron for machines that are not always on. Fires
jobs by **age** ("run daily, if it has been more than a day") instead of
wall-clock minute, usually via `run-parts` on `/etc/cron.daily`.
**Where it shows up:** background concept for [[Cron-Privesc-Reference]].

**at daemon (`atd`)** — The one-shot cousin of cron: schedules a single
future execution ("run this once at 03:15") with the privileges of the
submitting user. Worth checking during cron enumeration.
**Where it shows up:** sibling scheduler on [[Cron-Privesc-Reference]].

## C

**capabilities** — The kernel splits root's power into roughly 40 discrete
privileges, granted per-binary with `setcap` and read with `getcap`. Two
you will meet:

| Capability | What it grants |
|---|---|
| `cap_setuid` | Call `setuid()` to become any user, including root. Effectively a SUID root binary with extra steps. |
| `cap_dac_read_search` | Bypass file-permission checks for **reading** and directory traversal. Enough to lift `/etc/shadow`. |

**Where it shows up:** Chapter 05 (planned); modern alternative to SUID on
[[SUID-Privesc-Reference]].

**chmod** — "Change mode." Changes a file's permission bits. Octal is the
one to memorise: `chmod 4755 foo` sets `rwsr-xr-x`. Leading digit is the
special nibble: `4` = SUID, `2` = SGID, `1` = sticky.
**Where it shows up:** every station — the planted mistakes are usually one
bad `chmod`.

**chown** — "Change owner." Changes the user and group that own a file:
`chown root:root /root/flag.txt`. Only root can change the owning user.
**Where it shows up:** the flag is locked down with `chown root:root` plus
`chmod 600` in both [[Chapter-01-Overview]] and [[Chapter-02-Overview]].

**command injection** — Any bug where attacker-controlled input is pasted,
unescaped, into a string handed to a shell. Meta-characters — `;`, `&&`,
`|`, `$()` — let you finish the intended command and start your own.
**Where it shows up:** [[C01-Station-D-Command-Injection]]: `logreader 'x;
/bin/bash'` wins because `snprintf` glues `argv[1]` straight into a
`/bin/cat` line.

**cron** — The classic Unix scheduler. A daemon (`service cron start` on
Debian/Ubuntu) reads crontabs and fires jobs at wall-clock times. Jobs
live in `/etc/crontab` (7-field, with **user** column), `/etc/cron.d/*`
(what the lab uses), `/etc/cron.{hourly,daily,weekly,monthly}/` (via
`run-parts`), or `/var/spool/cron/crontabs/<user>` (6-field, per user).
**Where it shows up:** every station in [[Chapter-02-Overview]].

## D

**drop directory** — A world-writable directory whose contents are executed
by a privileged process on some trigger (cron, systemd, `run-parts`).
Dropping a file is enough to run code as that process's user. The lab plants
`/opt/jobs` at mode `0777` with a root cron that `/bin/bash`-es every
`*.sh` inside.
**Where it shows up:** [[C02-Station-C-Writable-Drop-Dir]].

## E

**euid (effective UID)** — The UID the kernel actually checks when a
process tries to do anything privileged. A SUID-root binary runs with
`euid=0` while the `ruid` stays as the invoking user — that gap is the
whole privesc.
**Where it shows up:** [[SUID-Privesc-Reference]] §1.1.

**execve** — The syscall every program launch ultimately goes through. The
kernel resolves the path, loads the ELF, honours the SUID bit (promoting
`euid` to the file owner), wires up `argv` and `envp`. Chapter 01 pivots on
what it keeps (arguments, RPATH) and what it strips (`LD_PRELOAD`).
**Where it shows up:** [[C01-Station-E-Shared-Object-Hijack]].

## F

**FHS (Filesystem Hierarchy Standard)** — Spec that tells you where things
live on a Linux box: `/usr/bin` for distro binaries, `/usr/local/bin` for
admin-installed, `/opt` for in-house, `/var` for state. The lab's custom
SUID binaries sit in `/usr/local/bin` and its planted directories under
`/opt/lab`, `/opt/maint`, `/opt/jobs`.
**Where it shows up:** enumeration pattern in [[Getting-Started]].

**find -exec** — `find`'s subcommand that runs an external command on every
match. GTFOBins' classic SUID escape: `find . -exec /bin/sh -p \; -quit`.
The `-p` tells the shell "do not drop privileges," so it keeps the
SUID-granted `euid=0`.
**Where it shows up:** [[C01-Station-A-GTFOBins-find]].

**foothold** — The initial, low-privilege access to a box. For this range
you are handed `labuser1 / password123` over SSH — the campaign is entirely
about what happens **after** the foothold.
**Where it shows up:** [[The-Campaign-Bible]].

## G

**GTFOBins** — [gtfobins.github.io](https://gtfobins.github.io), a
community catalogue of standard Unix binaries abusable when running with
elevated privileges (SUID, sudo, capabilities). First stop when you meet an
unfamiliar SUID with a GNU name.
**Where it shows up:** [[C01-Station-A-GTFOBins-find]],
[[C01-Station-B-GTFOBins-python]].

## H

**hard link** — A second directory entry pointing at the same inode on the
same filesystem. SUID lives on the inode, so a hard link to a SUID binary
is itself SUID — admins "move" such a binary and leave the old copy still
granting root. Cannot cross filesystems (that is what symlinks are for).
**Where it shows up:** detection discussion in [[Blue-Team-Playbook]].

## L

**LD_PRELOAD** — Env var the dynamic loader reads before resolving any
symbol: your `.so` overrides the real one. Legitimate debugging feature and
classic privesc — but the loader strips it for any SUID binary, which is
why the lab needs an **RPATH** mistake instead.
**Where it shows up:** [[C01-Station-E-Shared-Object-Hijack]].

**LD_LIBRARY_PATH** — Runtime equivalent of `PATH`, but for shared objects.
Also stripped for SUID executions — you cannot hijack a SUID binary's
libraries from the environment.
**Where it shows up:** [[C01-Station-E-Shared-Object-Hijack]].

## M

**Makefile target** — A named recipe inside a `Makefile`. `make up`,
`make reset-suid`, `make test-cron` and friends are targets in this repo's
top-level `Makefile`; each wraps a short `docker compose` invocation so you
do not have to remember the flags.
**Where it shows up:** [[Getting-Started]].

## P

**PATH** — Colon-separated list of directories the shell searches when you
type a command without a slash. `type -p du` tells you which `du` wins.
When a privileged script runs a bare command and you can write any
directory earlier in `PATH`, you own that command.
**Where it shows up:** [[C01-Station-C-PATH-Hijack]] and
[[C02-Station-D-Cron-PATH-Hijack]].

**privilege escalation (privesc)** — Turning the access you already have
into more access. On Linux the headline flavour is **local privesc**: user
shell to root on the same box. Every station in this lab is one.
**Where it shows up:** the entire repo.

## R

**RPATH** — A list of directories baked into an ELF at link time
(`-Wl,-rpath,/opt/lab/lib`) that the dynamic loader uses to find shared
objects. Unlike `LD_LIBRARY_PATH`, RPATH **is** honoured for SUID binaries
— because the developer chose it, not the caller. A writable RPATH
directory is a full root compromise.
**Where it shows up:** [[C01-Station-E-Shared-Object-Hijack]].

**run-parts** — Runs every executable in a directory, in sorted order,
with no arguments. How `/etc/cron.daily/*` gets fired on Debian/Ubuntu.
Station C uses a hand-rolled equivalent, but the real-world bug almost
always involves `run-parts` on a writable drop directory.
**Where it shows up:** [[C02-Station-C-Writable-Drop-Dir]].

## S

**setuid bit** — Octal `04000` (shows as `s` in the owner-execute slot of
`ls -l`). Promotes the new process's `euid` to the **file owner's** UID. If
root owns the file, you get root. Hunt them with
`find / -perm -4000 -type f 2>/dev/null`.
**Where it shows up:** [[Chapter-01-Overview]], [[SUID-Privesc-Reference]].

**setgid bit** — Octal `02000` (`s` in the group-execute slot). Same idea
as SUID but promotes `egid`. On a **directory** it has a different
meaning: new files inherit the directory's group — a classic way to leak
access to the `shadow` group.
**Where it shows up:** detection sweep in [[Blue-Team-Playbook]].

**shared object (`.so`)** — A dynamically-loaded library. `ldd some-binary`
shows which ones it wants and where the loader found them. Replace the
`libgreet.so` that `report` loads from `/opt/lab/lib` and your code runs
inside its SUID-root process.
**Where it shows up:** [[C01-Station-E-Shared-Object-Hijack]].

**`source` (`.`) command** — Shell builtin that reads a file and executes
it **in the current shell** — no new process, no fork. If a root script
sources a world-writable file, that file is effectively a root-owned
program.
**Where it shows up:** [[C02-Station-B-Writable-Sourced-Config]].

**SSH** — `openssh-server` runs on both targets and is how you get on the
box: `ssh labuser1@target-suid` or `ssh labuser1@target-cron`, password
`password123`. The attacker container reaches the targets by name over the
`labnet` Docker bridge.
**Where it shows up:** [[Getting-Started]].

**sticky bit** — Octal `01000` (the `t` on `/tmp`). On a directory: "only
the file's owner, the directory's owner, or root may delete or rename
entries here." Not itself a privesc path, but sits next to SUID/SGID in
enumeration output.
**Where it shows up:** contrast term on [[SUID-Privesc-Reference]].

**sudo (vs setuid)** — `sudo` lets a listed user run a listed command as
another user **after authenticating against a policy** (`/etc/sudoers`).
The setuid bit elevates for **anyone who can execute the file** with no
policy check. A rule like `labuser1 ALL=(root) NOPASSWD: /usr/bin/find`
is Chapter 03's territory.
**Where it shows up:** Chapter 03 (planned).

**SUID binary** — Shorthand for "an executable with the SUID bit set."
Chapter 01 plants five under `/usr/local/bin/` — `suid-find`,
`suid-python`, `logstats`, `logreader`, `report` — all owned by root, all
mode `4755`.
**Where it shows up:** [[Chapter-01-Overview]].

**systemd timer** — Modern replacement for cron on systemd-based distros.
A pair of units (`foo.timer` + `foo.service`) in `/etc/systemd/system`.
Same attack classes as cron — writable script, drop dir, `$PATH` hijack —
but enumeration is `systemctl list-timers` and `systemctl cat`.
**Where it shows up:** sibling concept on [[Cron-Privesc-Reference]].

## T

**tar wildcard injection** — Trick that lets filenames become command-line
options. When the shell expands `tar czf archive.tgz *`, every filename is
passed as an argument — and `tar` treats
`--checkpoint-action=exec=sh shell.sh` as a flag. Create those as
**filenames** in a world-writable directory and the next backup executes
your `shell.sh` as whoever runs the tar.
**Where it shows up:** [[C02-Station-E-Tar-Wildcard-Injection]].

## U

**uid (real UID)** — The UID the kernel records as "who actually launched
this process." A SUID binary changes your `euid` but **never** your
`ruid` — which is why `whoami` says `root` inside `/bin/sh -p` while `id`
still shows `uid=1001(labuser1)`.
**Where it shows up:** [[SUID-Privesc-Reference]] §1.1.

**umask** — Bitmask the kernel subtracts from the mode of every newly
created file. `umask 022` (the default) gives new files `0644` and new
directories `0755`. A permissive umask in a root-run script quietly turns
every file it creates world-writable.
**Where it shows up:** hardening notes in [[Blue-Team-Playbook]].

## W

**wildcard injection** — General class of bug where a shell glob (`*`,
`?`, `[...]`) is expanded inside a privileged command on filenames an
unprivileged user controls, and some filenames look like options. `tar *`
is the famous one; `rsync *`, `chown -R user *`, and `chmod -R 777 *` have
the same shape.
**Where it shows up:** [[C02-Station-E-Tar-Wildcard-Injection]].

---

Stuck on a term that is not in here? Open an issue or add it via
[[Contributing-New-Chapters]] — the glossary grows with the range. See
also [[References-And-Further-Reading]] and [[FAQ-And-Troubleshooting]].
