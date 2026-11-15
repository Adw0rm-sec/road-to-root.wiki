# SUID Privesc Reference

> A standalone reference, not a station. Keep it open while you work the five stations in [[Chapter-01-Overview]] — for when a mode string or `AT_SECURE` quirk trips you up.

Chapter 01's five stations all abuse one primitive: **a binary that runs with the privileges of its owner, not its caller**. This page takes it to the kernel and walks the five patterns; detect-and-fix recipes live in [[Blue-Team-Playbook]].

---

## 1. What SUID actually is

Every Linux process carries three user-identity numbers:

| ID | Full name | What it means |
|---|---|---|
| `ruid` | real UID | Who you logged in as (`labuser1` → `1001`). Audit identity. |
| `euid` | effective UID | **What the kernel checks** for every file, socket, signal, or module op — the one that matters for access control. |
| `suid` | saved set-user-ID | A stash — lets a privileged program drop `euid` and later restore it. |

A normal `execve()` copies all three from the parent, so they stay equal — your `ls` inherits `euid=1001` and can't open `/etc/shadow`.

The **setuid bit** (`chmod u+s`, octal `4000`, an `s` in the owner execute slot: `-rwsr-xr-x`) changes one thing during `execve()`: the kernel sets the child's `euid` and `suid` to **the file owner's UID**, leaving `ruid` the caller. Owned by `root`, the process runs at `euid=0` from `main()`, and every file check asks "would root be allowed?" — almost always yes. Hence `passwd` rewriting `/etc/shadow` unprivileged, and a SUID-root `find` being a root shell: `find -exec /bin/sh -p` spawns a shell at `euid=0` that `-p` keeps from dropping back.

**`euid`, not your login user, is what the kernel checks:**

```bash
labuser1@target-suid:~$ /usr/local/bin/suid-python
Python 3.12.3 (main) [GCC 13.2.0] on linux
>>> import os
>>> os.getuid(), os.geteuid()
(1001, 0)
>>> open('/root/flag.txt').read()
'R2R{su1d_b1ts_are_forever_check_your_perms}\n'
```

`ruid=1001` is still you; `euid=0` is root for every check — so you read a `root:root 600` flag the kernel never gated on `ruid`.

---

## 2. Perms deep dive — reading the mode string

An `ls -l` mode string is a type character plus `rwx` triplets (owner / group / world); some execute slots carry a special bit — SUID, SGID, or sticky — and spotting it is the whole recon game.

| Octal | Mode shown | What it means | Where |
|---|---|---|---|
| `4755` | `-rwsr-xr-x` | **SUID + owner-exec.** Runs as the owner. Lowercase `s` = SUID bit and owner `x` both set. | Every Station A–E binary. |
| `4644` | `-rwSr--r--` | **SUID, no owner-exec.** Capital `S` = SUID set but owner `x` cleared — broken, won't run. | A typo for `4755`. |
| `2755` | `-rwxr-sr-x` | **SGID + group-exec.** Runs with the file's group; on a directory, new entries inherit its group. | `/usr/bin/wall`, `write`. |
| `1777` | `drwxrwxrwt` | **Sticky directory.** `t` in world-exec — anyone creates files, but only the owner or root deletes them. | `/tmp`, `/var/tmp`, `/dev/shm`. |
| `0777` | `drwxrwxrwx` | World-writable, **no** sticky — anyone deletes anyone's files. | `/opt/lab/lib`, Station E. |

Two gotchas:

- **Capital `S`/`T` = the execute bit is missing** (lowercase = set); the uppercase variant is almost always a mistake and inert.
- **SUID on a directory is ignored** on Linux; SGID on one is not.

Octal: special bits first (`4=SUID`, `2=SGID`, `1=sticky`), then `rwx` per triplet (`4/2/1`). Set with `chmod 4755` or `chmod u+s,go-w`.

---

## 3. How the kernel actually decides your euid

Inside `execve("/usr/local/bin/suid-find", ...)`, in order:

1. Resolve the path, open the inode, check `x` for your `euid`. No execute, you stop.
2. If `S_ISUID` is set *and* the filesystem allows it (see `nosuid`), set `euid`/`fsuid` to the owner UID, flag a "secure execution", and set `AT_SECURE=1` in the auxiliary vector.
3. Same for SGID → `egid`.
4. Copy the parent's environment, then start the loader (`ld.so`).
5. If `AT_SECURE=1`, the loader **scrubs dangerous environment variables** before searching for libraries:

| Variable | At `AT_SECURE=0` | At `AT_SECURE=1` |
|---|---|---|
| `LD_PRELOAD` | Force-loads a library first — hook any function | Ignored unless the library is root-owned in a trusted path |
| `LD_LIBRARY_PATH` | Adds dirs to the library search path | Ignored |
| `LD_AUDIT` | Registers an audit library called on every link event | Ignored |
| `TMPDIR`, `NLSPATH`, `MALLOC_*` | Loader/libc knobs | Ignored or sanitized |

So `LD_PRELOAD=/tmp/evil.so` against a SUID binary is refused — which is why Station E uses a **compiled-in** `RUNPATH`: `DT_RUNPATH` lives in the trusted binary, so the loader honors it even under `AT_SECURE=1`. Point it at a world-writable directory and you win — see [[C01-Station-E-Shared-Object-Hijack]].

**`nosuid` mount option.** An `/etc/fstab` `nosuid` makes the kernel treat the SUID bit as clear for every file on that filesystem — the first hardening for anything a non-root user can write to (`/home`, `/tmp`, USB/FUSE mounts). Verify with `findmnt -o SOURCE,TARGET,OPTIONS`; a SUID binary on such a mount runs at `euid=1001`.

---

## 4. Why SUID shell scripts do nothing

A SUID shell script still runs as you: Linux **strips the SUID bit for interpreted scripts**, because of a 1980s race:

1. User calls `execve("/usr/local/bin/myscript")`.
2. Kernel reads the shebang (`#!/bin/bash`).
3. Kernel re-opens the interpreter and `execve`s it with `myscript` as `argv[1]`.
4. **Between 2 and 3**, an attacker swaps `myscript` for a symlink to `/etc/shadow`; the SUID grant is already made, so bash reopens the path as root and reads its secrets.

Fix: refuse SUID on scripts (Linux and OpenBSD both do). For a privileged helper, write C with an explicit `setuid(0)` calling the script, or a `sudo` rule on one command. Station C's `logstats` is that C-wrapper pattern (and why it is vulnerable).

---

## 5. GTFOBins — the first place you look

[GTFOBins](https://gtfobins.github.io/) catalogs standard Unix binaries and how to abuse each when SUID, sudo-allowed, or capability-granted — the key bookmark for this chapter. It indexes binaries by **function**, the privileged primitive each hands you:

| GTFOBins function | What it gives you | Examples on an Ubuntu 24.04 box |
|---|---|---|
| `Shell` | Spawns an interactive shell as the file's owner. | `bash`, `less`, `more`, `vi`, `vim`, `man`, `nano`, `env`, `find -exec`, `awk`, `nmap --interactive`. |
| `Command` | Runs a single command. Enough to read `/root/flag.txt` even without a shell. | `cp`, `install`, `wget --post-file`, `curl`. |
| `File read` | Prints an arbitrary file. | `cat`, `less`, `more`, `awk`, `perl`, `python3`, `php`, `ruby`, `tail`, `head`, `xxd`, `od`, `base64`. |
| `File write` | Overwrites an arbitrary file. | `tee`, `dd`, `sed -i`, `cp`, `install -m`, `python3 -c 'open(...).write(...)'`. |
| `File upload` / `download` | Moves files across a network. | `curl`, `wget`, `scp`, `ftp`. |
| `Library load` | Loads a shared object from a path you control. | `ld.so`, `apt-get` via plugins, `python3 -c 'import ctypes'`. |
| `SUID` | The specific root-shell recipe when the binary is SUID. | Each binary's page has this column. |

Workflow: enumerate SUID binaries and look up each non-stock one; if its page has a `SUID` section, you have a path. Stations A ([[C01-Station-A-GTFOBins-find]]) and B ([[C01-Station-B-GTFOBins-python]]) are direct plays — `suid-find` is the `find` entry, `suid-python` the `python3` entry. The through-line: a binary *designed* to run subcommands, eval code, read files, or spawn editors hands root over the moment it is SUID.

---

## 6. PATH hijack (custom SUID helper)

A custom root tool that calls an external command **by bare name** trusts caller-controlled `$PATH` to resolve it. Put a malicious binary of that name first in `$PATH` and the root process runs yours.

The canonical shape (from [[C01-Station-C-PATH-Hijack]]):

```c
setuid(0);
system("du -sh /var/log 2>/dev/null");   /* 'du' is a bare name */
```

`system()` runs `/bin/sh -c "du ..."`, which exec's the first `du` on `$PATH`. Export `PATH=/tmp:$PATH`, drop a `#!/bin/bash\n/bin/bash -p` as `/tmp/du`, make it executable, run the SUID binary — and root runs your shell.

**The fix:** call externals by absolute path, reset `PATH` before `system()`/`exec*p()`, or skip the shell with `execve()` and an argv vector.

---

## 7. Command injection (custom SUID helper with input)

A custom root tool that splices user input into a shell command string is textbook OS command injection ([CWE-78](https://cwe.mitre.org/data/definitions/78.html)) — and at root, the injection is a root shell. From [[C01-Station-D-Command-Injection]]:

```c
char cmd[512];
snprintf(cmd, sizeof(cmd), "/bin/cat /var/log/%s", argv[1]);
system(cmd);
```

Feed it `x; /bin/bash` as `argv[1]` and the shell sees `/bin/cat /var/log/x ; /bin/bash` — two commands, the second your root shell. Backticks (`` `id` ``), `$(...)`, pipes (`| sh`), and newlines all work equivalently.

**The fix** mirrors Station C: never build shell strings from input — use `execve()` with an argv vector so arguments can't become commands; validate any filename against an allow-list, open with `openat(O_NOFOLLOW)`, and drop privileges early (`setresuid`).

---

## 8. Shared-object hijack via a writable RPATH/RUNPATH

The subtlest of the five, and the one that teaches the dynamic loader (from [[C01-Station-E-Shared-Object-Hijack]]):

```bash
objdump -x /usr/local/bin/report | grep -iE 'rpath|runpath'
#   RUNPATH    /opt/lab/lib
ls -ld /opt/lab/lib
#   drwxrwxrwx    <- world-writable, non-sticky
```

`report` has `DT_RUNPATH=/opt/lab/lib` baked in at link time (via `-Wl,-rpath,/opt/lab/lib`; on Ubuntu 24.04 `ld` emits `DT_RUNPATH`, not `DT_RPATH`, by default). The loader honors that even under `AT_SECURE=1`, because the tag came from the trusted binary, not from your environment. `/opt/lab/lib` is `0777` and **not sticky**, so you can `rm` the root-owned `libgreet.so` (deleting a file requires `w+x` on the directory, not ownership of the file) and drop in your own:

```c
__attribute__((constructor))
void pwn(void) { setuid(0); setgid(0); system("/bin/bash"); }
void greet(void) {}   /* keep the symbol so the loader is happy */
```

Compile with `gcc -shared -fPIC`, write it to `/opt/lab/lib/libgreet.so`, run `report` — the constructor fires and you have a root shell before `main()` even calls `greet()`.

The weakness class is CWE-426 / CWE-427 (untrusted and uncontrolled search path element). The same pattern applies to `$ORIGIN`-relative RPATHs that resolve through a user-writable directory, to Windows DLL planting, and to Python `sys.path` injection in SUID wrappers.

---

## 9. Detect & fix

The audit sweeps, RPATH detector, and auditd rule set live in [[Blue-Team-Playbook]] — their single home; don't rebuild them here. The three highest-value checks:

- **SUID baseline + nightly diff.** Snapshot every `-perm -4000 -type f` on a known-good host, commit it, diff nightly — any added line is a new SUID binary (package update, or incident).
- **`nosuid` on user-writable mounts** — `/home`, a separate `/tmp`, `/var/tmp`, removable media — so a planted SUID binary runs inert.
- **Never `chmod +s` a general-purpose tool.** Prefer a narrow `sudo` rule or a single capability (e.g. `setcap cap_net_bind_service=+ep`) over a full `euid=0` blank check.

---

See also: [[C01-Station-A-GTFOBins-find]] · [[C01-Station-B-GTFOBins-python]] · [[C01-Station-C-PATH-Hijack]] · [[C01-Station-D-Command-Injection]] · [[C01-Station-E-Shared-Object-Hijack]] · [[Cron-Privesc-Reference]] · [[Blue-Team-Playbook]] · [[Glossary]] · [[References-And-Further-Reading]]
