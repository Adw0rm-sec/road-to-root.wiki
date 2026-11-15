# How a Chapter Works

Every box in the range follows the same five-step loop. Once you learn the loop, you can walk onto any chapter — SUID today, cron tomorrow, sudo rules after that — and know exactly what to do first, second, third. This page is the operator's manual for that loop.

Think of the campaign as five repeating beats: **Briefing → Recon → Escalate → Capture → Debrief**. Each beat has a concrete artifact you can point at on disk. Walk the loop once here, then take it to [[Chapter-01-Overview]] or [[Chapter-02-Overview]].

---

## 1. Briefing — your SSH login greets you

When you shell in as `labuser1`, two things frame the host before you type a single enumeration command.

### The MOTD (message of the day)

OpenSSH prints `/etc/motd` on login. On every target in this range it's an ASCII box from BlackReef Command: host codename, your foothold user, the win condition, and a one-line intel hint. Verbatim from `targets/suid/motd`:

```text
  ╔══════════════════════════════════════════════════════════════════╗
  ║  ROAD TO ROOT   //   BlackReef Security   //   CONFIDENTIAL      ║
  ╠══════════════════════════════════════════════════════════════════╣
  ║  HOST    : hollow-fileproc-01  (file-processing jump box)        ║
  ║  ACCESS  : foothold as 'labuser1' (standard user)                ║
  ║  MISSION : escalate to root, then read  /root/flag.txt           ║
  ║  INTEL   : this box has a SUID problem. More than one, in fact.  ║
  ║                                                                  ║
  ║  Full briefing:  cat ~/MISSION.txt                               ║
  ╚══════════════════════════════════════════════════════════════════╝
```

The intel line is the gift. On `target-suid` it names SUID; on `target-cron` it says *"scheduled jobs run as root. Patience pays here."* Real engagements rarely hint this loud — treat the motd as flavour, not evidence, and confirm everything with recon.

### MISSION.txt

The last line of the motd points you at `~/MISSION.txt`. That file is the longer briefing from BlackReef Command: the in-world reason this box matters, the objective (`/root/flag.txt`, flag format `R2R{...}`), the "there is more than one way in" note, and the first recon command. Read it. It sets the mindset for the chapter.

---

## 2. Recon — ten commands that map the ground

Before you can escalate, you need a map. Run these ten commands in order the moment you land. Each one answers a specific question about **who you are**, **what root owns**, and **what root does on its own**.

```bash
whoami
id
sudo -l
find / -perm -4000 -type f 2>/dev/null
cat /etc/crontab /etc/cron.d/* 2>/dev/null
env
echo $PATH
cat /etc/passwd
ls -la /etc/sudoers.d /etc/profile.d /opt /usr/local/sbin
netstat -tulnp 2>/dev/null || ss -tulnp
```

Here's what every flag means.

| Command | What it answers |
|---|---|
| `whoami` | The login name you're running as. Fast sanity check after `su`, `sudo`, or an SSH hop. |
| `id` | Your numeric UID, GID, and every group you belong to. Groups like `docker`, `sudo`, `lxd`, or `disk` are instant wins — this is where you spot them. |
| `sudo -l` | Lists sudo rules that apply to you. A `NOPASSWD:` entry on anything root-ish is a path on its own — the whole of [[Chapter-03-Overview]]. |
| `find / -perm -4000 -type f 2>/dev/null` | The SUID sweep. `/` searches the whole filesystem; `-perm -4000` matches any file with the setuid bit on (the leading `4` in `4755`); `-type f` keeps it to regular files; `2>/dev/null` discards permission-denied noise so real results stay on screen. This is Chapter 01's engine. |
| `cat /etc/crontab /etc/cron.d/* 2>/dev/null` | Dumps the system crontab plus every drop-in schedule. `*` is a shell glob. Each line tells you **when** it runs, **as whom**, and **what command** — the three fields that matter for Chapter 02. |
| `env` | The full environment: `PATH`, `HOME`, `LD_*` vars, anything SSH or the shell set. Odd values here hint at what the box expects. |
| `echo $PATH` | The directory search order for bare command names. If a directory on it is writable by you, you own every bare-name call that resolves there. |
| `cat /etc/passwd` | Lists every account, home directory, and login shell. Not secret on modern systems (hashes live in `/etc/shadow`), but it tells you which users exist and which have real shells vs `/usr/sbin/nologin`. |
| `ls -la /etc/sudoers.d /etc/profile.d /opt /usr/local/sbin` | `-l` is long listing (owner, group, mode, mtime); `-a` includes dotfiles. These four directories are classic "someone dropped something here and forgot" locations. Check owner and mode on every entry. |
| `netstat -tulnp 2>/dev/null \|\| ss -tulnp` | Listening sockets. `-t` TCP, `-u` UDP, `-l` listening only, `-n` numeric (don't resolve), `-p` program name. `netstat` isn't always installed — the `\|\|` falls back to `ss` with the same flags. A local-only service you can reach is sometimes a quieter path to root than anything on disk. |

A clean habit: tee each command's output into `~/recon/` as you go — you will grep them later. For the full technique catalogues these commands surface, see [[SUID-Privesc-Reference]] and [[Cron-Privesc-Reference]].

---

## 3. Escalate — the one question that opens every box

The whole campaign reduces to a single operator mantra:

> **What does root touch that I can influence?**

Root reaches for things all day: **files** it reads, **directories** it writes into, **configs** it sources, **commands** it invokes by bare name, **environment** it inherits, **signals** it responds to. Each of those is a surface. If any one of them lives under your control, root is running your code the next time it touches it.

Every chapter lives inside this frame:

| Chapter | What root touches | Where your write lands |
|---|---|---|
| [[Chapter-01-Overview]] — SUID | Programs with the `-rws-` bit that run as their owner | The arguments, the `$PATH`, your input, or a plugin file the binary loads |
| [[Chapter-02-Overview]] — Cron | Scripts, configs, dirs, and bare commands on a schedule | The script, the sourced config, the drop-in dir, the cron `$PATH`, or a filename that becomes a `tar` flag |
| [[Chapter-03-Overview]] — Sudo | Commands root lets you run via `sudo` | A GTFOBins escape, a writable sudo'd script, `env_keep` LD_PRELOAD, a wildcard argument, or `eval`'d input |
| [[Chapter-04-Overview]] — PATH | Bare command names root resolves through `$PATH` | A writable directory placed first on a sudo wrapper's, a service unit's, or `/etc/environment`'s `PATH` |

A chapter always has **one class** of flaw and **several independent paths** within that class (five on most hosts). You only need one path to win. You *learn* by mapping them all — each teaches a different flavour of the same mistake, and comparing them is what builds the instinct.

---

## 4. Capture — prove it

Becoming root is not the deliverable. **Reading the flag is.** The flag proves the exploit actually crossed the privilege boundary — a shell that *says* `uid=0` but cannot read `/root/flag.txt` is a failed path.

```bash
id                    # expect uid=0(root) or euid=0(root)
cat /root/flag.txt    # R2R{...}
```

If `id` shows root but `cat` returns `Permission denied`, your shell did not keep privileges — a classic trap with SUID interpreters that drop EUID on startup. Re-run with `bash -p` (preserves EUID) or, for SUID Python, `python3 -c 'import os; os.setuid(0); os.system("/bin/bash -p")'`.

---

## 5. Debrief — the writeup is the point

After the flag comes the `WRITEUP.md`. In the fiction, this is the report BlackReef hands Hollow Industries. In reality it is the whole reason the range exists.

A real red-team engagement does not finish at root. The client paid for a report that tells their **blue team** two things per finding:

1. **How to detect it.** Which log line, audit rule, or file watcher would have caught it in production.
2. **How to fix it.** The minimal permission change, config flag, or removed binary — the smallest patch that kills the *class*, not just the one path you walked.

Every chapter's `WRITEUP.md` walks all five paths with those two sections. For the blue-team lens across every chapter, read [[Blue-Team-Playbook]]. Writing a chapter of your own? [[Contributing-New-Chapters]] explains how to keep yours in the same shape.

---

## Where to go next

- New to the range? [[Getting-Started]] has the compose commands.
- Lore and roster: [[The-Campaign-Bible]].
- Stuck on a term? [[Glossary]] and [[FAQ-And-Troubleshooting]].

Same loop, five beats, every host. Welcome to the campaign.
