# Road to Root

You start as `labuser1` (password `password123`, uid 1001). Read `/root/flag.txt`.

```bash
git clone https://github.com/Adw0rm-sec/road-to-root
cd road-to-root
make up
make attacker
ssh labuser1@target-suid
```

Setup details: [[Getting-Started]]. Each station is four parts: spot it, do it, why, fix. [[How-A-Chapter-Works]]

## Chapters

| Chapter | Question | Start |
|---|---|---|
| [[Chapter-01-Overview\|01 SUID]] | Does this program become root when I run it? | `make up` |
| [[Chapter-02-Overview\|02 Cron]] | Does root run a file on a clock? | `make up-cron` |
| [[Chapter-03-Overview\|03 Sudo]] | Will root run a command for me with no password? | `make up-sudo` |
| [[Chapter-04-Overview\|04 PATH]] | Does root call a command with no `/` in the name? | `make up-path` |

Open the chapter, then the station that matches what you found. Do not read ahead through every station.

Planned, not built yet: capabilities, writable `/etc/passwd`, NFS `no_root_squash`, Docker socket. These containers share the machine's kernel, so kernel exploits are not labs here.

Lookups, after a station, not before: [[Blue-Team-Playbook]], [[Glossary]], [[FAQ-And-Troubleshooting]].
