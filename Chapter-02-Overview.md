# Chapter 02 — Cron

> **Host:** `hollow-backup-01` (`target-cron`) · password `password123`
> **Flag:** `R2R{cr0n_runs_what_you_can_wr1te_m1nd_the_perms}`

Cron is root's clock. If the job trusts a file or a folder you can write, your code runs as root on the next minute. The shell dies when the job exits, so copy bash out and come back:

```bash
/tmp/rootbash -p
```

```bash
make up-cron
ssh labuser1@target-cron
ls -la /etc/cron.d /opt/maint /opt/jobs /etc/rtr /opt/data
```

| Station | What the job trusts | The idea |
|---|---|---|
| [[C02-Station-A-Writable-Cron-Script\|A]] | `/opt/maint/rotate.sh` is mode `0777` | append a line. Root runs it |
| [[C02-Station-B-Writable-Sourced-Config\|B]] | the script `source`s `/etc/rtr/backup.conf` | a line in the config is a command |
| [[C02-Station-C-Writable-Drop-Dir\|C]] | root runs every `*.sh` in `/opt/jobs` | drop a new script |
| [[C02-Station-D-Cron-PATH-Hijack\|D]] | `PATH` lists `/opt/maint/bin` first, then calls `df` | your `df` runs |
| [[C02-Station-E-Tar-Wildcard-Injection\|E]] | `tar` uses `*` in `/opt/data` | a filename becomes a `tar` option |

Wait up to a minute after you plant. `make reset-cron` rebuilds the box.
