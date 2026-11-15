# The Cron Privesc Reference

> A mechanism-first reference for the cron pitfalls in [[Chapter-02-Overview]]. It is the "how and why" under the five stations — the paths, recon, and questions to walk onto a strange host already knowing where to look.

This is not a station; there is no flag here. It gives you the model to read `cat /etc/crontab` and `ls -la /etc/cron.d` on any box and already have a shortlist of *who could drive root through this*.

---

## 1. Cron in two paragraphs

**cron** is Unix's clockwork. A daemon — `cron` on Debian/Ubuntu, `crond` on RHEL/Fedora — wakes once a minute, reads every schedule file it knows about, and runs any job whose five-field time spec (`m h dom mon dow`) matches the current minute. Each job is a shell command. On the lab box the daemon is started by `service cron start` (`targets/cron/entrypoint.sh`). If it is dead, nothing fires — confirm the service is up before doubting a payload that never runs.

The rule that makes cron a privesc surface: **a cron job runs with the privileges of whoever owns the schedule.** System-wide schedules carry an explicit user column; per-user schedules run as the user who owns the crontab file. On the lab box every schedule is root-owned, so every job is **root's code on a timer** — already root, no shell to trick into spawning. Your whole job is to change **what** it runs. The five stations are five answers to one question: *what does this root job trust that I can write?*

---

## 2. Where cron jobs live

You cannot hunt what you do not enumerate. The complete map, by family (Debian vs RHEL) and scheduler (cron vs systemd timers):

| Path | Scope | Format | Runs as | Notes |
|---|---|---|---|---|
| `/etc/crontab` | system-wide master | 6-field (`m h dom mon dow  USER  cmd`) | the **USER** column | Classic; still present on Debian/Ubuntu. |
| `/etc/cron.d/*` | system-wide drop-ins | 6-field (same as `/etc/crontab`) | the **USER** column | Where this lab plants every rigged entry. |
| `/etc/cron.{hourly,daily,weekly,monthly}/` | run-parts dirs | plain executables | root | `run-parts` executes each; fired by `/etc/crontab` or anacron. |
| `/etc/anacrontab` | catch-up scheduler | `period delay jobid cmd` | root | Runs jobs missed while the box was off. |
| `/var/spool/cron/crontabs/<user>` (Debian) · `/var/spool/cron/<user>` (RHEL) | per-user | 5-field (no USER column) | `<user>` | File owner **is** the identity the job runs as. |
| `/var/spool/cron/atjobs/*` | one-shot `at` queue | serialized `at` job | the submitter | Worth a glance. |
| `/etc/systemd/system/*.timer` · `/usr/lib/systemd/system/*.timer` | systemd timer units | INI (`.timer` + paired `.service`) | the service's `User=` (default: root) | Separate scheduler — see §7. |
| `~/.config/systemd/user/*.timer` | per-user timers | INI | the user's `--user` instance | Fired by a user session, not root. |
| `/var/log/syslog` (Debian) · `/var/log/cron` (RHEL) | log sinks | text | n/a | Where cron chatter lands. |
| `journalctl -u cron -u anacron` (`-u crond` on RHEL) | systemd journal | binary | n/a | Universal systemd query. |

**Reading a cron line.** The two formats differ by one column:

```text
# /etc/crontab  or  /etc/cron.d/<file>   — SIX fields:
m   h   dom   mon   dow   USER   command
*   *   *     *     *     root   /opt/maint/rotate.sh

# /var/spool/cron/crontabs/<user>        — FIVE fields:
m   h   dom   mon   dow          command
0   3   *     *     *            /home/alice/backup.sh
```

On a system crontab the user column tells you which identity the command inherits; a per-user crontab is owned by that user, and `cron` reads it accordingly.

List every active timer on a systemd box:

```bash
systemctl list-timers --all
```

`--all` shows dormant timers too — still interesting if the paired `.service` points at something writable.

---

## 3. Recon one-liner

On a fresh foothold, the first four commands you type, as whoever you landed as:

```bash
cat /etc/crontab /etc/cron.d/* 2>/dev/null
ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly 2>/dev/null
crontab -l 2>/dev/null
systemctl list-timers --all 2>/dev/null
```

`2>/dev/null` drops "No such file" noise; `ls -la` long-lists with dotfiles (`0644 root:root` is the healthy baseline); `crontab -l` prints **your own** table, a reflex worth keeping on service accounts; `list-timers --all` shows every timer, active or dormant.

Once you have the schedule files, walk each one and, for every file / directory / command it mentions, run the perms test:

```bash
ls -la <that script>              # is the file writable by me?
ls -ld <that directory>           # is the directory writable by me?
```

`-d` makes `ls` describe the **directory itself** rather than list its contents. Anything a root job reaches for that you can write is a candidate finding.

---

## 4. The five (plus two) questions to ask every entry

For every cron entry you find, walk this checklist. The first five map one-to-one to the lab's stations; the last two keep you from missing the subtle ones.

1. **Is the script itself writable by me?** `ls -la <cmd>`. If `other` has `w`, you are done — append your payload. ([[C02-Station-A-Writable-Cron-Script]])
2. **Does the script `source` or `.` another file I can write?** `grep -nE '^\s*(\. |source )' <cmd>` on each script. A `source`d config is executed, not parsed — write to it and root runs your lines. ([[C02-Station-B-Writable-Sourced-Config]])
3. **Does the job sweep a directory I can write?** Look for `for s in /dir/*; do …`, `find /dir -name '*.sh' -exec …`, or `run-parts /dir`. If the dir is `0777`, drop a new file. ([[C02-Station-C-Writable-Drop-Dir]])
4. **Does the schedule set its own `PATH=`, and does a writable dir sit on it?** Check for `PATH=` lines at the top of `/etc/cron.d/*`. Cross-reference each dir on that `PATH` with `ls -ld`. Any writable dir that is *first* on `PATH` is a hijack primitive for any **bare** command the job calls. ([[C02-Station-D-Cron-PATH-Hijack]])
5. **Does a wildcard expand inside a directory I can write?** Look for `tar * `, `chown -R *`, `rsync *`, `chmod *` with an unquoted glob, run from a `0777` dir. Craft filenames that look like options. ([[C02-Station-E-Tar-Wildcard-Injection]])

Plus two:

6. **Does the script parse its config, or source it?** A `read key=value` loop is safe. A `.` or `source` on the config means the file is **code**, and its perms matter as much as the script's.
7. **Does any shell variable the script expands come from an environment or config file I can touch?** `${SRC}`, `${DEST}`, `${PATH}`, `${LD_LIBRARY_PATH}`, `${IFS}` — if you can set any of those upstream, you can often steer the command.

Answer "yes" to any of the seven and the job is exploitable; otherwise it is probably clean.

---

## 5. The universal payload

Every path on this box ends the same way, so the lab reuses one classic move:

```bash
cp /bin/bash /tmp/rootbash && chmod 6777 /tmp/rootbash
```

Piece by piece:

- `cp /bin/bash /tmp/rootbash` — copy the system shell somewhere you can execute it later.
- `chmod 6777 /tmp/rootbash` — mode **`6777`**: the leading `6` is SUID (`4`) + SGID (`2`), the trailing `777` is rwx for owner, group, and other. Because **root** runs this `chmod` through cron, the copy is now SUID-root and world-executable.

Back in your low-priv shell:

```bash
/tmp/rootbash -p
id
cat /root/flag.txt
```

`-p` tells bash to **preserve the effective UID** instead of dropping privileges on startup; without it, bash sees `euid != uid` and demotes itself. The full mechanism of the SUID bit and why `-p` matters is unpacked in [[SUID-Privesc-Reference]].

---

## 6. Detect & fix

The audit one-liners, auditd rules, and per-path permission table live in [[Blue-Team-Playbook]] — the single home for the defender side. The three highest-value cron checks:

- **World-writable sweep** of every cron path (`/etc/cron*`, plus `/opt` and `/usr/local` where scripts and drop dirs live) — any hit is a Station A or C candidate.
- **Every `source`d / `.`-ed config is `0644 root:root`.** A sourced file is executed, not parsed, so its perms matter as much as the script's (Station B).
- **Every directory on a cron `PATH=` line is root-owned**, the first entry most of all — a writable dir there hijacks any bare command the job calls (Station D).

---

## 7. systemd timers — same bug class, different scheduler

systemd timers fire a paired `.service` on a schedule and carry the identical attack surface — most teams audit cron and forget timers. Chapter 04's service-PATH lab ([[C04-Station-D-Service-PATH]]) is this exact surface.

A timer and the service it fires:

```text
# /etc/systemd/system/health.timer
[Timer]
OnCalendar=*-*-* *:*:00
Unit=health.service

# /etc/systemd/system/health.service
[Service]
Type=oneshot
User=root
ExecStart=/usr/local/sbin/health-report.sh
Environment=PATH=/opt/maint/bin:/usr/bin:/bin
```

Everything that made a cron entry exploitable applies one for one: is `ExecStart=`'s file writable (A), does it `source` a writable config (B), iterate a `0777` drop dir (C), carry an `Environment=PATH=` with a writable dir it resolves a bare name against (D), or run a wildcard in a data dir (E)?

Enumerate the units and their files:

```bash
systemctl list-timers --all
systemctl cat health.timer health.service
```

`systemctl cat` prints the full unit text as systemd parses it, drop-ins included; `ls -la` each path those units reference. Audit timers and cron together.

---

## 8. Tools

- [`pspy`](https://github.com/DominicBreuker/pspy) — a tiny no-root Go binary that watches `/proc` for new processes. Drop `pspy64` on the box and you see every command cron or systemd spawns, with UID and full arguments, within 60 seconds.
  ```bash
  ./pspy64 -pf -i 1000      # -p new processes, -f new files, -i poll every 1000 ms
  ```
- **`auditd`** — catches the *write* to a cron script, config, or drop dir, not just the exec. Watch rules are in [[Blue-Team-Playbook]].

---

## 9. Where next

- Walk the five stations in order from [[Chapter-02-Overview]]; the `PATH`-hijack variants continue in [[Chapter-04-Overview]].
- Why `chmod 6777` on a copy of bash yields a working root shell, and the three UIDs every process carries, lives in [[SUID-Privesc-Reference]].
- Writing your own chapter? [[Contributing-New-Chapters]] shows how; the defender side lives in [[Blue-Team-Playbook]].

A scheduled job is root's code on a timer: secure what it touches — script, sourced config, swept directory, exported `PATH`, wildcard filenames — and you close the entire bug class. Miss one, and the next tick is the attacker's.
