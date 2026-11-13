# C03 · Station D — sudoers wildcard + symlink · ★★☆☆

> **Chapter:** [[Chapter-03-Overview]] · **Previous:** [[C03-Station-C-LD_PRELOAD-env_keep]] · **Next:** [[C03-Station-E-Eval-Injection]]
> **Host:** `hollow-dmz-01` · **Foothold:** `labuser1 : password123` · **Goal:** read `/root/flag.txt`
> **Primitive:** plant a symlink in a world-writable directory the sudoers wildcard matches; `sudo cat` follows the symlink to the flag.

A **read-anywhere primitive** built from three decisions, each reasonable on its own. The sudoers wildcard matches what you create. The directory accepts what you create. `cat` follows what you create. Combined, sudo cats any file root can read.

---

## 1. Mission brief

Ops wanted engineers to be able to `cat` log files under `/var/log/app` without full sudo. They wrote a wildcard rule for `*.log` and made the directory world-writable "so apps can drop logs there". You never edit the rule. You never edit the apps. You just plant a symlink.

---

## 2. Recon

```bash
sudo -l
# (ALL) NOPASSWD: /usr/bin/cat /var/log/app/*.log
```

Read the rule token by token:

| Token | Meaning |
|---|---|
| `(ALL)` | Run as any target user (default: root). |
| `NOPASSWD:` | No password required. |
| `/usr/bin/cat` | The exact command. |
| `/var/log/app/*.log` | Argument pattern. `*` is a sudoers **glob** (fnmatch-style), not a shell glob. It matches one or more characters in a filename but **does not match `/`**. |

Then check the directory the wildcard reaches into:

```bash
ls -ld /var/log/app
```

Expected:

```
drwxrwxrwx 1 root root 4096 ... /var/log/app
```

Nine `rwx` characters = mode `0777`. **Anyone — labuser1 included — can create, rename, or delete entries in this directory.**

Confirm what's there:

```bash
ls -la /var/log/app
# drwxrwxrwx 1 root root  4096 ... .
# drwxr-xr-x 1 root root  4096 ... ..
# (empty, or some placeholder log files)
```

The wildcard matches any `*.log` file you drop. Writable directory + privileged reader + wildcard match = plant time.

---

## 3. The flaw (one sentence)

The sudoers wildcard matches **any filename** ending in `.log` in `/var/log/app/`, you can create any filename there (including symbolic links), and `cat` follows symbolic links by default — so you can point one at `/root/flag.txt` and sudo reads it for you.

---

## 4. The exploit

Two commands.

**Plant the symlink:**

```bash
ln -sf /root/flag.txt /var/log/app/pwn.log
```

Token by token:

| Token | What it does |
|---|---|
| `ln` | Create a link. |
| `-s` | Make it a **symbolic** link (not a hard link). Symbolic links can cross filesystems, point at nonexistent targets, and crucially — **can point at files you don't have read permission on**. The permission check happens when the link is *followed*, not when it's *created*. |
| `-f` | Force: replace the target entry if it already exists. Handy if you re-run the exploit. |
| `/root/flag.txt` | Link **target** — the file you want to read eventually. You never read it yourself; your user ID has no permission on it. The symlink entry just records the path string. |
| `/var/log/app/pwn.log` | Link **name** — where the symlink lives on disk. The filename ends in `.log`, so it matches the sudoers wildcard. |

Confirm the plant:

```bash
ls -la /var/log/app/pwn.log
# lrwxrwxrwx 1 labuser1 labuser1 15 ... /var/log/app/pwn.log -> /root/flag.txt
```

- `l` at position 1 = symbolic link.
- `rwxrwxrwx` on the link itself — symlinks are always world-everything; the perms that matter are the target's.
- `labuser1 labuser1` — you own the symlink entry. The target (`/root/flag.txt`) is still `root root 600` and you still can't read it directly.

**Trigger the read:**

```bash
sudo /usr/bin/cat /var/log/app/pwn.log
```

What lands:

```
R2R{sud0_rules_rules_everything_around_me}
```

Done. Sudo bumped to root, cat opened `/var/log/app/pwn.log`, the kernel resolved the symlink, cat read `/root/flag.txt` as root, printed it.

---

## 5. Why it works (the mechanic)

Three decisions by three different components stack. Each is reasonable in isolation.

1. **Sudo's match uses `fnmatch` on the *as-written* path.** `*` matches any run of characters except `/`. `pwn.log` matches `*.log`. The match doesn't resolve the symlink or check what the inode is — just whether the path string fits the pattern.
2. **`/var/log/app` is 0777**, so you can create any entry in it: a regular file, a directory, a symbolic link, a FIFO — anything. Directory-write means permission to modify the directory's *contents list*, not to modify the files that live in it (see [[C02-Station-C-Writable-Drop-Dir]] for the deep dive on this distinction).
3. **`cat` calls `open(path, O_RDONLY)` and the kernel resolves symlinks by default.** `cat` never knows it's dealing with a symlink; the kernel hands it a file descriptor pointing at whatever's on the other end. The permission check runs against the *process's* euid, which is now root.

Combined, it's a **read-anywhere primitive**: any file root can read, you can read.

### Timeline

| Time | Who | What |
|-----:|-----|------|
| `T+0` | `labuser1` | `ln -sf /root/flag.txt /var/log/app/pwn.log`. Creates a symlink entry owned by labuser1. |
| `T+1` | `labuser1` | `sudo /usr/bin/cat /var/log/app/pwn.log`. |
| `T+1` | sudo | `fnmatch("/var/log/app/*.log", "/var/log/app/pwn.log")` → true. Policy says yes. `setuid(0); execve("/usr/bin/cat", ["cat", "/var/log/app/pwn.log"])`. |
| `T+1` | `cat` (root) | `open("/var/log/app/pwn.log", O_RDONLY)`. |
| `T+1` | kernel | Resolves the symlink to `/root/flag.txt`. Checks read permission against euid=0. Grants it. Returns an FD pointing at the real file. |
| `T+1` | `cat` (root) | `read(fd, ...); write(1, ...)`. Prints `R2R{...}` to stdout. |

---

## 6. Pitfalls

### 6a. The sudoers wildcard is `fnmatch`, not shell glob

Common mistake: assuming `*` matches `/` and writing `sudo cat /var/log/app/../../root/flag.txt`. Sudo's glob does **not** cross `/`, so this fails the policy match and sudo prints "Sorry, user labuser1 is not allowed to execute …" — which usually confuses the operator into thinking the rule isn't what they thought. The symlink approach works because the *path* `/var/log/app/pwn.log` contains no `/` outside the allowed prefix; what's on the other end of the symlink is irrelevant to sudo.

### 6b. The link name must end in `.log`

The sudoers pattern is `*.log`, not `*`. A link named `/var/log/app/pwn` won't match. Match the pattern you're actually seeing:

```bash
ln -sf /root/flag.txt /var/log/app/pwn.log         # matches *.log ✓
ln -sf /root/flag.txt /var/log/app/pwn             # does NOT match ✗
```

### 6c. The target can be any file root can read

`/root/flag.txt` is the capture target on this box, but the same symlink works for `/etc/shadow`, `/root/.ssh/id_*`, any `root:root 600` file. Chain this with offline hash cracking for a path to persistent root even after the lab resets:

```bash
ln -sf /etc/shadow /var/log/app/shadow.log
sudo cat /var/log/app/shadow.log > /tmp/shadow.txt
john --wordlist=rockyou.txt /tmp/shadow.txt
```

### 6d. The same bug class with `chmod`/`chown` goes *the other way*

If the sudo rule were `sudo chmod 666 /var/log/app/*.log`, a symlink target would get **modified**, not read:

```bash
ln -sf /etc/shadow /var/log/app/pwn.log
sudo chmod 666 /var/log/app/pwn.log      # Would make /etc/shadow world-writable!
```

Any sudoers wildcard that reaches a *mutating* command (`chmod`, `chown`, `mv`, `rm`, `truncate`) over a user-writable directory is an even worse version of this bug.

### 6e. `cat` is not the only culprit

The symlink attack works against any program that uses the default `open(..., O_RDONLY)` without `O_NOFOLLOW`. That's almost every program. `less`, `more`, `head`, `tail`, `grep`, `strings`, `cp` — all vulnerable. `cat` is just the shortest example.

---

## 7. Blue team: detect

Flag wildcards in sudoers paths, then cross-reference with directory permissions:

```bash
# 1. find every sudoers command spec containing a '*'
grep -rE 'NOPASSWD?.*\*' /etc/sudoers /etc/sudoers.d/ 2>/dev/null

# 2. for each prefix before the '*', check if the dir is user-writable:
for p in $(grep -rohE '/[^[:space:]]+/\*' /etc/sudoers /etc/sudoers.d/ 2>/dev/null \
            | sed 's|/\*$||' | sort -u); do
    [ -d "$p" ] && find "$p" -maxdepth 0 -perm -0002 \
        -printf '[WORLDWRITE-SUDO-GLOB] %M %u:%g %p\n'
done
```

Any `[WORLDWRITE-SUDO-GLOB]` line is a Station D waiting to happen.

Runtime: auditd on the writable directory catches symlink creation:

```
-w /var/log/app -p wa -k sudo_wild_write
```

`-p wa` audits write and attribute-change ops. Any symlink creation by a non-root user is suspicious — review with `ausearch -k sudo_wild_write` and look for `type=PATH ... nametype=CREATE` events on inodes whose `objtype` is `SYMLINK`.

---

## 8. Blue team: fix

Immediate:

```bash
# Lock the directory down.
chown root:root /var/log/app
chmod 0755 /var/log/app

# Drop the wildcard rule or narrow it further.
sudo rm /etc/sudoers.d/rtr-d-wildcard
```

Structural:

- **Don't use wildcards in sudoers paths that reach into user-writable directories.** If you must, make the wildcard directory **root-owned and non-writable** (0755 or stricter). Users then can't create entries there, so the wildcard can't be weaponised.
- **Prefer structured log readers over `cat`.** For Linux, `journalctl` is the canonical answer: ops gets `journalctl -u app` via a `Defaults!JOURNAL journal_group` setup, no filesystem touch at all. For file-based logs, grant the ops team membership in the `adm` group (which usually has read on `/var/log`) instead of sudo on `cat`.
- **If a wrapper script is needed, use `realpath --no-symlinks` or `openat` with `O_NOFOLLOW`.** The wrapper resolves the path, refuses to open a symlink, and *then* reads the file. See [[Blue-Team-Playbook]] for a template.
- **CI rule:** no sudoers command spec may contain `*` unless the glob directory is `0755 root:root` or stricter. One grep, one test, one failing build if someone regresses this.

---

## 9. What you learned

- **Three safe-looking decisions compose into a dangerous primitive.** A sudoers wildcard, a writable directory, and a default-follow-symlinks reader are each reasonable by themselves. Together they're a read-anywhere.
- **Sudo's glob is `fnmatch`, not shell.** It doesn't resolve symlinks and doesn't match `/`. Both facts become attack surface.
- **The write bit on a directory governs its *entries list*, not the files inside.** You can create a symlink in a directory you can write — *without* read permission on the symlink target. The target's permission is checked at follow time, by whoever is doing the following. See [[C02-Station-C-Writable-Drop-Dir]].
- **Symlink-via-sudo is a read-anywhere. With a mutating sudo command, it's a write-anywhere.** Same shape, worse blast radius.
- **The audit is two one-liners.** The §7 commands find every sudoers glob + writable-dir pair on the box. Wire them into nightly compliance.

---

> Next: [[C03-Station-E-Eval-Injection]] — the sudoers rule allows arbitrary argv, and the sudo'd script passes argv straight to `eval`.
> Related: [[C02-Station-C-Writable-Drop-Dir]] · [[C02-Station-E-Tar-Wildcard-Injection]] · [[Blue-Team-Playbook]]
