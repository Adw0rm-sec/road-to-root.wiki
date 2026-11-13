# Getting Started

Welcome to **Road to Root**. This page takes you from a clean machine to a live shell on your first vulnerable target in about ten minutes. No prior privesc experience needed — just comfort with the shell, `ssh`, and `docker`.

If you want the story first, read [[The-Campaign-Bible]]. If you want to understand the shape of every lab before you touch one, read [[How-A-Chapter-Works]]. Otherwise, start here.

## What this repo is

**Road to Root** is a hands-on Linux privilege-escalation range you run on your own laptop with Docker. Every chapter is a vulnerable container: you SSH in as a low-privilege user (`labuser1`), and your job is to become `root` and read `/root/flag.txt`. Each chapter planted a real misconfiguration — a SUID bit set by a lazy admin, a cron job that trusts the wrong file, a sudoers rule that opens a door — the kind of thing you will meet in the wild on a real engagement. The goal is not to collect flags; it is to *see the mistake from both sides*: how it was made, how it is exploited, and how a blue team would catch and fix it.

The lab is built as two kinds of containers on a shared Docker bridge network (`labnet`): one **attacker** box (`attacker`) that carries your toolkit — `nmap`, `linpeas.sh`, `linux-exploit-suggester.sh`, `gcc`, `python3`, `sshpass`, `curl`, `wget` — and one **target** box per chapter (`target-suid`, `target-cron`, more to come). You never hack from the host; you always work from inside the attacker container, exactly like a real foothold after phishing. That is the point of the range.

## Prerequisites

You need three things:

| Requirement | Why | How to check |
|---|---|---|
| **Docker Desktop** (macOS/Windows) or **docker + compose v2** (Linux) | Everything runs in containers. Compose v2 means the `docker compose` subcommand, not the old standalone `docker-compose` binary. | `docker --version` and `docker compose version` should both print a version. |
| **~10 GB free disk** | The Ubuntu base image plus build-essential, Python, and the prefetched tooling on the attacker. | `df -h` on your host. |
| **A real terminal** | You will spend most of your time typing here. Any terminal works — the built-in macOS Terminal, iTerm2, Windows Terminal with WSL2, or your Linux terminal of choice. | You are already in one. |

Platform support is wherever Docker runs: **macOS (Intel and Apple Silicon), Linux, and Windows with WSL2**. The base images are `ubuntu:24.04`, which is multi-arch, so Apple Silicon does not need any emulation.

You do **not** need `nmap`, `gcc`, `python3`, or any other offensive tool on your host — they live inside the attacker container, where the exploits run.

## Clone and build

Open a terminal on your host and run:

```bash
git clone https://github.com/Adw0rm-sec/road-to-root.git
cd road-to-root
make up
```

Line by line:

- `git clone ...` — pulls the repo. You can also fork it first and clone your fork.
- `cd road-to-root` — step into the repo root. Every `make` target expects to be run from here.
- `make up` — the convenience wrapper. It calls `docker compose up -d --build attacker target-suid`:
  - `up` creates and starts containers.
  - `-d` runs them **detached** (in the background) so your shell comes back.
  - `--build` builds the images first if they are missing or out of date.
  - `attacker target-suid` means "only bring up the attacker and the Chapter 01 target"; the cron target stays off until you ask for it with `make up-cron`.

The first build downloads `linpeas.sh` and `linux-exploit-suggester.sh` into the attacker image at build time, so it needs the internet **once**. After that everything is cached and offline. Expect 2–5 minutes the first time.

Prefer to type `docker` by hand instead of `make`? The equivalent long form is right there in the README:

```bash
docker compose up -d --build attacker target-suid
```

Both do the same thing.

## Confirm the range is up

Two ways to check — pick whichever you prefer:

```bash
make ps
```

or straight `docker`:

```bash
docker ps
```

You should see two containers in state `Up`:

```text
NAME          IMAGE                    STATUS
attacker      road-to-root-attacker    Up
target-suid   road-to-root-target-suid Up
```

Names, not image tags, are what matter for us. `attacker` is your workstation; `target-suid` is the box you are about to break into. Both are on the `labnet` bridge, so they can resolve each other by name (that is what lets you `ssh labuser1@target-suid` in a moment — no IP needed).

## Shell into the attacker

```bash
make attacker
```

Under the hood this is `docker exec -it attacker bash`:

- `exec` — run a command in an already-running container (as opposed to `run`, which would start a new one).
- `-i` — **interactive**: keep STDIN open so you can type.
- `-t` — **TTY**: allocate a terminal so prompts, colors, and line editing work.
- `attacker bash` — the container name, then the command to run inside it.

Your shell prompt now says something like `root@attacker:/#`. You are inside the attacker box. **This is where you work.** Everything from here on — SSH, enumeration, exploits — happens from inside this shell, not on your host.

Why go through the attacker instead of SSH-ing from the host directly?

- **Realism.** On a real engagement you would never scan a client's internal network from your laptop. You pivot through a foothold box. The attacker container is that foothold.
- **Cross-container networking.** The targets are only reachable *by name* from inside `labnet`. Your host can't resolve `target-suid` without extra plumbing; the attacker can, out of the box.
- **Tools pre-installed.** `linpeas.sh`, `linux-exploit-suggester.sh`, `nmap`, `gcc`, `sshpass`, `python3` are all on the attacker in `/opt/tools` and `/usr/bin`. You have a loaded kit the moment you step in.

## SSH to the first target

From the attacker shell:

```bash
ssh labuser1@target-suid
```

First time only, SSH will ask you to trust the host key:

```text
The authenticity of host 'target-suid (172.x.x.x)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
```

Type `yes`. SSH stores the fingerprint in `~/.ssh/known_hosts` so it stops asking. Then it prompts for a password:

```text
labuser1@target-suid's password: password123
```

Credentials for every target are the same throughout the campaign:

| Account | Password | Role |
|---|---|---|
| `labuser1` | `password123` | Your foothold. Low-privilege. The only account you get. |
| `root` | — (no interactive login) | The goal. You cannot `su` to it; you have to escalate. |

Your prompt is now `labuser1@target-suid:~$`. You are on the target as the low-privilege user. A short in-world mission briefing from the **BlackReef Security / Hollow Industries** campaign prints on login — read it, then try:

```bash
id
whoami
cat /root/flag.txt
```

`id` and `whoami` confirm who you are. `cat /root/flag.txt` will fail with **Permission denied** — that file is `chmod 600` owned by `root`. Making that `cat` succeed is the entire chapter.

## Enumerate before you exploit

Rule one of privesc: **know the box before you touch it**. The attacker already has the standard tools; copy them to the target and run them there.

From the target shell, pull `linpeas.sh` from the attacker over SSH. Since both containers are on `labnet`, `scp` works by name — but you are already *on* the target, so the easiest move is to fetch it with `curl` through a quick HTTP server, or to open a second attacker shell and push it with `scp`. The shortest path:

Open a **second** host terminal and run:

```bash
docker exec -it attacker bash
scp /opt/tools/linpeas.sh labuser1@target-suid:/tmp/linpeas.sh
```

Back on the target:

```bash
chmod +x /tmp/linpeas.sh
/tmp/linpeas.sh -a 2>/dev/null | less -R
```

- `chmod +x` — make it executable.
- `-a` — run **all** checks (slower, but you want the full picture on your first lab).
- `2>/dev/null` — drop noisy stderr.
- `| less -R` — page through the output; `-R` preserves the ANSI colors `linpeas` uses to highlight findings.

Look for things coloured **red/yellow** — `linpeas` flags likely wins. The classic quick check without any tooling:

```bash
find / -perm -4000 -type f 2>/dev/null
```

- `-perm -4000` — the SUID bit is set (04000 in octal).
- `-type f` — files only.
- `2>/dev/null` — hide the "Permission denied" noise from directories you cannot read.

That single command is the whole opening move of [[Chapter-01-Overview]].

## Where to go next

You now have a foothold, a toolkit, and a target. Pick a chapter:

- **New to privesc?** Start with [[Chapter-01-Overview]] — five independent SUID paths to root on `target-suid`, ranked from easiest to trickiest.
- **Comfortable with SUID?** Bring up Chapter 02 with `make up-cron` and read [[Chapter-02-Overview]] — five cron-driven paths that fire on a one-minute timer.
- **Want the reference first?** [[SUID-Privesc-Reference]] and [[Cron-Privesc-Reference]] catalogue the techniques; [[Blue-Team-Playbook]] shows the detection and fix side.

Each chapter page links to its five stations (`C01-Station-A-*` through `C01-Station-E-*`, and the same for Chapter 02). Pages are short and self-contained; read them in order the first time.

## Resetting between tries

Privesc labs are destructive — you plant files as root, clobber binaries, rewrite PATH-ordered scripts. When you want to try the same chapter again from a clean slate:

```bash
make reset-suid   # rebuild target-suid back to pristine-vulnerable
make reset-cron   # same, for target-cron
```

Under the hood these run `docker compose up -d --build --force-recreate <target>`. `--force-recreate` throws the container away and builds a fresh one, so any changes you made as root inside it are gone. The attacker is left running — its state (notes, downloaded exploits) persists.

## Tearing down

When you are done for the day:

```bash
make down
```

That is `docker compose down` — stops and removes all the containers in the `labnet` network. Images stay cached, so next session `make up` starts fast. To also delete the built images and reclaim disk, use `make clean` instead.

## When something misbehaves

The most common speed bumps — SSH refusing the first connection, `linpeas` returning empty from `/opt/tools`, cron not firing on the cron target, host-key warnings after a reset, Docker on Apple Silicon — are all collected in [[FAQ-And-Troubleshooting]]. Check there first; it will save you ten minutes nine times out of ten.

You are ready. Head to [[Chapter-01-Overview]] and earn your first flag.
