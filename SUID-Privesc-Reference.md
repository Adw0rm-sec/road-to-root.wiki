# SUID Privesc Reference

> A standalone reference. Not a station. Keep it open while you work the five stations in [[Chapter-01-Overview]]; come back to it any time a mode string, an `AT_SECURE` quirk, or a `setcap` alternative trips you up.

The five stations of Chapter 01 are five ways to abuse one primitive: **a binary that runs with the privileges of its owner, not its caller**. This page explains that primitive down to the kernel, catalogs the bits around it, walks the five patterns, and closes with the blue-team side — baseline, detection, and the hardening most admins skip.

---

## 1. What SUID actually is

Every process on Linux carries three distinct user-identity numbers:

| ID | Full name | What it means |
|---|---|---|
| `ruid` | real UID | Who you logged in as. `labuser1` → `1001`. Billing and audit identity. |
| `euid` | effective UID | Who the kernel checks when you touch a file, open a socket, kill a process, or load a kernel module. **This is the one that matters for access control.** |
| `suid` | saved set-user-ID | A stash. Lets a privileged program drop to a lower `euid` and later restore it. |

A normal `execve()` copies `ruid`, `euid`, and `suid` from the parent. They stay equal. You run `ls`, the shell forks, the child `ls` inherits your `euid=1001`, and the kernel refuses to open `/etc/shadow`.

The **setuid bit** (`chmod u+s`, octal `4000`, shown as an `s` in the owner's execute slot: `-rwsr-xr-x`) changes exactly one thing during `execve()`: the kernel sets the child's `euid` and `suid` to **the file owner's UID**, not the caller's. `ruid` stays as the caller. If the file is owned by `root` (`uid=0`), the new process has `euid=0` the instant `main()` starts. Every file check the kernel does from that moment on is "would root be allowed?" — and the answer is almost always yes.

That is why `/usr/bin/passwd` can rewrite `/etc/shadow` when you run it from an unprivileged shell. It is also why a SUID-root `find` is a root shell: `find -exec /bin/sh -p` spawns a shell while `euid=0`, and the `-p` tells the shell not to politely drop back.

**Prove `euid` is what the kernel actually checks**, not the user you logged in as:

```bash
labuser1@hollow-fileproc-01:~$ /usr/local/bin/suid-python
Python 3.12.3 (main) [GCC 13.2.0] on linux
>>> import os
>>> os.getuid(), os.geteuid()
(1001, 0)
>>> open('/root/flag.txt').read()
'R2R{su1d_b1ts_are_forever_check_your_perms}\n'
```

`ruid=1001` — still you for audit. `euid=0` — root for every access check the kernel does. The flag is `root:root 600`, and you just read it, because the kernel never looked at `ruid`.

---

## 2. Perms deep dive — reading the mode string

Every `ls -l` line begins with a ten-character mode string. The first character is the file type; the remaining nine are three triplets (owner / group / world), each `rwx`. A handful of positions can also carry a special bit layered on top of the execute bit. Those bits are what make a file SUID, SGID, or sticky — and spotting them in a line of `ls` output is the whole recon game.

| Octal | Mode shown | What it means | Where you see it |
|---|---|---|---|
| `4755` | `-rwsr-xr-x` | **SUID + owner-exec.** Executes as the file's owner. Lowercase `s` = the SUID bit **and** the owner's `x` are both set. | Every Station A–E binary on the box. |
| `4644` | `-rwSr--r--` | **SUID without owner-exec.** Capital `S` = SUID set, owner `x` cleared. The binary is broken — cannot run, cannot privesc. | Almost always a typo. If you see it on a root-owned file, the admin meant `4755`. |
| `2755` | `-rwxr-sr-x` | **SGID + group-exec.** On a file, runs with the file's group. On a directory, new entries inherit the directory's group — the classic "shared project folder" trick. | `/usr/bin/wall`, `/usr/bin/write`. |
| `2644` | `-rwxr-Sr--` | **SGID without group-exec.** Capital `S` here means the SGID bit is set but the group's `x` is not. | Usually accidental. Sometimes used on directories to force group inheritance without letting the group execute. |
| `1777` | `drwxrwxrwt` | **Sticky bit on a directory.** `t` in world-exec slot. Anyone can create files, but only the file's owner (or root) can delete or rename them. | `/tmp`, `/var/tmp`, `/dev/shm`. |
| `0777` | `drwxrwxrwx` | World-writable, **no** sticky. Anyone can delete anyone's files. Red flag on any privileged search path. | `/opt/lab/lib` in Station E. |

Two gotchas:

- **Capital `S`/`T` means the execute bit is missing.** Lowercase means execute is set. The uppercase variant is almost always a mistake and almost always inert.
- **The SUID bit on a directory is ignored** on Linux. SGID on a directory, on the other hand, is meaningful and widely used.

Compute the octal yourself: special bits in the first digit (`4=SUID`, `2=SGID`, `1=sticky`, sum them), then owner / group / world triplets (`4=r`, `2=w`, `1=x`). `4755` = SUID + `rwx` + `rx` + `rx`. Set the special bit with `chmod 4755` or `chmod u+s,go-w`.

---

## 3. How the kernel actually decides your euid

Walk through `execve("/usr/local/bin/suid-find", ...)` from the inside of the kernel, in order:

1. The kernel resolves the path, opens the inode, and checks `x` for your `euid`. If you cannot execute it, you stop here.
2. It reads the file's mode. If the SUID bit (`S_ISUID`) is set *and* the file is on a filesystem that allows it (see `nosuid` below), it sets the new process's `euid` and `fsuid` to the file's owner UID, and remembers that this is a "secure execution" and sets `AT_SECURE=1` in the auxiliary vector.
3. It does the same for SGID → `egid`.
4. It copies the parent's environment into the new process, then the loader (`ld.so`) starts up inside it.
5. The loader checks `AT_SECURE`. If it is `1`, the loader **scrubs dangerous environment variables** before searching for libraries. The set that gets ignored is:

| Variable | What it does when `AT_SECURE=0` | What happens when `AT_SECURE=1` |
|---|---|---|
| `LD_PRELOAD` | Force-loads a library before everything else — lets you hook any function | Ignored unless the named library is in a trusted system path and owned by root |
| `LD_LIBRARY_PATH` | Adds dirs to the library search path | Ignored entirely |
| `LD_AUDIT` | Registers an audit library that gets called on every dynamic-link event | Ignored |
| `TMPDIR`, `NLSPATH`, `MALLOC_*` | Various loader/libc knobs | Ignored or sanitized |

The net effect: you cannot set `LD_PRELOAD=/tmp/evil.so` and run a SUID binary. The loader will refuse to load your preload. This is exactly why Station E uses a **compiled-in** `RPATH` and not an environment variable — `DT_RPATH` is embedded in the trusted binary, not in your environment, so the loader honors it even under `AT_SECURE=1`. If the directory it points at is world-writable, you win — see [[C01-Station-E-Shared-Object-Hijack]].

**`nosuid` mount option.** `/etc/fstab` entries can carry `nosuid`, which tells the kernel to pretend the SUID bit is clear for any file on that filesystem. It is the first hardening you should apply to any filesystem a non-root user can write to (`/home`, `/tmp` as its own mount, user-mountable USB drives, FUSE mounts). Verify with `findmnt -o SOURCE,TARGET,OPTIONS` or `mount | grep nosuid`. If `labuser1`'s home sits on a `nosuid` filesystem, a SUID binary planted in `/home/labuser1/evil` is inert — the kernel executes it with `euid=1001`, same as any other file.

---

## 4. Why SUID shell scripts do nothing

Set a shell script SUID and run it — it still runs as you. Linux **deliberately strips the SUID bit for interpreted scripts**, and the reason is a race condition that bit Unix in the 80s:

1. User calls `execve("/usr/local/bin/myscript")`.
2. Kernel reads the shebang (`#!/bin/bash`).
3. Kernel re-opens the interpreter (`/bin/bash`) and `execve`s it with `myscript` as `argv[1]`.
4. **Between steps 2 and 3**, an attacker swaps `/usr/local/bin/myscript` for a symlink to `/etc/shadow`. The kernel already decided to grant SUID; bash then opens the path again, under its new identity, and reads root's secrets.

OpenBSD and Linux both chose the same fix: refuse SUID on a script. If you want a privileged shell helper, write it in C, `setuid(0)` explicitly, and call the script from inside. Or better — a tiny `sudo` rule on one exact command. Station C's `logstats` is the C-wrapper pattern (and the reason it is vulnerable).

---

## 5. GTFOBins — the first place you look

[GTFOBins](https://gtfobins.github.io/) is a curated wiki of standard Unix binaries and how to abuse each one when SUID, sudo-allowed, or capability-granted. The single most useful bookmark for this chapter. It organizes every binary by **function** — the privileged primitive the binary gives you — and you pick the one you need:

| GTFOBins function | What it gives you | Examples on an Ubuntu 24.04 box |
|---|---|---|
| `Shell` | Spawns an interactive shell as the file's owner. | `bash`, `less`, `more`, `vi`, `vim`, `man`, `nano`, `env`, `find -exec`, `awk`, `nmap --interactive`. |
| `Command` | Runs a single command. Enough to read `/root/flag.txt` even without a shell. | `cp`, `install`, `wget --post-file`, `curl`. |
| `File read` | Prints an arbitrary file. | `cat`, `less`, `more`, `awk`, `perl`, `python3`, `php`, `ruby`, `tail`, `head`, `xxd`, `od`, `base64`. |
| `File write` | Overwrites an arbitrary file. | `tee`, `dd`, `sed -i`, `cp`, `install -m`, `python3 -c 'open(...).write(...)'`. |
| `File upload` / `download` | Moves files across a network. | `curl`, `wget`, `scp`, `ftp`. |
| `Library load` | Loads a shared object from a path you control. | `ld.so`, `apt-get` via plugins, `python3 -c 'import ctypes'`. |
| `SUID` | The specific root-shell recipe when the binary is SUID. | Each binary's page has this column. |

Workflow: enumerate SUID binaries, then for each non-stock one, look it up on GTFOBins and jump to its `SUID` section. If it has one, you have a path. Stations A ([[C01-Station-A-GTFOBins-find]]) and B ([[C01-Station-B-GTFOBins-python]]) are direct GTFOBins plays — `suid-find` is the `find` entry, `suid-python` is the `python3` entry. A SUID copy of `vim`, `less`, `awk`, `perl`, `ruby`, `node`, `lua`, `tar`, `zip` is identical in spirit.

**The through-line**: a binary *designed* to run subcommands, eval code, read files, or spawn editors inherits the caller's privilege by design. SUID one of those and you have handed root over.

---

## 6. PATH hijack (custom SUID helper)

A custom root tool that calls an external command **by bare name** — not an absolute path — trusts `$PATH` for resolution. `$PATH` is caller-controlled. You put a malicious binary with the right name first in `$PATH`, and the root process runs yours.

The canonical shape (from [[C01-Station-C-PATH-Hijack]]):

```c
setuid(0);
system("du -sh /var/log 2>/dev/null");   /* 'du' is a bare name */
```

`system()` runs `/bin/sh -c "du ..."`. The shell walks `$PATH` left-to-right, takes the first `du` it finds, and exec's it. You export `PATH=/tmp:$PATH`, drop a `#!/bin/bash\n/bin/bash -p` as `/tmp/du`, mark it executable, run the SUID binary, and the root process runs your shell.

**The fix in the code itself** is one of: (a) call every external program by absolute path, (b) reset `PATH` to a known-good value before `system()`/`exec*p()`, (c) avoid the shell entirely with `execve()` and an argument vector.

---

## 7. Command injection (custom SUID helper with input)

A custom root tool that splices user input into a shell command string is a textbook OS command injection ([CWE-78](https://cwe.mitre.org/data/definitions/78.html)) — and because the process is root, the injection is a root shell. From [[C01-Station-D-Command-Injection]]:

```c
char cmd[512];
snprintf(cmd, sizeof(cmd), "/bin/cat /var/log/%s", argv[1]);
system(cmd);
```

Feed it `x; /bin/bash` as `argv[1]` and the shell sees `/bin/cat /var/log/x ; /bin/bash` — two commands, the second being your interactive shell as root. Backticks (`` `id` ``), `$(...)`, pipes (`| sh`), and newlines all work equivalently.

**The fix** mirrors Station C: do not build shell strings from input. Use `execve()` with argv vectors so arguments can never be reinterpreted as commands. If you must take a filename, validate against an allow-list, strip path separators, and open with `openat(O_NOFOLLOW)`. Drop privileges as early as you can — the moment the tool has opened the file, it should `setresuid(ruid, ruid, ruid)` and continue unprivileged.

---

## 8. Shared-object hijack via writable RPATH

The subtlest of the five, and the one that teaches the dynamic loader. From [[C01-Station-E-Shared-Object-Hijack]]:

```bash
objdump -x /usr/local/bin/report | grep -iE 'rpath|runpath'
#   RUNPATH    /opt/lab/lib
ls -ld /opt/lab/lib
#   drwxrwxrwx    <- world-writable, non-sticky
```

`report` has `DT_RPATH=/opt/lab/lib` baked in at link time (via `-Wl,-rpath,/opt/lab/lib`). The loader honors that even under `AT_SECURE=1`, because the RPATH came from the trusted binary, not from your environment. `/opt/lab/lib` is `0777` and **not sticky**, so you can `rm` the root-owned `libgreet.so` (deleting a file requires `w+x` on the directory, not ownership of the file) and drop in your own:

```c
__attribute__((constructor))
void pwn(void) { setuid(0); setgid(0); system("/bin/bash"); }
void greet(void) {}   /* keep the symbol so the loader is happy */
```

Compile with `gcc -shared -fPIC`, write it to `/opt/lab/lib/libgreet.so`, run `report`. The loader maps the library, the constructor fires, and you have a root shell before `main()` even calls `greet()`.

The weakness class is CWE-426 / CWE-427 (untrusted and uncontrolled search path element). The same pattern applies to `$ORIGIN`-relative RPATHs that resolve through a user-writable directory, to Windows DLL planting, and to Python `sys.path` injection in SUID wrappers.

---

## 9. Memory corruption in SUID binaries — a brief gesture

Everything above is **logic**-level. A SUID binary with a buffer overflow, format-string bug, use-after-free, or integer overflow is a separate class — you corrupt memory, hijack control flow, and run shellcode or ROP as root. Out of scope for this chapter, but know the names you will meet:

- **ASLR** — random base addresses on each exec; breaks hard-coded-address exploits.
- **Stack canaries** (`-fstack-protector-strong`) — random cookie before the return address; aborts on overflow.
- **NX / W^X** — pages are writable or executable, never both; blocks stack-shellcode.
- **RELRO** (`-Wl,-z,relro,-z,now`) — GOT read-only after linking; blocks GOT overwrites.
- **FORTIFY_SOURCE** (`-D_FORTIFY_SOURCE=2`) — bounds-checked `strcpy`/`sprintf`.

`checksec --file=/usr/local/bin/suid-find` reports which are on. Ubuntu 24.04 ships all five by default — pick up a dedicated binary-exploitation track if this is the direction you want.

---

## 10. Blue-team audit — baseline and diff

Finding SUID bugs on your own fleet is the same `find` attackers run, plus discipline:

```bash
find / -xdev -perm -4000 -type f 2>/dev/null | sort > /var/lib/suid-baseline/$(hostname)-$(date +%F).txt
```

`-xdev` keeps `find` on the local filesystem so network mounts and `/proc` do not pollute the baseline. Run it on a known-good build of each host, commit the output to a config repo or config-management tool. Diff nightly against the baseline:

```bash
diff -u /var/lib/suid-baseline/$(hostname)-golden.txt \
        <(find / -xdev -perm -4000 -type f 2>/dev/null | sort)
```

Any added line is a SUID binary that appeared after the baseline — either a package update (verify with `dpkg -S` or `rpm -qf`) or an incident. Wire the diff into cron and alert on non-empty output.

Two other sweeps on the same schedule:

```bash
# World-writable directories
find / -xdev -type d -perm -0002 ! -perm -1000 2>/dev/null

# SUID binaries whose RPATH points at a writable directory
for b in $(find / -xdev -perm -4000 -type f 2>/dev/null); do
  for d in $(objdump -x "$b" 2>/dev/null | awk '/RUNPATH|RPATH/{print $2}'); do
    [ -w "$d" ] && echo "WRITABLE RPATH: $b -> $d"
  done
done
```

The first finds non-sticky world-writable directories — Station E's `/opt/lab/lib` lights up here. The second is the Station E detector, generalized. Together they catch the subtle variants.

For live detection, auditd rules on `execve` from any SUID binary, plus a watch (`-w <dir> -p wa`) on each world-writable directory, catch the exploit at runtime. See [[Blue-Team-Playbook]] for the auditd rule set this repo ships.

---

## 11. Hardening — use the smallest tool, not the biggest hammer

SUID hands the file owner's full privilege to the caller. Four smaller tools solve the same real problems with less blast radius:

**Remove unneeded SUID bits.** The Ubuntu 24.04 default SUID set is reasonable but not minimal. Programs like `chsh`, `chfn`, `newgrp`, `pkexec`, and vendor add-ons often do not need SUID on a given host. `chmod u-s /path/to/binary` turns it off — reversible, auditable, cheap.

**Prefer `sudo` with a narrow allow-list.** Instead of SUID-ing a binary so `labuser1` can restart one daemon, write:

```text
labuser1 ALL=(root) NOPASSWD: /usr/bin/systemctl restart myservice
```

`labuser1` can run exactly that one command — no wildcards, no shell escapes, logged in `/var/log/auth.log`. Reviewable, revocable, and it leaves an audit trail SUID never will.

**Use Linux capabilities for binaries that only need one superpower.** `setcap` grants a single kernel capability instead of the full `euid=0` blank check. The classic case is binding to a port below 1024:

```bash
# Instead of chmod 4755 /usr/local/bin/myserver
setcap cap_net_bind_service=+ep /usr/local/bin/myserver
```

The binary can now bind to port 80 and 443 and **nothing else privileged**. It cannot read `/etc/shadow`, cannot `setuid(0)`, cannot load kernel modules. Verify with `getcap /usr/local/bin/myserver`; audit a host with `getcap -r / 2>/dev/null`.

Capabilities you will see: `cap_net_bind_service` (low ports), `cap_net_raw` (raw sockets — `ping`), `cap_dac_read_search` (read any file), `cap_sys_ptrace` (debuggers). Treat `cap_sys_admin`, `cap_dac_override`, and `cap_setuid` as effectively equivalent to full root.

**Mount user-writable filesystems `nosuid`.** Covered in Section 3 — do this in `/etc/fstab` for `/home`, `/tmp` (if separate), `/var/tmp`, and any removable-media mountpoint.

The pattern: **SUID is the right tool only when a program performs exactly one well-defined privileged action, is small enough to audit line by line, and sanitizes every input and environment variable it receives.** Everything else — `sudo`, `setcap`, `polkit`, systemd `User=`, or a small privileged daemon over a Unix socket — gives you a smaller attack surface.

---

See also: [[C01-Station-A-GTFOBins-find]] · [[C01-Station-B-GTFOBins-python]] · [[C01-Station-C-PATH-Hijack]] · [[C01-Station-D-Command-Injection]] · [[C01-Station-E-Shared-Object-Hijack]] · [[Cron-Privesc-Reference]] · [[Blue-Team-Playbook]] · [[Glossary]] · [[References-And-Further-Reading]]
