# Blue-Team Playbook

You have worked both chapters as the attacker. This page flips the chair around. Every technique in [[Chapter-01-Overview]] and [[Chapter-02-Overview]] has a mirror-image defence, and almost all of them boil down to the same three habits: **inventory what root touches, lock down the perms on those things, and watch for writes you did not authorise.**

This page is the daily checklist. Read it top-to-bottom the first time, then keep it open as a reference.

---

## 1. The mindset: "root trusts a user-writable thing"

Across all ten stations, the bug is never "a user has too many privileges." The user stays a normal user. The bug is always that **root — or a program running as root — reads, sources, imports, execs, or archives something a non-root user can write.**

Make that one sentence your mental grep:

| Chapter | What root does | What it trusts | The bug |
|---------|---------------|----------------|---------|
| 01 Station A | runs a SUID copy of `find` | the `-exec` argument you pass | SUID on a general-purpose tool |
| 01 Station B | runs a SUID `python3` | your stdin / `-c` argument | SUID on an interpreter |
| 01 Station C | SUID binary `system("du ...")` | `$PATH` from your shell | bare command in a privileged call |
| 01 Station D | SUID binary `system("/bin/cat /var/log/" + arg)` | the argument string | unsanitised shell input |
| 01 Station E | SUID binary `dlopen` via RPATH | a 0777 directory | writable library search path |
| 02 Station A | cron runs `rotate.sh` | the script file (0777) | writable cron script |
| 02 Station B | cron runs `backup-run.sh` which `source`s a config | the config file (0666) | writable sourced file |
| 02 Station C | cron runs every `*.sh` in `/opt/jobs` | the directory (0777) | writable drop dir |
| 02 Station D | cron runs `df` by bare name | a dir first on cron's `$PATH` | writable `PATH` component |
| 02 Station E | cron runs `tar czf ... *` in `/opt/data` | the filenames in that dir | wildcard argument injection |

If you remember nothing else: **ask "who can write the thing root trusts here?" and keep asking it until you get to a root-only answer.** When the answer is "anyone," you have a finding.

---

## 2. Daily audit one-liners (what every flag means)

Run these on any Linux box you own. They cost nothing, and they catch every bug class the labs teach.

### 2a. SUID baseline

```bash
find / -perm -4000 -type f 2>/dev/null
```

Flag-by-flag:

- `/` — start at the root of the filesystem; walk everything.
- `-perm -4000` — files whose permission bits **contain** the SUID bit (octal `4000`). The leading dash means "has at least these bits set," rather than "exactly these bits." Drop the dash and you'd miss `-rwsr-xr-x` because its bits are really `4755`.
- `-type f` — regular files only. Skips directories and symlinks, so you don't get noise.
- `2>/dev/null` — send permission-denied errors to the bin. You will walk into directories your user cannot read; that is expected, and the noise would drown the signal otherwise.

Pipe to `sort > /tmp/suid.baseline` the first time, then re-run weekly and `diff` against that file. **Anything new under `/usr/local/bin` or `/opt`, especially a copy of a system tool like `find`, `python3`, `vim`, `nmap`, or `tar`, is a red flag** — those are the classic GTFOBins.

### 2b. World-writable files and dirs

```bash
find / -perm -0002 -type f 2>/dev/null
find / -type d -perm -0002 2>/dev/null
```

- `-perm -0002` — the "other-write" bit (the trailing `2` in `0777`'s last digit). This is what makes a file writable by anyone, not just the owner or group. The lab's five cron bugs all fall out of these two commands: `/opt/maint/rotate.sh`, `/etc/rtr/backup.conf`, `/opt/jobs`, `/opt/maint/bin`, and `/opt/data` all show up.

### 2c. Writable things root's cron reaches for

```bash
find /etc/cron* /opt /usr/local -perm -o+w 2>/dev/null
```

- `/etc/cron* /opt /usr/local` — three roots cron jobs commonly live under. `/etc/cron.d`, `/etc/cron.daily`, `/etc/cron.hourly`, `/opt/<app>`, `/usr/local/sbin`.
- `-perm -o+w` — same test as `-perm -0002`, written symbolically. "The other-user class has the write bit." Clearer to read when a second human is on your shoulder.

### 2d. Scripts that `source` another file

```bash
grep -rE "^\s*(\. |source )" /etc/cron* /usr/local/sbin
```

- `grep -r` — recurse into every file under each directory.
- `-E` — extended regex, so we can use `|` inside the pattern.
- `^\s*` — line starts with any amount of whitespace.
- `(\. |source )` — either a literal dot followed by a space (the POSIX `source` shorthand), or the word `source` followed by a space. These are the two ways a shell script loads another file into its own context, and both are Station B of Chapter 02.

For every hit, open the target file and confirm it is `0644 root:root`. If a root-run script `source`s a `0666` config, that config is as privileged as the script.

### 2e. Cron entries with their own `PATH=` line

```bash
grep -rE '^PATH=' /etc/crontab /etc/cron.d 2>/dev/null
```

Station D of Chapter 02 is this exact bug: `PATH=/opt/maint/bin:/usr/bin:/bin` with a world-writable first entry. For every `PATH=` you find, walk the directories in order and confirm **each one is root-owned and `0755` or stricter**. The first one matters the most — the shell searches left-to-right and stops on the first match.

### 2f. sudoers.d permissions

```bash
ls -la /etc/sudoers.d/
```

Not covered by the labs directly, but it belongs in the same audit because it is the other classic "root trusts a file" surface. **Every file under `/etc/sudoers.d/` must be `0440 root:root`.** `visudo -c` will flag the wrong perms, but a line of `ls -la` reads faster.

---

## 3. Monitoring with auditd

The audits above tell you what a box looks like **now**. auditd tells you **when it changed**. Install `auditd` (`apt install auditd`), then add the following rules to `/etc/audit/rules.d/rtr-defence.rules`:

```text
-w /etc/cron.d        -p wa -k cron_edit
-w /etc/crontab       -p wa -k cron_edit
-w /etc/sudoers       -p wa -k sudo_edit
-w /etc/sudoers.d     -p wa -k sudo_edit
-w /etc/passwd        -p wa -k passwd_edit
-w /usr/local/sbin    -p wa -k script_edit
-w /usr/local/bin     -p wa -k script_edit
-w /opt/maint         -p wa -k script_edit
-w /opt/jobs          -p wa -k script_edit
-w /opt/data          -p wa -k script_edit
-w /etc/rtr           -p wa -k config_edit
```

Flag-by-flag:

- `-w <path>` — watch this inode (or every file inside, for a directory).
- `-p wa` — alert on **w**rite and **a**ttribute change (chmod, chown). Skip `r` (reads happen constantly) and `x` (we have other ways to catch exec).
- `-k <key>` — a label; use it later with `ausearch -k cron_edit` to pull every event tagged this way. Pick labels that group related rules.

Load the rules with `augenrules --load`, confirm they are active with `auditctl -l`, and from then on, every write to a cron entry, sudoers rule, or privileged script directory shows up in `/var/log/audit/audit.log`. Ship those logs off-host. A box you cannot read after compromise is a box you cannot defend.

To also catch the payloads from the writeups — `cp /bin/bash /tmp/rootbash` followed by `chmod 6777` — add a syscall rule:

```text
-a always,exit -F arch=b64 -S chmod,fchmod,fchmodat -F a1&04000 -k setuid_bit_set
```

Flag-by-flag:

- `-a always,exit` — fire on every matching syscall, when it exits.
- `-F arch=b64` — only the 64-bit ABI (add a second line with `arch=b32` if your box runs 32-bit code).
- `-S chmod,fchmod,fchmodat` — the three ways a process sets a file's mode.
- `-F a1&04000` — the mode argument has the SUID bit set (`04000` in octal, bitwise-anded against the second syscall argument).
- `-k setuid_bit_set` — label it.

You will get a handful of hits a day on a normal server, most of them from package installs. Everything else deserves a look.

---

## 4. Hardening checklist

If you are building a server, or auditing one before go-live, every path type below has exactly one correct answer. Deviations are findings.

| Path type | Target perms | Owner | Why |
|-----------|-------------|-------|-----|
| Cron entry file (`/etc/cron.d/*`) | `0644` | `root:root` | Everyone reads, only root writes |
| Script root executes (via cron, SUID, or sudo) | `0755` (or `0700` for internals) | `root:root` | Prevents Station A appends |
| Config file a root script `source`s or reads | `0644` | `root:root` | Prevents Station B appends |
| Drop directory a root loop iterates | `0755` | `root:root` | Prevents Station C planting |
| Each directory on a privileged `PATH=` | `0755` | `root:root` | Prevents Station D hijack |
| Data directory a root wildcard expands | `0755` | `root:root` (or run tar as a service user) | Prevents Station E argument injection |
| `/etc/sudoers.d/*` | `0440` | `root:root` | sudo refuses to read anything looser |
| SUID binaries | `4755` | `root:root`, **only for binaries that genuinely need it** | Audit the list weekly |

Three extra rules that cover the gaps the table does not:

1. **Never `chmod +s` a general-purpose tool.** `find`, `vim`, `cp`, `tar`, `nmap`, `python3`, `perl`, `ruby`, `node`, `bash`. If you catch yourself typing it, you are building Station A or B.
2. **Mount user-writable filesystems `nosuid`.** `/home`, `/tmp`, `/var/tmp`. A SUID binary planted on a `nosuid` filesystem does nothing.
3. **Call externals by absolute path inside privileged scripts and binaries.** `/usr/bin/df`, not `df`. Also set `PATH=/usr/sbin:/usr/bin:/sbin:/bin` as the first non-comment line.

---

## 5. What good looks like

Final state for the Chapter 01 host (`hollow-fileproc-01`) after hardening:

| Path | Before (vulnerable) | After (hardened) |
|------|---------------------|------------------|
| `/usr/local/bin/suid-find` | `4755 root:root` (SUID set) | removed (or `0755 root:root`) |
| `/usr/local/bin/suid-python` | `4755 root:root` (SUID set) | removed (or `0755 root:root`) |
| `/usr/local/bin/logstats` | `4755 root:root` | `0755 root:root`, source patched to use `/usr/bin/du` |
| `/usr/local/bin/logreader` | `4755 root:root` | `0755 root:root`, source patched to validate input |
| `/usr/local/bin/report` | `4755 root:root` | `0755 root:root`, RPATH removed or pointed at `/usr/lib` |
| `/opt/lab/lib` | `0777` | `0755 root:root` |

Final state for the Chapter 02 host (`hollow-backup-01`):

| Path | Before (vulnerable) | After (hardened) |
|------|---------------------|------------------|
| `/opt/maint/rotate.sh` | `0777 root:root` | `0755 root:root` |
| `/etc/rtr/backup.conf` | `0666 root:root` | `0644 root:root` (and the script should parse, not `source`) |
| `/opt/jobs` | `0777 root:root` | `0755 root:root` |
| `/opt/maint/bin` | `0777 root:root` | `0755 root:root` (or remove the `PATH=` line entirely) |
| `/opt/data` | `0777 root:root` | `0755 root:root`, and `archive.sh` runs as a non-root service user with `tar -C /opt/data .` |

If an `ls -la` of these paths looks like the "after" column, every attack from both chapters stops at step one.

---

## 6. Incident response: the `/tmp/rootbash` canary

Every exploit in Chapter 02 ended with the same payload: `cp /bin/bash /tmp/rootbash && chmod 6777 /tmp/rootbash`. That artefact is distinctive — a SUID root copy of bash in `/tmp` has no legitimate use case. If you see one, assume privilege compromise and work this checklist:

1. **Freeze, don't kill.** `ls -la /tmp/rootbash` and screenshot it. Do not `rm` it yet — you need its mtime and ownership for timeline.
2. **Who put it there?** `stat /tmp/rootbash` gives you `Modify` and `Change` timestamps. Correlate with `/var/log/syslog`, `/var/log/auth.log`, and `/var/log/cron` inside a ten-minute window around that time:

   ```bash
   T=$(stat -c %y /tmp/rootbash | cut -c1-16)
   grep -F "$T" /var/log/syslog /var/log/auth.log /var/log/cron
   ```

   Flag-by-flag: `stat -c %y` prints the modify time; `cut -c1-16` keeps `YYYY-MM-DD HH:MM`; `grep -F` does a literal (not regex) string match so the date's special characters cause no surprises.

3. **Who ran it since?** `last` and `w` show logged-in users. `ps -eo pid,user,euser,cmd` lists processes whose **effective** user differs from their real user — a shell running as root from a non-root parent is suspicious.
4. **What else changed?** Pull every file modified within an hour of the canary:

   ```bash
   find / -mmin -60 -type f 2>/dev/null
   ```

   `-mmin -60` is "modified within the last 60 minutes" — negative means "less than," positive means "more than." Look at everything under `/etc/cron*`, `/etc/sudoers.d/`, `/usr/local/sbin`, and the user's home directory.
5. **Review auditd.** `ausearch -k cron_edit -ts recent`, `ausearch -k script_edit -ts recent`, `ausearch -k setuid_bit_set -ts recent`. These are the keys you set up in section 3 — now they earn their keep.
6. **Rotate secrets and rebuild.** SSH host keys, any secret in `/etc` or `/root`, any API token the box held. A rooted box is not patched — it is replaced. In the lab that is one `docker compose up -d --build --force-recreate target-cron`; in production it is a reinstall from trusted media.

For the deeper "why" on any station, go back to [[Chapter-01-Overview]] or [[Chapter-02-Overview]]. For the quick-reference primitive tables, see [[SUID-Privesc-Reference]] and [[Cron-Privesc-Reference]]. If a term in this page is new, [[Glossary]] has the one-line definition.
