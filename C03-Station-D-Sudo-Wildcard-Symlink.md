# C03 · Station D — sudoers wildcard + symlink · ★★★☆

> **Chapter:** [[Chapter-03-Overview]] · **Next:** [[C03-Station-E-Eval-Injection]]
> **Host:** `hollow-dmz-01` (`target-sudo`) · **Target:** `/usr/bin/cat /var/log/app/*.log` under NOPASSWD sudo
> **The bug:** sudo's `*.log` wildcard matches a *filename*; `/var/log/app` is world-writable, and `cat` follows symlinks — so a planted link reads any file root can.

The sudoers rule is tight and the binary is harmless. The hole is the *pattern* and the writable directory it reaches into. Cousin of [[C02-Station-C-Writable-Drop-Dir]] — same writable-dir planting ground, here feeding a sudo'd reader.

---

## 1. Exploit — do this first

```bash
labuser1@target-sudo:~$ cat /root/flag.txt
cat: /root/flag.txt: Permission denied
labuser1@target-sudo:~$ ln -s /root/flag.txt /var/log/app/pwn.log
labuser1@target-sudo:~$ sudo /usr/bin/cat /var/log/app/pwn.log
R2R{sud0_rules_rules_everything_around_me}
```

The flag you cannot read directly comes straight out — a read-anywhere-as-root primitive.

| Token | What it does |
|---|---|
| `ln -s /root/flag.txt …` | Link **target** — the path the symlink stores. No read permission needed at creation time. |
| `… /var/log/app/pwn.log` | Link **name** — ends in `.log`, so it matches the `*.log` glob; lives in the `0777` dir you can write. |
| `sudo /usr/bin/cat …pwn.log` | Sudo matches the *string* `pwn.log` against `*.log`, becomes root, and `cat` follows the link to the flag. |

---

## 2. How you find it

```bash
labuser1@target-sudo:~$ sudo -l
    (ALL) NOPASSWD: /usr/bin/cat /var/log/app/*.log
labuser1@target-sudo:~$ ls -ld /var/log/app
drwxrwxrwx 1 root root ... /var/log/app      # 0777 — you can create entries
```

A wildcard sudo rule plus a world-writable directory in its path = plant time. The directory `w` bit lets you create entries (symlinks included) even without read on their targets.

---

## 3. Why it works

Sudo matches with `fnmatch` on the *as-written* path string — `*` matches any run of characters except `/`, so `pwn.log` satisfies `*.log`, and the match never stats the file or resolves symlinks. `cat` then calls `open(path, O_RDONLY)` with no `O_NOFOLLOW`, so the kernel transparently follows the link to `/root/flag.txt` and checks read permission against the process's euid — which sudo set to 0. The string check and the inode check never compare notes, giving a read-anywhere.

---

## 4. Pitfalls

- **`*` doesn't cross `/`** — `sudo cat /var/log/app/../../root/flag.txt` is refused by `fnmatch`. The symlink works because the path you type (`/var/log/app/pwn.log`) is clean; the inode behind it is invisible to sudo.
- **The name must end in `.log`** — `/var/log/app/pwn` fails the glob.
- **Works on any root-readable file** — `/etc/shadow`, `/root/.ssh/*`, etc. Chain `/etc/shadow` → offline cracking with `john`.
- **A mutating command over the same pattern is write-anywhere** — `chmod`, `chown`, `truncate`, `tee`, `mv`, `rm` behind a sudoers wildcard are worse.
- **`cat` isn't special** — `less`, `head`, `tail`, `grep`, `strings`, `cp` all follow symlinks the same way.

---

## 5. Detect & fix

- **Detect:** find every sudoers wildcard whose directory is user-writable (list `*` specs, check each prefix dir for the world-write bit); watch the dir for non-root symlink creation. Both one-liners and the auditd rule are in [[Blue-Team-Playbook]].
- **Fix:** lock the directory (`chown root:root /var/log/app; chmod 0755`), then drop or tighten the rule. Never wildcard over a user-writable dir; prefer `journalctl` / `adm`-group reads, or a wrapper that opens with `O_NOFOLLOW`. See [[Blue-Team-Playbook]].

---

## 6. What you learned

- Three safe-looking decisions — a sudoers wildcard, a world-writable dir, a follow-symlinks reader — compose into a read-anywhere.
- Sudo's `fnmatch` runs on the path *string*; the kernel resolves the *inode*. A name that matches the pattern can hide an inode it was meant to forbid.
- A directory's `w` bit governs its *entries list*, not the files inside. Swap `cat` for a mutating tool and read-anywhere becomes write-anywhere. See [[C02-Station-C-Writable-Drop-Dir]].

> Next: [[C03-Station-E-Eval-Injection]] · Related: [[C02-Station-C-Writable-Drop-Dir]] · [[C02-Station-E-Tar-Wildcard-Injection]] · [[Blue-Team-Playbook]]
