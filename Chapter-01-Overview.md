# Chapter 01 — SUID

> **Host:** `hollow-fileproc-01` (`target-suid`) · password `password123`
> **Flag:** `R2R{su1d_b1ts_are_forever_check_your_perms}`

A file with the setuid bit runs as its owner. Owner root means you just became root for that program. The `s` in `-rwsr-xr-x` is the bit.

```bash
make up
ssh labuser1@target-suid
find / -perm -u=s -type f 2>/dev/null
```

Ignore `sudo`, `su`, `passwd`, `mount`. Anything under `/usr/local` or `/opt` is a station.

| Station | The file | The idea |
|---|---|---|
| [[C01-Station-A-GTFOBins-find\|A]] | `suid-find` | `find -exec` runs a shell as root |
| [[C01-Station-B-GTFOBins-python\|B]] | `suid-python` | the interpreter runs your code as root |
| [[C01-Station-C-PATH-Hijack\|C]] | `logstats` | it calls `du` with no folder. Your `du` runs |
| [[C01-Station-D-Command-Injection\|D]] | `logreader` | your argument is pasted into a shell command |
| [[C01-Station-E-Shared-Object-Hijack\|E]] | `report` | it loads a library from a folder you can write |

A setuid shell drops root unless you pass `-p`, or the exploit calls `setuid(0)` first.

`make reset-suid` rebuilds the box.
