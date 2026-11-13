# The Cron Privesc Reference

> A mechanism-first reference for every cron pitfall in [[Chapter-02-Overview]]. This is the "how and why" that sits under the five stations, plus the paths, the audits, and the hardening you need to walk onto a strange host and already know where to look. Keep it open while you hunt.

This is not a station — there is no flag to grab here. Instead, this page gives you the model you need to read `cat /etc/crontab` and `ls -la /etc/cron.d` on any box and already have a shortlist of "who could drive root through this." It is also the page a defender should read before locking the box down.

---

## 1. Cron in two paragraphs

**cron** is Unix's clockwork. A long-running daemon — `cron` on Debian/Ubuntu, `crond` on RHEL/Fedora — wakes once a minute, reads every schedule file it knows about, and runs any job whose five-field time spec (`m h dom mon dow`) matches the current minute. Each job is a shell command. `cron` is started at boot and kept alive by the init system; on the lab box it is launched by `service cron start` from `targets/cron/entrypoint.sh` and runs for the life of the container. If the daemon is dead, nothing fires — so if you are expecting a job and nothing happens after 60 seconds, confirm the service is up before you doubt your payload.

The rule that makes cron a privesc surface is this: **a cron job runs with the privileges of whoever owns the schedule.** System-wide schedules carry an explicit user column; per-user schedules run as the user who owns the crontab file. On the lab box every schedule is root-owned and every job runs as root. A root cron job is **root's code on a timer**. It never needs to be tricked into spawning a shell — it is already running as root, on its own, every minute. Your whole job as attacker is to change **what** it runs. The five stations are five answers to the same question: *what does this root job trust that I can write?*

---

## 2. Where cron jobs live

You cannot hunt what you do not enumerate. Here is the complete map of places a scheduled job can hide, split by family (Debian/Ubuntu vs RHEL/Fedora) and by scheduler (classic cron vs systemd timers).

| Path | Scope | Format | Runs as | Notes |
|---|---|---|---|---|
| `/etc/crontab` | system-wide master | 6-field (`m h dom mon dow  USER  cmd`) | the **USER** column | Classic; still present on Debian/Ubuntu. |
| `/etc/cron.d/*` | system-wide drop-ins | 6-field (same as `/etc/crontab`) | the **USER** column | Where this lab plants every rigged entry. |
| `/etc/cron.hourly/` | hourly run-parts | plain executables (no shebang? skipped) | root | `run-parts` iterates and executes; filenames must match `run-parts` rules. |
| `/etc/cron.daily/` | daily run-parts | plain executables | root | Fired by `/etc/crontab` or by anacron. |
| `/etc/cron.weekly/` | weekly run-parts | plain executables | root | Same. |
| `/etc/cron.monthly/` | monthly run-parts | plain executables | root | Same. |
| `/etc/anacrontab` | catch-up scheduler | `period delay jobid cmd` | root | Runs jobs that were missed while the box was off. |
| `/var/spool/cron/crontabs/<user>` | per-user (Debian/Ubuntu) | 5-field (no USER column) | `<user>` | File owner **is** the identity the job runs as. |
| `/var/spool/cron/<user>` | per-user (RHEL/Fedora/CentOS) | 5-field | `<user>` | Same semantics, different path. |
| `/var/spool/cron/atjobs/*` | one-shot queue (`at`) | serialized `at` job | the submitter | Related scheduler; worth a glance. |
| `/etc/systemd/system/*.timer` | systemd timer units | INI (`.timer` + paired `.service`) | the **Service**'s `User=` (default: root) | A separate scheduler — see section 8. |
| `/usr/lib/systemd/system/*.timer` | distro-shipped timers | INI | same | Packaged timers, usually root. |
| `~/.config/systemd/user/*.timer` | per-user timers | INI | the user's systemd `--user` instance | Fired by a user session, not root. |
| `/var/log/syslog` | log sink (Debian/Ubuntu) | text | n/a | Cron chatter lands here by default. |
| `/var/log/cron` | log sink (RHEL/Fedora) | text | n/a | Dedicated cron log. |
| `journalctl -u cron -u anacron` | systemd journal | binary journal | n/a | Universal query for cron + anacron on systemd boxes. |
| `journalctl -u crond` | systemd journal (RHEL) | binary journal | n/a | Note the `d`. |

**Reading a cron line.** The two formats differ by one column:

```text
# /etc/crontab  or  /etc/cron.d/<file>   — SIX fields:
m   h   dom   mon   dow   USER   command
*   *   *     *     *     root   /opt/maint/rotate.sh

# /var/spool/cron/crontabs/<user>        — FIVE fields:
m   h   dom   mon   dow          command
0   3   *     *     *            /home/alice/backup.sh
```

The user column is the whole story: on a system crontab you can see at a glance which identity the command will inherit. On a per-user crontab, the file itself is owned by that user and `cron` reads it accordingly.

List every active timer on a systemd box in one command:

```bash
systemctl list-timers --all
```

`--all` shows inactive timers too — a dormant timer is still interesting if its paired `.service` points at something writable.

---

## 3. Recon one-liner

On a fresh foothold, the first four commands you type should be these, as `labuser1` or whoever you landed as:

```bash
cat /etc/crontab /etc/cron.d/* 2>/dev/null
ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly 2>/dev/null
crontab -l 2>/dev/null
systemctl list-timers --all 2>/dev/null
```

| Token | What it does |
|---|---|
| `cat` | Print the named files to stdout. |
| `/etc/crontab /etc/cron.d/*` | System-wide master plus every drop-in. The shell expands `*` to each file in `/etc/cron.d`; you print them all in one go. |
| `2>/dev/null` | Redirect file descriptor **2** (stderr) to the null device. Hides "No such file or directory" noise on hosts where some paths are absent, so the signal is not drowned in diagnostics. |
| `ls -la` | **`-l`** = long listing (mode, nlinks, owner, group, size, mtime, name). **`-a`** = include dotfiles. One line per entry; `0644 root:root` is the healthy baseline. |
| `/etc/cron.hourly …` | The four `run-parts` directories. On this lab they are empty — but on real boxes they are a very common privesc dumping ground. |
| `crontab -l` | List **your own** crontab. `-l` = list. Empty as `labuser1` here, but a reflex worth keeping — on hosts where you have a service account, a per-user job may already exist. |
| `systemctl list-timers --all` | Print every systemd timer, active or dormant, with their next/last trigger times and the service they fire. `--all` keeps dormant units in the table. |

Once you have the list of schedule files, you walk each one and, for every file / directory / command it mentions, run the perms test:

```bash
ls -la <that script>              # is the file writable by me?
ls -ld <that directory>           # is the directory writable by me?
```

`-l` gives you the long form; `-d` on `ls` makes it describe the **directory itself** rather than list its contents. Anything a root job reaches for that you can write is a candidate finding.

---

## 4. The five (plus two) questions to ask every entry

For every cron entry you find, walk this checklist. The first five map one-to-one to the lab's stations; the last two are the questions that keep you from missing the subtle ones.

1. **Is the script itself writable by me?** `ls -la <cmd>`. If `other` has `w`, you are done — append your payload. ([[C02-Station-A-Writable-Cron-Script]])
2. **Does the script `source` or `.` another file I can write?** `grep -nE '^\s*(\. |source )' <cmd>` on each script. A `source`d config is executed, not parsed — write to it and root runs your lines. ([[C02-Station-B-Writable-Sourced-Config]])
3. **Does the job sweep a directory I can write?** Look for `for s in /dir/*; do …`, `find /dir -name '*.sh' -exec …`, or `run-parts /dir`. If the dir is `0777`, drop a new file. ([[C02-Station-C-Writable-Drop-Dir]])
4. **Does the schedule set its own `PATH=`, and does a writable dir sit on it?** Check for `PATH=` lines at the top of `/etc/cron.d/*`. Cross-reference each dir on that `PATH` with `ls -ld`. Any writable dir that is *first* on `PATH` is a hijack primitive for any **bare** command the job calls. ([[C02-Station-D-Cron-PATH-Hijack]])
5. **Does a wildcard expand inside a directory I can write?** Look for `tar * `, `chown -R *`, `rsync *`, `chmod *` with an unquoted glob, run from a `0777` dir. Craft filenames that look like options. ([[C02-Station-E-Tar-Wildcard-Injection]])

Plus two:

6. **Does the script parse its config, or source it?** A `read key=value` loop is safe. A `.` or `source` on the config means the file is **code**, and its perms matter as much as the script's.
7. **Does any shell variable the script expands come from an environment or config file I can touch?** `${SRC}`, `${DEST}`, `${PATH}`, `${LD_LIBRARY_PATH}`, `${IFS}` — if you can set any of those upstream, you can often steer the command.

If you can answer "yes" to any of those seven questions, the job is exploitable. If you cannot, the entry is probably clean.

---

## 5. The universal payload

Every path on this box ends the same way, so the lab reuses one classic move:

```bash
cp /bin/bash /tmp/rootbash && chmod 6777 /tmp/rootbash
```

Piece by piece:

- `cp /bin/bash /tmp/rootbash` — copy the system shell to a path you can later execute as your low-priv user.
- `chmod 6777 /tmp/rootbash` — set mode **`6777`**. The leading `6` is SUID (`4`) + SGID (`2`); the trailing `777` is rwx for owner, group, and other. Because **root** runs this `chmod` through cron, the copy is now SUID-root and world-executable.

Back in your `labuser1` shell:

```bash
/tmp/rootbash -p
id
cat /root/flag.txt
```

`-p` tells bash to **preserve the effective UID** instead of dropping privileges on startup. Without it, bash sees `euid != uid` and demotes itself; with it, you keep `euid=0`. The full mechanism of the SUID bit, why `-p` matters, and how `euid` gets set at `execve` is unpacked in [[SUID-Privesc-Reference]].

---

## 6. Blue-team quick audits

Three one-liners that find every bug class above on a cold host. Paste them into your standard config scan, your pre-release checklist, or an auditd test.

### 6.1 World-writable files or dirs anywhere cron touches

```bash
find /etc/cron* /opt /usr/local -perm -o+w 2>/dev/null
```

| Token | What it does |
|---|---|
| `find` | Walk the filesystem under each starting path. |
| `/etc/cron* /opt /usr/local` | Roots: every cron tree and the two usual homes for service scripts and drop dirs. `/etc/cron*` expands to `/etc/cron.d`, `/etc/cron.daily`, `/etc/crontab`, etc. |
| `-perm -o+w` | Match files whose permission bits include **other-writable**. The leading `-` means "all these bits set," so `-o+w` is "has the other-write bit." |
| `2>/dev/null` | Suppress `Permission denied` noise on dirs you can't descend. |

Every hit here is a candidate for Station A or Station C. On a clean box this output is empty.

### 6.2 `source`/`.` inside any cron script

```bash
grep -rE "^\s*(\. |source )" /etc/cron* /usr/local/sbin
```

| Token | What it does |
|---|---|
| `grep` | Match lines. |
| `-r` | Recurse into subdirectories. |
| `-E` | Use extended regex (so `( \| )` works without backslashes). |
| `"^\s*(\. \| source )"` | Anchor to the start of a line, allow leading whitespace (`\s*`), then match **`. `** (dot + space, the `source` shortcut) or the word **`source `**. |
| `/etc/cron* /usr/local/sbin` | The usual homes of cron-run scripts. |

Every hit is a script that *imports code from another file*. Walk each `source`'d path with `ls -la` to confirm it is root-owned and `0644`. A `0666` config under `/etc` is Station B.

### 6.3 Every active cron entry

```bash
grep -rE "^\s*[*0-9]" /etc/crontab /etc/cron.d/*
```

| Token | What it does |
|---|---|
| `grep -rE` | Recursive, extended regex. |
| `"^\s*[*0-9]"` | Match lines whose first non-whitespace character is `*` or a digit — i.e. the minute field of a real cron entry. Skips comments (`#`) and blank lines. |
| `/etc/crontab /etc/cron.d/*` | The system-wide schedule files. |

The output is your canonical list of scheduled commands. Pipe each command through the five-plus-two questions above.

---

## 7. Hardening checklist

Target permissions per path type. If a box deviates from this table, you are looking at a finding.

| Path type | Owner | Mode | Rationale |
|---|---|---|---|
| `/etc/crontab`, `/etc/cron.d/*` | `root:root` | `0644` | Readable so operators can audit; writable only by root. |
| Scripts run by root cron (`/usr/local/sbin/*`, `/opt/<app>/bin/*`) | `root:root` | `0755` or `0700` | Executable; **never** group- or world-writable. |
| Configs sourced by root scripts | `root:root` | `0644` | Even `0664` is a problem if the group is anything but `root`. |
| Directories whose contents root executes | `root:root` | `0755` | Only root may add or replace files inside. |
| Data directories root wildcard-reads | `<service>:<service>` | `0755` or `0775` without the **sticky** bit, **only if** the backup job uses `--` and an explicit list | Better: the backup job runs as the service user, not root. |
| Per-user crontabs | `<user>:crontab` | `0600` | Readable only by owner and the cron daemon. |
| `/var/spool/cron/crontabs/` | `root:crontab` | `1730` | Sticky + root-owned so users cannot steal each other's tables. |
| `.timer` / `.service` files | `root:root` | `0644` | The ExecStart= target must also meet this table. |

Two policy rules that catch almost everything:

- **No cron-referenced file or directory may be writable by group or other, ever.** Add this to your config-scanner ruleset (Ansible, Chef, OpenSCAP, a hand-rolled bash pre-commit — pick your poison).
- **Scripts root runs call externals by absolute path, and parse configs instead of sourcing them.** Review every `source`/`.` in a root-run script the way you review `eval`.

---

## 8. systemd timers — same bug class, different scheduler

Classic cron is not the only scheduler. On every modern distro, **systemd timers** do the same job: they fire a paired `.service` unit on a schedule. The attack surface is identical — and most teams audit cron and forget timers entirely.

A timer unit:

```text
# /etc/systemd/system/health.timer
[Unit]
Description=Health report every minute

[Timer]
OnCalendar=*-*-* *:*:00
Unit=health.service

[Install]
WantedBy=timers.target
```

The paired service it fires:

```text
# /etc/systemd/system/health.service
[Unit]
Description=Health report

[Service]
Type=oneshot
User=root
ExecStart=/usr/local/sbin/health-report.sh
Environment=PATH=/opt/maint/bin:/usr/bin:/bin
```

Everything that made a cron entry exploitable applies here one for one:

- `ExecStart=` points at a file — **is that file writable by me?** (Station A.)
- Does the script `source` a config? **Is that config writable?** (Station B.)
- Does it iterate a drop directory? **Is that directory `0777`?** (Station C.)
- `Environment=PATH=...` — **is any dir on that `PATH` writable, and does the ExecStart binary resolve something by bare name?** (Station D.)
- Does the script run a wildcard inside a data directory? (Station E.)

Enumerate the units and their files:

```bash
systemctl list-timers --all
systemctl cat health.timer health.service
```

`systemctl cat` prints the full text of the unit files as systemd parses them, including drop-ins. `ls -la` each path those units reference. Timers and cron are two faces of the same coin; audit them together.

---

## 9. Tools

Two small tools do most of the work both sides of the line.

### 9.1 `pspy` — no-root cron watch

[`pspy`](https://github.com/DominicBreuker/pspy) is a tiny Go binary that watches `/proc` for new processes without needing root. Drop `pspy64` onto the box, run it, and you see every command cron (or systemd) spawns, in real time, with its UID and full arguments. Confirmation that your plant actually fired takes seconds.

```bash
./pspy64 -pf -i 1000
```

- `-p` watches for new processes.
- `-f` watches for new files (noisy but useful on `/opt`).
- `-i 1000` polls every 1000 ms.

Expect a line like `root  bash /opt/maint/rotate.sh` to flash past within 60 seconds.

### 9.2 `auditd` — catch the write, not the exec

A single auditd rule per sensitive path catches the moment anyone (including an attacker who already has your `labuser1` shell) writes to a cron-run script, config, or drop dir.

```bash
# /etc/audit/rules.d/cron.rules
-w /etc/crontab        -p wa -k cron_edit
-w /etc/cron.d/        -p wa -k cron_edit
-w /opt/maint/rotate.sh -p wa -k cron_edit
-w /etc/rtr/backup.conf -p wa -k cron_edit
-w /opt/jobs/          -p wa -k cron_edit
-w /opt/maint/bin/     -p wa -k cron_edit
-w /opt/data/          -p wa -k cron_edit
```

| Token | What it does |
|---|---|
| `-w <path>` | Watch this path. |
| `-p wa` | Trigger on **w**rite and **a**ttribute changes. |
| `-k cron_edit` | Tag the events with the key `cron_edit` for easy search. |

Query the log with `ausearch -k cron_edit` after an incident. Pair it with a rule on `execve` of `bash`/`sh` as a child of `tar` to catch Station E's wildcard payload at run time. You now have write-time and run-time visibility on the entire chapter.

---

## 10. Where next

- Walk the five stations in order from [[Chapter-02-Overview]] if you have not yet. They are the ground truth under every pattern on this page.
- Why `chmod 6777` on a copy of bash yields a working root shell, and the three UIDs every Linux process carries, lives in [[SUID-Privesc-Reference]].
- Writing your own chapter? [[Contributing-New-Chapters]] shows how. The defender side lives in [[Blue-Team-Playbook]].

The whole chapter is one lesson: **a scheduled job is root's code on a timer.** Secure what it touches — the script, the config it sources, the directory it sweeps, the `PATH` it exports, the filenames its wildcards expand to — and you close the entire bug class. Miss one, and the next tick is the attacker's.
