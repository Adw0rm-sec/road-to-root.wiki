# Chapter 04 — "PATH Hijacking"

> **Host:** `hollow-ops-01` (compose service `target-path`) for stations C, D, and E
> **Foothold:** `labuser1 : password123`
> **Objective:** become **root** and read `/root/flag.txt`
> **Difficulty:** ★★☆☆
> **Flag on this host:** `R2R{p4th_is_searched_left_to_right}`

New to the range? Read [[Getting-Started]] and [[How-A-Chapter-Works]] first. Stations A and B are the same bug on hosts you may already have finished.

## Mission brief

Hollow's ops host does not run a script you wrote. Its tools call a command by a short name — `du`, `df`, `uname` — and trust `$PATH` to find the file. The directory searched first is one you can write.

> **The whole idea in one line:** a short name is a search. The first match runs as whoever asked for it. If that caller is root, your file is root.

## PATH in one paragraph

When a shell sees `df` with no `/` in it, it walks `$PATH` from left to right and runs the first file named `df` that it can execute. `/usr/bin/df` never enters that search, because the slash means "this exact file." Every station in this chapter is the same mistake with a different caller: a setuid program, cron, a sudo script, a service unit, or `/etc/environment`.

## Recon starter

On `target-path`:

```bash
echo "$PATH"
sudo -l
ls -ld /opt/admin/bin /opt/svc/bin
ls -l /etc/environment /etc/systemd/system/rtr-disk.service
cat /opt/admin/disk-check.sh /opt/svc/disk-status.sh /opt/maint/env-report.sh
```

For each root program, write down the short name it calls and the `PATH` that program will actually use. Your own `echo "$PATH"` is often the wrong list. Sudo's `secure_path`, a script's `export PATH`, a unit's `Environment=PATH`, and `/etc/environment` each replace it.

| # | Question | Station |
|---|---|---|
| 1 | Does a setuid binary call a command with no slash? | **A**, on `target-suid` |
| 2 | Does a cron file set `PATH` with a writable directory first? | **B**, on `target-cron` |
| 3 | Does `sudo -l` name a script that sets `PATH` and then calls `df`? | **C** |
| 4 | Does a service unit set `PATH` to a directory you can write? | **D** |
| 5 | Can you write `/etc/environment`, and does a root job source it before calling `uname`? | **E** |

## The five stations

| # | Where you play it | What you'll find | Difficulty |
|---|---|---|:---:|
| [[A\|C04-Station-A-SUID-PATH]] | `target-suid` | setuid `logstats` calls `du` by name | ★★☆☆ |
| [[B\|C04-Station-B-Cron-PATH]] | `target-cron` | cron sets `PATH` then calls `df` | ★★☆☆ |
| [[C\|C04-Station-C-Sudo-Wrapper-PATH]] | `target-path` | sudo script exports a writable directory first, then calls `df` | ★★☆☆ |
| [[D\|C04-Station-D-Service-PATH]] | `target-path` | the unit's `PATH` lists `/opt/svc/bin` first. A root loop runs it every 20 seconds | ★★☆☆ |
| [[E\|C04-Station-E-Etc-Environment]] | `target-path` | `/etc/environment` is mode `0666`. A root job sources it, then calls `uname` | ★★☆☆ |

Docker does not boot systemd. Station D's unit file is real. The clock that reads it is `/usr/local/sbin/rtr-unit-runner`, every 20 seconds. The same loop runs the Station E job.

A shell started by that loop dies when the tick ends. Copy bash out first:

```bash
cp /bin/bash /tmp/rb && chmod 6777 /tmp/rb
/tmp/rb -p
```

`-p` keeps root privileges on that shell.

## How to connect

```bash
make up-path
make attacker
# inside attacker:
ssh labuser1@target-path       # password: password123
```

Or:

```bash
docker exec -it -u labuser1 target-path bash
```

Stations A and B use the hosts from [[Chapter-01-Overview]] and [[Chapter-02-Overview]]. `make up` and `make up-cron` start those.

## How to reset

```bash
make reset-path
```

## How to capture

```bash
id
cat /root/flag.txt
```

On this host the flag is `R2R{p4th_is_searched_left_to_right}`. Stations A and B print the flag of the host you are on.

## The through-line

Call the command by its full path. Do not put a directory a normal user can write on a privileged `PATH`. `secure_path` does not save a script that assigns `PATH` itself.

## Next

Start with [[C04-Station-C-Sudo-Wrapper-PATH]] if you are already on `target-path`. Play A and B on the earlier hosts when you want the same bug with a different trigger. After all five, [[Blue-Team-Playbook]] is the defender's pass.
