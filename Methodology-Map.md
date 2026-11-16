# 🗺️ The Map — foothold → root

> You're in as `labuser1`, and you're not root. **This page routes what enumeration shows you to the station that exploits it.** Run the recon, match a line of output to a branch, click through.

---

## 1. Enumerate first

Two passes: triage tells you *who you are*; surface tells you *what root leaves reachable*. The full recon tour is in [[How-A-Chapter-Works]].

```bash
# Triage — who am I?
id                                       # uid, gid, groups
sudo -l                                  # sudo rules you hold — the #1 instant win
echo "$PATH"                             # is a dir you can write searched early?

# Surface — what's exploitable?
find / -perm -4000 -type f 2>/dev/null   # SUID binaries
cat /etc/crontab; ls -la /etc/cron.d/    # root's scheduled jobs
find /etc -writable -type f 2>/dev/null  # config root trusts that you can write
getcap -r / 2>/dev/null                  # file capabilities (a planned chapter)
```

Each line of output maps to one branch below.

---

## 2. The decision tree

```mermaid
flowchart LR
    E["enumerate:<br/>id<br/>sudo -l<br/>echo $PATH<br/>find -perm -4000<br/>cat /etc/crontab"]
    S["SUID bit<br/>on a binary"]
    C["root cron/timer trusts<br/>a file you can write"]
    U["sudo -l shows<br/>a NOPASSWD rule"]
    P["root runs a bare command;<br/>a writable dir is first on $PATH"]
    R(["uid=0<br/>cat /root/flag.txt"])
    E --> S --> R
    E --> C --> R
    E --> U --> R
    E --> P --> R
```

Match your output to a row and jump straight to the walkthrough:

| Enumeration shows… | Bug class | Go to |
|---|---|---|
| `find / -perm -4000` lists a non-stock SUID binary — a copy of `find`/`python3`, or a custom tool | **SUID abuse** | **[[Chapter-01-Overview]]** — GTFOBins, PATH-hijack, command-injection, shared-object hijack (5 paths) |
| A root **cron job or timer** runs a script, sourced config, drop-dir, `$PATH`, or `tar *` you can influence | **Cron trust** | **[[Chapter-02-Overview]]** — writable script / config / drop-dir, cron PATH, tar-wildcard (5 paths) |
| `sudo -l` lists a **`NOPASSWD`** rule — a GTFOBins binary, a writable script, `env_keep`, a wildcard, or an `eval`'d argument | **Sudo rules** | **[[Chapter-03-Overview]]** — GTFOBins sudo, writable script, LD_PRELOAD, wildcard+symlink, eval injection (5 paths) |
| Root runs a command **by bare name** (`df`, `uname`) and a dir you can write is first on its `$PATH` | **PATH hijack** | **[[Chapter-04-Overview]]** — sudo wrapper, service unit, `/etc/environment` (3 new + 2 reprised) |

The full exploit, pitfalls, and fix for each path live on the station pages linked from each chapter overview.

---

## 3. The one question under all four

> **What does root touch that I can write?**

A file it reads, a directory it writes into, a config it sources, a command it calls by bare name, an environment it inherits. Find one of those under your control and root runs *your* code the next time it touches it. That single question is the whole campaign — the defender's mirror of it is the [[Blue-Team-Playbook]].

---

## 4. Beyond this lab

Real privesc routes this range doesn't ship yet — don't chase them before you've worked the misconfig in front of you:

- **Planned chapters:** Linux capabilities (`cap_setuid`), writable `/etc/passwd`, NFS `no_root_squash`, an exposed Docker socket. (`getcap -r /`, `cat /etc/exports`, `ls -l /var/run/docker.sock` surface them.)
- **Out of scope here:** dangerous group membership (`docker` / `lxd` / `disk`), SSH-key reuse, credential harvesting, kernel/distro CVEs (`uname -a`), writable mounts, udev/polkit. For those, [[References-And-Further-Reading]] points at HackTricks, PEASS / LinPEAS, and GTFOBins.

**Work the misconfig first.** A world-writable cron script beats a kernel CVE every time.

---

> Next: take the branch your box lit up, or start at [[Chapter-01-Overview]]. New here? [[Getting-Started]]. Stuck on a term? [[Glossary]].
