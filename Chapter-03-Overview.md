# Chapter 03 — "The Trusted Shortcut"

> **Host:** `hollow-dmz-01` (compose service `target-sudo`)
> **Foothold:** `labuser1 : password123`
> **Objective:** become **root** and read `/root/flag.txt`
> **Difficulty:** ★☆☆☆ → ★★★☆ (five paths, easy to medium-hard)

New to the range? Read [[Getting-Started]] and [[How-A-Chapter-Works]] first. For the pattern across all sudo paths, keep [[Glossary]] open while you hunt.

## Mission brief

Hollow Industries' DMZ host `hollow-dmz-01` is a workhorse: log pipeline, nightly backups, a contact-list service, a handful of admin scripts. Over time admins used `sudo` to delegate "small" bits of root power — let this engineer run the backup, let ops cat a log, let the health team invoke a diagnostic. Each grant was meant to be "safe". None of them were.

Your foothold is `labuser1`. Enumerate what sudo will run for you, and turn one of those shortcuts into a root shell.

> **The whole idea in one line:** when sudo grants you a command, it hands you root's authority for that command — and root's authority leaks everywhere the command (or its arguments, or its environment, or the files it touches) can reach.

## Sudo in one paragraph

**sudo** is a **SUID-root** program that reads a policy file (`/etc/sudoers` plus anything in `/etc/sudoers.d/`) and decides whether the caller may run a specific command as a specific target user (default: `root`). If yes, sudo switches its uid/gid to the target user and `execve`s the command. Three privilege boundaries live in that design, and every station on this box breaks one of them:

1. **The rule itself** — who, run what, as whom, with or without a password.
2. **The environment** — by default (`env_reset` on) sudo scrubs almost every env var and rebuilds a minimal one. `env_keep` opts specific vars back in.
3. **The target command** — sudo trusts the command's own code is safe for root to run. Everything *inside* that command — its arguments, the files it reads, the libraries it loads, the paths it follows — is the target user's responsibility, not sudo's.

See [[Glossary]] for terms like **SUID**, **AT_SECURE**, and **env_reset**.

## Recon starter

Sudo's own diagnostic tool tells you exactly what you're allowed to run:

```bash
sudo -l                            # the authoritative list
cat /etc/sudoers.d/* 2>/dev/null   # the raw drop-ins (usually world-readable)
ls -la /opt/admin                  # the sudo'd scripts live here
```

Expected `sudo -l` on this box:

```
User labuser1 may run the following commands on hollow-dmz-01:
    (ALL) NOPASSWD: /usr/bin/find
    (ALL) NOPASSWD: /opt/admin/backup.sh
    (ALL) NOPASSWD: /usr/sbin/rtr-health
    (ALL) NOPASSWD: /usr/bin/cat /var/log/app/*.log
    (ALL) NOPASSWD: /opt/admin/add-contact.sh *
Matching Defaults entries for labuser1 on hollow-dmz-01:
    env_keep+="LD_PRELOAD"
```

Five commands, one `env_keep` line, five stations. For every entry the list shows, ask:

| # | Question | Which station it flags |
|---|---|---|
| 1 | Is the binary on **GTFOBins** with a "Sudo" entry? | **A** |
| 2 | Is the script it runs (or its parent directory) **writable** by me? | **B** |
| 3 | Does any **`Defaults env_keep +=`** line preserve a dangerous var (`LD_PRELOAD`, `BASH_ENV`, `PYTHONPATH`, `PERL5LIB`)? | **C** |
| 4 | Does the command spec contain a **wildcard** reaching into a user-writable directory? | **D** |
| 5 | Does the script interpolate **my argv** into a shell call (`eval`, `sh -c "$1"`, backticks)? | **E** |

Every "yes" is a station.

## The five stations

| # | What you'll find | The lesson | Difficulty |
|---|---|---|:---:|
| [[C03-Station-A-GTFOBins-sudo-find\|A]] | `NOPASSWD` on a tool with a documented sudo escape | GTFOBins "Sudo" column | ★☆☆☆ |
| [[C03-Station-B-Writable-Sudo-Script\|B]] | `NOPASSWD` on a script that's **writable** by you | script perms matter, not just sudoers perms | ★★☆☆ |
| [[C03-Station-C-LD_PRELOAD-env_keep\|C]] | `env_keep += "LD_PRELOAD"` — sudo preserves it | env handling in sudo is a privilege boundary | ★★☆☆ |
| [[C03-Station-D-Sudo-Wildcard-Symlink\|D]] | A sudoers **wildcard** command over a writable dir | sudo matches globs; tools follow symlinks | ★★☆☆ |
| [[C03-Station-E-Eval-Injection\|E]] | A sudo'd script that `eval`s its argument | argv ≠ string; sanitize or don't shell out | ★★★☆ |

## How to connect

```bash
make up-sudo                   # build + start attacker and target-sudo
make attacker                  # shell on attacker
# inside attacker:
ssh labuser1@target-sudo       # password: password123
```

Or jump straight into the target without the attacker hop:

```bash
docker exec -it -u labuser1 target-sudo bash
```

## How to reset

Clobbered the box? Reset to pristine-vulnerable:

```bash
make reset-sudo
```

## How to capture

When any path works, prove it:

```bash
id                 # expect uid=0(root) or euid=0(root)
cat /root/flag.txt # R2R{...}
```

Got the flag five different ways? You've *owned* sudo. The full debrief with detection and hardening per path lives on each station page.

## The through-line

Every grant of sudo is an implicit grant of everything that command — or its arguments, environment, symlinks, or files it touches — can reach. Secure sudo configurations grant the **minimum privilege needed**, on **narrow custom wrappers that do one thing**, with `env_reset` intact and no wildcards over user-writable directories. Every rule you write should be auditable in one line: *who, runs what, with what args, as whom*.

## Next

Start with [[C03-Station-A-GTFOBins-sudo-find]] — the easiest and the most ubiquitous real-world sudo bug. Then work through B → C → D → E; each one teaches something the next one builds on. When you've captured all five, check [[Blue-Team-Playbook]] for how a defender would have shut each path.
