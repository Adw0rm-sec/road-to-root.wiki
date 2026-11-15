# Chapter 03 — Sudo

> **Host:** `hollow-dmz-01` (`target-sudo`) · password `password123`
> **Flag:** `R2R{sud0_rules_rules_everything_around_me}`

`sudo -l` lists what root will run for you. `NOPASSWD` means it will not ask for a password. The path on that line is the station. Also read the `Defaults` block. `env_keep+=LD_PRELOAD` is its own station.

```bash
make up-sudo
ssh labuser1@target-sudo
sudo -l
```

| If the rule shows | Station | What happens |
|---|---|---|
| `/usr/bin/find` | [[C03-Station-A-GTFOBins-sudo-find\|A]] | `find -exec` starts a shell |
| `/opt/admin/backup.sh` and you can edit that file | [[C03-Station-B-Writable-Sudo-Script\|B]] | sudo runs the script you wrote |
| `env_keep+=LD_PRELOAD` | [[C03-Station-C-LD_PRELOAD-env_keep\|C]] | sudo loads a library you compiled. Write the `.c` file, then `gcc`, then sudo |
| `/usr/bin/cat /var/log/app/*.log` | [[C03-Station-D-Sudo-Wildcard-Symlink\|D]] | a symlink named `*.log` makes `cat` read a root file. This is a file read, not a shell |
| `/opt/admin/add-contact.sh *` | [[C03-Station-E-Eval-Injection\|E]] | the script `eval`s your argument |

No `env_keep+=LD_PRELOAD` means that library is never loaded. `secure_path` also drops your own `PATH`.

`make reset-sudo` rebuilds the box.
