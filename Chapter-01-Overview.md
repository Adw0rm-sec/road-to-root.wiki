# Chapter 01 — "Set & Forget": SUID Privilege Escalation

> **Host:** `hollow-fileproc-01` (compose service `target-suid`)
> **Foothold:** `labuser1 : password123`
> **Objective:** become **root** and read `/root/flag.txt`
> **Difficulty range:** ★☆☆☆ → ★★★☆ (five independent paths)

This is the first stop on the campaign (see [[The-Campaign-Bible]] for the bigger
picture, [[How-A-Chapter-Works]] for the format every chapter follows). One box,
one win condition, five different ways to get there — each teaching a distinct
SUID mistake you will meet again in the wild.

---

## 📻 Mission brief

Phishing landed you a standard account on Hollow Industries' file-processing
jump box, `hollow-fileproc-01`. The machine shuffles log and report files all
day. Successive admins kept "fixing" things at 2 a.m. with the fastest hack
available — usually a `chmod`. Those hacks never got reverted.

Intel says the box leans on **SUID binaries**. A SUID binary runs with its
**owner's** privileges, not yours — and several here are owned by `root`. Find
them. Make them work for you. Get root.

> **The whole idea in one line:** when a program owned by root carries the
> `-rws-` bit, *running it is running root's code* — so if you can influence
> what it does, you influence what root does.

---

## What you'll find on this box

Five SUID binaries that should never have been SUID, or that are SUID in a safe
way defeated by a second mistake nearby. Each station is one **class** of bug:

- **Station A** — a renamed system tool left SUID
- **Station B** — a scripting interpreter left SUID
- **Station C** — a custom root tool that calls a helper by **bare name**
- **Station D** — a custom root tool that pastes **your input** into a shell
- **Station E** — a custom root tool that **loads a plugin** from a writable dir

The common thread: the setuid bit means "this process keeps the owner's
identity after `exec`." When the owner is root, every one of those stations
ends with root running code *you* control.

## SUID in one paragraph

In classical UNIX permissions, a process's effective user is normally whoever
ran the program. The **setuid** bit (shown as `s` in `ls -l`, encoded as octal
`4000`) flips that: the process's effective UID is set to the file's **owner**
at `exec`. On a root-owned binary, that is uid `0` — root. SUID is how `passwd`,
`sudo`, and `mount` can change state only root is allowed to change, while
unprivileged users invoke them. The feature is fine. The trouble starts when a
SUID-root binary (a) is a tool with a well-known escape (Stations A, B), (b)
trusts something the attacker controls — `$PATH`, an argument, a directory on
its RUNPATH (Stations C, D, E), or (c) both. For the deeper mechanics, see
[[SUID-Privesc-Reference]].

---

## 🔍 Recon starter

Your first move on any box is to inventory what runs as someone more powerful
than you. For SUID, that's one command — and every flag matters:

```bash
find / -perm -4000 -type f 2>/dev/null
```

| Token | What it does |
|-------|--------------|
| `find` | GNU `find`: walk a directory tree and match files by predicate. |
| `/` | Start from the filesystem root so nothing gets missed. |
| `-perm -4000` | Match files whose mode has **at least** these bits set. The leading `-` is "all of these bits"; `4000` is the setuid bit (octal). Without the `-`, you would match only files whose mode is *exactly* `4000`, which is almost nothing. |
| `-type f` | Keep only regular files. The setuid bit on a directory means something else, and we do not care here. |
| `2>/dev/null` | Redirect file descriptor 2 (stderr) into the bit-bucket. `find` walking as an unprivileged user hits many "Permission denied" directories; dumping their noise keeps the useful list readable. |

Everything that comes back owned by `root` is a candidate. For each one, ask:
*"this runs as root — what can I make it do?"*

Some entries are expected (`sudo`, `passwd`, `mount`, `su`…). A handful on
this box are **not** normal. Those are your way in.

---

## 🗺️ The five stations

Pick any station. You only need one path to win; map all five to **own** the
chapter.

| # | Station | The lesson in one line | Difficulty |
|---|---------|------------------------|:----------:|
| A | [[C01-Station-A-GTFOBins-find]] | Known binaries have known tricks — look up [GTFOBins](https://gtfobins.github.io/). | ★☆☆☆ |
| B | [[C01-Station-B-GTFOBins-python]] | An interpreter runs *your* code as root. | ★☆☆☆ |
| C | [[C01-Station-C-PATH-Hijack]] | Root trusting your `$PATH` is root trusting you. | ★★☆☆ |
| D | [[C01-Station-D-Command-Injection]] | Shell metacharacters in an argument reach a shell. | ★★☆☆ |
| E | [[C01-Station-E-Shared-Object-Hijack]] | A writable directory on a SUID binary's load path is game over. | ★★★☆ |

### Difficulty ladder

```text
A ★☆☆☆   one-liner from GTFOBins
B ★☆☆☆   one-liner from GTFOBins
C ★★☆☆   write a tiny wrapper script, prepend to PATH
D ★★☆☆   craft an argument the program will shell out with
E ★★★☆   compile a shared object with a constructor; drop it in place
```

Do them in order and the skills compound. By Station E you are writing C.

---

## How to connect

Everything runs on your laptop under Docker. From the repo root:

```bash
make up         # build + start the attacker and target-suid containers
make attacker   # drop into a shell inside the attacker container
```

`make up` is a thin wrapper for `docker compose up -d --build attacker target-suid`
(see [[Getting-Started]] if this is your first lab). Inside the attacker shell:

```bash
ssh labuser1@target-suid
# password: password123
```

The hostname `target-suid` resolves on the lab's Docker bridge network. The
MOTD prints the mission brief; your home dir contains `MISSION.txt`.

If SSH is being difficult or you just want a shell fast, you can bypass it:

```bash
docker exec -it -u labuser1 target-suid bash
```

## How to reset

Each station changes the box: you drop a fake `du` into `/tmp`, you overwrite
`/opt/lab/lib/libgreet.so`, you tamper with `$PATH`. When you want a pristine
target again — same layout, same vulnerabilities, none of your scratch files —
run:

```bash
make reset-suid
```

This is `docker compose up -d --build --force-recreate target-suid`: the image
is rebuilt and the container recreated. Your attacker container and anything
you kept on the host are untouched.

## How to capture

A path works when two commands line up:

```bash
id
# uid=1001(labuser1) gid=1001(labuser1) ... euid=0(root) ...  -- or uid=0 after a clean shell
cat /root/flag.txt
# R2R{...}
```

`euid=0(root)` is the proof. The flag file is `root:root` mode `600`, so the
read is the second half of the proof — a shell that cannot read it is not root.
Record which station gave you root and move to the next one.

---

## Next

Start with the easiest path: **[[C01-Station-A-GTFOBins-find]]**.

When all five stations fall, round the chapter out with the defender's view in
[[Blue-Team-Playbook]] and the cross-cutting reference in
[[SUID-Privesc-Reference]]. Then on to [[Chapter-02-Overview]] — the clock
starts the moment you SSH in.
