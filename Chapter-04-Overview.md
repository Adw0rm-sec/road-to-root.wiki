# Chapter 04 — PATH Hijacking

> **New host:** `hollow-ops-01` (`target-path`) · password `password123`
> **Flag on this host:** `R2R{p4th_is_searched_left_to_right}`

A command with no `/` is a search. The shell walks `PATH` left to right and runs the first match. If root asked, your file runs as root.

Stations A and B are the same bug on hosts you may already have. C, D, and E are on `target-path`.

```bash
make up-path
ssh labuser1@target-path
sudo -l
cat /opt/admin/disk-check.sh /etc/systemd/system/rtr-disk.service /etc/environment
```

| Station | Where | What to notice |
|---|---|---|
| [[C04-Station-A-SUID-PATH\|A]] | `target-suid` | `logstats` calls `du`. Same lab as [[C01-Station-C-PATH-Hijack]] |
| [[C04-Station-B-Cron-PATH\|B]] | `target-cron` | cron's `PATH` lists a writable dir first, then calls `df`. Same lab as [[C02-Station-D-Cron-PATH-Hijack]] |
| [[C04-Station-C-Sudo-Wrapper-PATH\|C]] | this host | the sudo script is not writable. It sets `PATH` itself, then calls `df` |
| [[C04-Station-D-Service-PATH\|D]] | this host | the unit file sets `PATH=/opt/svc/bin:...`. A root loop runs it every 20 seconds. Docker does not boot systemd |
| [[C04-Station-E-Etc-Environment\|E]] | this host | `/etc/environment` is mode `0666`. A root job sources it, then calls `uname` |

Your own `echo $PATH` is often the wrong list. Read the `PATH` the root program actually uses.

Timer stations die when the tick ends. Copy bash first, then `/tmp/rb -p`.

`make reset-path` rebuilds the box.
