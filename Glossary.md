# Glossary

> Every term in this range, in plain English — one crisp line each. For
> mechanism-level write-ups see [[SUID-Privesc-Reference]],
> [[Cron-Privesc-Reference]] and [[Blue-Team-Playbook]].

---

## A

**anacron** — Cron's companion for machines that are not always on: fires jobs by **age** via `run-parts`, configured in `/etc/anacrontab`. A sibling scheduler on [[Cron-Privesc-Reference]].

**AT_SECURE** — Auxiliary-vector flag set to `1` on a secure (SUID) execution; it tells the loader to ignore `LD_PRELOAD`, `LD_LIBRARY_PATH` and friends — why those environment tricks die on SUID binaries (see [[SUID-Privesc-Reference]]).

## C

**chmod** — "Change mode"; sets a file's permission bits. The octal leading digit is the special nibble — `4`=SUID, `2`=SGID, `1`=sticky (so `4755` → `rwsr-xr-x`).

**chown** — "Change owner"; sets the user/group that own a file (`chown root:root flag.txt`). Only root can hand a file to another user; the labs lock flags with `chown root:root` + `chmod 600`.

**command injection** — Attacker-controlled input spliced unescaped into a shell string, so metacharacters (`;`, `&&`, `|`, `$()`) finish the intended command and start yours (see [[C01-Station-D-Command-Injection]]).

**constructor** — A `.so` function marked `__attribute__((constructor))` runs the instant the library is mapped — before the host's `main()`, while EUID is still `0` — turning a hijacked library into a root primitive (see [[C01-Station-E-Shared-Object-Hijack]]).

**cron** — The classic Unix scheduler; a daemon fires jobs at wall-clock times from `/etc/crontab`, `/etc/cron.d/*`, the `/etc/cron.{hourly,daily,…}/` run-parts dirs, or `/var/spool/cron/crontabs/<user>` (see [[Chapter-02-Overview]]).

## D

**drop directory** — A world-writable directory whose contents a privileged process executes on a trigger (cron, `run-parts`); a dropped file runs code as that process's user (see [[C02-Station-C-Writable-Drop-Dir]]).

## E

**env_keep** — A `sudoers` option that forwards named variables through sudo's `env_reset`; `env_keep += "LD_PRELOAD"` lets your `.so` load into a root command (see [[C03-Station-C-LD_PRELOAD-env_keep]]).

**euid (effective UID)** — The UID the kernel checks for privileged actions; a SUID-root binary runs with `euid=0` while `ruid` stays the caller — that gap is the whole privesc (see [[SUID-Privesc-Reference]]).

**execve** — The syscall every program launch goes through; it loads the ELF, honours the SUID bit (promoting `euid`), and strips the `LD_*` env vars under `AT_SECURE` (see [[C01-Station-E-Shared-Object-Hijack]]).

## F

**find -exec** — `find`'s subcommand that runs a command per match; GTFOBins' classic SUID escape is `find . -exec /bin/sh -p \; -quit`, where `-p` keeps `euid=0` (see [[C01-Station-A-GTFOBins-find]]).

**foothold** — The initial, low-privilege access to a box; here you are handed `labuser1 / password123` over SSH — the range is all about what happens after (see [[The-Campaign-Bible]]).

## G

**GTFOBins** — [gtfobins.github.io](https://gtfobins.github.io), a catalogue of standard Unix binaries abusable when SUID / sudo-allowed / capability-granted; first stop for an unfamiliar SUID (see [[C01-Station-A-GTFOBins-find]]).

## L

**LD_LIBRARY_PATH** — The runtime search path for shared objects (a `PATH` for `.so`s); stripped for SUID executions, so you cannot hijack a SUID binary's libraries from the environment (see [[C01-Station-E-Shared-Object-Hijack]]).

**LD_PRELOAD** — Env var naming a `.so` the loader maps before all others, overriding the real symbols; a classic privesc, but stripped for SUID binaries (`AT_SECURE`), so an RPATH mistake is needed instead (see [[C01-Station-E-Shared-Object-Hijack]]).

## M

**Makefile target** — A named recipe in the repo's top-level `Makefile`; `make up`, `make reset-suid`, `make up-cron` and friends each wrap a short `docker compose` invocation (see [[Getting-Started]]).

## N

**NOPASSWD** — A `sudoers` tag letting a user run the listed command with no password prompt; `labuser1 ALL=(root) NOPASSWD: /usr/bin/find` opens Chapter 03 (see [[Chapter-03-Overview]]).

**nosuid** — A mount option that makes the kernel ignore the SUID/SGID bit on that filesystem; mounting `/home`, `/tmp`, `/var/tmp` `nosuid` neutralises any planted SUID binary (see [[Blue-Team-Playbook]]).

## P

**PATH** — Colon-separated list of directories the shell searches for a bare command; when a privileged script calls a command with no slash and you can write an earlier directory, you own that command — a **PATH hijack** (see [[C01-Station-C-PATH-Hijack]], [[Chapter-04-Overview]]).

**privilege escalation (privesc)** — Turning the access you have into more; the headline flavour here is **local privesc** — user shell to root on the same box (every station).

## R

**RPATH / RUNPATH** — Library search dirs baked into an ELF at link time (`DT_RPATH` / `DT_RUNPATH`); unlike the env paths they **are** honoured for SUID binaries, so a writable RPATH dir is a full root compromise (see [[C01-Station-E-Shared-Object-Hijack]]).

**run-parts** — Runs every executable in a directory, in sorted order, with no arguments; how `/etc/cron.daily/*` fires on Debian/Ubuntu, and the usual real-world drop-dir bug (see [[C02-Station-C-Writable-Drop-Dir]]).

## S

**secure_path** — The `PATH` sudo forces on the commands it runs; if missing or listing a user-writable dir, sudo'd programs inherit a poisoned PATH (see [[Chapter-04-Overview]], [[Blue-Team-Playbook]]).

**setgid bit** — Octal `02000` (`s` in the group-execute slot); promotes `egid` as SUID promotes euid. On a **directory** instead, new files inherit the directory's group (see [[Blue-Team-Playbook]]).

**setuid bit** — Octal `04000` (`s` in the owner-execute slot); promotes a new process's `euid` to the **file owner's** UID, so a root-owned SUID file yields root. Hunt with `find / -perm -4000 -type f 2>/dev/null` (see [[SUID-Privesc-Reference]]).

**setuid(0)** — Syscall that sets real + effective + saved UID to `0`; allowed once the SUID bit made `euid=0`, it pins the UID so a spawned shell cannot drop back (pair with `setgid(0)`) (see [[C01-Station-B-GTFOBins-python]]).

**shared object (`.so`)** — A dynamically-loaded library; `ldd` / `objdump -x` show which a binary wants. Replace one a SUID binary loads and your code runs inside its root process (see [[C01-Station-E-Shared-Object-Hijack]]).

**`source` (`.`) command** — Shell builtin that executes a file **in the current shell**, no fork; if a root script sources a world-writable file, that file is effectively a root-owned program (see [[C02-Station-B-Writable-Sourced-Config]]).

**SSH** — How you reach the targets: `ssh labuser1@target-suid` (or `target-cron`), password `password123`, over the `labnet` Docker bridge (see [[Getting-Started]]).

**sticky bit** — Octal `01000` (the `t` on `/tmp`); on a directory, only an entry's owner (or root) may delete or rename it. Not a privesc path itself, but sits beside SUID/SGID in enumeration (see [[SUID-Privesc-Reference]]).

**sudo (vs setuid)** — Runs a listed command as another user **after** a policy check (`/etc/sudoers`), whereas the SUID bit elevates for anyone who can run the file, no check (see [[Chapter-03-Overview]]).

**SUID binary** — Shorthand for an executable with the SUID bit set; Chapter 01 plants five root-owned, mode-`4755` ones under `/usr/local/bin/` (see [[Chapter-01-Overview]]).

**systemd timer** — The systemd replacement for cron: a `foo.timer` + `foo.service` pair; same attack classes as cron, enumerated with `systemctl list-timers` / `systemctl cat` (see [[Cron-Privesc-Reference]]).

## T

**tar wildcard injection** — When the shell expands `tar czf a.tgz *`, filenames become arguments and `tar` reads `--checkpoint-action=exec=…` as a flag; plant those as filenames and the next backup runs your code (see [[C02-Station-E-Tar-Wildcard-Injection]]).

## U

**uid (real UID) / ruid** — The UID the kernel records as who launched a process; a SUID binary changes `euid` but **never** `ruid`, so `id` still shows `uid=1001(labuser1)` inside a root `/bin/sh -p` (see [[SUID-Privesc-Reference]]).

## W

**wildcard injection** — The general class where a privileged command's glob (`*`, `?`, `[…]`) expands over attacker-controlled filenames and some look like options; `tar *` is famous, but `rsync *` and `chown -R *` share the shape (see [[C02-Station-E-Tar-Wildcard-Injection]]).

---

Stuck on a term that is not here? Add it via [[Contributing-New-Chapters]]. See
also [[References-And-Further-Reading]] and [[FAQ-And-Troubleshooting]].
